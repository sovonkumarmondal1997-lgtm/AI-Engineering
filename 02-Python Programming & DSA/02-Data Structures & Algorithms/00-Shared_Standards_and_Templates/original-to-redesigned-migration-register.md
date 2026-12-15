# Original-to-Redesigned Migration Register

| Curriculum metadata | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Parent stage | `02-Data Structures & Algorithms/` |
| Module | `00-Shared_Standards_and_Templates/` |
| File | `original-to-redesigned-migration-register.md` — F09 (09/15) |
| Audience | DSA beginners, curriculum maintainers and technical reviewers |
| Level | Beginner orientation → controlled mapping → advanced traceability audit |
| Register schema | v1.0 (proposed shared standard) |
| Register review date | 15 December 2026 |
| Historical migration status | **Unresolved — original pre-redesign baseline and approved change records not available** |

## 1. Purpose, scope and learning outcomes

### 1.1 What this file does

A curriculum is a connected system of learning objectives, lessons, prerequisites, exercises, projects and assessments. When its organization changes, it is possible to preserve every filename while losing an important concept, or to move a concept to a new filename without losing anything. A migration register connects the curriculum before a change to the curriculum after a change and records the evidence for those relationships.

The purpose of this file is to teach you how to create, read, verify and maintain that register. It provides both a reusable blank structure and a populated register for the evidence currently available. It is also a control against unsupported historical claims. It does not authorize changes to the project tree.

Consider moving house. A list of boxes at the new house tells you what is currently listed there. It does not tell you which boxes came from the old house, whether the contents are complete, or whether a missing box was intentionally discarded. You need an old inventory, a new inventory, a mapping and a reconciliation of the actual contents. Curriculum migration works in a similar way.

The register answers distinct questions:

- **Identity:** Which original file, topic or objective are we discussing?
- **Destination:** Where is that item intended to be taught in the redesigned curriculum?
- **Coverage:** Which specific learning outcomes, examples, tests or exercises have been retained, changed or lost?
- **Authority:** Who authorized the change, and against which versions of the source and destination?
- **Impact:** What prerequisite, assessment, project or reference depends on that item?
- **Evidence:** Which artifacts support the conclusion, what is unknown, and how will the gap be closed?

This is a documentation and curriculum-governance file, not a lesson in implementing data structures. Python coding is not a prerequisite and no Python implementation is required. The initial learning gate is understanding and using the mapping procedure honestly, not reconstructing a historical curriculum that has not been supplied.

### 1.2 Learning objectives and assessment map

| ID | Observable learning objective | Evidence of competency |
|---|---|---|
| LO1 | Distinguish an inventory, baseline, migration mapping, content comparison and approval. | Explain a small example where names match but content differs. |
| LO2 | Compare two inventories using exact normalized relative paths and entry types. | Produce intersection and difference sets and reconcile their counts. |
| LO3 | Classify exact matches, path differences, candidate moves, splits, merges and duplicate-topic candidates. | Complete a synthetic mapping without equating path changes with proven history. |
| LO4 | Map objectives and assessment evidence in both directions. | Find a missing original outcome and an unexplained destination outcome. |
| LO5 | Complete all required register fields and apply evidence-based status labels. | Fill a blank register row with an owner role, evidence, decision and next action. |
| LO6 | Analyze prerequisite and project impacts without modifying an unauthorized baseline. | Produce a short impact checklist and change proposal. |
| LO7 | Separate current observations, earlier reported results and unavailable historical evidence. | Audit the actual register in Section 6 and correctly explain its blocked gate. |

### 1.3 Prerequisites and boundaries

Reuse the following preceding-stage material from `01-Programming & Computational Thinking/`:

| Upstream owner | Relevant skill | Entry check |
|---|---|---|
| 00 Stage-1 Overview | Source/version tracking and completion evidence | Identify the version of a document and the evidence supporting a status. |
| 08 Modules, Packages, Dependencies and Code Quality | Repository layout and version control | Distinguish a file path from a file body and a committed revision from a working copy. |
| 23 Code Reading, Refactoring and Code Review | Review of changes and history | Explain why moving code is different from changing what it does. |
| 07 Text Files, Structured Data and CLI Programs | Portable paths and text handling | Identify a relative path and explain why path separators and filename spelling matter. |
| Stage 1 shared templates | Review, decision records and completion evidence | Find an example of a documented decision and its supporting artifact. |

At entry, a learner can use a text editor and compare two short lists manually. Repository tools and large-scale dependency analysis are useful later, but not required to begin. Do not demand knowledge of graphs, dynamic programming, hashing internals or cryptography to use this register. The DSA graph modules will later provide a formal vocabulary for modeling dependencies.

Within DSA, `C01-Algorithmic Foundations and Problem-Solving/00-Stage-3-Overview/`, the stage-root `curriculum-map.md`, `learning-sequence-and-prerequisite-map.md`, `core-advanced-and-specialist-boundaries.md`, `source-register.md` and `stage-completion-standard.md` are intended integration points. Their names identify their planned purposes, not verified contents. Read the actual files when they become available and reconcile any conflicting requirements before approving changes. Preserve `00-Stage-3-Overview/` exactly, even though the parent stage directory starts with `02-`.

### 1.4 Relationship to shared templates

F01 explains the shared workflow; F07 defines the lesson teaching standard. F02–F05 and F12 govern algorithm reasoning and verification. F11 records a practice problem's source and attempt history. F13 evaluates learning readiness; F15 records mistakes and revision. F06, F08 and F14 support interview, assessment and role preparation. F10 records applicability of algorithmic patterns.

F09 is different: its unit of work is a curriculum mapping or proposed change, not an algorithm problem, a mock interview or a learner's test result. Link evidence from the other records if a migration affects their requirements, but do not duplicate their schemas here. Use a stable `MIG-...` identifier for a mapping; use the original problem or project identifiers for the linked learning evidence. A passing code test does not prove that every old curriculum objective has been preserved.

## 2. Fundamental concepts and evidence levels

### 2.1 Key terminology

| Term | Meaning | Example |
|---|---|---|
| Inventory | A list of entries in a defined scope at a stated point or revision. | A text tree listing the DSA stage. |
| Snapshot | A captured representation of a particular state. | Saved tree text and its digest. |
| Baseline | A reference state selected and controlled for comparison. | An authorized pre-redesign curriculum revision. |
| Original | The specific historical source from which a migration is claimed. | The verified curriculum before the redesign, not merely the first available file. |
| Redesigned | The intended destination state of a documented change. | An approved new curriculum revision, or a clearly labeled candidate before approval. |
| Relative path | A location expressed from a declared root. | `00-Shared_Standards_and_Templates/README.md` from the DSA stage root. |
| Mapping | An evidence-linked relationship between source and destination entities. | One old objective taught by two destination lessons. |
| Traceability | Ability to follow relationships from origin to destination and back again. | From an original objective to its lesson and assessment, and from those artifacts back to their justification. |
| Content equivalence | Agreement under defined comparison criteria. | Both lessons teach and assess the same binary-search boundary contract. |
| Change approval | Recorded authorization by the responsible authority for a specified change. | Approval of a reviewed relocation with updated prerequisite links. |
| Freeze | A controlled state in which a defined baseline has passed applicable acceptance gates. | A version approved for use, with later modifications controlled. |

A snapshot may be incomplete, unofficial or mistaken. Capturing a snapshot does not automatically make it an approved baseline. A migration register can be valid as a working record even when the underlying historical migration remains unresolved.

### 2.2 Four different kinds of identity

1. **Path identity:** the same root-relative spelling and entry type appear in two inventories.
2. **Byte identity:** the actual file contents are identical at the byte level. File digests support checking this when compared against trusted reference digests; direct byte comparison is stronger evidence of exact equality.
3. **Learning-outcome identity:** the lessons teach and assess equivalent intended capabilities under specified conditions.
4. **Historical identity:** reliable revision history or change records connect the original entity to the destination through a known change.

These are not interchangeable. Two identical paths can contain different bytes. Two byte-different lessons can be educationally equivalent. Two byte-identical files can be independent copies with different owners. Even a fully equivalent new lesson does not establish that it was historically moved from an old lesson without lineage evidence.

Example: `binary-search.md` is present in two trees. One body teaches searching a sorted list; another teaches the first position satisfying a monotone predicate. The same filename is not evidence of the same objective. Conversely, a lesson called `lower-bound.md` could preserve the first-position objective under a clearer name. Review the body, contract, assumptions, exercises and acceptance criteria before making an equivalence claim.

### 2.3 Snapshot integrity versus authenticity

A digest is a compact value computed from bytes. Record the digest algorithm (for example SHA-256), the exact artifact and its scope. A changed byte will normally produce a different cryptographic digest. Matching digests provide strong practical evidence of byte identity under the stated algorithm, but do not logically exclude collisions or establish who authored or approved the artifact. Compare with a trusted digest or verify the actual bytes when exactness matters.

A digest of a tree text identifies that text, not the bodies of files named by the tree. A digest of one file is not a digest of an entire repository. A Git object identifier is tied to Git's object representation and hash format; do not expect it to equal a raw-file SHA-256 digest. Record the method, not just a string of hexadecimal characters. If line endings or encoding change, raw file bytes can change without altering a lesson's meaning. Preserve the raw artifact and document any separate normalized comparison.

