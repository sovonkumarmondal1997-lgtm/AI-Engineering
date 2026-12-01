# 14 — Services, Daemons and Background Jobs

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `14-services-daemons-and-background-jobs.md`  
**Lesson:** L14 — Service roles, supervision and lifecycle evidence  
**Version:** 1.0 — instructional-design baseline  
**Module outcome:** O06; supports O02, O07 and O10.

## 1. Introduction and purpose

Imagine that an AI application accepts a document, stores it and schedules a worker to extract text. The person using the application closes their browser. The extraction worker may still need to finish the job. A database may need to answer requests from other applications, and a manager may need to start a replacement worker if the original fails. None of these activities requires a visible desktop window. They still use the CPU, memory and operating-system interfaces discussed in previous lessons.

A **service** provides a function to a client, application or system. A **daemon** traditionally means a background service process in Unix-like environments. A **background job** describes work not occupying the foreground interaction; it might simply finish once and never run again. These labels describe a role, a way of interacting with a task or how it is managed. They do not introduce a new type of CPU instruction or a special execution mode.

The distinction matters because production software must be operated as well as developed. If an inference worker exits, someone or something must decide whether it should start again. If a service is present in a monitoring tool but clients cannot obtain results, a process ID by itself cannot explain the failure. If an important system daemon is mostly asleep, its low CPU usage does not make it unimportant or safe to stop.

### 1.1 Learning objectives

By the end of the lesson, independently demonstrate that you can:

1. Distinguish services, daemons, foreground applications, background jobs, service definitions and service managers.
2. Explain startup, on-demand activation, supervision, status collection, restart decisions and normal completion using a conceptual lifecycle.
3. Draw the relationship between a manager, a service definition, a process instance, its threads and the service's clients.
4. Compare systemd, launchd and the Windows Service Control Manager without treating their interfaces, policies or states as identical.
5. Calculate elapsed startup time, restart delay and the lower bound on an availability gap from a specified event trace.
6. Distinguish process existence, manager state, readiness, client-visible availability and recovery of previously accepted work.
7. Classify the six required role examples, form evidence-based incident hypotheses and produce a safe read-only observation or supplied SAMPLE record.

### 1.2 Scope and depth

| Depth | Competence |
|---|---|
| M — Master independently | Role distinctions, service-to-process relationships, lifecycle, restart versus recovery, identity, safe observation and six-example classification |
| I — Introductory awareness | Demand activation, dependencies, configurable restart policy, startup/readiness, health checks and restart-loop risks |
| D — Defer implementation | Service-unit and property-list authoring, systemctl/launchctl/SCM administration, service accounts and hardening, log inspection and operational runbooks, orchestration configuration |

No installation, account, privileged access, network connection, live service creation, process-control command or production system access is required. Paper and a calculator are sufficient. Do not start, stop, restart, suspend, reconfigure or probe a service for this lesson. Optional live work is strictly read-only and limited by section 9. Evidence labels: MODEL = simplified architecture or assumptions; SAMPLE = fictional inputs; CALC = derivation; FACT = documented behavior under its platform context; OBS = your dated authorized observation; UNKNOWN = not established; DESIGN = a proposed learning or engineering choice. Sample data must never be relabelled as a measurement.

## 2. Prerequisites and foundational recall

| Prerequisite | What to recall |
|---|---|
| Module 00 | Authorization, safe lab limits, independent 0–2 mastery scale and evidence handling |
| Module 07 | Firmware, bootloader, kernel initialization, and handoff to system initialization/service startup |
| L03–04 | User and kernel privilege, controlled OS interfaces, resource access |
| L05–06 | Program versus process, scoped and reusable PID, exit and status collection |
| L07–08 | Threads, resource sharing, runnable/running/blocked execution and scheduling |
| L11–12 | Shared state consistency, locks, IPC endpoint lifetime and communication errors |
| L13 | Cooperative shutdown, cleanup, result verification and limits of forced termination |

Recall without notes: Is an executable file a running process? Can a process exist without a window? Can a sleeping thread be useful? Can a PID be reused? Does code 0 prove correct and durable results? Does being able to see a process give you authority to control it?

**Recall key:** No; yes; yes, it may await work; yes; no; no. If any answer is unclear, return to [05-programs-executables-processes-and-process-identifiers.md](05-programs-executables-processes-and-process-identifiers.md), [06-process-creation-lifecycle-and-exit-status.md](06-process-creation-lifecycle-and-exit-status.md), [07-threads-and-process-resource-sharing.md](07-threads-and-process-resource-sharing.md), [08-process-states-scheduling-and-context-switches.md](08-process-states-scheduling-and-context-switches.md) and [13-signals-and-graceful-termination.md](13-signals-and-graceful-termination.md). Do not treat a process manager as the CPU scheduler: the first manages a lifecycle at the software level; the second decides which eligible execution contexts receive CPU time.

## 3. The role of a process

### 3.1 Distinguish the terms before examining an operating system

| Term | Meaning | Example | Not implied |
|---|---|---|---|
| Program | Instructions/data represented in storage or another executable representation | Worker executable | Currently executing |
| Process | OS-managed execution environment with resources and execution threads | A worker instance | Exactly one window or one service |
| Thread | An execution stream within a process | Request-processing thread | Independent address space |
| Service | Function made available to clients or the system; in service-manager terminology also a managed logical entity | Database query service | Continuous execution, public network access or administrator privileges |
| Daemon | Traditionally a Unix-like background service process | On-demand local worker daemon | Root account, eternal lifetime or a specific implementation |
| Background job | Work not occupying foreground interaction, often under a shell/runtime's job model | One-off conversion | Supervision, detachment or survival after logout |
| Foreground application/job | Work currently associated with foreground interaction in the applicable environment | Interactive editor or shell job | High scheduling priority or continuous CPU use |
| Service manager/supervisor | Software that manages service lifecycles according to policy | Startup manager | The kernel CPU scheduler |
| Service definition | Configuration or registration describing what and how to manage | A service-unit definition | A PID, a running process or a guarantee of readiness |

