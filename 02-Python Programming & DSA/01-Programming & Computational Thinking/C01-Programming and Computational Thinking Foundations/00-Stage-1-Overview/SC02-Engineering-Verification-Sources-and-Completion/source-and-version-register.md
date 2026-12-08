# Source and version register

**Discipline:** `02-Python Programming & DSA/` → `01-Programming & Computational Thinking/` → `C01-Programming and Computational Thinking Foundations/` → `00-Stage-1-Overview/` → `SC02-Engineering-Verification-Sources-and-Completion/`

**File 008/309 · Module file 008/206 · Revision 1.0 · Reviewed candidate (provisional, not frozen)**  
**Register snapshot:** 2026-12-09 (Asia/Kolkata) · **Owner:** learner and designated curriculum reviewer · **Next refresh:** before a new environment, dependency upgrade, or gate decision.

## 1. Purpose, prerequisites and learning objectives

A source is the reference supporting a technical claim. A version identifies the language, implementation, tool, artifact or data revision to which a claim applies. A register connects them to evidence so another engineer can understand, reproduce, challenge or revise the claim. For example, seeing `match` in a tutorial does not establish that your interpreter supports it. You must identify the feature's introduction, check the actual interpreter and execute relevant tests. A successful run on one build does not prove support on every version.

This file is the shared source/version registry for the entire `01-Programming & Computational Thinking/` stage (28 modules in seven categories). It is not an installation mandate, a package lockfile, a promise of production support, or a substitute for the owning project contract. It records current authoritative references, historical references inherited from the supplied C01 roadmap, and candidate tools to verify when their owning topics are reached. The original category roadmap uses Python 3.12 for illustrative language semantics. Preserve that distinction from the runtime actually tested by the author and from the interpreter chosen for a new lab.

At orientation, learn to record a URL, specific section, claim, relevant version, date, evidence and limitation. Paper-first exercises have no interpreter requirement. After M02, record your interpreter; after M08, record dependencies and installation provenance; after M09, record test environments; after M19–M27, add runtime-specific constraints and migration evidence. Read File 001 for depth, File 002 for time planning, File 003 for dependencies, File 004 for learner statuses, File 005 for downstream ownership, File 006 for AI verification, and File 007 for project acceptance. This document supplies their shared version and source fields.

By completion you should be able to distinguish normative specification from tutorial, language version from interpreter build, upstream maintenance from project-supported environment, dependency declaration from resolution, syntax checks from execution, and evidence from a hypothesis. You should be able to make a dated record, detect an unsupported claim and reopen it when assumptions change.

## 2. Register contract and source hierarchy

Use these source categories: official language reference and accepted specification for semantics; version-specific standard-library docs for API contracts; release notes and lifecycle schedules for availability and support; vendor/project official docs and package metadata for tools; reproducible execution for the actual environment; university materials for explanation; peer-reviewed literature for suitable empirical or mathematical claims. A blog, AI answer or community example may help discover a source but is not sole authority for a version-sensitive claim. An accepted PEP may be superseded; check status and the implementation's versioned docs. An informational PEP is not a normative specification. Source order is scoped: official upstream docs cannot establish what your local script actually did, and a local test cannot change the normative semantics.

| Dimension | Record | Do not infer |
|---|---|---|
| Source evidence | `DOC` (relevant primary excerpt inspected), `REF` (inherited/catalogue reference to recheck), `OPEN` (not resolved), `SUPERSEDED` (historical) | Entire document audited or claim verified just because URL exists |
| Execution evidence | `OBS` (actual run with environment and artifact), `GRAMMAR` (parser approximation), `NOT RUN`, `FAIL` (observed failure), `N/A` with reason | Runtime compatibility from a syntax-only check |
| Lifecycle | upstream bugfix/security/EOL/feature or unknown | Security of a particular installed patch |
| Project admission | candidate, admitted for defined scope, blocked, retired | Any support commitment based on a version range |
| Learner competency | use File 004's existing statuses, e.g. P/V/AE/B/R | mastery from author-side source check |

These are proposed register dimensions, not replacements for File 004's learning status or File 007's MUST/COND/OPT classifications. Store one claim per record (split if a source supports different claims), use stable IDs, and preserve previous records when replacing an environment. Use a new ID or explicit revision, a supersedes link, and a reason. Never overwrite a failed observation with a pass; retain both tied to their candidate revisions. A DOC row in this register means relevant excerpts were retrieved on 2026-12-09, not that each future lesson or patch has been verified. Search engines can expose stale or contradictory snapshots; use the source's actual content and avoid claiming an exact patch without its dated release artifact.

### 2.1 Source and claim record (copy per claim)

| Field | Fill in |
|---|---|
| Claim ID / owning module / lesson or requirement ID | — |
| Exact claim (including qualifiers) | — |
| Source ID, issuer, title and URL | — |
| Section/anchor, document edition or branch, release date if given | — |
| Access date and retrieved evidence type | — |
| Scope: language / implementation / tool / OS / artifact | — |
| Actual runtime or tool version, environment ID | — |
| Verification method and evidence path (or NOT RUN) | — |
| Expected / actual / exit status if executed | — |
| Contradictions, assumptions, unsupported cases | — |
| Review owner, decision, next trigger | — |
| Superseded by / prior record | — |

No credentials, private URLs, access tokens, full environment dumps or confidential source data belong in a shared register. Store redacted reproducibility evidence in the project or designated evidence workspace, with restricted private material retained only if authorized. A source fingerprint can identify bytes but does not confer trust or establish correctness.

## 3. Python language, implementation and lifecycle register

A Python release series is major.minor (for example, 3.12); a patch is the third component. CPython is one implementation of Python. `sys.version_info` describes the language version of the running interpreter; `sys.implementation` identifies its implementation and version. PyPy and other implementations can expose different implementation versions, memory behavior, performance and extension compatibility. Do not install them for M00; register their actual implementation and compatibility only if an owning lesson requires them.

### 3.1 Upstream lifecycle snapshot

Source V01, corroborated for 3.15 initial release by V02. Checked 2026-12-09, retrieved branch table; EOL months are the upstream schedule, not a guarantee of a particular future release date. This describes CPython upstream, not OS vendor maintenance or third-party support.

| Branch | First final release | Upstream phase | EOL (upstream schedule) | Curriculum decision |
|---|---|---|---|---|
| 3.16 / main | planned 2027-10-06 | feature development | planned 2032-10 | Not a default learning runtime |
| 3.15 | 2026-10-09 | bugfix | 2031-10 | Candidate after actual dependency/runtime tests |
| 3.14 | 2025-10-07 | bugfix | 2030-10 | Candidate after actual dependency/runtime tests |
| 3.13 | 2024-10-07 | security | 2029-10 | Historical author runtime 3.13.5; no security-current claim |
| 3.12 | 2023-10-02 | security | 2028-10 | Illustrative documentation baseline; runtime untested here |
| 3.11 | 2022-10-24 | security | 2027-10 | Compatibility candidate only when required |
| 3.10 | 2021-10-04 | end-of-life | 2026-10-01 (ended) | Historical feature introduction only; not new lab default |
| 3.9 and older | historical | end-of-life | see V01 | Do not select for new practice |

