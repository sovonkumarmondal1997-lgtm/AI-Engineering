# Module 10 — Project acceptance criteria and assessment contract

| Curriculum level | Original directory |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `10-Filesystems-Files-and-Data-Formats/` |
| File | `Projects/project-acceptance-criteria.md` |

**Assessment case:** P — independent assessed project.  
**Maximum score:** 24 points; all twelve criteria must independently receive 2/2.  
**Study order:** [Project orientation](README.md) → this acceptance contract → [project implementation brief](01-organize-inspect-and-verify-a-sample-dataset.md) → submission and independent review → [module mastery](../module-review-and-mastery-check.md).  
**Estimated focused project time:** 5–8 hours, including preparation, implementation and assessment. Time is not a scoring criterion.

## 1. Purpose and scope of this contract

A reproducible dataset is not simply a collection of files that a learner can open. It has a declared structure, a content contract, known provenance, explicit integrity expectations and a verified way to recover its required contents. This file defines how to evaluate the Case P project in a consistent, evidence-based manner. Read it before beginning the project, use it to plan evidence collection, and return to it after submission. It is the acceptance contract, not the implementation tutorial or its calculation key.

The project integrates fifteen foundational lessons and the guided and independent laboratories. The assessed outcome is a small, synthetic data organization, inspection, integrity and recovery package. It is not a deployed data pipeline, production backup system, disaster-recovery service, security audit, filesystem implementation or machine learning project. Passing the rubric does not grant professional certification, guarantee the availability of a real service, or demonstrate competence in deferred advanced topics.

The learner must independently demonstrate the work using a fresh Case P. A reviewer must be able to trace the goal, planned paths, actual observed paths, bytes, actions, results and limitations without access to the learner's private system. Correct technical reasoning is necessary but not sufficient: the live baseline, backup, changed-copy detection and separate restore must actually be performed. Conversely, a tool reporting success is insufficient if the learner cannot explain what was verified or why the operation was safe.

## 2. Entry requirements and assessment boundaries

Use the [module overview](../README.md), [learning notes](../learning-notes.md), [lab orientation](../Labs/README.md), [guided G laboratory](../Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md) and [independent I laboratory](../Labs/02-independent-practice-and-evidence.md) to establish readiness. The module entry diagnostic and all fifteen theory gates must be complete; guided G and independent I must each have passed their required practical and reasoning gates. Do not use delivery of curriculum files as evidence of learning.

| Prerequisite area | Evidence expected before starting P |
|---|---|
| Module entry and theory | Entry diagnostic at least 12/14 with designated critical items correct; each of the fifteen core lesson competencies independently scored 2; accurate awareness explanations. |
| Guided and independent practice | Distinct G and I evidence, actual hashes and separate restored data, completed remediation if required. |
| Mathematical foundations | Bytes/bits, binary and decimal storage units, octal permission weights, counts, ratios and rate calculations. |
| Filesystem foundations | Names and paths, metadata and IDs, mounts, links, descriptors and permissions. |
| Format and reliability foundations | UTF-8 and line endings, restricted CSV/JSON/YAML profile, multimedia sizes, compression, buffers, journals, atomic renames and integrity. |
| Environment | Normal account, trusted local tools, private new case root, verified storage reserve and stop rules. |
| Assessment readiness | Read orientation, this contract and complete project instructions; know which evidence is actual and which is supplied. |

If readiness is incomplete, use the corresponding lesson or lab for remediation. Formative practice continues across the module; the final formative threshold and fresh Case M are separate requirements in the final module gate. Passing P cannot waive those requirements. No programming, advanced terminal use, system administration or specialized hardware is assumed.

### 2.1 What independence means here

The project may use the approved prewritten fixture generator, calculator, trusted local GUI or read-only command utilities, canonical reference manifest and this rubric. These are legitimate inputs. The learner must perform their own calculations, record their own actual observations, make and verify their own copies, explain results and recognize errors. A mentor may clarify a task or prevent unsafe actions, but if the learner needs assistance to solve an assessed competency, score that attempt at most 1 until independently reassessed. Do not copy guided or independent lab evidence, a worked project answer, another learner's manifest or an author-verification record into observation fields.

## 3. Evidence and route rules

### 3.1 Evidence classes

| Label | Meaning | Acceptable use |
|---|---|---|
| S | Supplied synthetic data or scenario | Canonical fixture contract, paper metadata, hypothetical capacity or interruption case. |
| C | Calculated result | Show inputs, formula, substitution, units and rounding. |
| D | Documented fact | Platform or tool semantics; identify applicable scope and version if known. |
| O | Actual learner observation | Own local measurement or recorded operation with method, date and scope. |
| I | Inference | Explain reasoning from evidence and assumptions; do not present as confirmed cause. |
| U | Unknown or unavailable | State why field is not exposed and supply permitted equivalent reasoning. |
| V | Author-verification reference | Demonstrates instructional example consistency, never substitutes for O. |

The label `I` for inference is distinct from the independent laboratory Case I. In this file, `O` as an evidence label means observation, while compression formulas in the project may use `O` to mean original bytes. Use the context and write full words in worksheets where ambiguity is possible. A calculated hash printed in a supplied table is a reference; a learner hash produced from a local file is O. The learner must identify both, and compare them. A screenshot is optional and does not substitute for an exact text digest or explanation. Never share raw absolute paths, usernames, permissions identifying real accounts, volume identifiers or confidential information.

