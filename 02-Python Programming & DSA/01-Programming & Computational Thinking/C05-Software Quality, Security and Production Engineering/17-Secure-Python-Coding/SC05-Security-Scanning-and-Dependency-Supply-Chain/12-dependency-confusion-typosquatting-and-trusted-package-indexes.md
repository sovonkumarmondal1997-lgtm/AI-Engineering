# 12 — Dependency Confusion, Typosquatting and Trusted Package Indexes

**Discipline:** 02-Python Programming & DSA → 01-Programming & Computational Thinking → C05-Software Quality, Security and Production Engineering  
**Module:** 17-Secure-Python-Coding  
**Subcategory:** SC05-Security-Scanning-and-Dependency-Supply-Chain  
**Lesson:** 17.12; category position 28/69; module position 12/18 (scheduled inventory)  
**Baseline:** Python 3.13; pip 25.1.1 and uv 0.10.0 for the local demonstrations; pytest 9.0.2.  
**Suggested time:** 4–6 hours of study and guided work, plus independent exercises.

## 1. Purpose, prerequisites and learning outcomes

You have learned to protect data entering a Python application and to scan code and dependencies. There is another boundary before your application even starts: the process that obtains and installs its dependencies. A dependency can execute with the privileges of your application or build job. If that dependency is not the one you intended, otherwise excellent input validation and passing tests may provide little protection.

This lesson teaches how to establish evidence that a dependency is the intended project, from an authorized source, at an approved version, with approved artifact bytes. It also teaches what these checks cannot establish. This is a defensive dependency-selection and verification lesson, not a repeat of the packaging or vulnerability-scanning curriculum.

### 1.1 Readiness check

| Prior knowledge | Entry diagnostic | Revision location |
|---|---|---|
| Modules and environments | Explain why `python -m pip` targets the chosen Python environment | M08 Modules, Packages, Dependencies and Code Quality |
| Dependencies and resolution | Distinguish direct dependency, transitive dependency, requirement and installed version | M08, M22 packaging preview |
| Files, bytes and hashes | Compute a SHA-256 digest of a small file and explain why bytes matter | M07, M14, M15; [17.05](../SC03-Secrets-Cryptography-and-Secure-Configuration/05-secrets-tokens-and-cryptography-basics.md) |
| Boundaries and exceptions | Reject invalid input with explicit exceptions and no unsafe effects | M06; [17.01](../SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/01-untrusted-input-and-injection-risks.md) |
| Tests | Write an independent positive and negative test; use a temporary directory | M09 |
| Security scans | Explain the difference between source-pattern findings and dependency advisories | [17.07](07-static-analysis-with-bandit-and-pip-audit.md) |

If you cannot answer an entry diagnostic, revise that topic before the corresponding practical activity. Previous lessons are prerequisites, not evidence that you have mastered them. The earlier scanner exercise can be read even if actual scanner access remains blocked; record that blocker independently.

### 1.2 Learning objectives

By the end, you should be able to:

1. Map a Python dependency supply chain and identify who can influence each step.
2. Distinguish typosquatting, dependency confusion, account compromise, malicious updates and artifact substitution.
3. Review canonical package names, ownership, repository identity, versions, metadata and source policies.
4. Explain pip and uv index selection, their distinct configuration semantics and residual risks.
5. Distinguish requirement constraints, version pins, lock files, verified hashes, attestations and vulnerability scans.
6. Design a restricted installation workflow with an approved wheelhouse and a complete pinned dependency set.
7. Verify a synthetic dependency manifest and its bytes, including negative cases and fail-closed behavior.
8. Plan a secure update and incident response with evidence, rollback and independent defense.

### 1.3 Study and safety contract

Study theory first; predict the result of the paper exercise; implement the manifest lab; run tests; then execute the separate offline pip demonstration if your approved tool environment is ready. Complete independent exercises before consulting the answer guide. All package names, registry URLs and records used as examples are fictional. Do not search for, register, publish or install lookalike packages. Do not request real private package metadata from external services, test third-party registries, install deliberately vulnerable packages or use real tokens. No production systems are required. A virtual environment isolates Python dependencies but is not a security sandbox. Use an unprivileged user, private temporary working directory, reviewed interpreter and tools, and synthetic artifacts. A missing tool is a blocker, not a reason to disable safeguards.

## 2. Software supply-chain security from first principles

### 2.1 What is being supplied?

Imagine a report generator that depends on a table library. That library depends on a date parser. The report generator's developer did not write the date parser, yet its code may run when a report is generated. A build tool may also execute before either library is installed. Dependencies introduce capabilities and new trust assumptions simultaneously.

| Term | Meaning | Example of what to verify |
|---|---|---|
| Distribution project | Installable package identity registered with an index or another source | The name in distribution metadata |
| Import package | Python module namespace visible after installation | The import name may differ from the distribution name |
| Release | A project version | Version and review approval |
| Artifact | Specific file representing a release | Wheel or source distribution, digest and compatibility |
| Index | Repository service exposing candidate distributions | Authorized origin and authentication |
| Direct dependency | Declared by your application | Explicit dependency list |
| Transitive dependency | Required by another dependency | Full resolved inventory |
| Build dependency | Needed by build backend during preparation | Separate build dependency policy |
| Resolver | Tool that finds compatible candidates for requirements | Candidate source, versions, markers and constraints |
| Wheelhouse | Curated directory of distribution files | Review, immutable storage and complete target set |
| Provenance | Evidence about origin and production of an artifact | Expected repository, workflow and publisher identity |
| Integrity | Evidence that bytes match an expected value | Independently approved SHA-256 digest |
| SBOM | Inventory of software components and their relationships | Compare with resolved and deployed artifacts |
| Attestation | Signed statement about an artifact or its creation | Verify subject digest, issuer, identity and policy |

A repository containing source code is not the same entity as a package index. A metadata link to a repository is a claim, not proof that the downloaded wheel was built from that repository. Similarly, an import name can be provided by more than one distribution; use distribution metadata, not an import name alone, to identify a dependency.

### 2.2 Follow the trust boundaries

```text
Developer / AI suggestion / dependency change
        | untrusted or not yet approved requirement
        v
Review exact distribution name and ownership
        | approved requirement + source policy
        v
Resolver ----> index metadata / candidate distributions
        | selected complete dependency graph
        v
Review lock + provenance + advisory evidence
        | approved hashes and artifacts
        v
Curated wheelhouse / immutable artifact repository
        | verify at installation boundary
        v
Isolated build or runtime environment
        | tests + deployed inventory + operational review
        v
Production release
```

At every arrow, ask: Who controls the data? Who can change the configuration? Which identity is allowed to publish? Which filesystem locations and credentials can the next component access? What if this check fails? A dependency review that happens only after installation may already be too late for some threats.

### 2.3 Threats, assets and evidence

Assets include application code, build credentials, model weights, customer data, release artifacts, private package names, deployment identity and service availability. Actors include intended maintainers, compromised accounts, careless contributors, malicious packages and unreviewed automation. The following risk register is illustrative; priorities depend on your environment.

| ID | Threat and possible effect | Primary control | Evidence | Residual risk |
|---|---|---|---|---|
| T1 | Wrong project name; unexpected code | Exact canonical identity allowlist | Name rejection test | Approved project may itself be compromised |
| T2 | Internal project resolved from public source | Origin binding, filtered repository | Origin mismatch rejected | Index label may be forged without authenticated acquisition |
| T3 | Unreviewed version introduced | Reviewed pins and full inventory | Version and missing package tests | Vulnerabilities can exist in pinned releases |
| T4 | Artifact changed after approval | Independent expected hash | Wrong bytes and pip negative test | Hash does not determine goodness of approved bytes |
| T5 | Build backend executes unexpected code | Reviewed wheel-only deployment, isolated builds | Source builds refused by deployment policy | Wheel code may run later, build environment still needs protection |
| T6 | Maintainer or CI identity compromised | Publisher review, attestations, least privilege | Identity and workflow review record | Valid identity can publish harmful code |
| T7 | Unreviewed transitive dependency | Complete target-specific graph | Inventory completeness and lock diff | Dependencies may be conditionally loaded outside this target |
| T8 | Audit skips or stale results mistaken for clean | Scope and freshness checks, fail closed | Scan report with skips reviewed | Unknown vulnerabilities or malicious behavior not detected |

