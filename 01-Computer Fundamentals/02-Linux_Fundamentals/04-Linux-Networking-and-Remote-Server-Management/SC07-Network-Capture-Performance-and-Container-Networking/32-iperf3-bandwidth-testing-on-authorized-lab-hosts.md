# 32 — iperf3 Bandwidth Testing on Authorized Lab Hosts

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC07-Network-Capture-Performance-and-Container-Networking/`  
**Original lesson:** 32 | **Scheduled file:** 34/57  
**Learning level:** beginner to advanced foundational network-performance testing  
**Suggested study time:** 2–3 hours, excluding lab provisioning and prerequisite remediation.

## 1. Purpose and learning outcomes

Suppose you can connect to a remote engineering workstation, but transferring a model artifact takes much longer than expected. Is the network path slow, is the sender unable to produce data, is the receiver limited by storage, or is the transfer application the bottleneck? A successful ping, an SSH connection, or an HTTP 200 response cannot answer this question alone. A deliberately controlled synthetic data transfer helps isolate part of the problem.

iperf3 is a client/server network-throughput measurement utility. It generates test traffic and reports statistics about that traffic. It allows you to compare the two directions of communication and examine transport-specific behavior without needing a real dataset, a GPU, a paid API or a production service. The word *bandwidth testing* is commonly used for this activity, but a measured rate is not automatically the physical bandwidth or the maximum available capacity of a link.

By completing this lesson you should be able to:

- Explain the client/server design, TCP control connection, TCP and UDP data paths, sender and receiver roles, and reverse-direction tests.
- Select a safe target rate, duration, number of streams and endpoint binding before starting a test.
- Establish a bounded TCP baseline, run a separately controlled UDP trial and explain the relevance of reverse direction.
- Interpret interval and summary rates, byte counts, retransmissions, UDP datagram loss and jitter without assigning an unsupported cause.
- Distinguish offered load, achieved test throughput, application goodput and physical path capacity; calculate data budgets and compare matched runs.
- Recognize CPU, scheduler, virtualization, endpoint, route and firewall influences; collect corroborating evidence instead of indiscriminately increasing the offered load.
- Verify completion independently, record results with units and limitations, stop owned processes, verify listener removal and document cleanup.

The purpose is foundational measurement, not saturation testing, stress testing, network certification or production capacity planning. Do not change kernel TCP settings, traffic shaping, interface state, offloading, firewall policies or routing in this lesson. Network impairment is reserved for the later admitted lab. Advanced distributed training communication and storage benchmarking belong to later disciplines.

## 2. Prerequisites and study method

Reuse the following curriculum knowledge rather than studying it again in full:

| Prerequisite | What you must be able to do before this lesson |
|---|---|
| SC01 lessons 01, 02, 05 | Interpret private addresses, interfaces, routes and chosen source IP. |
| SC02 lessons 08–10 | Identify listening and established sockets; distinguish TCP from UDP and a failed connection from an application failure. |
| SC03 lessons 11, 13 | Explain bounded requests and timing phases. |
| SC05 lessons 22–26 | Understand real artifact transfer, authenticated remote access and process cleanup. |
| SC06 lessons 28, 36, 37 | Preserve firewall and management access; distinguish effective policy from observed reachability. |
| [30 — tcpdump](30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md) | Explain capture scope and why missing observations are not proof of network loss. |
| [31 — TCP retransmissions and performance](31-tcp-retransmissions-latency-throughput-and-packet-loss.md) | Calculate rates, loss, RTT, data volume and BDP; distinguish retransmission from loss. |
| Prior Linux modules and stage overview | Use Bash variables, exit status, private workspaces, permissions, process inspection, safe command execution and evidence records. |

Before advancing, answer these checks: If 1 MB is transferred in two seconds, what is the decimal bit rate? What does a TCP listener prove? Why might UDP send success not prove receipt? What evidence would establish that a network endpoint belongs to your lab? If you cannot answer, revise the relevant lesson first.

Study in this order: understand the mechanism; draw the topology; calculate the traffic budget; inspect installed manuals and permissions; predict outcomes; run the guided trial only if admitted; compare sender and receiver; repeat one matched trial; attempt independent exercises; record evidence and verify cleanup. A simulated result is a valid reasoning exercise but never proof of live tool proficiency.

## 3. What iperf3 measures and what it does not

Imagine two people passing identical empty boxes across a corridor. Counting how many boxes reach the other end measures that activity under those conditions. It does not directly measure the corridor's maximum possible capacity, the speed of a delivery truck elsewhere, or the time required to fill each box with useful goods. iperf3 is analogous to the controlled box-transfer experiment.

The generator produces synthetic buffers. The sender writes data through its transport socket; the receiving process accounts for data delivered to it. Both ends have timing information. Statistics are exchanged at test completion. The tool can use TCP or UDP; SCTP is outside this lesson. iperf3 and iperf2 are different implementations and are not interchangeable peers. Use compatible iperf3 releases at both ends.

| Quantity | Meaning in this lesson | What it does not prove |
|---|---|---|
| Link capacity | Rate the physical or virtual link can support under defined conditions | That an application achieves that rate |
| Target bitrate | Requested traffic pacing setting | Exact wire rate or guaranteed delivery |
| Sender throughput | Data counted as sent by the test endpoint per interval | All those bytes were received by the peer |
| Receiver throughput | Data counted as received by the test endpoint per interval | A verified file was saved or an application responded correctly |
| UDP loss | Tool-reported missing datagrams in the test population | A particular router, cable or physical link caused the loss |
| Jitter | Estimated variation in packet transit timing | Mean RTT, one-way delay or maximum delay |

A test rate near a configured 5 Mbit/s target demonstrates that this synthetic workload was approximately sustained for that sample. It cannot show whether 6, 50 or 500 Mbit/s would be possible. A rate below the target may reflect path or host limitations, short-run behavior, pacing or measurement artifacts. Do not raise the target to investigate in this lesson.

The optional iperf3 file-source/sink mode is not a verified file-transfer mechanism and is outside this lesson. Use actual workload tests separately when a real engineering outcome is needed: checksummed file transfer for data engineering, bounded functional request with response validation for backend/AI APIs, and later specialized distributed training benchmarks for multi-GPU workloads. An iperf3 run is not a substitute for any of these.

## 4. Client/server architecture and internal operation

The same executable has two roles. Server mode opens a listener at a selected address and port. Client mode initiates the control connection. The default server port is 5201; use an explicitly approved port on both sides. A normal test transfers data from client to server. The initial TCP control connection communicates test settings, coordinates the test phases, and exchanges measurements. TCP test data travels over separate TCP stream connection(s). UDP test data travels as datagrams; the TCP control connection remains necessary.

```text
               PRIVATE, ISOLATED VIRTUAL SWITCH
  Client VM A                                 Server VM B
  192.168.56.10                               192.168.56.20
  iperf3 -c                                   iperf3 -s
      | ---- TCP control connection -----------> | TCP 5201
      | <--- control/result messages ----------> |
      | ---- TCP data stream (normal) ----------> |
      |                                           |
      | OR                                        |
      | ---- UDP test datagrams (normal) -------> | UDP 5201
      |                                           |
      | <--- data in reverse mode (-R) ---------- |
      |       control still initiated by A        |
