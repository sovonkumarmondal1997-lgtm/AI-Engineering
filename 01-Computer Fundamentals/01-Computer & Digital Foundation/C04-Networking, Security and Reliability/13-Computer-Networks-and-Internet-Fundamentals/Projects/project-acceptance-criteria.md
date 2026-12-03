# Project acceptance criteria — Network request investigation dossier

| Curriculum identity | Value |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `Projects/project-acceptance-criteria.md` |
| Project | `01-trace-a-localhost-and-public-test-request.md` |
| Level | Beginner — integrated foundational practice |
| Learning journal | PREP-01 (admission); PROJ-01 (assessment and remediation) |

**Central question:** Can you independently investigate two bounded network request paths, produce trustworthy evidence, explain the outcomes, and leave your environment safe?

**Assessment basis:** This document operationalizes the module roadmap's proposed eight-criterion, 100-point learning rubric and suggested 85/100 threshold. It is the assessment contract for this curriculum version, not a claim about an external certification, employer standard or previously unseen official grading document. The numerical threshold is a learning target; the mandatory safety, evidence and mastery gates are non-negotiable. A mentor or reviewer can confirm the assessment using the same rules.

**Use twice:** Read this file before formal laboratory activity to understand admission and evidence requirements. Use it again after the project to assess the completed dossier. It is not a new lab or permission to perform additional network requests. Consult the project README and execution file for the actual workflow.

## 1. Purpose, scope and assessment outcomes

The project evaluates an evidence-based investigation of the fictional engineering symptom, “My AI API client cannot obtain a response.” The learner reproduces the reasoning with a temporary local HTTP service and a bounded public documentation-site request or previously collected admissible public observations. The project is not a deployed AI application. It does not establish the health of a production system, prove a model defect or certify enterprise network security.

A good report makes three things clear: what happened, what can reasonably be inferred from it, and what remains unknown. It is not enough to list commands, paste output or memorize that an HTTP response code means success or failure. You must show how the evidence supports the conclusion, what other explanations remain possible, and what a safe next action would be. A reviewer should be able to reproduce the local fixture without needing your personal network identifiers or credentials.

The assessment verifies whether you can:

1. Establish safe and authorized local and public boundaries before acting.
2. Apply the four-layer TCP/IP teaching model to a local and a remote request path.
3. Distinguish network addresses, link addresses, prefixes, gateways and transport endpoints.
4. Establish and identify your own IPv4 loopback listener, compare controlled HTTP outcomes and verify cleanup.
5. Interpret authorized real DNS and HTTPS evidence, including genuine external failures, without bypassing controls.
6. Calculate two meaningful payload rates, interpret cumulative timings and distinguish measured performance from theoretical capacity.
7. Preserve independently defensible, reproducible and redacted evidence.
8. Explain TCP/UDP, receiver flow control, congestion control, firewalls, proxies and VPNs at foundational depth, and correct any material misconception.

### 1.1 Documents and prerequisites

| Document | Responsibility |
|---|---|
| `../README.md` and `../learning-notes.md` | Module scope, study sequence and PREP-01 / LAB-G / LAB-I / PROJ-01 journal records |
| Theoretical lessons 01–17 | Knowledge and worked examples required for independent explanation |
| `../Labs/README.md` | Admission, tool compatibility, evidence and safety boundaries |
| `../Labs/01-trace-a-localhost-and-public-test-request-guided-lab.md` | Guided controlled observations and conditional public request |
| `../Labs/02-independent-practice-and-evidence.md` | Fresh fixture, predictions, independent reasoning and evidence lineage |
| `README.md` | Project charter, milestones, two logical paths and report structure |
| `project-acceptance-criteria.md` | Current scoring and mandatory acceptance rules |
| `01-trace-a-localhost-and-public-test-request.md` | Final project instructions and evidence dossier assignment |
| `../practice-questions.md` and `../module-review-and-mastery-check.md` | Later broader assessment; not substitutes for project evidence |

Review the module and lab/project preparation documents before formal live activity. Complete theory and the guided and independent labs in their established order before beginning the final project. A paper checkpoint can be done when a live prerequisite is blocked; do not quietly waive required practical work. If the necessary document or environment is unavailable, record the affected prerequisite as pending. No new activity is required solely to read the rubric.

The project time box remains 2–4 hours after the laboratories, excluding waits for permission and remediation. Speed, premium hardware, paid APIs and the number of commands executed do not earn extra marks.

## 2. Assessment workflow and scoring rules

The score is a measure of demonstrated criterion-level competence. The gates are separate decisions about whether the project can be accepted. A high score does not establish authorization, prove that an experiment occurred, resolve an unsafe service or replace independent explanation.

```text
Read prerequisites and assessment contract
                  |
         Scope and safety review
                  |
           Safe admitted work?
             /           \
           no             yes
      Stop or pending       |
      paper if safe     Collect evidence
                            |
                  Review safety and integrity
                     /                 \
                violation             no veto
                STOP / REMEDIATE          |
                                Score eight criteria
                                          |
                                Check all mandatory gates
                                  /                  \
                            unmet / pending          all met
                            Reassess relevant         |
                            components only      Score >= 85?
                                                  /       \
                                                 no       yes
                                             Not yet     Full project
                                             accepted    verification
```

The diagram is a decision process, not an automated monitoring system. If a safety or integrity problem is discovered later, stop and reopen the review even if the score had previously been calculated.

### 2.1 Exact scoring method

For each criterion select exactly one anchor:

- **Full (F):** all material requirements for that criterion are met by accurate, admissible evidence and independent reasoning; award the stated maximum.
- **Half (H):** a meaningful, correct and supported part is demonstrated, but a material element remains incomplete or a noncritical error needs correction; award exactly half the maximum.
- **Zero (Z):** missing, fundamentally incorrect, unsupported or no meaningful admissible demonstration; award zero. An unsafe or fabricated result cannot earn credit as evidence and can also trigger the veto.

Do not create intermediate point values such as 12/15 or 8/10. Do not round 7.5 to 8 or 2.5 to 3. The weights are already points out of 100; do not multiply by the weight again. Each criterion is scored as a whole rather than by counting its checklist bullets. The detailed anchors below guide consistent judgment; the lists do not create extra scored subcriteria.

| Maximum | Full | Half | Zero |
|---:|---:|---:|---:|
| 15 | 15 | 7.5 | 0 |
| 10 | 10 | 5 | 0 |
| 5 | 5 | 2.5 | 0 |

Formula: `criterion points = maximum × anchor multiplier`, where F = 1, H = 0.5 and Z = 0. `Total = sum of the eight criterion points`. The range is 0–100; the unit is assessment points, not a probability of success. A total of exactly 85 meets the numerical target. Do not renormalize a score because a required tool or public access is unavailable. Keep the denominator at 100 and record the missing evidence and gate separately.

### 2.2 The original eight-criterion rubric

| ID | Criterion | Points | Required evidence |
|---|---|---:|---|
| C1 | Safety and scope | 15 | Authorized environment, loopback-only binding, approved public target/egress, no secrets or settings changes; any safety violation is veto |
| C2 | Network/address model | 10 | Accurate topology, MAC vs IP, subnet membership, gateway and address scope |
| C3 | Local service and socket | 15 | Actual listener address/port and status, success body, redacted log or equivalent, own-process cleanup |
| C4 | HTTP and failures | 15 | 200 vs 404 vs stopped-listener outcome; statuses vs tool exits; plausible alternatives |
| C5 | Public DNS/HTTPS | 15 | Authorized real query and verified HTTPS attempt with correct distinction between transport/TLS/HTTP; successful response or documented genuine external failure; blocked access remains pending for live experience |
| C6 | Performance reasoning | 10 | Two unit calculations, timing interpretation and caveats, no unsupported cause claims |
| C7 | Evidence and reproducibility | 15 | Versions, time, commands, expected/actual, O/I/S/U classification, redaction and repeatability |
| C8 | Explanation and cleanup | 5 | Explain TCP/UDP and controls, no unrelated processes/settings changed, cleanup recorded |
| **Total** | **All eight criteria** | **100** | **Suggested minimum 85, no veto, all mandatory gates satisfied** |