Threat modelling here is not an attack simulation. A fictional collision in a table is sufficient to understand the risk. Do not reproduce it on a real index. Formal threat modelling is covered in 17.08.

## 3. Package identity, typosquatting and dependency confusion

### 3.1 Canonical name versus visual resemblance

Python distribution names use ASCII letters, digits and selected punctuation. For comparison, packaging tools normalize case and collapse runs of hyphens, underscores and periods into one hyphen. `Lesson_Internal`, `lesson.internal` and `lesson--internal` compare as `lesson-internal`. These are not three separate trusted identities. On the other hand, `lesson-internel` is a different name. The lab uses a stricter maximum length than the general packaging standard.

Do not make spelling correction automatic at a trust boundary. A similarity score is a warning for human review, not evidence that two names are the same project. Do not infer legitimacy from popularity, the number of downloads, a familiar logo or a README. Compare the exact canonical project identity to an independently approved record.

### 3.2 Typosquatting

Typosquatting is the use of a confusingly similar name to induce unintended selection. For example, on a fictional review sheet, a developer intended `lesson-internal` but an AI-generated requirement says `lesson-internel`. The error can originate from a keyboard typo, copied code, documentation or a hallucinated dependency name. The solution is to check the name before any resolution, not download the suspect project to investigate it.

Defensive workflow:

1. Identify the functionality genuinely required; prefer a dependency already approved if suitable.
2. Locate the official project documentation independently from the suggestion.
3. Compare canonical names, the repository and publisher to trusted records.
4. Review project history, license, build metadata, dependency changes and release expectations.
5. Approve the exact identity and origin or stop. Never silently correct a suspected typo and install it.

A similar-looking package may be an entirely legitimate unrelated project. Report uncertainty rather than labelling it malicious without evidence.

### 3.3 Dependency confusion

Dependency confusion arises when a resolver can select a package from an unintended source for a name that should belong to another source. A company may own an internal project name within its private registry but that does not automatically reserve the name in a public registry. Both registries can provide candidates for the same normalized name. An incorrectly configured acquisition workflow can select the wrong origin.

Consider the following **paper-only** candidate table. No real registry exists in this exercise.

| Candidate | Version | Fictional origin | Intended use |
|---|---|---|---|
| lesson-internal | 1.2.0 | internal | Approved internal component |
| lesson-internal | 9.0.0 | public | Not approved for this identity |
| lesson-helper | 2.0.0 | curated | Approved external component |
| lesson-internel | 1.2.0 | public | Not an approved identity |

For an unconstrained request for `lesson-internal`, a policy that combines all candidates and prefers the highest suitable version could select the public candidate. This is a simplified example, not a complete resolver model. Compatibility tags, version specifiers, markers, yanked releases, dependency relationships and other selection rules affect real resolution. If only the internal origin is authorized, the public candidate must be excluded even if its version satisfies the requirements. If the internal source is unavailable, fail the operation; do not silently switch origins. The typo case is rejected before resolving any candidate.

A version pin is not an origin restriction. If two indexes contain the same name and approved version, the pin alone cannot decide which bytes you meant. A separately approved digest narrows the acceptable artifact bytes but does not itself prove who published them.

### 3.4 Other supply-chain failure modes

| Risk | How it differs | Defensive response |
|---|---|---|
| Malicious dependency | Intentionally harmful code inside a chosen distribution | Review necessity, provenance, content and privileges |
| Compromised maintainer | Existing legitimate identity publishes an unexpected update | Publisher identity, change review, release verification, monitor incidents |
| Compromised build system | Artifact differs from intended source due to build-time changes | Controlled build environment, provenance verification, reproducible build where feasible |
| Vulnerable dependency | Legitimate code has a security defect | Advisory review and corrective update |
| Artifact substitution | Downloaded bytes differ from approved bytes | Verify expected digest before use |
| Stale approved release | Previously reviewed version no longer acceptable | Expiring evidence, monitoring and change review |

Multiple risks can coexist. A malicious package need not have a known CVE. A known vulnerability does not mean its maintainer is malicious. Learn to distinguish evidence about origin, integrity, behavior and known weaknesses.

## 4. Trusted indexes and tool-specific resolution

### 4.1 Public, private and curated sources

A public index makes packages available broadly. A private index restricts access and can host internal distributions. A curated proxy or repository may fetch or store approved external artifacts; it must enforce namespace and upstream policies rather than simply forwarding every missing name to a public registry.

A practical organization can use a single controlled acquisition source with explicit rules: internal names resolve only to internal releases; external names come only from reviewed upstream artifacts; unknown names are denied. Package acquisition happens in a restricted environment, separate from production installation. Authentication protects access to the service, not the correctness of every distribution inside it.

Use TLS with certificate validation, approved trust roots, least-privilege read credentials, separation of publish credentials and audit records. Do not embed credentials in source-controlled URLs, requirements files, logs or screenshots. Do not disable certificate validation to solve connectivity issues. If a source is unavailable or credentials are rejected, diagnose that error and stop rather than selecting an unapproved fallback.

### 4.2 pip's candidate selection

pip considers candidates from its configured search locations, including indexes and additional file locations. Listing a private index before a public one does not create an authoritative per-package priority rule. `--extra-index-url` adds another location to the search, not a safe fallback guarantee. Do not mix internal and public sources this way when policy requires origin separation.

The preferred deployment pattern in this lesson uses one already vetted local wheelhouse. The following commands are functional examples **for a reviewed complete lock and wheelhouse only**. They are not instructions to connect to a real index or to install the fictional names.

```bash
python -m pip --version
python -m pip install --no-index --find-links=wheelhouse --only-binary=:all: --require-hashes -r locked.txt
python -m pip check
```

- `--no-index`: prevents package-index lookup. It is not a universal network sandbox; direct URL requirements and other configured inputs need separate controls.
- `--find-links`: makes specified artifacts discoverable. Use an approved local directory, not an unreviewed HTML URL or extra file locations.
- `--only-binary=:all:`: requires binary distributions rather than source distributions for resolution. Wheels are still executable-code containers and can contain native code or startup-related files.
- `--require-hashes`: requires a complete hashed set of pinned requirements in this workflow.
- `pip check`: checks dependency metadata consistency in the installed environment; it does not scan for malware or verify origin.

Before running installation, inspect all requirements and nested requirement/constraint files, configuration and environment. Reject direct URLs, VCS requirements, editable installs and unapproved local paths in a wheel-only deployment policy. Do not append arbitrary flags from a user input. A dry run can still resolve dependencies and prepare metadata; do not use dry-run on untrusted build inputs. A virtual environment is not a sandbox.

### 4.3 uv's index strategy

uv uses `first-index` by default: it constrains the candidate set for a name to the first applicable index containing that name. This helps avoid combining competing same-name candidates. It does not imply the first index is trustworthy; if an internal name is absent, an unpinned request can still be considered against subsequent sources. Explicit origin pinning and correct transitive coverage remain important.

The following **illustrative, non-executable configuration** uses reserved `.invalid` domains. It is a design example only, not a runnable project. Never resolve these fictional names against public infrastructure.

```toml
[project]
name = "lesson-application"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = ["lesson-internal==1.2.0", "lesson-helper==2.0.0"]

[tool.uv.sources]
lesson-internal = { index = "internal" }

[[tool.uv.index]]
name = "internal"
url = "https://internal.example.invalid/simple/"
explicit = true

[[tool.uv.index]]
name = "curated"
url = "https://curated.example.invalid/simple/"
default = true
```

`explicit = true` restricts the named index to explicitly assigned packages; `default = true` replaces the ordinary default index with the curated source. These source declarations belong to uv project configuration and are not universal metadata that every installer enforces. Review all internal transitives as well; the explicit assignment of one package does not automatically assign its entire dependency graph. The curated repository must reject internal names and disallowed upstream forwarding. Any real equivalent needs controlled authentication, URL review, egress policy and verified tool configuration. Command-line or environment overrides may affect selection; inspect the effective configuration rather than trusting a single file.