```

The addresses in the diagram are illustrative, not discovered or authorized merely by being private. Do not configure them by copying the diagram. The operating system uses the interface, route, local source address, transport sockets and firewall decisions explained in earlier lessons. A separate management connection, if needed, must remain under the existing approved access policy; local VM consoles are preferable for the exercise.

### 4.1 Test lifecycle

1. Verify the two endpoints, path, resource budget, installed version and allowed flows.
2. Start a temporary server bound to the verified private address.
3. Inspect the listening socket without opening a connection.
4. The client connects, negotiates test parameters and begins the agreed data transfer.
5. Each endpoint accounts for data during measurement intervals. TCP acknowledgments and congestion control influence sending; UDP uses the requested pacing independently of TCP-style reliability.
6. End the data phase, exchange final measurements and record client/server status.
7. The one-off server exits. Verify the listener and owned test sockets are gone.

A normal TCP port probe is not a harmless readiness check for a one-off server: it may consume or interfere with that server's single client opportunity. Inspect `ss` on the server instead. Do not substitute curl or netcat as an iperf3 protocol client.

### 4.2 TCP versus UDP

TCP provides an ordered byte stream with loss recovery and receiver flow control. Congestion control regulates how much data may be in flight; retransmission can add wire traffic without adding new delivered application bytes. The application may block when socket buffers or the receiver limit progress. A TCP test answers how much synthetic stream data was accepted/delivered over the specified duration and configuration.

UDP sends individual datagrams without TCP-style acknowledgments, ordered delivery or retransmission. iperf3 uses test sequencing and timing information to estimate missing datagrams and jitter at the receiver. An offered UDP rate can exceed what the receiver or path can sustain. UDP testing must be explicitly paced and bounded, and any unexpected drops or resource pressure require stopping rather than increasing the rate. UDP data volume includes the tool's own test metadata; it is not useful customer data.

## 5. Safety and laboratory admission

**Active network testing:** iperf3 consumes CPU, memory, socket buffers, bandwidth and virtual-switch resources. Starting a server temporarily exposes a service; it is not a read-only operation. Neither root privileges nor packet-capture capabilities are normally needed for the selected high port. Do not use `sudo` to force a blocked network test.

Use two disposable or otherwise approved, recoverable local Linux VMs on an internal isolated virtual switch, with console access and ordinary test users. A host-only network may expose the physical host; confirm who shares it. No bridged LAN, public port forwarding, shared corporate network, production environment, customer system, public iperf3 server or paid cloud VM. Private IP space alone is not proof of isolation. No external traffic or real artifacts are required. If you cannot verify isolation, capacity headroom and authorization, use the synthetic fallback in section 15.

| Resource | Maximum planned setting for this lesson |
|---|---|
| TCP target data rate | 5 Mbit/s |
| UDP target data rate | 2 Mbit/s |
| Data phase | 5 seconds per trial |
| Streams and concurrency | One stream, one trial at a time |
| Repeats | Two or three short trials per matched scenario, subject to the session budget; no automatic loops |
| Session budget (proposed) | At most 6 attempted data trials (including failed attempts); stop earlier on any abnormal result and re-admit before further tests |
| Server lifetime | 30-second external deadline plus up to 2-second forced-stop grace |
| Client lifetime | 12-second external deadline plus up to 2-second forced-stop grace |
| Optional negative test | One stopped-server control connection attempt, no data trial |

These are design limits, not a guarantee of safe instantaneous wire utilization. iperf3 pacing is approximate. Control traffic, protocol headers, ACKs, retransmissions, buffering and scheduling add overhead and bursts. The approved isolated path and endpoint resource budget must comfortably exceed the planned traffic. If they do not, use the fallback or an explicitly lower rate agreed by the instructor. Do not use unlimited rates, burst mode, multiple streams, simultaneous bidirectional tests, long-running daemons or repeated tests against an unresponsive host. No packet capture is necessary in this lesson.

Admission checklist (all mandatory before starting):

- Both VMs and the exact target address, port, protocol, test direction, data rates and trial count are explicitly authorized.
- You verified isolation and absence of any unapproved route/port forward to an external or shared network. A distinct VM console is available to stop each process.
- The test port is unused in the relevant network namespace on the server; no preexisting service will be stopped or replaced.
- The existing firewall permits only the required approved flows. For UDP tests both TCP control and the required UDP data flow must be permitted; for reverse tests verify the return data path and stateful policy as well. If policy does not permit the exercise, stop; do not disable security or introduce rules here. An instructor may prepare an approved baseline separately under lesson 37.
- Both endpoints have trusted, compatible installed iperf3 versions; verify TCP and UDP `-b` support, one-off mode, source binding and timeouts before attempting tests.
- There is enough spare host CPU, memory and virtual network capacity. No concurrent performance/load test, training workload, file transfer or shared guest will be disrupted.
- Define a stop condition: unapproved peer, unexpected listener, time/rate budget violation, resource pressure, unexpected loss or interruption, route change, failed cleanup or unidentified result. Stop the test at either console, record sanitized evidence, and investigate before any further run.

No privileged system change is required. If your lab must be provisioned or rules must be changed, perform that as a separate approved recoverable operation using lessons 28/36/37. Never start a server on a real network as a workaround.

## 6. Tool availability, compatibility and command reference

Run these observational checks on each authorized VM. Do not install anything on the primary system to satisfy this lesson.

```bash
command -v iperf3
command -v timeout
command -v ip
command -v ss
```

If any required executable is absent, stop the live branch. If iperf3 is available, inspect:

```bash
iperf3 --version
iperf3 --help
man iperf3
```

Record exact version and distribution on each endpoint (`uname -r`, relevant `PRETTY_NAME` from `/etc/os-release`). Quit the manual with `q`. The installed manual is the authority for that binary. Debian/Ubuntu and Fedora/RHEL-family repositories commonly package `iperf3`; confirm availability and trusted provenance using the approved package-management procedure from the system administration module. A package installation may prompt to start a persistent service; do not authorize such a service merely for this exercise. Prepare packages in an approved disposable VM before isolating the network. Do not use random downloaded binaries or open package repositories on the lab network.

The following flags are relevant. Do not execute a partial command that omits the safety options in sections 9–11.

| Option | Applies to | Interpretation and constraints |
|---|---|---|
| `-s` | Server | Listen for a test client; not a data-rate measurement by itself. |
| `-c HOST` | Client | Connect to the exact approved numeric server address. |
| `-4` | Both | Force IPv4 for the example lab; IPv6 needs separate explicit authorization and a matching plan. |
| `-B ADDRESS` | Both | Bind local socket endpoint to the specified local address; not authorization or proof of interface isolation. |
| `-p PORT` | Both | Use matching server port; default 5201. |
| `-1` | Server | One-off mode; exit after handling at most one client. External deadline covers idle server too. |
| `-t 5` | Client | Five-second data-test duration; setup/teardown may add elapsed time. |
| `-b 5M` / `-b 2M` | Client | Requested rate in decimal bits/s; one stream only. Check support for TCP as well as UDP. |
| `-P 1` | Client | One stream; target bitrate applies per stream on documented versions. |
| `-i 1` | Both | One-second report interval; interval rates are averages, not instantaneous peaks. |
| `-u` | Client | UDP data mode; TCP control still required. |
| `-R` | Client | Reverse data direction while the client still initiates control. |
| `-l 1000` | Client (UDP here) | 1000-byte UDP test datagram payload setting; keep constant in comparisons and verify path MTU supports it. In TCP mode it instead concerns buffer length, not TCP segment size. |
| `-J` | Both | JSON report on compatible versions; normally emitted at completion. Inspect schema rather than assuming identical keys across releases. |
| `--get-server-output` | Client | Request server report if supported and the test completes sufficiently; preserve separate server evidence regardless. |
| `--connect-timeout 3000` | Client | Optional control connection establishment timeout in milliseconds; not whole-test deadline. |
| `--server-bitrate-limit` | Server | Optional version-specific abort threshold; not a shaper or a hard instantaneous wire cap. |
| `--server-max-duration` | Server | Optional version-specific admission limit on test duration; only when supported. |

Explicitly avoid `-b 0` (unlimited), `-D` (background daemon), `--bidir`, `-P` greater than one, rate-burst syntax, `-O` warm-up omission (adds test time), custom congestion control or socket tuning. Some releases use the older `--bandwidth` name for `-b`. If the installed manual does not explicitly establish TCP pacing support, skip the TCP and reverse live branches rather than removing the cap. If the lab cannot provide a compatible UDP cap, skip that branch too.

`timeout -k 2s 30s COMMAND` asks GNU timeout to terminate COMMAND at the 30-second deadline, escalating if needed two seconds later. Similarly use a 12-second client deadline. `timeout` is not an exact real-time guarantee under extreme scheduler stalls, and the wrapper is not a traffic filter. Keep a console and manually stop the owned foreground process if necessary. Confirm local timeout syntax. Common GNU wrapper statuses: 124 timeout, 125 wrapper failure, 126 cannot invoke command, 127 missing command, 137 forced kill; otherwise the child status is propagated. Interpret status in context: a program may itself return a numerically identical value. A zero exit does not prove performance or correctness.

## 7. Traffic budgets and numerical reasoning

Recall lesson 31: decimal `1 Mbit/s = 1,000,000 bit/s`; 8 bits equal one byte; `1 MiB = 1,048,576 bytes`. Use the data-test duration, not the outer process deadline, for planned payload calculations.

### Example A — TCP target volume (theoretical)

At 5 Mbit/s for 5 s:

```text
5 × 1,000,000 bit/s × 5 s = 25,000,000 bits
25,000,000 / 8           = 3,125,000 bytes
3,125,000 / 1,000,000    = 3.125 MB
3,125,000 / 1,048,576    ≈ 2.980 MiB
```

This is target test-data volume, not a strict total-byte ceiling. It excludes headers, acknowledgments, control messages and possible retransmissions. Buffering and pacing can cause a short test to differ from the ideal.

### Example B — UDP target volume and datagram rate (theoretical)

At 2 Mbit/s for 5 s, with `-l 1000`:

```text
2,000,000 × 5 / 8 = 1,250,000 test payload bytes = 1.25 MB
1,250,000 / 1000  = 1250 ideal datagrams in 5 s
1250 / 5         = 250 ideal datagrams/s
```

Assume a 1000-byte UDP payload, an 8-byte UDP header and a 20-byte IPv4 header without options or fragmentation. This gives `1028` IP bytes per datagram. At 250 datagrams/s, the IPv4-layer rate is `1028 × 250 × 8 = 2,056,000 bit/s` (2.056 Mbit/s). Link framing, other traffic and control are additional. The selected payload must fit the approved path MTU; do not assume all paths have 1500-byte MTU. Actual datagram counts may differ due to pacing, duration and tool behavior.

### Example C — parallel-stream budget (paper only)

A hypothetical `-P 4` at 5 Mbit/s per stream requests approximately 20 Mbit/s aggregate, not 5 Mbit/s. This violates the lesson cap and concurrency rule. Do not execute it. More streams may hide a single-flow limitation or increase resource consumption; they alter the experiment, so a comparison against one stream cannot isolate just the path's behavior.

### Example D — whole session budget

Six completed TCP trials at the maximum target would represent about `6 × 3.125 = 18.75 MB` of test data. A plan with four TCP trials (including reverse) and two UDP trials has target volume `4 × 3.125 + 2 × 1.25 = 15 MB`. Control, headers, retransmissions and timeout/termination effects are additional. Reserve headroom and document the actual number of trials. Do not treat the calculation as permission to send that much traffic on another network.

## 8. Guided preparation — inventory and baseline

This section is read-only except creating a private evidence directory. Perform it only on the admitted VMs, not on the physical host. Use separate console sessions for server and client, with another server console for observation if needed. Create a fresh directory per endpoint/run. In a new Bash shell on each VM:

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") && cd "$LAB_DIR" && export LAB_DIR
```