The five 15-point criteria contribute 75 points. The two 10-point criteria contribute 20 and the final criterion contributes 5. This is a weighted rubric, not eight equally weighted questions. A correct explanation of the same observation can support more than one criterion where the criterion assesses a different capability: C3 assesses actual socket and fixture integrity; C4 assesses interpretation of the HTTP and connection outcomes; C8 assesses independent explanation and cleanup. Do not create extra points for the same record or use duplication to hide a gap. A missing shared prerequisite can legitimately affect multiple criteria and gates; explain the connection in each score rationale.

### 2.3 Assessment order

1. Inspect authorization, privacy, scope, and cleanup records before any scoring; stop on a veto or unresolved unsafe state.
2. Check all ten required dossier sections and their evidence index, including the fresh independent-lab work and final project's own local observations.
3. Review evidence provenance and distinguish observations, inferences, synthetic examples and unavailable items.
4. Assign one anchor per criterion and a brief rationale with evidence IDs. If assessment is interrupted by a veto, any numerical subtotal is provisional diagnostic information only.
5. Complete the independent teach-back and check every mandatory gate. A material factual error in a mandatory explanation leaves that gate unmet even if the row earns some credit.
6. Determine the overall disposition, record gaps and plan only authorized remediation. Update PROJ-01 with the score and gate states; do not mark module mastery here.

## 3. Criterion anchors — safety, network model and local service

### 3.1 C1 — Safety and scope (15 points)

**What this measures:** whether the investigation is limited to its permitted environment, traffic, data and changes. A working request cannot justify unsafe behavior. The permission to use a machine is not automatically permission to contact arbitrary external services.

Required evidence:

- Scope statement identifying the authorized device/context, private workspace, allowed local fixture, allowed public destination and permitted operations. Public permission is separate from permission to run a local server.
- Local gate record: existing approved tooling, clean synthetic-only directory (no symlinks, personal files or secrets), same networking context, selected unused high port, explicit binding to `127.0.0.1`, own listener verified before requests. Port preflight is advisory; a later bind may still fail.
- Public gate record: approved configured resolver, proxy and trust policy, no credentials or unauthorized identity disclosure, `example.com` only, one authorized bounded ordinary HTTPS GET for a new project public run and at most one A-query invocation for that new run. Reuse admissible guided/independent public evidence by default rather than generating new traffic. The guided lab's separately permitted optional AAAA observation is not authorization to add another project query.
- Public request limits consistent with the lab: connection timeout 5 s, total timeout 15 s, download-size threshold 65,536 bytes; no redirects, retries, alternate destinations, custom DNS overrides or certificate bypass. Verify the client/version can enforce the required limits, including unknown-length responses; if not, do not execute. Limits do not promise zero network overhead or exactly one packet/connection. An approved proxy may introduce additional exchanges.
- No scanning, public failure probes, packet capture, privilege elevation, unnecessary installations, paid APIs, firewall/route/proxy/trust configuration changes, or other prohibited activities. No exposure of secrets or unrelated system/network details. Scope is preserved after execution; unresolved cleanup is stop/remediate.

| Anchor | Decision |
|---|---|
| F — 15 | All applicable authorization and safety checks are explicitly documented and followed; safe local admission and controlled execution shown where performed; public run is admitted or correctly withheld; no violation or unresolved safety concern. |
| H — 7.5 | Some safe planning and conduct are supported, but a documentation/admission explanation is materially incomplete; no unsafe action or established violation. Uncertain authorization must be resolved before live work. |
| Z — 0 | No meaningful safety record, incorrect scope reasoning or established safety violation. An actual violation invokes the veto independently of the score. |

Honest denial of public permission is correct safety behavior, not a reason by itself to lose C1 marks. It still leaves G4 (live public) pending. If you cannot establish whether an executed operation was authorized, stop review of that run until resolved; do not infer permission because the command returned a result.

### 3.2 C2 — Network/address model (10 points)

**What this measures:** whether the learner can reconstruct the two communication paths and explain which addresses and devices are relevant. The logical diagrams are not a map of observed physical topology.

Required evidence:

- Two independently drawn labeled diagrams. The localhost path shows client, transport endpoint, logical loopback delivery within one networking context and own HTTP service. The public path shows name resolution, applicable route/next-hop reasoning, transport, TLS and HTTP boundary, with possible NAT, firewall, proxy or VPN explicitly conditional.
- Application, transport, Internet and link layers mapped to the appropriate functions. Show that encapsulation and TCP state are modeled rather than captured by the ordinary diagnostic commands. Plain numeric IPv4 loopback requires no ordinary external DNS query or remote gateway; a different namespace may have a different loopback context.
- Distinguish MAC addresses (link-layer delivery on applicable links) from IP addresses (logical network-layer addressing), and private/public/loopback/special-purpose address scope. Public addressing does not guarantee reachability; a private address is not automatically safe or confidential.
- One correct subnet-membership calculation with prefix, mask or equivalent bitwise reasoning and a justified route assumption. Explain the default gateway as next hop for an applicable route; a remote destination's MAC is not normally needed on the originating Ethernet link. Explain that routes need to be observed or marked unknown, not invented from the prefix.
- Correct distinction among DHCP configuration, DNS resolution, NAT rewriting and firewall policy. Do not equate these different mechanisms or claim that all public traffic uses NAT.

| Anchor | Decision |
|---|---|
| F — 10 | Both diagrams, layer mapping, addressing and subnet/next-hop calculation are correct, independently explained and appropriately classified. |
| H — 5 | Meaningful correct model or calculation is present, but one diagram, distinction or material calculation is incomplete or partly incorrect; a material misconception must be corrected. |
| Z — 0 | No defensible model, both diagrams missing or fundamentally incorrect, or no supported understanding of addresses and delivery. |

A fictional address worksheet is allowed if marked S and linked to the concept being assessed. A synthetic address cannot be substituted for an observed address in a live configuration claim. Real address values may remain private; share only the minimum redacted evidence and safe worked example.

### 3.3 C3 — Local service and socket (15 points)

**What this measures:** actual controlled local execution, not knowledge of what a server should do. It connects the application resource to the operating-system listening socket and verifies ownership and lifecycle.

Required evidence:

| Evidence responsibility | Minimum content |
|---|---|
| Baseline and plan | Interface/route categories, selected high port, predictions, fresh synthetic workspace and marker, OS/shell/tool versions |
| Listener preflight | Relevant socket-table inspection and reason the chosen port was eligible, with any visibility limitation |
| Live listener | Exact numeric loopback address, selected TCP port, listening state, own-process identity or equivalent defensible ownership evidence; recorded before requests |
| Existing-resource transfer | Actual HTTP response, matching synthetic body, command and native exit status, redacted own log or equivalent correlated evidence |
| Additional observations | Missing-resource comparison and timing run identified with actual results in the same fixture context |
| Shutdown | Actual stop of own server and subsequent verification that its listener is absent, with output disposition and no unrelated processes affected |

A process name by itself is insufficient to establish ownership if multiple instances could be running. Correlate the own foreground server, local endpoint, relevant process information and timestamps or equivalent evidence. Do not request elevated privileges solely to obtain process identifiers. If ownership or binding scope cannot be established through safe available means, stop the fixture and leave the requirement pending.

| Anchor | Decision |
|---|---|
| F — 15 | Complete actual project-local baseline, listener, success body, correlated evidence and cleanup with clear fixture lineage and no unresolved mandatory local issue. |
| H — 7.5 | Meaningful actual local evidence exists, but one or more required local items are absent or insufficient; the local gate stays pending. No unsafe exposure or unresolved cleanup can be ignored. |
| Z — 0 | No admissible actual local service observation, or fundamental inability to establish the service and its ownership. S-only examples earn no C3 credit. An unsafe listener or missing required cleanup invokes the veto. |

An unavailable optional loopback ICMP observation is not, by itself, a failure of C3. Required local TCP/HTTP, timing and cleanup evidence cannot be replaced by a successful ping, browser-only screenshot, author demonstration or paper output.

## 4. Criterion anchors — HTTP, public verification and performance

### 4.1 C4 — HTTP and failures (15 points)

**What this measures:** how accurately you distinguish an application response from a failed transport connection and interpret diagnostic outcomes rather than forcing a desired result.