### 2.4 Evidence vocabulary and strength

Use evidence descriptions separately from register status:

| Evidence description | What may be claimed | What may not be claimed |
|---|---|---|
| Directly observed path | A named entry exists in the inspected inventory. | Its body exists, is correct, or was historically retained. |
| Directly compared paths | A specified pair of inventories has a matching or unmatched entry. | A rename, deletion decision or content equivalence without further evidence. |
| Previously reported comparison | A supplied review document reports a particular result. | That the reviewer of the current register independently reproduced it. |
| Directly inspected content | A particular version contains the reviewed text or objective. | Complete equivalence without reviewing both sides against a defined scope. |
| Verified outcome mapping | The inspected content and associated assessment criteria support a scoped relationship. | A historical change approval or learner mastery. |
| Recorded approval | A specific authority authorized a defined change for a stated baseline. | That implementation or every post-change test succeeded. |
| Unknown / pending | Evidence is missing or not yet sufficient. | That the item is absent or has failed merely because it is unknown. |

Keep observations, inferences, decisions and assumptions in distinct fields. For example: observation = the new tree contains a file; inference = the file may replace an older topic; decision = retain the current name pending content review. Do not rewrite an inference as an observation.

## 3. Comparing inventories and classifying migrations

### 3.1 Declare comparison scope first

Every comparison needs two identifiable input artifacts and the same logical scope. A discipline-wide tree includes preceding-stage content that is not part of a stage-only inventory. Comparing these raw lists would incorrectly classify every preceding-stage path as missing from the smaller scope.

For this register the normal comparison scope is `02-Data Structures & Algorithms/`, with relative paths expressed from that root. The full discipline tree is a source of the DSA subtree; a separately supplied stage tree would be another source of the same scope. Neither is automatically the historical original. Keep the stage root as an explicit directory entry when counting total nodes; exclude it consistently when counting descendants only.

Record entry kind as `directory`, `file`, or another explicit kind if the source supports it. A trailing slash in the supplied tree denotes a directory. In an actual repository, distinguish symlinks and submodules if relevant. Empty directories may be represented in a planned tree but absent from a Git commit; the sources do not necessarily have identical inventory semantics.

### 3.2 Normalize representations without renaming entities

A printed tree contains indentation and branch glyphs that describe hierarchy, not path characters. Read the nesting to reconstruct the full path, then remove only those display markers. Use `/` as the comparison separator when the input formats declare that convention; retain original spelling, spaces, punctuation, case and directory semantics. Do not globally replace a literal backslash in an actual filename unless the source format defines it as a separator.

Example:

```text
02-Data Structures & Algorithms/
├── 00-Shared_Standards_and_Templates/
│   └── README.md
└── C01-Algorithmic Foundations and Problem-Solving/
    └── 00-Stage-3-Overview/
        └── README.md
```

Normalized descendant entries:

```text
D 00-Shared_Standards_and_Templates/
F 00-Shared_Standards_and_Templates/README.md
D C01-Algorithmic Foundations and Problem-Solving/
D C01-Algorithmic Foundations and Problem-Solving/00-Stage-3-Overview/
F C01-Algorithmic Foundations and Problem-Solving/00-Stage-3-Overview/README.md
```

There are five descendants, two files and three directories; including the stage root gives six nodes. The two README names are not duplicate paths. Comparing basenames alone would conflate them.

Do not silently lowercase names, collapse Unicode variants, strip meaningful spaces, normalize away `..` traversal or follow filesystem links while merely comparing a supplied inventory. Flag unsafe, ambiguous or malformed entries and duplicate keys for review. On a case-insensitive platform, distinct case-sensitive repository paths can collide at checkout; report that as a separate portability risk, not as permission to merge the paths. Reject a hierarchy with missing or ambiguous parent nodes instead of guessing.

### 3.3 Compute the path comparison

Let A be the set of normalized typed paths in the first comparable snapshot and B the corresponding set in the second. A set here means a collection of unique entries. This simple use of sets does not require learning hash-table implementation.

| Quantity | Meaning |
|---|---|
| A ∩ B | Present in both snapshots with the same path and type. |
| A − B | Present only in A within the comparison scope. |
| B − A | Present only in B within the comparison scope. |
| A ∪ B | Present in at least one snapshot. |

The two partitions must reconcile: count(A) = count(A ∩ B) + count(A − B), and count(B) = count(A ∩ B) + count(B − A). The union count is count(A) + count(B) − count(A ∩ B). Validate duplicate input entries before set conversion, because converting to a set would hide duplicates.

For example, A lists `a.md`, `b.md`, `c.md`; B lists `a.md`, `d.md`, `e.md`. The intersection is `{a.md}`, A-only contains `b.md` and `c.md`, B-only contains `d.md` and `e.md`, and the union contains five distinct files. The only established conclusion is one exact path match and four one-sided entries. You do not yet know whether any of these represent a rename or split.

An entry that changes from directory to file is not an exact typed-path match. A type conflict should be reported distinctly, along with its implications for child paths. If A is genuinely a historical baseline and B is its successor, A-only and B-only entries may be described as removed and added paths relative to that pair, but that language still does not establish the reason or approval. For two contemporaneous inventories use neutral labels such as `full-tree-only` and `stage-only`.

### 3.4 Mapping classifications

| Mapping type | Typical cardinality (source → destination) | Evidence needed beyond path comparison |
|---|---|---|
| Exact path match | 1 → 1 | None for path identity; bodies for educational equivalence. |
| Added path | 0 → 1 | Verified comparable snapshots; decision and origin if claiming an approved addition. |
| Removed path | 1 → 0 | Verified comparable snapshots; disposition of old objectives and approval for intentional removal. |
| Rename | 1 → 1 | Evidence linking old and new names in the same logical location; body review and history for stronger claims. |
| Move | 1 → 1 | Evidence linking changed parent locations; update inbound/outbound references and prerequisites. |
| Rename and move | 1 → 1 | Both name and parent changed; confirm lineage. |
| Split | 1 → many | Map each original outcome to destination outcomes and assessments; detect overlap or omission. |
| Merge | many → 1 | Demonstrate that the combined destination retains every required original outcome or explicitly records approved changes. |
| Reorganization | many → many | Use objective-level links; verify ownership, coverage and dependency order. |
| Duplicate-topic candidate | any | Compare intent, depth, audience and exercises; identify primary owner and purposeful revisits. |
| Inventory discrepancy | not a historical mapping | Establish scope and source versions; reconcile the lists without inferring chronology. |
| Unresolved relationship | unknown | Obtain missing baseline, bodies, rationale or decision evidence. |

Cardinality describes the mapping, not the quality of it. A split can improve teaching sequence while accidentally omitting a prerequisite. A merge can remove redundancy while making a lesson too difficult. A duplicate heading may be intentional review or an advanced revisit. An apparent deletion might instead be a moved objective whose file was renamed. A mapping must be justified at the right level.

### 3.5 Status rules

The following five migration status labels implement the shared roadmap. Do not substitute a different status vocabulary just because a tool uses different labels. Keep a separate decision field and a separate evidence-availability field.

| Status | Minimum basis | Meaning and limitation |
|---|---|---|
| `path-match` | Two identified comparable inventories contain an exact typed path, or a scoped current-inventory pair supports it. | Verified for that path comparison only; no historical equivalence implied. |
| `candidate mapping` | A plausible relationship is recorded with specific reasons. | Requires confirmation; may be rejected after inspection. |
| `content-verified` | Both relevant bodies and stated learning-outcome criteria were reviewed with evidence. | Scoped educational coverage verified; history or approval may still be pending. |
| `unresolved` | Missing, inconsistent or insufficient evidence; open question and next action recorded. | Neither success nor confirmed loss. |
| `approved change` | Explicit authorization for a specified change and baseline from an authorized approver, linked to the decision. | Approval does not itself prove implementation, coverage, learner competency or release. |

For a mapping where historical evidence is missing but a current pair is matched, record the observation as `path-match` for the current-inventory comparison and leave the **historical mapping status** `unresolved`. This avoids turning a scoped fact into a historical conclusion. The generic evidence packet statuses from F01 (`draft`, `checked`, `blocked`, `approved`) can describe the document or evidence artifact separately; do not use them to replace the five mapping statuses.

A typical lifecycle is:

```text
unresolved → candidate mapping → content-verified → approved change
      ↑               |                 |
      └───────────────┴─────────────────┘  if evidence is invalidated

path-match is a separate scoped path observation, not a compulsory stage.
```

This is not a mandatory one-way state machine. An already approved change can fail implementation checks or be superseded by a new version; preserve the approval and record the later failure or new decision rather than rewriting history. Approval may authorize proposed work before implementation; the implementation and release gates must remain distinct.

## 4. Step-by-step migration review workflow

### Step 1 — Establish authority and retain the raw artifacts