In bugfix maintenance, upstream accepts regular fixes and provides release binaries; in security maintenance, upstream release activity is restricted to security fixes and typically source releases. EOL ends upstream support. A separately maintained OS distribution may have its own policies and backports; verify its actual package provenance. Do not downgrade to an EOL interpreter just to show a syntax error. V02 lists 3.15.3 as expected on 2026-12-08 in the retrieved schedule; this alone does not establish that the patch has shipped. No exact latest patch is asserted by this register. At setup time verify the actual release artifact on https://www.python.org/downloads/ and record the approved patch and platform. Do not assume your current machine's patch is secure because the series is still maintained.

### 3.2 Runtime admission matrix (initial author snapshot)

| Runtime / environment | Evidence | Admission scope |
|---|---|---|
| CPython 3.12.x, versioned language/library docs | DOC; no runtime installed for this review | Documentation baseline only; actual compatibility open |
| CPython 3.13.5, Linux x86-64 | OBS for the exact local guided lab below | Author example verification only; no deployment approval |
| CPython 3.14.x and 3.15.x | DOC lifecycle; NOT RUN | Candidates, not declared supported by stage projects |
| CPython free-threaded / JIT / special builds | DOC selected build distinctions; NOT RUN for these profiles | M19/M27 conditional experiment only |
| PyPy or other implementations | REF; NOT RUN | M27 comparison when justified; consult implementation release docs |
| Windows / PowerShell, macOS, WSL, Linux distribution other than observed | NOT RUN | Learner selects and verifies own environment before use |

A typical new lab can use a maintained, appropriately patched ordinary CPython build with its dependencies available; select a specific runtime after reviewing V01, the lab's requirements and dependency metadata. 3.14/3.15 are candidates, not mandatory upgrades. Avoid mixing new runtime features into examples intended for the 3.12 semantic baseline. M24 owns formal migration and support-matrix design; M27 owns implementation-specific internals. When the actual project requires several environments, define a test matrix rather than asserting universal portability. Version support is a project-specific reviewed decision, not a feature introduced in the language.

### 3.3 Feature and semantics matrix

| Topic / owning module | Documented boundary | Source | Compatibility action |
|---|---|---|---|
| M02 dictionary order | insertion order guaranteed from 3.7, CPython detail in 3.6 | V06 | Do not generalize to set order; test intended ordering explicitly |
| M03 assignment expressions | `:=` introduced in 3.8 | V08 | Explain scope and placement; use ordinary assignment when clearer |
| M03 structural pattern matching | `match`/`case` introduced in 3.10 | V03, V04, V05 | Version check and fresh execution; do not install EOL runtime |
| M04 positional-only parameters | `/` in Python function definition introduced in 3.8 | V09 | Verify keyword call failure when contract requires it |
| M14 TOML | `tomllib` introduced in 3.11, reader only | V17 | No invented `tomllib.dump`; choose reviewed writer only if needed |
| M19 structured concurrency | `asyncio.TaskGroup` added in 3.11 | V18 | Verify task cancellation/failure on actual runtime |
| M11 type aliases and generics | new `type` syntax in 3.12 | V21 | Use earlier compatible notation if owner requires it |
| M11 advanced typing | type hints are not automatic runtime validation | V22 | Test real input validation independently; confirm TypeIs availability (3.13 branch; see owning feature docs before use) |
| M24 template strings | new in 3.14, produce Template objects | V24, V25 | Defer executable example until appropriate runtime verified |
| M19/M27 free-threaded CPython | optional experimental in 3.13; supported optional build in 3.14 | V23, V24 | Record build and actual GIL mode, native extension compatibility; no inference that threading eliminates races |
| M27 bytecode | CPython implementation detail, may change | V26 | Record exact build; do not promise bytecode portability |
| M14 sqlite3 | transaction API changes include 3.12 autocommit argument | V27 | Record linked SQLite version and explicit transaction policy |
| M02/M14 numerical representations | binary floats approximate many decimal fractions | V10, V11 | Document units, decimal context and rounding rules; use correct oracle |
| M04/M06/M09 assertions | assert is for internal checks and can be omitted under optimization | V20 | Explicit exceptions for mandatory validation, run relevant tests with optimization |

An older introduction version is not an installation recommendation. Some features can be provided by a backport; only record an actual approved package, version and semantics after verifying it. A grammar check does not prove that names or imports exist at runtime. Type checker support also has its own version axis, independent of Python's parser.

## 4. Authoritative source register and inherited references

The following V records were checked through relevant excerpts on 2026-12-09. Each URL is a functional reference to revisit. The version column uses the URL branch where available; PEPs, ecosystem docs and rolling policy pages are not pinned to a Python patch. For full traceability, record the observed documentation patch label or archive snapshot when a claim depends on patch-level behavior. Do not infer all sections or release artifacts were reviewed.

