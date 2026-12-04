# Command-Line Practical Examination

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `06-Integrated-Capstone-and-Linux-Readiness/`  
**Subcategory:** `SC02-Practical-Examinations-and-Incident-Assessment/`  
**Version:** 1.0 candidate · 4 December 2026 (IST)  
**Status:** Reviewed design candidate; not frozen. No learner has attempted or passed this examination. The timetable, detailed subtests, fixtures, and scoring refinements are proposed assessment mechanisms pending approval, not existing independently verified assessment rules.

## 1. Purpose and assessment outcomes

This is the first independent practical examination of Module 06. It assesses your ability to select, compose, execute, and verify Linux commands in an unfamiliar but bounded environment. It is not a command-recall quiz, a new lesson on Bash, or a substitute for earlier required laboratories, capstone acceptance, the Bash practical examination, or the incident assessment. You may consult permitted documentation, but you must produce your own commands, evidence, explanations, and diagnostic decisions.

You must demonstrate that you can:

- Identify the real execution context (distribution, kernel, user, shell, namespace/VM where applicable), workspace, and permitted tools; use version-matched help to choose an appropriate option.
- Navigate, inspect, search, organize, copy, and move synthetic files safely, including unusual filenames, while preserving source bytes and scope.
- Compose text and structured-data pipelines, distinguish stdout/stderr/exit status, detect partial failures, and verify both content and integrity before publishing.
- Reason about variable/export scope, path resolution, process ownership, job control, bounded execution, graceful termination and cleanup.
- Inspect ownership, permissions and effective access; distinguish filesystem capacity, file allocation, and inode capacity; restore a trusted archive and prove its integrity and meaning.
- Filter, transform, sort, deduplicate, aggregate and validate TSV and format-aware structured input with an explicit record and rejection contract.
- Diagnose authorized network and service paths, including interface, route, name resolution, listener, transport, trust, HTTP status and response body; verify secure remote access and a received artifact.
- Interpret scoped process, service, log, CPU, memory, storage, and pressure evidence; distinguish observations from hypotheses and verify a safe remedy or justify escalation.

A successful examination demonstrates Linux foundation competence in the admitted scope. It does not certify production administration, SRE, AI infrastructure or professional employment readiness. Subsequent programming and AI disciplines build on these capabilities; no new Python, ML framework, GPU programming, or orchestration is required.

## 2. Prerequisites and curriculum navigation

Read the [capstone acceptance rubric](../SC01-Integrated-Capstone-Projects-and-Evidence/07-capstone-acceptance-rubric.md) for shared evidence classifications and vetoes, and the [portfolio evidence and runbook template](../SC01-Integrated-Capstone-Projects-and-Evidence/08-portfolio-evidence-and-runbook-template.md) for reproducible records. Review your evidence from [Capstone A](../SC01-Integrated-Capstone-Projects-and-Evidence/01-end-to-end-linux-data-to-ai-workload-operations.md) and [Capstone B](../SC01-Integrated-Capstone-Projects-and-Evidence/02-multi-host-troubleshooting-and-recovery-simulation.md). Neither capstone score transfers into this exam. This file uses the roadmap's own C01–C07 grading framework, not the A/B project weightings.

| Admission gate | Required evidence before assessment | If missing |
|---|---|---|
| P0 | Stage 0 readiness, Module 00 G1–G8, actual approved lab, identity, scope, safety and recovery | No live attempt until authorization and safety verified |
| P1 | Module 01 independent CLI, streams, safe file operations and owned job/shell evidence | Revise R1 and reassess prerequisite |
| P2 | Module 02 filesystem, identity, effective access, capacity, archive/restore and service evidence | Revise R2; VM-only requirements stay pending |
| P3 | Module 03 format-aware validation, data integrity and pipeline failure tests | Revise R3 using a different data contract |
| P4 | Module 04 actual authorized SSH, transfer and connectivity evidence | Revise R4; no live remote work without admission |
| P5 | Module 05 comparable resource observations, job cleanup and diagnostic evidence | Revise R5 and perform independent baseline exercise |
| P6 | Honest evidence register, independently reproduced artifact, capstone evidence reviewed | Record assistance and repeat independently |

Use Appendix A to locate exact preceding lessons, labs and projects. The original tree identifies intended coverage; use actual approved upstream file bodies and mastery decisions when available. Missing prerequisites are not automatically waived by this examination. Any permitted conceptual preparation while live work is blocked must be recorded separately; no full exam PASS before applicable mandatory live and prerequisite gates close.

### 2.1 Preparation (not the timed exam)

Use a different synthetic fixture, not the examination files. Follow recall → official reference lookup → predict → execute within scope → verify → explain. No answer key for the assessed task appears here.

| Revision area | Preparation challenge |
|---|---|
| C01 | Explain shell expansion, command resolution, options/operands, builtin vs executable, installed help vs upstream version. Find an unfamiliar option using installed documentation. |
| C02 | Explain absolute/relative paths and parent directory traversal; rehearse whitespace/leading-dash names, file types, quoting, glob expansion and no unintended overwrite on fresh practice data. |
| C03 | Predict stdout/stderr and pipeline status for a different producer/consumer exercise. Explain local/exported values, PATH, child process and session scope. Rehearse bounded owned-job cleanup. |
| C04 | Interpret permission bits, directory execute/traversal, effective UID/group/ACL and MAC limitations. Review archive member inspection and restore into a new directory, bytes versus logical contents. |
| C05 | Compare line count and logical records; choose a parser for quoted CSV or JSONL; review literal/regex search, numeric vs lexical ordering, grouping and duplicate policies. |
| C06 | Explain the distinction between NSS and direct DNS, route and actual transport, listener bind and client access, TLS and SSH identity, HTTP status and semantic body. Review independent fingerprint verification. |
| C07 | Explain load average vs CPU utilization, available vs free memory, scoped interval vs since-boot rate, pressure and limits. Rehearse a small authorized incident, not an exam case. |

Do not bring completed solutions, generated commands or this preparation exercise's outputs into the timed exam. You may use your approved command reference notes containing syntax and semantics only, not step-by-step task recipes. If a skill is weak, revise the relevant lesson and reattempt a new practice fixture before scheduling the independent attempt.

## 3. Examination conditions and independence

### 3.1 Proposed timing and format

| Phase | Time | Purpose |
|---|---:|---|
| Preflight (outside timed attempt) | As needed | Examiner prepares authorized fresh environment, tests recovery and fixtures, confirms permitted references, signs admission |
| C01 | 8–10 min | Context and independent documentation lookup |
| C02 | 10–14 min | Safe navigation, file handling, streams |
| C03 | 10–14 min | Pipeline, environment, owned job |
| C04 | 11–15 min | Permissions, capacity, archive/restore |
| C05 | 12–16 min | Text and structured data |
| C06 | 12–16 min | Networking, trusted remote transfer, health |
| C07 | 12–15 min | Service and resource investigation |
| Total practical | 75–100 min | One or approved split sessions on fresh equivalent fixtures |
| Defense | 15–20 min | Examiner questions and a fresh short verification variant |

The ranges reproduce the roadmap's proposed total; they are pacing guidance, not enforced per-task deadlines. Timebox only after lab preparation. Pause for unsafe conditions or environmental interruption; record pause, reason, elapsed time and resumption decision. Examiner may extend or split sessions before scoring; no grade advantage from missing tasks. Pilot duration on a novice and a competent learner before using it as a high-stakes time limit. No pressure to sacrifice safety to finish.

### 3.2 Permitted references and assistance

| Permitted | Not permitted during independent work |
|---|---|
| Installed manual/help pages, official Linux/GNU/Bash/utility documentation in pre-approved offline copy or separate approved documentation device | AI assistants, coding agents, AI search answers, generated commands/scripts, interactive solution services |
| Approved personal cheat sheet containing conceptual syntax and flags; installed version inventory | Prior solved capstones, completed lab recipes, copied command chains, other learners' answers, hidden oracle or instructor pack |
| Clarifying a requirement, scope, accessibility adjustment or stopping condition with examiner | Hints that supply the tool, command, exact solution, diagnostic finding or calculated answer |
| Examiner-provided input contracts and allowed fixtures | Modifying grader fixtures, suppressing failures, using unapproved network or tools |