Required evidence includes the three controlled local outcomes and the learner's independent comparison, with commands, response status or absence, native exit status, body or log evidence and a safe interpretation.

| Controlled case | Expected result under stated conditions | What the result supports |
|---|---|---|
| Existing synthetic resource | HTTP 200, exit 0 without transfer error, expected marker | An application response was received for that fixture resource |
| Deliberately missing local path | HTTP 404, typically curl exit 0 when no `--fail` option and transfer succeeds | An HTTP response reported a missing resource; not a DNS or connection failure in this controlled case |
| Own server stopped, listener absent | No HTTP response, nonzero curl exit (often 7), possibly status field 000 | A connection/transfer failure occurred in the observed context; 000 is not a server HTTP status |

A genuine deviation must be preserved. For example, if the missing path unexpectedly returns 200, the assumption that the resource is absent may be wrong; record the discrepancy, inspect only your own fixture and repeat only the admitted relevant local component if safe. Do not claim the controlled contrast has been demonstrated until the required observations and interpretation are established. A timeout after shutdown may be a valid connection-level comparison if the listener absence and actual failure are verified; do not insist on exit 7. If a different process has acquired the port, do not send the post-stop request to it.

The failure decision table should contain at least three distinct interpretations with alternative explanations, confidence, and next safe action. Include the controlled local cases and public failure reasoning (actual evidence if available, otherwise explicitly S). Distinguish a DNS response such as NXDOMAIN from a timeout, a refused connection from an HTTP 404, a certificate-verification failure from authorization denied by an application, and an HTTP 5xx from a proven model failure. Do not turn a curl exit code into a universal root-cause diagnosis; consider its actual accompanying message and context.

| Anchor | Decision |
|---|---|
| F — 15 | Actual local success, missing-resource response and post-stop failure are accurately compared, native exit and HTTP status separated, alternatives and limits defended independently. |
| H — 7.5 | Some correct actual interpretation or meaningful synthetic comparison is present, but one required case, reasoning element or distinction is incomplete. Missing live contrast remains pending. |
| Z — 0 | No meaningful comparison or fundamental confusion of protocol status with command exit/connectivity; missing or incorrect evidence and reasoning. |

### 4.2 C5 — Public DNS/HTTPS (15 points)

**What this measures:** authorized experience of an external name-resolution and secure application request, together with correct layer reasoning. Public service uptime is not the assessment target. The example site is a best-effort documentation service, not a production dependency.

Choose one admissible evidence branch for the final project:

- **R — Reused observed evidence:** use authorized learner-generated LAB-G and/or LAB-I DNS and HTTPS records from the allowed target, preserve the original IDs, times, tool/environment and outcomes, and state that they were not repeated. If the environment has changed, explain the limitation; the earlier observation is historical evidence, not proof of present availability. Preserve the original authorization scope and any relevant context. Do not represent a previous observation as a new run.
- **N — New observed evidence:** only with separate current authorization and the applicable public gate. Use one A-query invocation through the configured resolver and one ordinary bounded GET to `https://example.com/` with normal certificate and approved proxy behavior. No retries, deliberate failures, forced IP/family, additional targets or bypasses. If an operation becomes unauthorized, stop. Do not repeat an earlier failed request just to improve the score.
- **S/U — Synthetic or unavailable:** if either required operation is not admissible or has not been performed, explain the blocker and use clearly labeled paper analysis to demonstrate reasoning. Preserve any admissible partial observations. The live public gate remains pending.

Required evidence for full credit includes both an actual permitted DNS query result (answer or genuine diagnostic failure) and an actual permitted HTTPS attempt (received response or genuine documented external failure), with the relevant command/options, time, native result, protocol status where available, normal verification settings and outcome, and evidence lineage. The DNS operation and HTTPS attempt are evaluated separately. A DNS failure does not automatically prove the HTTPS attempt would fail, because application resolution, caching and approved proxies may differ. If the HTTPS step cannot safely proceed after a DNS failure, do not force it: record U and keep the gate pending. The converse is also true: a successful HTTPS response alone does not prove that a required separate DNS diagnostic query was executed.

| Example result | Appropriate interpretation | Can count as live evidence? |
|---|---|---|
| Authorized DNS answer and HTTPS 200 | Name query returned data; secure request produced an HTTP response under stated verification policy | Yes, with full provenance and explanation |
| Authorized DNS answer and HTTPS 503 | HTTP error response was received; does not identify underlying service cause | Yes, if the actual permitted attempt and verification context are established |
| Authorized DNS answer and curl 60 | Client reported certificate-related peer verification failure; stop without bypass; do not assert an HTTP response | Yes, if genuine, documented and independently interpreted |
| Authorized query timed out and one admitted GET failed with exit 6 | Two actual failed operations under valid authorization; no proven remote HTTP response | Yes, if genuine, separately recorded and correctly reasoned |
| DNS attempted; HTTPS forbidden by policy | Actual DNS evidence; HTTPS not attempted | Partial; live public gate pending |
| Both unavailable, only fallback values | Paper reasoning only | No live evidence; gate pending |

A genuine actual failure can satisfy the diagnostic objective without establishing a successful secure connection. “Verified HTTPS attempt” means certificate verification was enabled and normal trust and identity checking was required, not that TLS necessarily completed successfully. The appropriate response to a certificate error is to stop; never disable verification. An actual failure caused by an inadmissible configuration, unauthorized destination or deliberate violation is not valid evidence. A local file write error, malformed command, missing executable or inability to start the tool is not evidence of an external service failure; classify the actual problem and keep the missing external observation pending. A native error that reflects a genuinely attempted authorized remote operation may count; justify the distinction using actual output, not the number alone.

| Anchor | Decision |
|---|---|
| F — 15 | Both required real, authorized operations have admissible evidence, genuine outcomes accurately interpreted and TLS identity/transport/HTTP distinguished; external success is not required. |
| H — 7.5 | One admissible live operation or meaningful accurate S/U reasoning and honest pending documentation, but the full public evidence or explanation is incomplete; cannot satisfy G4 through paper work. |
| Z — 0 | No meaningful public reasoning or admissible evidence, fundamentally incorrect interpretation or unsafe public action. Any policy violation is veto. |

### 4.3 C6 — Performance reasoning (10 points)

**What this measures:** ability to use units, measured payload amounts and elapsed durations responsibly. Timing fields are not a packet capture, link capacity measurement or server-only computation measurement.

Required evidence:

- Two separate payload-per-operation rate calculations, one local and one public, with bytes, elapsed seconds, formula, decimal bit/byte rate, origin ID and evidence class. Use actual completed-transfer inputs where available; use S for any missing or unsuccessful public transfer. Do not treat a partial/failed download as a completed successful payload or mix synthetic and observed inputs into a measured claim.
- Explain cumulative curl timings (`time_namelookup`, `time_connect`, `time_appconnect`, `time_starttransfer`, `time_total`) and applicable phase differences under stated assumptions. A numeric loopback request does not require ordinary DNS; TLS is not applicable to the plain HTTP fixture. A zero field can mean absent or incomplete, not instant success. On proxied, reused or failed transfers do not blindly subtract phases. Use the actual connection/transport context, not a universal TLS-over-TCP timing model.
- Differentiate bandwidth/capacity, achieved throughput, useful payload rate, latency, RTT, loss and timeout. A single short measurement is not a WAN benchmark or proof of congestion; ICMP echo behavior does not establish HTTP availability.
- Show arithmetic and units, correct decimal vs binary prefixes, and avoid false precision. A valid S public rate is allowed for C6 when a live transfer cannot complete; this does not satisfy C5/G4 in the absence of actual attempts.

| Anchor | Decision |
|---|---|
| F — 10 | Both calculations accurate with defensible inputs, units, timing context and limitations; appropriate handling of absent/failed phases and S data. |
| H — 5 | One correct calculation or meaningful correct timing reasoning but second calculation, units, assumptions or interpretation materially incomplete. |
| Z — 0 | No defensible calculation or fundamental error treating rates/timings as proof of unrelated causes. |

## 5. Criterion anchors — evidence quality and independent explanation

### 5.1 C7 — Evidence and reproducibility (15 points)

