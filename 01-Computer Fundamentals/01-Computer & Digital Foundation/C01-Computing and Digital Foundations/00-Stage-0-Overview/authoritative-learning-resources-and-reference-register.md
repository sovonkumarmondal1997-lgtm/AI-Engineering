# Authoritative Learning Resources and Reference Register

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `00-Stage-0-Overview/`  
**File:** `authoritative-learning-resources-and-reference-register.md`  
**Version:** 1.0 · 2026-11-29  
**Learning depth:** Independent source identification, version awareness and evidence recording

## 1. Purpose, prerequisites and learning objectives

Engineering decisions depend on reliable information. A command copied from a tutorial may behave differently on your computer; a storage specification may use a different unit from the operating system; a diagram may explain a mechanism without proving that your machine actually behaves that way. A reference register connects a specific claim to the material that supports it, the conditions under which it applies, and any verification still required.

This document has two purposes: a curated reference catalog for Stage 0 and a reusable working register in which you record your own learning evidence. The catalog is a starting point, not a substitute for reading the relevant section or performing safe local checks. You are not required to finish the books and courses listed here during the overview.

### 1.1 Prerequisites

- Read [README.md](README.md) and [stage-prerequisites-and-learning-objectives.md](stage-prerequisites-and-learning-objectives.md).
- Be able to open a webpage, identify its publisher, and save a short note. Approved offline copies or accessible versions are acceptable when internet access or accessibility is a constraint; record the edition and retrieval limitations.
- Use [engineering-glossary-and-architecture-diagram-index.md](engineering-glossary-and-architecture-diagram-index.md) for unfamiliar terminology.
- Follow [safe-lab-environment-and-tooling-guide.md](safe-lab-environment-and-tooling-guide.md) before any local check. A research question is never permission to install software, change security settings or use elevated privileges.

No programming, paid subscription, research degree or formal standards-compliance expertise is assumed.

### 1.2 Learning objectives

By completing this file, you should independently be able to:

1. Formulate a narrow, testable technical question before searching.
2. Identify the publisher, title, relevant section and applicable version of a source.
3. Select a reference appropriate to a definition, conceptual mechanism, command behavior or measured result.
4. Record a URL, version or publication date when available, access date, supporting evidence, limitations and verification status.
5. Cross-check an important claim with another genuinely independent source or a reproducible local observation.
6. Distinguish expected behavior from observed behavior, and recognize when a claim remains unverified.
7. Maintain at least four traceable records covering three authoritative publishers, with at least one completed cross-check.

Formal literature reviews, systematic research protocols and standards-conformance audits belong to later study. The current objective is practical technical literacy.

## 2. Fundamentals of trustworthy technical information

### 2.1 Essential terminology

| Term | Meaning | Example |
|---|---|---|
| Claim | A statement that can be assessed for correctness | One kibibyte equals 1,024 bytes. |
| Source | Material from which information is obtained | A standards body's units reference. |
| Publisher | Organization or person responsible for releasing the material | NIST or a university course team. |
| Reference | A precise pointer enabling another reader to locate the material | Page title, section, URL and edition. |
| Evidence | Inspectable support for a particular claim | A definition, calculation or recorded command output. |
| Version | An identifiable revision of software or documentation | A particular PowerShell release or textbook edition. |
| Observation | What was actually seen or measured under stated conditions | A listing displayed a particular test file. |
| Interpretation | An explanation of what an observation means | The file was visible to that command in that directory. |
| Assumption | A condition accepted for the current reasoning, not necessarily established | The test folder contains only disposable files. |
| Limitation | A boundary on what can be concluded | A Linux result does not establish macOS behavior. |
| Provenance | The record of where information came from and how it was obtained | Source URL, section, access date and evidence record. |

A URL alone is not a complete reference. It may lead to a long manual, a changed edition or an unrelated page. Record the exact claim and the part that supports it.

### 2.2 Select authority according to the question

There is no universal ranking that makes one publisher correct about every subject. Use the authority responsible for the specific kind of information you need.