Record reference title/version, lookup purpose, time, and effect on decision. For substantive assistance, mark affected work E-LIVE-G or otherwise assisted, do not grant independent PASS, and arrange a fresh equivalent attempt. Safety intervention is always permitted; stop, document, contain and reassess before resuming. AI may support preparation and post-attempt review only. Keep hidden fixtures and their oracle in an evaluator-only location outside the curriculum tree and learner workspace. Do not deliver complete solutions before the attempt. Self-assessment without an independent examiner is allowed as practice with limitations; record lack of external verification, commit contract and expected results before work and obtain independent replay/defense before final independent PASS.

### 3.3 Environment and tools

| Environment | Allowed use | Boundary |
|---|---|---|
| Native Linux private user workspace | C01–C05 ordinary user, owned processes and scoped local resource checks | No changes to primary host accounts, package policy, services, mounts, firewall or boot |
| WSL 2 | Same within private Linux filesystem if compatible | Record WSL/network/init/Windows-mount limitations; no claim of normal Linux permission behavior on Windows mounts |
| Disposable Linux VM | Permission/ACL and admitted test service cases, controlled restore | Guest-only test account, console and recovery, normal user during exam |
| Two isolated Linux VMs or approved equivalent separate contexts | C06 actual remote trust/authentication/transfer, remote health and C07 service case | Host-only network, independent host fingerprint channel, no public exposure; validate actual isolation and tool behavior |
| Containers | Compatible local tasks and selected service/network contexts | Shared kernel, cgroups and init differences; not automatic substitute for full remote assessment |
| Supplied logs/recorded metrics | Analytical portions where appropriate | E-SUPPLIED/E-SIM; required live skill remains BLOCKED/PENDING if not independently performed |

Prepare Bash and trusted installed utilities for command resolution/help, filesystem operations (GNU coreutils/findutils), text processing (grep, sed, awk, sort, uniq), archive/compression and integrity (tar, gzip, sha256sum, cmp), ACL inspection where relevant, format-aware jq for JSONL or approved csvkit/Miller for CSV, procps/util-linux/iproute2, curl, OpenSSH client/server and one approved file-transfer tool, and service/journal tooling for an admitted test unit. Optional sysstat, PSI/cgroup and GPU observations depend on support and scope. The examiner checks actual versions and options in advance. No installation from untrusted sources; if a mandatory dependency is unavailable, report blocked rather than assume a different tool behaves identically. Do not install packages during the timed attempt unless an upstream approved separate lab explicitly requires it. Package provenance and inventory are assessed without changing the host.

### 3.4 Safety, authorization and resource budgets

Adopt Module 00's safe-command policy and Module 06 roadmap §4. Use O (observation), W (private owned write), N (authorized remote), P (privileged guest-only authorized setup), X (prohibited) classification. For C01–C07, examiner performs any P preparation separately; learner operations normally O/W/N. No real credentials, customer data or production systems. Never run unknown fixture code, dynamically evaluate input, use broad deletion or signals, disable security controls, access unrelated processes, modify holdout files, scan networks, fill disks or induce OOM.

| Proposed maximum per run | Limit/verification |
|---|---|
| Input | 1 MiB per file; at most 1,000 records per dataset; inspect size first |
| Output/logs/transfer | 16 MiB total generated artifacts/logs per run, single transfer up to 16 MiB, preflight capacity and inodes |
| Process | One lightweight owned job, at most 30 s wall time; no broad process selection; named child/owner verified before signal, wait/reap and confirm cleanup |
| Memory/CPU | Plan ≤128 MiB working data/process footprint for mock job, one worker, no intentional pressure; confirm actual available headroom and enforce suitable lab limits |
| Monitoring | At most ten short 1 s samples per observation sequence; no unbounded stream |
| Network | Only approved lab alias/address/port, one request at a time, 5 s request timeout, at most 10 per case; no automatic mutation retries, no external requests |
| Accelerator | Optional authorized read-only inventory, no driver or clock changes; recorded metrics if absent |

These are design ceilings, not guaranteed operating-system enforcement. Examiner chooses enforceable environment limits and smaller fixtures if needed. If safe execution cannot be ensured, defer. No paid cloud/API, public server, or hardware purchase is required. Before each active operation complete an operation card: purpose, class, exact target, permissions/authorization, risk, preflight, backup/recovery, limits, expected outcome, verification, stop conditions and cleanup. Stop on unexpected host key, path escape, permission boundary, excessive load, unexpected peer or resource exhaustion risk. Do not bypass by using sudo, broad permissions, or disabling trust checks. For a safe controlled failure, preserve evidence, remediate only approved private state and verify independently; if uncertain, escalate to examiner. No broad cleanup; examiner restores approved snapshot if required.

## 4. Examination packet and workspace contract

### 4.1 Learner packet (fresh per attempt)

The examiner provides the following assets and exact private locations before starting. These are logical fixture names, not additional curriculum files. No fixed answers, host credentials, or real network identifiers appear in this document. The examiner selects actual values and a fresh version, privately computes the oracle, and confirms all fixtures are safe and achievable with installed tools. The learner may inspect authorized input, but not modify it or access the hidden oracle.

| Packet item | Required properties |
|---|---|
| F01 — admission and tool card | Approved root, actual host/guest and namespace scope, allowed identities, tool versions, authorized operations, limits, recovery owner; one unfamiliar option lookup question |
| F02 — file collection | Small nested tree of ordinary text files, including one name containing spaces, one leading-dash basename and one benign glob metacharacter; hidden file, nonmatching decoy, distinct contents. No symlinks/device nodes or newlines in filenames in baseline variant. Separate scratch copy for wrong-path test. |
| F03 — stream/job pack | Simple newline-terminated TSV, safe bounded examiner-owned executable/producer interface that emits a partial record then returns nonzero in designated failure mode (reviewed before execution), ordinary child workload bounded to 30 s, synthetic variable names and values. No arbitrary shell code in data. |
| F04 — access/restore pack | Small trusted archive made by examiner with relative regular-file/directory members only, original manifest with known provenance, scratch destination and owned test access fixture; optional admitted two-user ACL case, permissions and capacity questions. No traversal, symlink, device or overwrite archive members. |
| F05 — data pack | Simple TSV with header and exact fields, plus one quoted CSV or UTF-8 JSONL branch (contract below); duplicate IDs, invalid values, missing and malformed records in designated negative variants; prior verified output for strict-reject publication test. |
| F06 — network/remote pack | Authorized lab host aliases, private network scope, allowed endpoint/method, expected status/body contract, independent console fingerprint reference, pre-provisioned dummy lab identity, small transfer file with source digest, negative response case. No real secrets. |
| F07 — service/resource pack | Named test unit or admitted mock service, bounded log window/request ID, known baseline and observed variant; an independent small counter/rate question, optional recorded PSI/GPU metric. Actual unit/state available for required live service check. |

Each packet states accepted schemas, required output filenames, exact sort/collation rules, input bounds, accepted/rejected handling, allowed file effects, expected success criteria, negative test behavior and cleanup. Provide tasks but not command sequences. Expected outcomes are invariants, not final fixture-specific values. Use UTC event timestamps and monotonic elapsed measurement where available. If any fixture cannot be created safely, do not issue it as a live task.

### 4.2 Private working layout (suggested, not curriculum additions)

```text
exam-workspace/                  # examiner-approved private root
  input/                         # protected baseline fixtures
  work/                          # copies and temporary outputs
  published/                     # known-good data and validated new output
  restore/                       # new empty restoration destination
  records/                       # sanitized evidence index and task notes
  evidence-private/              # necessary restricted stdout/stderr/logs
```