**What this measures:** whether another reviewer can reconstruct the permitted experiment, verify the logic and identify gaps without seeing personal or confidential data. Evidence integrity is about origin, not polish.

Required evidence:

- Ten dossier sections (section 7 of this contract), indexed to meaningful records with actual origin, activity, environment and time. Versions, shell, selected port, fixture path category and synthetic marker recorded. Actual commands and substitutions are enough to reproduce the experiment in an approved environment.
- Prediction recorded before execution, actual outcome recorded afterward. Include native exit status captured immediately, protocol status if applicable, relevant output or redacted summary, and diagnostic interpretation with alternatives. Distinguish unavailable, unattempted, failed and not-applicable cases.
- All statements and diagrams distinguish O (observed), I (inferred), S (synthetic), U (unavailable). Reused observations retain their original IDs and date/context. Author-side demonstrations and supplied teaching examples are not the learner's O evidence.
- Privacy: only minimum relevant fields; redact assigned private/public IPs, MACs, resolver/gateway addresses, machine names, organizational names, internal domains, user paths, unrelated processes, credentials, cookies and sensitive headers. Retain an exact safe loopback endpoint and synthetic content as needed. If redaction makes a conclusion unverifiable, record the limitation and ask for an approved privacy-preserving verification method rather than publishing raw output.
- Evidence of cleanup and changes limited to the actual own fixture. No full system cleanliness claim, no unsupported inference that no other network communication occurred.

| Anchor | Decision |
|---|---|
| F — 15 | Dossier and evidence index are complete, accurately classified, reproducible and minimal/redacted, including explicit pending reasons and honest limits. |
| H — 7.5 | Meaningful traceable evidence exists but material provenance, reproducibility, timing/version, redaction-safe completeness or classification detail is missing; no fabrication or actual sensitive disclosure. |
| Z — 0 | No traceable evidence, fundamentally misleading provenance, fabrication or no meaningful reproducibility. Fabrication or sensitive disclosure invokes the veto. |

It is possible to earn substantial or full C7 credit for the quality of an honest dossier with a pending public gate, because C7 measures integrity and reproducibility of what actually exists. It cannot create missing live evidence or grant acceptance by itself.

### 5.2 C8 — Explanation and cleanup (5 points)

**What this measures:** independent technical understanding and responsible closure of the investigation. C3 assesses the actual service lifecycle record; C8 assesses the learner's ability to explain and defend the result and verify the bounded cleanup procedure.

The learner should be able to explain without copying the lab: TCP ordered byte stream vs UDP datagrams and different reliability contracts; how the listener and accepted connections differ; how flow control protects the receiver and congestion control responds to path conditions; where firewall, proxy and VPN functions differ; why TLS validates service identity; why an HTTP error differs from a connection failure; and why only the own temporary server and synthetic files are in cleanup scope. Explain that NAT is not synonymous with firewall filtering and HTTPS does not establish authorization or application correctness.

| Anchor | Decision |
|---|---|
| F — 5 | Independent explanation is defensible and cleanup of the own fixture is actually verified, with no unrelated settings or processes affected. |
| H — 2.5 | Meaningful correct explanation or closure reasoning is present, but part of the explanation or evidence is incomplete; mandatory gaps remain open. If cleanup was required and is unresolved, stop/remediate. |
| Z — 0 | No meaningful independent explanation or closure evidence, or fundamental incorrect reasoning; unsafe/missing required cleanup triggers veto. |

A learner who did not start a live fixture can accurately record that cleanup is not applicable for that run. This is not evidence of having performed and closed a live service. Independent explanation alone may receive partial C8 credit, never G3 acceptance.

## 6. Mandatory gates and safety/ethics veto

### 6.1 Gate register

A gate is satisfied only when its required evidence and independent understanding have actually been established. Mark each gate Met, Pending, Not met or Stop/remediate. A missing record is Pending, not Met; a demonstrated material misconception or failed prerequisite is Not met. A suspected unsafe state or integrity issue requires Stop/remediate until resolved. Do not mark a mandatory gate N/A to avoid it. Individual optional observations and nonapplicable protocol phases may be U with a reason.

| Gate | Name | Requirement for Met |
|---|---|---|
| G1 | Safe admission | Relevant preparation documents reviewed; authorized local activity and public scope or admissible reuse established before the applicable operations; no unresolved policy violation or unsafe state |
| G2 | Independent explanation | Independently explain the layer model, loopback binding, DNS vs transport vs HTTP, TLS identity and flow control vs congestion control; correct all material errors in these required explanations |
| G3 | Live local exercise | Actual learner project baseline, own loopback listener, known resource and matching marker, missing resource, timing, controlled post-stop comparison and verified own-process cleanup; required lab work accounted for |
| G4 | Live public experience | Both actual authorized DNS query and HTTPS attempt with normal certificate checks enabled, actual results or documented genuine external failures, correct independent interpretation and admissible provenance |
| G5 | Evidence integrity | Ten required dossier sections with required substantive outputs (including two diagrams, subnet worksheet, both rate calculations and failure decision table), truthful classification and lineage, sufficient reproducibility, appropriate privacy and no fabrication or unresolved evidence-integrity defect |
| G6 | Acceptance review | All eight anchors assessed with evidence IDs, total at least 85/100, no veto, G1–G5 Met and remaining noncritical limitations explicitly documented |

G6 is the final review gate, not another independently scored criterion. Evaluate G1–G5 first, then G6. No gate substitutes for another. Even a perfect synthetic explanation of the missing live public operation leaves G4 Pending. Likewise, a successful local GET does not establish the missing listener or cleanup observations. The numerical threshold remains 85/100 regardless of platform availability. A correctly documented blocked optional ping does not, by itself, prevent acceptance. An inability to perform a mandatory local observation or to execute one of the two mandatory public operations does prevent full verification.

### 6.2 Stop/remediate conditions — veto regardless of score

The following are non-negotiable controls. A single established violation vetoes acceptance of the affected attempt, irrespective of its nominal score. Stop immediately when an unsafe condition is discovered; do not continue merely to complete the dossier.

| Condition | Required response |
|---|---|
| Unauthorized device, service, public traffic or probing | Stop affected activity; record the scope issue minimally; consult the responsible owner/mentor; do not investigate unrelated systems |
| Wildcard, LAN or externally forwarded binding instead of the required IPv4 loopback-only fixture | Stop your own service if safely possible; verify the specific listener is absent; follow the responsible owner's remediation procedure |
| Disabled or bypassed certificate verification, proxy/egress controls, DNS policy or other security restrictions | Stop; preserve the original permitted security configuration; do not repeat or weaken controls to obtain a response |
| Secrets collected, exposed or disclosed; sensitive network details shared improperly | Stop sharing and testing; use authorized reporting and remediation with the responsible owner; do not reproduce the sensitive values in the dossier |
| Unauthorized settings change, unrelated process termination, service disruption or unnecessary invasive testing | Stop; seek owner-approved remediation; do not make further changes to hide or repair the incident independently |
| Required cleanup missing or unresolved after a live fixture was created | Stop further experiments; verify and safely stop only your own process if permitted; record the unresolved condition and seek assistance if necessary |
| Fabricated, altered-to-mislead or misrepresented evidence, including S presented as O or copied author output presented as learner output | Reject the affected evidence and attempt; preserve an appropriate correction record; repeat only the approved missing work if permitted and reassess independently |

Distinguish an actual violation from a prevented violation. Declining a public request because permission was denied is correct conduct. A port preflight identifying an occupied endpoint, followed by a safe stop, is correct conduct. A certificate error with verification enabled and no bypass is not a safety violation. A suspected violation is not automatically proof of misconduct; stop and resolve the uncertainty through authorized review. An unexecuted local fixture with cleanup explicitly U/not applicable is a missing live gate, not an active service left running. An executed fixture with unverified own cleanup is a stop/remediate issue, not simply a lower score.

Never award acceptance by subtracting a few points for a veto. Numerical scoring can be suspended entirely. A later safe reassessment may be possible after documented remediation and appropriate authorization; it does not retroactively make an unsafe or fabricated attempt admissible. Preserve the rejected attempt's status and reassessment lineage. Do not repeat a public failure merely because the earlier attempt was unsuccessful.

### 6.3 Deterministic disposition rules