Confirm the command succeeded and that `pwd` is the intended private directory before any file writes. Do not rerun a redirection into an existing valuable file. Only sanitized test results may be shared. Set endpoint variables by entering values obtained from the verified inventory, not copying the diagram:

```bash
read -r -p 'Verified authorized server IPv4 address: ' LAB_SERVER
read -r -p 'Verified authorized client IPv4 address: ' LAB_CLIENT
LAB_PORT=5201
printf 'Server=%s Client=%s Port=%s\n' "$LAB_SERVER" "$LAB_CLIENT" "$LAB_PORT"
```

Both ends must use the same verified values, and the port must match the authorization record. Empty variables, ambiguous addresses, hostnames or mismatches are stop conditions. The prompts do not validate authorization automatically; manually compare to the approved inventory before continuing. Never use these commands against an unknown address. Confirm the following on both ends:

```bash
ip -br link
ip -br addr
ip route show
```

On the client, inspect route selection toward the verified server; on the server inspect route selection toward the verified client. These commands query the kernel, not the remote host:

```bash
# Client console only
ip route get "$LAB_SERVER" from "$LAB_CLIENT"
```

```bash
# Server console only
ip route get "$LAB_CLIENT" from "$LAB_SERVER"
ss -ltn "sport = :$LAB_PORT"
ss -lun "sport = :$LAB_PORT"
```