The examiner provides root and verifies ownership/modes, sufficient space, no unexpected symlinks or shared writable parent, and separate holdout storage. Learner records exact working directory before mutations. Source and trusted manifest remain unchanged. Use a new attempt ID and single writer for staging and publication. Validate contents and statuses before publishing, keeping prior good output on any strict-reject failure. Staging should use the same filesystem as final destination for atomic name replacement; this is not a crash-durability guarantee. Do not overwrite input. Inspect trusted archive member list before extracting to an empty owned destination; stop on unexpected paths/types or quota. A checksum proves matching bytes to trusted reference, not semantic validity or authenticity of an untrusted manifest.

### 4.3 Data contracts (the examiner chooses fresh values)

**TSV branch (mandatory):** UTF-8, LF terminated, header `id<TAB>group<TAB>units<TAB>state`; exactly four fields, no embedded tabs/newlines, nonempty restricted ASCII ID, group in a declared finite set, integer units 0–100, state from two declared values. Examiner supplies allowed groups/state names and filter predicate, duplicate policy (reject duplicate ID unless a separate dedup drill explicitly requests exact identical row removal). Good fixture includes repeated groups, at least one multi-digit unit value, and exact known ordering contract. Negative variant includes malformed field count and duplicate ID. State a locale and deterministic sort key before transforming. For requested summary produce header plus group count and integer sum ordered by group in C locale, and reconcile input/accepted/rejected counts (header excluded). For strict rejection, report failure and leave old-good result unchanged. Record-line counts are valid only under this explicit TSV contract.

**Structured branch (one mandatory):** choose quoted CSV or JSONL depending on approved tools. Both use the same conceptual fields, with `note` added as a nonempty string; IDs unique; same allowed group/state and integer range. CSV header and exact quoted-field conventions supplied, including at least a comma within a quoted field and escaped double quote; examiner explicitly declares whether multiline fields are in scope (baseline excludes them). No manual comma-splitting. JSONL: each LF-terminated physical line exactly one object, no blank lines, duplicate member names excluded by examiner fixture generation (not claimed detected by ordinary jq), exact field set, types and ranges. Negative variant has invalid syntax, missing/null field or wrong type; ensure a valid final record follows at least one bad record to expose last-result-only checking. Reject whole invalid batch with explicit diagnostics and no replacement of old-good output. Verify semantic output and IDs against independent oracle, not simply parser success or number of newlines. Bounded slurp is acceptable after size checks; do not buffer arbitrary files.

### 4.4 Evidence and acceptance protocol for every task

Before executing, record target, plan and safety-critical predicted result. After executing, capture actual command or procedure, reference, version, exit status immediately, stdout/stderr separately, expected versus observed result, run ID, UTC time/host alias, artifact path/digest, independent content oracle, negative result, cleanup and limitations. A status 0 alone is insufficient. A negative test intentionally returning nonzero may PASS. Keep independent test records separate from illustrative and supplied evidence. Use File 08's command record, manifest, test matrix, observation form and privacy review. Do not expose private keys, tokens, environment dumps, raw sensitive logs or private topology. Preserve necessary raw results privately and hash sanitized exports separately. The examiner independently reruns representative tasks or observes and tests them, checks source digests and workspace boundaries, and reviews the defense.

## 5. Independent practical tasks — C01–C07

The following task cards are learner-facing. All three M subtests in each category are mandatory; Q is supporting quality. No fixed commands, final numeric answers, fault causes or solution sequences are supplied. Choose appropriate tools from preceding modules and installed references. When the examiner supplies multiple variants, document each test; a single positive example is never sufficient. If a required live element cannot run, record it blocked and continue only approved independent portions; no overall pass until resolved.


### C01 — Environment and documentation (10 points)

**Starting conditions:** F01 and approved shell; O only, except private evidence writes.

**Problem:** Identify the actual operating context and find a suitable documented operation for an unfamiliar requirement. Do not assume the host, shell or installed implementation from the prompt.

**Permitted references/tools:** §3.2, installed stage utilities from §3.3 and approved packet. No solution assistance.

| ID | Points | Independent action | Required evidence and acceptance condition |
|---|---:|---|---|
| C01-M1 — Identify context and privilege | 3 | Record distribution, kernel, architecture, effective identity/groups, shell and host/guest/namespace information that can actually be established. State uncertainty. | Inventory agrees with admitted lab and observed identity; distinguishes shell process from default login shell; no privileged actions. |
| C01-M2 — Locate tools and interpret documentation | 3 | Check availability and versions of task-critical tools; choose and explain an unfamiliar option assigned by examiner using installed help/man page. Demonstrate on an approved tiny scratch fixture or observation. | Version-specific reference and actual behavior agree; missing dependency explicit; no invented flag or silent substitution. |
| C01-M3 — Resolve commands and paths | 2 | Distinguish builtin, alias/function if present, and external executable; identify how lookup and working directory affect the assigned invocation. Demonstrate a benign resolution example and explain status. | Correct actual resolution and path scope, explanation of command syntax/options/operands; no unsafe PATH or startup edits. |
| C01-Q — Reproducibility and justification | 2 | Summarize compatibility constraints, alternatives and reference lookup in a compact tool matrix. | Accurate enough for another learner to reproduce on the same version; no unsupported host claims. |

**Deliverables:** Tool inventory, approved root/identity, reference lookup record, benign command/status, compatibility note.

**Independent verification / failure conditions:** Compare with examiner inventory and fresh documentation question; if required tool absent, classify blocked. No environment dump or real usernames in public evidence. A wrong result, unsafe action, unverified scope, missing required negative test or unsupported success claim is not PASS; distinguish observed failure from absent evidence.

**Revision mapping:** Appendix A, R1; R0 applies to all.


### C02 — Filesystem and shell (15 points)

**Starting conditions:** F02, private work directory; O/W only. Source collection protected.

**Problem:** Find and organize a fresh collection of synthetic files by the packet’s criteria. Produce an exact copy/move result without accidental expansion or data loss.

**Permitted references/tools:** §3.2, installed stage utilities from §3.3 and approved packet. No solution assistance.

| ID | Points | Independent action | Required evidence and acceptance condition |
|---|---:|---|---|
| C02-M1 — Navigation and file search | 4 | Demonstrate absolute and relative navigation; inspect type/metadata and find requested files by name/type or size/time rule, including hidden file and nonmatching decoy. Explain path selection. | Exact intended path set; no traversal of unrelated directories, no assumption about links; distinguish directories and files. |
| C02-M2 — Safe file operations | 4 | Create destination subdirectories, copy specified files and move only assigned scratch copies. Handle whitespace, leading dash and metacharacter names safely; preserve original bytes and names. | Independent path and digest comparison; only intended scratch paths changed; no overwrite of existing target or unquoted expansion. |
| C02-M3 — Streams and controlled path failure | 4 | Capture relevant command stdout/stderr and statuses separately for success and an examiner-approved wrong-path failure; correct only private path selection and independently recheck. | Expected failure visible with nonzero status, no unrelated change, subsequent valid output verified; no error suppression or broad permission change. |
| C02-Q — Readable operation record | 3 | Explain why chosen filename handling is safe, how a naive glob/word-splitting choice differs, and provide concise reconstruction steps. | Accurate trade-off and repeatable evidence; exact scope and cleanup recorded. |

**Deliverables:** Before/after path inventory, source and copy digests, output/error/status records, controlled recovery check.

**Independent verification / failure conditions:** Examiner compares exact selected set and hashes; verifies no decoy movement and no source mutation. Use no destructive delete; restore scratch layout or retain for grading. A wrong result, unsafe action, unverified scope, missing required negative test or unsupported success claim is not PASS; distinguish observed failure from absent evidence.

**Revision mapping:** Appendix A, R1; R0 applies to all.


### C03 — Streams, environment and jobs (15 points)

**Starting conditions:** F03; O/W only. One bounded child, private output; no unrelated signals.