| Strategy | Meaning | Policy consideration |
|---|---|---|
| uv `first-index` | Restrict to first index with the package | Default defensive selection, not full provenance |
| uv `unsafe-first-match` | Prefer first index with a compatible candidate | Can cross origin boundaries if earlier candidates are incompatible |
| uv `unsafe-best-match` | Consider candidate versions across indexes | Similar in spirit to combined-source selection; avoid for mixed trust domains |
| pip multi-location selection | Evaluate candidates across configured locations | Do not treat location ordering as origin enforcement |

A locked uv project typically uses `uv lock --check` to check lock freshness and `uv sync --locked` to disallow lock updates during synchronization. These may access indexes or build packages depending on the project and settings. `--offline` limits uv to local data/cache; it does not make cache contents trustworthy. Use `uv lock --help` and `uv sync --help` for the installed version, not an AI-generated assumption. The lab verifies help output only, not actual uv resolver behavior.

### 4.4 Decision exercise: no network needed

Using the table in §3.3, write the allowed origin for each name. Then cross out candidates that violate the policy **before** considering version. If the only internal candidate is unavailable, the correct result is BLOCKED. If a transitive name is missing from the approved inventory, the result is also BLOCKED until reviewed. Explain why the superficially convenient behavior of continuing with a public candidate is unacceptable. This ordering is a design requirement, not a claim about every resolver's internal algorithm.

## 5. Pins, lockfiles, integrity and provenance

### 5.1 Constraints versus locks

A requirement expresses compatibility (`>=1.2,<2`, for example); a pin selects a version (`==1.2.0`). A lock records a resolution, often including dependency graph, markers, artifact URLs and digests. Actual fields differ by format and tool. A `requirements.txt` is not automatically a lock, and a snapshot of installed packages alone does not document which origin was approved. `uv.lock` is uv-specific; `pylock.toml` is a standardized lockfile specification. Review tool support and target platform before deployment. A lock generated against untrusted sources can faithfully reproduce the wrong result.

Environment markers, extras, platform-specific wheels, Python compatibility and architecture affect the installed graph. For instance, a CPU-only Linux wheel and a native Windows wheel can share a version but have different bytes and compatibility. An approved set for one target is not automatically valid for another. Review the full graph per supported target, including build dependencies when builds are allowed. Distinguish a lock's inventory from the final installed environment; compare deployment evidence rather than assuming the two match.

A fictional hashed requirements excerpt (illustrative, intentionally non-runnable until real approved wheel digests are obtained):

```text
lesson-internal==1.2.0 --hash=sha256:<reviewed-wheel-digest>
lesson-helper==2.0.0 --hash=sha256:<reviewed-wheel-digest>
```

A real SHA-256 digest has 64 hexadecimal characters. Multiple reviewed artifacts for the same version may require multiple approved digests. Never use placeholders in a real installation, automatically accept the hash from a failed download, or generate a lock and approve it in the same untrusted process. Review changes in a separate approval step.

### 5.2 How SHA-256 verification works

Compute a digest of the artifact bytes and compare it with a digest obtained from an independently approved record. A hash is a fixed-size fingerprint: changes in bytes normally yield a different digest. SHA-256 produces 256 bits = 32 bytes = 64 hexadecimal digits. In the lab the reference bytes `hello` yield `2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824`. The expected digest is public and need not be compared in constant time for this use; it is not a password or bearer secret. An attacker who can modify both the artifact and the expected hash defeats this control. Protect the approval record and artifact handoff separately.

For a file of N bytes, reading and hashing requires O(N) work. Streaming in chunks of B bytes can use O(B) extra memory (plus constant hash state). This is preferable for large ML wheels; the teaching lab uses a 64-byte limit and a bounded read to keep the exercise small. With 100 MB/s illustrative read throughput, a 500 MB artifact takes at least about five seconds to read at that rate; actual hashing and I/O may differ. This is an arithmetic example, not a benchmark.

A digest says nothing about the code's behavior. A malicious artifact can have a perfectly valid hash. Verify its expected identity, source and approval before considering a matching digest meaningful.

### 5.3 Provenance, publishing identity and attestations

Provenance evidence describes how an artifact came to exist. A digital attestation can bind a digest to a claimed identity and a signed statement; verification must check the identity, issuer and statement against your policy. For example, an organization might require a particular reviewed repository and CI workflow for an internal package. A valid signature from a different workflow does not meet that rule. PyPI supports distribution attestations and Trusted Publishing; these help establish specific publishing claims, not universal safety. A valid attestation can accompany harmful code if the authorized identity or its workflow is compromised.

Review the repository's actual release tag and build workflow, project maintainers, organization ownership, historical changes, license and metadata, rather than blindly relying on a badge or project URL. Prefer independently verifiable provenance and record which artifact digest and policy were verified. No cryptographic attestation is generated or verified by the lab; its origin strings are synthetic labels.

### 5.4 Builds and installation are different trust boundaries

Source distributions may require build backends to run code to prepare metadata or build a wheel. Build isolation manages dependencies for the build, not security privileges. Build requirements themselves are part of the supply chain. For routine deployment, prefer reviewed wheels prepared in controlled build environments; avoid letting production jobs fetch source or run arbitrary builds. If a source build is required, use a dedicated restricted environment without production credentials, reviewed toolchain and build dependencies, bounded resources, approved network access and artifact review before promotion.

Wheels remove the need to run a package's build backend during normal wheel installation, but do not eliminate execution risks. Imported modules and native extensions can execute code; certain installed configuration files can affect Python startup. Do not import an unknown distribution to learn whether it is safe. Review artifact contents in a controlled environment without executing them; decompression and parsing need limits too. The safe local dry-run exercise generates a benign wheel from your own code and does not install it.

### 5.5 Review, audit and update workflow

| Gate | Question | Evidence needed |
|---|---|---|
| Requirement | Is this functionality and project needed? | Justification, owner and exact name |
| Acquisition | Is this origin authorized for this identity? | Source policy, authenticated acquisition record |
| Resolution | Is this exact complete graph approved for the target? | Lock diff, version and marker review |
| Integrity | Are these the approved bytes? | Independent digest and verification results |
| Provenance | Who produced/published the artifact? | Identity, repository, workflow or verified attestation |
| Vulnerabilities | Are known advisories and skips understood? | Scoped, fresh pip-audit evidence and triage |
| Behavior | Does the updated application still satisfy contracts? | Unit, integration and relevant security tests |
| Release | Can deployment and recovery be controlled? | Immutable artifacts, approval and rollback plan |

Bandit examines selected source-code patterns; pip-audit checks known advisories for a Python dependency inventory. Neither establishes artifact provenance or detects all malicious packages. For a reviewed, fully pinned requirements file, pip-audit's documented `--no-deps` mode can avoid resolving dependencies if the complete inventory is already supplied. Use only approved access and an approved tool version; audit data may disclose internal names and versions. `--strict` addresses collection failures, but a successful run still requires reviewing skipped or unsupported packages and advisory freshness. See 17.07 for actual commands and tool-acquisition requirements. Do not claim an audit succeeded if the tool is missing.

Plan an update on a separate branch: identify the reason, compare old/new versions and graphs, review provenance and release notes, acquire new artifacts in the restricted environment, verify approved hashes, audit the exact target inventory, test in a clean environment, review lock changes, release gradually if appropriate, and retain a known-good rollback artifact. Rollback is not automatic permission to reintroduce an unsafe version; check its security disposition. If compromise is suspected, stop promotion, isolate affected jobs, preserve evidence, notify owners, rotate/revoke exposed credentials if needed, rebuild from vetted inputs and investigate deployed impact. Never simply change a hash to silence a mismatch.

## 6. Guided practical — offline dependency evidence gate

### 6.1 Problem, contracts and setup

**Difficulty:** intermediate, after M09 and the preceding secure-coding lessons. **Goal:** implement a read-only gate that rejects an unapproved inventory or changed artifact before a separate acquisition/deployment process could consider it. It never installs packages and never contacts an index. This is a restricted teaching manifest, not a parser for pip requirements, uv.lock, PEP 440 version expressions or pylock.toml. It assumes one target environment and two already approved records (one direct internal component and one approved transitive helper). A separate trusted policy defines the complete expected inventory. The provided policy is an example of the output of human review; the gate itself cannot establish that review occurred.

Create a private directory outside the curriculum tree, with this lab layout:

```text
supply-lab/
├── supply_gate.py
├── test_supply_gate.py
└── offline_pip_lab.py
```