Obtain the actual original baseline, the redesigned snapshot, relevant change decisions and the bodies of the items under review. Assign stable snapshot IDs and record scope, version, origin, acquisition date and digest where possible. A tree file or a roadmap with a historical comparison summary is useful, but is not a substitute for the missing source baseline. If only one snapshot is available, complete a current inventory review and leave the historical comparison pending.

Keep the raw copies read-only by practice and preserve their revision identity. If you are working in a repository, distinguish a committed revision from the current working directory, which may contain untracked or modified files. Never overwrite a baseline with the latest version to make a comparison pass. Keep confidential material in an appropriately restricted workspace. Record only necessary metadata in shared records; a hash does not anonymize sensitive content.

### Step 2 — Normalize and validate paths

Declare the root, directory counting rule, file types, separator and case policy. Reconstruct each full relative path from the input representation. Preserve names exactly. Detect invalid tree hierarchy and duplicate full paths. Compare like with like. Report any exclusions explicitly; for example, prompts may be counted as files but classified as authoring support rather than completed lessons.

If snapshots contain different scopes or file kinds, stop the affected comparison and correct the scope. Do not present an incomplete list as a complete source just because its count is convenient.

### Step 3 — Compare exact paths and record discrepancies

Calculate intersection, A-only and B-only sets, separately for directories and files when useful. Reconcile totals, then review type conflicts and duplicate-key errors. Retain the complete unmatched list for audit when both lists are available. An aggregate number is not enough to identify individual differences.

For each discrepancy ask whether it is explained by scope, snapshot revision, an omitted entry, an intentional change or an unknown reason. Do not assign a historical change category until the source relationship is justified.

### Step 4 — Propose mappings without committing changes

Match obvious exact paths first, then review unmatched items by topic and role. Similar title, shared keywords or similar text can suggest a candidate; they do not prove it. Record the mapping type, all source and destination paths, rationale and intended owner. For splits and merges use a group ID so all related rows can be reviewed together.

A rename suggestion generated by a version-control diff is based on comparison heuristics. Inspect relevant changes, source and target content and available history. Similar boilerplate shared across lessons can create misleading rename candidates. If a file was copied and both copies remain, determine whether this is deliberate reuse, a new independent lesson or unintended duplication.

### Step 5 — Compare content and learning objectives

Read both actual file bodies, not only names or headings. Identify what the original intended to teach: definitions, prerequisites, algorithms and input contracts, correctness conditions, complexity and limitations, examples, exercises, tests and completion criteria where applicable. Extract observable learning objectives into stable IDs; link to their source locations. Compare them against the destination lesson(s) and assessment(s). Use F07 for the lesson structure and F13 for competency evidence when evaluating whether the migrated curriculum can teach and assess the intended skill.

Use outcome-level coverage categories:

- **Full:** all requirements for the scoped outcome are represented in the destination evidence.
- **Partial:** some requirements remain missing or weakened; list them.
- **Not covered:** inspected destination evidence does not cover the scoped requirement.
- **Unknown:** required content or evidence is unavailable or has not been reviewed.
- **Approved scope change:** a deliberate changed or retired outcome has been authorized; keep it visible and separate from preserved outcomes.

These are coverage labels, not the five register statuses. Coverage applies only to the defined outcome and versions, not to the whole curriculum unless all outcomes have been reviewed.

A lesson that retains a function name but removes handling of empty input may fail outcome equivalence. A proof-based lesson replaced by code alone might retain an implementation objective but lose the ability to justify correctness. A worked answer that replaces an independent task may remove a critical assessment opportunity even though all theory remains. Verify learning activities, not merely text similarity.

### Step 6 — Check traceability in both directions

```text
Original outcome → Destination owner → Lesson section → Practice → Assessment
         ↑                                                       |
         └──────────── reverse evidence and justification ───────┘
```

Forward checking finds original outcomes that have no sufficient destination. Backward checking finds destination objectives without an original source or documented reason for addition. A new objective is not necessarily wrong: it may be an approved extension. However, it should have a stated purpose, owner, prerequisites and acceptance evidence.

For example, a hypothetical original search lesson requires (O1) implementing membership search and (O2) justifying the invariant. A destination lesson implements search, and a test checks only returned answers. Forward review marks O1 potentially covered but O2 unverified until the proof exercise is inspected. If the destination also requires parallel search, backward review flags it as a new objective needing rationale and prerequisites. This does not authorize introducing parallel search into the actual DSA roadmap.

### Step 7 — Review dependency and assessment impacts

Curriculum entities have relationships. A lesson may depend on a prerequisite; a project may require a particular operation; an assessment may assume a concept has already been taught. When an owner moves, references can become stale even if lesson content remains correct.

For each affected item inspect:

| Impact area | Review question |
|---|---|
| Prerequisite | Is the prerequisite taught before the lesson that needs it? |
| Primary owner | Which lesson owns the full explanation and where are previews/revisits? |
| Curriculum map | Does the stage map still identify the correct owner and path? |
| Lesson navigation | Do links, READMEs and cross-references resolve to the intended artifact? |
| Practice bank | Are problem IDs, tags and intended difficulty still consistent? |
| Project | Do required concepts, code paths, setup and acceptance criteria remain available? |
| Completion gate | Does the assessment still test each required outcome at the intended depth? |
| Role-specific preparation | Are role-relevant skill mappings and evidence still linked? |
| Source register | Are source permissions, attributions and version information preserved? |
| Progress records | Can previously recorded learner evidence still be interpreted correctly? |

The apparent ordering of directory entries is not necessarily the prerequisite order. In this discipline modules are grouped by categories. Use the learning-sequence owner rather than deriving prerequisites mechanically from numeric labels. Later, dependency graphs can help find cycles, but a simple dependency table is enough for an introductory review.

### Step 8 — Record the decision and request approval if a change is proposed

State what should happen, why, alternatives considered, affected scope, known risks and acceptance criteria. A missing record is not permission to delete or rename content. If a change is requested, the responsible curriculum owner must explicitly authorize it according to the applicable governance process. A reviewer can recommend; they cannot invent an approver or treat self-review as independent approval.

For this module the standing constraint is to preserve existing filenames, terminology and directory structure. Even an apparently beneficial reorganization must remain a proposal unless separately authorized. If no authority or historical decision is available, record `Pending — authorized curriculum owner` and the next action. Never enter a guessed approval date.

### Step 9 — Validate after any authorized implementation

After an approved change, capture the implemented revision and compare it against the agreed destination scope. Verify exact paths, content mapping, references, prerequisite order, projects and applicable completion gates. Retain regression evidence. If a critical gap is found, do not freeze the changed baseline; correct the discrepancy through the authorized process, or use the agreed recovery plan. Preserve original snapshots for recovery and review.

### Step 10 — Maintain the register and re-open stale evidence

Every row should identify the versions it describes. If one of those versions changes, assess whether the previous evidence still applies. Do not silently reuse a digest or a content comparison across a different revision. Append a dated revision note or create a superseding row linked to the previous decision. A register is a living audit record, not a static list of names.

## 5. Reusable blank migration register template

Copy this template into a working register instance when reviewing an authorized curriculum change. Keep the template itself intact. The scope is curriculum evidence; there is no requirement to create a new directory in the prescribed project tree.

**Field conventions:** R = required; O = optional or conditional. A required field with missing evidence must say `Unknown` or `Pending`, identify the responsible role and state the next check. `N/A — reason` is appropriate only when a field truly does not apply. An empty cell cannot establish a pass. A historical path that is not available must be recorded as `Unknown — not supplied`, not guessed from a current name.

### 5.1 Register header and snapshot manifest

```text
Register ID (R):
Schema version (R):
Author / recorder and date (R):
Record status (R: draft / checked / blocked / approved):
Discipline / stage / scope root (R):
Purpose and comparison type (R):
Authoritative source selection and rationale (R):
Original snapshot ID (R):
Redesigned snapshot ID (R):
Other comparison snapshots, if any (O):
Normalization and entry-kind rules (R):
Counting convention / exclusions (R):
Evidence location and access policy (R):
Verification method and result (R):
Reviewer (O; required if claiming independent review):
Approval authority / decision reference (R; pending if unavailable):
Next review trigger (R):
```

| Snapshot ID (R) | Role and source artifact (R) | Scope (R) | Revision/date or digest (R) | Availability and evidence location (R) | Limitations (R) |
|---|---|---|---|---|---|
| `<ID>` | `<historical original / redesigned candidate / current comparison>` | `<root>` | `<revision or digest; pending if unavailable>` | `<path or authorized record>` | `<limits>` |

Optional fields include raw SHA-256 digest, repository commit identifier, artifact encoding, export method and capture timestamp. If execution is used to create evidence, record the executed procedure, environment and code revision or digest as required by F01. A manually inspected register does not need a Python version field.

### 5.2 Inventory reconciliation worksheet

| Measure (R) | Snapshot A | Snapshot B | Evidence and notes |
|---|---|---|---|
| Scope and root | `<...>` | `<...>` | `<same logical scope?>` |
| Directory count including/excluding root | `<...>` | `<...>` | `<policy>` |
| File count | `<...>` | `<...>` | `<policy>` |
| Total nodes | `<...>` | `<...>` | `<sum>` |
| Duplicate keys / type conflicts | `<...>` | `<...>` | `<investigation>` |
| Exact typed-path intersection | `<count or unknown>` | `<same intersection count>` | `<evidence>` |
| A-only / B-only | `<A-only>` | `<B-only>` | `<complete difference record or pending>` |
| Count reconciliation | `<result>` | `<result>` | `<formula / method>` |