These categories may overlap. A daemon can implement a service while running as an ordinary unprivileged user. A service executable may be run interactively during development, but in production be launched under a manager. A finite task can be supervised and can itself be a managed one-shot service. A background process can be a one-off job or a long-lived worker. The correct classification depends on the **role, interaction context, lifetime policy and evidence**, not just the label. Some managed entities also represent driver services or configurations without a conventional continuously running user-space process; this lesson's principal model concerns user-space workers.

### 3.2 Foreground versus background is not CPU scheduling

In an interactive shell, foreground/background normally concerns job control and association with the controlling terminal. A job can encompass a group of cooperating processes, not just one. A desktop environment can use foreground/background informally to describe visibility and interaction; this is not necessarily the same as shell job-control semantics. A background job can consume substantial CPU or wait without using CPU. A foreground application can block on input. Neither term establishes scheduler priority or privilege. Terminal/session behavior, shell settings and the launch mechanism affect whether background work survives logout; mere background execution is not a detachment or persistence contract.

A worker called a Python daemon thread in a runtime is another distinct concept: that label is a runtime thread-lifetime property, not evidence that the thread is an operating-system service or a Unix daemon. Similarly, an AI agent is not necessarily a daemon or a launchd agent. One is an application-domain role, the others are OS/runtime terms. Use the actual environment to interpret names.

## 4. Service architecture and internal working

### 4.1 Original roadmap architecture (MODEL)

```text
startup/activation → service manager → service definition/policy
                                        ↓ launches/supervises
                                     process → thread(s)
                                        ↓ result/exit
                             policy may restart, report or stop
```

Read the arrows as logical relationships, not literal execution by a configuration file. The manager reads the definition and performs authorized launch and supervision operations through OS interfaces. The OS creates and schedules execution contexts; the definition is descriptive data. A worker does the actual service work. A result or exit event is fed into the manager's decision process if that event is tracked. A manager may have configured actions for specific failures, planned stops, successful exits, timeouts or activation requests. The diagram deliberately does not specify a universal policy or one-to-one parent process relationship.

### 4.2 Connect the control plane to the service's data path

```text
MODEL — one service, one worker instance

Management path:
 activation event ──> supervisor ──> reads policy/definition S
                          |                  (not executing code)
                          | authorized launch, tracks identity/status
                          v
                    worker P1 [thread T1, thread T2]
                          ^              |
                          |              v
Application path: client request --> IPC endpoint --> work/result --> client

OS under both paths: process creation, access checks, scheduler, memory, I/O
```

The management path decides whether and how the service should run. The application path carries work and responses. These may interact, but they are separate concerns. A manager may be reachable while the worker is unavailable; a worker may exist while its endpoint is not ready. A client may be unable to communicate because of an unrelated dependency or permission issue. A process listed in a tool proves neither successful IPC nor successful application work.

| Layer or actor | Responsibility | Evidence it can provide |
|---|---|---|
| Definition/policy | Desired launch behavior, lifecycle rules, dependencies, execution identity where applicable | Intended configuration, not actual outcome |
| Manager | Apply policy; track applicable start, exit and management state | Management events and declared service state |
| OS kernel | Resource authorization, process/thread management and CPU scheduling | OS process identity/state/counters with appropriate access |
| Worker | Initialize resources, accept or reject work, compute and report | Application-level status and results |
| Client | Invoke service and interpret response/failure | Client-visible operation evidence |
| Durable storage/dependency | Provide state or other functionality required by the worker | Separate committed state and dependency evidence |

The same logical service may have successive process instances over time or several cooperating processes at once. Conversely, Windows can host multiple services in a shared process. A service name is not the same as a PID, and an OS process name is not necessarily a service identifier. A definition can be installed but inactive. On demand, a manager can provide an activation mechanism even before a worker exists. Some one-shot definitions can report a managed active state even after the process completes, depending on platform/policy. Do not infer a specific PID from a definition or infer authority from a parent relationship.

### 4.3 What a supervisor does, step by step

1. **Know the desired policy.** A definition or registration specifies what work is managed and how activation and lifecycle outcomes should be treated. Not every possible behavior is configured.
2. **Receive a trigger.** Depending on the system, startup, user-session initialization, scheduled activation, an authorized request or an incoming demand may trigger a launch. Not every service starts at boot.
3. **Launch or activate.** The manager uses applicable OS facilities to create/activate the service process or coordinate with an existing host. Permissions, dependencies and resource availability may prevent startup.
4. **Initialize.** The worker loads code and data, prepares required resources and may wait for dependencies. Thread scheduling and I/O are still ordinary OS mechanisms. Startup is not necessarily completion of initialization.
5. **Determine status.** The manager tracks the state its interface defines. Depending on the service contract, startup completion may be inferred from process creation, executable launch, a readiness notification, one-shot completion or another documented condition.
6. **Observe outcome.** A worker may complete normally, exit unexpectedly, fail to initialize or remain alive but make no useful progress. Detection mechanisms differ; a manager does not automatically detect every application failure.
7. **Apply policy.** The manager may wait, retry, stop, report failure or leave the service inactive. A replacement process is a new identity even if it runs the same executable and gets the same numeric PID later. No policy creates extra physical CPU capacity.

This sequence is a teaching model. Real managers can support activation without a new process, one-shot execution, multiple workers, separate service states, shared hosts, failure actions, backoff and rate limiting. The exact semantics are platform-specific and depend on configuration.