Use an approved Python 3.13 virtual environment with pytest installed from your approved artifact source. Run `python --version`, `python -m pip --version`, `python -m pytest --version`, and, if available, `uv --version`. Record versions. No additional dependencies are needed for the gate. If pytest is unavailable, use the approved M08 setup workflow; do not fetch unknown packages or change the global Python environment. The pip lab uses a known local pip installation; its precise error-text checks are scoped to pip 25.1.1 on Linux. For other platforms treat that lab as pending until ported and verified.

**Input:** already-read UTF-8 JSON bytes, at most 4,096 bytes. Each record contains exactly `name`, `version`, `origin`, `artifact`, `sha256` (all strings). One to eight records; the trusted policy requires exactly the two known normalized names. Versions and origins are exact approved strings, not computed comparisons. Artifact names are fixed policy-selected basenames. The artifact root must be an existing, privately controlled stable directory with no hostile concurrent writers. The manifest does not control the root. Artifacts are inert byte files, each at most 64 bytes.

**Output:** a sorted tuple of approved normalized names when every metadata and byte check succeeds. Otherwise `ReviewError` with a fixed diagnostic code. No partial success result. No installation, subprocess, network, writes or deletion in the gate. Invariant: a result is returned only if the full expected inventory is present and each selected artifact matches the independently approved digest. The result is evidence of the restricted checks, not production deployment authorization. Do not feed arbitrary public manifest paths to this function. The raw byte limit applies after bytes have been supplied; an actual file/network adapter must enforce a bounded read before allocating them, as in 17.10.

| Acceptance ID | Requirement | Independent evidence |
|---|---|---|
| A12-01 | Normalize valid equivalent names; reject malformed or unknown names | Normalization and spelling tests |
| A12-02 | Require exact approved version and source | Metadata rejection tests, zero artifact reads |
| A12-03 | Reject invalid/missing/duplicate inventory records | JSON and shape tests |
| A12-04 | Require fixed artifact names and independently approved digests | Wrong path/hash metadata tests |
| A12-05 | Verify actual bytes, reject missing/changed/oversized/symlink files | Real temporary file tests |
| A12-06 | Fail safely without modifying files; stable errors | State and I/O failure tests |
| A12-07 | Demonstrate actual pip hash enforcement on one own benign wheel | Good and wrong-hash dry-run statuses and reason |
| A12-08 | Document what remains unverified | Scope, source policy, separate audit/attestation and deployment review |

### 6.2 Implementation

Before copying the code, sketch two stages: (1) parse and validate the entire manifest against policy; (2) read only fixed artifacts and hash the bytes. Why validate all metadata before any artifact access? A record later in the inventory could invalidate the whole operation. Early validation limits unnecessary effects and work. Do not generate the expected digest from whatever file is supplied. For this lab the independent reference bytes are exactly `hello` and `world`, with no newline. The policy digests are fixed, rather than supplied by the untrusted manifest.

Save the following as `supply_gate.py`.

```python
"""Offline review of a restricted, single-environment synthetic manifest."""
import hashlib
import json
import re
from dataclasses import dataclass
from pathlib import Path
from types import MappingProxyType

MAX_MANIFEST = 4096
MAX_ARTIFACT = 64
MAX_PACKAGES = 8
NAME = re.compile(r'[A-Za-z0-9](?:[A-Za-z0-9._-]{0,62}[A-Za-z0-9])?')
HEX = re.compile(r'[0-9a-f]{64}')


class ReviewError(ValueError):
    """Stable diagnostic code; never include raw manifest data."""


@dataclass(frozen=True)
class Approved:
    version: str
    origin: str
    artifact: str
    digest: str


# Independently reviewed reference bytes: b'hello', b'world'. These are
# inert files, not Python packages, wheels, signatures or real indexes.
POLICY = MappingProxyType({
    'lesson-internal': Approved('1.2.0', 'internal', 'internal.bin',
        '2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824'),
    'lesson-helper': Approved('2.0.0', 'curated', 'helper.bin',
        '486ea46224d1bb4fb680f34f7c9ad96a8f24ec88be73ea8e5a6c65260e9cb8a7'),
})


def canonical_name(value: object) -> str:
    if type(value) is not str or len(value) > 64 or not NAME.fullmatch(value):
        raise ReviewError('INVALID_NAME')
    return re.sub(r'[-_.]+', '-', value).lower()


def _unique_object(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ReviewError('DUPLICATE_KEY')
        result[key] = value
    return result


def _reject_constant(_):
    raise ReviewError('INVALID_JSON')


def parse_manifest(raw: bytes) -> list[dict]:
    if type(raw) is not bytes or len(raw) > MAX_MANIFEST:
        raise ReviewError('MANIFEST_SIZE_OR_TYPE')
    try:
        records = json.loads(raw.decode('utf-8'), object_pairs_hook=_unique_object,
                             parse_constant=_reject_constant)
    except ReviewError:
        raise
    except (ValueError, RecursionError) as exc:
        raise ReviewError('INVALID_JSON') from None
    if type(records) is not list or not 1 <= len(records) <= MAX_PACKAGES:
        raise ReviewError('MANIFEST_SHAPE')
    return records


def validate_manifest(raw: bytes) -> tuple[str, ...]:
    records = parse_manifest(raw)
    seen = set()
    for row in records:
        if type(row) is not dict or set(row) != {'name','version','origin','artifact','sha256'}:
            raise ReviewError('RECORD_SHAPE')
        name = canonical_name(row['name'])
        if name in seen:
            raise ReviewError('DUPLICATE_PACKAGE')
        if name not in POLICY:
            raise ReviewError('UNKNOWN_PACKAGE')
        approved = POLICY[name]
        for key, expected, error in (
            ('version', approved.version, 'UNAPPROVED_VERSION'),
            ('origin', approved.origin, 'UNAPPROVED_ORIGIN'),
            ('artifact', approved.artifact, 'UNAPPROVED_ARTIFACT'),
        ):
            if type(row[key]) is not str or row[key] != expected:
                raise ReviewError(error)
        digest = row['sha256']
        if type(digest) is not str or not HEX.fullmatch(digest) or digest != approved.digest:
            raise ReviewError('UNAPPROVED_DIGEST')
        seen.add(name)
    if seen != set(POLICY):
        raise ReviewError('INCOMPLETE_INVENTORY')
    return tuple(sorted(seen))


def verify_artifact(root: Path, approved: Approved) -> None:
    # Private, stable, caller-controlled directory; no hostile concurrent writers.
    # Filename comes exclusively from trusted policy, never from manifest text.
    try:
        path = root / approved.artifact
        if path.is_symlink() or not path.is_file():
            raise ReviewError('ARTIFACT_UNAVAILABLE')
        with path.open('rb') as handle:
            data = handle.read(MAX_ARTIFACT + 1)
    except OSError:
        raise ReviewError('ARTIFACT_UNAVAILABLE') from None
    if len(data) > MAX_ARTIFACT:
        raise ReviewError('ARTIFACT_TOO_LARGE')
    if hashlib.sha256(data).hexdigest() != approved.digest:
        raise ReviewError('ARTIFACT_HASH_MISMATCH')


def review(raw: bytes, root: Path) -> tuple[str, ...]:
    names = validate_manifest(raw)  # all policy checks before artifact reads
    for name in names:
        verify_artifact(root, POLICY[name])
    return names  # evidence only; never returns permission to install
```

### 6.3 Walk through the code and predict behavior

`canonical_name` first checks exact type, length and full ASCII pattern. `re.sub` then collapses allowed punctuation runs. `type(value) is str` deliberately rejects other Python objects in this restricted interface. `MappingProxyType` makes the policy mapping read-only through that reference, and the frozen dataclass prevents ordinary field mutation. This is not an authorization boundary against arbitrary Python code running in the same process. The policy is trusted because of how it is constructed and controlled, not because it uses these types.

`json.loads` is configured to reject duplicate keys (including keys that become identical after decoding) and nonstandard constants. Standard JSON does not allow NaN or Infinity. The gate does not accept arbitrary object reconstruction hooks; the hook here constructs an ordinary dictionary with explicit duplicate rejection. A byte cap, shape checks and caught recursion failures are not a hard parser-depth or CPU budget. Production systems may need a bounded streaming parser or isolation.