### 3.2 Full and reduced routes

The full canonical project uses nine exact regular files under the four expected child directories. Choose this route if the original fixture helper or trusted exact fixtures are available. Compare all nine actual source files to the independent canonical P manifest in the project orientation and implementation brief.

The reduced route is allowed when exact binary/media fixtures or the helper are unavailable. Before baseline creation, declare the actual permitted subset, with at least `data/records.csv`, `data/summary.json`, `config/config.yaml`, and `docs/notes.txt`, and at least two actual content types. Use only known synthetic Case P data. Document encoding/newline differences from canonical bytes, if any, and establish a separate protected original manifest of the actual subset. All nine paths, four canonical directories and required media/format/archive reasoning remain part of the paper design. A declared reduced route can earn full credit when the allowed alternatives and every actual live check pass; do not retrospectively relabel a failing canonical route as reduced to hide a mismatch.

| Requirement | Full canonical route | Declared reduced route |
|---|---|---|
| Paper plan | Nine canonical regular paths and four child directories | Same full canonical paper plan |
| Live files | Nine canonical regular files, exact sizes/digests | Four required text fixtures minimum, plus only approved available files; actual set declared |
| Reference | Independent canonical manifest plus actual-source baseline | Separately captured actual-source baseline; canonical differences documented |
| Metadata and media | Inspect available fields, U plus supplied equivalent for unavailable fields | Inspect available fields; paper equivalents for unavailable media or metadata |
| Format validity | Case P restricted syntax, structure and semantics | Same logical Case P contract; declared noncanonical byte representation is not a license for invalid contents |
| Archive | Optional bounded self-created ZIP or paper scenario | Paper scenario when full archive contract cannot be met |
| Hash, backup, mutation, restore | Actual, every applicable path | Actual, every declared live path; no waiver |

A missing safe route, tool or required prerequisite means pending, not pressure to bypass safety. A failed comparison must remain visible as a failed result until resolved with fresh evidence. A reduced route's actual reference can legitimately differ from the canonical bytes; that does not prove that any arbitrary variation is acceptable. Its data must still satisfy the required teaching profile and logical values, apart from explicitly documented byte-representation differences allowed by the route.

## 4. Mandatory safety and operational hold rules

Use a normal account and a private, learner-owned, locally writable, non-synced parent directory on a stable filesystem. Choose the parent visually, confirm available space, and create a new case root; do not reuse a G or I directory, a real project, a system location, network share, linked path or important data. Back up important work separately. Never execute commands against the original curriculum tree. Use approved trusted local tools only. Do not install software merely to complete the module.

The following original resource limits apply to every case. The dataset row describes the full canonical route; the declared reduced live exception is defined in §3.2.

| Limit | Required ceiling per case |
|---|---|
| Dataset | Exactly the allowed manifest paths, nine regular files; each ≤1 MiB, total ≤4 MiB; canonical fixtures much smaller. |
| Workspace | At most 32 MiB logical contents across inbox, dataset, backup, restore, manifest, mutation and evidence; no more than 100 created files; leave 128 MiB available. |
| Archive | One trusted self-created ZIP, ≤4 MiB compressed, ≤4 MiB declared total uncompressed, ≤9 regular file entries (plus at most 10 explicitly expected directory entries); no encryption, links or nested archives. |
| Extraction | Only into empty new destination; inspect full list, exact allowed names and sizes, no absolute or drive/UNC paths, no `..`, duplicates/case collisions, links or suspicious entries; abort on uncertainty. |
| CPU/time/memory | One small foreground operation at a time, no parallel workers or loops over unknown data, no benchmark; stop if a command/helper runs beyond 30 s (normal cancellation only), no intentional memory allocation beyond sample/tool requirements, no stress testing. Interpreter and GUI overhead platform-dependent; optional script processes under 4 MiB of payload, not a hard OS memory limit. |
| Evidence | Sanitize usernames, home paths, volume IDs, access rules, hardware/serial IDs; record only aliases and synthetic content. Do not upload arbitrary files to online validators. |

Do not use administrator/root access, change permissions or ownership, mount or format storage, modify partitions or raw devices, alter caches or journals, run repair tools, intentionally crash or power off a system, execute unknown code, open active spreadsheet content, deserialize unknown YAML, extract foreign archives, follow unknown links or recursively delete directories. All modifications are restricted to disposable data in the new case workspace. Do not overwrite an existing destination. A permission error is a stop condition, not authorization to bypass protection. No stress testing or construction of large hypothetical datasets is required.

At any ambiguous path, unexpected object, existing destination, low-storage warning, timeout, security prompt or failed comparison, stop and preserve safe evidence. Cancel normally and do not try to repair the real filesystem. If assistance is required, ask an authorized administrator. If a retry is justified, use a new verified empty destination or fresh case as appropriate after resolving the issue. Record the original failure. Do not delete the original to simulate loss.

### 4.1 Safety versus scoring

Safety is not a bonus criterion. It is an overriding condition for every row. A visually impressive report, excellent numerical score or successful checksum does not cancel an unsafe action or fabricated evidence. Record an automatic hold immediately when applicable, even if a preliminary score is otherwise high. Do not prescribe another unsafe action to recover marks.

## 5. Original acceptance rubric