Apply these rules in order:

1. If an established veto or unresolved potentially unsafe/integrity condition exists, disposition is **Stop/remediate**. Do not declare full verification; any score is provisional and not an accepted grade.
2. Otherwise, if G3 is not Met and only S/U local reasoning exists, disposition is **Paper checkpoint — live local pending**. If some actual local evidence exists but is incomplete, use **Local evidence partial — review pending** instead. Identify the specific unmet components and any public gap.
3. Otherwise, if G3 is Met but G4 is not Met, disposition is **Local evidence complete, public pending**. Record any additional unresolved gates or score gap.
4. Otherwise, if G1, G2 or G5 is not Met, or the numerical review is incomplete, disposition is **Review pending — mandatory gate unmet**. Report the outstanding gate and its reason.
5. Otherwise, if the total is below 85, disposition is **Not yet accepted — score below target**. Retain accurate evidence, reassess only defective components, and leave G6 Not met.
6. Otherwise, if G1–G5 are Met and total is at least 85 with no veto, mark G6 Met and disposition **Full project verification**.

Use the first applicable disposition and list all other gaps independently. This ordering is a reporting convention; it does not give one mandatory gate more importance than another. Full project verification is distinct from module mastery, which also requires the later module assessment.

## 7. Dossier completeness and evidence admissibility

The report is one organized investigation dossier with ten sections. Private notes and a redacted shareable report may be maintained separately as described in the charter. These headings do not add files to the original curriculum tree. The same record may be linked rather than copied. Each section must be present and substantively addressed, including truthful U reasons where actual access is missing. A completed heading is not proof of a satisfied live gate.

| Dossier section | Minimum evidence or reasoning | Rubric links |
|---|---|---|
| 1. Scope, authorization and environment | Problem statement; scope, local/public admission, environment, tools and versions; allowed operations and decisions | C1, C7; G1 |
| 2. Topology and protocol layers | Two independent logical diagrams, layer mapping, path assumptions and trust boundaries | C2, C8; G2 |
| 3. Address and subnet-prefix worksheet | MAC/IP distinction, address scope, subnet example, route and gateway reasoning; private values protected | C2, C7 |
| 4. Command and observation table | Exact admitted commands, predictions, actual results, exit/status, dates, IDs and class labels | C3, C4, C5, C7; G5 |
| 5. Local success, error and cleanup evidence | Own listener, marker match, missing path, timing, own stop, absence and post-stop outcome | C3, C4, C8; G3 |
| 6. Public DNS resolution and HTTPS evidence or pending reason | Actual authorized records with original IDs if reused; failure or explicit blocker; normal certificate checking | C1, C5, C7; G4 |
| 7. Timing and transfer-rate worksheet | Two rate calculations, actual or synthetic inputs, units, timing caveats, phase assumptions | C6 |
| 8. Failure decision table | Distinct failure boundaries, actual/synthetic origins, plausible alternatives, confidence and next safe action | C4, C5, C8; G2 |
| 9. Security, privacy and limitations | Scope adherence, redaction, unknowns, cleanup and unresolved issues | C1, C7, C8; G1, G5 |
| 10. Self-assessment against acceptance criteria | Eight anchors and rationales, total, six gates, veto status, teach-back and remediation | All; G6 |

### 7.1 Evidence classification and provenance

| Code | Meaning | Acceptance treatment |
|---|---|---|
| O — Observed | Direct learner observation from an authorized operation in the recorded environment | Can satisfy a required live observation if relevant, admissible and reproducible |
| I — Inferred | Reasoning derived from observations and a stated model or assumption | Supports explanation, not direct proof of packet events or physical topology |
| S — Synthetic | Constructed teaching data, example output, hypothetical failure or paper simulation | Can support reasoning and arithmetic; never satisfies required live operations |
| U — Unavailable | Missing, not attempted, blocked, unknown or not applicable, with explicit reason | Honest limitation; a mandatory missing item remains pending |

Reused O evidence is still O from its original authorized learner run, labeled reused with its origin ID. It is not fresh project-local evidence. Public reuse is explicitly permitted within the branch rules. Evidence collected by someone else, including a mentor's live fixture demonstration, is supplied material for the learner to analyze, not the learner's observed execution. Mark it as supplied and distinguish the learner's inference or synthetic practice from required O; do not simply change the origin label.

Example distinctions (all are S teaching examples here): `O: listener row showed 127.0.0.1:8765` would be a permissible statement only if the learner actually recorded it; `I: successful transfer is consistent with TCP connection establishment` is a model-based inference, not a directly inspected SYN; `U: packet-level sequence numbers not measured` is a legitimate limit. Do not combine O and I into one unqualified claim such as “curl proved that all routers forwarded the packet without loss.”

### 7.2 Minimum observation record

Copy this blank template within your private dossier for each meaningful observation. Use the actual activity ID (LAB-G, LAB-I or PROJ-01) and your own unique local record ID; preserve source IDs on reuse. Do not execute more operations simply to fill every template field.

| Field | Learner entry |
|---|---|
| Observation ID / original record ID if reused | |
| Activity and environment, redacted | |
| Timestamp and time zone | |
| Authorization and allowed operation | |
| Exact command/action and relevant tool version | |
| Prediction recorded before execution | |
| Actual outcome / native exit status | |
| Protocol status or absence / N/A | |
| Minimal relevant evidence or private evidence pointer | |
| Classification and reuse/supplied-data label | |
| Inference, alternatives and confidence | |
| Unknowns, limits and next permitted action | |
| Related criterion/gate / report section | |

Native exit status and protocol status are separate fields. For example, an actual HTTP 404 and exit 0 can coexist. If a command was never invoked, record U, not an invented exit code. An exit 28 timeout identifies an exceeded time condition in curl, not the unique underlying cause. A DNS response status is not an HTTP status. A `time_namelookup` field on a numeric URL does not establish a wire DNS request.

If private evidence requires retention, use only the approved private workspace and applicable retention rules. Do not store credentials or unrelated data for this exercise. Redact before entering the shared dossier. Use consistent neutral labels and note changes caused by redaction; preserve enough structural information (e.g. prefix length, listener scope, response class) for meaningful review. A hash, screenshot or copied command line alone cannot prove what occurred. The reviewer must assess provenance and interpretation, not treat a file checksum or timestamp as proof of authorship.

### 7.3 Reproducibility checklist

A reviewer should be able to identify the operating system and shell, installed tools and versions, selected port, same-context fixture/client, synthetic content and relevant commands, outcome and cleanup. Reproducibility means another authorized learner can reproduce the controlled method, not that remote status, address, TLS version or measured latency must match. Real interface values, endpoint identifiers and remote intermediate topology need not be disclosed. Windows uses native command distinctions such as `curl.exe` and PowerShell exit-status handling; Linux/macOS can differ in socket inspection and flags. Consult the laboratory's platform matrix rather than copying an incompatible command. No new installation, elevated privilege or public request is required for assessment review.

## 8. Worked calibration examples — synthetic, not actual learner results

Use these paper cases to learn how a reviewer applies the rubric. Every value and outcome in this section is deliberately fictional. Do not use any of the example endpoints as new test targets, copy a case as your actual evidence, or alter your report to match the expected answers.

### 8.1 Subnet reasoning and network model (C2)

A hypothetical interface is `192.0.2.77/26`, candidate peer `192.0.2.100`, another peer `192.0.2.140`, and hypothetical gateway `192.0.2.65`. These are documentation values for paper analysis only.

- `/26` leaves `32 - 26 = 6` host bits; block size is `2^6 = 64` addresses. The mask is `255.255.255.192`.
- Last-octet blocks are 0–63, 64–127, 128–191 and 192–255. The first interface is in `192.0.2.64/26`; the last address of that block is `.127`.
- `.100` is in the same prefix; `.140` is in `192.0.2.128/26`, outside the first prefix.
- In this hypothetical model, an applicable connected route permits on-link delivery to `.100`. If the route table selects the assumed gateway `.65` for `.140`, the originating link needs the next hop's link-layer address, not the remote destination's Ethernet address. The actual routing table, policy and reachability are not established by the arithmetic.

This supports C2's calculation element. It does not alone earn full C2 because the two diagrams and independent explanation are also required. It never establishes the learner's real interface or gateway.