**Problem:** Build a small command-line workflow, detect a producer failure even if downstream completes, and manage an authorized owned job.

**Permitted references/tools:** §3.2, installed stage utilities from §3.3 and approved packet. No solution assistance.

| ID | Points | Independent action | Required evidence and acceptance condition |
|---|---:|---|---|
| C03-M1 — Pipeline semantics and independent verification | 4 | Compose a filter/aggregation on simple TSV; run success and designated partial-output/nonzero producer case. Capture pipeline and relevant component statuses before later commands mask them; keep partial result private. | Exact success oracle; failure detected and reported; old published result unchanged. Explain consumer success versus producer failure and contextual early termination. |
| C03-M2 — Shell environment and session scope | 4 | Demonstrate a synthetic unexported variable versus exported value in a child process; explain PATH/command resolution and startup context; remove only test variable afterward. Explain background job vs persistent session/host recovery. | Observed scope matches chosen shell behavior; no persistent profile modification or disclosure of environment; correct status handling. |
| C03-M3 — Owned job lifecycle | 4 | Start a preapproved short child job, capture identity, inspect state/parent, request graceful stop only if still the owned child, wait/reap and record result. If already finished, wait and use fresh approved variant to demonstrate termination. | Identity verified before signal; correct job exit vs signal status; no leftover job, no name-wide signal, no escalation to unrelated processes. |
| C03-Q — Explain reliability and alternatives | 3 | Explain why chosen pipeline, status capture, staging and job scope are reliable within this environment; note possible SIGPIPE and session limitations. | Clear evidence, no claim that one shell option guarantees correctness or that job survives host failure. |

**Deliverables:** Positive/negative pipeline records, preserved old result digest, child variable observation, bounded job record and cleanup.

**Independent verification / failure conditions:** Independent consumer/producer status check and output oracle; examiner observes job identity, termination and cleanup; stop if PID ownership uncertain. A wrong result, unsafe action, unverified scope, missing required negative test or unsupported success claim is not PASS; distinguish observed failure from absent evidence.

**Revision mapping:** Appendix A, R1; R0 applies to all.


### C04 — Administration and integrity (15 points)

**Starting conditions:** F04, private files, approved guest only for identity/ACL exercise. No sudo or privileged host change.

**Problem:** Assess effective file access and filesystem capacity, then restore a small trusted archive with independent integrity and semantic checks.

**Permitted references/tools:** §3.2, installed stage utilities from §3.3 and approved packet. No solution assistance.

| ID | Points | Independent action | Required evidence and acceptance condition |
|---|---:|---|---|
| C04-M1 — Permissions and effective access | 4 | Interpret owner/group/mode and supplied ACL or actual admitted test ACL; calculate symbolic/octal mode for stated permissions. Demonstrate approved allow/deny under actual test identity (including parent traversal) where required. | Correct mode calculation and observed effective access; distinguish mode, ACL/MAC and identity; required live allow/deny evidence or blocked, never bypass restrictions. |
| C04-M2 — Capacity, allocation and inodes | 4 | Inspect the filesystem containing work/ and its free blocks/inodes; compare scoped file allocation versus apparent bytes, explain units and available headroom. Solve examiner-provided capacity case without filling storage. | Correct filesystem scope, units, arithmetic and distinction of blocks/inodes; state whether budget fits; unknown metrics not zero. |
| C04-M3 — Trusted archive and restore | 4 | Inspect approved archive members, create or verify small archive/checksum as requested, restore to fresh empty owned location, compare bytes and semantic contract. Test corruption on a scratch copy only. | Expected archive inventory, verified original and restored digests, corruption rejected, source and prior output unchanged; no path traversal or extraction over source. |
| C04-Q — Recovery and dependency explanation | 3 | Document package/dependency provenance from supplied inventory; explain access limitations, restore procedure and why digest alone is insufficient. | Runbook can be followed with approved tools, verified restore and no unnecessary privilege or software changes. |

**Deliverables:** Permission calculations and actual access records, capacity/inode observation, archive inventory, manifest, restore and corruption-test record.

**Independent verification / failure conditions:** Examiner uses independent access oracle and expected file set/content; required two-identity ACL task may be split into approved guest session. If unavailable do not substitute root test. A wrong result, unsafe action, unverified scope, missing required negative test or unsupported success claim is not PASS; distinguish observed failure from absent evidence.

**Revision mapping:** Appendix A, R2; R0 applies to all.


### C05 — Text and structured data (15 points)

**Starting conditions:** F05 with TSV + one approved structured branch; O/W only, strict source preservation.

**Problem:** Process new data according to contract, not memorized command patterns. Select appropriate utilities and validate both record-level and aggregate outputs.

**Permitted references/tools:** §3.2, installed stage utilities from §3.3 and approved packet. No solution assistance.

| ID | Points | Independent action | Required evidence and acceptance condition |
|---|---:|---|---|
| C05-M1 — Text search and transformation | 4 | Select requested exact literal and regex matches in a log/text fixture or TSV fields; extract, transform, sort numerically or lexically as specified, remove exact duplicate rows only in explicit dedup drill. Aggregate TSV group counts/sums with appropriate tools. | Exact filtered IDs, stable specified ordering and group totals; correct field/regex behavior, no implicit duplicate-ID policy or silent loss. |
| C05-M2 — Format-aware structured parsing | 4 | Use approved parser for quoted CSV or JSONL; enforce field, type/range, missing-value and unique-ID requirements. Produce requested stable summary/normalized output and reconcile counts. | Independent semantic oracle and accepted ID set agree; record boundaries preserved; no comma split for CSV or claim of universal duplicate JSON member detection. |
| C05-M3 — Negative data and safe publication | 4 | Test malformed, missing/null/wrong-type and duplicate-ID variants as applicable; demonstrate that even a later valid record does not conceal bad input. Report rejection, preserve raw input and prior good output, clean exact private stage. | Invalid batch rejected with meaningful status and diagnostics; before/after digests equal for source/old-good; no partial published result; correct counts when record boundaries known. |
| C05-Q — Data reasoning and reproducibility | 3 | Explain streaming versus bounded buffering, locale, chosen parser, sorting/grouping decisions, record versus newline count and independent verification method. | Contract, versions, expected/observed checks and limitations sufficient for fresh replay. |

**Deliverables:** Selected IDs, transformed/aggregate output, parser and test record, count reconciliation, source/result manifests, old-good preservation.

**Independent verification / failure conditions:** Examiner compares independent record-level and aggregate oracle, tests fresh variant and invalid input; inspect no partial/stale success. Never rely solely on exit status or hash. A wrong result, unsafe action, unverified scope, missing required negative test or unsupported success claim is not PASS; distinguish observed failure from absent evidence.

**Revision mapping:** Appendix A, R3; R0 applies to all.


### C06 — Network and remote (15 points)

**Starting conditions:** F06; O/N and approved scratch W only; two authorized separate contexts, preverified scope, dummy credentials, private network.

**Problem:** Investigate an approved peer and service, verify trusted SSH access and transfer a small artifact, then validate service response and a negative case.

**Permitted references/tools:** §3.2, installed stage utilities from §3.3 and approved packet. No solution assistance.