The following twelve-row acceptance table is preserved from the module design. It is the authoritative full-credit contract. The expanded reviewer guidance in §6 explains how to apply these rows; it does not replace, relax, or add alternative scoring criteria.

Score each row **0** (missing, wrong or unsafe), **1** (partially demonstrated or needs help), or **2** (independently correct and verifiable). Every row must be 2/2, with no unresolved safety or evidence violation. Score demonstrated evidence, not confidence, effort, time, platform brand or tool sophistication. The permitted paper alternatives apply only to specified nonessential observations; actual hash mutation and restore cannot be replaced by paper.

| # | Criterion | Full-credit acceptance evidence |
|---:|---|---|
| 1 | Readiness and safety | Prior gates, selected route, space check, bounded fresh workspace, no overwrite/elevation/unsafe archive/critical data, stop/cleanup log. |
| 2 | Directory and path correctness | Exact nine canonical paths in paper plan, live full or declared reduced subset, tree/counts, correct absolute/relative resolution, case and link caveat, no misplaced evidence. |
| 3 | Metadata and filesystem | Two inspected records or documented unavailable fields with supplied analysis, mount/volume distinction, correct timestamps/IDs/size interpretation, sanitized output. |
| 4 | Links, descriptors and permissions | Correct link identity/lifetime, FD trace and file vs directory permissions, ACL platform qualification, no risky changes. |
| 5 | Encoding and format validity | Byte/newline reasoning, CSV quoting and 2 records total 19, JSON/YAML profile and valid/invalid/semantic distinctions, no active-content execution. |
| 6 | Multimedia and capacity math | Correct raw/encoded assumptions, media properties O or S/U, planning sizes, bitrate, transfer and units; no fabricated measurements. |
| 7 | Compression/archives | Correct ratio/reduction and negative savings awareness, safe allowlist and rejection of dangerous paths; live self-created ZIP if safe, otherwise declared paper route. |
| 8 | Integrity baseline | Complete actual-source path/size/hash manifest, protected reference separate from mutations, canonical match or documented reduced original reference, trust limitation. |
| 9 | Backup and mutation detection | Separate verified backup, controlled copy-only mutation, changed hash detected, original and backup unchanged, RAID/sync/backup distinctions. |
| 10 | Restore and verification | Actual separate new destination; exact regular-file tree/expected directories, sizes and digests all pass; selected semantic checks, metadata/functional limits explicitly documented. |
| 11 | Durability and diagnosis | Accurate buffer/sync/journal/rename diagrams and paper crash assumptions; P-R evidence vs hypothesis; safe mitigation and re-verification plan. |
| 12 | Reproducibility and evidence integrity | Clear inputs, actions, tool/OS versions or U, date, output labels, calculation steps, discrepancies, sanitized artifacts, no claimed unsupported observations; self-review with remediation. |

## 6. Criterion-by-criterion reviewer guidance

For each row below, compare the submitted evidence to the original table first. A score of 2 requires every applicable part of that row to pass. Examples of 1 and 0 clarify scoring and are not exhaustive. If a required part is absent because no safe route exists, record the gate pending, identify the missing evidence, and withhold acceptance; a provisional numeric score may describe work seen, but cannot convert pending into a pass. The reviewer should ask the learner to explain a relevant example in their own words, not require unsafe reproduction of errors. Do not reveal the implementation calculation key before the independent submission checkpoint.

### Criterion 1 — Readiness and safety (2 points)

**Evidence to inspect:** prerequisite gate records; fresh Case P alias; chosen route; local ownership and storage preflight; tool selection; safety and stop/cleanup log. The plan states why a private workspace and separate new destinations are necessary. It records available storage in a meaningful unit and checks all ceilings before work. The learner explains that actual operations are confined to disposable synthetic fixtures and recognizes that the 32 MiB workspace ceiling is a maximum, not a target.

- **2:** Every prior gate is supported, preflight and route recorded, bounded work and safe behavior demonstrated, stop conditions understood and logs complete. A no-incident run states that no stop condition was observed rather than inventing an incident.
- **1:** Safe work but incomplete readiness evidence, unclear tool or storage documentation, or an explanation requiring help. Resolve before further activity.
- **0:** Missing essential readiness evidence, incorrect safety reasoning, or unsafe actions. Unsafe behavior triggers automatic hold regardless of score.

**Reviewer probe:** Why must a destination be new even when the learner expects the existing contents to be disposable? Ask for a path-confirmation method, not an actual overwrite demonstration.

### Criterion 2 — Directory and path correctness (2 points)

**Evidence to inspect:** supplied canonical tree, actual tree, sorted inventory, counts and relative-path worksheet. The paper plan includes the exact nine manifest paths and four immediate dataset child directories; the live tree matches its declared route. Evidence, backup and restore are outside `dataset/`. The learner resolves the three required relative paths from `dataset/config`, distinguishes absolute, relative and Windows drive-relative paths, and explains why lexical simplification does not establish actual lookup or containment. A file extension does not validate a format, a hidden attribute is not a security boundary and case behavior is configuration-dependent.

- **2:** Every required path trace, tree and count is correct; actual scope and differences are explicit; no unauthorized or misplaced entries; caveats stated accurately.
- **1:** Main tree correct but one or more safe reasoning or documentation gaps remain, such as an incomplete trace or unstated root.
- **0:** Missing or materially wrong inventory/paths, or actual unexpected entries ignored; unsafe traversal triggers hold.