### 5.3 Mapping index and detailed record

Use the index for navigation and the detailed record for substantive decisions. For a small curriculum, the detailed record alone is enough if all required fields are retained.

| Mapping ID (R) | Original snapshot / path / topic (R) | Redesigned snapshot / path / topic (R) | Mapping type (R) | Intended owner (R) | Coverage / evidence (R) | Status (R) | Decision / reason (R) | Approver / pending (R) | Change date / next action (R) |
|---|---|---|---|---|---|---|---|---|---|
| `MIG-...` | `<ID; exact path; objective or unknown>` | `<ID; exact path; objective or unknown>` | `<type>` | `<owner role>` | `<scope, outcome, evidence IDs>` | `<one status>` | `<proposal or decision>` | `<authority/evidence or pending>` | `<actual date or unknown; next check>` |

```text
Mapping ID (R):
Record revision / recorder / record date (R):
Original snapshot, path(s), topic(s), objective IDs (R):
Redesigned snapshot, path(s), topic(s), objective IDs (R):
Mapping type and cardinality (R):
Mapping group / split-merge cross-reference (O):
Intended primary owner and related preview/revisit owners (R):
Path-level observations and verification result (R):
Content and learning-outcome comparison / coverage (R):
Evidence artifact identifiers and locators (R):
Evidence availability and limitations (R):
Observed facts vs inferred relationship (R):
Mapping status (R):
Change rationale and alternative decisions (R):
Dependency / assessment impact and acceptance checks (R):
Decision and approval authority / decision reference (R):
Actual change date or Unknown / N/A (R):
Next action, responsible role and trigger/date (R):
Content hashes, diff reference, prior record / reviewer (O):
Implementation revision / verification and release status (O; required for implemented-change claims):
```

### 5.4 Outcome traceability matrix

| Original outcome ID and evidence | Destination outcome ID and owner/path | Teaching evidence | Practice/assessment evidence | Coverage | Gap or change reason | Action/decision reference |
|---|---|---|---|---|---|---|
| `<O1 or N/A for an authorized new objective>` | `<D1 or unknown>` | `<locator>` | `<locator>` | `<full / partial / not covered / unknown / approved scope change>` | `<reason>` | `<action>` |

For a split, add multiple destination links with the same stable original outcome ID as needed, without counting the original outcome multiple times. For a merge, keep each source outcome distinct. For new outcomes create destination-side records with rationale and approval status; for retired outcomes retain a source-side record and disposition.

### 5.5 Change proposal, gap log and freeze record

| Gap ID | Related mapping | Observed issue and impact | Owner role | Required evidence/action | Status and next check |
|---|---|---|---|---|---|
| `<GAP-...>` | `<MIG-...>` | `<fact; impact>` | `<role>` | `<specific artifact/check>` | `<open/closed; trigger>` |

```text
Decision ID (R if a change is proposed):
Requested change and reason (R):
Affected paths, outcomes and dependencies (R):
Alternatives and trade-offs (R):
Acceptance checks and recovery plan (R):
Authorized approver and decision date/reference (R; pending if absent):
Implementation revision / date (R if implemented):
Post-change verification result and evidence (R if implemented):
Open gaps and explicit scope exclusions (R):
Freeze decision and authority (R if a freeze is requested):
Supersedes / revision history (O):
```

### 5.6 Field usage and review tips

The snapshot IDs prevent ambiguity when the same filename exists in several revisions. The mapping ID remains stable even if a candidate relationship is revised. The owner field identifies responsibility, not an invented named person. The evidence field must allow another reviewer to find the relevant artifact and check the claim. Coverage should specify what was compared. The decision field records what to do; the status field records what evidence presently supports. The date field distinguishes when a record was created from when a historical change actually occurred. The next-action field makes unresolved evidence actionable.

For large many-to-many mappings, maintain one record per meaningful relationship or group, not one row per possible pair. Keep the underlying evidence granular enough that one missing objective cannot be hidden in a large aggregate row. Use the compact index for navigation and the outcome matrix for detailed review.

## 6. Populated register — actual curriculum evidence

This section is a working record for the supplied curriculum. It distinguishes an observed current listing from a previously reported comparison and from an unavailable historical baseline. It does not assert an authorized migration has taken place. The record date is 15 December 2026; it is not a historical redesign date.

### 6.1 Register header and available snapshots

| Field | Recorded value |
|---|---|
| Register ID | `DSA-MIG-REGISTER-001` |
| Schema / revision | v1.0 / initial populated review candidate |
| Recorder / date | Curriculum document author / 15 December 2026 |
| Record status | `checked` for the current inventory; historical verification `blocked` |
| Comparison scope | DSA stage root, plus the explicitly listed target module |
| Historical original | `SNAP-OLD-UNKNOWN` — not supplied |
| Intended redesigned inventory | `SNAP-FULL-01` — current discipline tree, not a certified frozen release |
| Other comparison artifacts | `SNAP-MODULE-01`, `SNAP-PROMPT-01`, `SNAP-STAGE-UNAVAILABLE` |
| Source authority | Full discipline tree for planned paths; module roadmap for F09 requirements; generation prompt for preservation and authoring instructions |
| Normalization | Root-relative paths, exact names and case, directories distinguished from files; branch symbols removed; full parent path reconstructed |
| Count convention | Include DSA stage root in node/directory totals; count all listed file entries, including prompts; count module's 15 files separately |
| Evidence location | Supplied curriculum documents; local authoring workspace; authorized historical records pending |
| Verification result | Current DSA inventory and three target lists compared; historical and prior stage-only comparisons not reproduced |
| Approval | Pending — authorized curriculum owner; no historical decision evidence supplied |
| Next review trigger | Receipt of original inventory, prior stage-only inventory, original file bodies or authorized change records |

Snapshot manifest:

| Snapshot ID | Artifact / role | Evidence available | Scope / limitation |
|---|---|---|---|
| `SNAP-FULL-01` | `Python_Programming_&_DSA.md` | Entire current discipline tree text | Planned paths, not the bodies of all listed files; DSA subtree used for comparison |
| `SNAP-MODULE-01` | `00-Shared_Standards_and_Templates.md` | Module roadmap, exact target tree, previously reported path comparison and F09 learning requirements | Review candidate dated 13 December 2026; includes earlier aggregate findings, not both raw inventories |
| `SNAP-PROMPT-01` | `File-generation-prompt.txt` | Exact target list and binding generation instructions | Target module only; not the historical original or stage-wide inventory |
| `SNAP-STAGE-UNAVAILABLE` | `Entire-Project-Tree.txt` (named by module roadmap) | Prior comparison described by `SNAP-MODULE-01`; original artifact unavailable to this review | Prior DSA stage-only snapshot; neither its exact full path set nor digest can be independently recovered from aggregate counts |
| `SNAP-OLD-UNKNOWN` | Pre-redesign baseline | Not supplied | Original date, paths, content, change records, digest and authoritative scope unknown |

To identify the three currently available text artifacts precisely, the following raw-byte SHA-256 digests belong to the inspected copies. These identify the reference documents, not the contents of the files listed within those documents. Recompute on your copies if you need byte-level reconciliation. Do not treat a digest as evidence of approval.

| Snapshot | SHA-256 digest |
|---|---|
| `SNAP-FULL-01` | `b0addc737f2918d1fce201edc8c2451f01f7fcdbf1875a2e38e1e106b47a4947` |
| `SNAP-MODULE-01` | `b03d13c9570bff7fecec384bde14a0bb31babe1dc83874a4154af5fe95eb57bf` |
| `SNAP-PROMPT-01` | `847fde9217c3c8a03a11ebf01d227652ea87900caf7752c901dede082ef5e44e` |

### 6.2 Actual inventory reconciliation and reported comparison

The DSA subtree starts at `├── 02-Data Structures & Algorithms/` in the discipline tree and ends before the next discipline-root sibling. Reconstruct its full paths according to their nesting. The complete DSA subtree, including its root, has 1,226 nodes: 266 directories and 960 files. There are 1,225 distinct descendant paths. The file list contains 39 filenames matching `PROMPT-*.md`. Those are entries in a planned inventory, not a count of authored or completed lessons.

The module roadmap describes a separate comparison of the discipline tree with a stage-only inventory. It reports that the stage-only inventory had 1,189 nodes: 266 directories and 923 files; all of its paths matched paths in the discipline tree; 37 extra paths in the full tree were `PROMPT-*.md` entries. The stage-only artifact is not available in this review. The following reconciliation preserves that earlier claim without presenting it as newly observed evidence.