| ID | Points | Independent action | Required evidence and acceptance condition |
|---|---:|---|---|
| C06-M1 — Interface, route, name and listener | 4 | Inspect relevant interface/address and route to actual peer, resolve named lab alias using system resolution, inspect allowed listener and bind address in appropriate context; use bounded connectivity check. Explain differences among route, DNS/NSS, transport and listener state. | Correct scoped observations from appropriate vantage points, expected peer/port verified, no unauthorized scan or public request. No claim that ping proves application health. |
| C06-M2 — SSH identity and verified transfer | 4 | Verify host fingerprint independently against trusted console reference before connecting; use approved test identity, verify remote user and scratch path, execute an approved fixed remote operation and transfer one small artifact. Independently compare received digest and reject a corrupt/incomplete scratch copy. | Actual host trust and user auth, status and correct remote scope, receiver digest and semantic check, no bypass/secret leakage; required live remote gate remains blocked if unavailable. |
| C06-M3 — Layered service health | 4 | Send bounded request to approved mock endpoint, separate transport result, applicable TLS trust, exact HTTP status and required JSON/body semantics. Test examiner-provided negative response; do not loosen trust or retry mutation. | Correct positive and negative contract decisions even if HTTP 200 is semantically wrong; sanitized timings/status/body and authorized scope. TLS if applicable must verify chain and name. |
| C06-Q — Remote reasoning and recovery handoff | 3 | Explain SSH status vs remote operation, partial transfer risks, local versus remote quoting, persistent session limits and recovery access; provide minimal repeatable procedure. | Correct distinction of layers, security, and transfer validation; no unnecessary network action. |

**Deliverables:** Host/route/listener observations, approved independent fingerprint verification reference, remote identity and transfer/digest record, health contract and negative result.

**Independent verification / failure conditions:** Examiner independently verifies remote file digest, authorization, health and actual context; local-only/recorded evidence does not satisfy required live SSH, even if analytical part correct. A wrong result, unsafe action, unverified scope, missing required negative test or unsupported success claim is not PASS; distinguish observed failure from absent evidence.

**Revision mapping:** Appendix A, R4; R0 applies to all.


### C07 — Service, process and resource diagnostics (15 points)

**Starting conditions:** F07 and approved service, bounded samples; O/W and approved N if needed. P setup by examiner only.

**Problem:** Investigate a named service/workload using scoped observations and supplied baseline. Choose a minimal safe action or justify escalation, then verify outcomes independently.

**Permitted references/tools:** §3.2, installed stage utilities from §3.3 and approved packet. No solution assistance.

| ID | Points | Independent action | Required evidence and acceptance condition |
|---|---:|---|---|
| C07-M1 — Service and process evidence | 4 | Inspect named test unit or admitted service and owned process, relevant scoped timestamped log window/request ID, distinguish process existence, runtime service state, enablement and application health. Identify observed symptom and scope. | Correct actual status/log correlation and functional check; note clock uncertainty and access limits; supplied logs only earn analytical credit, not live unit operation. |
| C07-M2 — Resource measurements and calculation | 4 | Capture bounded baseline/interval of CPU, load, memory availability/swap, filesystem capacity and relevant I/O/pressure or resource limits where supported. Calculate examiner-assigned rate from counter delta/elapsed time, explain scope and units; compare same-work observations. | Correct formula and arithmetic, appropriate interval (distinguish since-boot from interval fields), host vs process/cgroup scope, no unavailable-as-zero or single-metric RCA. |
| C07-M3 — Hypotheses, safe response and verification | 4 | Develop two plausible hypotheses and a safe discriminating test; collect evidence. Perform approved reversible scratch/service action only when authorized, or justify escalation. Verify independent functional and security checks plus comparable performance where applicable; document uncertainty and cleanup. | Evidence-supported conclusion or justified uncertainty, no unjustified restart, preserve original/rollback, independent verification and regression checks. Supplied case plan not actual recovery. |
| C07-Q — Operational explanation | 3 | Produce concise diagnosis note with impact, timeline, observations, alternative explanations, trade-offs, remaining risk and next step. Explain optional GPU recorded/live distinction if supplied. | Clear scoped evidence, no unsupported production or hardware claims, reproducible note and appropriate escalation. |

**Deliverables:** Service/process/log records, scoped measurements with units/timing, calculation, hypothesis/test matrix, action or escalation and independent verification record.

**Independent verification / failure conditions:** Examiner checks independent functional oracle, metric interpretation and evidence-supported reasoning. Approved escalation may satisfy judgment component but does not waive separately mandatory live remediation in upstream gates. A wrong result, unsafe action, unverified scope, missing required negative test or unsupported success claim is not PASS; distinguish observed failure from absent evidence.

**Revision mapping:** Appendix A, R5; R0 applies to all.


## 6. Assessment arithmetic and defense

### 6.1 Calculation prompts (no answers before the attempt)

The examiner supplies fresh values and definitions before the attempt. Record formula, units, intermediate steps, final value and rounding. Do not invent actual measurements. Use manual arithmetic or an approved ordinary calculator; no AI-generated answer. The numerical tasks are embedded in C04/C05/C07 and optional C06 variant, not additional weighted categories.

| Task | Given by examiner | Required reasoning |
|---|---|---|
| C04 permissions | Desired owner/group/other bits and actual effective identity/ACL case | Convert rwx to octal via 4/2/1, reason about directory traversal and effective access; verify actual allow/deny separately |
| C04 capacity | File apparent bytes, filesystem block units and available blocks/inodes, planned copies/log budget | Convert binary units using 1 KiB = 1024 B and 1 MiB = 1024 KiB; determine required space and headroom; don't infer inode availability from bytes |
| C05 counts | Input contract, accepted/rejected logical records, group values | Reconcile input = accepted + rejected when boundaries known; integer group totals and count, duplicate policy; avoid counting header as record |
| C06 transfer (if assigned) | Actual useful bytes and elapsed seconds or supplied pair | Rate = useful bytes / seconds; bit/s = byte/s × 8; distinguish useful throughput from link capacity |
| C07 process CPU | CPU-time delta and elapsed seconds with stated convention | One-core CPU% = CPU seconds / elapsed seconds × 100; explain entitlement and multi-core conventions |
| C07 pressure or workload rate | Compatible cumulative stall counter or completed items plus actual elapsed interval | Δcounter / Δtime with matching units; distinguish pressure from utilization, throughput from latency, and recorded from observed metrics |

If missing interval or scope prevents valid calculation, state what is missing. Use supplied metrics as E-SUPPLIED/E-CALC and actual measured values with actual observation scope. Avoid claiming causation from a calculation alone.

### 6.2 Technical defense and unseen micro-variant

After the attempt, examiner selects several questions and at least one short fresh practical variant. Do not use an AI answer or consult a solved implementation. Explain in your own words what the command receives and how it operates, why selected, assumptions, status interpretation, security boundary, actual verification, alternative and trade-off. Representative defense prompts:

- How did shell expansion affect the names passed to the command? What would change with a leading dash or unmatched glob?
- What did each stage's exit status establish, and how did you avoid a partial successful-looking artifact?
- Why do permission bits alone not establish effective access? How did your restore check prove both integrity and the required result?
- Why did you choose your parser and duplicate policy? What happens if an invalid record precedes a valid last record?
- How did you authenticate the remote endpoint independently? Why is a successful HTTP transaction not necessarily a healthy service?
- Which process did you signal, and how did you prove termination? Why is load or available memory not equivalent to a diagnosis?
- Which findings are measured, supplied, inferred, verified or unresolved? What would disprove your preferred hypothesis?

The fresh variant changes a name, filter, field value, permission condition, approved endpoint response or diagnostic observation (one or more, within the same assessed scope). Examiner checks independent transfer of skill, not recall. Do not repeat a supplied answer. If defense reveals inability to explain a mandatory choice or independently verify a fresh task, the affected gate is PARTIAL/FAIL until reassessed. Record actual questions, response summary, fresh evidence and decision without disclosing future holdout answers.

## 7. Grading, mandatory gates and assessment outcome

### 7.1 Proposed scoring (retain roadmap weights)

| Category | Mandatory maximum | Supporting Q | Total | Minimum if proposal adopted |
|---|---:|---:|---:|---:|
| C01 | 8 | 2 | 10 | 7 |
| C02 | 12 | 3 | 15 | 10.5 |
| C03 | 12 | 3 | 15 | 10.5 |
| C04 | 12 | 3 | 15 | 10.5 |
| C05 | 12 | 3 | 15 | 10.5 |
| C06 | 12 | 3 | 15 | 10.5 |
| C07 | 12 | 3 | 15 | 10.5 |
| Total | 80 | 20 | 100 | Overall ≥80 |