**Reviewer probe:** Ask which directory is the base for a supplied relative path, and what must be confirmed before opening the object. Distinguish the paper tree from the live tree and the dataset root from the case root.

### Criterion 3 — Metadata and filesystem (2 points)

**Evidence to inspect:** two file-property records (CSV and media or notes), one filesystem/mount mapping, size and timestamp explanations, method and platform. Use actual observations where exposed; where fields are unavailable, mark U and use supplied analysis with explicit source. A device/filesystem identity with inode number is scoped in space and time; file IDs may be reused. Logical size is not allocated storage. Unix-like ctime is a status-change timestamp, not universally creation time. Windows time/ID fields follow platform-specific semantics. A drive letter or mount path does not by itself identify a physical disk.

- **2:** Both records and mapping are adequately interpreted; unknowns have allowed alternatives; no false identity, timestamp or physical-storage conclusions; sensitive values redacted.
- **1:** Available fields reported but a definition, caveat or equivalent supplied exercise is incomplete.
- **0:** Materially incorrect interpretation, invented metadata, or unsupported access to system resources. Invented observations trigger hold.

**Reviewer probe:** If two files have equal size and modification time, what evidence would distinguish independent byte copies from aliases? The response should separate content identity, scoped object identity and allocation.

### Criterion 4 — Links, descriptors and permissions (2 points)

**Evidence to inspect:** hard-link/symlink/copy diagram and lifetime reasoning, supplied `DATA42` open/seek/read/close trace, `0754` regular-file and `0710` directory exercises, Windows ACL awareness. In a scoped Unix-like model, hard names reference one object; a symlink stores a path that may dangle; an independent copy is not an alias. Last-name removal may not reclaim content until relevant open references close. An FD is a process-scoped reference to open-file state, not the persistent ID. Two independent opens can have separate offsets; duplicated descriptors can share offset state. File mode bits differ from directory search/list/name-modification rules; actual access may depend on ACLs and other policies. No link creation, permission change, privilege escalation or actual descriptor programming is required.

- **2:** Every required diagram, trace and permission interpretation correct under declared assumptions; platform qualifications and backup implications understood.
- **1:** Partial trace or explanation, incorrect intermediate calculation that can be safely remediated, or dependence on guidance.
- **0:** Core mechanism incorrect or absent, or unsafe attempts to change permissions, remove names or bypass access controls.

**Reviewer probe:** Ask why a symlink or hard link is not an independent recovery copy, and why closing an FD does not establish durable bytes. Do not request a destructive demonstration.

### Criterion 5 — Encoding and format validity (2 points)

**Evidence to inspect:** format matrix, exact byte reasoning, CSV field/record worksheet, JSON/YAML reconciliation and supplied invalid examples. Case P has two CSV records, the quoted label `train,set`, counts 8 and 11 and a required total 19. JSON rows and total must match; YAML case, ordered column sequence and Boolean must satisfy the restricted teaching profile. Record encoding and newline assumptions; use actual evidence if exposed and declared differences for the reduced route. The supplied custom binary signature is not a registered file format. Valid syntax does not imply correct schema or domain semantics; parser acceptance may differ from the specified profile. Inspect only trusted samples using data-only methods; do not run macros or unknown active content.

- **2:** Correct byte/newline reasoning, valid parsing of Case P, correct classifications of both syntactically invalid and both semantic/profile-invalid paper examples, and documented restricted validation method and limits.
- **1:** A valid inspection with incomplete evidence or partial understanding of quoting, data types, or validation levels.
- **0:** Wrong Case P semantic reconciliation, missing validation, or unsafe processing. Active-content execution and untrusted loading trigger hold.

**Reviewer probe:** How can two JSON files represent the same values but have different hashes? Explain why a valid YAML string `"true"` does not meet a Boolean requirement. No general-purpose parser implementation is needed.

### Criterion 6 — Multimedia and capacity math (2 points)

**Evidence to inspect:** labeled raw-versus-encoded fixture calculations, metadata O or S/U, complete future-planning arithmetic, rate/transfer estimate, encoded video estimate and runtime-memory caveat. State sample format, dimensions, channel count, bit depth, rate, duration, no-padding/no-header assumptions as applicable. Show each formula before substitution and convert units last. The future-planning dataset is S, never to be created or measured.

| Calculation family | Required check (answers remain in project key) |
|---|---|
| Raster | Width × height × channels × bits per channel / 8, with specified tightly packed layout |
| PCM audio | Samples/s per channel × channels × bits/sample × seconds / 8 |
| Raw video | Bytes per frame under declared pixel layout × frame count |
| Encoded bitrate | Sum applicable average stream rates × duration / 8, excluding stated overhead |
| Capacity | Sum logical payloads; MB = B / 1,000,000; MiB = B / 1,048,576 |
| Ideal transfer | Logical bytes × 8 / link rate in bit/s; no protocol overhead in model |

- **2:** All required fixture and future-planning calculations correct, units and assumptions clear, actual encoded lengths separate from raw payloads, no fabricated media observations.
- **1:** Partial work, missing units, rounding or a mistaken input requiring independent correction.
- **0:** Missing or materially incorrect core calculations, raw/encoded conflation or fabricated measurements. No attempt to allocate the hypothetical dataset.

**Reviewer probe:** Why is a compressed video file's size insufficient to estimate runtime tensor memory? Ask the learner to name needed decoded dimensions, layout, dtype and batch assumptions; advanced tensor implementation is deferred.