| Measure | Current discipline tree (directly checked) | Stage-only tree (previously reported in module roadmap) |
|---|---:|---:|
| Directories including DSA root | 266 | 266 |
| Files | 960 | 923 |
| Total nodes including root | 1,226 | 1,189 |
| File count difference | 37 (arithmetic using reported second count) | — |
| Exact node intersection including root | Not independently compared | 1,189 reported |
| Full-tree-only nodes | Not independently enumerated | 37 reported, all prompts |
| Stage-tree-only nodes | Not independently enumerated | 0 reported |
| Duplicate full descendant paths | 0 in inspected discipline tree | Not independently checked |
| `PROMPT-*.md` entries | 39 directly counted | Total not independently checked |

The counts reconcile arithmetically: 266 + 960 = 1,226; 266 + 923 = 1,189; 960 − 923 = 37; and 1,226 − 1,189 = 37. Equal directory counts alone would not prove directory identity. Likewise, a count difference of 37 does not establish that exactly 37 paths are unmatched unless the earlier subset relationship is verified. The reported comparison asserts that relationship; the raw second inventory is needed to reproduce it.

The current 39 prompt entries and the reported 37 extra prompts measure different things. If the previously reported subset relationship and extra-prompt classification apply to exactly this full snapshot, two prompt entries would have been common to both inventories (39 − 37 = 2). This is a conditional arithmetic inference, not an independently observed count of stage-only prompts. Do not infer which two paths they were, remove 37 prompts or identify historical additions based on this statement.

The pre-redesign baseline has not been supplied. There is no original-to-redesigned path intersection, historical addition count, historical removal count or verified historical outcome-coverage percentage that can be calculated from the current materials.

### 6.3 Verified target module inventory

The following exact tree is preserved. The full discipline tree, module roadmap and generation prompt each list the same 15 immediate child files in the same order. The 15/15 target inventory match is a scope-limited structural finding; it is not a historical migration-completion percentage.

```text
├── 02-Data Structures & Algorithms/
│   ├── 00-Shared_Standards_and_Templates/
│   │   ├── README.md
│   │   ├── algorithm-template-and-correctness-proof-template.md
│   │   ├── applied-algorithm-benchmark-template.md
│   │   ├── brute-force-oracle-and-differential-testing-template.md
│   │   ├── complexity-and-constraint-analysis-template.md
│   │   ├── interview-mock-scorecard-template.md
│   │   ├── lesson-teaching-and-practice-standard.md
│   │   ├── online-assessment-review-template.md
│   │   ├── original-to-redesigned-migration-register.md
│   │   ├── pattern-recognition-and-counterexample-template.md
│   │   ├── problem-record-and-source-attribution-template.md
│   │   ├── python-reference-implementation-and-test-template.md
│   │   ├── readiness-rubric-and-remediation-template.md
│   │   ├── role-specific-preparation-template.md
│   │   └── spaced-repetition-and-error-log-template.md
```

All filenames below have the exact stage-relative prefix `00-Shared_Standards_and_Templates/`. F01–F15 are roadmap file IDs in tree order; they are not part of the filenames and do not represent historical mapping IDs.

| ID | Exact child filename | Current match across three lists | Intended role per roadmap | Historical mapping |
|---|---|---|---|---|
| F01 | `README.md` | `path-match` | Orientation and workflow | `unresolved` |
| F02 | `algorithm-template-and-correctness-proof-template.md` | `path-match` | Algorithm specification and proof | `unresolved` |
| F03 | `applied-algorithm-benchmark-template.md` | `path-match` | Empirical performance | `unresolved` |
| F04 | `brute-force-oracle-and-differential-testing-template.md` | `path-match` | Independent verification | `unresolved` |
| F05 | `complexity-and-constraint-analysis-template.md` | `path-match` | Resource and constraint analysis | `unresolved` |
| F06 | `interview-mock-scorecard-template.md` | `path-match` | Mock interview evidence | `unresolved` |
| F07 | `lesson-teaching-and-practice-standard.md` | `path-match` | Teaching methodology | `unresolved` |
| F08 | `online-assessment-review-template.md` | `path-match` | Online assessment review | `unresolved` |
| F09 | `original-to-redesigned-migration-register.md` | `path-match` | Migration traceability | `unresolved` |
| F10 | `pattern-recognition-and-counterexample-template.md` | `path-match` | Pattern applicability | `unresolved` |
| F11 | `problem-record-and-source-attribution-template.md` | `path-match` | Problem provenance and attempts | `unresolved` |
| F12 | `python-reference-implementation-and-test-template.md` | `path-match` | Python implementation and tests | `unresolved` |
| F13 | `readiness-rubric-and-remediation-template.md` | `path-match` | Competency and corrective practice | `unresolved` |
| F14 | `role-specific-preparation-template.md` | `path-match` | Role evidence and prioritization | `unresolved` |
| F15 | `spaced-repetition-and-error-log-template.md` | `path-match` | Retention and error history | `unresolved` |

The current roles are drawn from the proposed module roadmap and do not establish older names, historical equivalence or complete implementation of the planned content. For every historical row, the common original snapshot is `SNAP-OLD-UNKNOWN`, the original path/topic is unknown, intended owner is the relevant shared template, approver is pending, historical change date is unknown and next action is to obtain the source baseline and map actual outcomes. The rows are a current inventory checklist, not 15 invented one-to-one historical migrations.

### 6.4 Required migration examples

The three mapping IDs below are the examples established by the module roadmap. They retain the reported distinctions and make the current evidence explicit. In each record the historical comparison is unresolved; the current observations have their own scope.

#### MIG-001 — README path match without historical equivalence

| Required field | Completed value |
|---|---|
| Mapping ID / revision / record date | `MIG-001` / v1 / 15 December 2026 |
| Original snapshot / path / topic | `SNAP-OLD-UNKNOWN` / Unknown — not supplied / Unknown |
| Redesigned snapshot / path / topic | `SNAP-FULL-01` / `00-Shared_Standards_and_Templates/README.md` / shared standards orientation |
| Mapping type | Current exact path match; historical relationship unknown |
| Intended owner | F01; shared standards module maintainer |
| Path evidence | `SNAP-FULL-01`, `SNAP-MODULE-01`, `SNAP-PROMPT-01` list the same exact stage-relative path. Earlier roadmap reports a match across full and stage-only trees. |
| Coverage / content evidence | Current path identity verified across three available lists. Historical source content not available; equivalence unknown. |
| Status | `path-match` for available current-list observation; historical status `unresolved` |
| Decision / reason | Preserve the path. No rename, removal or historical retention claim is supported. |
| Dependency impact | Entry point for all shared documents; a future authorized change must check all inbound/outbound links and orientation gates. |
| Approver / change date | Pending — authorized curriculum owner / Unknown |
| Next action | Obtain original inventory and README body; compare objectives, file navigation and gates. Revisit on receipt. |

A currently generated README, if available, is a destination-side artifact only. Its existence cannot establish which historical objectives it preserved without the original body. Do not promote this record to `content-verified` merely because the new README is well written.

#### MIG-002 — Stage overview prompt discrepancy

| Required field | Completed value |
|---|---|
| Mapping ID / revision / record date | `MIG-002` / v1 / 15 December 2026 |
| Original snapshot / path / topic | `SNAP-OLD-UNKNOWN` / Unknown — not supplied / Unknown |
| Redesigned snapshot / path / topic | `SNAP-FULL-01` / `C01-Algorithmic Foundations and Problem-Solving/00-Stage-3-Overview/PROMPT-Stage-3-Overview.md` / stage-overview authoring prompt |
| Mapping type | Current inventory discrepancy reported by roadmap; historical relationship unknown |
| Intended owner | Stage overview maintainer; authoring support |
| Path evidence | Exact full-tree path directly inspected. `SNAP-MODULE-01` reports omission from `SNAP-STAGE-UNAVAILABLE`. That omission is not independently verified here. |
| Coverage / content evidence | Presence of full-tree entry only. Actual prompt body and historical content comparison unavailable in these reference inventories. |
| Status | `unresolved` |
| Decision / reason | Preserve the full-tree path. Do not infer deletion, rename, new addition or lesson completion. |
| Dependency impact | May affect authoring workflow; do not count the prompt as a taught lesson or change a learning gate on filename evidence alone. |
| Approver / change date | Pending — authorized curriculum owner / Unknown |
| Next action | Obtain the exact stage-only snapshot; reproduce path membership and determine scope or revision explanation. Investigate history only with original baseline and change records. |

The roadmap's stated 37-entry difference is a separate stage-wide comparison. This one example does not identify the other 36 entries, and the current list of all 39 prompts must not be treated as the difference list.

#### MIG-003 — Preserve the Stage-3 overview label

| Required field | Completed value |
|---|---|
| Mapping ID / revision / record date | `MIG-003` / v1 / 15 December 2026 |
| Original snapshot / path / topic | `SNAP-OLD-UNKNOWN` / Unknown — not supplied / numbering history unknown |
| Redesigned snapshot / path / topic | `SNAP-FULL-01` / `C01-Algorithmic Foundations and Problem-Solving/00-Stage-3-Overview/` / DSA overview |
| Mapping type | Current directory label observation; reported current path match; historical numbering unresolved |
| Intended owner | Stage overview maintainer |
| Path evidence | Full-tree directory name directly inspected. Module roadmap reports the same name in both current inventories. |
| Coverage / content evidence | Directory spelling verified in available full-tree listing; no historical renumbering decision or content equivalence established. |
| Status | `unresolved` for historical mapping |
| Decision / reason | Preserve `00-Stage-3-Overview/` exactly. The stage root's `02-` prefix is not permission to renumber this directory. |
| Dependency impact | Overview prerequisites, root navigation, authoring prompts, projects and completion gate; any future authorized change requires reference review. |
| Approver / change date | Pending — authorized curriculum owner / Unknown |
| Next action | Obtain earlier numbering decision or historical snapshots if needed; verify actual references before any authorized change. |