Ensure the addresses actually belong to the corresponding local interfaces, route uses the intended lab NIC, and no existing TCP or UDP listener occupies the chosen port (including wildcard binding). No route entry guarantees delivery; inspect hypervisor network configuration and approved firewall baseline independently. `ss` may return zero even with no matching sockets, so read the result and compare with known state. If another process owns the port, stop and request an approved alternative port, not process termination. On each endpoint record tool versions, UTC (`date -u +'%FT%TZ'`), lab labels, CPU/guest allocation and any background load visible through permitted local monitoring. If a resource check is unavailable, document the limitation; do not proceed with uncertain safety headroom.

Optional baseline ping: only when explicitly approved and supported, use `ping -c 3 -W 1 "$LAB_SERVER"` from the verified client (iputils flags; check local manual). This is at most three Echo Requests, no sweep. If permission fails, mark ICMP pending; if replies are missing, investigate but do not infer the host is down. Use lesson 31 for RTT interpretation. Do not use ping as permission to proceed with an otherwise unapproved benchmark.

## 9. Guided TCP experiment — normal direction

**Prediction:** With a healthy isolated path and enough endpoint resources, the receiver rate may approach the configured 5 Mbit/s target. A five-second test should yield roughly 3.125 MB of test data. The actual values, retransmissions and endpoint durations are observations to collect, not promised outputs. Test only after admission and preparation. Each command below is a foreground process; use the corresponding VM console. Ensure the shell variables have been set independently in that console from verified inventory. Abort if any are unset or not authorized.

### 9.1 Start the private one-off server

On the server console (keep it visible):

```bash
timeout -k 2s 30s iperf3 -s -4 -B "$LAB_SERVER" -p "$LAB_PORT" -1 -i 1
server_rc=$?
printf 'server exit=%s\n' "$server_rc"
```

This binds to the private server address rather than all addresses; no persistent daemon or systemd configuration is needed. The 30-second lifetime includes time waiting for the client. The server may print a listening message. On the second server console, set `LAB_PORT` to the verified port, then inspect:

```bash
ss -ltn "sport = :$LAB_PORT"
```

Expected: a TCP listening row with the exact approved local address and port; reject a wildcard or unexpected address. If ready, notify the client operator immediately. Do not use another network probe to check readiness; the one-off server is waiting for the intended iperf3 client. If startup fails, stop, inspect the error and existing listener, and do not change policy.

### 9.2 Run one bounded client trial

On the client console, after confirming server readiness and the installed manual's TCP pacing support:

```bash
timeout -k 2s 12s iperf3 -c "$LAB_SERVER" -4 -B "$LAB_CLIENT" \
  -p "$LAB_PORT" -t 5 -b 5M -P 1 -i 1
client_rc=$?
printf 'client exit=%s\n' "$client_rc"
```

`-c` selects the remote server. `-B` selects the verified local source address. `-t` selects duration, `-b` selects the target data rate and `-P` keeps one data stream. No real artifact is transmitted. Do not retry automatically or remove the rate option if a test fails. If the control connection fails, check the baseline listener, addressing, route and approved policy first. If unexpected results occur, stop both owned foreground processes and verify cleanup.

Record the interval report and both final summary rows, actual sender/receiver durations, bytes/transfer, bitrates and sender retransmissions if shown. Also record the exit status from each console. Compare to the expected target and data budget, not the exact illustrative numbers in section 12. For a successful trial, perform cleanup checks in section 16 before preparing another trial.

## 10. Guided UDP experiment — controlled offered load

A UDP test has a different meaning from TCP: it can offer datagrams at a target rate even if some are not delivered. The receiver's loss and jitter fields help characterize this specific sample. It is not an unrestricted network stress test. Re-admit the UDP flow (TCP control and UDP data) and verify a path MTU that can accommodate the selected 1000-byte test payload with headers. No policy changes in this lesson. If the flow is not already authorized, use the paper exercise.

Start a **fresh** server using the exact one-off server command from section 9.1. The server does not require `-u`; the client negotiates UDP mode. Inspect the listener first. On the client, run:

```bash
timeout -k 2s 12s iperf3 -c "$LAB_SERVER" -4 -B "$LAB_CLIENT" \
  -p "$LAB_PORT" -u -t 5 -b 2M -P 1 -l 1000 -i 1
client_rc=$?
printf 'client exit=%s\n' "$client_rc"
```

Keep `-u`, `-b 2M`, `-P 1`, `-t 5` and the external timeout. The initial TCP listener is not evidence that UDP data can pass. During the short data phase, additional sockets may be visible, but a UDP listener need not be present before negotiation. If observing them, use scoped `ss` commands only on the owned test port. Do not extend the test to catch a missed observation.

Record sender rate, receiver rate, actual durations, receiver lost/total datagrams, percentage, jitter with units, and any out-of-order indications. If no receiver summary is available, mark delivery/loss evidence incomplete; do not use sender statistics to replace it. A tool-reported zero loss is limited to that test population, direction and observation interval. Unexpected loss, resource pressure or large rate deviation is a reason to stop and investigate. Do not raise the rate to reproduce an error.

## 11. Reverse-direction testing and server-side safeguards