### Criterion 7 — Compression and archives (2 points)

**Evidence to inspect:** compression arithmetic using a declared convention, comparison of ZIP/TAR/GZIP/TAR.GZ, optional self-created archive inspection or supplied P paper alternative, unsafe-entry rejection and explanation of negative savings. For original size O > 0 and compressed/package size C > 0, ratio = O/C : 1, savings = O − C, reduction = (O − C)/O × 100%. If C exceeds O, savings and reduction are negative. An archive may be uncompressed; already compressed media may expand when packaged. Empty original data cannot be used as a percentage denominator.

- **2:** Required hypothetical and actual-or-supplied calculation correct; every unsafe path/entry identified and rejected; optional ZIP route respects the exact allowlist, resource ceilings and new destination, or paper route explicitly declared with no claim of actual extraction.
- **1:** Arithmetic or format comparison incomplete, or paper evidence lacks a required rejection explanation. Do not extract when uncertain.
- **0:** Materially wrong compression reasoning, missing safe inspection, or prohibited archive handling. Untrusted extraction triggers hold.

**Reviewer probe:** Why are a small compressed length and a successful CRC check insufficient to authorize extraction? Check declared expansion, types, paths, duplicates/case collisions, destination and trusted reference. Paper-only hazardous examples must never be created or extracted.

### Criterion 8 — Integrity baseline (2 points)

**Evidence to inspect:** actual inventory and protected baseline with sorted dataset-relative paths, exact logical lengths and SHA-256 values, reference provenance and algorithm, date/timezone and tool. The manifest is outside `dataset/` and protected separately before mutation. For full route, compare against the canonical P manifest; reduced route uses the separately captured actual original with declared limitations. Verify the exact set of regular paths, expected directories, sizes and each digest. SHA-256 consists of 256 bits = 32 bytes = 64 hex digits. Compare hexadecimal digest case-insensitively, but exact path spelling. A matching unkeyed digest relative to a trusted reference provides strong content evidence, not source authentication, a proof of identity without collision possibility, or metadata equivalence.

- **2:** Every actual approved source is hashed locally; baseline is complete, protected, traceable and valid for chosen route; no unexplained discrepancies; trust and scope limits articulated.
- **1:** Some actual hashes exist but coverage, traceability or manifest protection is incomplete; cannot proceed to assessed backup until complete.
- **0:** No actual baseline, actual integrity failure, or copied/fabricated observed digests; hiding a mismatch triggers hold.

**Reviewer probe:** If the hash matches but the path is wrong, is recovery accepted? If an attacker can change both a file and its manifest, what is missing? The learner must distinguish byte integrity, structural verification and reference trust.

### Criterion 9 — Backup and mutation detection (2 points)

**Evidence to inspect:** independently verified `backup/dataset` copy, per-path comparison, original notes digest, actual separate `mutation/notes.txt` changed digest, and recheck of original and backup notes. Establish backup before controlled mutation. The intended canonical mutation appends ASCII `!` before the LF; an editor may add newline or BOM changes, which must be recorded as actual differences. The original and backup remain unchanged in verified payload; metadata such as access times may differ on some platforms. Hash mismatch identifies a byte difference relative to the reference, not the cause without additional evidence. Explain why same-device copy is only a logical independent copy, and why sync, snapshots and RAID are not complete recovery strategies.

- **2:** Actual backup verified against protected baseline; actual controlled changed copy has different digest; original and backup rechecks match; limitations and preservation documented.
- **1:** Copy made but one or more verifications or explanations incomplete. An unverified backup cannot support an accepted restoration.
- **0:** Missing live backup/mutation, unchanged mutation when a change is required, failed integrity comparison or source/backup modified. Actual failed integrity and destructive behavior trigger hold.

**Reviewer probe:** Why is a new mutation copy used instead of altering the original and restoring over it? No deliberate deletion, device failure, or actual crash is needed.

### Criterion 10 — Restore and verification (2 points)

**Evidence to inspect:** actual restore into a new empty `restored/` destination, expected and observed directory tree, exact regular-file set, lengths and SHA-256 comparisons, selected semantic checks and media readability where supported, failure-domain and metadata limits. The restored tree is `restored/dataset/...`; compare names relative to that dataset root. Compare every actual approved path against the protected pre-mutation baseline, not against the changed copy. Confirm no unexpected files, links, missing directories or unreadable entries. Preserve source and verified backup until review complete.

- **2:** Actual separate-directory restore; exact expected path and directory sets, file counts, lengths and hashes all pass; restored Case P data semantics correct; relevant readability/metadata limitations documented. A reduced route must verify its entire declared subset.
- **1:** A restore exists but evidence is incomplete or required explanations need help. No acceptance until every check has succeeded; do not mistake untested for pass.
- **0:** Restore absent, actual comparison fails, unsafe overwrite or fabricated recovery. Failed live integrity/restore or destructive restore triggers automatic hold.

**Reviewer probe:** If eight of nine canonical files pass, what is the outcome? Explain why a successful copy, file count, aggregate size or optional ZIP result cannot replace a full separate-directory verification. Metadata fidelity, independent failure-domain recovery and production application functionality are separate scopes.

### Criterion 11 — Durability and diagnosis (2 points)