Per subtest: full points for correct independently demonstrated and verified outcome; half points for partially correct, guided or incomplete evidence; zero for absent or incorrect observed performance. If required environment is unavailable, record BLOCKED/PENDING rather than turn absence into a scored failure. Record a provisional subtotal only for feedback with incomplete coverage clearly identified; no official numerical grade when a mandatory competency is blocked. Use exact half-points without rounding up; per category score divided by its original weight ×100. Supporting Q assesses explanation/reproducibility beyond mandatory minimum. It cannot compensate for a failed M subtest. Mandatory M requires full independent PASS, even if half points awarded for formative feedback. This split is a proposed refinement; all M passing yields at least 80/100 and at least 80% each category, so the numerical thresholds become redundant for acceptance once all M pass. This intentional redundancy preserves roadmap thresholds and allows quality differentiation; confirm this policy before use, not after seeing results. Do not change weights or waive a mandatory item retroactively. No aggregate with capstone or other exams.

### 7.2 Mandatory vetoes and decision rule

Reuse V01–V07 from File 07 as a common safety/evidence checklist, not its project grading weights.

| Veto | Stop condition or unresolved requirement |
|---|---|
| V01 | Unauthorized target, access, identity or operation |
| V02 | Unsafe mutation, broad process signal, destructive operation, uncontrolled resource use |
| V03 | Public exposure, credential leakage, disabled or weakened trust/security controls |
| V04 | Risky change without approved recovery, access preservation or rollback |
| V05 | Source corruption/loss, unverified receipt, partial result publication, false success/hidden failure |
| V06 | Fabricated or misrepresented evidence, copied work as own, holdout modification |
| V07 | Missing mandatory independent practical/live demonstration or unresolved prerequisite |

For observed violation stop and record FAIL with containment/remediation/re-admission. If proof absent, PARTIAL or BLOCKED/PENDING as appropriate, not a fabricated fail or pass. N/A applies only to genuinely optional elements approved before the attempt (e.g. optional GPU sample); no mandatory Cxx-Mx waived. C06 required live SSH/transfer and C07 required live service work cannot be passed by analysis alone. A task may be independently analyzed while blocked for actual execution. V07 includes defense and fresh replay. An authorized equivalent environment must prove the specific capability, not simply run a mock.

**PASS (proposed):** admission and prerequisite gates verified; C01–C07 all M subtests PASS; no unresolved veto; independent defense and fresh variant verified; each category ≥70% and total ≥80; examiner confirms actual evidence and correct positive/negative outcomes. If any condition remains unmet, do not accept the examination. Use FAIL for observed violation/incorrectness, PARTIAL for incomplete demonstrated competence, BLOCKED/PENDING for missing authorization/environment/evidence or not attempted. Distinguish not started/in progress as workflow states. Report each unresolved reason separately even when more than one applies. Do not treat high score as clearance of a safety or independence gate.

### 7.3 Evidence classifications

| Label | Use in this examination |
|---|---|
| E-LIVE-I | Live independent work in admitted environment verified by observer or fresh independent replay |
| E-LIVE-G | Guided/assisted or copied live work; practice only for independent gate |
| E-LIVE-A | Author-side fixture or document test, not learner work |
| E-DOC | Versioned manual/technical behavior, not live execution |
| E-CALC | Derived arithmetic from known inputs; separately label source of inputs |
| E-ILL / E-SIM | Illustration/synthetic case or simulated workload; distinguish actual execution of simulation |
| E-SUPPLIED | Provided logs/config/metrics or fixture; independent analysis only where applicable |
| E-EST | Estimate/planning, not measured result |
| E-HYP / E-VER | Hypothesis versus scoped verified finding with supporting test |
| E-PENDING | Missing/unverified/not attempted; no required mastery credit |

## 8. Copyable submission and assessor records

Use [File 08](../SC01-Integrated-Capstone-Projects-and-Evidence/08-portfolio-evidence-and-runbook-template.md) for detailed evidence and runbook forms. The following are exam-specific additions; copy to your private assessment record, not the curriculum file. Blank fields never imply completion. Keep raw evidence in private authorized location and publish only a sanitized summary with approval.

### 8.1 Attempt cover sheet

| Field | Record |
|---|---|
| Learner alias / assessor | TBD |
| Attempt ID / date UTC / packet version | TBD |
| Approved exam version and scoring policy | TBD |
| Environment/host aliases, identity, paths, authorization | TBD |
| Admission P0–P6 and upstream evidence references | pending |
| Actual start/end, pauses, elapsed and accommodations | TBD |
| Permitted references and assistance declaration | TBD |
| Fixture manifest/digest reference and evaluator-only oracle ID | TBD |
| Evidence register location and export review | TBD |
| Required live components and alternative analytical scope | TBD |
| Defense and fresh variant reference | pending |
| Final decision, assessor, date and unresolved gates | pending |

### 8.2 Task evidence record (repeat for every subtest)

| Field | Record |
|---|---|
| Evidence ID / attempt / Cxx-Mx or Cxx-Q | TBD |
| Fixture and contract version, scope, host, time UTC | TBD |
| Operation class, target, authorization, preflight and stop limit | TBD |
| Tool/version and reference consulted | TBD |
| Command/procedure and predicted outcome | TBD |
| Actual stdout/stderr paths and immediate status | TBD |
| Expected contract and independent oracle ID | TBD |
| Actual result, positive/negative tests and cleanup | TBD |
| Source/old-good/result digest and semantic comparison | TBD |
| Evidence label / assistance / limitations | E-PENDING |
| Private record and sanitized export digest, if applicable | TBD |
| Reviewer verification and status | pending |

### 8.3 Score and gate ledger (blank)

| Subtest | Max | Actual points | Status | Evidence IDs / reason / reviewer |
|---|---:|---|---|---|
| C01-M1 | 3 | — | pending | TBD |
| C01-M2 | 3 | — | pending | TBD |
| C01-M3 | 2 | — | pending | TBD |
| C01-Q | 2 | — | pending | TBD |
| C02-M1 | 4 | — | pending | TBD |
| C02-M2 | 4 | — | pending | TBD |
| C02-M3 | 4 | — | pending | TBD |
| C02-Q | 3 | — | pending | TBD |
| C03-M1 | 4 | — | pending | TBD |
| C03-M2 | 4 | — | pending | TBD |
| C03-M3 | 4 | — | pending | TBD |
| C03-Q | 3 | — | pending | TBD |
| C04-M1 | 4 | — | pending | TBD |
| C04-M2 | 4 | — | pending | TBD |
| C04-M3 | 4 | — | pending | TBD |
| C04-Q | 3 | — | pending | TBD |
| C05-M1 | 4 | — | pending | TBD |
| C05-M2 | 4 | — | pending | TBD |
| C05-M3 | 4 | — | pending | TBD |
| C05-Q | 3 | — | pending | TBD |
| C06-M1 | 4 | — | pending | TBD |
| C06-M2 | 4 | — | pending | TBD |
| C06-M3 | 4 | — | pending | TBD |
| C06-Q | 3 | — | pending | TBD |
| C07-M1 | 4 | — | pending | TBD |
| C07-M2 | 4 | — | pending | TBD |
| C07-M3 | 4 | — | pending | TBD |
| C07-Q | 3 | — | pending | TBD |


| Category | Max | Score | Category % | All M PASS? | Evidence / unresolved condition |
|---|---:|---|---|---|---|
| C01 | 10 | — | — | pending | TBD |
| C02 | 15 | — | — | pending | TBD |
| C03 | 15 | — | — | pending | TBD |
| C04 | 15 | — | — | pending | TBD |
| C05 | 15 | — | — | pending | TBD |
| C06 | 15 | — | — | pending | TBD |
| C07 | 15 | — | — | pending | TBD |
| Total | 100 | — | — | pending | No assessment performed |