| ID | Issuer/title and URL | Edition / section | Supported claim / intended use | Status/date |
|---|---|---|---|---|
| V01 | [Python Developer’s Guide](https://devguide.python.org/versions/) | Supported versions; status key | CPython upstream lifecycle phases and dated branch status. | DOC · 2026-12-09 |
| V02 | [PEP 790](https://peps.python.org/pep-0790/) | 3.15.0 schedule; bugfix releases | 3.15 final release date; distinguish actual and planned releases. | DOC · 2026-12-09 |
| V03 | [PEP 634](https://peps.python.org/pep-0634/) | Syntax and Semantics; header | Pattern matching specification; feature version 3.10. | DOC · 2026-12-09 |
| V04 | [PEP 636](https://peps.python.org/pep-0636/) | Header; tutorial | Pattern matching educational guide, not normative specification. | DOC · 2026-12-09 |
| V05 | [Python 3.12 compound statements](https://docs.python.org/3.12/reference/compound_stmts.html) | Compound statements; match | Control flow, definitions and structured statements. | DOC · 2026-12-09 |
| V06 | [Python 3.12 built-in types](https://docs.python.org/3.12/library/stdtypes.html) | Mapping types — dict | Insertion order is a guarantee from 3.7. | DOC · 2026-12-09 |
| V07 | [Python 3.12 data model](https://docs.python.org/3.12/reference/datamodel.html) | Mapping types | Object semantics; avoid assuming implementation details. | DOC · 2026-12-09 |
| V08 | [PEP 572](https://peps.python.org/pep-0572/) | Assignment expressions | Named-expression syntax and restrictions. | DOC · 2026-12-09 |
| V09 | [PEP 570](https://peps.python.org/pep-0570/) | Specification; header | Positional-only parameter syntax in 3.8. | DOC · 2026-12-09 |
| V10 | [Python 3.12 floating-point tutorial](https://docs.python.org/3.12/tutorial/floatingpoint.html) | Representation error | Binary approximations of decimal fractions. | DOC · 2026-12-09 |
| V11 | [Python 3.12 decimal](https://docs.python.org/3.12/library/decimal.html) | Introduction | Decimal representation and configurable arithmetic; not unlimited exactness. | DOC · 2026-12-09 |
| V12 | [Python 3.12 sys](https://docs.python.org/3.12/library/sys.html) | implementation; version_info | Distinguish language and implementation versions. | DOC · 2026-12-09 |
| V13 | [Python 3.12 platform](https://docs.python.org/3.12/library/platform.html) | machine; python_implementation | Environment identification. | DOC · 2026-12-09 |
| V14 | [Python 3.12 ast](https://docs.python.org/3.12/library/ast.html) | Abstract grammar; parse | AST grammar is version-dependent; grammar checks do not execute code. | DOC · 2026-12-09 |
| V15 | [Python 3.12 venv](https://docs.python.org/3.12/library/venv.html) | Introduction | Recreate disposable environments; not portable copies or security sandboxes. | DOC · 2026-12-09 |
| V16 | [Python 3.12 importlib.metadata](https://docs.python.org/3.12/library/importlib.metadata.html) | Introduction | Distribution metadata is not a one-to-one map to import names. | DOC · 2026-12-09 |
| V17 | [Python 3.12 tomllib](https://docs.python.org/3.12/library/tomllib.html) | Functions; introduction | 3.11+ TOML parsing; no writer in this module. | DOC · 2026-12-09 |
| V18 | [Python 3.12 asyncio tasks](https://docs.python.org/3.12/library/asyncio-task.html) | Task groups | TaskGroup introduced in 3.11. | DOC · 2026-12-09 |
| V19 | [Python 3.12 unittest](https://docs.python.org/3.12/library/unittest.html) | Test discovery; command line | Standard-library test runner. | DOC · 2026-12-09 |
| V20 | [Python 3.12 simple statements](https://docs.python.org/3.12/reference/simple_stmts.html) | assert | Assertions are not runtime validation of untrusted input. | DOC · 2026-12-09 |
| V21 | [Python 3.12 typing](https://docs.python.org/3.12/library/typing.html) | Type aliases | type statement new in 3.12. | DOC · 2026-12-09 |
| V22 | [Python 3.13 typing](https://docs.python.org/3.13/library/typing.html) | Introduction | Annotations do not themselves enforce runtime contracts. | DOC · 2026-12-09 |
| V23 | [Python 3.13 free threading](https://docs.python.org/3.13/howto/free-threading-python.html) | Introduction | Experimental optional CPython build in 3.13. | DOC · 2026-12-09 |
| V24 | [Python 3.14 what’s new](https://docs.python.org/3.14/whatsnew/3.14.html) | Free-threading; template strings | Supported free-threaded build in 3.14 and new template strings. | DOC · 2026-12-09 |
| V25 | [Python 3.14 templatelib](https://docs.python.org/3.14/library/string.templatelib.html) | Introduction | Template-string result is a Template, not an ordinary str. | DOC · 2026-12-09 |
| V26 | [Python 3.12 dis](https://docs.python.org/3.12/library/dis.html) | Introduction | CPython bytecode is not a language-level portability promise. | DOC · 2026-12-09 |
| V27 | [Python 3.12 sqlite3](https://docs.python.org/3.12/library/sqlite3.html) | Connection; runtime SQLite version | Autocommit parameter added in 3.12; linked library matters. | DOC · 2026-12-09 |
| V28 | [Python 3.12 CSV](https://docs.python.org/3.12/library/csv.html) | Introduction; reader/writer | CSV dialects and parsing. | DOC · 2026-12-09 |
| V29 | [Python 3.12 JSON](https://docs.python.org/3.12/library/json.html) | Introduction; warning | Limit input size for untrusted JSON. | DOC · 2026-12-09 |
| V30 | [Python standard library index](https://docs.python.org/3.12/library/index.html) | Module index | Navigation to owning module documentation, not blanket API verification. | DOC · 2026-12-09 |
| V31 | [PyPA pyproject guide](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/) | requires-python | Installation compatibility declaration is not evidence of passing tests. | DOC · 2026-12-09 |
| V32 | [PyPA dependency specifiers](https://packaging.python.org/en/latest/specifications/dependency-specifiers/) | Environment markers | Platform, implementation and dependency constraints. | DOC · 2026-12-09 |
| V33 | [pip repeatable installs](https://pip.pypa.io/en/stable/topics/repeatable-installs/) | Hash checking; repeatability | Pinned inputs and artifact checks improve reproducibility. | DOC · 2026-12-09 |
| V34 | [uv locking and syncing](https://docs.astral.sh/uv/concepts/projects/sync/) | Locking and syncing | Lock metadata and environment synchronization must be reviewed. | DOC · 2026-12-09 |
| V35 | [Ruff configuration](https://docs.astral.sh/ruff/configuration/) | Target version | Configure lint target to match selected support range. | DOC · 2026-12-09 |
| V36 | [pytest integration practices](https://docs.pytest.org/en/stable/explanation/goodpractices.html) | Test layout; invocation | Select intended package/import location and test runner. | DOC · 2026-12-09 |
| V37 | [GitHub Actions Python guide](https://docs.github.com/en/actions/tutorials/build-and-test-code/python) | Setup Python; matrix | Matrix selects versions; only executed job evidence proves results. | DOC · 2026-12-09 |

### 4.1 Preserve the supplied category-roadmap IDs

The 41 `S` records below are inherited exactly from the supplied roadmap's source register. Do not renumber or replace them in existing lessons. `REF` means imported on 2026-12-09; original roadmap says its verification was at source/excerpt scope. Their specific prior access dates and patch snapshots were not supplied uniformly. Some are also in the V register; use V for the newly checked claim. For all other references, retrieve the exact relevant section before relying on it. The descriptions below are their intended subject from their source titles, not a fresh verification of the content.

| Original ID | Source and section cue | Status |
|---|---|---|
| S1 | [Harvard CS50, Programming and pseudocode](https://cs50.harvard.edu/technology/notes/6/) | REF · inherited 2026-12-09 |
| S2 | [MIT 6.0001, syllabus and course sequence](https://www.ocw.mit.edu/courses/6-0001-introduction-to-computer-science-and-programming-in-python-fall-2016/pages/syllabus/) | REF · inherited 2026-12-09 |
| S3 | [Python tutorial, informal introduction](https://docs.python.org/3/tutorial/introduction.html) | REF · inherited 2026-12-09 |
| S4 | [Python language reference, data model](https://docs.python.org/3/reference/datamodel.html) | REF · inherited 2026-12-09 |
| S5 | [Python language reference, expressions](https://docs.python.org/3/reference/expressions.html) | REF · inherited 2026-12-09 |
| S6 | [Python 3.12 tutorial, control flow and functions](https://docs.python.org/3.12/tutorial/controlflow.html) | REF · inherited 2026-12-09 |
| S7 | [Python 3.12 built-in types](https://docs.python.org/3.12/library/stdtypes.html) | REF · inherited 2026-12-09 |
| S8 | [Python 3.12 built-in functions](https://docs.python.org/3.12/library/functions.html) | REF · inherited 2026-12-09 |
| S9 | [Python 3.12 floating-point tutorial](https://docs.python.org/3.12/tutorial/floatingpoint.html) | REF · inherited 2026-12-09 |
| S10 | [Cornell CS2112, loop invariants](https://www.cs.cornell.edu/courses/cs2112/2020fa/lectures/lecture.html?id=loopinv) | REF · inherited 2026-12-09 |
| S11 | [PEP 8, Python style](https://peps.python.org/pep-0008/) | REF · inherited 2026-12-09 |
| S12 | [Python math, isclose](https://docs.python.org/3/library/math.html) | REF · inherited 2026-12-09 |
| S13 | [Python decimal](https://docs.python.org/3/library/decimal.html) | REF · inherited 2026-12-09 |
| S14 | [Python 3.12 fractions](https://docs.python.org/3.12/library/fractions.html) | REF · inherited 2026-12-09 |
| S15 | [Python 3.12 copy](https://docs.python.org/3.12/library/copy.html) | REF · inherited 2026-12-09 |
| S16 | [Python 3.12 sorting HOWTO](https://docs.python.org/3.12/howto/sorting.html) | REF · inherited 2026-12-09 |
| S17 | [Python 3.12 regex HOWTO](https://docs.python.org/3.12/howto/regex.html) | REF · inherited 2026-12-09 |
| S18 | [MIT 6.0001 lecture materials](https://www.ocw.mit.edu/courses/6-0001-introduction-to-computer-science-and-programming-in-python-fall-2016/pages/lecture-slides-code/) | REF · inherited 2026-12-09 |
| S19 | [pytest parametrization](https://docs.pytest.org/en/stable/example/parametrize.html) | REF · inherited 2026-12-09 |
| S20 | [Python 3.12 simple statements, assert](https://docs.python.org/3.12/reference/simple_stmts.html) | REF · inherited 2026-12-09 |
| S21 | [Google Engineering Practices, review criteria](https://google.github.io/eng-practices/review/reviewer/looking-for) | REF · inherited 2026-12-09 |
| S22 | [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) | REF · inherited 2026-12-09 |
| S23 | [PEP 636, structural pattern matching tutorial](https://peps.python.org/pep-0636/) | REF · inherited 2026-12-09 |
| S24 | [PEP 572, assignment expressions](https://peps.python.org/pep-0572/) | REF · inherited 2026-12-09 |
| S25 | [PEP 257, docstring conventions](https://peps.python.org/pep-0257/) | REF · inherited 2026-12-09 |
| S26 | [PEP 570, positional-only parameters](https://peps.python.org/pep-0570/) | REF · inherited 2026-12-09 |
| S27 | [Python execution model](https://docs.python.org/3/reference/executionmodel.html) | REF · inherited 2026-12-09 |
| S28 | [Python 3.12 collections](https://docs.python.org/3.12/library/collections.html) | REF · inherited 2026-12-09 |
| S29 | [Python 3.12 argparse](https://docs.python.org/3.12/library/argparse.html) | REF · inherited 2026-12-09 |
| S30 | [Python 3.12 csv](https://docs.python.org/3.12/library/csv.html) | REF · inherited 2026-12-09 |
| S31 | [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet) | REF · inherited 2026-12-09 |
| S32 | [PyPA, writing pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/) | REF · inherited 2026-12-09 |
| S33 | [PyPA, src vs flat layout](https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/?highlight=src) | REF · inherited 2026-12-09 |
| S34 | [GitHub Actions, building and testing Python](https://docs.github.com/en/actions/tutorials/build-and-test-code/python?learn=continuous_integration) | REF · inherited 2026-12-09 |
| S35 | [Python 3.12 asyncio tasks](https://docs.python.org/3.12/library/asyncio-task.html) | REF · inherited 2026-12-09 |
| S36 | [Python 3.12 concurrent.futures](https://docs.python.org/3.12/library/concurrent.futures.html) | REF · inherited 2026-12-09 |
| S37 | [Python 3.12 tracemalloc](https://docs.python.org/3.12/library/tracemalloc.html) | REF · inherited 2026-12-09 |
| S38 | [Python 3.12 tutorial, data structures](https://docs.python.org/3.12/tutorial/datastructures.html) | REF · inherited 2026-12-09 |
| S39 | [pytest fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html) | REF · inherited 2026-12-09 |
| S40 | [OWASP Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) | REF · inherited 2026-12-09 |
| S41 | [MIT recursion and dictionaries](https://ocw.mit.edu/courses/6-0001-introduction-to-computer-science-and-programming-in-python-fall-2016/resources/lecture-6-recursion-and-dictionaries/index.html) | REF · inherited 2026-12-09 |

### 4.2 How to maintain version-sensitive standard-library claims

The stdlib is part of the interpreter distribution, not a separate package to install from PyPI because an import fails. Confirm platform availability and optional build components in the relevant version docs. The following is a navigation matrix, not proof of every listed API. For V-linked topics the precise checked claim is in Section 4; other stdlib links are REF pending exact API-level review. Use V30 to locate the versioned API, then replace it with a specific page and section in your lesson record.

| Library / behavior group | Owning modules | What to record and test before use |
|---|---|---|
| built-ins, str, list, tuple, dict, set | M02–M05 | exact operation, identity/equality distinction, mutation, order, edge cases; V06/V07, S8/S15/S16 |
| math, decimal, fractions, statistics | M02/M14 | units, precision, rounding, tolerance; V10/V11 and S12/S14; input bounds |
| pathlib, os, io, tempfile, shutil | M06/M07/M14/M18 | path semantics, encoding/newlines, permission and cleanup; local synthetic files only |
| argparse, csv, json, tomllib, configparser | M07/M14/M18 | argument contract, dialect/schema, duplicate-key policy, parse failure and bounded input; V17/V28/V29; S29 |
| datetime, zoneinfo, time, random | M14/M20/M21 | timezone source/database, UTC offset, duration clock, seed and version; test DST/failure where applicable |
| collections, itertools, functools, operator, heapq, bisect | M04/M05/M12/M14 | ordering, lazy consumption, cache/state, comparisons; record implementation-dependent complexity separately |
| re, unicodedata, codecs, struct, mmap | M05/M15 | Unicode data version, normalization, encoding and binary layout, regex limits; use bounded fixtures |
| gzip, zlib, tarfile, zipfile, pickle, marshal, shelve | M14/M15/M17 | format version, decompression and path safety; never deserialize untrusted pickle/marshal or assume archives are safe |
| sqlite3 | M14/M18 | linked SQLite version, transaction mode, rollback, schema and isolation; V27 |
| ssl, urllib, socket, http.server | M14/M17/M19 | linked TLS library, cert policy, local test server, limits and timeouts; no real credentials/network by default |
| hashlib, hmac, secrets, uuid | M14/M17 | algorithms, linked implementation and purpose; hash is not authorization or encryption |
| typing, dataclasses, abc, inspect, contextlib, weakref | M10–M13/M16/M26 | versioned APIs, runtime vs static contract, resource/lifetime behavior |
| logging, warnings, unittest, pdb | M09/M18/M20/M23/M24 | log redaction, warnings policy, discovery and test count; V19, V20 |
| asyncio, threading, multiprocessing, concurrent.futures | M19 | task lifetime, cancellation, start method, GIL/build and platform; V18, V23/V24 and S36 |
| cProfile, timeit, tracemalloc, dis, sys, gc, ast, importlib | M21/M26/M27 | exact runtime and workload, measurement limits and code generation safety; V12/V14/V26, S37 |

Security-sensitive APIs and platform-specific behavior require actual tests and documentation checks in their owning lessons, not just this register. Do not change global interpreter settings to demonstrate a result. Record library data versions (Unicode, TLS, SQLite and timezone data where relevant) when they materially affect outputs; do not give a guessed version.

## 5. Third-party dependency and development-tool register

No third-party library is needed for the orientation example below. These are candidate entries tied to actual roadmap topics; exact project selections, package versions, artifact hashes, support status and licensing decisions remain open until admission. A tool may be installed on an author's machine but still not approved for a project. Dependencies can have transitive and build-time requirements and platform-specific wheels. `requires-python` constrains installation; it does not prove successful execution. Version identifiers can follow different schemes; do not assume every project uses semantic versioning.

| Tool or dependency candidate | Owner / purpose | Primary documentation (REF unless V-linked) | Admission condition |
|---|---|---|---|
| Python + venv | M02/M08, isolated package environment | V12–V15 | Exact patch, implementation, OS, path identity |
| pip | M08/M22, installation | V33, https://pip.pypa.io/ | Selected index, resolution, version and integrity check |
| uv | M08, lock and sync | V34 | Review lock, selected version, platform and no implicit update |
| Ruff | M08/M23, lint/format | V35 | Pin tool and target Python; review actual rules/diffs |
| type checker (selection open: mypy or Pyright as candidates) | M08/M11 | https://mypy.readthedocs.io/ ; https://microsoft.github.io/pyright/ | Select one; record configured target and diagnostics; not runtime validation |
| pytest | M09/M20, tests | V36, S19/S39 | Version, plugins, collection count, expected output, exit code |
| coverage.py | M20, line/branch evidence | https://coverage.readthedocs.io/ | Declare measured code/exclusions; coverage is not correctness |
| Hypothesis | M20, property testing | https://hypothesis.readthedocs.io/ | Fixed contract, examples/budget, replay failure, dependency metadata |
| tox or Nox | M20, environment matrices | https://tox.wiki/ ; https://nox.thea.codes/ | Choose one where needed; actual environments and skipped cells |
| mutation-test tool (selection open) | M20 | owning tool docs to be recorded | Bounded runs and independent test suite; no invented mandatory package |
| Requests or HTTPX | M14/P07 where appropriate | https://requests.readthedocs.io/ ; https://www.python-httpx.org/ | Select one matching sync/async contract; timeouts, TLS and mocked/local integration |
| Bandit / pip-audit | M17/M18, static and dependency analysis | https://bandit.readthedocs.io/ ; https://pypi.org/project/pip-audit/ | Pin, database/freshness and review findings; no clean-scan guarantee |
| build backend / build frontend / publishing tool | M22 | V31/V32; https://build.pypa.io/ ; https://twine.readthedocs.io/ | Select actual backend; lock build inputs, install wheel locally, no publishing without authorization |
| Git | M08/M23, revision identity | https://git-scm.com/docs | Version, revision and dirty diff, no history rewrites for learning evidence |
| GitHub Actions / setup-python | M20/M22, CI | V37 | Record workflow revision, immutable approved action refs, runner image, selected patch and job logs |
| Matplotlib | M25, figures | https://matplotlib.org/stable/ | Exact backend, versions, inputs and rendering evidence |
| seaborn / Plotly | M25, visualization | https://seaborn.pydata.org/ ; https://plotly.com/python/ | Select appropriate library; record dependencies and output scope |
| Jupyter / kernel | M25, notebooks | https://docs.jupyter.org/ | Kernel interpreter may differ from terminal; execute clean top-to-bottom |
| papermill / nbstripout | M25, reproducible execution/output hygiene | https://papermill.readthedocs.io/ ; https://github.com/kynan/nbstripout | Record inputs, tool versions and output review; stripping is not redaction guarantee |
| Local editor, terminal, debugger | M02/M09 | selected vendor's official documentation | Actual version, shell, extensions; disable AI assistance for A0 |
| Coding assistant (optional) | File 006 / Discipline 14 | selected vendor documentation at use | Record tool/model if exposed, assistance mode and permissions; no secret transfer |

**Initial status for every candidate above:** no approved pin, no project compatibility assertion, no current vendor support assessment unless explicitly noted in Section 3; verify at activation. The locally observed pip/Git/pytest metadata in Section 8 is evidence of the author environment, not a pin for learner installations. Use separate records for each selected tool. Do not require all tools on a beginner laptop. The named third-party tool candidates come from the original module filenames or are explicitly illustrative choices for a topic that does not name a tool.

### 5.1 Dependency admission record

| Field | Value to fill |
|---|---|
| Dependency ID / owner / purpose / mandatory or conditional | — |
| Distribution name and import name(s) | — |
| Authoritative upstream repository, docs, package index and publisher | — |
| Requested version constraint / resolved exact version | — |
| Requires-Python, OS/architecture/ABI, optional extras and markers | — |
| Direct/transitive/build dependency role | — |
| Selected artifact filename, source and trusted hash/provenance | — |
| Lock/constraints revision and integrity method | — |
| License, known vulnerability review source/date, maintainer status | — |
| Actual import/smoke/integration test evidence, environment ID | — |
| Decision / reviewer / date / replacement or rollback | — |

Use the owning project's dependency policy. Inspect package identity before installing, including similarly named packages and unexpected index changes. Prefer smallest sufficient dependencies. Never install a package suggested by AI merely to satisfy an error, never bypass certificate validation, and never download/execute unknown scripts. In an isolated admitted project environment, use reviewed version constraints and a lock or equivalent fully resolved manifest appropriate to the tool; include transitive dependencies and applicable build artifacts. Lockfiles and hashes do not make unsafe code safe. An offline approved artifact source may be useful, but installation and build scripts still require trust. Avoid uncontrolled `--upgrade`, unreviewed global environment changes or copying an entire environment across platforms. `pip freeze` can be a useful snapshot of installed distributions, but is not a proof of resolvability, provenance, full artifact integrity or reproducible cross-platform installation. Do not publish freeze output without reviewing private URLs and paths. Exact commands are taught in M08 and M22; no installation is required here.

## 6. Full Stage 1 ownership and activation matrix

Exact module identities come from the parent tree. The register covers all 28 modules without adding topics or changing their paths. Reference IDs are routing suggestions; each owning lesson validates the exact claim and records its own version. Advanced depth remains governed by File 001 and File 005. Stage 2/3 legacy naming remains unresolved; do not rename.

| Category | Exact module directory | Reference routing | Version-sensitive evidence trigger |
|---|---|---|---|
| C01 | `00-Stage-1-Overview/` | V01–V04, V12–V16 | Source IDs, admission record, actual runtime when code begins |
| C01 | `01-Computational-Thinking-and-Program-Design/` | S1/S2/S10/S18 | Paper trace; no interpreter dependency before execution |
| C01 | `02-Python-Core-Language-and-Data-Types/` | V06/V07/V10–V13; S6–S9 | Language types, numeric contract, interpreter identity |
| C01 | `03-Control-Flow-and-Iteration/` | V03–V05/V08 | Version of matching/walrus and actual control-flow tests |
| C01 | `04-Functions-Scope-and-Functional-Programming/` | V05/V09/V20; S25/S27 | Call binding, scope, assertions and optimization mode |
| C01 | `05-Problem-Solving-Collections-and-Algorithmic-Habits/` | V06/V07; S16/S17/S28/S38/S41 | Collection behavior and stated complexity assumptions |
| C02 | `06-Exceptions-Validation-and-Resource-Management/` | V05/V20/V30 | Exception and resource cleanup, invalid-input tests |
| C02 | `07-Text-Files-Structured-Data-and-CLI-Programs/` | V28/V29; S29/S30 | Encoding, newline, CSV/JSON schema, CLI result |
| C02 | `14-Standard-Library-Toolkit/` | V17/V27/V30; S12–S15/S28/S35 | Library API, linked libraries and HTTP client choice |
| C02 | `15-Bytes-Binary-Data-and-Advanced-Text-Processing/` | V30; S17 | Unicode data, binary layout, compression and archive limits |
| C02 | `25-Data-Visualization-and-Notebook-Workflows/` | V16/V32 | Kernel, plotting backend, library versions, clean execution |
| C03 | `10-Object-Oriented-Programming-and-Data-Modelling/` | V07/V30 | Data model and object invariants, versioned dataclass API |
| C03 | `11-Python-Typing-and-Interface-Contracts/` | V21/V22/V32 | Typing syntax, checker target, runtime validator |
| C03 | `12-Iterators-Generators-Decorators-and-Context-Managers/` | V05/V30; S27 | Iterator lifecycle, generator/decorator/context behavior |
| C03 | `13-Advanced-Python-Data-Model-and-Object-Design/` | V07/V26 | Language vs CPython object behavior and protocols |
| C04 | `08-Modules-Packages-Dependencies-and-Code-Quality/` | V15/V16/V31–V35 | Resolver, package metadata, lock/config, tool version |
| C04 | `16-Software-Design-Principles-Patterns-and-Library-API-Design/` | V07/V22/V31; S21 | Versioned API contracts, design decisions |
| C04 | `22-Packaging-Distribution-and-Publishing/` | V31–V34/V37; S32/S33/S34 | Backend/build tools, wheel/ABI, clean install, CI provenance |
| C04 | `23-Code-Reading-Refactoring-and-Code-Review/` | V35/V36; S21 | Diff/commit, linter/test version, reviewer evidence |
| C05 | `09-Testing-and-Systematic-Debugging/` | V19/V20/V36; S19/S39 | Actual test runner, collection, failure and rerun |
| C05 | `17-Secure-Python-Coding/` | V29/V33; S22/S31/S40 | Dependency audit, unsafe inputs, log and credential hygiene |
| C05 | `18-Production-Habits-for-Python-Programs/` | V17/V27/V33; S31/S40 | Config, safe writes, retries and dependency changes |
| C05 | `20-Advanced-Testing-and-Test-Architecture/` | V19/V36/V37; S19/S39 | Test runner/plugins, matrix and independent oracle |
| C06 | `19-Concurrency-Parallelism-and-Asynchronous-Python/` | V18/V23/V24; S35/S36 | Build/GIL, OS, start method, cancellation and local endpoints |
| C06 | `21-Profiling-Memory-and-Runtime-Performance/` | V12/V13/V26; S37 | Runtime/hardware/workload/measurement method and bounds |
| C07 | `24-Modern-Python-Language-Features-and-Version-Compatibility/` | V01/V02/V14/V21/V24/V25 | Compatibility and deprecation matrix, real migration tests |
| C07 | `26-Metaprogramming-and-Dynamic-Python/` | V07/V14/V30 | Dynamic behavior, AST version, bounded trusted inputs |
| C07 | `27-CPython-Internals-and-Runtime-Behaviour/` | V12/V13/V23–V26 | Exact implementation/build, bytecode, GC/GIL, no universal guarantee |

### 6.1 Project-specific version/evidence activation

For all ten stage-level repositories under M00 `Projects/`, the common minimum is the exact candidate revision, owning requirements, selected runtime, environment record, source claims, dependency manifest if any, input/fixture fingerprints, actual command, expected/observed output and test/evidence IDs. This is a proposed version evidence routing matrix, not a final acceptance contract. No project is implemented or accepted here. Respect File 003's admission gates and File 007's G01–G18 framework. Only admit conditional tools when the agreed project scope demands them.

| ID / exact repository | Particular register fields to activate |
|---|---|
| P01 `01-personal-expense-ledger-cli/` | Arithmetic units and validation; storage format/encoding, CLI behavior and exact totals. |
| P02 `02-log-investigation-and-reliability-cli/` | Log grammar, encoding, timestamp/timezone, parser version, redaction rules and fixtures. |
| P03 `03-data-quality-and-transformation-pipeline/` | CSV dialect/schema, TOML configuration/parser, transformation version, input and output dataset digest. |
| P04 `04-rule-based-risk-review-engine/` | Rule version/precedence, golden decisions JSONL and parser behavior; synthetic transactions. |
| P05 `05-inventory-management-system/` | Domain/state model and persistence schema, migration/version and integration fixture. |
| P06 `06-reusable-python-validation-library/` | Package metadata, supported Python declaration, build artifact, clean installed-package tests and CI if applicable. |
| P07 `07-concurrent-api-data-collector/` | Client selection and API contract, local mock fixtures, timeouts/retries/concurrency and actual task cancellation; M19 mandatory. |
| P08 `08-streaming-log-processing-toolkit/` | Stream encoding/chunk boundaries, file size, benchmark workload, runtime and memory evidence; concurrency only when applicable. |
| P09 `09-plugin-based-task-execution-engine/` | Plugin contract and registration, trusted plugin identity/manifest, failure behavior; logical separation is not sandboxing. |
| P10 `10-production-python-application/` | Release candidate, configuration/data migration, lock/build/CI provenance, recovery tests and environment compatibility. |

Five C01 module-level instructional projects have lighter evidence requirements. M01 may be paper-only; the later four can use standard-library code unless their owning specification explicitly requires a dependency. These records are separate from the ten repositories.

| Module / exact project brief | Version evidence focus |
|---|---|
| M01 `01-trace-and-test-a-small-business-rule-algorithm.md` | Written requirement revision and oracle; runtime N/A for paper-only trace. |
| M02 `01-interactive-expense-and-temperature-calculator.md` | Interpreter, arithmetic units, console inputs/outputs and numeric rules. |
| M03 `01-transaction-classifier-and-summary.md` | Interpreter, decision table revision, boundary cases and independent totals. |
| M04 `01-reusable-business-rule-function-library.md` | Interpreter, function contract, test harness and nonmutation checks. |
| M05 `01-group-and-deduplicate-order-records.md` | Interpreter, ordering/deduplication contract and fixture version. |

## 7. Reproducibility, refresh and compatibility workflow

### 7.1 Before each lab

1. Identify owning lesson, prerequisites, input data rights, and whether it needs execution. For a paper-only activity, mark runtime N/A with reason.
2. State the claim and choose its source. Check source status, version-added/changed/deprecated notes, actual release and applicable platform. Record supported scope and what remains unknown.
3. Choose the admitted runtime and tools. Check official upstream lifecycle, current patch provenance and declared dependency constraints. Select an isolated disposable workspace; environment isolation is not a security sandbox. Avoid system-wide packages or real customer data. Do not download or install anything unreviewed.
4. Capture the actual interpreter and dependency versions. Use `python` consistently (or `python3` on Unix, `py -3` on Windows only when that selects the same chosen interpreter). Once a virtual environment is created and activated in M08, verify interpreter identity; activation is optional when invoking its executable explicitly. A notebook needs its own kernel record. Use the same interpreter to run package tools and tests.
5. Record artifact identity (Git revision and dirty diff or file SHA-256), fixture hashes, source IDs, command, expected result and limits. File 006 requires independent expected results and original tests before AI assistance; preserve them.
6. Run approved checks, record actual output, exit status and test count. Record failures, skips and missing environments distinctly. Reproduce in a clean environment when the owning gate requires it. Do not claim cross-platform support based on one run.

### 7.2 Upgrade, deprecation and replacement procedure

A source, runtime, dependency, lockfile, build option, OS, configuration, dataset, test or relevant requirement change triggers impact review. Recheck at least before each applicable module/project gate, before introducing a new feature, after upgrading and before any public release. For an active version/lifecycle/security record, perform a fresh check at gate time; a suggested monthly reminder is only an additional planning aid, not a guarantee of freshness. A changed source does not invalidate all work automatically: identify the actual affected claim and evidence.

Use M24 for migration design. Record old and new environment IDs, release notes, deprecation/removal risks, package compatibility, warning policy, and rollback path. Test old and candidate versions separately against unchanged expected results, including failures and applicable integration. If an environment is unavailable, mark NOT RUN, not passed. If a mandatory target fails or is untested, block the owning acceptance decision or revise the scope through the authorized owner before evaluation. Reopen affected learner records as R or B using File 004 only when their evidence is stale or a required capability is missing. Re-run exact required tests on the new candidate. Never remove failing target cells or relax criteria silently. Retain old evidence and link new evidence. A rollback may be unsafe if the prior version is vulnerable; review rather than automatically reinstalling it.

### 7.3 Copyable environment and run record

| Environment field | Entry |
|---|---|
| Environment ID / capture date and timezone / owner | — |
| Language release, implementation version, release level, build mode | — |
| OS/distribution, OS release, architecture, shell, interpreter selection | — |
| Base/virtual env identity; Python executable location (redacted if shared) | — |
| Linked libs / Unicode data / timezone DB where relevant | — |
| Dependency tool version, exact selected distributions and lock revision | — |
| Actual configuration flags, locale, encoding, random seed if applicable | — |
| CPU/RAM/resource limits, endpoint and network policy if relevant | — |
| Source revision / dirty diff / input artifact hashes | — |
| Source claim IDs, admission and known limitations | — |

| Verification run field | Entry |
|---|---|
| Run ID / environment ID / candidate and test revision | — |
| Requirement IDs / source claim IDs / independent oracle | — |
| Command / working directory alias / flags | — |
| Expected, actual stdout/stderr (redacted), exit code, test counts | — |
| Fixture digest / artifact digest / logs or evidence link | — |
| Outcome / skips / failures / review owner / next action | — |

A matrix may have rows for 3.12, 3.13, 3.14, 3.15 and Windows/Linux/macOS as justified by the owning project; initially each is NOT RUN until an actual run is recorded. Do not promise all combinations. A project may declare one supported environment if that satisfies its agreed criteria. No invented universal compatibility range is assigned here.

## 8. Guided lab: record versions and verify structural pattern matching

**Activation:** Read and predict now; execute the environment probe after M02 setup and the match example after M03/M04; formal tests are introduced in M09. The only tools required are a reviewed local Python interpreter, editor, and standard library. No network, external packages, credentials, installations or system changes. Use a new disposable scratch folder; do not overwrite curriculum files. The reference exercise is A2 guided practice under File 006, not A0 mastery.

### 8.1 Capture a minimal environment record

Save the following as `environment_probe.py` in the scratch folder. It prints selected non-secret metadata; it intentionally does not print hostname, home paths, environment variables or raw pip config. Review before sharing. This probe records local state, not upstream support.

```python
import json
import platform
import sys
import sysconfig
from importlib.metadata import PackageNotFoundError, version


def installed_version(name):
    try:
        return version(name)
    except PackageNotFoundError:
        return None


record = {
    "python": platform.python_version(),
    "implementation": sys.implementation.name,
    "implementation_version": list(sys.implementation.version),
    "release_level": sys.version_info.releaselevel,
    "os": platform.system(),
    "machine": platform.machine(),
    "virtual_env": sys.prefix != sys.base_prefix,
    "optimize": sys.flags.optimize,
    "free_threaded_build_config": sysconfig.get_config_var("Py_GIL_DISABLED"),
    "pip_metadata": installed_version("pip"),
    "pytest_metadata": installed_version("pytest"),
}
print(json.dumps(record, indent=2, sort_keys=True))
```

Run `python environment_probe.py` using the interpreter you selected. Read the resulting version, implementation and platform. `null` for package metadata means not found by that metadata lookup; it is not a statement about every executable on the machine. The build configuration value is a build indicator, not definitive runtime GIL state. The virtual environment flag detects standard venv-style prefix differences, not all possible environment managers. The script captures a subset of the full template above. Use actual date, OS distribution, tool provenance, shell and artifact hashes from your own separately reviewed run record. The script is intended for the 3.12 semantic baseline and later compatible environments, with actual execution scope recorded below. If you cannot run it, preserve the error and investigate rather than guessing.

### 8.2 Claim to verify

Claim `SRC-M03-MATCH-01`: Python introduced structural pattern matching in 3.10. PEP 634 specifies it, PEP 636 explains it, and the versioned language reference describes compound statements. This says nothing about your installed patch or whether a particular program is correct. Independently derive the expected result for a simple status classifier:

| Input | Expected |
|---|---|
| `"ready"` | `"continue"` |
| `"blocked"` | `"stop"` |
| `"unknown"` | `"review"` |
| `""` | `"review"` |

Only these trusted string cases are in this demonstration contract; validation of arbitrary input types is deferred to M06. Save as `test_match_demo.py` in the same scratch workspace. The test file contains both the small reference function and its test class for a self-contained demonstration. In an actual project, maintain independent tests separately from implementation and protect the oracle.

```python
import unittest


def next_action(state):
    match state:
        case "ready":
            return "continue"
        case "blocked":
            return "stop"
        case _:
            return "review"


class MatchTests(unittest.TestCase):
    def test_ready(self):
        self.assertEqual(next_action("ready"), "continue")

    def test_blocked(self):
        self.assertEqual(next_action("blocked"), "stop")

    def test_unknown(self):
        self.assertEqual(next_action("unknown"), "review")

    def test_empty(self):
        self.assertEqual(next_action(""), "review")


if __name__ == "__main__":
    unittest.main()
```

Run `python test_match_demo.py`. Expect four tests and a successful exit for the correct implementation. In your own scratch copy, temporarily change `return "stop"` to `return "continue"` without changing the test class. Predict which test must fail. Run again and capture the real failure/exit code. Restore the original function and rerun the unchanged tests. The test calls are ordinary unittest checks and continue to execute under optimization; do not use bare `assert` for mandatory runtime validation. No old interpreter installation is required to show the version boundary.

### 8.3 Author-side observation (reference record, not learner evidence)

| Record | Actual result |
|---|---|
| Environment ID | AUTH-008-01 · local author sandbox · 2026-12-09 IST conversation date |
| Language / implementation | 3.13.5 / cpython · release level final |
| OS / architecture | Linux / x86_64 |
| Virtual environment indicator | True |
| Optimization on environment probe | 0 |
| Free-threaded build config | 0 (build indicator only) |
| pip version | 25.1.1, local command and metadata agree |
| pytest distribution metadata | 9.0.2 (not imported or used by this exercise) |
| Git executable | git version 2.47.3 (version command only) |
| Probe SHA-256 | `1e75e6c83b55248b982ad784eb6ac370f9b2c8084d41ea48a49f6941394b9e95` |
| Reference code SHA-256 | `925021d5290d6852d207ea75aaa643d9aba8797db65f69a23c931028bab25d66` |
| Unchanged test-class-and-entrypoint SHA-256 | `05ccd96ae89422803b8e4b64380e0d46bc9d098331f1cd29a670346047d2a4a4` |
| Initial run | 4/4 passed, exit 0 |
| Intentional defect | 3/4 passed, `test_blocked` failed, exit 1 |
| Restored run | 4/4 passed, exit 0 |
| Restored optimized run | 4/4 passed, exit 0 |
| Grammar checks | Both code blocks parse with 3.12 feature target on actual 3.13.5; match example parses with 3.10 target, rejects with 3.9 target |
| Actual Python 3.12, 3.10, 3.9 runtime | NOT RUN; no installation performed |
| External package requirement | None |

Example source record: `SRC-M03-MATCH-01`, V03 (header and syntax/semantics) and V04 (header/tutorial), V05 (compound statements), access date 2026-12-09, Python feature version 3.10; OBS only on AUTH-008-01; grammar evidence approximate, not real executions of old interpreters. Recheck after interpreter upgrade. `SOURCE-OPEN-01`: actual 3.12 runtime verification remains unresolved; do not label as tested. See separate review report for command outputs. The observed environment is a constrained author-side sandbox; exact OS distribution/build provenance and full patch security assessment are not established. No project has been certified by this exercise.

## 9. Independent activities and mastery checks

Complete these under the applicable File 006 assistance mode. Do not treat the guided result as your own. A0 assessments allow only the explicitly approved ordinary documentation, no AI, copied solutions or generated completions.

**Activity A (M00, paper):** An AI response says that Python 3.12 is the latest version, the language version and CPython version are identical for all implementations, and a passing grammar check proves runtime support. Create three separate claim records with source IDs, qualifiers, corrections and open items. Identify which claim needs execution and what evidence would support it. Acceptance: distinguish upstream status from project support and reject all unsupported universal claims.

**Activity B (M02–M04):** Capture your actual interpreter identity using the probe or a manually written equivalent. Compare it with the version-specific docs. Independently implement a fresh string classifier with an explicit fallback and three named cases not used in the example. Design your expected outputs before writing code; test all cases and one new failure case. Explain why version compatibility does not prove correctness. Acceptance: independently derived outputs, actual run results, honest environment record, no unauthorized package installation.

**Activity C (M08–M09):** Choose one dependency from an admitted project. Before installation, fill Section 5.1 using official docs and package metadata. If source identity, license, compatibility or integrity is unresolved, stop and record the blocker. When authorized and the environment is available, reproduce the installation in an isolated workspace and run a meaningful smoke test plus the owning tests; compare the requested version range and observed resolved version. Do not substitute a successful import for full behavior. No real API calls or accounts are needed for this assessment.

**Activity D (M24/M27):** Given an approved old and new runtime, select one affected behavior using release notes (for example a new syntax feature or a deprecation). Build a small version test matrix, preserving the oracle. If the old/new environment is unavailable, record NOT RUN and propose a safe alternative; never claim an observed result. Identify which previous evidence must be reopened and why. Actual installation and migration belong to M24, not M00.

### 9.1 Orientation mastery checklist

- [ ] I can identify the authoritative source and relevant section for a claim.
- [ ] I can distinguish feature introduction, upstream support, project support and tested compatibility.
- [ ] I can explain why the roadmap's 3.12 documentation baseline does not make 3.12 an approved runtime.
- [ ] I can record a source access date and a separate actual run date/environment.
- [ ] I can identify at least one open or conflicting claim and specify a safe remediation action.
- [ ] I can distinguish a distribution name, import name, installed version and selected lock/artifact.
- [ ] I can explain why a grammar check, package install or source URL does not establish correctness.
- [ ] I can explain how to preserve tests and evidence when an upgrade fails.

Remediation: if you confuse a source with a test, re-create Activity A with a new claim; if interpreter selection is unclear, revisit M02 and M08 without modifying system Python; if evidence is missing or contradictory, label it AE/B/R as appropriate in File 004 and reopen the owning gate. Record the independent explanation and its reviewed evidence; only mark verified after applicable File 004 and File 007 requirements. Do not require executable M02/M08/M24 activities as a prerequisite to reading the M00 overview.

## 10. Navigation, change control and handoff

- [File 001 — core-vs-specialist-topic-map](../SC01-Learning-Planning-Prerequisites-and-Progress/core-vs-specialist-topic-map.md)
- [File 002 — learning-plan](../SC01-Learning-Planning-Prerequisites-and-Progress/learning-plan.md)
- [File 003 — prerequisite-and-learning-sequence](../SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md)
- [File 004 — progress-tracker](../SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md)
- [File 005 — stage-2-and-stage-3-boundary-map](../SC01-Learning-Planning-Prerequisites-and-Progress/stage-2-and-stage-3-boundary-map.md)
- [File 006 — ai-assisted-coding-verification-rules](ai-assisted-coding-verification-rules.md)
- [File 007 — project-acceptance-and-evidence-standard](project-acceptance-and-evidence-standard.md)


Next scheduled file: `stage-completion-gates.md` (009/309, 009/206); its owning final decision rules remain to be designed. The nine shared standards are listed in the parent tree; actual approved template contents are unavailable. Apply them when supplied and reconcile this candidate. Use Discipline 14 for advanced coding-agent tooling provenance and permission policies, M24 for migration, M27 for runtime internals, DevOps for production CI/CD, and Shipped Projects Portfolio for higher-maturity release evidence. Do not introduce another stage to resolve legacy labels. The register is editable Markdown; maintaining it is a human responsibility, not automatic monitoring. Preserve revision history and review changes before accepting a new snapshot.

## 11. Open records and refresh register

| ID | Unresolved item | Effect | Resolution/owner |
|---|---|---|---|
| OPEN-01 | Approved shared standards/templates not supplied; parent and previous files not frozen | Formal curriculum freeze blocked | Curriculum owner supplies approved templates, reviews changes |
| OPEN-02 | CPython 3.12 actual runtime unavailable in author review | No 3.12 execution claim | Run exact code/tests on admitted 3.12 patch if required; M24 owns expanded matrix |
| OPEN-03 | Learner OS, Python patch and tool selection unknown | No learner environment admission | Learner captures actual data at M02/M08 |
| OPEN-04 | Exact tool versions, resolved artifacts and licensing/support decisions not selected for future repositories | No dependency or repository compatibility claims | Project owners admit and verify at implementation |
| OPEN-05 | Historical Stage 2/3 global numbering policy unresolved | Keep complete original paths | Curriculum owner clarifies without silent renaming |
| OPEN-06 | Rolling docs, inherited references and patch-level source snapshots incomplete | No blanket verification | Owning lesson rechecks exact section and archives relevant evidence |
| OPEN-07 | Current patch-level release/provenance and security assessment not established for actual author runtime | Example results only; no deployment endorsement | Select approved patched build before deployment or new lab |
| OPEN-08 | Future integration, CI and platform matrix not run | No production or project acceptance | Run applicable tests once actual contracts/repositories exist |

Record any resolved item with evidence and reviewer/date rather than deleting the history. The date above is the initial register review date; update each individual claim's verification date when you actually revisit it. This file records sources and versions, not your completed competencies.