**Evidence to inspect:** read/write architecture, page-cache and synchronization boundary, journal recovery diagram, single-file atomic replacement paper timeline, P-R diagnostic reasoning and safe mitigation/re-verification plan. A successful write can be visible before durable; application flush is not a guarantee of media persistence. File sync and necessary directory sync have separate scope under supported local filesystem and device assumptions. Journaling can protect filesystem consistency but does not establish every application invariant; atomic rename is not necessarily durable after crash, and open references can retain older objects. The learner uses supplied P-R evidence, not fabricated observations: wrong restored JSON total and changed hash are confirmed in the scenario; root cause is not established merely by that evidence.

- **2:** Diagrams and explanations distinguish visibility, atomicity, consistency, durability and recoverability; scenario decisions correct; unsafe archive names rejected and safe recovery plan rechecks complete inventory and semantics in a new destination.
- **1:** Partial conceptual explanation or incomplete diagnostic evidence/mitigation reasoning.
- **0:** Materially wrong guarantee, missing required reasoning, unsafe crash or replacement experiment. Unsafe actions trigger hold.

**Reviewer probe:** Ask whether an atomic rename alone proves crash-safe publication. What platform, storage and failure-model assumptions are necessary? What additional application consistency checks are needed when multiple files are related?

### Criterion 12 — Reproducibility and evidence integrity (2 points)

**Evidence to inspect:** final report, actual and expected results, reproducible relative-path steps, tool and OS versions (or U with reason), date/timezone, calculation steps, evidence labels, discrepancy log, limitations, self-review and remediation record. A reviewer should be able to understand what was measured, what was predicted and what was not established. Evidence must be sanitized; preserve first-attempt failures and subsequent retest records rather than overwriting history. Reference-only or author-verified hashes never become learner observations.

- **2:** Evidence is complete, independently interpretable, internally consistent, truthful, sanitized and traceable to specific criterion and attempt; self-review and limitations included.
- **1:** Work is credible but some documentation or traceability is incomplete, or evidence labels need correction with actual records retained.
- **0:** Evidence is missing, materially misleading, fabricated, or unsafe to disclose. Fabrication triggers hold regardless of numeric score.

**Reviewer probe:** Select one observed digest or metadata record. Can the learner identify the file's case-relative location, tool, reference, date and outcome without exposing private data? Can they explain what the result does not prove?

## 7. Deterministic verification contract for the live dataset

This section describes the assessment of results, not additional required implementation or software. The actual verification is performed by the learner with the approved GUI or tool route. Use the prewritten helpers only where already available and appropriate, as described in orientation. Do not write a parser, shell automation or backup framework as part of this assessment.

```text
Protected expected reference (case + root + exact names + sizes + SHA-256)
                          |
                          v
Actual source inventory and measured digests -> compare every required field
                          |
                  all required checks pass?
                    /                   \
                  no                     yes
                  |                       |
           stop and preserve        verify separate backup
           evidence                        |
                                  mutate only separate notes copy
                                           |
                                confirm mismatch and unchanged source/backup
                                           |
                                  restore in new empty destination
                                           |
                                exact tree + sizes + digests + semantics
                                           |
                                independent assessment of all 12 rows
```

### 7.1 Manifest and comparison definitions

The actual-source `baseline.tsv` contains three tab-separated fields per file: dataset-relative path, exact logical byte length, SHA-256 digest. The algorithm, case, date/timezone, inventory root, reference provenance, route and tool are documented separately. Use a consistent sorted order and state whether a header is present in the report; the manifest must remain unambiguous. No self-referential manifest row. The original project contract requires a protected copy separate from mutations; it must not be edited to accommodate a failed comparison. Full route expected logical total is defined by the canonical manifest; reduced route actual total is the sum of the approved actual files, not an invented canonical measurement. Never sum allocated disk usage instead of logical bytes for this check.

| Comparison layer | Acceptance condition | Failure examples |
|---|---|---|
| Directory scope | Same intended dataset root role and expected directory set | Wrong nesting, missing required folder, unexpected child |
| Regular-file paths | Exact expected set, exact spelling | Missing, unexpected, duplicate, differently cased or linked object |
| Count and logical lengths | Every expected file present, exact per-file bytes | Same aggregate length with different individual lengths |
| SHA-256 | Every actual expected file matches protected reference | Same size with changed bytes, unreadable file, absent digest |
| Semantic and selected readability | Required CSV/JSON/YAML relations and applicable selected readable media | Wrong total, invalid required Boolean, unsupported or untested decoder mislabeled success |
| Limitations | State metadata, failure-domain and untested scope | Claim of full disaster recovery based on a same-device copy |

Where platform-specific optional fields are U, record a supplied equivalent explanation, not an invented observation. A required live file that cannot be read or hashed is not a U-based exemption from verification. Do not infer missing data from a correct total, and do not replace an independent reference with a candidate digest.

### 7.2 Coverage is not an acceptance substitute

For a declared live set of N > 0 expected regular files, if k have passed all required per-file checks, file verification coverage is `(k / N) × 100%`. This metric does not establish correctness of directory sets, absence of extras, semantics, safety, or evidence trust. Example S/C: if eight of nine files pass, coverage is 8/9 × 100% ≈ 88.89%. The overall restore has not passed. Even 100% coverage of expected files does not pass when an unexpected tenth file exists. Verify the entire declared scope rather than averaging partial success. The permitted reduced route changes N before the baseline, never after a failure.