In normal mode, A initiates control and sends test data to B. In reverse mode, A still initiates control but B sends test data toward A. The endpoint roles change for data, not the initial client/server designation. This distinction matters when comparing upload and download behavior, guest resource allocations or asymmetric network policies. A reverse test is a separate experiment; do not use simultaneous bidirectional mode.

After verifying section 16 cleanup and explicitly approving the reverse data path, start a fresh server using section 9.1, then execute on the client only:

```bash
timeout -k 2s 12s iperf3 -c "$LAB_SERVER" -4 -B "$LAB_CLIENT" \
  -p "$LAB_PORT" -R -t 5 -b 5M -P 1 -i 1
client_rc=$?
printf 'reverse client exit=%s\n' "$client_rc"
```

Confirm the final sender is B and the receiver is A; the client console may display both perspectives. TCP retransmission counts, when present, refer to the data sender, which is now B. Do not label it a client-side retransmission count merely because it appears in client output. If reverse is not approved or the path cannot be safely bounded on both endpoints, skip it and draw the architecture on paper. Reverse UDP exists, but this lesson does not require it; do not add another experiment to the session budget without explicit approval.

### Additional server-side defense in depth (awareness only)

Some versions provide `--server-bitrate-limit` and `--server-max-duration`. These can reject/abort tests according to negotiated settings or measured averages, and supported duration constraints. Consult the exact installed release before considering them. They are not absolute instantaneous rate limiters, and a threshold equal to the target might abort a legitimate trial because of short-run variation. An instructor can choose approved limits with headroom and evaluate compatibility in a separate recoverable exercise. Do not substitute them for isolated topology, client pacing, one-stream limit, external deadlines and console access. Ordinary iperf3 operation does not imply SSH authentication or encrypted payload protection; never expose the test listener to untrusted clients.

## 12. Reading TCP and UDP reports correctly

### 12.1 TCP sample — illustrative, not captured output

The following normalized example deliberately uses exact decimal byte counts rather than version-specific rounded KByte/MByte display. It is not a literal recording of iperf3 output. The sender's report and receiver's report are summaries of their respective views of the same test, not two independent transfers.

| Role | Interval (s) | Test bytes | Rate (Mbit/s) | Retransmissions |
|---|---:|---:|---:|---:|
| Sender | 0–5.00 | 3,100,000 | 4.960 | 2 |
| Receiver | 0–5.02 | 3,090,000 | 4.9243 (approx.) | Not reported |

Calculate the sender rate: `3,100,000 × 8 / 5 / 1,000,000 = 4.96 Mbit/s`. The receiver rate uses its own duration: `3,090,000 × 8 / 5.02 / 1,000,000 ≈ 4.9243 Mbit/s`. Do not silently use the sender's interval as the receiver's denominator. In actual output the summary may use a different precision or binary byte units; do not try to recover exact byte counts from rounded display values. JSON reports can provide exact underlying counts when supported.

The sender rate is close to its requested target. The receiver rate is slightly lower. This is not proof of lost TCP application bytes or a broken cable: endpoint counting windows, queued bytes at test termination and differences in report completion can matter. Record an incomplete or failed test as such. TCP's reliable-stream semantics do not imply that everything accepted by the sender's kernel necessarily reaches the receiving process before an interrupted test ends. The `Retr` value, if available, reflects TCP retransmission statistics reported on the sending side; the field depends on OS support and version. It is not a unique count of lost physical packets. A receiver row may omit it. Do not convert missing fields to zero.

Some TCP interval reports contain `Cwnd`. The congestion window concerns the amount of data permitted in flight by congestion control; it is not the physical interface bandwidth. Do not change it based on one short sample. See lesson 31 for the conceptual relationship between RTT, flight size and throughput.

When reading a real report, find the stream ID (a tool-local identifier), interval in seconds, transferred amount, bitrate, and final `sender`/`receiver` labels. If results use K/M/G units, distinguish bytes from bits and check the installed tool's unit convention. Do not add the final summary to the interval rows: the summary already represents the run. Do not assume all intervals have exactly one-second duration. If calculating a combined rate, divide total bytes by total measured time rather than taking an unweighted mean of differently sized intervals.

### 12.2 UDP sample — illustrative, not captured output

Assume 1250 equal-size UDP test payloads of 1000 bytes each, no duplicates, no late arrivals or reordering, with equal five-second accounting intervals. The receiver misses five datagrams. These simplified assumptions make the calculations transparent; actual tool estimates use sequencing and receiver observations, and sender/receiver durations may differ.

| Role | Duration (s) | Bytes | Rate (Mbit/s) | Lost/total | Jitter |
|---|---:|---:|---:|---:|---:|
| Sender | 5.00 | 1,250,000 | 2.000 | Not used for delivery proof | Not applicable |
| Receiver | 5.00 | 1,245,000 | 1.992 | 5/1250 | 0.350 ms (assumed) |

Worked steps:

```text
Received datagrams = 1250 - 5 = 1245
Receiver bytes    = 1245 × 1000 = 1,245,000 B
Receiver rate     = 1,245,000 × 8 / 5 = 1,992,000 bit/s
Loss percent      = 5 / 1250 × 100 = 0.4%
```

An actual `Lost/Total Datagrams` receiver field uses the tool's accounting of the test population. Interpret its denominator and reported out-of-order/duplicate behavior in context; do not subtract two independently rounded byte totals to reconstruct a precise packet count. If the denominator is zero or a report is absent, loss is undefined or unavailable, not zero. Five missing datagrams in this hypothetical test do not identify a drop location. Sender scheduling, receiver buffer overflow, firewall behavior, virtual NIC handling, path loss and test termination may require separate evidence.

Jitter is an estimate of variation in packet transit timing. iperf3's UDP jitter calculation follows the familiar smoothed interarrival variation approach: changes in transit time between successive observations affect a running estimate. It is not the arithmetic mean of latency, the maximum of RTT samples, or a guaranteed audio/video experience metric. The basic idea can be illustrated with relative transit times of 10, 12 and 11 ms. Starting with a jitter estimate of zero, the absolute changes are 2 and 1 ms; using an illustrative smoothing weight of 1/16 gives `J1 = 0 + 2/16 = 0.125 ms`, `J2 = 0.125 + (1 - 0.125)/16 = 0.1796875 ms`. This is a theoretical example of the estimator, not a reconstruction of the assumed 0.350 ms report. Constant clock offset can cancel in differences, but clock drift, scheduling and timestamping behavior can affect measurements. Do not use jitter to infer one-way latency; a proper one-way delay measurement needs suitable timing and clock evidence.