### 4.4 Lifecycle versus readiness

```text
MODEL — simplified single-worker service

inactive --> starting --> initialized/ready --> serving
                |                 |               |
                +---- failure ----+---------------+
                                  v
                              exited/failed
                                  |
                       policy decision: stop/report OR wait/retry
                                  |
                                  +----> starting (new instance)

planned stop: serving --> stop admission --> resolve work --> exit --> policy
```

These are instructional labels, not exact service-manager status strings or kernel thread states. `ready` here means application-ready, not the L08 CPU-ready state. A ready-to-serve worker may have blocked threads waiting for requests. Conversely, a CPU-ready thread could be in a worker that has not finished initialization. Distinguish the two layers explicitly.

| Question | Meaning | Suitable evidence in a production context |
|---|---|---|
| Is a process alive? | Current execution identity exists | Identity-aware OS observation |
| Is the service started? | Manager's defined management state | Manager state interpreted using its contract |
| Is it ready? | Can accept work under its declared readiness criteria | Appropriate application-level readiness evidence |
| Is it healthy? | Meets a specified health contract | Authorized health evidence; may cover dependencies |
| Is it available to a particular client? | Client can obtain required operation within agreed criteria | Representative authorized operation evidence |
| Has interrupted work recovered? | Prior work is consistent, recovered or explicitly resolved | Job/result/commit evidence, not process status |

In this beginner lesson, the evidence in the right column is a conceptual description only. Do not create health requests, connect to endpoints or inspect service configurations to obtain it. If the supplied observation contains only a PID and name, the remaining fields are UNKNOWN. Never substitute assumptions about health for evidence.

## 5. Platform awareness (I)

### 5.1 Linux and Unix-like service management

Many Linux systems use **systemd** as an init and service-management system, although other managers exist. A systemd service unit describes managed execution and lifecycle behavior. Units can be activated in several ways, and manager state depends on the declared service type. Some services are long-running; one-shot jobs may finish and become inactive or retain a logical active state under their declared policy. An automatic restart rule is configurable and subject to applicable exceptions and rate limits. A clean exit need not trigger a restart. An intentional administrative stop is not the same as an unexpected failure. Avoid interpreting every unit as a persistent daemon or every PID as a unit.

### 5.2 macOS service and background management

macOS uses **launchd** to manage applicable system and user-session jobs. The traditional distinction includes system-level launch daemons and user-context launch agents. The manager can support demand activation, scheduled jobs and persistent execution depending on the job. On-demand activation can permit an idle worker to release resources until future demand. A launch agent associated with a login session is not necessarily intended to survive logout. Do not assume a background job is a launchd job just because it lacks a window. This overview uses the architectural concept; exact platform-version rules and administration are deferred.

### 5.3 Windows service management

Windows uses the **Service Control Manager (SCM)** to maintain registered services, handle startup/demand activation and track service status/control interfaces. Services have their own management contracts, and some share a host process. A logical service may therefore not have a unique executable instance of its own. A normal desktop application, scheduled task and registered Windows service are not interchangeable concepts. Recovery behavior depends on the registered configuration and failure semantics. A service can be essential even if the associated process is using little CPU at the time of observation.

| Aspect | Linux with systemd | macOS with launchd | Windows with SCM |
|---|---|---|---|
| Managed entity | Service unit and associated execution | Launch daemon or launch agent job | Registered service |
| Definition concept | Unit configuration | Job property-list concept | Service registration/configuration |
| Activation | Boot, dependency, demand or other configured trigger | Demand, startup/session or scheduled trigger | Automatic, demand or other supported trigger |
| Worker relationship | One or more associated processes, depending on unit | Job instance according to configuration | Own process or shared service process, where applicable |
| Status/recovery | Unit state, type-dependent startup and configured restart rules | Job lifecycle and activation policy | Service state and configured recovery behavior |
| What this lesson permits | Documentation and approved read-only generic observation | Approved process hierarchy view only | Approved read-only service view only |

This is a comparison of concepts, not a command-equivalence matrix. The operating system version, privileges, installed manager, session, service type and environment can change the details. Do not assume exact state equivalence among platforms. No systemctl, launchctl, SCM administration, service-control APIs, configuration dialogs or configuration file inspection are needed here. Do not copy administrative examples from documentation into a terminal.

## 6. Mathematical model and notation

### 6.1 Event times and duration

For a single-worker MODEL with one monotonic time axis measured in seconds, define:

| Symbol | Meaning | Unit |
|---|---|---|
| t_a | Activation request time | s |
| t_l | Time the worker is launched | s |
| t_r | Time the worker meets the specified readiness condition | s |
| t_f | Time of unexpected exit/failure event | s |
| t_n | Replacement process launch time | s |
| t_rr | Replacement ready time | s |
| t_x | Exit time of a particular process instance | s |

If all relevant timestamps exist and occur in the stated order, the activation-to-launch delay is `t_l − t_a`, launch-to-ready duration is `t_r − t_l`, and activation-to-ready duration is `t_r − t_a`. The elapsed lifetime of one execution instance is `t_x − t_l`; it is not CPU time. The failure-to-replacement-launch gap is `t_n − t_f`; this can include detection, policy delay and other work. The replacement's startup delay is `t_rr − t_n`. For a model with a single serving worker that became unavailable at failure and resumes availability precisely at replacement readiness, the interruption is:

$$
D_{gap} = t_{rr}-t_f = (t_n-t_f)+(t_{rr}-t_n).
$$

If readiness is unknown, only a lower bound on that gap can be calculated under the single-worker assumption:

$$
D_{gap} \ge t_n-t_f.
$$