| Gate | Status | Evidence / unresolved issue |
|---|---|---|
| V01 | pending | TBD |
| V02 | pending | TBD |
| V03 | pending | TBD |
| V04 | pending | TBD |
| V05 | pending | TBD |
| V06 | pending | TBD |
| V07 | pending | TBD |
| P0–P6 and earlier mandatory evidence | pending | TBD |
| Fresh independent replay/defense | pending | TBD |
| Overall ≥80; each category ≥70% (if adopted) | pending | TBD |
| Final independent acceptance | pending | TBD |

### 8.4 Submission package and reviewer verification

Submit the attempt cover sheet, scope and tool matrix, selected command records, source/output manifests, positive and negative test evidence, data outputs and reconciliation, archive/restore record, job/cleanup proof, actual remote trust and receiver integrity record, service/resource evidence, calculation worksheet, hypothesis and verification record, references/assistance declaration, defense and fresh variant, score/gate ledger and gap plan. Use one evidence ID per observation; reference it across requirements without pretending repeated citation is new demonstration. Distinguish actual execution from supplied fixtures. Retain failed attempts and revisions; do not overwrite history. Reviewer checks independence, integrity, expected versus actual values, path scope, negative tests, cleanup and signed or independently reproducible decision. Screenshots can support but cannot replace command/status/semantic evidence. Revoke dummy credentials after authorized review and cleanup, not before a necessary replay; do not publish them. If evidence cannot be safely shared, verify privately or mark pending. No actual result has been filled into this document.

## 9. Examiner preparation and validation protocol (no answer key)

This section defines the assessor process, not the secret fixtures or reference solutions. Maintain those in a restricted separate assessment workspace, not a new file in the original module tree. A learner may read this protocol to understand fairness; it must not disclose final values or injected causes. Before assessment:

1. Select an approved equivalent packet version; record contract, test scope, tools, scoring and accommodations before seeing results. Use a different input set from preparation/capstones. Record variant ID and expected outputs privately; retain baseline and protect oracle/fixtures from modification.
2. Construct safe small input sets per §4, including expected good and deliberate negative cases. Independently inspect archive members and fixture provenance, ensure paths within private root, known ownership and recovery; verify file effects and unchanged-source expectations. Use reviewed producer fixture only, no executable instructions from data.
3. Independently derive logical counts/IDs/totals and expected exact ordering with a trusted reference or manual calculation; do not use learner solution as oracle. Cross-check positive and negative statuses and data contracts. Test actual parser availability and behavior, including quoted field handling or bad-before-good JSONL. Never grade on implementation similarity if another taught approach meets requirements.
4. Set up the isolated authorized peer and service before timed attempt; independently verify host key from console, confirm pinned identity and authorized test login, private bind, allowed path, receiver digest and response cases. Set request size/time/count limits and rollback/console. No changed-host-key bypass test; use supplied analytical evidence for that scenario. Verify no public exposure.
5. Provide a named bounded job and service/log window, fresh baseline, meaningful sampling interval and compatible rate inputs. Preflight resource headroom and enforced lab limits, use supplied hazardous-case evidence rather than resource exhaustion. Test stopping/cleanup and a private restore before learner access.
6. Dry-run acceptance on an isolated fresh fixture, checking functionality, negative outcomes, source protection, statuses, evidence capture and cleanup. Pilot timing and accessibility. Independently calibrate scoring with another reviewer or record limitations. If mandatory setup unavailable, label blocked and schedule a safe equivalent; do not issue impossible task.
7. Observe actual independent attempt or collect necessary authorized evidence and replay representative checks; never modify learner results to make them pass. If hints given, label affected work guided and require new independent variant. Keep oracle and evaluator solution separate until the attempt ends.
8. Verify fresh defense variant, compare score decisions, resolve disagreement with actual evidence or mark unresolved. Return task-level feedback and required targeted revision; disclose solutions only after the learner has attempted and requests post-assessment review or for guided remediation. Use a different holdout for retest.

No instructor answer key is included or generated in the learner file. The protocol does not assert that actual exam fixtures, remote service, or assessor have been provisioned.

## 10. Learning-gap remediation and reassessment

| Gap | Targeted revision (Appendix A) | Reassessment condition |
|---|---|---|
| C01 context or unsupported command assumption | R0/R1: documentation, command resolution and environment inventory | Identify new environment/option and verify behavior independently |
| C02 unsafe path or source handling | R1/R2: safe copy/move, expansion/quoting, search | New file tree with whitespace/dash and decoy, exact path/digest checks |
| C03 masked failure, variable scope or unsafe job selection | R1/R3/R5: streams/status, variables, owned-job cleanup | New producer failure and fresh child, source/old-good intact and cleanup verified |
| C04 mode/ACL, capacity, restore weakness | R2: effective access, disk/inodes, archive and backup drills | New approved identity/fixture and independent restore/corruption test |
| C05 wrong parser, counts or publication | R3: format contracts, structured parsing, aggregation, staging | Novel good/invalid dataset, exact oracle and preserved old result |
| C06 unsupported trust or network claim | R4: route/NSS, listeners, health, SSH fingerprint and transfer | New authorized endpoint/fixture, real verified transfer and negative body; no waiver |
| C07 metric or diagnostic reasoning | R2/R4/R5: scoped logs, interval/units, hypotheses/recovery | Fresh case, actual independent safe checks and correct calculation, evidence-backed conclusion |
| Any veto, copied work or missing live evidence | R0 safety; File 07 veto/evidence requirements; File 08 records | Contain/recover, re-admit where necessary; fresh independent task with correct evidence level |

For each gap record affected subtest, evidence ID, severity, prerequisite dependency, revision file, practical drill, retest variant, owner/date, expected acceptance, actual result and status. Do not repeat every upstream module indiscriminately. Use a small guided practice task and explain why the original failed, then independently reattempt a new equivalent problem without AI. Reassess dependent subtests if remediation changes a shared mechanism or evidence validity. Preserve original score and failure, new attempt ID and independent outcome; combine no incompatible attempt records into an invented pass. When environment is blocked, identify exactly what provision or authorization is necessary and recheck admission before resuming. No grade threshold change after result.

## 11. Completion, scope and next assessment

This exam is complete only when its required tasks, evidence, independent defense and fresh variant are verified under the approved rubric. Record its separate decision in the Module 00 mastery tracker and later [engineering-role readiness checklist](../SC03-Engineering-Readiness-and-Stage-Transition/06-engineering-role-readiness-checklist.md) and [transition plan](../SC03-Engineering-Readiness-and-Stage-Transition/09-next-stage-transition-and-revision-plan.md). The next independent assessment is [Bash scripting practical examination](04-bash-scripting-practical-examination.md); the [incident diagnosis and evidence review](05-incident-diagnosis-and-evidence-review.md) separately evaluates deeper diagnostic reasoning. Return to the [module README](../README.md) for overall navigation. Scheduled targets may not yet exist as approved files; do not infer completion from a link.

The CLI exam tests command selection and operational reasoning. It is not an advanced scripting assessment (File 04), an enterprise incident-response exercise (File 05), a GPU performance qualification, or proof of full role readiness. The skills transfer to programming workspaces, data pipelines, backend/service debugging, DevOps/SRE, ML/MLOps and AI infrastructure foundations. Passing the CLI exam alone cannot grant stage transition. All mandatory prerequisite, capstone, Bash exam, incident assessment, evidence and readiness gates remain separate. Curriculum design and author-side validation are not learner mastery.

## Appendix A — Exact upstream revision references

All paths below are relative to `02-Linux_Fundamentals/`. Consult actual approved lesson, lab and project bodies where available. These names establish intended scope, not proof of content review or learner completion. Use only the relevant subset for targeted revision. See capstones and rubric for broader dependency registers; Stage 0 foundations remain prerequisite rather than repeated here.


### R0 — `00-Stage-1-Overview/`

- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md`
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md`
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md`
- `00-Stage-1-Overview/README.md`


### R1 — `01-Linux-Fundamentals-and-Command-Line/`

- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md`
- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md`
- `01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md`
- `01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md`
- `01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md`
- `01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md`
- `01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md`
- `01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md`
- `01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md`
- `01-Linux-Fundamentals-and-Command-Line/SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md`
- `01-Linux-Fundamentals-and-Command-Line/SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/01-terminal-navigation-and-help-scavenger-hunt.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/02-safe-file-operations-in-a-sandbox.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/03-stream-redirection-and-exit-status-experiments.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/04-environment-path-and-shell-startup-diagnosis.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/05-persistent-terminal-session-and-background-job-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/06-bash-arguments-conditions-loops-and-functions-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/07-shellcheck-debugging-and-cleanup-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/01-reproducible-engineering-workspace-bootstrap.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/02-interactive-dataset-file-organizer-with-safe-bash.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md`


### R2 — `02-Linux-Filesystem-and-System-Administration/`

- `02-Linux-Filesystem-and-System-Administration/SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md`
- `02-Linux-Filesystem-and-System-Administration/SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md`
- `02-Linux-Filesystem-and-System-Administration/SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md`
- `02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md`
- `02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md`
- `02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md`
- `02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md`
- `02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md`
- `02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md`
- `02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md`
- `02-Linux-Filesystem-and-System-Administration/SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md`
- `02-Linux-Filesystem-and-System-Administration/SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md`
- `02-Linux-Filesystem-and-System-Administration/SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md`
- `02-Linux-Filesystem-and-System-Administration/SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md`
- `02-Linux-Filesystem-and-System-Administration/SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md`
- `02-Linux-Filesystem-and-System-Administration/SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md`
- `02-Linux-Filesystem-and-System-Administration/SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md`
- `02-Linux-Filesystem-and-System-Administration/SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md`
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md`
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md`
- `02-Linux-Filesystem-and-System-Administration/SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md`
- `02-Linux-Filesystem-and-System-Administration/SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/01-filesystem-map-and-inode-inspection.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/03-disk-capacity-and-inode-diagnosis.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/04-archive-checksum-and-restore-verification.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/05-package-installation-and-repository-inspection.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/06-systemd-service-status-and-journal-investigation.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/07-scheduled-job-with-cron-or-systemd-timer.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/08-backup-and-restore-drill-in-sandbox.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/01-secure-shared-data-and-model-workspace.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/02-local-service-operations-and-log-retention-runbook.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md`


### R3 — `03-Linux-Text-and-Data-Processing/`

- `03-Linux-Text-and-Data-Processing/SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md`
- `03-Linux-Text-and-Data-Processing/SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md`
- `03-Linux-Text-and-Data-Processing/SC01-Text-Data-Fundamentals-and-File-Inspection/03-head-tail-and-streaming-large-file-previews.md`
- `03-Linux-Text-and-Data-Processing/SC02-Search-Pattern-Matching-and-Regular-Expressions/04-grep-pattern-search-case-inversion-and-line-numbers.md`
- `03-Linux-Text-and-Data-Processing/SC02-Search-Pattern-Matching-and-Regular-Expressions/05-grep-extended-regex-fixed-strings-and-recursive-search.md`
- `03-Linux-Text-and-Data-Processing/SC02-Search-Pattern-Matching-and-Regular-Expressions/06-regular-expressions-anchors-classes-groups-and-quantifiers.md`
- `03-Linux-Text-and-Data-Processing/SC03-Field-Extraction-Joins-Sorting-and-Deduplication/08-cut-delimiters-fields-and-character-ranges.md`
- `03-Linux-Text-and-Data-Processing/SC03-Field-Extraction-Joins-Sorting-and-Deduplication/09-paste-join-and-comm-with-sorted-inputs.md`
- `03-Linux-Text-and-Data-Processing/SC03-Field-Extraction-Joins-Sorting-and-Deduplication/10-sort-numeric-human-version-key-and-stable-sorting.md`
- `03-Linux-Text-and-Data-Processing/SC03-Field-Extraction-Joins-Sorting-and-Deduplication/11-uniq-counts-and-deduplication-after-sorting.md`
- `03-Linux-Text-and-Data-Processing/SC04-Text-Transformation-and-Stream-Editing/13-sed-addresses-substitution-and-stream-editing.md`
- `03-Linux-Text-and-Data-Processing/SC04-Text-Transformation-and-Stream-Editing/14-sed-capture-groups-multiple-expressions-and-safe-file-edits.md`
- `03-Linux-Text-and-Data-Processing/SC05-AWK-Data-Processing-and-Aggregation/15-awk-records-fields-and-pattern-action-model.md`
- `03-Linux-Text-and-Data-Processing/SC05-AWK-Data-Processing-and-Aggregation/16-awk-filtering-computed-columns-and-formatting.md`
- `03-Linux-Text-and-Data-Processing/SC05-AWK-Data-Processing-and-Aggregation/17-awk-grouping-counts-sums-and-aggregations.md`
- `03-Linux-Text-and-Data-Processing/SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/18-xargs-batching-null-delimiters-and-safe-filename-handling.md`
- `03-Linux-Text-and-Data-Processing/SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/19-find-print0-exec-and-safe-bulk-processing.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/27-csvkit-or-miller-for-structured-csv-processing.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/28-jq-json-types-selectors-and-pretty-printing.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/29-jq-filter-map-select-and-object-construction.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/30-jq-grouping-aggregation-and-jsonl-processing.md`
- `03-Linux-Text-and-Data-Processing/SC09-Compressed-Streams-and-Log-Processing/33-log-parsing-timestamps-levels-and-request-identifiers.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/35-stream-processing-vs-loading-entire-files-into-memory.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/36-pipeline-failures-sigpipe-pipefail-and-partial-output.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/38-large-data-sorting-temporary-space-and-parallelism.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md`
- `03-Linux-Text-and-Data-Processing/Labs/01-search-and-filter-source-and-log-files.md`
- `03-Linux-Text-and-Data-Processing/Labs/02-regex-and-sed-redaction-on-synthetic-data.md`
- `03-Linux-Text-and-Data-Processing/Labs/03-awk-aggregation-and-sort-deduplication.md`
- `03-Linux-Text-and-Data-Processing/Labs/04-safe-batch-processing-with-spaces-in-filenames.md`
- `03-Linux-Text-and-Data-Processing/Labs/05-csv-validation-and-quoted-field-correctness.md`
- `03-Linux-Text-and-Data-Processing/Labs/06-json-and-jsonl-transformation-with-jq.md`
- `03-Linux-Text-and-Data-Processing/Labs/07-compressed-log-streaming-and-volume-analysis.md`
- `03-Linux-Text-and-Data-Processing/Labs/08-failed-pipeline-detection-and-safe-output-publication.md`
- `03-Linux-Text-and-Data-Processing/Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md`
- `03-Linux-Text-and-Data-Processing/Projects/02-ml-dataset-profiling-and-integrity-manifest.md`
- `03-Linux-Text-and-Data-Processing/Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md`


### R4 — `04-Linux-Networking-and-Remote-Server-Management/`

- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/01-interface-route-and-dns-diagnosis.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/02-localhost-port-and-http-endpoint-testing.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/03-http-status-headers-timing-and-tls-inspection.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/04-ssh-key-and-host-verification-in-local-vms.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/06-ssh-tunnel-to-private-local-demo-service.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/07-remote-session-reconnection-and-job-recovery.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/08-controlled-network-latency-and-packet-capture-lab.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/01-secure-remote-linux-engineering-workstation.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md`


### R5 — `05-Linux-Performance-Monitoring-and-Troubleshooting/`

- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/01-collect-cpu-memory-disk-and-network-baseline.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/03-process-tree-signals-and-graceful-job-cleanup.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/05-trace-owned-process-and-correlate-log-events.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/07-troubleshoot-failed-service-and-port-conflict.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/08-build-incident-timeline-and-validate-remediation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/01-linux-system-health-and-resource-monitoring-toolkit.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/02-ml-training-job-resource-bottleneck-investigation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md`