### 12.3 Which result is better?

Suppose a five-second TCP test achieves 4.9 Mbit/s while the UDP test achieves 1.99 Mbit/s. TCP is not necessarily more efficient: the offered rates differ intentionally. The useful comparisons are between TCP runs with the same cap and direction, or between UDP runs with the same offered load, duration, datagram size and direction. Compare resource and timing conditions too. Protocol-specific metrics answer different questions. Do not combine TCP `Retr` and UDP loss percentages as if they measured the same population.

## 13. Repeatable measurement and baseline comparison

A baseline is a recorded set of observations under a defined condition, not the best result ever observed. Begin with a question such as: "Can this private path deliver a single TCP stream close to the agreed target during a five-second trial while leaving other resources unaffected?" Then define the protocol, data direction, target, duration, stream count, endpoints and version before starting. Do not change them mid-experiment.

An example admitted session uses two normal TCP trials, two UDP trials and up to two optional reverse TCP trials. This meets the proposed six-attempt session maximum if all complete. Failed attempts consume the same session budget; re-admission does not reset it. If repeating a single matched scenario three times, reduce other trials accordingly. Pause between tests until both test processes have ended, sockets and resources return to baseline, and the next trial is explicitly admitted. Do not automatically repeat a failed or abnormal trial. Record all attempted runs, even if invalid, rather than discarding low measurements to report a favorable average. If the plan ends early, report the missing data.

Keep these conditions fixed for matched comparisons:

- Same endpoints and network namespace, IP family, route, NIC and virtual switch.
- Same iperf3 versions, protocol, data direction, duration, target rate, stream count and, for UDP, payload length.
- Comparable CPU/memory allocation, background workload and sampling conditions. Record any changes or known resource pressure.
- Same timing basis and unit definitions; store actual interval durations rather than assuming the requested time exactly equals the reported time.
- Same acceptance and stop rules, including handling of missing receiver reports, nonzero exit statuses and unexpected traffic.

Example of a **synthetic matched TCP baseline** (not a benchmark):

| Trial | Receiver rate (Mbit/s) | Sender retransmissions | Notes |
|---|---:|---:|---|
| T1 | 4.90 | 0 | Assumed normal condition |
| T2 | 4.84 | 1 | Assumed normal condition |
| T3 | 4.96 | 0 | Assumed normal condition |

Mean receiver rate = `(4.90 + 4.84 + 4.96)/3 = 4.90 Mbit/s`. Median = 4.90 Mbit/s. Range = `4.96 - 4.84 = 0.12 Mbit/s`. These summarize only three illustrative observations. No statistical confidence claim follows. If a later matched synthetic run reports 4.41 Mbit/s, the relative change from the baseline mean is `(4.41 - 4.90)/4.90 × 100 = -10%`. This would justify investigation, not a conclusion that the physical link degraded by 10%. A cap-limited baseline cannot detect capacity changes that still leave ample capacity above the cap. Avoid universal pass criteria such as "95% is always good"; use a preapproved expectation for the lab and investigate deviations without raising load.

## 14. Endpoint resources, troubleshooting and engineering trade-offs

Throughput is an end-to-end property of the tested transport and workload. A guest may have a fast virtual NIC but receive few CPU scheduling opportunities; the apparent link speed is not a guarantee of a physical path. Sender buffer production, receiver processing, TCP flow/congestion control, route and MTU, virtual-switch scheduling, host CPU contention and hypervisor configuration can all influence measured results. A real artifact transfer adds disk reads/writes, checksums, SSH encryption, application buffering and file-system metadata overhead. A production AI API adds request queues, model loading, GPU compute, batching and other dependencies. None is measured directly by a synthetic stream.

| Observation | Competing explanations | Safe next evidence |
|---|---|---|
| No server listening row | Process not started, wrong address, port conflict, incorrect namespace | Local console message, exact bind address and `ss` filter. |
| Control connection refused or timed out | Absent listener, reject/drop, wrong route, wrong host, overloaded endpoint | Compare approved inventory, route lookup, server socket and existing policy. Do not scan or broaden access. |
| Control succeeds; UDP receiver gets little/no data | UDP data flow not permitted, MTU issue, endpoint pressure, test setup mismatch | Inspect negotiated protocol and permitted flow, receiver summary and local resource evidence. Stop the trial. |
| Sender and receiver reports differ | Accounting intervals, buffered/in-flight data, incomplete result exchange | Compare full final summaries and statuses on both endpoints; do not assume physical loss. |
| TCP throughput well below target | CPU/scheduling, path limitation, receive window, loss recovery, short test | Correlate same-direction socket metrics, resource baseline and approved path observations. |
| Retransmissions reported | Inferred loss, reordering, spurious recovery, endpoint/path issues | Compare sender TCP evidence and relevant counters, then plan separate approved diagnostics. |
| UDP loss or jitter rises | Path queue/drop, receiver buffer pressure, VM scheduling, timing variation | Stop; preserve receiver data, compare offered and observed rates, inspect endpoint resources. |
| Reverse result lower than normal | Asymmetric path or host roles, firewall/policy, different scheduling | Verify sender identity and directional policies, repeat only a matched admitted run after review. |
| Result absent or JSON incomplete | Interrupted test, timeout, incompatible release, result exchange failure | Read both statuses and errors; mark incomplete. Do not fabricate missing values. |

Use only permitted read-only inspection in the lab. For an active test, a separate authorized console may query `ss -tin` scoped to the known port and direction (see lesson 31). `ip -s link show dev INTERFACE` can provide interface counter observations; substitute only the inventoried private NIC. Read twice with recorded timestamps if comparing deltas. Link counters may include control traffic, unrelated lab activity and offload effects; they cannot isolate iperf3 without a controlled measurement design. CPU and memory observations from approved local tools are supporting context, not a definitive cause. Do not collect unrelated process command lines or broad logs. If you lack a reliable resource observation, record uncertainty instead of guessing.

Engineering trade-offs:

- Short trials limit impact but startup/teardown and transient scheduling may dominate results. Longer trials require a different authorization and resource plan; do not lengthen these examples.
- Low target rates reduce risk and can test sustained delivery at a chosen load, but do not establish maximum available capacity.
- Multiple streams can improve utilization in some systems, yet change CPU/concurrency and fairness behavior. iperf3 releases from 3.16 can use a thread per stream; older versions were single-threaded for test streams. Keep one stream here regardless of release.
- UDP reveals sample loss and delay variation under offered load, but has no TCP-style congestion feedback. This is why the UDP cap is lower and stopping on unexpected loss matters.
- Virtualization makes isolation inexpensive but adds scheduling and virtual-network effects. Loopback, VM-to-VM and physical-path tests are not comparable capacity measurements.
- Raw text is easy to read but can be rounded. JSON may improve automation and precision but requires schema checks and privacy controls. Do not treat parsing success as measurement success.