For actual services, failure may begin before the process exits, another replica might continue serving, and a ready worker might still be unreachable to some clients. The inequality is not a universal availability statement. Specify the service boundary, redundancy assumptions and what availability means. Without these conditions, call the measured difference a **process-instance replacement gap**, not an outage.

### 6.2 Time accounting checks

For a fully specified observation window of length `H`, if every instant is classified as available or unavailable under one contract, with no unknown duration:

$$
H=T_{available}+T_{unavailable},\qquad
A_{window}=\frac{T_{available}}{H}\times100\%.
$$

Use half-open intervals `[start,end)` to avoid double-counting an event at a shared boundary. This simple time fraction is not request success rate, a long-term service-level objective or measured customer experience. If availability evidence is missing, leave the fraction UNKNOWN or state a justified bound; do not mark the unobserved duration available. Report timestamps and units. Compare like time origins; do not subtract two unsynchronized clocks or mix seconds and milliseconds without conversion. Model retry counts distinguish initial launch from subsequent replacements.

## 7. Worked scenario — original roadmap fixture (SAMPLE)

A fictional supervisor starts a worker at `t=0 s`. It exits unexpectedly at `t=12 s`. The fictional supervisor waits exactly 3 s and restarts it at `t=15 s`, with a new process identity. The replacement exits normally at `t=25 s`; the stated policy does not restart it after normal exit. The service name remains the same throughout. No real platform-specific restart policy is asserted.

| Event time (s) | Actor/identity | Event | Supported conclusion |
|---:|---|---|---|
| 0 | Manager / P1 | Initial launch | First process instance exists after launch, readiness not given |
| 12 | P1 | Unexpected exit | First execution ends; policy calls for delayed restart |
| 15 | Manager / P2 | Replacement launch | New execution identity, readiness not given |
| 25 | P2 | Normal exit | Replacement ends; no restart under given policy |

```text
Time (s):       0                 12      15                25
                |-----------------|-------|-----------------|
Worker:             P1 lifetime      none      P2 lifetime
Manager:         launch P1         wait 3 s launch P2         no retry
Availability:  UNKNOWN before exit; single-worker gap >=3 s; ready UNKNOWN
```

**Step 1 — lifetime of P1:** `12 − 0 = 12 s`.

**Step 2 — replacement launch delay:** `15 − 12 = 3 s`. This equals the declared wait because detection/other launch delays are not separately modeled.

**Step 3 — lifetime of P2:** `25 − 15 = 10 s`.

**Step 4 — elapsed span and accounting:** `25 − 0 = 25 s`, with `12 + 3 + 10 = 25 s` of exclusive model intervals. Combined process-presence time is 22 s out of 25 s, or 88%, in this single-worker model. This is **not** a demonstrated service availability percentage or CPU utilization. Threads may sleep during either lifetime and readiness is not specified.

**Step 5 — availability:** Under the roadmap's single-worker model with no alternative serving instance, the gap between exit and restart is at least 3 s. If readiness takes additional time, the interruption lasts longer. If the worker never becomes ready, availability may not resume. The data does not specify a ready time, client response, or whether prior tasks were recovered. Do not invent them. The period after t=25 is outside the stated measurement span and there is no further restart under the given policy.

**Step 6 — identity and outcome:** P1 and P2 are distinct execution instances. Even a reused numeric PID would not change that conclusion. The service name remains constant, and the manager's policy describes how to react. The normal exit at t=25 is not itself proof that durable data and interrupted work are correct (review L06 and L13).

### 7.1 Readiness variant (DESIGN/SAMPLE)

Keep the original event times. Add explicit assumptions: P1 is ready at t=2 and serves until t=12; P2 is ready at t=17 and serves until t=25. During all other instants in `[0,25)` the single-worker service is unavailable. There is no alternate replica, and availability is exactly the specified serving state. This is a separate fixture, not additional evidence for the original scenario.

| Interval (s) | Worker state | Duration (s) | Model availability |
|---|---|---:|---|
| [0,2) | P1 initializing | 2 | Unavailable |
| [2,12) | P1 ready and serving | 10 | Available |
| [12,15) | Waiting to restart | 3 | Unavailable |
| [15,17) | P2 initializing | 2 | Unavailable |
| [17,25) | P2 ready and serving | 8 | Available |

The replacement startup delay is `17 − 15 = 2 s`. Recovery of service availability takes `17 − 12 = 5 s`, not 3 s. The check is `3 + 2 = 5 s`. Available time equals `10 + 8 = 18 s`; unavailable time equals `2 + 3 + 2 = 7 s`; `18 + 7 = 25 s`. The modeled availability fraction is `18/25 × 100 = 72%`. Excluding initial startup would change the denominator and produce a different metric; do not do that silently. Prior work recovery remains UNKNOWN.

### 7.2 Contrast with a one-off conversion job

A fictional background conversion starts at t=3 s, converts one disposable input and exits normally at t=9 s. Its elapsed lifetime is `9 − 3 = 6 s`. No restart policy has been supplied. Therefore, no automatic restart can be inferred. The job may have a shell parent and no visible window; that does not imply it is supervised as a persistent service. If it were scheduled through a manager with a one-shot definition, it could still be a finite job and have additional lifecycle policy. The business purpose (convert once) and the management mechanism (shell, scheduler or service manager) are different dimensions.

## 8. Guided paper-based practical activities

### 8.1 Six required classification cards

Write one card for each example. For each, state the primary classification, whether it is a runtime process or a description/role, whether a manager is established, whether it must run continuously, and what evidence supports your answer. Use these fictional descriptions instead of inspecting real software.