### 6.5 Outcome and gap register for the actual evidence

The missing source bodies prevent a genuine historical learning-outcome matrix. A responsible entry therefore records the missing evidence rather than fabricating original outcome IDs. The destination topic names below are intended roles from the current roadmap, not verified historical relationships.

| Original outcome | Current destination | Coverage | Evidence and next action |
|---|---|---|---|
| Unknown | F01 orientation | Unknown | `MIG-001`: obtain original README and compare learning and navigation objectives. |
| Unknown | Stage overview authoring prompt | Unknown | `MIG-002`: reconcile prior current inventories; determine whether authoring support is relevant to learning-outcome scope. |
| Unknown | Stage-3 overview | Unknown | `MIG-003`: obtain original overview structure and any numbering decision; review actual curriculum links. |

| Gap ID | Scope / mapping | Open issue and impact | Responsible role / next action |
|---|---|---|---|
| `GAP-001` | All historical mappings | No authenticated pre-redesign inventory; historical path classification cannot be completed. | Curriculum owner: supply a dated original snapshot and scope. |
| `GAP-002` | Current comparison / MIG-002 | Prior stage-only inventory absent; previously reported 37-path difference cannot be reproduced. | Inventory custodian: provide exact `Entire-Project-Tree.txt` version. |
| `GAP-003` | Historical outcome verification | Pre-redesign file bodies and complete source-side objective inventory absent; equivalence cannot be assessed. | Curriculum owner: supply original bodies and destination revisions for comparison. |
| `GAP-004` | Historical changes and approval | No authorized change rationale, approver or actual change dates supplied. | Authorized owner: provide decision records or explicitly agree to a prospective baseline, with history remaining unresolved. |
| `GAP-005` | Stage-level dependency and freeze | Names of planned integration files do not establish contents or all dependency checks. | Stage maintainer: reconcile actual stage maps, prerequisite records, projects and completion standards before stage freeze. |

All five gaps are open. No due date has been invented. The next review is triggered by receipt of the relevant evidence or an explicit, documented change in acceptance scope. The proposed new baseline option does not magically reconstruct or approve historical migrations.

### 6.6 Current disposition

- Target tree: preserve every exact path; no modification authorized here.
- Current inventory comparison across the three available target lists: checked, 15/15 paths match.
- Full-stage inventory counts: checked for `SNAP-FULL-01`.
- Prior full-versus-stage-only difference: reported by the roadmap, arithmetic reconciled, raw comparison pending.
- Historical migration: `unresolved`.
- Historical content equivalence: not established.
- Approval and freeze: pending; **historical migration-completion gate blocked**.

The administrative blocker is not a learner failure. A learner can master the procedure through a fictional example and a scoped current-inventory exercise while the curriculum owner obtains the missing materials. Likewise, the next shared template can be authored under the existing user instruction when requested; that does not close the historical gate.

## 7. Practical workbook — synthetic migration example

The following exercise is fictional and deliberately outside the actual curriculum tree. It illustrates how to compare available before/after inventories and why path counts are insufficient. Do not add these names to the real project.

### 7.1 Synthetic source snapshots

Assume two complete fictional three-file inventories in the same logical root. Their labels are exercise identifiers, not actual repository versions or historical evidence.

```text
SYN-OLD/
├── search-and-boundaries.md
├── loop-check.md
└── debugging-practice.md

SYN-NEW/
├── search.md
├── boundary-cases.md
└── loop-invariants.md
```

The source root labels differ because they identify separate snapshots; for comparison remove the snapshot container name and compare their internal relative paths. Both have three files and no subdirectories. There are no exact common file paths, three old-only files and three new-only files, giving six unique file paths in the union. Equal total counts do not mean equal content or no migration.

For the exercise, assume these fictional excerpts accurately represent the full stated learning objectives; a real migration must inspect the actual complete bodies, not rely on summaries alone.

| Original file / outcome | Stated requirement |
|---|---|
| `search-and-boundaries.md` / SYN-O1 | Implement membership search on a finite list. |
| `search-and-boundaries.md` / SYN-O2 | Explain and test empty and singleton input. |
| `loop-check.md` / SYN-O3 | State and justify a simple loop invariant and termination. |
| `debugging-practice.md` / SYN-O4 | Reproduce a failed search case and retain a regression test. |

| Destination file / outcome | Fictional content and assessment evidence |
|---|---|
| `search.md` / SYN-D1 | Membership search implementation and fresh membership-search exercise. |
| `boundary-cases.md` / SYN-D2 | Empty and singleton inputs with explicit expected results and independent test-writing exercise. |
| `loop-invariants.md` / SYN-D3 | Invariant and termination explanation, plus an independent proof exercise. |

No destination excerpt describes the regression-testing task. This is a known uncovered objective within the fictional complete exercise scope, not a claim about the real curriculum.

### 7.2 Candidate mappings and decisions

| Mapping ID | Original paths → redesigned paths | Type | Coverage in fictional scope | Status / proposed decision |
|---|---|---|---|---|
| `SYN-MIG-001` | `search-and-boundaries.md` → `search.md`, `boundary-cases.md` | Candidate split, 1 → 2 | SYN-O1 and SYN-O2 supported | `content-verified` for the stipulated synthetic outcomes; historical lineage and approval still not given. |
| `SYN-MIG-002` | `loop-check.md` → `loop-invariants.md` | Candidate rename, 1 → 1 | SYN-O3 supported | `content-verified` for the stipulated outcomes; exact historical rename still not proven. |
| `SYN-MIG-003` | `debugging-practice.md` → no known destination | Removed path relative to the synthetic snapshots, 1 → 0 | SYN-O4 not covered | `unresolved`; propose restoring a suitable regression exercise or obtain an explicit scope decision. |

Shared row fields in this exercise: original snapshot = `SYN-OLD`; destination snapshot = `SYN-NEW`; intended owner = fictional teaching maintainer; evidence = stated synthetic excerpt tables; decision authority = pending fictional owner; actual change date = unknown; next action = obtain change decisions and address SYN-O4; record is a teaching simulation, not an observed repository migration. These assumptions are sufficient for the scoped practice classification only.

### 7.3 Outcome traceability worksheet

| Original outcome | Destination outcome | Coverage | Check / action |
|---|---|---|---|
| SYN-O1 | SYN-D1 | Full | Membership search is taught and assessed. |
| SYN-O2 | SYN-D2 | Full | Boundary tests are taught and independently assessed. |
| SYN-O3 | SYN-D3 | Full | Invariant and termination both remain required. |
| SYN-O4 | None | Not covered | Retain the gap; propose an assessment and require approval. |

Forward trace finds one missing original objective. Backward trace finds all three destination outcomes linked to old objectives in the fictional scope. Three of four original outcomes are fully represented, giving 3 / 4 × 100 = 75% preserved-outcome coverage in this example. The numerator counts **unique original outcomes**, not destination files or mapping rows. There are zero path matches despite this 75% outcome coverage. Neither number demonstrates that an actual rename/split occurred or that a learner has mastered any of the outcomes.

A reviewer should not accept a full-preservation gate until SYN-O4 is restored or an explicit scope-change decision is recorded. If the owner approves retiring SYN-O4, preserve the original denominator and report the retirement separately; do not silently change the historical percentage to 100%. A new approved scope may have its own separately defined acceptance denominator.

### 7.4 Guided merge and duplicate-topic exercise

Consider two fictional original objectives: (M1) implement a stack and (M2) explain the last-in-first-out property. A proposed merged lesson teaches both and includes a coding exercise, but its assessment checks only push/pop output. The merge is not fully verified for M2 until a suitable explanation or reasoning task is present. A test of implementation does not necessarily assess the learner's ability to explain the abstract data type.

Now suppose another fictional lesson briefly recalls the stack property before teaching depth-first traversal. That repeated explanation is a duplicate-topic candidate, not necessarily redundant content. It may be a useful prerequisite refresher. Record a primary owner, preview owner, depth and the purpose of repetition before proposing any deletion. Do not remove the preview solely because the keyword appears in two files.

### 7.5 Optional version-control workflow (read-only)

If you already have an authorized local Git repository and know two actual commit IDs, you may inspect its history to supplement manual comparison. These are conceptual command examples, not commands executed against the user's repository. Replace the quoted placeholders with verified revisions. Run them at the repository root and restrict comparison to the correct stage path if appropriate.

```bash
git ls-tree -r --name-only "OLD_REVISION"
git ls-tree -r --name-only "NEW_REVISION"
git diff --name-status --no-renames "OLD_REVISION" "NEW_REVISION"
git diff --name-status -M "OLD_REVISION" "NEW_REVISION"
```