Native Linux and full VMs are preferred. WSL may share or mirror host networking and apply Windows/Hyper-V controls; containers may share host namespaces or have different virtual paths, caps and visibility. Do not benchmark them unless isolation and authorization are independently verified. Restricted sandboxes may lack socket privileges or tools. Never grant elevated capabilities or disable the host firewall just to get a result. No paid resource or additional hardware is required; use synthetic data when a suitable lab is absent.

## 15. Guided fallback and structured-result verification

If iperf3 or an authorized VM pair is unavailable, complete the paper calculations above and this local data-processing exercise. It does not create a listener or send traffic. It teaches you how to retain the difference between configuration, observations and status. Reuse the structured-data principles of module 03; this is a normalized learning schema, **not** iperf3's native `-J` schema.

In a fresh private workspace created as in section 8, create the following synthetic record once. Do not overwrite a previous file:

```bash
(
  set -o noclobber
  cat > simulated-udp.json <<'JSON'
{
  "evidence_kind": "simulated",
  "protocol": "UDP",
  "direction": "client-to-server",
  "target_bps": 2000000,
  "duration_s": 5,
  "streams": 1,
  "datagram_bytes": 1000,
  "sent_datagrams": 1250,
  "received_datagrams": 1245,
  "receiver_bytes": 1245000,
  "receiver_jitter_ms": 0.35
}
JSON
)
```

Inspect the record. If `jq` is installed, validate exactly one JSON object, the simulated classification and the internally consistent simplified counts. This check deliberately assumes no duplicates, late arrivals or reordering. It is not a native iperf3 parser, nor does it declare an actual run valid. Use the local manual for jq if needed.

```bash
jq -es '
  length == 1 and
  (.[0] |
    type == "object" and
    .evidence_kind == "simulated" and .protocol == "UDP" and
    .direction == "client-to-server" and .streams == 1 and
    .target_bps == 2000000 and .duration_s == 5 and .datagram_bytes == 1000 and
    (.sent_datagrams | type == "number" and . > 0 and . == floor) and
    (.received_datagrams | type == "number" and . >= 0 and . == floor) and
    (.received_datagrams <= .sent_datagrams) and
    (.receiver_bytes == .received_datagrams * .datagram_bytes) and
    (.receiver_jitter_ms | type == "number" and . >= 0))
' simulated-udp.json >/dev/null
validation_rc=$?
printf 'validation exit=%s\n' "$validation_rc"
```

Only after a successful validation, calculate the normalized metrics:

```bash
jq '{evidence_kind,
     receiver_mbit_s: (.receiver_bytes * 8 / .duration_s / 1000000),
     loss_percent: ((.sent_datagrams - .received_datagrams) / .sent_datagrams * 100),
     jitter_ms: .receiver_jitter_ms}' simulated-udp.json
```

Expected theoretical values: `receiver_mbit_s = 1.992`, `loss_percent = 0.4`, `jitter_ms = 0.35` (floating-point display may vary). The last number is an assumed input, not a calculated jitter measurement. If jq is unavailable, work through section 12 by hand. The classification stays simulated in every output and record. As a guided negative case, create a separate copy in a new private file with `received_datagrams` greater than `sent_datagrams`; run the same validation with that filename. It should return nonzero because the simplified model's constraints are violated. Do not calculate loss on invalid or missing records. This teaches input validation, not the assertion that actual networks cannot duplicate or reorder datagrams.

### Optional native JSON output awareness

On compatible versions, an instructor can replace the text client report in one already-admitted trial with `-J` while preserving every other safety flag, and save output to a new private file using `noclobber`. This replaces a trial; it is not an extra run. Native report fields vary by protocol, direction, version, platform and completion; inspect exact schema and error fields. Do not hard-code a generic `end.sum` as if it always represents the receiver or interpret missing metrics as zero. Retain exit statuses and separate server-side evidence. No native JSON report is required when the tool is unavailable. The normalized example above is intentionally independent of native schema.

## 16. Cleanup, recovery and independent verification

After each run, confirm both foreground commands finished and record both exit statuses. If the client timed out or the server is still running, stop only your own foreground process with Ctrl-C at the appropriate console or allow the approved external timeout and termination grace to finish. If it cannot be stopped normally, use the approved VM console/recovery procedure; do not kill all iperf3 processes or terminate an unidentified PID. No persistent service, firewall rule or route was created by the exercise. Do not reset network settings or flush firewall rules.

On the server, after the process has exited, inspect the owned test port. On the client check any remaining connections associated with the test port; interpret rows by local/peer endpoint and state. These observational checks do not generate network traffic:

```bash
# Server console, with verified LAB_PORT
ss -ltn "sport = :$LAB_PORT"
ss -lun "sport = :$LAB_PORT"
ss -tan "( sport = :$LAB_PORT or dport = :$LAB_PORT )"
```

```bash
# Client console, with verified LAB_PORT
ss -tan "( sport = :$LAB_PORT or dport = :$LAB_PORT )"
ss -uan "( sport = :$LAB_PORT or dport = :$LAB_PORT )"
```

Expected: no new test listener remains on either endpoint, no owned active test connection persists, and no owned UDP test socket remains. Check UDP sockets on the server with the same `ss -uan` filter if needed. TCP TIME-WAIT may remain normally after closure; it is not proof of a running server. Socket filters may match preexisting connections; correlate with the recorded baseline before drawing conclusions. Check consoles and resource baseline. No port should be exposed beyond the approved scope. If unexpected listeners or processes remain, stop further activity and escalate. Re-verify management access if relevant using the previously approved mechanism; do not use an existing session as proof a fresh connection works.

Optional negative control: after cleanup, if explicitly authorized and the server port is verified unused, perform one bounded connection attempt using the same TCP client command in section 9.2 against the stopped server. Do not start a server. Expect a nonzero client result with no completed data phase. A refused/timeout result is consistent with failed control setup; it does not establish a firewall cause. If a test unexpectedly starts, stop immediately and investigate the unplanned listener. This is a negative connectivity exercise, not a required bandwidth trial. No automatic retry.