Trace a successful call: JSON becomes a list; first record `Lesson_Internal` becomes `lesson-internal`; approved version, origin, filename and digest are compared independently; the second record completes the expected set; the tuple sorts to `('lesson-helper', 'lesson-internal')`; `helper.bin` is read with a 65-byte cap; `world` hashes correctly; then `internal.bin` is read and checked. No write occurs. A wrong origin raises `UNAPPROVED_ORIGIN` before any file read. An exact allowed filename in an untrusted record is still not used to construct the path; the policy supplies it. If the bytes differ, no successful result is returned even if all metadata matches.

The path checks reject a static symlink and non-file resource; they assume a stable private directory, and do not guarantee protection against races, hostile ancestor directories or hard links. Do not use this code for a shared adversarial wheelhouse. Use controlled ownership, immutable staging, stronger descriptor-based handling where appropriate and a separate check at actual consumption. A successful review of a file at one moment does not prove its bytes at later installation. Review 17.03 for TOCTOU.

**Complexity:** with L manifest bytes, P records and A total bytes read from approved artifacts, parsing and checks are roughly O(L + P + A), plus O(P log P) for sorting the approved names (average dictionary/set lookup assumptions). Memory is O(L + P + B), B the maximum buffered artifact size; Python object overhead is additional. Here all input and artifact sizes are deliberately small. These are algorithmic estimates, not measurements. A large real lock may use different data structures and streamed hashing.

### 6.4 Automated verification

Write tests from the acceptance table before changing the implementation. Fixtures create real inert files under pytest's temporary directory. Expected metadata and hashes are independent constants, not generated by reading `gate.POLICY`. Tests that mock `verify_artifact` only check that invalid metadata is rejected before I/O; actual hash behavior is tested separately with real files. `pytest.raises` checks a narrow call and stable error code. Use a specific error, not a broad catch that might pass because of an unrelated bug.

Save as `test_supply_gate.py`.

```python
import json
from unittest.mock import Mock

import pytest
import supply_gate as gate

# Independent fixtures: do not generate expected values from gate.POLICY.
ROWS = [
    dict(name='Lesson_Internal', version='1.2.0', origin='internal',
         artifact='internal.bin', sha256='2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824'),
    dict(name='lesson-helper', version='2.0.0', origin='curated',
         artifact='helper.bin', sha256='486ea46224d1bb4fb680f34f7c9ad96a8f24ec88be73ea8e5a6c65260e9cb8a7'),
]


def manifest(rows=ROWS):
    return json.dumps(rows).encode('utf-8')


@pytest.fixture
def store(tmp_path):
    (tmp_path / 'internal.bin').write_bytes(b'hello')
    (tmp_path / 'helper.bin').write_bytes(b'world')
    return tmp_path


@pytest.mark.parametrize('spelling', ['Lesson_Internal', 'LESSON.INTERNAL', 'lesson--internal', 'lesson-internal'])
def test_normalization(spelling):
    assert gate.canonical_name(spelling) == 'lesson-internal'


@pytest.mark.parametrize('name', ['', '-lesson', 'lesson-', 'lesson helper', 'lésson', 'a'*65, None, 7, True, 'lesson/helper'])
def test_invalid_names(name):
    with pytest.raises(gate.ReviewError, match='^INVALID_NAME$'):
        gate.canonical_name(name)


def test_valid(store):
    assert gate.review(manifest(), store) == ('lesson-helper', 'lesson-internal')
    assert (store / 'internal.bin').read_bytes() == b'hello'
    assert (store / 'helper.bin').read_bytes() == b'world'


@pytest.mark.parametrize('field,value,code', [
    ('name','lesson-internel','UNKNOWN_PACKAGE'),
    ('name','unlisted','UNKNOWN_PACKAGE'),
    ('version','9.0.0','UNAPPROVED_VERSION'),
    ('version','>=1.2','UNAPPROVED_VERSION'),
    ('version',1,'UNAPPROVED_VERSION'),
    ('origin','public','UNAPPROVED_ORIGIN'),
    ('origin','curated','UNAPPROVED_ORIGIN'),
    ('origin',None,'UNAPPROVED_ORIGIN'),
    ('artifact','../outside.bin','UNAPPROVED_ARTIFACT'),
    ('artifact','helper.bin','UNAPPROVED_ARTIFACT'),
    ('sha256','0'*64,'UNAPPROVED_DIGEST'),
    ('sha256','f'*63,'UNAPPROVED_DIGEST'),
    ('sha256',None,'UNAPPROVED_DIGEST'),
])
def test_wrong_metadata_never_reads(field,value,code,store,monkeypatch):
    rows = [dict(ROWS[0], **{field:value}), ROWS[1]]
    reader = Mock(side_effect=AssertionError('unexpected artifact read'))
    monkeypatch.setattr(gate,'verify_artifact',reader)
    with pytest.raises(gate.ReviewError, match=f'^{code}$'):
        gate.review(manifest(rows),store)
    reader.assert_not_called()


@pytest.mark.parametrize('rows,code', [
    ([], 'MANIFEST_SHAPE'), ({}, 'MANIFEST_SHAPE'),
    ([{}]*9,'MANIFEST_SHAPE'), ([1],'RECORD_SHAPE'),
    ([dict(ROWS[0], extra=1)],'RECORD_SHAPE'),
    ([{k:v for k,v in ROWS[0].items() if k!='origin'}],'RECORD_SHAPE'),
    ([ROWS[0]],'INCOMPLETE_INVENTORY'),
    ([ROWS[0],dict(ROWS[0], name='lesson.internal')],'DUPLICATE_PACKAGE'),
])
def test_shapes(rows,code):
    with pytest.raises(gate.ReviewError, match=f'^{code}$'):
        gate.validate_manifest(manifest(rows))


@pytest.mark.parametrize('raw,code', [
    (b'not json','INVALID_JSON'), (b'\xff','INVALID_JSON'),
    (b'[NaN]','INVALID_JSON'), (b'[Infinity]','INVALID_JSON'),
    (b'[{"name":"one","name":"two"}]','DUPLICATE_KEY'),
    (b'[{"name":"one","\\u006eame":"two"}]','DUPLICATE_KEY'),
    ('[]','MANIFEST_SIZE_OR_TYPE'), (b' '*4097,'MANIFEST_SIZE_OR_TYPE'),
])
def test_parse_failures(raw,code):
    with pytest.raises(gate.ReviewError, match=f'^{code}$'):
        gate.validate_manifest(raw)


@pytest.mark.parametrize('size',[4095,4096])
def test_manifest_size_boundaries(size):
    raw=manifest()
    assert gate.validate_manifest(raw+b' '*(size-len(raw))) == ('lesson-helper','lesson-internal')


@pytest.mark.parametrize('size,code', [(63,'ARTIFACT_HASH_MISMATCH'),(64,'ARTIFACT_HASH_MISMATCH'),(65,'ARTIFACT_TOO_LARGE')])
def test_artifact_size(store,size,code):
    data=b'x'*size
    (store/'internal.bin').write_bytes(data)
    with pytest.raises(gate.ReviewError, match=f'^{code}$'):
        gate.review(manifest(),store)
    assert (store/'internal.bin').read_bytes()==data


def test_missing(store):
    (store/'helper.bin').unlink()
    with pytest.raises(gate.ReviewError,match='^ARTIFACT_UNAVAILABLE$'):
        gate.review(manifest(),store)
    assert not (store/'helper.bin').exists()


def test_directory(store):
    (store/'helper.bin').unlink()
    (store/'helper.bin').mkdir()
    with pytest.raises(gate.ReviewError,match='^ARTIFACT_UNAVAILABLE$'):
        gate.review(manifest(),store)


def test_symlink(store):
    (store/'helper.bin').unlink()
    try:
        (store/'helper.bin').symlink_to(store/'internal.bin')
    except (OSError, NotImplementedError):
        pytest.skip('symlink creation unavailable on this platform')
    with pytest.raises(gate.ReviewError,match='^ARTIFACT_UNAVAILABLE$'):
        gate.review(manifest(),store)


def test_modified_bytes(store):
    (store/'helper.bin').write_bytes(b'WORLD')
    with pytest.raises(gate.ReviewError,match='^ARTIFACT_HASH_MISMATCH$'):
        gate.review(manifest(),store)


def test_actual_open_error(store,monkeypatch):
    def fail(*args,**kwargs):
        raise PermissionError('synthetic private path')
    monkeypatch.setattr(type(store),'open',fail)
    with pytest.raises(gate.ReviewError,match='^ARTIFACT_UNAVAILABLE$'):
        gate.review(manifest(),store)
```