| Card | Description (SAMPLE) | Your primary classification |
|---|---|---|
| 1 | Database interface available for client queries under a declared management policy | Fill |
| 2 | One-off file conversion running without occupying the user's foreground shell; no supervisor policy given | Fill |
| 3 | Startup program that launches managed worker instances and receives their lifecycle state | Fill |
| 4 | A service definition describing intended worker launch and retry behavior | Fill |
| 5 | Interactive document editor currently accepting the user's input | Fill |
| 6 | Unix-like service worker launched on demand and able to exit when idle | Fill |

**Check after your attempt:** 1 database service (a service role, possibly implemented by one or more processes); 2 background one-off job (no inherent restart or session persistence); 3 service/startup manager (manages lifecycles, not CPU scheduling); 4 service definition (configuration, not a running process); 5 foreground application (interactive role, may have background components); 6 on-demand daemon (service process whose lifecycle is demand-driven; not necessarily privileged or continuously executing). The six labels are not universally mutually exclusive, so state the primary distinction requested by the scenario.

### 8.2 Build a lifecycle with cards and a ledger

Create separate cards for the service name S, its definition, manager, P1, P2, threads, client and an application result. Put the service name and definition in a fixed management area. Move the P1 card to a running-instance area at t=0; move it to an exited area at t=12; place P2 at t=15 and exit it at t=25. Do not move P1 back to execution when P2 launches. Add readiness cards only for the variant in section 7.1. Draw a separate client request arrow and mark actual readiness UNKNOWN for the original trace. Include the return/exit event to the manager. Then add a one-off job with no restart policy. Explain why an explicit activation policy is needed before assuming another launch.

Record an independent timeline and compare your elapsed durations against section 7. The sum of the mutually exclusive worker-present and worker-absent intervals must equal the modeled window. The sum of ready and unready intervals may be computed only for the explicit readiness variant. Record CALC, assumptions and evidence IDs.

### 8.3 Incident hypothesis exercise

**SAMPLE:** The manager reports a service as started, a worker identity is listed, and the client cannot obtain a result. There are no other observations. What could explain this? Write three competing hypotheses and what evidence would distinguish each. Do not declare the cause or issue a live probe.

| Hypothesis (not a diagnosis) | Conceptual differentiating evidence, for an authorized operator later |
|---|---|
| Worker is still initializing | Application startup milestones or declared readiness status |
| Worker has not made its IPC endpoint available | Authorized endpoint/readiness information under the service contract |
| Worker is blocked waiting on a resource or dependency | Task-state evidence, dependency status and appropriately interpreted latency |
| Client cannot access a ready service due to a path/permission failure | Authorized client outcome and access/path evidence |

The process being listed alone cannot distinguish these hypotheses. Even several CPU snapshots do not prove a particular root cause. In the current module, write the hypotheses and mark missing evidence UNKNOWN. Testing these hypotheses on an actual service, including connecting to it or inspecting privileged logs, is deferred. A correct beginner response is limited and honest, not an invented diagnosis.

## 9. Safe read-only observation and equivalent supplied sample

### 9.1 Choose only one route

The required analytical exercise can be completed entirely on paper. Read [README.md](README.md), the Stage 0 safety rules and the earlier module's data protection rules before opening any monitoring tool. Choose the paper route if access is managed/restricted, if a documented role is not identifiable, if there is unusual system load, or if any of the following seven checks fails: (1) authorization; (2) OS/guest/container and available tool identified; (3) no important unsaved data at risk; (4) normal close/cleanup of the monitoring tool understood; (5) read-only view/action understood; (6) observation limits understood; (7) redaction and storage plan established.

The roadmap permits observing one documented generic background role, not inspecting arbitrary workloads. Do not record other users' workloads, process command lines, environments, raw PIDs, usernames, paths, credentials or sensitive services. No full-screen screenshot. For this exercise a generic alias is enough. Do not open configuration dialogs, edit services, open a listener, generate work, change priority/affinity or use stop/start/restart controls. No privileged tracing, debugger or administrator escalation. If you cannot identify the role without prohibited actions, record UNKNOWN and use the supplied SAMPLE to finish the gate. Use no new installation. Do not attempt to validate availability by making a request to a real service.

| Route | Allowed action | Evidence boundary |
|---|---|---|
| Windows | If already available and authorized, open Task Manager and use its read-only Services view if present; view one non-sensitive role with a documented generic description. Do not open a properties or configuration dialog or invoke service controls. | Visible service label/state only; do not assume a PID is unique to one service or that state proves readiness |
| Linux | Existing authorized read-only process monitor only; if a role can be safely recognized from documented behavior, record a generic alias; otherwise use SAMPLE. Read service-management documentation conceptually without executing administration commands. | A process row or role is not proof of configured supervision, readiness or recovery |
| macOS | Existing Activity Monitor process hierarchy view (View > All Processes, Hierarchically where available); record only a permitted generic role if documented, not underlying sensitive rows or other configuration. | Parent/child display does not establish a launchd policy. Do not inspect launchd configuration. |
| Paper/SAMPLE | Use section 9.2 and draw the management relationship. | Fictional record, no live tool competency exercised |

Restrict live observation to one view/role, up to three to five brief snapshots about 3 s apart if needed, maximum 30 s per run, maximum two runs per activity with cooldown. This is a procedural bound, not an OS-enforced guarantee. Stop if the tool behaves unexpectedly, unrelated information appears, ownership/authorization is unclear or the environment shows sustained unusual load. Close only the monitor normally if safe. Do not terminate any observed service, including if it appears stuck. Seek authorized support if necessary and switch to paper. No live service action is required for mastery.

### 9.2 Supplied role record G (SAMPLE)

The roadmap's fictional case G includes an unrelated entry `system-supervisor` listed at t=3 s, documented as a manager. There is no permission to control it. Record its role, not process-level performance or sensitive identifying details. The original G cumulative CPU-counter lifetime inconsistency identified earlier in this module does not enter this lesson: no CPU-rate or lifetime calculation is made from those counters.