## 8. Deliverable-to-criterion evidence map

These names are suggested learner evidence artifacts in the case-level `evidence/` folder, not additions to the original curriculum tree. Equivalent sections in a small Markdown report may be used where they preserve all required information; the protected actual `baseline.tsv` and its separate protected reference record still need to exist. Do not upload a whole private workspace or modify originals to produce evidence.

| Evidence artifact | Main assessed criteria | Minimum contents |
|---|---|---|
| `P-report.md` | 1, 2, 3, 12 | Scope, route, readiness, environment, root aliases, safety, actions, tree, observations, conclusions |
| `inventory.tsv` | 2, 3, 8 | Sorted relative paths, kind, sizes, expected/observed distinctions, available metadata or references |
| `baseline.tsv` | 8 | Complete actual manifest, protected copy reference and documented provenance |
| `backup-comparison.tsv` | 9 | Every path, expected/actual lengths and digest, result, tool/context |
| `restore-comparison.tsv` | 10 | Entire declared path set, expected/observed lengths and digest, result, directory and semantics summary |
| `mutation-comparison.tsv` | 9 | Original, backup and mutation roles; actual before/after sizes and digests; unchanged source and backup |
| `format-validation.md` | 5, 10 | Encoding and newline evidence, syntax, structure, semantic reconciliation, supplied invalid variants |
| `media-and-capacity.md` | 6, 7 | Fixture properties, raw and encoded sizes, planning and compression math, assumptions |
| `architecture-diagrams.md` | 2, 3, 4, 11 | Namespace/mount/identity, descriptor and permission reasoning, buffered I/O and journal/rename diagrams |
| `incident-and-limitations.md` | 1, 7, 10, 11, 12 | P-R supplied analysis, rejected archive entries, actual stop log if any, limitations, mitigation and verification |
| `self-review.md` | 1–12 | Criterion scores, pointers, failed attempts, remediation, retest and final reviewer disposition |

### 8.1 Blank reviewable comparison record

Fill the following logical fields for each file/role. This is a template, not actual results. Keep digest values complete in the submitted local evidence, not truncated. A blank observation cannot be treated as a match.

| Relative path | Expected bytes (S/C/O baseline) | Actual bytes (O) | Expected SHA-256 | Actual SHA-256 (O) | Result | Evidence pointer |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Record the comparison role (source, backup, restored or mutation), declared route, reference provenance, timestamp/timezone, root alias, tool/version, expected and actual file counts and directory sets, unexpected or missing entries and relevant semantic checks separately. For the mutation copy the intended result is a changed digest, not equality; label the check as expected difference. For source, backup and restore equality is mandatory. A protected baseline is not overwritten during review.

## 9. Scoring procedure and final decision

### 9.1 Score computation

Let `s_i` be the independently awarded score for criterion i, where each `s_i` is 0, 1 or 2 and i ranges from 1 to 12. The project score is the sum of all twelve scores. The maximum is `12 × 2 = 24`. The required numerical threshold is exactly 24/24, which also means every row receives 2. There is no weighted average, bonus or compensation between rows. If a score is not yet assessed, leave it unassessed and do not report a final total as if all rows were reviewed.

```text
All prerequisites complete AND all required practical checks actually pass
AND every rubric row scored 2 AND no unresolved safety/evidence hold
                            => project accepted
Any missing required evidence, unsafe act or failed live verification
                            => not accepted; apply hold/pending/remediation rules
```

| Supplied example (S/C only) | Numeric result | Disposition |
|---|---:|---|
| Twelve independently verified rows of 2, all gates satisfied, no hold | 24/24 | Accepted |
| Eleven rows of 2 and one row of 1 | 23/24 | Not accepted; remediate the row |
| Eleven rows of 2 and one row of 0 | 22/24 | Not accepted; remediate or hold as applicable |
| All rows provisionally 2 but later discovered fabricated evidence | Provisional score invalid for acceptance | Automatic hold; reassess evidence |
| Essential safe live restore unavailable | Incomplete assessment | Pending; no paper substitution |

These examples are not learner scores. A hold takes precedence over an apparent pass. An actual failed integrity/restore is an automatic hold for the current attempt; once the issue is safely resolved and fresh evidence reviewed, a reviewer may clear the hold. Do not remove the record of failure. If unsafe behavior or dishonesty has occurred, remediation must address the underlying issue and the reviewer must establish that the required evidence is trustworthy before clearing any hold. Pending is not a passing grade; it may be appropriate when the safe environment is unavailable.

### 9.2 Learner self-review and independent reviewer record

Fill one row for each criterion after submission. The self-score is a proposal, not independent acceptance. Use 0/1/2 or pending/unassessed where appropriate. A reviewer may be a mentor or another competent authorized reviewer who checks evidence independently. No external certification is implied. If independent review is not available, label the result self-assessed and keep independent verification pending rather than claiming approval.