Run:

```bash
python -m pytest --collect-only -q
python -m pytest -q
```

Expected for this exact suite: 54 collected tests; all pass on the described Linux baseline with symlink support. If a symlink cannot be created, record the skip; it is not a passing symlink verification. Read the test output, inspect the collected names, and explain the independent expected values. To check optimization-mode behavior without relying on test assertions, use the following command in the lab root:

```bash
python -O -c "from supply_gate import validate_manifest, ReviewError; validate_manifest(b'[]')"
```

Expected: nonzero exit and `ReviewError: MANIFEST_SHAPE`. This command intentionally fails; it does not indicate the normal test suite is broken. `assert` is not external input validation.

**Controlled regression exercise:** work only on a disposable copy, preserve a digest of the test file, remove the `origin` comparison tuple from the implementation, and run `python -m pytest -q -k wrong_metadata_never_reads`. The tests with valid-looking versions/hashes but wrong origins must fail. The failure should show that the expected `ReviewError` was not produced or that artifact I/O was attempted. Restore the original code and rerun the full suite. Do not modify tests to make the faulty implementation green. Record actual counts and failure reasons; do not copy expected counts as observed results.

### 6.5 Actual local pip hash-verification demonstration

The previous gate validates inert files, not wheels. This separate exercise checks the documented pip mechanism with an actual, original, harmless local wheel. It constructs a minimal pure-Python distribution whose only code is a constant; no dependency or build backend is invoked. No artifact is uploaded, no public index is accessed, and no package is installed or imported. Wheel construction is deliberately minimal to keep this experiment independent of network and packaging tools; Module 22 owns proper project builds, wheel metadata, reproducibility and publishing.

The lab creates a fresh temporary directory, builds its own wheel archive and writes the expected digest into a requirements file. This digest is computed from **the known locally constructed fixture**, not from an unreviewed external download. It runs pip dry-run with index lookup disabled, a controlled local wheelhouse, binary-only selection and hash enforcement. Then it changes the expected digest to a known incorrect value and checks the failure reason. The subprocess receives a minimal Linux environment and no pip configuration files, uses a fixed executable and argument list, and has a 20-second timeout. The tiny known wheel and controlled pip command bound the intended output by construction, not a general child-output cap. `--dry-run` is not a sandbox; never substitute untrusted source distributions or requirement URLs in this experiment.

Save as `offline_pip_lab.py`.

```python
"""Generate one inert, original wheel and verify pip's offline hash gate.
No external packages are downloaded; no package is installed or imported.
"""
import base64
import csv
import hashlib
import io
import os
from pathlib import Path
import subprocess
import sys
from tempfile import TemporaryDirectory
from zipfile import ZipFile

DIST = 'curriculum_m17_integrity_demo'
VERSION = '1.0.0'


def make_wheel(directory: Path) -> Path:
    """Minimal pure Python wheel for this experiment, not a build tutorial."""
    info = f'{DIST}-{VERSION}.dist-info'
    files = {
        f'{DIST}/__init__.py': b'"""Synthetic teaching fixture."""\nVALUE = 7\n',
        f'{info}/METADATA': (f'Metadata-Version: 2.1\nName: {DIST}\nVersion: {VERSION}\n').encode(),
        f'{info}/WHEEL': b'Wheel-Version: 1.0\nGenerator: curriculum-lab\nRoot-Is-Purelib: true\nTag: py3-none-any\n',
    }
    buffer = io.StringIO(newline='')
    writer = csv.writer(buffer)
    for name, data in files.items():
        digest = base64.urlsafe_b64encode(hashlib.sha256(data).digest()).rstrip(b'=').decode()
        writer.writerow((name, f'sha256={digest}', len(data)))
    writer.writerow((f'{info}/RECORD', '', ''))
    files[f'{info}/RECORD'] = buffer.getvalue().encode()
    path = directory / f'{DIST}-{VERSION}-py3-none-any.whl'
    with ZipFile(path, 'w') as archive:
        for name, data in files.items():
            archive.writestr(name, data)
    return path


def run_lab() -> None:
    # This demonstration is scoped to a controlled Linux lab interpreter.
    # Use an approved pip 25.1.1 environment, not an arbitrary pip executable.
    with TemporaryDirectory(prefix='m17-integrity-') as temp:
        root = Path(temp)
        wheelhouse = root / 'wheelhouse'
        wheelhouse.mkdir()
        wheel = make_wheel(wheelhouse)
        digest = hashlib.sha256(wheel.read_bytes()).hexdigest()
        lock = root / 'locked.txt'
        env = {'PATH': os.defpath, 'PIP_CONFIG_FILE': os.devnull,
               'HOME': str(root), 'TMPDIR': str(root)}
        command = [sys.executable, '-I', '-m', 'pip', '--disable-pip-version-check',
                   '--no-cache-dir', 'install', '--dry-run', '--ignore-installed',
                   '--no-index', '--find-links', str(wheelhouse), '--only-binary=:all:',
                   '--require-hashes', '-r', str(lock)]
        for label, expected, wanted in [('approved', digest, 0), ('wrong-hash', '0'*64, 1)]:
            lock.write_text(f'{DIST}=={VERSION} --hash=sha256:{expected}\n', encoding='utf-8')
            result = subprocess.run(command, cwd=root, env=env, capture_output=True,
                                    text=True, timeout=20, check=False)
            # Match the reason, not just a nonzero exit. Avoid printing raw diagnostics.
            if result.returncode != wanted:
                raise RuntimeError(f'{label}: unexpected pip status')
            if label == 'approved' and 'Would install' not in result.stdout:
                raise RuntimeError('missing dry-run plan')
            if label == 'wrong-hash' and 'DO NOT MATCH THE HASHES' not in result.stderr:
                raise RuntimeError('unexpected rejection reason')
            print(f'{label}: exit={result.returncode}; expected reason verified')


if __name__ == '__main__':
    run_lab()
```

Run `python offline_pip_lab.py` using the approved Linux Python/pip environment. Expected output:

```text
approved: exit=0; expected reason verified
wrong-hash: exit=1; expected reason verified
```

The first subprocess proves that this particular approved fixture was accepted by pip's dry-run planning mechanism. The second proves that pip rejected the same file when the expected digest was wrong. Both check the actual pip result rather than an invented report. No real dependency installation, package execution, publishing, index selection or vulnerability audit is demonstrated. The generated wheel is deleted with its temporary directory. The wheel bytes can differ between runs because ZIP metadata includes timestamps; do not mistake this fixture for a reproducible build. Its within-run hash is correct for the exact generated artifact.

For an independently approved complete real wheelhouse, the deployment command in §4.2 is the next stage after reviewing policy and artifacts; do not execute it against arbitrary examples or unapproved data. In a disposable target environment, verify that all hashes and dependencies are present, compare installed inventory to the reviewed graph, run `pip check` and application tests, and retain evidence. The exercise never installs its wheel; actual deployment testing is an independent follow-up when approval exists.

### 6.6 Reproducibility, debugging and evidence

Record a small evidence packet: interpreter and tool versions, exact files and digests, target environment, command, exit status, observed summary, skips/failures and known limitations. Keep the record free of real credentials, private URLs and sensitive package names. Do not copy an entire environment into a public report. Preserve independent expected values and the test-file digest during a controlled defect test. Distinguish expected output, observed output and conceptual conclusions.

If a test fails, isolate the smallest record or artifact that reproduces it. Inspect normalized name and selected policy record using synthetic values. For example, if a valid name fails, compare `canonical_name('Lesson_Internal')` with the expected `lesson-internal`. If a wrong-origin record passes, check the branch handling the origin field, not the hash code. Reproduce with one changed field, state the hypothesis and write a failing regression before fixing it. If pip rejects the good fixture, inspect version and command configuration; use only the harmless fixture. Do not relax hash checks or enable external indexes. If the wrong-hash run succeeds, treat the experiment as a critical failure and stop. Unexpected error text may indicate a version mismatch; record the actual version and verify the rejection reason before altering the test.