| Question type | Preferred evidence | Boundary |
|---|---|---|
| What belongs in the curriculum? | Uploaded roadmap and project-tree index | A filename indicates intended coverage, not implemented content. |
| What does a measurement prefix mean? | Relevant standards or authoritative measurement reference | A device interface may display ambiguous labels. |
| What does a command or parameter do? | Official documentation for the installed implementation and local help | Documentation is expected behavior; the local result still needs checking. |
| How do processes or memory work conceptually? | Established systems textbook or university teaching material | Introductory abstractions omit implementation detail. |
| Does my system behave this way? | Safe reproducible observation plus applicable documentation | One observation is scoped to the tested environment. |
| Is a security action appropriate? | Official security guidance, applicable organizational policy and authorization | General guidance cannot grant permission to change a device. |
| Is a system faster or cheaper? | Comparable measurements with explicit units and conditions | A vendor claim or isolated result does not establish universal performance. |

Prefer primary material: an official tool manual for its own interface, a standard for its definition, and original research for a specific research claim. A credible secondary explanation may help understanding, but it does not automatically replace primary evidence. Search engines and AI assistants help locate and explain material; neither is the primary evidence for a technical claim merely because it provides a confident answer.

### 2.3 Evaluate a source before using it

Ask five questions:

- **Authority:** Who wrote or published it, and are they responsible for this subject?
- **Relevance:** Does the section actually address my precise question?
- **Applicability:** Does it describe my operating system, software release and conditions?
- **Evidence:** Does it define, demonstrate, measure or merely assert the claim?
- **Traceability:** Can another learner recover the relevant section and reproduce the check where appropriate?

An old reference can remain useful for a stable definition; a recent reference can be wrong or inapplicable. Do not reject a source only because of age, and do not prefer a newer version merely because it is newer.

## 3. Authoritative source catalog — R1–R11

The identifiers below preserve the source families of the supplied overview roadmap. They are stable labels for this curriculum, not globally recognized citation identifiers. Supplemental links clarify or corroborate the same claims; they do not replace the original identifiers. Verification notes describe this document's research on **2026-11-29**, not your own access or lab results.

### 3.1 Core catalog