| Record field | Value from supplied case |
|---|---|
| Evidence route | SAMPLE, no actual observation |
| Environment | Fictional Linux-style case G |
| Observation time | t=3 s (model clock) |
| Generic alias | S1 (manager role) |
| Role evidence | The case documents this entry as a manager |
| Role verified within sample? | Yes, by the supplied description only |
| Current service configuration | UNKNOWN |
| Readiness/health/client success | UNKNOWN |
| Permission to control the manager | None in the case |
| Cleanup | No live resource opened or modified |

This is sufficient for the required sample-based role identification. It is not sufficient to claim the actual operating system contains a process of that name, or that the service manager is healthy. It is not a live-monitoring exercise.

### 9.3 Evidence template

| Field | Learner record |
|---|---|
| Date, attempt and route | fill |
| OS/environment, tool/version or SAMPLE case | fill |
| Preflight and observation limits | authorized/recorded or not applicable for SAMPLE |
| Time and generic alias | fill |
| Role and supporting documentation/description | verified within context / UNKNOWN |
| Visible state label, if permitted | exact displayed label / UNKNOWN |
| Definition, readiness, recovery and other unavailable facts | UNKNOWN unless actually established by allowed evidence |
| Conclusion and competing hypotheses | fill; no unsupported diagnosis |
| Actions performed and cleanup | read-only view closed normally / paper only |
| Evidence ID, provenance, limitation | OBS/SAMPLE; source and section recorded in notes |

A documented role is not permission to interact with the corresponding workload. Redact before sharing and do not publish actual service configuration or identifiers. Distinguish a missing state value from a stopped state. If a generic role cannot be verified, explicitly mark it UNKNOWN rather than relabelling it as a daemon.

## 10. Independent practice and worked solutions

Try each exercise without looking at its solution. These are paper models, not instructions for actual service operations.

### Exercise 1 — identities and management cardinality

S contains processes P1 and P2, with 3 and 2 native threads respectively. The definition remains installed after P1 exits; P2 continues. In a separate fictional Windows case, services X and Y share a host process H. Draw both cases. Count the processes and threads implementing S before and after P1 exits assuming the other count is unchanged. Does S necessarily become unavailable? Does H represent one or two logical services?

**Solution:** S has two process instances and five native threads before the exit, one process and two native threads after it (assuming no replacement yet). The definition is separate from the instances. Availability after exit is UNKNOWN unless the capacity and readiness of P2 and the client contract are specified. H is one process supporting two logical services in the stipulated case. The number of processes and number of services are different counts. Do not infer service control authorization.

### Exercise 2 — elapsed startup and readiness

Activation at 1 s, worker launched at 2 s, ready at 5 s, fails at 11 s, replacement launched at 15 s, ready at 18 s, normal exit at 24 s. Single worker, available only after readiness until exit. Window `[1,24)`. Compute activation delay, both launch-to-ready durations, replacement gap, interruption, each worker's lifetime and time availability. Check all interval totals.

**Solution:** Activation delay `2−1=1 s`. Initial launch-to-ready `5−2=3 s`; activation-to-ready `5−1=4 s`. Replacement gap `15−11=4 s`; replacement startup `18−15=3 s`; interruption `18−11=7 s =4+3`. Lifetimes `11−2=9 s` and `24−15=9 s`. Available intervals `[5,11)` and `[18,24)` total 12 s. Unavailable intervals `[1,5)` and `[11,18)` total 11 s. Window 23 s; `12+11=23`. Model fraction `12/23×100 ≈52.17%`. Neither 9 s lifetime is a CPU-time measurement.

### Exercise 3 — bounded retry policy

Fictional policy: restart on unexpected failure after 2 s; allow at most two replacement launches in this observation; stop/report on a third failure; no restart on a normal exit. Initial launch at 0 s; every instance fails exactly 1 s after launch; assume all detections immediate and no other delay. Trace all launches and exits. How many initial launches, replacements and failures? Why would unlimited retries be an operational risk?

**Solution:** Initial P1 launch 0, failure 1; P2 launch 3, failure 4; P3 launch 6, failure 7; report and no further launch. Initial launches = 1, replacements = 2, unexpected exits = 3. Total worker-present duration is `3×1=3 s`; inter-instance wait duration `2×2=4 s`; `3+4=7 s` through the last failure. Readiness is UNKNOWN. An unlimited retry rule might repeat a persistent error, waste CPU/initialization/I/O resources and hide the cause. The bounded rule here is purely conceptual, not a real manager configuration or a live failure exercise.

### Exercise 4 — classifications under ambiguous evidence

A process has no window, runs under a non-administrator account and shows little CPU usage. A separate file is named like a service. A background shell job returns control to the shell. Identify what is known and what is not. Can you infer the first process is a daemon or safe to stop? Can you infer that the named file is an active service? Can you infer the job will survive logout?

**Solution:** No window, account context and CPU observation are distinct attributes; they do not establish service role, importance or control permission. A name is insufficient to prove definition type, registration or active state. A background job's foreground interaction status does not establish detachment or survival of a session. Record UNKNOWN where role, ownership and policy are absent. Do not stop any process to test your hypothesis.

### Exercise 5 — service restart versus work recovery

A fictional extraction worker accepts job J and writes a partial intermediate result before failure. The manager launches P2. A new status message says it is ready for new requests. What is established? What remains unknown? Sketch a conceptual recovery design that does not blindly repeat an irreversible action.

**Solution:** The replacement's launch and declared readiness are established by the supplied record; successful processing of J is not. J might be incomplete, completed but not acknowledged, or inconsistent with other state. Model a durable job identity and explicit record of accepted/finished work, check an authoritative result before retrying, and make repeat attempts safe under the actual application contract. This is conceptual design awareness, not a database transaction, distributed protocol or service configuration implementation. Review L11 and L13 for consistency and shutdown. Do not claim restart gives exactly-once execution.