## 7. Engineering design, troubleshooting and industry use

### 7.1 Common failure modes and corrective decisions

| Symptom | Likely explanation | Safe diagnostic / correction |
|---|---|---|
| Unknown project or nearly identical name | Typo, hallucination, unapproved project | Stop before resolution; confirm exact identity with approved documentation |
| Private package not available | Wrong credentials, repository outage or missing release | Check approved source status and authentication; no public fallback |
| Version exists but is not approved | Unexpected update or incomplete review | Compare lock diff, validate origin and approval |
| Matching version but hash mismatch | Wrong wheel, changed bytes, stale approval or corruption | Quarantine, confirm artifact and expected digest independently |
| No matching distribution | Wrong platform/Python tags or missing curated wheel | Review target compatibility and acquire the correct approved artifact |
| Missing hash for a transitive dependency | Incomplete pinned inventory | Resolve and review full graph in approved acquisition environment |
| Build process runs unexpectedly | A source distribution or build input was selected | Stop; check wheel-only and build policies |
| Audit returns skips | Unsupported or private packages, collection problems | Inspect scope and use approved alternative evidence; do not mark clean |
| CI green despite changed dependency | Gate not required, wrong inventory, stale result or ignored exit | Require actual status, exact artifact digest and deployed inventory |
| pip dry-run fails for unexpected reason | Tool/version/config mismatch | Reproduce using local fixture, inspect exact failure; no security bypass |

For each failure distinguish availability from security. A safe refusal is intentional; an unavailable approved source can delay release, but an unapproved fallback changes the trust contract. A lock diff that looks small can include significant risk, particularly new native extensions or build dependencies. Review the graph, not just the top-level requirement.

### 7.2 Trade-offs and design choices

- **Strict per-package origin policy vs developer convenience:** strict policy requires review of each new dependency and slows experimentation; it reduces ambiguity and makes unexpected changes visible. Separate experimentation environments from release pipelines.
- **Pinned builds vs updates:** pinned artifacts improve reproducibility, but stale dependencies accumulate security debt. Schedule review and controlled upgrades rather than freezing indefinitely or blindly updating everything.
- **Wheel-only deployment vs compatibility:** a wheel may not exist for every platform or Python release. Build in a dedicated controlled environment where necessary, then promote the vetted artifact. Do not silently fall back to source builds in production.
- **Central curated repository vs direct sources:** central enforcement can simplify namespace policy and monitoring but creates availability and operational responsibilities. Restrict upstream forwarding and ensure recovery plans; a compromised repository is still a risk.
- **Hash verification vs provenance verification:** hashing is cheap and deterministic relative to artifact size; verifying publisher identity and build claims takes more process and trust infrastructure. Both answer different questions. Neither replaces application tests or advisories.
- **Fail closed vs release urgency:** if a gate is missing evidence, block promotion or follow an explicit reviewed exception with owner, reason, scope, compensating controls and expiry. Do not conceal missing evidence as a successful check.

### 7.3 Example applications

| Engineering discipline | Supply-chain risk | Application of the lesson |
|---|---|---|
| Software/backend | Unintended web or auth library | Approved graph, source policy, integration security tests |
| Data engineering | Connector with broad database privileges | Reviewed connectors and build artifacts; least-privilege job identity |
| DevOps/SRE | Build job has deployment credentials | Separate acquisition from deployment, immutable artifact promotion, required gates |
| ML engineering | Native numerical wheels, model tooling and GPU compatibility | Target-specific approved wheels, hash and provenance checks; model artifacts have separate trust boundaries |
| MLOps | Training and serving environments diverge | Record exact graph and runtime image, retest model contracts on upgrades |
| GenAI | AI SDK suggestion contains a plausible but wrong name | Verify exact project independently; constrain tool permissions and secret access |
| Agent engineering | Agent suggests installing packages automatically | Require approved action and policy validation before package acquisition; no automatic installs from model output |
| AI infrastructure | Large accelerator libraries and container dependencies | Review binary compatibility, staged provenance, separate OS/container inventories and artifact caching |

Python-only auditing does not cover every native component, container layer, firmware, model checkpoint or operating system package. Apply analogous inventory and provenance principles in later disciplines with the appropriate tools. Do not treat a safe Python dependency graph as proof that the whole AI stack is safe.

## 8. Independent practical exercises

Use the same Python 3.13 lab baseline, pytest, private temporary directories and synthetic fixtures for all exercises. Each exercise is a learner task, not an already implemented or verified deliverable. Create a separate disposable folder per exercise, keep code and tests separate, record commands and actual outcomes, and clean up temporary resources. Do not install any external package to solve these tasks. The optional real scanner check follows the approved 17.07 workflow only if available. Common submission: README with constraints, source and tests, actual test output, security reasoning, residual risks, and a short no-AI defense. All checks must be independent of the implementation being tested.

### Exercise 1 — Exact identity inventory (beginner/intermediate)

**Theory:** §§2–3; prerequisite: string methods, regex and dictionaries. **Problem:** implement `review_names(raw: list[object], allowed: set[str]) -> tuple[str, ...]` for a fictional registry. Accept at most eight names, each at most 64 characters, with the lab's valid name grammar. Reject unknown or normalized duplicate names, wrong types and missing required names; return sorted canonical names only on full inventory match. Treat `allowed` as trusted canonical names. No I/O. Example: `['Lesson_Internal','lesson-helper']` against the two approved canonical names returns `('lesson-helper','lesson-internal')`; `['lesson-internal','lesson.internal']` rejects as duplicate. Do not autocorrect typo candidates.

**Work:** create `names.py` and `test_names.py`; write a table of expected outcomes, implement validation, then test. Hint 1: separate syntax from identity; hint 2: use a set for seen normalized names. Include empty input, invalid types, punctuation aliases, case, misspelling, 64/65 character boundaries, eight/nine entries, and an independently specified missing required name. Raise stable `ValueError` codes. Show one controlled defect (e.g. duplicate detection after deduplication) with failing regression, restore and rerun. Acceptance: complete approved names only, exact aliases handled without collision acceptance, no writes or network, stable rejection. Explain complexity and why fuzzy matching is not authorization.

### Exercise 2 — Fictional index policy matrix (intermediate)

**Theory:** §4; prerequisite: collections and test design. **Problem:** create `policy_matrix.py` and tests for a **policy evaluator**, not a package resolver. Input: at most 12 already-listed candidate records containing a canonical name, approved-version string and origin label; trusted mapping from names to allowed origin and version. Output: an approved record for each expected identity or a stable blocked reason. Reject duplicates of an approved tuple rather than choosing arbitrarily; ignore unapproved candidates but fail if no approved one exists. No URL parsing or network; use labels only. A candidate set with internal `1.2.0` and public `9.0.0` should choose internal `1.2.0`; public-only must block. Include a same-version wrong-origin case and transitive internal missing case. A malformed record must reject the whole input, not be silently ignored.

**Work:** define schema, write a manual decision table, implement filters and tests. Hint: filter by trusted origin before evaluating exact version. Do not implement PEP 440 or emulate real pip/uv. Test input size, unsupported origin labels, missing approval, duplicate tuple and all valid names. Debug one wrong-origin selection using a minimal table. Acceptance: no policy fallback, no side effects, complete approved set, independent expected outputs. Write a paper comparison of pip multi-location and uv first-index; label it conceptual, not empirical resolver evidence.

### Exercise 3 — Streamed integrity verification (intermediate/advanced)

**Theory:** §5 and 17.03/.10; prerequisite: binary files, context managers, hashes. **Problem:** implement `check_bytes(stream, expected_digest: str, max_bytes: int) -> int` in `integrity.py`. Read in chunks of at most 16 bytes with a total budget at most 128 bytes; detect overflow using at most one additional byte; handle short reads and EOF; reject invalid digest, nonpositive limit, wrong byte type and simulated I/O failure. Caller owns the stream; do not close it. Return number of bytes only if exact approved digest matches. Example: `io.BytesIO(b'hello')` and the independently specified SHA-256 value returns 5 with limit 5; limit 4 rejects. Never update the expected digest to match a supplied stream.