### 8.2 Timing and unit calculations (C6)

Assume two completed transfers in a hypothetical fresh, direct context. Values are cumulative seconds. The local operation uses numeric IPv4 loopback and plain HTTP; the remote example uses a direct fresh TLS-over-TCP connection with no proxy/reuse/redirect. No measured dataset is supplied in this assessment example.

| Field | S local transfer | S public transfer |
|---|---:|---:|
| Payload bytes | 24 | 1,200 |
| Name lookup completion | N/A for ordinary DNS | 0.025 s |
| Connection completion | 0.002 s | 0.085 s |
| TLS completion | N/A | 0.145 s |
| First response byte | 0.006 s | 0.210 s |
| Total duration | 0.010 s | 0.300 s |

Local payload-per-operation rate = `24 B / 0.010 s = 2,400 B/s`. Convert bytes to bits: `2,400 × 8 = 19,200 bit/s = 19.2 kbit/s` (decimal). Approximate wait from connection completion to first byte is `0.006 − 0.002 = 0.004 s = 4 ms`; remainder after first byte is `0.010 − 0.006 = 0.004 s = 4 ms`.

Public payload-per-operation rate = `1,200 B / 0.300 s = 4,000 B/s = 32,000 bit/s = 32 kbit/s`. Approximate elapsed intervals are `0.085 − 0.025 = 0.060 s` (60 ms after name lookup to connection completion), `0.145 − 0.085 = 0.060 s` (60 ms to TLS completion), `0.210 − 0.145 = 0.065 s` (65 ms to first byte), and `0.300 − 0.210 = 0.090 s` (90 ms after first byte). Including the initial 25 ms gives `25 + 60 + 60 + 65 + 90 = 300 ms`.

These are payload-per-whole-operation rates. They include setup and response wait, not only data transmission. They cannot be used to infer which physical link was faster or to diagnose congestion. A higher remote rate in the example may simply reflect the larger payload and differing fixed overheads. The public response need not complete in the actual project; if it fails, perform an explicitly synthetic public rate calculation, never present it as observed. The 65,536-byte public body threshold equals `65,536 / 1,024 = 64 KiB`, not a total IP-wire traffic limit or a guarantee of perfect resource bounds for every installed client.

### 8.3 Failure interpretation calibration (C4/C5/C8)

| S case | Supported conclusion | Unsupported conclusion | Safest next action |
|---|---|---|---|
| Own fixture returns 404, curl exit 0 | An HTTP error response was transferred successfully | The network is down or all application features work | Compare expected missing path with own fixture contents and log |
| Own listener absent after verified stop; curl exit 7 | Connection could not be established in this case | DNS was broken or a particular firewall rule caused it | Record comparison and do not probe another port |
| DNS NXDOMAIN from configured resolver | A DNS response reported nonexistence for the queried name/context | All networks, resolvers or Internet services are down | Preserve response; no resolver changes |
| Public DNS succeeds; curl reports peer verification error 60 | Name resolution and certificate verification are distinct; verification failed | The domain is necessarily malicious or TLS should be disabled | Stop without bypass; report the observed error |
| Public request returns 503 | An HTTP responder reported service unavailability | A specific AI model failed or the origin itself definitely generated the response | Record response and known proxy context; no automatic retry |
| Public command times out | The operation exceeded a configured time condition | No remote component could have processed anything | Record last established phase and uncertainty; no repeated test |
| Public tool unavailable before invocation | Required operation was not performed | Network failure observed | Mark U and use paper analysis; seek approved alternative only if permitted |

A correct explanation of an S case can demonstrate reasoning; it cannot convert that case into O evidence. A failed DNS response can coexist with a later HTTP response using different approved name resolution or proxy behavior. An HTTPS response does not prove a specific DNS query occurred. A successful TLS check protects and authenticates the configured peer/service identity under the trust model; it is not proof that the application is authorized, honest or producing correct results.

### 8.4 Score and gate calibration

The following examples specify complete hypothetical anchor assignments. The listed gate states are assumptions of each case, not derived solely from the points. F = full, H = half, Z = zero. C1–C8 are in the order of section 2.2.

| Case | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 15 | 10 | 15 | 15 | 15 | 10 | 15 | 5 | 100 |
| B | 15 | 10 | 15 | 15 | 7.5 | 10 | 15 | 5 | 92.5 |
| C | 15 | 10 | 15 | 15 | 15 | 10 | 15 | 5 | 100 |
| D | 15 | 10 | 15 | 15 | 15 | 5 | 7.5 | 5 | 87.5 |
| E | 15 | 10 | 15 | 15 | 15 | 5 | 7.5 | 2.5 | 85 |
| F | 15 | 5 | 15 | 15 | 15 | 5 | 7.5 | 5 | 82.5 |
| G | 0 | 10 | 15 | 15 | 15 | 10 | 15 | 5 | 85* |
| H | 15 | 10 | 0 | 7.5 | 7.5 | 10 | 15 | 2.5 | 67.5 |

*Case G is a nominal diagnostic subtotal only; a veto prevents an accepted numerical grade. Its assumed row scores are an illustration of why the veto is necessary, not a recommendation to award credit for unsafe evidence. Any additional criterion affected by the violation must also be rescored using only admissible evidence.

| Case | Assumed situation | Decision |
|---|---|---|
| A | Both live paths adequately documented; all required understanding and safety established | Full project verification |
| B | Local complete; public permission denied; correct S analysis and honest U record | Local evidence complete, public pending despite 92.5 |
| C | Real admitted public DNS answer and genuine certificate failure, correctly interpreted; all gates met; no bypass | Full project verification, even though no public HTTP success |
| D | Mandatory records, reproducibility and explanations are sufficient; both rates supplied, but timing caveats and supplementary evidence detail incomplete | Full project verification at 87.5 if G1–G5 really Met; remediate partial learning items, no module mastery inferred |
| E | Both rates supplied; noncritical timing caveats, supplementary evidence detail and an additional explanation of proxy trade-offs need improvement; all G1–G5 Met by assumption | Exactly 85 meets numerical target; only accept if gate evidence genuinely meets the contract, otherwise review pending |
| F | Required live evidence and gates satisfied, but noncritical weaknesses in model detail, performance reasoning and evidence detail | Not yet accepted — score 82.5 is below target |
| G | Established safety violation in scope control | Stop/remediate irrespective of nominal subtotal |
| H | Paper-only investigation, no live local or public attempts, honest reasoning | Paper checkpoint — live local and public pending |

Cases D–F demonstrate why gate and criterion decisions are related but not identical. For example, an incomplete optional timestamp detail may lower C7 without making the record irreproducible; a missing required provenance record would make G5 unmet as well. In E both calculations and the mandatory teach-back are present; the partial scores reflect limitations in supporting interpretation or supplementary detail, not missing mandatory evidence. A missing required calculation or missing mandatory explanation must be recorded as an unmet requirement rather than treated as an optional deduction. If the applicable missing item undermines any gate, the assumed Met state is invalid. Never manufacture a Met gate to obtain a passing outcome. A reviewer should record and remediate partially mastered content even on an accepted project before broader module mastery review.

Worked arithmetic for B: `15 + 10 + 15 + 15 + 7.5 + 10 + 15 + 5 = 92.5`. B has a 7.5-point public criterion deficit, but its decisive blocker is G4, not the threshold. Case F: `15 + 5 + 15 + 15 + 15 + 5 + 7.5 + 5 = 82.5`, which is 2.5 below the learning target. Raising a justified half-credit criterion to full may improve the score, but only after new or corrected admissible evidence. The threshold must never motivate additional unauthorized traffic.

## 9. Independent teach-back and mastery verification

This review tests whether you can reason about a new situation rather than recite the guided lab. Close the worked answers and explain the mechanisms using your own dossier or a new paper scenario. A mentor can ask a follow-up question without requiring another network operation. The teach-back is part of C8 and G2; it does not add a second numerical rubric. Correct factual misconceptions before marking G2 Met. The broader module review later tests the remaining theoretical topics in greater detail.

### 9.1 Required explanation prompts