The first two commands list tracked entries recursively at the specified revisions, not untracked working files or all planned empty directories. The third shows changed paths without rename detection, and the fourth allows rename detection based on similarity. Inspect the complete diff and actual bodies for candidate mappings; a similarity score is not semantic equivalence or historical proof. For automated parsing of arbitrary filenames use appropriate NUL-delimited output and a compatible parser instead of assuming one display line equals one literal filename. No commit, checkout, move, delete or destructive command is needed for this exercise. If actual revisions are unavailable, use the manual synthetic inventory; do not fabricate commit IDs.

## 8. Advanced application, engineering judgment and maintenance

### 8.1 Stage-wide application by owner

The register applies throughout the DSA stage whenever an authorized curriculum change affects a path, objective or dependency. The following examples describe review obligations, not proposed changes to the current tree.

| DSA category | Example review concern |
|---|---|
| C01 Algorithmic Foundations and Problem-Solving | Preserve cost-model assumptions, proof obligations, baseline and toolkit readiness. |
| C02 Sequence, Search, Sorting and Range Patterns | Preserve boundary conventions, sortedness assumptions and pattern counterexamples. |
| C03 Abstract and Advanced Data Structures | Preserve interface contracts, representation invariants, operation-sequence tests and amortization prerequisites. |
| C04 Graph Algorithms and Network Optimization | Preserve graph direction/weight assumptions and dependencies between foundational and advanced algorithms. |
| C05 Algorithm Design Paradigms and Optimization | Preserve recurrence, state, induction and greedy proof obligations. |
| C06 Specialized Mathematical, Bitwise and String Algorithms | Preserve numeric and text representation assumptions, probability or arithmetic prerequisites where relevant. |
| C07 Applied DSA for Data, Systems and AI Engineering | Preserve workload definitions, quality constraints, baselines, benchmark scope and exact-versus-approximate guarantees. |
| C08 Interview Preparation, Practice and Integrated Capstones | Preserve assessment conditions, independent tasks, role requirements, remediation and evidence links. |

These eight categories remain unchanged. Specialist track coverage must follow the actual stage boundary and role-specific maps when available. The register does not promote previews into full prerequisites or require all specialist topics for all roles.

### 8.2 Measuring coverage without misleading percentages

Use distinct denominators for distinct questions:

| Metric | Calculation and evidence requirement |
|---|---|
| Target inventory match | Number of required target files whose exact paths are listed / number of required target files. For this review: 15 / 15 = 100%. |
| Historical path retention | Number of exact original paths still present / number of original paths in the verified scope. Cannot compute without original inventory. |
| Verified preserved-outcome coverage | Unique original required outcomes verified full / unique original required outcomes in the verified original scope. Keep unknowns in the known denominator; report unknown counts. |
| Disposition coverage | Unique original outcomes with documented, sufficiently evidenced dispositions / all known original outcomes. Distinguish preserved, modified, retired and unresolved. |
| Approval completion | Approved decisions / decisions requiring approval in the declared scope. Not a proxy for implementation quality. |
| Learner readiness | Evaluated separately through F13 and relevant completion gates. Not a migration metric. |

If the original denominator is unknown, report `Not computable — source baseline missing`, not zero or 100%. If a known scope has zero items, the fraction is undefined; state the empty-scope condition rather than dividing by zero. If only a sample was reviewed, label it a sample, not the whole curriculum. A row can have multiple destination links, so counting links as if they were unique preserved outcomes can inflate the numerator.

For a hypothetical 10-outcome baseline, if seven outcomes are fully verified, one partially covered, one approved for retirement and one unknown, report 7/10 fully preserved, with the other three dispositions separately. Do not count the partial, retired and unknown outcomes as full preservation. A separately defined new-scope gate might accept the retirement after approval, but the original coverage metric still describes seven of ten fully retained. No weighting is introduced unless the responsible owner defines and approves it in advance.

### 8.3 Practical applications beyond curriculum design

The same reasoning transfers to software, data and AI engineering. These are analogies and proposed review practices, not additional DSA implementation lessons.

| Engineering context | What must be traced | Why filename or component identity alone is insufficient |
|---|---|---|
| Software refactoring | Public contracts, API consumers, test coverage and configuration | Moving a file may preserve behavior; a same-named method can change error semantics. |
| Data pipeline migration | Source/target schema fields, null handling, keys, transformations and reconciliation tests | Identical field names can have different units, types or meanings. |
| ML feature pipeline | Feature definitions, training/serving transformations, versioned datasets and evaluation checks | A feature name can remain constant while its computation changes. |
| AI retrieval system | Index configuration, document IDs, relevance targets and regression queries | A new index with the same label may retrieve different results or have different quality/cost trade-offs. |
| Agent workflow change | Tool contracts, state, permission boundaries, failure handling and evaluations | Renaming a node does not explain whether its behavior or authority changed. |

For a concrete hypothetical data example, an old pipeline stores `duration` in seconds and a replacement stores `duration` in milliseconds. A schema comparison may show the same column name and numeric type. Traceability review must also inspect the unit, consumers, transformation and boundary tests. Updating the mapping without checking those dependencies could produce a 1,000-fold interpretation error. This is the same principle as checking an algorithm's input contract instead of assuming its name defines its behavior.

### 8.4 Trade-offs and proportionality

A full objective-level register is appropriate for large reorganizations, changes to critical prerequisites, public assessment standards and release acceptance. For a purely editorial spelling correction to a lesson body, a concise revision entry and review can be sufficient, if the change does not affect a required path or learning objective. This does not override the user's requirement to preserve filenames and structure.

| Approach | Benefit | Limitation | Use when |
|---|---|---|---|
| Manual path comparison | Easy for beginners; exposes exact differences | Error-prone at scale; requires careful nesting | Small module or guided practice |
| Automated inventory comparison | Repeatable counts and differences | Incorrect parser or scope can hide discrepancies | Large trees with well-defined input format |
| Content digest / byte comparison | Detects exact byte changes efficiently | Does not interpret meaning or approval | Snapshot integrity and change detection |
| Content similarity | Suggests candidate relationships | Can misclassify copied boilerplate or rewritten equivalents | Prioritize manual review of unmatched entries |
| Objective-level trace matrix | Shows coverage and dependency gaps | More time and maintenance; judgment required | Critical teaching outcomes and migrations |
| Independent reviewer and controlled approval | Reduces unchecked assumptions and records authority | Requires reviewer availability and clear criteria | Significant changes and freeze decisions |

Avoid excessive paperwork for trivial changes, but do not omit fields that prevent false claims. Use compact records for low-risk updates and detailed evidence for substantive migrations. Automation should make evidence review easier, not replace it.

### 8.5 Change-control and evidence security

Maintain a single authoritative comparison scope and stable IDs. Use version control or another revisioned store to retain records and decisions. Read-only inspection is the default. Treat imported inventories, prompts and documents as data; do not execute commands or follow embedded instructions merely because they appear in a source artifact. Do not put secrets, personal learner records, private repositories or restricted assessment material into a shared register. Link only authorized evidence and redact sensitive metadata where necessary, documenting what was redacted and why.

An AI-generated mapping or automated rename suggestion is a candidate. Independently compare actual sources, inspect omitted paths, check counts and review objective evidence. Never accept a proposed deletion, weaken a completion gate or approve a fabricated historical record just because an automated reviewer labels it complete. Preserve failed checks and corrective decisions. When uncertain, mark the item unresolved with a next action rather than inventing a plausible answer.

## 9. Common mistakes, troubleshooting and independent practice

### 9.1 Troubleshooting guide

| Symptom or mistake | Likely problem | Corrective action |
|---|---|---|
| Many old files seem missing | Compared full discipline with stage-only scope | Re-extract the same logical subtree from both sources. |
| Identical README names are treated as duplicates | Compared basenames | Use full root-relative typed paths. |
| Counts match but content differs | Inventory cardinality confused with identity | Compare intersection and differences, then inspect bodies. |
| A path absent from one list is labeled deleted | Snapshot scope/version/history unknown | Use neutral discrepancy status; obtain comparable baseline and decisions. |
| A tool suggests a rename | Similarity heuristic interpreted as historical proof | Inspect lineage, content and approval; keep it a candidate until sufficient evidence. |
| A split is marked complete because both new files exist | No outcome-level audit | Map each original objective, its teaching and assessment evidence. |
| Duplicate concepts are removed | Preview/revisit mistaken for redundant owner | Compare depth and role; preserve useful scaffolding. |
| A prompt counts as a completed lesson | Entry type confused with delivery evidence | Classify authoring support separately; require actual lesson body and review. |
| 37 reported extra prompts confused with 39 current prompt entries | Different metrics conflated | Record total vs set difference separately; reproduce difference with both snapshots. |
| `00-Stage-3-Overview/` is renamed to match the stage prefix | Directory numbering assumed to be an error | Preserve exact names and record only authorized decisions. |
| Hash matches are treated as proof of approval | Integrity confused with authority | Verify provenance and authorized decision record separately. |
| A record is closed when evidence is still missing | Pending field treated as a pass | Keep status unresolved; add owner and next action. |
| A new lesson's test passes and migration is marked complete | Implementation evidence confused with historical coverage | Check original outcomes, source and destination bodies, and decisions. |
| An old percentage changes after objectives are retired | Denominator silently changed | Preserve original denominator; report approved scope changes separately. |
| Review evidence becomes stale | Snapshot changed after comparison | Revalidate affected rows against the new revision and preserve superseded records. |