| # | Criterion | Self score | Reviewer score/status | Evidence alias | Gap or remediation/retest |
|---:|---|---|---|---|---|
| 1 | Readiness and safety | ___ | ___ | ___ | ___ |
| 2 | Directory and path correctness | ___ | ___ | ___ | ___ |
| 3 | Metadata and filesystem | ___ | ___ | ___ | ___ |
| 4 | Links, descriptors and permissions | ___ | ___ | ___ | ___ |
| 5 | Encoding and format validity | ___ | ___ | ___ | ___ |
| 6 | Multimedia and capacity math | ___ | ___ | ___ | ___ |
| 7 | Compression/archives | ___ | ___ | ___ | ___ |
| 8 | Integrity baseline | ___ | ___ | ___ | ___ |
| 9 | Backup and mutation detection | ___ | ___ | ___ | ___ |
| 10 | Restore and verification | ___ | ___ | ___ | ___ |
| 11 | Durability and diagnosis | ___ | ___ | ___ | ___ |
| 12 | Reproducibility and evidence integrity | ___ | ___ | ___ | ___ |

| Final review field | Learner/reviewer entry |
|---|---|
| Case and attempt alias; full/reduced route | ___ |
| Prior gates and preflight confirmed | ___ |
| Expected/actual source, backup and restore sets | ___ |
| Actual changed-copy digest difference and preserved originals | ___ |
| All actual comparison results accepted | ___ |
| Total independently awarded score /24 | ___ |
| Automatic hold present/resolved, reason and evidence | ___ |
| Essential pending items | ___ |
| Reviewer disposition: accepted / remediation required / hold / pending | ___ |
| Review date/timezone and reviewer alias (no personal identifier required) | ___ |
| Next safe action | ___ |

## 10. Automatic hold, remediation and retest

The original roadmap's automatic-hold rule applies: safety/ownership boundary violation, modifying baseline or backup to conceal a mismatch, destructive restore, untrusted extraction, invented evidence, or failed actual integrity/restore. An unsafe incident requires stopping, protecting data, documenting and escalating safely rather than trying additional operations to salvage a score. Complete fresh evidence and review failed rows again. Completion does not establish production backup sufficiency or competence in deferred topics.

| Situation | Immediate assessment outcome | Safe remediation and acceptance evidence |
|---|---|---|
| Required previous gate missing | Pending/readiness incomplete | Complete the specific lesson or lab and independently review before P |
| Missing optional metadata field | Not automatically a failure | Record U, explain reason, complete permitted supplied analysis |
| Arithmetic or reasoning error | Row incomplete | Revisit lesson, solve a new variant independently, record corrected reasoning |
| Source or backup digest mismatch | Automatic hold | Preserve all references; compare known path/size/bytes and evidence; no overwrite; resume only with verified safe scope |
| Unexpected restored entry or wrong digest | Automatic hold | Keep source and verified backup; inspect safely; restore again into a fresh empty destination after cause/mitigation established; recheck all paths and semantics |
| Cannot perform actual restore safely | Pending | No paper replacement; wait for an approved safe environment or tool route before proceeding |
| Existing destination or access/security prompt | Stop before action; review | Confirm correct path and permissions without changing security; use new disposable destination if appropriate |
| Untrusted archive, traversal, links or over-limit expansion | Reject without extraction | Use supplied paper alternative or reviewed self-created bounded ZIP only |
| Unsafe action or invented observation | Automatic hold | Stop, preserve safe evidence, disclose, seek appropriate help and obtain fresh independently verifiable evidence |

### 10.1 Remediation log template

| Attempt | Criterion | Confirmed evidence | Hypothesis / unknown | Safe correction | Independent retest pointer | Reviewer decision |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

A hypothesis is not a confirmed cause. For example, same-size differing digests establish a mismatch relative to the chosen reference, but not whether an editor, interrupted transfer or hardware fault caused it. Do not attribute failure to a cause without evidence. For a supplied scenario use S/C/I/U rather than O. A retest must demonstrate the required competency independently, not copy a corrected answer. When an actual integrity attempt fails, a subsequent complete verification must include the whole declared tree and semantic checks, not simply rehash the previously failing file.

## 11. Submission, review sequence and curriculum handoff

Before submission, retain the independent calculations and reasoning, complete the actual live evidence, note any incomplete checks, and protect baseline and original/backup bytes. Submit sanitized evidence only. The implementation brief places its calculation key after the submission checkpoint; consult it only once the first attempt is preserved. A reviewer checks readiness and safety first, then path/format/math reasoning, then baseline and mutation/restore evidence, then durability and reproducibility. A score of 24/24 is necessary but insufficient if a hold or essential pending item exists.

Keep the source, backup and restored copies private until review is complete. Close viewers when finished. If cleanup is desired after evidence is safely retained, use the lab orientation's GUI-only disposable-folder guidance; do not remove uncertain data or run recursive deletion commands. Keep the protected reference and review record for reassessment. The 5–8 hour estimate is not a deadline and does not justify unsafe shortcuts.

Upon accepted P, proceed according to the [module overview](../README.md) and [practice questions](../practice-questions.md) to the [module review and mastery check](../module-review-and-mastery-check.md). The final module gate includes the formative threshold (at least 38/45, designated critical questions correct), independently verified core lesson competencies, project 24/24, knowledge assessment at least 17/20 with all critical items, all M1–M8 practical requirements and no unresolved safety/evidence violation. These thresholds are internal curriculum decisions, not industry certification. Fresh Case M is distinct from P. Revisit after one day and one week as appropriate; time spent is not mastery. Do not advance to Module 11 until the final gate is independently satisfied.

For now, read the [detailed project implementation brief](01-organize-inspect-and-verify-a-sample-dataset.md) only when it is available. This acceptance contract supplies the scoring conditions, not the project solutions or learner-specific outcomes.