Store only redacted summaries and the evidence record in your private workspace. Do not publish raw endpoint identities, unrelated socket output, account data or real credentials. Remove only your own clearly identified temporary synthetic files after assessment according to lab retention policy; inspect paths first, do not use recursive deletion on an uncertain directory. If an earlier separately approved setup changed firewall or VM configuration, its owner must follow that setup's exact rollback and verify restoration. The lesson itself requires no such changes. Shut down or return disposable VMs to their approved baseline when finished.

## 17. Independent exercises — attempt before requesting solutions

Complete these without copying the guided examples. Record your reasoning and show calculations with units. Live work is conditional on admission and the remaining trial budget; paper work never requires running the hypothetical settings.

1. Draw normal TCP, normal UDP and reverse TCP architectures. Mark the initiator of the control connection, data sender, receiver and the server's listening port. Explain why a TCP-only firewall allowance cannot prove that UDP data will pass.
2. Given a hypothetical data stream of 4 Mbit/s for five seconds, calculate the target payload in bytes, decimal MB and binary MiB. Explain why this is not the physical wire-byte count.
3. A colleague proposes two 5 Mbit/s streams for five seconds. On paper calculate the requested aggregate rate and approximate payload, then identify which safety and comparison rules this violates. Do not run it.
4. A TCP receiver reports 2,875,000 bytes in 5.10 seconds; the sender reports 2,950,000 bytes in five seconds and three retransmissions. Compute both rates and explain at least two reasons the difference is not proof of exactly 75,000 lost application bytes.
5. For a synthetic UDP sample of 1200 expected datagrams with 1182 received, each 1000 bytes, and 5.02 seconds receiver duration, calculate loss percentage and receiver throughput. State simplifying assumptions and what cannot be inferred from the counts.
6. Explain why 0.8 ms UDP jitter cannot be compared directly with 20 ms ping RTT. Describe appropriate evidence for one-way delay.
7. A one-off server disappears after someone performs `nc -z` as a readiness probe. Explain a plausible reason and design an observation-only readiness check.
8. In reverse TCP mode the client report includes a sender retransmission count. Identify which endpoint produced the data and propose two competing explanations for a lower reverse rate.
9. Three matched synthetic receiver rates are 4.8, 4.7 and 4.9 Mbit/s. Calculate mean, median and range. A later run differs in UDP datagram size and protocol; explain why it is not a matched baseline comparison.
10. Modify the normalized simulated JSON to include a missing receiver field or invalid classification, in a fresh file. Predict the validation result, test if jq is available, and record the actual exit status separately from the simulation data.
11. Design a six-trial-or-fewer plan for the authorized VM pair, showing exact protocol, direction, rate, duration, stream count, expected traffic budget, negative case and stop conditions. If admitted, execute a matched repeat not already performed and preserve all results. If unavailable, mark live competency pending; do not use external hosts.
12. A real 100 MB model artifact transfers at 1 MB/s while a capped synthetic TCP trial achieved 4.9 Mbit/s. Convert both to comparable units and explain why the results alone cannot identify the bottleneck or establish maximum network capacity. Specify independent checks for file integrity and application/resource behavior.

## 18. Evidence record and lesson mastery gate

Use one record per actual or simulated run. A simulated result with a successful jq check is still simulated network evidence; only the jq execution is an actual observation. Separate configuration, expected outcome, actual output, hypothesis and verified conclusion.

```text
Run ID / UTC / evidence kind (actual | simulated | theoretical | pending):
Authorization owner / approved hosts, port, direction and resource cap:
OS / kernel / iperf3 versions / network namespace / isolation evidence:
Client / server / data sender / data receiver (redacted labels):
Protocol / IP family / target rate / duration / streams / UDP payload size:
Preflight route, listener and firewall evidence / resource baseline:
Exact redacted commands / planned payload budget / expected outcome:
Client and server exit statuses / completion or error:
Actual sender bytes, duration and bitrate / actual receiver equivalents:
TCP sender retransmission count or unavailable / UDP receiver loss denominator,
percentage, jitter units and out-of-order notes (as applicable):
Matched baseline statistics and differences / units and rounding assumptions:
Corroborating evidence / competing hypotheses / unresolved limitations:
Stop condition if triggered / both process termination and socket cleanup:
Data retention and redaction / recovery status / practical gate status:
```

Proposed acceptance gate (instructional design, not a numerical grading rule from the roadmap):

- Explain control versus data channels, TCP versus UDP, and sender/receiver direction without notes; identify the default port and why one-off readiness is checked locally.
- Calculate target volume, aggregate per-stream rates, receiver throughput and UDP sample loss independently; define jitter and explain its limits.
- In an admitted environment, demonstrate a bounded normal TCP trial and an independent matched repeat, a controlled UDP trial with receiver metrics and appropriate repeat if safe, and reverse-direction testing where approved. Record both endpoint statuses, actual metrics, safety limits and cleanup. No minimum target achievement or zero loss requirement substitutes for valid evidence. Unexpected results must be investigated without increasing load. If a required capability is unavailable, mark that live competency pending and use the paper fallback.
- Interpret actual sender/receiver metrics (or explicitly absent fields), compare matched runs, distinguish measured throughput from capacity and actual artifact goodput, and identify at least two plausible hypotheses with safe corroborating checks.
- Independently complete the exercises, respect resource limits, avoid external systems, preserve existing security and verify no owned listener remains. An unauthorized or uncontrolled test fails the safety gate regardless of throughput. Reading, simulated results or a successful shell command alone do not establish live performance-testing mastery.

## 19. Next learning steps

Next study [33 — network namespaces and container networking awareness](33-network-namespaces-and-container-networking-awareness.md). It explains how separate network stacks, virtual interfaces and container paths change the meaning of local observations. Reuse this lesson's safety caps and measurement records in [Lab 08 — controlled network latency and packet capture lab](../Labs/08-controlled-network-latency-and-packet-capture-lab.md) and [Project 03 — AI API connectivity and remote service diagnostics runbook](../Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md). These future files may not yet exist. Later Linux performance-monitoring and troubleshooting studies expand CPU, memory, storage and network bottleneck analysis; later DevOps, data engineering and ML systems studies own sustained capacity engineering, production observability and distributed workload optimization.

**Core takeaway:** iperf3 measures a controlled transport workload under specific conditions. Authorize and bound both endpoints, interpret each role and measurement interval correctly, compare matched trials, and verify cleanup. Do not confuse a configured bitrate, an observed throughput, a physical capacity or a real application outcome.