**Work:** define contract, write `test_integrity.py` with fixed known-answer digests and in-memory streams. Hint: use incremental `hashlib.sha256().update` and remaining-byte accounting, including exact-limit EOF probe. Test 0/1 bytes, exact bound, bound+1, short-read fake, malformed digest, wrong content, simulated I/O error and stream ownership. Verify no further reads beyond the overflow probe; caller closes owned resources in `finally` or with. Acceptance: bounded read size, correct hash, no partial success, documented cooperative assumptions (no hard I/O deadline). Explain O(N) hashing and chunk memory cost. No huge artifacts, network or filesystem attack simulation.

### Exercise 4 — Dependency update review and release decision (advanced)

**Theory:** §§4–7 and 17.07; prerequisite: prior exercises. **Problem:** design a change review for an invented application with a two-package approved graph. A proposed update introduces a third transitive component and a new artifact digest. Produce `review.md`, `old.json`, `proposed.json`, `release_gate.py` and `test_release_gate.py`. The two fictional graphs are bounded to eight packages. A trusted review record defines approved identities, target, versions, origins, digest values and which gates are mandatory. Your evaluator receives synthetic evidence flags and returns `BLOCKED` or `REVIEWABLE` (not production approval). Reject missing/incomplete graph, unapproved origin, invalid evidence status, mismatched artifact digest, audit skip, and missing target. Require a recorded manual provenance decision; do not simulate cryptographic verification as real.

**Work:** independently specify the approved update and rejection cases. Include a rollback plan and an incident response for a mismatched hash; old artifacts may be rolled back only after security review. No network or actual update. Hint only if needed: separate inventory comparison from evidence-status decisions. Show a controlled regression in which a missing gate is accepted, detect it and restore. Acceptance: complete graph diff, each critical control mapped to a test and owner, no gate bypass, clear distinction between synthetic and real audit/provenance evidence, test output and residual risks. Explain what a real CI system must do to make evidence authentic and tied to the exact deployed artifact.

## 9. Assessment, independent defense and mastery

Answer the following before reading the answer guide. Use your own examples, draw a trust-boundary diagram and explain counterexamples. Definitions alone are insufficient.

1. What is a dependency supply chain and why does it precede runtime input validation?
2. What distinguishes a distribution name from an import name?
3. Which of `Lesson_Internal`, `lesson.internal`, `lesson--internal` represent the same canonical name? Why?
4. Why should a suspected typo be rejected rather than automatically corrected?
5. Contrast typosquatting with dependency confusion using a fictional table.
6. Why does an exact version pin not necessarily select an authorized origin?
7. What is the risk of pip's `--extra-index-url` in a mixed-trust environment?
8. How does uv's first-index policy differ, and what happens if the required name is absent from the earlier index?
9. Why is explicit origin mapping still needed for internal transitives?
10. Explain `default = true` and `explicit = true` in the illustrative uv configuration.
11. Distinguish version constraints, pins, lockfiles and installed inventories.
12. Why can a correct lockfile be unsafe?
13. How many hexadecimal digits are in a SHA-256 digest and why?
14. What assumption makes a digest comparison useful?
15. Why does a valid attestation not prove absence of malicious code?
16. Why does build isolation not equal a security sandbox?
17. Why does a wheel-only policy reduce some risks but not all execution risk?
18. Explain `--no-index`, `--find-links`, `--only-binary` and `--require-hashes` in the restricted deployment workflow.
19. Why should a dry-run with untrusted sources still be avoided?
20. How does the manifest gate prevent invalid metadata from reaching the filesystem?
21. Why does the gate reject duplicate JSON keys and normalized duplicates?
22. What does the actual pip dry-run experiment prove, and what does it not prove?
23. Explain how Bandit, pip-audit, provenance and hash verification differ.
24. Describe a secure dependency update, failure response and conditional rollback.

### Answer guide (read after independent attempt)

1. It includes selection, acquisition, build, installation and runtime use of dependencies; code can run before application validation. 2. Distribution metadata identifies what the installer obtains; import names identify runtime namespaces and need not match. 3. All three normalize to `lesson-internal`; collapse punctuation runs and lowercase. 4. Similarity does not establish identity; verify intended package and origin first. 5. Typosquatting uses a different but confusing name; confusion uses competing origins for the same normalized name. 6. Multiple sources may offer the same version with different bytes. 7. pip can consider candidates across locations; index order is not an exclusive binding. 8. uv limits to first index containing the name; if absent it can consider later sources for an unpinned name. 9. Each package identity needs its own approved origin or a centrally enforced namespace policy. 10. Default replaces ordinary default index; explicit restricts use to assigned packages. 11. Constraints describe allowed versions; pin fixes a version; lock records resolution; installed inventory describes actual environment. 12. It may lock the wrong or compromised artifacts or omit the target. 13. 256 bits / 4 bits per hex digit = 64. 14. The expected digest and its approval must be independently controlled. 15. A signed identity/statement can be valid while code is harmful. 16. Build code still runs with process permissions. 17. It avoids routine source build execution, not code executed by installed artifacts. 18. Disable index lookup, use curated local files, select wheels, require complete pinned hashes; not a general network sandbox. 19. Resolution/metadata preparation can run build-related code. 20. It validates the entire manifest before using trusted policy basenames. 21. Ambiguity and inconsistent downstream interpretation can hide unintended records. 22. Actual pip accepted/rejected one harmless local wheel under documented flags, not actual installation or resolver security. 23. Source patterns, known dependency advisories, origin claims, and byte identity are different evidence types. 24. Review change, graph, origin, bytes, advisories and behavior, promote controlled artifacts, stop on failure and use reviewed rollback only.

### AI-assisted coding verification

Do the first implementation of Exercise 2 and at least one failing test without AI. If an assistant proposes a new dependency, verify the exact identity, necessity and source from trusted records before any command. Do not let an AI-generated lock or hash become its own approval evidence. Review all changes to both code and tests; insist on independent fixtures and preserve negative tests. Reject suggestions that add extra public indexes, disable TLS, skip dependencies without a complete inventory, remove hash checks or treat scanner errors as clean. Ask AI to explain alternative designs only after your own attempt, then independently run and defend any changes. Never paste real package credentials, private inventories or restricted repository metadata into an AI tool.

### Mastery gate

- [ ] Explain the threat model, identity normalization, resolver-policy distinction, hash vs provenance vs audit, and build-time boundary without notes.
- [ ] Demonstrate the exact guided test suite, including collection, actual failures/skips, full rerun and independent fixed expected values.
- [ ] Demonstrate the real local pip dry-run good/bad hash checks on the approved tool environment, or mark blocked and resolve before claiming that competence.
- [ ] Submit all four independent exercises with test evidence, acceptance checks and limitations.
- [ ] Defend a changed requirement independently: a new internal transitive is missing from the policy; decide whether to block and prove why with a test.
- [ ] Explain the private wheelhouse assumptions, why the gate is not an installer or resolver, and what authenticated provenance and real deployment evidence would still require.
- [ ] Show the update review and safe failure/rollback procedure; record actual tool versions and no real secrets.

A critical failure (unapproved origin accepted, unknown name auto-corrected, incorrect artifact hash accepted, required inventory missing, or synthetic evidence passed off as actual) blocks completion. Revisit the corresponding theory, reproduce the defect, add an independent regression, fix, rerun and defend. This lesson gate is a proposed learning criterion, not a replacement for approved stage governance. Learner mastery is established by your work, not by reading this file or by the author's verification of examples.

## 10. Curriculum connections and next steps

This lesson uses M08 dependency resolution and environment setup; M22 owns building, publishing, signing and package distribution in depth. M17.07 owns source/dependency scanners; M17.12 focuses on identity, origin, approved artifacts and updates. M18.07 extends dependency maintenance into production operational workflows. Advanced CI matrices and test architecture belong to M20; enterprise registries, IAM, container signing, build isolation, network enforcement and distributed supply-chain management belong to later DevOps and infrastructure disciplines. DSA is not retaught here. Stage projects that consume these capabilities include the reusable validation library, concurrent API data collector, plugin task engine and production Python application: each should review dependencies, verify artifacts and record release evidence.

The next scheduled file is the module's practical project, [01-secure-file-and-command-validation-lab.md](../Projects/01-secure-file-and-command-validation-lab.md). Do not start it before the relevant prerequisites and formal progression requirements are satisfied. The project will integrate secure-coding controls, not repeat package-index implementation. Keep this lesson as a reference during project and release review.