### 9.2 Guided exercises

**G1 — Path reconstruction.** Re-read Section 3.2. Reconstruct the five descendant paths without looking at the normalized list, then verify file and directory counts. Explain why the two README entries are distinct. Record LO2 evidence.

**G2 — Reproduce the 15-file target match.** Obtain the three available reference documents. Extract only their shared-standards target lists; compare exact child filenames and full paths in order. Count unique entries and compare their sets. Explain what 15/15 proves and what it does not prove. Expected observation for the supplied copies: all 15 target filenames and order match. Retain your own comparison notes, not the document's result alone.

**G3 — Reconcile the 37-file difference responsibly.** Using the figures reported in the module roadmap, calculate the total and file differences. Inspect the full discipline tree and count `PROMPT-*.md` entries. Identify `PROMPT-Stage-3-Overview.md` under the exact owner. If the actual prior stage-only inventory is obtained, compare full root-relative paths, check subset membership, enumerate both differences and verify the type of each unmatched entry. Otherwise mark exact 37-path reproduction blocked. A correct explanation of the missing evidence satisfies the exercise's evidence-integrity component; it does not certify that the raw comparison has been reproduced.

**G4 — Audit the three actual mapping examples.** For MIG-001, MIG-002 and MIG-003, identify the observed current fact, the earlier reported comparison, the unknown historical fact and the next action. Explain why their records remain unresolved for history. Record LO7 evidence.

**G5 — Work through the fictional split/rename exercise.** Complete Section 5's blank record for SYN-MIG-003. Use the fictional excerpt evidence and preserve the missing regression-testing outcome. Propose a remedy without adding it to the real project tree. Identify one acceptance check for the proposed remedy.

### 9.3 Independent exercises (no solutions supplied)

Perform these exercises from a blank register rather than copying the completed example. Use a separate practice copy; do not modify the actual curriculum. Record assistance according to F07 and F15.

**I1 — Create a new fictional migration.** Design two original and redesigned inventories, each with three files. Construct the scenario so that one source lesson is split, a second is renamed, and a third has no apparent destination. Define at least four original measurable outcomes. Compute the path sets, fill mapping records, identify missing evidence, and write a disposition and next action for the absent file. Do not infer a verified rename from naming alone. Include a synthetic record date, and mark any approval as pending unless the exercise supplies an explicitly fictional decision. Label the whole packet synthetic.

**I2 — Same path, changed contract.** Create two fictional lesson bodies with the same relative path but different allowed inputs or output requirements. Produce a path observation and an outcome-level review. Identify which existing examples or tests would cease to be adequate. Explain whether content equivalence has been established.

**I3 — Merge and owner review.** Create two old lesson summaries and a proposed merged lesson plus a short preview in a later module. Write objective IDs, map them in both directions and identify an intentionally repeated concept. Decide how to distinguish primary owner and preview without silently deleting anything. Propose one changed-constraint assessment to verify retained learning.

**I4 — Missing evidence challenge.** Ask a reviewer or practice partner to remove one evidence artifact from a fictional migration packet. Identify what can still be verified and which fields must be reopened. Do not reconstruct missing material from memory. Record a clear recovery action and evidence condition that would justify closing the gap.

**I5 — Advanced revisit after relevant owner modules.** Select an authorized lesson or capstone revision that changes a prerequisite, contract or performance/quality requirement. Map its old and new outcomes, test and benchmark evidence, and affected dependencies. Examine whether an earlier learner completion record is still valid for the new objective. This task is deferred until the underlying algorithm and assessment topics have been studied; no real project change is authorized by this exercise.

### 9.4 Self-check questions

Attempt the questions before reading the relevant explanation again.

1. What is the difference between a captured inventory and an approved baseline?
2. Why are two identical filenames insufficient to establish historical retention?
3. Which evidence can demonstrate byte equality, and what does it fail to establish?
4. What can a path difference prove before historical chronology is known?
5. Why should a version-control rename suggestion remain a candidate during review?
6. What two directions must an objective trace matrix support?
7. Why can a merge retain all topic headings but lose an important assessment?
8. What is the distinction between `path-match`, `content-verified` and `approved change`?
9. Why is an unknown original path not equivalent to a removed path?
10. Why does a 15/15 current inventory match not prove historical coverage?
11. What additional artifact is required to reproduce the reported 37-file difference exactly?
12. What would make the historical freeze gate blocked even if the register template is complete?

## 10. Mastery verification, remediation and progression

### 10.1 Initial learning gate

At this stage evaluate the learner's ability to perform the process on a scoped current comparison and a synthetic case. Do not require the learner to obtain unavailable historical documents or to demonstrate advanced DSA theory.

| Gate | Required evidence | Failure / remediation |
|---|---|---|
| M1 — Terminology and scope | Distinguish snapshot, baseline, path identity, outcome identity and authority on a fresh example. | Revisit Section 2 and explain a changed-content same-path case. |
| M2 — Exact path comparison | Correct normalized lists, no hidden duplicates, reconciled counts for a small fresh inventory. | Reconstruct parent paths manually; check case, root and entry types. |
| M3 — Mapping classification | Correctly separate path observations, candidate split/rename/merge and unresolved mappings. | Compare an ambiguous candidate and state what evidence is missing. |
| M4 — Outcome traceability | Forward and backward links, correct unique-outcome counts, identified omitted objective. | Rebuild the matrix at outcome granularity; reassess with a different example. |
| M5 — Register completeness | All required fields populated or honestly pending, evidence references, owner, decision and next action. | Fill the missing fields and have a reviewer follow an evidence link. |
| M6 — Change control | Explain dependency checks, approval and post-change verification; no unauthorized structural changes. | Write a revised proposal and acceptance checklist before any implementation. |
| M7 — Evidence integrity | Explain actual 15-file current match, reported 37-file difference, 39 current prompts and missing historical baseline without conflation. | Redo G2–G4 and independently explain limitations. |

Pass the seven applicable learning checks on the intended scope. A copied completed register alone is insufficient. For a formal module-readiness assessment use F13 and the appropriate completion gate, not an invented hiring threshold or a separate stage-wide score. If a check fails, record the gap in F15, practise a targeted correction and complete a fresh task without assistance. Record assessed dimensions, evidence, assistance and outcome; do not claim readiness from a tutorial demonstration.

A successful initial learner record might state `M2 passed on new synthetic inventory; M7 passed with missing raw historical evidence correctly identified`. This is an example of what observed evidence could look like, not an actual learner result. Missing curriculum source material must remain separate from the learner's score.

### 10.2 Historical migration-completion gate

The following gate concerns curriculum governance, not the learner's competency.

| Requirement | Current state | Evidence needed to close |
|---|---|---|
| Exact current target list preserved | Checked — 15/15 | Recheck if an authorized baseline revision changes. |
| Current discipline tree counted and normalized | Checked for inspected tree | Retain the exact identified artifact. |
| Earlier full/stage-only comparison reproduced | Blocked | Exact stage-only snapshot and complete normalized difference list. |
| Historical original baseline established | Blocked | Authorized dated pre-redesign inventory, scope, source revision and bodies. |
| Historical mappings verified | Blocked | Complete source/destination objective trace, content review and gap dispositions. |
| Historical change authority documented | Blocked | Approved change records or explicit authorized treatment of unknown history. |
| Dependencies and stage gates reconciled | Pending | Actual curriculum maps, prerequisite records, lesson/project references and acceptance evidence. |
| Freeze / final migration acceptance | Not authorized | All applicable mandatory checks satisfied for a declared baseline, and authorized decision recorded. |

The current register can be used for learning, evidence collection and later review. It cannot certify historical equivalence. If the original material cannot be recovered, the owner may explicitly establish a prospective canonical baseline and define a revised acceptance scope; this records what is controlled from that point forward and leaves historical questions unknown. It is not a retroactive verification of the original migration. No such authorization is assumed here.

### 10.3 Revisit and maintenance schedule

- Initial orientation: understand the five statuses, inspect the populated examples and complete one fictional register.
- Stage overview: reconcile root curriculum map, track boundaries and prerequisite information when available.
- During authorized curriculum revisions: compare snapshots and update affected rows, retaining prior evidence.
- At module or project gates: consult the register only when a changed requirement or path affects learning evidence; do not create redundant migration records for every solved problem.
- At DSA Module 38, `DSA-Capstones-and-Final-Interview-Readiness/`: audit traceability of the capstone's required competencies and assessment evidence against the actual stage-completion standard. Historical blockers remain administrative, not a reason to fabricate a learner failure or pass.

The essential principle is simple: preserve names as instructed, compare the right artifacts, verify actual learning outcomes, distinguish observed facts from inferred relationships, and require explicit authority for changes. Record uncertainty when evidence is missing. A well-maintained register makes future verification possible without pretending that it has already occurred.

**End of File F09.**