| ID | Publisher and primary reference | Use now | Later use / boundary | Research status |
|---|---|---|---|---|
| R1 | Harvard University — [CS50x Lecture 0](https://cs50.harvard.edu/x/notes/0/) | Computation, input/output, representation and abstraction | Module 02 representation; defer programming assignments | Opened; 2026 lecture notes inspected |
| R2 | OpenStax — [Prealgebra 2e, introduction](https://openstax.org/books/prealgebra-2e/pages/1-introduction) | Arithmetic refresher and remediation | Deeper mathematics in `05-Machine Learning Foundation/` | Opened introduction and percent summary; other sections identified below |
| R3 | NIST — [Binary prefixes](https://pml.nist.gov/cuu/Units/binary.html) | Bits, bytes, decimal and binary multiples | Module 02 data representation and later capacity calculations | Opened relevant table; KiB glossary also retrieved |
| R4 | GNU Project — [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html) | Relevant GNU file operations only | Modules 10–11 and Linux stage; not a macOS manual | Partial: direct manual and `ls` fetch timed out; official indexed entries retrieved |
| R5 | Microsoft Learn — [PowerShell Management module](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/) | Windows PowerShell file and location commands | Modules 10–11; match the installed version | Opened management index and `Get-ChildItem` page for 7.6; other official entries indexed |
| R6 | Microsoft Learn — [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install) | Awareness of conditional Windows/Linux environment options | Setup only when required, authorized and appropriately scoped | Opened installation and development-environment pages |
| R7 | Apple Support — [Get started with Terminal on Mac](https://support.apple.com/guide/terminal/get-started-pht23b129fed/2.15/mac/26) | macOS Terminal orientation and local manual pages | Module 11 and platform-specific workflows | Partial: official indexed guide retrieved; direct alternate URL requests rate-limited |
| R8 | Remzi and Andrea Arpaci-Dusseau, University of Wisconsin–Madison — [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) | Introductory awareness of operating-system responsibilities | Modules 08–10, 15 and later systems study | Opened author-maintained index, version 1.10; individual chapters not audited |
| R9 | MIT Missing Semester — [Course Overview + Introduction to the Shell (2026)](https://missing.csail.mit.edu/2026/course-shell/) | Shell mental model and basic file workflows | Module 11 and Linux stage; defer scripting and advanced tooling | Opened 2026 course material |
| R10 | Python documentation — [Virtual Environments and Packages](https://docs.python.org/3/tutorial/venv.html) | Awareness of dependency isolation and reproducibility | Module 18 owns implementation; no installation now | Opened tutorial; rolling `/3/` link, match installed release later |
| R11 | CISA — [Secure Our World](https://www.cisa.gov/SecureOurWorld) | Security awareness: passwords, MFA, phishing and updates | Module 14; no unauthorized administrative changes | Partial landing-page access; verified related guidance in opened agency bulletin and indexed agency material |

The core catalog contains eleven source families, not eleven mandatory courses. A partial-access label is not a judgment that the publisher is unreliable. It means that direct inspection of the specified material could not be completed in this research session.

### 3.2 Reading directions and supplemental references

**R1 — Harvard CS50x, 2026.** Start with the problem-solving and binary-representation parts of Lecture 0. The companion [Week 0 page](https://cs50.harvard.edu/x/weeks/0/) provides the course context. For this overview, explain how inputs and outputs relate to computation, and how bits represent information. Do not begin the Scratch or programming assignments as a prerequisite for Stage 0. The lecture is an introductory teaching model, not a complete specification of processors or character encodings.

**R2 — OpenStax Prealgebra 2e.** Read only the sections needed to correct arithmetic gaps. Use the [preface](https://openstax.org/books/prealgebra-2e/pages/preface), [Chapter 1 summary](https://openstax.org/books/prealgebra-2e/pages/1-key-concepts), [Chapter 2 summary](https://openstax.org/books/prealgebra-2e/pages/2-key-concepts), [fractions summary](https://openstax.org/books/prealgebra-2e/pages/4-key-concepts), [decimals summary](https://openstax.org/books/prealgebra-2e/pages/5-key-concepts) and [percent summary](https://openstax.org/books/prealgebra-2e/pages/6-key-concepts). The chapter 1 introduction and percent summary were opened; other listed summaries and the preface were located through indexed results. Use the textbook navigation to locate ratios and rates. Apply the concepts to the original exercises in [beginner-diagnostic-and-basic-arithmetic-refresher.md](beginner-diagnostic-and-basic-arithmetic-refresher.md), not a copied textbook answer sheet.

**R3 — NIST measurement references.** Read the binary prefix table and examples. The [NIST KiB glossary](https://csrc.nist.gov/glossary/term/kib) supplies another reference from the same publisher. A separate organization, the International Bureau of Weights and Measures (BIPM), defines decimal multipliers in its [SI prefixes table](https://www.bipm.org/en/measurement-units/si-prefixes), which was opened for this register. These sources help distinguish `kB` from `KiB`; BIPM's decimal prefix table is not itself the definition of the binary prefix `Ki`.

**R4 — GNU Coreutils.** The [manual formats index](https://www.gnu.org/software/coreutils/manual/) and individual entries for [`ls`](https://www.gnu.org/software/coreutils/manual/html_node/ls-invocation.html), [`mkdir`](https://www.gnu.org/software/coreutils/manual/html_node/mkdir-invocation.html), and [`cat`](https://www.gnu.org/software/coreutils/manual/html_node/cat-invocation.html) were identified through official indexed results. The indexed entries identify version 9.11; your installation may differ. The direct manual and `ls` endpoint timed out. Use local `man ls` if installed or `ls --help` when you have confirmed the GNU implementation. Do not infer BSD/macOS utility flags from GNU documentation.

**R5 — Microsoft Learn, PowerShell.** Use the [Management module index](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/) to navigate to the cmdlet you need. For directory listing, the [Get-ChildItem reference (7.6)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem?view=powershell-7.6) was opened. The [alias guide](https://learn.microsoft.com/en-us/powershell/scripting/learn/shell/using-aliases) and [FileSystem provider guide (7.5)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_filesystem_provider?view=powershell-7.5) were identified through indexed official results. Check `$PSVersionTable.PSVersion` and select the applicable help version, including Windows PowerShell 5.1 if that is your environment. An alias does not guarantee equivalent options to a native executable.

**R6 — Microsoft WSL.** The installation guide and [WSL development environment](https://learn.microsoft.com/en-us/windows/wsl/setup/environment) describe a conditional path for using Linux tools on Windows. Both pages were opened. Their installation procedures may change host features and require privileges, so do not run them as part of this overview. If WSL already exists and is authorized, identify which shell and filesystem context you are using. Do not treat WSL availability as a Stage 0 entry requirement.

**R7 — Apple Terminal.** The [Terminal User Guide](https://support.apple.com/guide/terminal/welcome-trml2df0220c/mac) and the roadmap's Get started page were located through Apple results. Direct alternate guide requests encountered rate limits. Use your own macOS guide version and local `man` pages for command details. If a guide describes a different macOS release, record the difference instead of assuming it applies. No native macOS command execution is claimed by this register.

**R8 — Operating Systems: Three Easy Pieces.** The author-maintained index identifies the principal areas of virtualization, concurrency and persistence. At the overview level, use it to understand why operating-system mechanisms exist. During later modules, select the relevant chapters on processes, memory or filesystems. Individual PDF chapters were not reviewed for this file; their details require reading when used. The entire textbook is not current required reading.

**R9 — Missing Semester, 2026.** Read the beginning of the shell lecture to understand why engineers use text-based tools and how shell operations relate to files. Treat the course's advanced examples as future learning. Match commands to your shell and use the approved exercises in [windows-linux-macos-command-equivalence-guide.md](windows-linux-macos-command-equivalence-guide.md) rather than executing arbitrary copied commands.

**R10 — Python documentation.** The tutorial introduces environments with separate package requirements. Understand the motivation only; Python installation and environment creation belong to module 18. The link uses the rolling Python 3 documentation path. Record the exact version shown when you read it, and choose the documentation for your actual interpreter later. A Python virtual environment is not a security sandbox.

**R11 — CISA Secure Our World.** The original landing page could not be accessed directly in this session. The agency's [July 2024 Community Bulletin](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/39b8fce) was opened as related primary material; the agency's [Four easy ways to stay safe online tip sheet](https://www.cisa.gov/sites/default/files/2024-09/Secure-Our-World-4-Easy-Ways-Stay-Safe-Online-Tip-Sheet.pdf) was found in indexed results (the PDF itself was not inspected). These support general security awareness: use strong passwords, enable multifactor authentication (MFA), recognize phishing and keep software updated through approved channels. They are not a license to change organizational settings. The older bulletin supports those general practices, not a claim about current CISA policies or the latest advisories.

### 3.3 What to read during this module

| Learning task | Core source | Conditional or deferred source |
|---|---|---|
| Basic computer mental model and representation | R1 | R8 for conceptual context; chapters later |
| Arithmetic and units | R2, R3 | BIPM decimal prefix table for cross-checking |
| Shell and safe file operations | R9 and applicable R4, R5 or R7 | Other OS references for comparison, not mandatory installation |
| Safe workspace and security boundaries | R11 and platform-specific help | R6 only if relevant; formal security in module 14 |
| Future Python workspace | Awareness of R10 | Implementation in module 18 |

## 4. A repeatable source-verification workflow

```text
Precise question
       |
       v
Choose appropriate publisher and document
       |
       v
Read the relevant section and identify its version
       |
       v
Write the claim, conditions and supporting evidence
       |
       v
Cross-check important claims where practical
       |
       v
Record limitations and verification status
       |
       v
Revisit when the version, environment or question changes
```

### Step 1 — Identify the question

Replace a broad query with a single claim that can be evaluated. Instead of “learn memory,” ask “what is the difference between one kilobyte and one kibibyte?” Instead of “learn Linux,” ask “does the default directory-listing command include entries whose names begin with a dot?” For a local observation, specify the operating system and command implementation.

### Step 2 — Find the appropriate source

Start with the catalog and publisher's navigation. Verify that the domain, author and title correspond to the resource you intend to use. Search result snippets can establish a lead but should not be your only evidence when the full relevant section is accessible. A trusted-looking logo is not proof of publisher identity.

### Step 3 — Read, paraphrase and record

Read enough surrounding material to understand the claim's conditions. Write a short paraphrase, not an entire copied page. Record the precise title, section, URL, edition/release or publication date if provided, and the date you actually accessed it. If no date is stated, write `not stated`; do not invent one. Distinguish a rolling documentation link from a fixed edition. Record any access barrier.

### Step 4 — Cross-check

For a stable definition, compare a second independent source where possible. For a command, a safe local test against documented behavior is often more valuable than another tutorial. Two search results quoting the same manual are not independent. Two NIST pages may corroborate each other but are still from one publisher. A local check verifies only the tested environment and inputs.

### Step 5 — Handle disagreements

If two sources appear to disagree, compare the definition, units, release, platform, configuration, scope and date. Determine whether they answer the same question. If the conflict remains, record both and leave the claim unresolved rather than choosing whichever answer is convenient. Do not execute an unsafe operation to resolve a documentation disagreement.

### Step 6 — Update the record

Assign a status appropriate to the evidence. Record a future revisit when a version changes, an owner module begins, a previously unavailable source becomes accessible, or an experiment contradicts expectations.

| Status | Meaning |
|---|---|
| Pending | A source or question has been identified but not sufficiently examined. |
| Partial access | Only part of the needed source was available; limitations are explicit. |
| Verified reference | Relevant source content has been read and supports the scoped claim. |
| Pending local check | Applicable behavior is documented; the learner has not tested it. |
| Locally verified | A safe actual observation supports the scoped claim, with environment and evidence recorded. |
| Cross-checked | A completed independent reference comparison or local reproduction supports the claim; identify which. |
| Unresolved / superseded | Evidence conflicts, or the claim/version has been replaced; retain the explanation and replacement. |

These labels are a learning convention, not an external certification standard. A claim may be reference-verified while its local test remains pending. Use combined labels or separate fields where helpful.

## 5. Starter register and guided practice

The following records are teaching examples, not evidence that you have completed your own reading. The research access date is the authoring date. Add your own date only after accessing the source yourself.

| Claim / question | Publisher and section | URL / version / date | Evidence and limitation | Status |
|---|---|---|---|---|
| How many bytes are in 1 KiB? | NIST, binary prefixes | R3 — [binary prefix table](https://pml.nist.gov/cuu/Units/binary.html); research access 2026-11-29 | 1,024 B; different from decimal kB. Applies to the defined unit, not an ambiguous UI label. | Verified reference |
| What does my directory-listing command show? | GNU or Microsoft; applicable local help | R4 or R5; record installed shell and version | Compare against a known test folder; default hidden-entry treatment depends on implementation. | Pending local check |

### 5.1 Worked cross-check — decimal and binary units

Question: Is 2 KiB the same as 2 kB?

NIST's binary-prefix table establishes `Ki = 2^10` and its byte example establishes the data-unit convention. BIPM's separate decimal-prefix table establishes `k = 10^3`. Therefore:

```text
2 KiB = 2 × 1,024 B = 2,048 B
2 kB  = 2 × 1,000 B = 2,000 B
Difference = 48 B
```

This is a cross-check of complementary definitions from different publishers and a reproducible arithmetic calculation. The NIST glossary further corroborates the binary definition but is not an independent publisher. None of these sources proves how a particular file manager labels file size. To evaluate a file manager, record the actual displayed unit and compare it with a trustworthy byte count when you reach the relevant filesystem exercise.

### 5.2 Worked conceptual record — binary representation

| Field | Example entry |
|---|---|
| Claim | The unsigned binary pattern `101` represents decimal 5. |
| Publisher and section | Harvard CS50x Lecture 0, Computer Science and Problem Solving |
| Reference | [R1 lecture notes](https://cs50.harvard.edu/x/notes/0/), 2026 edition |
| Research access date | 2026-11-29 |
| Evidence | Positional weights are 4, 2 and 1; the pattern represents 1×4 + 0×2 + 1×1. |
| Limitation | This example assumes an unsigned integer interpretation; the same pattern could mean something else under another encoding. |
| Status | Verified reference; calculation shown. |

### 5.3 Guided local cross-check — directory listing

Before attempting this exercise, complete the safety guide. Use an already established, authorized, non-elevated practice folder with a disposable `note.txt`. Confirm the path visually first. If the folder is missing or not authorized, stop and use supplied examples only; label them simulated.

Choose only your actual platform. Run each read-only command separately, without copying any prompt symbols.

| Purpose | Windows PowerShell | GNU/Linux Bash | macOS zsh |
|---|---|---|---|
| Confirm location | `Get-Location` | `pwd` | `pwd` |
| List ordinary entries | `Get-ChildItem` | `ls` | `ls` |
| Include hidden entries | `Get-ChildItem -Force` | `ls -a` | `ls -a` |
| Consult local help | `Get-Help Get-ChildItem` | `man ls` or confirmed GNU `ls --help` | `man ls` |

`-Force` here is limited to a listing operation, not a recommendation for changes or overwrites. Manual viewers may not be installed; use official documentation if unavailable. Use `q` to exit a typical manual pager. Do not create hidden files solely to force a demonstration; if no suitable hidden entry exists, record that limitation. On Unix-like shells, `ls -a` can include the directory references `.` and `..`; these are not proof that hidden user-created files exist.

Before running the listing, write your prediction. Then record the actual output, OS/shell and relevant tool version if available, and whether it supports the documented behavior. If you only see the normal note in both listings, that does not refute documentation about hidden entries; the test may lack an appropriate hidden file. Use the dedicated command-equivalence guide for further practice rather than altering the environment unnecessarily.

```text
Claim:
Platform / shell / tool version:
Applicable source and section:
Expected result:
Actual result (leave blank until run):
Comparison:
Limitation:
Evidence location (redact private paths):
Verification status:
```

This is a reproducibility check, not a requirement to test all three operating systems. Do not report the sample expectation as a completed experiment.

## 6. Your working reference register

Maintain the following table in this file or in your private learning copy. Do not add mandatory files or folders to the original project tree. Use a separate row for each precise claim. Add rows as needed; the blank entries are intentionally not completed.

| Record ID / claim or question | Publisher and exact section | URL / edition or version / publication date | Your access date | Supporting evidence and limitations | Status / cross-check |
|---|---|---|---|---|---|
| REF-001: | | | | | |
| REF-002: | | | | | |
| REF-003: | | | | | |
| REF-004: | | | | | |

For a more involved claim, extend the entry with this reusable template:

```markdown
### REF-___ — [precise question or claim]
- Module / competency owner:
- Publisher and author (if stated):
- Document title and relevant section:
- URL or offline edition / page:
- Version, release or publication date (if available):
- My access date:
- Claim in my own words:
- Supporting reference evidence:
- Environment and applicable conditions:
- Expected result (if applicable):
- Actual observation or calculation (if completed):
- Independent source or reproduction:
- Agreement, disagreement or open question:
- Limitations and evidence location:
- Status:
- Revisit trigger:
```

When an entry changes, retain the old conclusion with a superseded label and the reason for the correction. Do not silently erase contradictory evidence. The frozen instructional content is a template; your learning copy is deliberately a living record.

## 7. Independent practice and knowledge assessment

### 7.1 Independent source-record assignment

Complete at least four records across at least three authoritative publishers. Your records must include binary representation, shell commands and your OS-specific safety/setup instructions. A fourth record may address units or another relevant overview claim. Complete one independent source comparison or safe local reproduction.

| Suggested record | Starting reference | Required work |
|---|---|---|
| Binary representation | R1 | Explain a new unsigned binary pattern in your own words. |
| Shell command behavior | R4, R5 or R7 | Read applicable help and record a scoped claim about listing or reading files. |
| OS-specific safety/setup | Applicable official OS guide and local authorization conditions; R11 for general security awareness | Identify a relevant safe practice and distinguish documentation from your actual permissions. |
| Measurement units | R3 and BIPM | Verify decimal and binary prefixes and solve a new example. |

For your OS-specific record, choose a precise vendor-documented behavior or procedure (for example identifying your shell or recognizing installation prerequisites), and separately state that local device authorization is required. If you cannot open a relevant section, record the partial access and seek an accessible official alternative before asserting that a specific procedure has been verified. Do not count an unsupported claim as complete.

### 7.2 Self-check questions

1. What is the difference between a claim and a source?
2. Why is a search result snippet insufficient for a significant claim when the complete relevant source is available?
3. Why are two links from the same publisher not necessarily independent evidence?
4. Which reference family would you consult to distinguish kB and KiB?
5. Why should you check the installed PowerShell or utility version before using documentation?
6. A GNU example uses a flag that your macOS utility rejects. What should you check first?
7. An official installation guide requires administrator privileges. Does the guide give you permission to run its commands on a managed device?
8. What is the difference between expected and observed output?
9. A documentation link is rate-limited. How do you record it?
10. When should a reference record be revisited?

### 7.3 Answer guidance

1. A claim is the statement to evaluate; the source is where supporting information is obtained.
2. A snippet may omit conditions, examples, exceptions or edition context.
3. They may repeat the same underlying information. Record the relationship and avoid double-counting corroboration.
4. R3 (NIST) for binary and decimal data-unit conventions; BIPM independently confirms decimal prefix multipliers.
5. Available parameters and behaviors can vary by implementation and release.
6. Confirm the local implementation and use the macOS manual; do not assume GNU options are portable.
7. No. Follow device ownership, organizational policy and authorization; do not install during this overview.
8. Expected output is a prediction; observed output is an actual recorded result in a stated environment.
9. Mark partial access, record the failed retrieval, and use a suitable authoritative alternative if available. Do not claim to have read the inaccessible page.
10. When versions, environment, assumptions or source availability change, when a contradiction appears, or when the owner module requires greater depth.

## 8. Common mistakes and engineering relevance

| Mistake | Why it matters | Corrective action |
|---|---|---|
| Trusting the first search result | Ranking does not establish authority or accuracy. | Identify the responsible publisher and relevant section. |
| Treating an AI explanation as primary evidence | The explanation can omit context or be wrong. | Follow it to an applicable authoritative source. |
| Omitting versions | A later manual may describe a feature not available locally. | Record the installed implementation and matching documentation. |
| Copying a tutorial across platforms | Similar command names may differ in syntax and behavior. | Check platform-specific documentation and safe local help. |
| Treating marketing claims as measurements | The workload, baseline and conditions may differ. | Require comparable evidence before claiming performance. |
| Counting repeated sources as independent | Multiple copies can share one origin. | Identify independent authority or reproduce safely. |
| Reporting a predicted result as observed | It creates false evidence. | Leave the actual-result field blank until executed. |
| Ignoring access failures | It hides uncertainty. | Mark partial access and seek another authoritative reference. |
| Reading entire advanced manuals immediately | It distracts from the current learning gate. | Record a revisit trigger and return to the current objective. |

In later engineering work, a source register becomes the foundation for reproducible decisions: interpreting storage units in a data pipeline, selecting a compatible dependency for a Python project, verifying a deployment command in DevOps, or documenting limits of an AI infrastructure benchmark. Good provenance also helps another engineer review a decision without relying on memory. It does not replace implementation, testing or operational acceptance.

## 9. Completion checklist and ongoing maintenance

The original completion gate is unchanged: **at least four records, three authoritative publishers represented, one completed cross-check, and no untraceable claims in the completed records.** Read and record the evidence yourself; the prefilled teaching examples are not proof of your own completion.

- [ ] I have written at least four complete, traceable claim records.
- [ ] My records cover at least three authoritative publishers.
- [ ] I included binary representation, shell commands and OS-specific safety/setup.
- [ ] I have completed and documented at least one independent source comparison or safe local reproduction.
- [ ] Each completed record identifies its relevant section, URL or offline locator, applicable version/date if available, and my actual access date.
- [ ] I distinguished actual observations from assumptions and expected results.
- [ ] Partial-access, unresolved and version-dependent issues are explicitly recorded; I have not presented unsupported claims as verified.
- [ ] I followed all safety and privacy requirements during any local observation.

If a requirement fails, correct the affected entry, consult the appropriate source or repeat a safe check with fresh inputs. Do not count a pending record toward the completed minimum if it lacks evidence. If local testing is blocked, an independent reference comparison can satisfy the cross-check requirement, but it cannot establish local execution. Other overview practical gates still apply.

Use the 0/1/2 competency rubric from the overview: 0 = cannot explain or perform; 1 = guided performance only; 2 = independent performance with explanation and evidence. Safety remains a separate mandatory pass/fail condition. Record your actual outcome in the progress tracker when it becomes available. This file's completion is not the entire overview exit gate.

## 10. Next learning action

After completing this file's evidence requirements, proceed in the prescribed overview sequence to `lesson-template-and-learning-method.md` when instructed. Use the source register to document the sample lesson. Continue updating your personal register at each module boundary, particularly when tools or versions change. Future topics should reuse the R identifiers where applicable and add traceable references without altering the original catalog identifiers.