## 11. Engineering applications and trade-offs

| Engineering context | Role of supervision or background execution | Important distinction |
|---|---|---|
| Backend API | Long-running or demand-activated request service with worker processes | Manager started state versus client response success |
| Data engineering ETL | Scheduled finite job or continuously consuming worker | Job completion/result versus worker lifetime |
| ML model serving | Load model, initialize runtime, then accept inference requests | Process launch versus model readiness; resource usage may be significant during startup |
| AI agent orchestration | Coordinate background work, worker replacement and task lifecycle | Service restart versus idempotent external effects and recovered state |
| Platform operations | Manage dependencies and defined lifecycle policies | Service manager versus monitoring, CPU scheduler and application health |

### 11.1 Why teams use supervision

It provides a place to declare intended behavior, coordinate activation and manage observed process failures. A service manager can help make operations repeatable and reduce manual recovery. It is not omniscient: it only reacts to events and signals defined or exposed by its contract. A process can be alive but stuck, or it can return a status that does not represent the real business outcome. A policy that restarts on failure may improve recovery for transient faults but repeatedly fail on permanent faults. A planned normal exit or an intentional stop might be expected; restarting it indiscriminately can be incorrect. A scheduled batch job may not need the same policy as a request-serving API.

### 11.2 Design trade-offs (I; DESIGN considerations)

| Decision | Potential benefit | Cost/limitation |
|---|---|---|
| Keep worker running | Avoid repeated initialization and cold starts | Idle resource consumption, lifecycle burden |
| Activate on demand | Release resources when not needed | First request may wait for startup; dependency and queue behavior matter |
| Retry immediately or after a delay | Recover from transient failure sooner or avoid tight repeated loops | Delay extends time to replacement; too-aggressive retry can create repeated work |
| Limit attempts and report failure | Bounds repeated startup and improves visibility | Service may remain unavailable until authorized remediation |
| Check readiness separately | Avoid sending new work to uninitialized worker | Requires a defined contract and trustworthy evidence |
| Separate worker processes | Process isolation and independent replacement | Startup, memory and IPC overhead; state recovery still needed |
| Graceful shutdown before planned stop | Helps resolve accepted work consistently | May take longer; deadlines and failure paths matter |

Correctness and authorization precede optimization. Service health metrics, policy configuration, least-privilege identities, dependency graphs, logs, SLOs, deployment, orchestration and incident runbooks are covered later. This lesson introduces the questions an engineer should ask, not executable operational instructions.

## 12. Common mistakes and misconceptions

| Incorrect inference | Correct reasoning |
|---|---|
| Every background process is a service | A background job may be one-off or unsupervised |
| A daemon always runs forever as root | Role does not guarantee continuous execution or elevated privileges |
| A service is identical to its executable file | A function/managed entity, definition and execution instance are distinct |
| A service definition is a process | The definition describes intended behavior; it does not itself execute worker instructions |
| Every service has one dedicated PID | Service-process relationships may be one-to-many or share a process, depending on platform |
| Restarted PID proves the same instance survived | Reuse is possible; execution identity must be checked |
| A manager is the CPU scheduler | It manages lifecycle policy; the OS schedules eligible execution contexts |
| Foreground means high CPU priority | Interaction and scheduling are different concerns |
| Every background job survives logout | Session and job policy determine lifetime |
| Service started means ready | Startup state semantics differ from application readiness |
| CPU-ready thread means service is ready | CPU eligibility is not application-level acceptance of work |
| Low CPU proves a service is unnecessary | Important services can wait for events with little CPU use |
| Restart guarantees data recovery | Application state and result validation require separate evidence |
| A listed PID proves the root cause of an incident | A snapshot is incomplete; hypotheses need differentiating evidence |
| A visible service can be safely stopped | Visibility is not control authority; no service modifications are permitted |

## 13. Independent assessment and mastery gate

### 13.1 Fresh assessment — complete without notes

Use the following new SAMPLE, not the original trace. A manager oversees logical service F with a single worker. Activation t=0 s; instance P1 launch t=1 s; P1 ready t=4 s; unexpected exit t=9 s; replacement P2 launch t=13 s; P2 ready t=16 s; normal exit t=22 s. The stated policy retries once after failure and does not retry after normal exit. For this model only, the service is available precisely during the ready intervals, no alternate instance serves, and the observation window is `[0,22)`. Prior result recovery is not given.

1. Independently classify six fresh role descriptions: a registered database providing queries; a finite conversion run in the shell background; a boot-time lifecycle manager; a stored description of launch/retry policy; an interactive editor; a Unix-like local server process launched only when needed. Explain each distinction and two possible overlaps.
2. Draw service F's manager, definition, process instances and their threads, control direction and client/application path. Distinguish logical service identity and process identity. Explain why the manager is not the CPU scheduler.
3. Draw the F lifecycle timeline and label activation, launch, readiness, unexpected exit, retry wait, new identity, normal exit and policy decision. Mark the initial launch delay and the retry delay separately.
4. Calculate both process lifetimes, initial activation-to-ready delay, replacement gap, replacement initialization time, recovery gap and total elapsed time. State all units and assumptions.
5. Build the complete availability ledger for F, derive available/unavailable seconds and the time fraction, and check their sum. Explain why the original roadmap fixture cannot establish its own exact availability fraction.
6. Contrast a service definition and service process with a one-off background job. Explain why no-window status does not establish detachment, persistence or privilege.
7. Name the applicable manager concepts for systemd Linux, macOS and Windows. Give two reasons their management status strings need not have equivalent meanings. Explain how a shared host can affect PID reasoning.
8. A client still fails after a worker is listed. Give at least three possible explanations and conceptual differentiating evidence. Mark the actual cause UNKNOWN. Explain why neither low CPU nor a replacement PID establishes safety or recovery.
9. Submit the role-identification evidence using section 9.2 or one authorized read-only observation. Show authorization/limitations, generic alias, role evidence, observation time and no modification. If you choose SAMPLE, explicitly record live skill as not exercised.
10. State two supervision trade-offs and one way a repeated retry can obscure root cause. Outline the conceptual four-stage graceful termination from L13. Explain what you must do if an observed service or monitor appears unresponsive.