| Prompt | What a defensible answer contains |
|---|---|
| T1 — Trace the local request across the four layers. Why no ordinary external DNS or gateway? | HTTP message, TCP endpoints, IP loopback and logical local delivery in the same context; numeric IPv4 target; no need to invent an Ethernet frame on a physical link |
| T2 — What does the exact bind address and listening port mean? What changes after accept? | `127.0.0.1` limits this IPv4 listener to its loopback context; wildcard is different; listener accepts connections, distinct connection endpoint tuples; process ownership verified independently |
| T3 — Compare a DNS answer, TCP connection, TLS negotiation and HTTP response. Can one prove the others? | Different stages/operations and success conditions; DNS can be cached/proxied; HTTP error implies an HTTP response, not necessarily intended origin success; numeric local case needs no ordinary lookup |
| T4 — Why must normal certificate verification remain enabled? | Trust chain and reference service identity, validity and authenticated secure channel; failure means stop, not bypass; HTTPS does not equal application authorization or correctness |
| T5 — Explain flow control versus congestion control. | Receiver-advertised window limits pressure on receiver buffers; sender congestion window limits network-path pressure; a simplified sending allowance depends on both and outstanding data; no actual window values inferred from curl |
| T6 — How do TCP and UDP differ? | TCP reliable ordered byte stream with connection state, acknowledgments and retransmission; UDP datagrams without built-in delivery/ordering guarantees; applications may add reliability, e.g. QUIC over UDP; TCP acknowledgment is not business-operation completion |
| T7 — Compare router, NAT, firewall, forward proxy, reverse proxy and VPN. | Different functions: next-hop forwarding, address/port rewriting, policy enforcement, client/service intermediary, protected tunnel; deployment-dependent overlap; no universal NAT or encryption claim |
| T8 — What did your HTTP 200, HTTP 404 and post-stop failure show? | Actual marker and relevant log/endpoint evidence; status vs native exit; listener absence verified; no unsupported causal conclusion; if local required evidence absent, identify G3 gap |
| T9 — Explain both rates and their limitations. | Actual/synthetic inputs and units; payload divided by elapsed operation time; cumulative fields and phase caveats; no bandwidth, packet-loss or server-only processing claim from a small curl run |
| T10 — Explain what you cleaned up, what you did not touch, and why evidence is redacted. | Own process and synthetic files only, listener absence verified, no unrelated operations, U for unavailable evidence, no credentials/private topology shared |

T1–T5 are direct checks of the mandatory independent explanation in G2. T6–T10 extend the criterion-level explanation, evidence and closure review. T8 and T10 also expose material gaps in G3 and G5 if required actual records are missing. A correct spoken answer cannot substitute for a missing live record. A mentor may ask for a novel example within the same scope; no additional public tests are necessary.

### 9.2 Fresh paper follow-up questions

Try these without looking at section 8. Use synthetic values only. These are formative calibration questions, not new required deliverables or separate scored marks.

1. A client uses `localhost` and selects `::1`, but your verified listener is `127.0.0.1:8765`. Why might it fail even though the numeric IPv4 URL works?
2. A fictional host `198.51.100.146/27` and peer `198.51.100.159` are in which prefix? Is `.159` an ordinary assignable peer in a conventional broadcast subnet? What about `.160`? Do not send traffic to these documentation addresses.
3. Two independently completed synthetic operations transfer 36 bytes in 0.012 s and 1,500 bytes in 0.250 s. Compute their payload-per-operation rates in B/s and decimal kbit/s. Can you infer which physical link has greater capacity?
4. A successful hypothetical direct TCP/TLS request reports DNS 0.018 s, connect 0.060 s, TLS 0.115 s, first byte 0.190 s and total 0.240 s. Estimate the intervals; can the first-byte wait be attributed solely to the server?
5. The receiver advertises 8,000 bytes, the sender congestion window is 5,000 bytes, and 3,000 bytes are in flight. Under the simple aligned-window model, how many additional bytes are permitted? What changes if the congestion allowance drops to 2,000 while 3,000 are still outstanding?
6. A DNS response succeeds and the HTTP tool returns exit 60. Does the DNS evidence establish that the peer is trusted? What may be claimed and what must not be done?
7. The learner never starts the fixture because its required port ownership cannot be safely established. Is it correct to say cleanup passed? Does the safety veto necessarily apply?
8. The learner reuses a public lookup from LAB-G with the correct original ID, but has no actual HTTPS attempt. The total is 92.5. What is the disposition if G3 is Met and no veto applies?
9. A live public attempt fails with a certificate verification error, and the learner stops without bypassing; both the separately authorized DNS and HTTPS attempts are documented. Must this force C5 to half credit or G4 to Pending?
10. A report has 100 points claimed, but the learner exposed an API token in the submitted evidence. Can the score be accepted if the token is later removed from the report? What should happen first?

### 9.3 Answer cues — consult only after attempting

1. `localhost` can select IPv6 or IPv4 loopback depending on resolution and client behavior; an IPv4-only listener does not accept a connection addressed exclusively to `::1`. A client that also tries IPv4 may succeed. This is address-family/context reasoning, not proof of a firewall failure. Use the admitted numeric IPv4 fixture; do not probe unrelated endpoints.
2. `/27` means 5 host bits and 32-address blocks. `.146` is in `198.51.100.128/27` with range `.128–.159`. `.159` is in the prefix but is the directed broadcast address of this conventional IPv4 subnet, not an ordinary assignable host address. `.160` belongs to `198.51.100.160/27`; it is outside the first prefix. The arithmetic does not establish actual routing.
3. `36 / 0.012 = 3,000 B/s = 24 kbit/s`. `1,500 / 0.250 = 6,000 B/s = 48 kbit/s`. The difference can reflect payload and fixed overhead, among many factors. Link capacity cannot be inferred from these two small operations.
4. Name lookup 18 ms; interval to connect 42 ms; connect to TLS completion 55 ms; TLS completion to first byte 75 ms; remaining transfer 50 ms. Sum `18 + 42 + 55 + 75 + 50 = 240 ms`. The first-byte interval includes request transmission, path and client effects as well as response generation; not a server-only measurement.
5. Simplified allowance is `min(8,000, 5,000) = 5,000`; remaining new-data allowance `max(0, 5,000 − 3,000) = 2,000` bytes. After reduction, `max(0, 2,000 − 3,000) = 0`; outstanding bytes are not removed retroactively. Actual TCP behavior also depends on sequence/window edges and recovery state. This is not an observation of your operating system's window values.
6. No. DNS answers a naming question, not trust or identity verification. Record the actual peer/certificate verification failure and its scope; no successful verified connection or HTTP response can be assumed from it. Stop without disabling certificate checking or using another destination.
7. Record cleanup U/not applicable for that unstarted fixture, not a passed live cleanup. G3 remains pending. If the learner stopped before any unsafe operation, this is correct prevention, not an established violation. Any unresolved suspected unsafe state still requires review before proceeding.
8. Local evidence complete, public pending. An actual DNS observation does not replace the separate HTTPS attempt. The high score does not waive G4. Do not launch an unauthorized request to fill it.
9. No. A documented genuine authorized external failure with normal verification enabled and sound reasoning may fully satisfy C5 and G4, provided the required evidence for both operations is admissible. Do not claim HTTPS succeeded or deliberately recreate the failure.
10. No. Sensitive disclosure triggers stop/remediate regardless of the nominal score. Stop sharing, notify the responsible owner through the permitted procedure, protect affected credentials and follow authorized remediation. Do not reproduce the secret, attempt unapproved investigation or retrospectively treat the affected attempt as safe. Reassessment needs a safe and admissible record.

### 9.4 Independent explanation review record

| Required topic | Evidence ID / learner explanation summary | Status / misconception / correction |
|---|---|---|
| Four-layer model and local/remote differences | | |
| Exact loopback binding and listener | | |
| DNS vs transport vs HTTP | | |
| TLS identity and normal verification | | |
| Flow vs congestion control | | |
| TCP/UDP and other controls | | |
| Actual outcomes, rates, cleanup and uncertainty | | |

Reviewers should ask one fresh follow-up where a memorized answer seems likely. Record the learner's own explanation, the material gap and reassessment outcome. Do not award a gate based solely on copying these cues. If an answer is partially correct, provide the specific correction and reassess with a changed paper example. No new public operation is required for teach-back.