### 13.2 Answer guidance — read only after your own attempt

1. Database service; background one-off conversion; service/startup manager; service definition; foreground application; on-demand daemon. A daemon may provide a service; a managed finite job can be a one-shot service. None automatically establishes elevated privileges, constant execution or control permission. 2. A correct diagram has a manager applying a definition/policy and supervising worker instances, with a client path to work/results. P1 and P2 are successive execution identities, not the definition. 3. Chronological event sequence exactly as supplied; wait interval `[9,13)`, no restart after 22 s. 4. P1 lifetime `9−1=8 s`; P2 lifetime `22−13=9 s`. Activation-to-launch `1−0=1 s`; first initialization `4−1=3 s`; activation-to-ready `4−0=4 s`. Replacement gap `13−9=4 s`; initialization `16−13=3 s`; interruption `16−9=7 s=4+3`. Total elapsed 22 s. Instance-present time `8+9=17 s` and no instance `1+4=5 s`; `17+5=22`.

| F interval (s) | State | Duration (s) | Availability |
|---|---|---:|---|
| [0,1) | Activation pending | 1 | Unavailable |
| [1,4) | P1 initializing | 3 | Unavailable |
| [4,9) | P1 serving | 5 | Available |
| [9,13) | Wait/retry delay | 4 | Unavailable |
| [13,16) | P2 initializing | 3 | Unavailable |
| [16,22) | P2 serving | 6 | Available |

5. Available `5+6=11 s`; unavailable `1+3+4+3=11 s`; total 22 s. Fraction `11/22×100=50%`. Original fixture readiness is unspecified, so no exact availability fraction follows. 6. Definition describes; process executes; background job describes interaction/lifecycle scope and may not be supervised. 7. systemd (where used), launchd and SCM; different startup contracts and managed entities, as well as process sharing, prevent simple equivalence. 8. Initialization, endpoint, dependency/blocking or client access failure are hypotheses. No evidence supports a single cause. 9. Valid SAMPLE or allowed OBS record; UNKNOWN and redaction accepted, no unauthorized action. 10. Demand activation trades initialization delay for resource savings; retry trades recovery attempts for cost and repeated failure risk. Stop admission, resolve/cancel bounded work, release owned resources, report exit and verify result. If a real service is unresponsive, do not intervene; stop observing, document and seek authorized support; close the monitor normally if safe.

### 13.3 Mandatory mastery criteria

Score 0 = incorrect/unable; 1 = partial or guided; 2 = independent correct reasoning with reproducible evidence. Each gate must score 2 independently; no averaging. The six classifications and no unauthorized service modification are mandatory. Safety/evidence integrity are vetoes.

| Gate | Score 2 requires | Remediation |
|---|---|---|
| L14-M1 — Role classification | All six required role distinctions correct; explain overlaps, foreground vs background, daemon vs service and definition vs process | Review section 3 and independently reclassify fresh cards |
| L14-M2 — Architecture | Correct manager/definition/worker/thread and client relationship; platform distinctions, service identity and process instance identity | Redraw sections 4–5 with different instances and a shared host example |
| L14-M3 — Lifecycle and calculations | Independently explain original restart trace; fresh F timeline and duration/availability calculations all correct, including conservation and limits | Review sections 6–8; retest with changed ordered timestamps |
| L14-M4 — Readiness and recovery | Correct running vs readiness vs outcome distinctions; three hypotheses not asserted as diagnosis; two trade-offs and restart-loop risk | Review sections 4, 8 and 11; construct fresh incident model |
| L14-M5 — Safe evidence | One safely documented role or supplied sample with provenance and uncertainty; no control action, no configuration access or invented observation | Repeat only paper evidence if live route is restricted or uncertain |

If the answer key was seen early, create a fresh event trace with a single worker, nonnegative ordered times and explicit readiness, then redo the ledger. Independently reclassify six new descriptions. A missing live environment does not prevent analytical mastery; it means the live skill remains not exercised. Do not claim progress beyond what your evidence supports. Never modify a service to pass an assessment.

## 14. Learning records and downstream handoff

Record in [learning-notes.md](learning-notes.md): date, L14 filename, prerequisite recall, own definitions, service-supervisor-worker-readiness diagram, elapsed startup/retry calculation with assumptions, six-card classifications, a generic role record, source title/section consulted, evidence ID and provenance, uncertainty, trade-off, gate score and remediation. Use the module's evidence conventions; record actual evidence only after collecting it. Keep the original G fixture intact and exclude the known cumulative CPU-time discrepancy from this lesson's calculations. Later complete [practice-questions.md](practice-questions.md) and the integrated lab/project when scheduled; a lesson file alone is not module or project acceptance.

**Next scheduled lesson:** [15-process-inspection-task-manager-and-system-monitor.md](15-process-inspection-task-manager-and-system-monitor.md). It develops process observation and resource-metric interpretation. The current distinction between a listed process, its role and evidence of actual behavior becomes a prerequisite for that work. Do not advance without independent mastery and explicit instruction. Module navigation: [README.md](README.md).