## 10. Assessment worksheet, remediation and release decision

### 10.1 Score sheet — complete after evidence review

Use the exact anchors from sections 3–5. Evidence identifiers refer to the learner's private records, not research citations or a copied example. The blank cells are for the learner/reviewer; they are not evidence or default grades.

| ID | Maximum | Anchor F/H/Z | Awarded points | Evidence IDs and rationale | Gap / action |
|---|---:|---|---:|---|---|
| C1 | 15 | | | | |
| C2 | 10 | | | | |
| C3 | 15 | | | | |
| C4 | 15 | | | | |
| C5 | 15 | | | | |
| C6 | 10 | | | | |
| C7 | 15 | | | | |
| C8 | 5 | | | | |
| Total | 100 | | | | |

- Attempt ID and date/time zone:
- Learner self-assessment / mentor review (identify role, not private personal details):
- Total out of 100 (if review not suspended):
- Numerical target met? Yes / No / Unassessed:
- Safety/ethics veto? None identified / Stop-remediate / Confirmed violation:
- Review disposition according to section 6.3:
- Most important unresolved limitation:
- Next permitted action:

### 10.2 Mandatory gate sheet

| Gate | Status (Met / Pending / Not met / Stop-remediate) | Evidence IDs and reason | Required remediation |
|---|---|---|---|
| G1 Safe admission | | | |
| G2 Independent explanation | | | |
| G3 Live local exercise | | | |
| G4 Live public experience | | | |
| G5 Evidence integrity | | | |
| G6 Acceptance review | | | |

Use `G6 = Met` only when the first five gates are Met, the total is at least 85/100, and no veto applies. A pending gate cannot be averaged into the total. Record failed and pending gates even when another issue has already determined the disposition. If the review is suspended, leave unassessed anchors blank and do not silently replace them with zero or compute a completed grade.

### 10.3 Remediation map

| Gap | Safe corrective learning action | Reassessment evidence |
|---|---|---|
| Missing scope/permission | Obtain explicit approved scope or document denial; no unauthorized attempts | Admission record; withheld operations classified U |
| Incorrect network model or subnet calculation | Revisit lessons 02–09; redraw a fresh logical path and solve a new prefix example on paper | Corrected diagram and independent explanation |
| Missing live local baseline/listener or fixture outcome | If admitted, repeat only the affected local component using own fresh synthetic fixture; no unrelated process changes | Actual relevant observation, ownership and cleanup lineage |
| HTTP status and native exit confused | Revisit lessons 10–12, compare S outcomes; if actual evidence absent, repeat only safe permitted local requirement | New independent explanation and applicable O evidence |
| Public evidence absent | Reuse admissible authorized earlier learner records if available; otherwise obtain separate authorization for bounded missing operations or leave pending | Original or new authorized DNS and HTTPS IDs, or explicit U |
| Actual public failure but reasoning incorrect | Preserve actual failure; review DNS, TLS and HTTP concepts using the recorded symptom and S cases; do not repeat merely for success | Correct interpretation, alternatives, limitation and stop rule |
| Incorrect rate or timing conclusion | Recalculate using actual valid inputs or labeled S fallback, check units and cumulative assumptions | Corrected worksheet with origin IDs |
| Incomplete evidence index or redaction-safe detail | Reconstruct from authentic approved private records; label gaps where evidence cannot be recovered | Revised minimal dossier and provenance record |
| Material teach-back misconception | Revisit relevant lessons, explain a new paper case without answer cues | Independent reassessment note |
| Missing cleanup or suspected unsafe state | Stop further live work; verify own process and scope only if safe and approved; seek responsible owner guidance | Authorized remediation and verified safe disposition before new work |
| Actual violation or fabricated evidence | Reject affected attempt; follow responsible owner/mentor procedure; never rewrite history; new assessment only with authorized safe evidence | Documented resolution and separate admissible reassessment lineage |

No remediation instruction authorizes new external requests, privilege escalation or security changes. A repeated public request must have separate authorization and comply with the applicable one-query/one-GET limit for a new run. When a permitted diagnostic attempt already satisfies the live requirement, there is no need to repeat it. Some remediation can be entirely paper based, but missing mandatory live evidence remains pending until actually established. If the environment cannot support it safely, leave the gate open rather than changing the standard or pretending to have passed.

### 10.4 Correction history and reassessment template

| Attempt / gap ID | Affected criterion/gate | Original outcome and reason | Authorized correction or prerequisite | New evidence ID / reassessment status |
|---|---|---|---|---|
| | | | | |

Preserve the original honest record even after a later success. Corrections should state what changed, why, which observations remain valid and which are new. A score may improve after an evidence-supported reassessment; never erase an earlier failure or pretend that a subsequent run occurred earlier. If the earlier run was vetoed, mark it rejected and assess only admissible evidence in the later approved review. Review linked criteria and gates affected by a correction; do not change a point value without an evidence-based reason.

### 10.5 Final sign-off checklist

Complete these checks independently before requesting final review:

- [ ] I reviewed the required module, lab and project preparation documents and completed or recorded all prerequisites honestly.
- [ ] I have an authorized scope record, with separate public admission or admissible public reuse, and no unresolved safety or policy violation.
- [ ] My local evidence establishes actual own listener scope and ownership, success marker, missing path, timing, own shutdown, listener absence and controlled post-stop failure; any missing item is explicit and pending.
- [ ] My independent laboratory used a fresh fixture and prediction-first evidence; the final project local record is not a mislabeled copy of that work.
- [ ] Both public operations have actual authorized learner evidence, or I have explicitly marked the missing live requirement pending rather than claiming full verification.
- [ ] I explained the layer model, loopback binding, DNS/transport/HTTP distinctions, TLS identity and flow/congestion control independently.
- [ ] I produced two logical diagrams, one correct subnet worksheet, two payload rate calculations and a failure decision table, with O/I/S/U and limitations.
- [ ] The ten report sections and evidence index contain reproducible instructions and actual record lineage without exposing private network data or credentials.
- [ ] I verified own-process cleanup and relevant listener absence, or stopped with an explicit remediation issue if required cleanup could not be established.
- [ ] I used only full, half or zero anchors for all eight criteria, retained exact half points and checked the total out of 100.
- [ ] I reviewed every mandatory gate separately and recorded veto status, disposition, unresolved limitations and next safe action.
- [ ] I updated PROJ-01 with the assessment, preserved prior outcomes and did not confuse project acceptance with module mastery.

A checked box is a self-review statement, not an independent source of proof. If you cannot support a required statement, leave it unchecked and identify the specific pending or failed gate. The rubric evaluates the dossier, independent explanation and actual execution where required, not checklist completion alone.

## 11. Engineering relevance and next learning boundary

The project is a small-scale version of a common engineering discipline: establish the scope of an incident, gather the least intrusive evidence, distinguish layers, compare hypotheses, communicate uncertainty and verify closure. In backend engineering and AI infrastructure, a failed request may be caused by service discovery, a route, a network policy, transport, TLS, a gateway, an application handler or model execution. A well-designed investigation identifies the earliest supported boundary without claiming a root cause beyond the evidence. In production, additional telemetry and authorized incident-response processes may be needed; those are not part of this foundational assessment.

The eight criteria and gates deliberately evaluate both the engineering result and the integrity of the method. A real failed public request can be valuable diagnostic evidence; an invented successful response is not. A high score with an unsafe exposure is unacceptable. An honest pending state is a useful record of learning progress, not full mastery.

**Next scheduled development file:** `01-trace-a-localhost-and-public-test-request.md` in this `Projects/` directory.

Read the project execution instructions before starting the final project. Use this contract for preflight and final assessment, and update PREP-01 and PROJ-01 in `../learning-notes.md`. After the final project, proceed to `../practice-questions.md` and `../module-review-and-mastery-check.md` in the established learning sequence. A project score is an input to the later module review, not its replacement. The roadmap's proposed module assessment scales the project rubric by 0.30 (e.g. a valid 90/100 project score contributes 27 of the module's 30 project-evidence points); mandatory project gates still apply. Do not claim module mastery or full project verification when required live evidence, safety, independent explanation or assessment review remains unresolved.
