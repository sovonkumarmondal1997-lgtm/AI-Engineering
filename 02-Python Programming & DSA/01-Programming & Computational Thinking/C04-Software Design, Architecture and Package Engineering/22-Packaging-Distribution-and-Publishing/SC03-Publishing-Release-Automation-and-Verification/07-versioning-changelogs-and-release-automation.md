# Versioning, changelogs and release automation

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `22-Packaging-Distribution-and-Publishing/`  
**Subcategory:** `SC03-Publishing-Release-Automation-and-Verification/`  
**File:** `07-versioning-changelogs-and-release-automation.md`  
**Scheduled position:** Category 51/77; module 09/18.  
**Baseline:** CPython 3.13; examples use a deliberately narrow teaching support range.  
**Scope:** Local release preparation and verification; no public publication or remote repository modifications.

## 1. Purpose, prerequisites and learning outcomes

You already know how to create a distribution, inspect a wheel, declare Python/dependency compatibility, install a command, discover plugins, distinguish indexes and understand publishing identity. Now learn to coordinate those activities into an auditable release. A release is not simply a new Git commit or a larger version number. It is an identified set of artifacts, a documented contract, evidence of quality and an authorized decision to make those artifacts available to consumers.

Imagine two inference services use a common feature-label library. A developer modifies its normalization function and uploads a new wheel without updating its version or documenting the behavioral change. One service uses the old bytes from cache, the other receives new bytes. Both claim the same version, but they disagree on labels. A later incident investigation cannot reliably reproduce either environment. This is a release-management defect, not an ML modeling defect. Release discipline gives consumers a way to select, inspect, test and recover a specific implementation.

| Prerequisite | What you should be able to do | Remediation if not ready |
|---|---|---|
| Module 08 files 05, 06, 08, 12 | Explain project metadata, resolver behavior, environments and Git snapshots | Recreate a local project, install it and inspect a diff |
| Module 16 files 10, 11, 16 | Define a public behavior contract, identify a breaking change, justify decisions | Write normal, boundary and exception examples for a function |
| Module 22 files 01, 02, 12 | Build, inspect and install a wheel, understand eligibility versus tested support | Revisit SC01 and verify wheel metadata |
| Module 22 files 03, 04, 08 | Recognize installed interfaces and independent distribution identities | Identify which version belongs to which distribution |
| Module 22 files 05, 06 | Distinguish publishing, integrity, provenance and identity authorization | Draw the trust boundaries before attempting release automation |
| Module 09 and 17 foundations | Write deterministic tests and avoid executing untrusted sources | Reproduce a test failure and review dependency sources |

This lesson does not replace any of those topics. The detailed end-to-end release checklist belongs to file 11; private indexes, SBOMs and license compliance belong to files 09 and 10. Enterprise rollout orchestration, infrastructure-as-code, CI runner fleets and advanced deployment strategies belong in DevOps. Complete the supply-chain preflight in the latter lessons before any separately authorized public release.

**Outcomes:** select and defend a version policy; compare PEP 440 identifiers without string sorting; write a consumer-oriented changelog; maintain a consistent metadata/tag/docs identity; distinguish static versus derived versions; prepare an annotated tag in a disposable repo; build and test actual artifacts from a known revision; preserve hashes and evidence; reject a failed or unapproved candidate; describe least-privilege CI and recovery; independently explain each material change. Estimated study time: 4–6 hours plus independent implementation (not a gate).

**Study sequence:** Read sections 2–7; predict the release transitions; run the single guided driver in section 8; trace phases A–D in sections 8–11; work the independent exercises and mini-project without copying the driver; answer assessment questions closed-book; record evidence and remediate before proceeding.

## 2. Release lifecycle from first principles

### 2.1 Vocabulary and independent identities

| Term | Meaning | What it does not establish |
|---|---|---|
| Source revision | Specific commit object containing a snapshot of tracked source | That the code passed tests |
| Branch | Movable reference used for development/maintenance | An immutable release identity |
| Tag | Named reference, often to a tag object that refers to a commit | That the artifact was built from that commit |
| Version | Distribution identifier used by consumers and resolvers | That every claimed compatibility property holds |
| Candidate | Proposed artifact set being evaluated | That consumers should use it |
| Artifact | Produced file such as a `.whl` or `.tar.gz` | Authorization or benign behavior |
| Manifest | Inventory tying artifact names and digests to evidence and revision | Authenticity unless protected by a trusted mechanism |
| Release | An approved version and associated published or internally distributed artifacts | Actual deployment by downstream consumers |
| Deployment | Selecting, installing and operating a release in a target environment | That all consumers installed the same release |
| Rollback | Restoring a known acceptable operational state | Deleting a package version from an index |

The same commit can be built twice with different environments; the resulting archive bytes can differ. One version can have many platform wheels and one sdist. A release approval therefore concerns an exact artifact set and intended destination, not merely a name such as `v1.2.0`. Publishing and deployment are separate transitions, with different owners.

### 2.2 State transitions and failure paths

```text
requirements / public contract
             |
        reviewed change + tests + docs
             |
      choose version, finalize metadata
             |
       candidate tag -> resolved commit
             |
      build from clean source snapshot
             |
      inspect and hash exact artifacts
             |
       clean-install verification -------- failure -> quarantine
             |                                      |           |
        review evidence                             |     diagnose/fix
             |                                      |           |
      independent authorization -- denied -----------+     new candidate
             |
         promote identical bytes
             |
      observe consumer behavior -> incident -> restore known good / corrective release
```

Local preparation stops at evidence and simulated promotion. In a real organization, a candidate may be built before the tag, then tagged after verification if policy requires it. Either way, the same reviewed commit must be bound to the artifact evidence. Never rewrite a shared tag just to make evidence appear consistent. Separate the actor that can produce candidate files from the actor/job authorized to release them. A failed test is a terminal condition for that candidate, not an invitation to ignore the test or request a more powerful credential.

Example: a wheel compiles successfully, its metadata is valid, and `pip check` reports no broken requirements. Yet a function now changes lowercase labels to uppercase. All packaging steps passed; the behavioral contract did not. Only a test with an independently specified expected output will detect that specific regression.

### 2.3 Release policy is a contract

Before automation, write the public API boundary (imports, signatures, exceptions, serialized formats, configuration and meaningful behavioral invariants), supported environments, maintenance horizon, release numbering rules and decision owners. Decide which changes require migration notes or security review. Specify what is evidence and what is an assumption. A small library can do this in a short README and checklist; an organization with many teams may need a formal policy. The goal is traceability, not ceremony.

## 3. Versioning strategies: SemVer and PEP 440

### 3.1 Semantic Versioning is a compatibility policy

SemVer uses `MAJOR.MINOR.PATCH` for releases of an explicitly defined public API. For a stable API at 1.0.0 or later, increment MAJOR for incompatible public changes, MINOR for compatible added functionality (including announcing deprecations), and PATCH for compatible fixes. Reset lower components appropriately: `1.7.9` -> `2.0.0` for a breaking change, not `2.7.9`. During major-zero development the API may change; a project may voluntarily offer stronger guarantees. Do not promise stable SemVer guarantees solely because a number has three components.

| Change from 1.4.2 | Candidate version | Reasoning |
|---|---|---|
| Fix an exception message not part of the public contract | 1.4.3 | Compatible fix, assuming no other observable promises change |
| Add optional parameter preserving defaults | 1.5.0 | New compatible capability |
| Mark public function deprecated, retaining behavior | 1.5.0 | Communicate migration ahead of removal |
| Remove that function | 2.0.0 | Old valid calls fail |
| Rename internal helper, no external changes | 1.4.3 if released as a fix; possibly no release | Version policy depends on consumer impact |
| Change normalized text from lowercase to uppercase | 2.0.0 if intentional and contract changed | Same signature but different behavior |
| Repair a breaking bug introduced accidentally | Context-dependent | Assess existing consumers relying on the accidental behavior |

Do not use commit counts, number of edited lines or AI-generated summaries to decide compatibility automatically. A single line can break thousands of consumers. Conversely, a large internal rewrite can preserve every public promise. A change in numerical precision or output feature ordering can be breaking for ML pipelines even when Python types and function names remain unchanged.

### 3.2 PEP 440: distribution version identifiers and ordering

Python packaging tools need consistent identifiers and comparison rules. PEP 440 defines those rules; it does not define which business change requires a major release. The maintained version-specifier specification defines the grammar and comparison behavior. A Python package using a calendar scheme (e.g. `2026.12.1`) can follow PEP 440 without claiming SemVer. A four-component release is valid in Python but not a standard SemVer release core. Select a policy that matches consumers' expectations and tools.

| Example | Meaning in Python packaging |
|---|---|
| `1.4.2` | Final release |
| `1.5.0.dev1` | Development release before the corresponding alpha/beta/rc/final |
| `1.5.0a1`, `1.5.0b1` | Alpha and beta |
| `1.5.0rc1` | Release candidate |
| `1.5.0` | Final |
| `1.5.0.post1` | Post-release; suitable for some post-release adjustments, not a general replacement for a code-fix version |
| `1!2.0` | Epoch 1; exceptional mechanism to change ordering when migrating incompatible version schemes |
| `1.5.0+corp.1` | Local version identifier, useful in appropriate downstream/private contexts; not a public PyPI release identifier |

SemVer might use `1.5.0-rc.1`; Python tools can normalize accepted alternate spellings to `1.5.0rc1`. SemVer build metadata after `+` does not participate in precedence; PEP 440 local labels participate in ordering and have special matching rules. Do not translate them blindly. `v1.5.0` may be an excellent Git tag convention, but store canonical `1.5.0` in project metadata. Normalization means some differently written strings identify equal versions, so inventing spellings is not a strategy for reusing release numbers.

For the same base release, development versions precede alpha, beta, rc and final; post-releases follow the final. Compare using `packaging.version.Version` rather than ordinary strings. For example, `"1.10" < "1.9"` is true lexicographically but `Version("1.10") > Version("1.9")`. `SpecifierSet` implements version predicates, not the whole dependency resolver.

```python
from packaging.version import Version
from packaging.specifiers import SpecifierSet

versions = ["1.5.0", "1.5.0rc1", "1.5.0.dev1", "1.5.0b1", "1.5.0a1"]
print([str(v) for v in sorted(map(Version, versions))])
print(Version("1.10") > Version("1.9"))
print(SpecifierSet("~=1.4.2").contains("1.4.9"))
print(SpecifierSet("~=1.4.2").contains("1.5.0"))
```

Expected output:

```text
['1.5.0.dev1', '1.5.0a1', '1.5.0b1', '1.5.0rc1', '1.5.0']
True
True
False
```

A compatible-release specifier `~=1.4.2` allows the 1.4 series starting at 1.4.2; `~=1.4` allows the 1.x series starting at 1.4. These are eligibility rules, not proof that all eligible releases work. Resolver selection also depends on transitive constraints, artifacts, Python version and pre-release policy. Pre-releases are normally excluded unless requested or handled under resolver-specific rules (including some cases with no suitable final release); use explicit preview pins and test the selected tool rather than expecting an RC to be a stable upgrade. The exclusive comparison `<1.5.0` also excludes prereleases of 1.5.0 under the version-specifier rules. Compare with file 12.

### 3.3 Choosing a versioning strategy

SemVer communicates API change. Calendar versioning communicates a time-based maintenance rhythm but requires a separate compatibility statement. A continuous-delivery application may use build identifiers or immutable commit/digest references alongside distribution versions. A project can maintain multiple stable release lines, such as 1.8.x and 2.2.x, without both being the latest version. The maintenance policy determines which line receives fixes and for how long.

A reusable ML preprocessing library should express its supported dependency range and stable feature contracts; an application should record the exact resolved artifacts for each target. Do not force a library to pin every transitive dependency to match one consumer's deployment. Model checkpoint versions, feature schema versions, container image digests and package versions are distinct; record mappings explicitly. A package release may include support for a new model API without changing model weights.

## 4. Changelogs, release notes and documentation synchronization

A changelog is a maintained history of meaningful changes, organized by released or proposed version. Release notes communicate a particular release to its consumers: summary, impacts, changes, migration steps, limitations and compatibility. A Git log answers a different question: what revisions were recorded and why? A commit message may say `refactor helper`; a release note should say whether the consumer must change anything. Include only truthful, reviewed user-facing changes, not generated lists of commits indiscriminately.

Use an Unreleased section for work in progress. At preparation time, move reviewed entries into a version section, adding a real release date only when appropriate. Keep the latest release near the top; use categories such as Added, Changed, Deprecated, Removed, Fixed, Security only if there are relevant entries. Distinguish unreleased candidates and approved stable versions. Avoid claiming a security fix is complete without verification or publishing details that violate a responsible disclosure process.

Example planned changelog (fictional dates omitted):

```markdown
# Changelog

## [Unreleased]

### Changed
- Improve diagnostics for invalid labels; no API change intended.

## [0.2.0] — candidate

### Added
- Add `count_labels(labels)` to count distinct normalized labels.

### Known limitations
- Supported teaching environment is CPython 3.13.

## [0.1.0]

### Added
- Introduce `normalize_label(raw)`; returns lowercase nonempty text.
```

Example release note for the future approved 0.2 series: consumers may continue calling `normalize_label` unchanged; callers can opt into `count_labels`. Input strings are trimmed and lowercased; blank strings raise `ValueError`, nonstrings raise `TypeError`. `count_labels([])` returns 0. Test your application against the exact wheel before upgrading. The release candidate has not been approved until the review evidence passes. If old stable versions lack `count_labels`, restoring the old version also requires restoring compatible consumer code.

Documentation synchronization is a release check, not an afterthought. Compare project metadata, README examples, CLI help if present, change history, API reference, support matrix and migration instructions against the candidate. Do not require a release date or version string in every module; use a single authoritative version and generate derived documentation where needed. Generated notes require review just as generated code does. A release gate can check a heading or version string automatically; it cannot decide that prose accurately explains every behavioral change. Review that semantically.

## 5. Git tags, release branches and automated version management

### 5.1 What a tag actually identifies

A lightweight tag is a reference, often directly to a commit. An annotated tag has its own tag object containing metadata such as tagger, message and referenced object; it can optionally be signed. A branch advances as commits are made; tags are conventionally stable but Git permits authorized ref changes. Do not conflate a tag name, tag object's hash and the commit hash it resolves to.

These commands illustrate inspection in a disposable local repository **after** creating the named candidate with the driver or manually preparing an equivalent fixture. They are not instructions to run in your real repository.

```bash
git status --porcelain
git log -1 --oneline
git show v0.1.0
git rev-parse 'v0.1.0^{commit}'
```

The status command should have no output for a clean tracked/untracked working tree (ignored files require separate consideration). `git show` displays annotated tag information and referenced object details. The peel syntax resolves the tag to a commit, failing if impossible. In PowerShell, quote braces as above. To create an annotated tag in a fresh, committed practice repository, `git tag -a v0.1.0 -m "Local candidate 0.1.0"` is enough. A signature, if used, requires trusted key identity and verification; an unsigned annotated tag is not an attestation. A signed tag identifies source, not necessarily the files produced by a builder.

### 5.2 Release branches and corrections

```text
main:            A ---- B ---- C ---- D   (next features)
                        |      v2.0.0
                        +---- E ---- F   (maintenance/1.x)
                              v1.8.1
```

Here B denotes the earlier stable line; E can hold a reviewed backport and F additional maintenance. A branch per release line is useful when actively supporting multiple lines. A single small package with one supported line can release directly from a reviewed main commit. Do not add branch bureaucracy merely to imitate large organizations. Avoid changing old tags; create a new commit and a new candidate identifier. Backport tests along with code when possible; test against the older API and dependencies, not just main. A cherry-pick can conflict or introduce behavior assumptions, so review the result and verify the exact release-line artifact. No remote operations are part of this lesson.

### 5.3 Static and dynamic metadata; what automation owns

Static version: place `version = "0.2.0"` under `[project]` in `pyproject.toml`. A reviewed release-preparation script may update it, update the changelog and generate a draft release note. At runtime, `importlib.metadata.version("distribution-name")` reads installed distribution metadata; use the distribution name, not necessarily the import name. It may fail if not installed. Do not duplicate a hard-coded `__version__` unless consumers actually require that API and you verify agreement.

Dynamic version: mark `version` in `project.dynamic` and configure the selected backend to derive it. For setuptools, a simple literal attribute is a possible source. A tag-derived version plugin can be appropriate for many releases, but introduces a build dependency, tag-pattern rules, shallow-clone/tag fetching issues and archive behavior to test. A source archive may not contain `.git`; verify version derivation from the sdist independently. Never list a field both statically and as dynamic.

Illustrative alternative (not part of the runnable fixture):

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-dynamic-version-local"
dynamic = ["version"]
requires-python = ">=3.13,<3.14"

[tool.setuptools.dynamic]
version = {attr = "example_pkg._version.VERSION"}
```

This needs a discoverable package `example_pkg` containing `_version.py` with a literal `VERSION = "0.2.0"`. Prefer static literal extraction; backend evaluation can fall back to importing code, so avoid runtime dependencies or I/O in version computation. Do not combine the alternative with the static fixture. Test dynamic metadata before adopting it. In the guided driver, `prepare(version, code, change)` deliberately uses a human-selected canonical version and automatically writes synchronized metadata and docs. It does not decide which version is correct by scanning commit messages. Automated version proposals, for example based on a commit-message convention, must remain subject to API/compatibility review.

## 6. Build automation, evidence and reproducibility

The release builder owns source export, build frontend execution, artifact inventory and logs. The verifier owns independently expected behavior, metadata, environment and digest checks. The release authority evaluates evidence and permits a specific destination; the publisher moves existing artifacts. This separation is a responsibility boundary, not a requirement for four microservices. A one-person project may perform the roles sequentially, but should not mistake self-approval for independent review.

```text
             version + commit + reviewed source
                            |
                      build frontend
                            |
                       build backend
                            |
                   wheel + sdist + logs
                            |
  tests/metadata/digests -> evidence manifest -> decision
                            |                       |
                            +---- approved bytes ---+--> destination
```

Run source-level unit tests in a reviewed environment before a build when appropriate; then build from a clean snapshot. The installed artifact requires its own tests because source-checkout tests may accidentally import code not present in the wheel. Verify artifact names and internal metadata, dependencies, supported interpreter and compatibility tags, API behavior, resource files and CLI entry points where relevant. A test matrix represents actual tested Python/OS/dependency combinations; a pure-Python wheel is not proof of universal support. The lab uses a narrow Python 3.13 policy and one Linux environment. File 11 expands the release checklist.

A hash is a byte-level fingerprint. Record SHA-256 of **every** artifact, not just one wheel. Bind this inventory to distribution identity, version, full commit, tool/environment details, test results and policy. The hash of the manifest must be communicated through a separately trusted approval channel in a real system; if an attacker can replace the artifacts and the approved manifest together, simple hash checks fail to establish authenticity. Trusted Publishing and attestations address different identity and provenance concerns (file 06). A manifest should never contain secrets. Verify exact inventory (extra, missing or renamed artifacts must fail). After verification, protect staging from writes and ensure the publisher receives the same bytes. Avoid a fresh build after release approval: it is a new artifact, even if its source is the same.

### 6.1 Repeatable versus reproducible

Repeatable instructions mean another engineer can follow the procedure and recreate a working environment. Reproducible builds in the strict sense require independently recreated identical bytes given the defined input environment. Exact Python/backend versions and dependency locks help but do not guarantee byte equality; filesystem order, timestamps, archive headers, compiler flags, host paths, locale, unpinned build dependencies and tool behavior can affect output. `SOURCE_DATE_EPOCH` provides a conventional timestamp input for cooperating tools, not a guarantee that all tools honor it. The lab sets it to the commit timestamp but does not claim deterministic sdist or wheel bytes across builds. Compare hashes of independent builds if that property matters and diagnose differences. For normal release promotion, build once and reuse the already reviewed bytes; reproducible-build verification is complementary.

Cost and complexity: hashing is linear in total artifact bytes; storing a release set consumes proportional disk space. Building native packages across platforms can dominate release time. Parallel independent matrix jobs may reduce elapsed time at the expense of compute cost; cache approved dependency artifacts, not unchecked mutable release outputs. Small pure-Python packages do not need a GPU or cloud service for a local rehearsal. Keep evidence with an appropriate retention policy and avoid exposing confidential source in public CI artifacts.

## 7. CI-based release workflows and authorization

CI means automatically integrating and verifying code changes; automated release preparation can use CI to build a candidate after a reviewed change. Continuous delivery does not mean every successful test should publish to PyPI. Separate untrusted pull-request testing from privileged publication. A tag pattern can select candidates but cannot authorize them by itself. Validate repository, ref, full commit, expected version, artifact inventory and protected-environment review before publication. The publisher should not check out arbitrary candidate code or run candidate tests with publishing identity privileges. Build jobs need minimal read access, not index credentials. The publishing job needs only the privileges necessary for the chosen destination and should consume verified existing artifacts. For PyPI Trusted Publishing, the designated CI workload obtains an OIDC identity token and exchanges it for scoped, short-lived publication credentials; no long-lived API token is needed for that supported flow. TestPyPI registration and audience are separate.

Conceptual GitHub Actions-oriented job plan (not a runnable workflow):

```text
trigger: approved candidate tag or authorized manual event
workflow default permissions: none

job build-and-test:
    permissions: contents read
    checkout exact reviewed commit with credential persistence disabled
    provision reviewed build and test tools
    source tests -> build -> installed-wheel tests -> manifest
    retain candidate artifact bundle and manifest

job review:
    inspect revision, version, checks, dependency and license evidence
    approve exact manifest digest and destination via protected policy

job publish (DISABLED in this curriculum):
    depends on successful candidate checks and approved review
    environment: protected destination-specific environment
    permissions: id-token write only as needed for Trusted Publishing
    fetch candidate bundle from exact approved run
    verify manifest digest, inventory and destination without rebuilding
    invoke reviewed publishing integration only after explicit authorization
```

For an actual GitHub workflow, `needs` expresses job dependencies, `environment` can enforce configured deployment protection, and job-level `permissions` controls token privileges. Availability of reviewers/protection rules depends on repository visibility and plan; an environment name alone does not create a valid policy. Configure the protection separately and verify it in the real repository before relying on it. Pin actions to independently reviewed full commit SHAs, verify action provenance, and update pins deliberately. Avoid interpolating untrusted PR titles or tags into shell code; pass data via arguments or environment variables and validate it. Do not publish from unreviewed PR or `pull_request_target` execution of untrusted checkout. Keep artifacts from different runs separate. CI job success, an OIDC token or a signed release does not establish absence of vulnerabilities. No real YAML workflow, secrets or registration are needed for this lesson. Consult official provider documentation during an authorized implementation; enterprise-level design is deferred.

**Decision table:** a local one-person library can use reviewed scripts and manual approval; an internal team with frequent changes benefits from automated build/test and gated promotion; a public native package needs a platform matrix and carefully separated publishing identity. Consider operating costs, maintenance, release cadence and blast radius before choosing automation depth.

## 8. Guided practical A — prepare a versioned local release

### 8.1 Contract, setup and safety (applies to phases A–D)

**Difficulty:** intermediate with advanced gate review. **Problem:** maintain a feature-label library with a baseline, preview, intentionally bad stable candidate and correction; prove local release decisions are linked to immutable source and artifact evidence. The only distribution name is synthetic `c04-release-lab-local`; never look it up or upload it. All source is self-authored and uses synthetic string labels. No runtime dependencies. Public functions are `normalize_label(raw: str) -> str` and, starting in the preview, `count_labels(labels: list[str]) -> int` (count distinct normalized labels). `count_labels` expects a list of strings; it propagates element validation failures; it does not enforce the outer container type at runtime. `normalize_label(" Dog ")` -> `"dog"`, blank -> `ValueError`, integer -> `TypeError`. Empty list -> 0; `[" Dog ", "dog", "Cat"]` -> 2. Lowercase normalization is part of the contract, not an internal detail.

**Tools:** trusted CPython 3.13 builder environment, setuptools 82.0.1, packaging (reviewed with 25.0), uv (reviewed with 0.10.0), Git (reviewed with 2.47.3), standard library including `venv`/ensurepip. Check `python --version`, `python -m pip --version`, `uv --version`, `git --version`, `python -m pip show setuptools packaging`. These are observed teaching versions, not recommended latest versions. If absent, stop and provision from an approved wheelhouse or managed environment; don't substitute a random package. No internet is required for the runner once tools are present. Use a disposable machine or restricted account, trusted PATH and no credentials. Never execute an unreviewed backend on a privileged host. Venvs isolate dependencies, not OS privileges. The uv flags and pip `--no-index` limit package discovery; they are not a network firewall. Use a network-restricted environment when enforcing no egress. Ensure approximately 300 MB free temporary storage for five venvs, allow several minutes on slower hardware; this is a planning estimate, not a hard cap. The fixture has four builds, five installations, tiny files and finite subprocess timeouts. No loops fetching data; no external server; no GPU. The driver uses temporary directories and automatic cleanup; never substitute a real repository or force-delete unrelated files. If interrupted, identify only the exact `c04-release-...` temporary folder and clean it with normal file-manager controls after inspection.

```text
TemporaryDirectory (owned by runner)
├── repo/                       # new local Git repo; no remotes
│   ├── pyproject.toml
│   ├── README.md
│   ├── CHANGELOG.md
│   ├── MANIFEST.in
│   └── src/release_lab_pkg/__init__.py
├── source-<version>/           # tracked commit exported for build
├── dist-<version>/             # one wheel and one sdist
├── manifest-<version>.json
├── consumer-<version>/         # separate installed artifact environment
├── outside/                    # contract tests, not repository checkout
├── stable-0.1.0/               # simulated approved artifact set
├── preview-0.2.0rc1/
├── rollback-consumer/
└── stable-0.2.1/
```

**Predict before running:** which release is a pre-release? Why should a clean checkout be required? Does a tag at a different commit identify current source? Which version must fail a contract test? Does the corrected release keep or overwrite the earlier artifacts? Explain why `pip check` may pass for a buggy library.

### 8.2 Complete runnable local driver

Create `release_lab.py` in a new local learning workspace (not in the curriculum tree). Copy the following complete Python block. Run with the reviewed builder interpreter: `python release_lab.py` (or use its full interpreter path). The script is self-contained; no additional source files are required. All generated project files and tests are included in the driver. It creates an explicit local commit/tag for each version, builds both artifacts with uv using the prepared backend, checks wheel and sdist metadata, runs tests from an unrelated directory, and simulates digest-bound promotion. The simulated approval is intentionally computed in-process: it demonstrates data flow, not independent identity or production security. The runner is restricted to the small trusted fixture; it is not an arbitrary-archive verifier or production publisher.

```python
"""Local-only release rehearsal. No remote, credentials or publication."""
from pathlib import Path
import hashlib
import importlib.metadata as md
import io
import json
import os
import shutil
import subprocess
import sys
import tarfile
import tempfile
import tomllib
import venv
import zipfile
from email.parser import BytesParser
from packaging.version import Version
from packaging.specifiers import SpecifierSet
from packaging.utils import canonicalize_name, parse_wheel_filename, parse_sdist_filename

NAME = 'c04-release-lab-local'
IMPORT = 'release_lab_pkg'
BASE = '''def normalize_label(raw: str) -> str:
    """Strip whitespace and lowercase a nonempty label."""
    if not isinstance(raw, str):
        raise TypeError("label must be a string")
    result = raw.strip().lower()
    if not result:
        raise ValueError("empty label")
    return result
'''
FEATURE = '''

def count_labels(labels: list[str]) -> int:
    """Return the number of distinct normalized labels."""
    return len({normalize_label(label) for label in labels})
'''
TESTS = '''import importlib.metadata as md
import pathlib
import sys
import unittest
import release_lab_pkg as pkg

class Contract(unittest.TestCase):
    def test_version_and_origin(self):
        self.assertEqual(md.version("c04-release-lab-local"), EXPECTED)
        self.assertTrue(pathlib.Path(pkg.__file__).resolve().is_relative_to(
            pathlib.Path(sys.prefix).resolve()))
        self.assertNotEqual(sys.prefix, sys.base_prefix)
    def test_normal(self):
        self.assertEqual(pkg.normalize_label("  Dog "), "dog")
    def test_blank(self):
        with self.assertRaises(ValueError):
            pkg.normalize_label("  ")
    def test_type(self):
        with self.assertRaises(TypeError):
            pkg.normalize_label(7)
    def test_feature(self):
        if EXPECTED == "0.1.0":
            self.assertFalse(hasattr(pkg, "count_labels"))
        else:
            self.assertEqual(pkg.count_labels(["Dog", " dog ", "CAT"]), 2)
            self.assertEqual(pkg.count_labels([]), 0)

if __name__ == "__main__":
    unittest.main()
'''

class GateError(RuntimeError):
    pass


def require(condition, message):
    if not condition:
        raise GateError(message)


def digest(path):
    return hashlib.sha256(path.read_bytes()).hexdigest()


def write(path, text):
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(text, encoding='utf-8')


def run(args, cwd, env, *, ok=True, show=False):
    result = subprocess.run([str(x) for x in args], cwd=cwd, env=env,
                            capture_output=True, text=True, timeout=120)
    if show:
        print(result.stdout + result.stderr, end='')
    if ok and result.returncode != 0:
        raise GateError(f'command failed ({result.returncode}): {args[0]}\n'
                        + result.stdout + result.stderr)
    return result


def reject(label, operation, expected):
    try:
        operation()
    except GateError as exc:
        require(str(exc) == expected, f'unexpected failure: {exc}')
        print(f'REJECT {label}: {exc}')
    else:
        raise GateError(f'unsafe acceptance: {label}')


def inventory(directory):
    require(all(p.is_file() and not p.is_symlink() for p in directory.iterdir()),
            'unexpected non-file artifact')
    return {p.name: digest(p) for p in sorted(directory.iterdir())}


def promote(source, destination, manifest, approved_manifest_hash):
    # The hash must come from a separate trusted decision in a real system.
    require(approved_manifest_hash is not None, 'approval missing')
    require(digest(manifest) == approved_manifest_hash, 'manifest mismatch')
    record = json.loads(manifest.read_text(encoding='utf-8'))
    require(record['tests'] == 'passed', 'tests not passed')
    require(inventory(source) == record['files'], 'artifact mismatch')
    require(not destination.exists(), 'destination already exists')
    destination.mkdir()
    for name in record['files']:
        shutil.copyfile(source / name, destination / name)
    require(inventory(destination) == record['files'], 'copy mismatch')
    print('LOCAL PROMOTION', record['version'], approved_manifest_hash)


def main():
    require(Version('0.2.0.dev1') < Version('0.2.0a1') < Version('0.2.0b1')
            < Version('0.2.0rc1') < Version('0.2.0') < Version('0.2.0.post1'),
            'unexpected version ordering')
    print('PASS: version ordering')
    require(sys.version_info[:2] == (3, 13), 'use Python 3.13')
    require(md.version('setuptools') == '82.0.1', 'use reviewed setuptools 82.0.1')
    uv, git = shutil.which('uv'), shutil.which('git')
    require(uv and git, 'trusted uv and git required')
    with tempfile.TemporaryDirectory(prefix='c04-release-') as tmp:
        root = Path(tmp)
        repo, home, outside = root/'repo', root/'home', root/'outside'
        for p in (repo, home, outside):
            p.mkdir()
        # Minimal inherited operating-system settings, not arbitrary credentials.
        env = {k: os.environ[k] for k in ('PATH', 'SYSTEMROOT', 'WINDIR',
               'COMSPEC', 'PATHEXT', 'TEMP', 'TMP', 'LANG') if k in os.environ}
        env.update(HOME=str(home), USERPROFILE=str(home),
                   GIT_CONFIG_NOSYSTEM='1', GIT_CONFIG_GLOBAL=os.devnull,
                   PIP_CONFIG_FILE=os.devnull, PIP_DISABLE_PIP_VERSION_CHECK='1',
                   UV_CACHE_DIR=str(root/'cache'), PYTHONNOUSERSITE='1',
                   GIT_AUTHOR_NAME='Local Learner', GIT_COMMITTER_NAME='Local Learner',
                   GIT_AUTHOR_EMAIL='learner@example.invalid',
                   GIT_COMMITTER_EMAIL='learner@example.invalid',
                   GIT_TERMINAL_PROMPT='0')
        def g(*args):
            return run([git, *args], repo, env).stdout.strip()

        print(sys.version.split()[0], 'setuptools', md.version('setuptools'),
              'packaging', md.version('packaging'))
        print(g('--version'), run([uv, '--version'], outside, env).stdout.strip())
        g('init', '-b', 'main')
        g('config', 'commit.gpgsign', 'false')
        g('config', 'tag.gpgsign', 'false')
        g('config', 'core.hooksPath', str(root/'no-hooks'))
        history = '# Changelog\n\n'
        releases = {}

        def prepare(version, code, change):
            nonlocal history
            require(str(Version(version)) == version, 'noncanonical version')
            history = '# Changelog\n\n' + f'## [{version}]\n\n{change}\n\n' + history.removeprefix('# Changelog\n\n')
            write(repo/'CHANGELOG.md', history)
            write(repo/'README.md', f'# Local release demo\n\nVersion: {version}\n\n'
                  'normalize_label(" Dog ") returns "dog". Blank strings are rejected.\n'
                  + ('count_labels returns the number of distinct normalized labels.\n' if version != '0.1.0' else ''))
            write(repo/'pyproject.toml', f'''[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "{NAME}"
version = "{version}"
requires-python = ">=3.13,<3.14"
readme = "README.md"
dependencies = []

[tool.setuptools.packages.find]
where = ["src"]
''')
            write(repo/'MANIFEST.in', 'include CHANGELOG.md\n')
            write(repo/'src'/IMPORT/'__init__.py', code)
            g('add', '--', 'CHANGELOG.md', 'README.md', 'pyproject.toml', 'MANIFEST.in', 'src')
            g('commit', '-m', f'Prepare {version}')
            g('tag', '-a', f'v{version}', '-m', f'Local candidate {version}')
            print('TAG', f'v{version}', g('rev-parse', 'HEAD'))

        def preflight(tag):
            require(not g('status', '--porcelain'), 'dirty checkout')
            commit = g('rev-parse', 'HEAD')
            require(g('rev-parse', f'{tag}^{{commit}}') == commit, 'tag not at HEAD')
            version = tomllib.loads((repo/'pyproject.toml').read_text())['project']['version']
            require(tag == f'v{version}', 'tag/version mismatch')
            headings = [x for x in (repo/'CHANGELOG.md').read_text().splitlines() if x.startswith('## ')]
            require(headings and headings[0] == f'## [{version}]', 'changelog mismatch')
            require(f'Version: {version}' in (repo/'README.md').read_text().splitlines(), 'README mismatch')
            return commit, version

        def consume(wheel, version, label, expected_failure=False):
            target = root/label
            venv.EnvBuilder(with_pip=True).create(target)
            py = target/('Scripts/python.exe' if os.name == 'nt' else 'bin/python')
            run([py, '-m', 'pip', 'install', '--no-index', '--no-deps', wheel], outside, env)
            run([py, '-m', 'pip', 'check'], outside, env, show=True)
            script = outside/f'{label}_test.py'
            write(script, f'EXPECTED = {version!r}\n'+TESTS)
            result = run([py, script, '-v'], outside, env, ok=not expected_failure, show=True)
            if expected_failure:
                require(result.returncode == 1 and 'FAIL: test_normal' in result.stderr
                        and 'FAILED (failures=1)' in result.stderr, 'unexpected test outcome')
                print('EXPECTED CONTRACT FAILURE', version)
            return result.returncode == 0

        def build_candidate(tag, *, expected_failure=False):
            commit, version = preflight(tag)
            src, dist = root/f'source-{version}', root/f'dist-{version}'
            src.mkdir(); dist.mkdir()
            archive = subprocess.run([git, 'archive', '--format=tar', commit], cwd=repo,
                                     env=env, capture_output=True, check=True, timeout=30).stdout
            with tarfile.open(fileobj=io.BytesIO(archive)) as tf:
                tf.extractall(src, filter='data')  # only self-authored fixture
            build_env = dict(env, SOURCE_DATE_EPOCH=g('show', '-s', '--format=%ct', commit))
            run([uv, 'build', '--offline', '--no-config', '--no-index', '--no-python-downloads',
                 '--no-build-isolation', '--no-sources', '--no-create-gitignore',
                 '--python', sys.executable, '--out-dir', dist, src], outside, build_env, show=True)
            wheels, sdists = list(dist.glob('*.whl')), list(dist.glob('*.tar.gz'))
            require(len(wheels) == len(sdists) == 1 and len(inventory(dist)) == 2, 'unexpected inventory')
            wheel, sdist = wheels[0], sdists[0]
            for parsed in (parse_wheel_filename(wheel.name), parse_sdist_filename(sdist.name)):
                require(parsed[0] == canonicalize_name(NAME) and parsed[1] == Version(version), 'filename mismatch')
            with zipfile.ZipFile(wheel) as z:
                entries = [n for n in z.namelist() if n.endswith('.dist-info/METADATA')]
                require(len(entries) == 1, 'wheel metadata inventory')
                meta = BytesParser().parsebytes(z.read(entries[0]))
            require(meta['Name'] == NAME and meta['Version'] == version and
                    SpecifierSet(meta['Requires-Python']) == SpecifierSet('>=3.13,<3.14') and not meta.get_all('Requires-Dist'),
                    'wheel metadata mismatch')
            with tarfile.open(sdist) as t:
                entries = [m for m in t.getmembers() if m.name.count('/') == 1 and m.name.endswith('/PKG-INFO')]
                require(len(entries) == 1, 'sdist metadata inventory')
                meta = BytesParser().parsebytes(t.extractfile(entries[0]).read())
                require(meta['Name'] == NAME and meta['Version'] == version and
                        SpecifierSet(meta['Requires-Python']) == SpecifierSet('>=3.13,<3.14'), 'sdist metadata mismatch')
                require(any(m.name.endswith('/CHANGELOG.md') for m in t.getmembers()), 'missing changelog')
            before = inventory(dist)
            passed = consume(wheel, version, f'consumer-{version}', expected_failure)
            require(inventory(dist) == before, 'artifact changed during test')
            manifest = root/f'manifest-{version}.json'
            write(manifest, json.dumps({'version': version, 'tag': tag, 'commit': commit,
                                        'tests': 'passed' if passed else 'failed', 'files': before},
                                       sort_keys=True, indent=2)+'\n')
            print('MANIFEST', manifest.read_text())
            releases[version] = (dist, manifest, wheel)
            return dist, manifest, wheel

        prepare('0.1.0', BASE, '### Added\n- Introduced normalize_label.')
        write(repo/'scratch.txt', 'untracked')
        reject('dirty', lambda: preflight('v0.1.0'), 'dirty checkout')
        (repo/'scratch.txt').unlink()  # only the file just created
        dist, manifest, wheel = build_candidate('v0.1.0')
        approval = digest(manifest)  # explicit simulated local approval, not authentication
        reject('no approval', lambda: promote(dist, root/'stable-0.1.0', manifest, None), 'approval missing')
        reject('wrong manifest hash', lambda: promote(dist, root/'stable-0.1.0', manifest, '0'*64), 'manifest mismatch')
        original = wheel.read_bytes(); wheel.write_bytes(original+b'tamper')
        reject('tampering', lambda: promote(dist, root/'stable-0.1.0', manifest, approval), 'artifact mismatch')
        wheel.write_bytes(original)
        promote(dist, root/'stable-0.1.0', manifest, approval)
        reject('duplicate', lambda: promote(dist, root/'stable-0.1.0', manifest, approval), 'destination already exists')

        prepare('0.2.0rc1', BASE+FEATURE, '### Added\n- Preview distinct label counting; candidate only.')
        reject('old tag', lambda: preflight('v0.1.0'), 'tag not at HEAD')
        g('tag', '-a', 'v9.9.9', '-m', 'deliberate mismatch')
        reject('wrong version', lambda: preflight('v9.9.9'), 'tag/version mismatch')
        dist, manifest, _ = build_candidate('v0.2.0rc1')
        promote(dist, root/'preview-0.2.0rc1', manifest, digest(manifest))

        prepare('0.2.0', BASE.replace('.lower()', '.upper()')+FEATURE,
                '### Added\n- Distinct label counting; intended stable candidate.')
        dist, manifest, _ = build_candidate('v0.2.0', expected_failure=True)
        reject('failed candidate', lambda: promote(dist, root/'stable-0.2.0', manifest, digest(manifest)), 'tests not passed')
        require(not (root/'stable-0.2.0').exists(), 'failed release staged')
        # Recovery: keep using the exact previous approved stable wheel.
        old = root/'stable-0.1.0'/releases['0.1.0'][2].name
        old_record = json.loads(releases['0.1.0'][1].read_text())
        require(digest(old) == old_record['files'][old.name], 'rollback artifact mismatch')
        consume(old, '0.1.0', 'rollback-consumer')

        prepare('0.2.1', BASE+FEATURE, '### Fixed\n- Restored lowercase normalization before release.\n'
                '### Added\n- Distinct label counting (first approved stable feature release).')
        dist, manifest, _ = build_candidate('v0.2.1')
        promote(dist, root/'stable-0.2.1', manifest, digest(manifest))
        require(not g('remote'), 'unexpected remote')
        print('PASS: local rehearsal only; no remote configured')
    print('PASS: temporary directory removed')


if __name__ == '__main__':
    main()
```

### 8.3 Phase A walkthrough and acceptance

`prepare` writes one version authority into TOML, updates the newest changelog heading and README version, commits named files and creates an annotated tag. `preflight` rejects untracked or modified work before resolving the tag and comparing it to HEAD, then matches tag name and version and checks documentation identifiers. `git archive` exports tracked files of the verified commit; the build is not performed against incidental untracked files. The fixture does not handle submodules or Git LFS; real projects need their own source export strategy. `MANIFEST.in` explicitly includes the changelog in the sdist. The wheel need not include a standalone changelog; its metadata contains the declared README. Do not infer that inclusion is required in all packages.

`require` raises a real exception rather than using `assert` for release gates, which avoids losing essential checks when Python optimization disables ordinary assertions. `reject` validates the exact expected error instead of accepting arbitrary exceptions. A failed subprocess is not silently ignored. Git config changes are local to the disposable repo, with test-only author identity and disabled hooks/signing to avoid invoking personal configurations; a real repository should enforce its security policy. A temporary child environment omits arbitrary PIP/UV credentials and uses no remote. The parent must already be a trusted, credential-free builder because environment isolation is incomplete and `venv` uses the parent environment while provisioning.

**Expected observable evidence:** `PASS: version ordering`, `TAG v0.1.0 <commit>`, `REJECT dirty: dirty checkout`. The actual commit depends on timestamps and identity, so do not copy the author's hash as your own. Build logs show an sdist and wheel. Record your tool versions and release IDs. After the complete run, all temporary directories should be removed. If the driver exits early, read the first relevant traceback, diagnose the cause and rerun in a fresh temporary workspace; do not bypass a check.

**Independent follow-up:** draft a new candidate changelog that includes a removed public function. Before writing code decide whether the intended compatibility policy permits the removal. In a separate local fixture, cause a committed README/version mismatch and require the preflight to reject it. Preserve the original checks. Hint: edit and commit the docs, create a new local tag with the correct version in that separate fixture, then check the exact diagnostic. The existing driver checks the mismatch condition but does not execute this independent negative case.

## 9. Guided practical B — build, verify and promote identical bytes

**Purpose:** distinguish a successful build from a successful release and identify how artifact identity crosses a trust boundary. Use phase A's fixture, tools and contracts. The same `build_candidate` logic runs for each candidate; do not paste fragments into an existing project.

### 9.1 What the commands do

The driver invokes uv with `--offline` (no uv network access), `--no-config` (ignore config discovery), `--no-index` (no package registry), `--no-python-downloads` (no automatic Python download), `--no-build-isolation` (use already installed backend), `--no-sources` (ignore uv-specific source mappings), `--no-create-gitignore` (do not create an extra artifact-directory file), `--python` (select builder interpreter), and `--out-dir` (select empty output location). The source path is the exported commit. The normal uv build produces an sdist then builds a wheel from it. The reviewed backend remains a prerequisite; build isolation is normally desirable when an approved dependency source is available, but here the non-isolated approach makes the lab offline. It does not verify installed backend provenance merely by checking its version. For a real release, provision and verify the build dependency set and prefer clean isolated builds as appropriate.

`parse_wheel_filename` and `parse_sdist_filename` parse identities, not package code. `BytesParser` reads internal metadata; `SpecifierSet` compares equivalent requirement expressions without depending on clause order. For example `<3.14,>=3.13` and `>=3.13,<3.14` express the same constraints. One artifact may have normalized underscores in its filename, even when its metadata name contains hyphens. Check both distribution identity and internal metadata, not string slices of filenames. The fixture validates the wheel's declared runtime dependencies are empty, and verifies the source archive's top-level PKG-INFO and changelog presence. File 02 covers deeper RECORD/tag inspection; file 11 covers full release verification.

### 9.2 Installed-contract tests

The `consume` function creates a fresh venv with pip, selects the environment interpreter (POSIX `bin/python`, Windows `Scripts/python.exe`), installs an explicitly named reviewed local wheel with `--no-index --no-deps` (appropriate only because this fixture has no runtime dependencies), and runs `pip check`. It writes a separate test script in `outside`, invokes the installed environment interpreter and verifies distribution version, imported module origin, normal result, empty input, invalid input and feature behavior. The tests do not derive expected normalization from the implementation. The test oracle is supplied independently in the driver; for real projects a reviewer should protect test fixtures against tampering and include separate acceptance evidence. `pip check` checks dependency metadata consistency, not semantic API behavior. A wheel import test is stronger than a build success message but cannot prove every supported environment works.

### 9.3 Evidence and simulated promotion

The manifest records source commit/tag, version, test outcome and artifact names with SHA-256. The producer hashes before and after testing. `promote` checks the manifest hash against a simulated approval, checks test status and inventory, disallows overwriting an existing destination, copies exact files and checks copied bytes. The destination is local and named by the trusted caller. In real systems, restrict destinations through policy, enforce an authenticated approval, validate manifest schema and paths, eliminate write races, use atomic staging/commit or immutable artifact stores, and preserve the evidence in durable storage. The teaching copy is not atomic and does not defend against a hostile local process; no production claim is made. An error during a local copy may leave a partial folder; quarantine rather than accept it. In the lab the entire temporary root is cleaned when the run terminates.

Predict each rejection:

| Condition | Expected gate message | Why it matters |
|---|---|---|
| No approval digest | `approval missing` | Successful tests do not authorize publication |
| Incorrect manifest hash | `manifest mismatch` | Evidence could be substituted |
| Altered wheel bytes | `artifact mismatch` | Tested file differs from staged file |
| Same destination already exists | `destination already exists` | Existing release must not be overwritten |

The tampering scenario appends bytes to the trusted synthetic wheel; the gate must reject it before installation. The original bytes are restored in the fixture and then rechecked. The driver never installs the tampered file. Expected evidence includes `LOCAL PROMOTION 0.1.0 <manifest hash>` and five passing tests. Capture the manifest in logs; save your own artifact evidence rather than assuming hashes from another run match. In the final local verification, all four expected gate rejections were observed. Independent extension: insert an unexpected small artifact in a copy of the synthetic directory and verify rejection; then test a missing file. Do not weaken the inventory check. Record why checking only listed files without comparing exact inventory could permit accidental extras.

## 10. Guided practical C — pre-release, tag mismatch and regression

**Purpose:** demonstrate that version identifiers and tags are necessary but insufficient evidence. The baseline contract must survive a compatible feature addition. Work with the same fixture and runner, not a public package.

`0.2.0rc1` adds `count_labels`. The driver tests the old tag against the new HEAD (expected failure), then creates a deliberately wrong tag on HEAD and tests the name/version mismatch (expected failure). A preview build is made from the correct tag, installed in its own consumer environment, verified and promoted to a preview-only folder. A final candidate `0.2.0` introduces a controlled semantic regression: `.lower()` is replaced by `.upper()`. Observe that the source still builds and dependency checks succeed. The `test_normal` oracle expects `dog`; the faulty implementation returns `DOG`. The other tests, including count distinct, may pass because uniqueness is unchanged for the fixture's inputs. A test of only the new feature would miss this regression.

```text
v0.2.0rc1 -> build -> five contract tests pass -> preview only
v0.2.0    -> build -> four tests pass, one fails -> candidate rejected
```

The driver treats a failed contract test as an explicitly expected negative experiment, not as release success. It confirms a nonzero test exit status and the specific failing test, then records `tests: failed`; even with a matching manifest hash, `promote` refuses it. If any other failure occurs, the runner raises rather than counting it as the intended result. The stable folder for 0.2.0 must not exist. This is a useful distinction between an experiment that passes because a defect was correctly detected and an artifact that fails acceptance.

**Pre-release management:** RCs should have clear audience and upgrade path; use exact versions for opt-in testing, protect stable consumers and publish final only after the candidate contract passes. Even a final version may differ from its RC in metadata and bytes, so test and approve the actual final artifacts. Preview directories in this lab model audience separation; they are not package indexes or resolver tests. TestPyPI is not a private preview channel. Real repositories may host preview and final versions under the same project, with selection controlled by version/resolver policy. For actual publication complete the separate authorization and supply-chain checks first.

**Independent follow-up:** before inspecting a modified implementation, specify a test for a mixed-case normalization bug that `count_labels` alone will not detect. Add a second contract test using a Unicode case-mapping example with independently determined expected result; clearly state whether full Unicode case folding or `.lower()` is the public contract. Add a test for invalid elements in the list. Do not change the original test oracle to accept uppercase output.

## 11. Guided practical D — corrective release and rollback rehearsal

**Purpose:** recover using previously approved bytes rather than rewriting release history. In the runner the bad final candidate is not promoted, so the recovery is a local rehearsal of selecting the known good baseline, not evidence that a live deployment was rolled back. The old stable wheel is verified against its earlier manifest, installed in a new environment and tested with the baseline contract. The feature introduced later is absent, so consumers requiring the new feature cannot blindly roll back the library alone. A rollback plan must cover application dependencies, data schemas, model artifacts and configuration too.

The driver creates a new corrective candidate `0.2.1` with lowercase behavior restored and the added feature, builds a new artifact set, runs five tests and promotes those bytes to a new stable folder. Since 0.2.0 was rejected locally, using 0.2.1 instead of rebuilding the rejected number is a conservative teaching policy, not a requirement to skip unused private versions. A never-published, never-shared candidate can sometimes be replaced according to local policy; once published or consumed, treat identities as immutable. Changelog entries explicitly describe the rejected candidate and first approved stable feature release (the release record is the authority for promotion status). A real release note must not describe a candidate as released merely because it has a tag.

### 11.1 What to do after a real release incident

1. Stop promotion and contain the incident; preserve the evidence, affected artifact IDs, logs and scope. Avoid deleting evidence or blaming individuals based on commit history.
2. Identify consumers, exact installed versions, artifact hashes, compatibility and whether security or data integrity is affected. For credentials or compromised publishing identity follow the separate security incident policy.
3. Restore a previously approved, still safe deployment if compatible; use approved lockfiles/artifacts and test rollback. Some data migrations are irreversible and require recovery or forward-fix instead. A known older version may contain a vulnerability; do not restore it solely because it worked yesterday.
4. Prepare a reviewed corrective change and new appropriate version, document impact and migration, build from its commit, retest and reauthorize. A patch is appropriate only if compatible under the project's policy. A breaking fix may need a major release.
5. Consider an authorized index-level yank if needed to discourage installing a problematic release. PyPI yanking is generally non-destructive; exact pins may still select yanked releases and existing installations are not removed. It is not a deployment rollback. Deletion is disruptive and does not permit safe replacement of previously used distribution filenames. Do not assume yanking/deletion repairs caches or installed consumers. Only authorized maintainers should act on a real repository.
6. Communicate recovery instructions, known affected versions and follow-up actions; capture a post-incident review with preventive controls, not blame.

**Acceptance D:** baseline recovery uses the original manifest hash of the wheel and five tests pass; new 0.2.1 artifact metadata matches its tag and docs, five tests pass and no actual external publication occurs. The final output should include `PASS: local rehearsal only; no remote configured` and `PASS: temporary directory removed`. Preserve logs outside the temporary root if needed: use your shell's ordinary redirection to a new file in your workspace (avoid overwriting previous evidence). Example `python release_lab.py > release-run.txt 2>&1` on POSIX/PowerShell. In PowerShell version-specific native-output encoding can differ; inspect the file. The expected summary for a full run is four version builds, five consumer test phases, 20 passing tests in the four positive phases, four passing plus one intentionally failing test in the rejected phase; all eight explicit gate rejection scenarios should match. Do not report 25/25 successful product tests. The negative phase is successful only as a failure-detection experiment. Compare your results, not merely the printed final success line.

## 12. Systematic troubleshooting and common misconceptions

| Observation | Investigate first | Corrective action | Avoid |
|---|---|---|---|
| Tag/version mismatch | Tag peeled commit, metadata in that commit, normalization | Review expected version and candidate; create new correct candidate if required | Force-moving shared tags |
| Clean checkout required | `git status`, ignored/generated files, source export policy | Review and commit only intended files or use clean checkout | Blind staging or destructive cleanup |
| Changelog mismatch | Version heading, actual reviewed changes | Sync docs and review contents | Editing only the heading to hide a breaking change |
| Backend unavailable | Builder interpreter, declared build requirements, approved artifact source | Provision reviewed dependencies and rerun | Arbitrary index or disabling more checks |
| Wheel metadata mismatch | Name normalization, PEP 440 identifier and specifier semantics | Compare parsed values, then inspect unexpected changes | Comparing unordered constraint strings literally |
| Source tests pass but installed tests fail | Artifact inventory, resource inclusion, import origin | Fix build inputs and test a newly built candidate | `sys.path` hacks to import checkout |
| `pip check` passes but API test fails | Actual behavior and independent oracle | Fix the regression, add tests | Treating dependency check as functional test |
| Digest mismatch | Exact artifact name, manifest hash and authorized source | Quarantine, restore approved bytes or build and reapprove | Updating hashes merely to pass |
| Wrong or extra artifact | Inventory and staging isolation | Recreate empty output area | Uploading every file from old `dist/` |
| OIDC/publisher rejected | Provider, workload identity, project and environment configuration | Review protected workflow and registration | Broadening privileges to make it work |
| Partial remote upload | Query authoritative index inventory and compare intended bytes | Stop, reconcile and follow approved policy; new release if needed | Blind retries, overwriting same filename |
| Nonidentical independent builds | Timestamp, toolchain, dependency and archive inputs | Compare archive contents, pin/review inputs | Declaring reproducibility without a second build |

Debug one boundary at a time: identify expected versus observed state; record command, exit status, artifact/commit identifiers, versions and environment; formulate a falsifiable hypothesis; run the smallest targeted diagnostic; change one cause; rerun the relevant tests and regression suite. Do not reveal environment secrets in logs. A retry is appropriate for a transient infrastructure failure only with a safe idempotency strategy; a deterministic failing test needs correction, not repeated execution. A version change without evidence can propagate incompatibility into downstream systems.

**Complexity:** manifest generation reads O(total artifact bytes) with O(largest file size) peak memory in the small fixture because `read_bytes()` is used. For large ML packages, use streaming SHA-256 with bounded buffers and file-size policy; the time remains linear. Test/verification latency includes process startup and environment provisioning. Avoid unbounded archive extraction and untrusted source processing; the lab uses the data filter for a self-generated archive but is not a general resource-limited archive sandbox.

## 13. Industry applications and architectural reasoning

| Discipline | Concrete release problem | What to apply |
|---|---|---|
| Software engineering | Shared validation SDK changes behavior | Stable public contract, consumer tests, semantic change notes |
| Data engineering | ETL transformation changes schema or null semantics | Schema-version mapping, test fixtures, backfill/rollback compatibility |
| Backend engineering | Client SDK changes retry behavior | Contract tests, migration notes and controlled promotion |
| DevOps/platform | Build matrix generates artifacts for multiple OS targets | Immutable inventories, approved run identity, job separation |
| ML/MLOps | Feature normalization changes training/serving consistency | Pin package and model/schema identity, test representative data, reversible rollout |
| Generative AI | SDK changes prompt serialization or token-counting rules | Version and evaluate output contract, explicit migration, cost regression checks |
| Agent engineering | Tool SDK changes argument/response format | Validate tool contracts and consumer compatibility, authorize release separately |
| AI infrastructure | Native inference bindings need different platform artifacts | Python/ABI/platform matrix, digest verification, separate infrastructure tests |

Do not infer model quality, latency or cost savings from a package test alone. A release system makes it possible to associate separate evaluation results with exact versions. If an embedding package changes tokenization, tests should include known tokenization cases, downstream retrieval evaluation and dependency/environment identity; advanced ML evaluation belongs later.

**Proposed ADR:** context: an internal feature library is used by two independently deployed services. Options: manual build and copy (low setup, high risk of inconsistent evidence); automated version selection and publication on every push (fast but wrong trust boundary); automated local build/verification with separate explicit promotion (chosen for this case). Decision: static project version, reviewed changelog, annotated tag, exact artifact digest and gate; use a local build runner first. Consequences: extra venvs and test time, small evidence-storage overhead; simpler incident reconstruction. Reconsider if native artifacts, frequent release cadence or enterprise policy justify a dedicated CI workflow. Verify with the failure experiment and independently reproduced consumer tests. This is a context-specific decision, not a mandatory architecture for every library.

## 14. Independent engineering exercises — no complete solutions supplied

Use only new local fixtures and approved tools. For each exercise retain requirements, version/environment record, diff, positive and negative tests, actual logs and a short decision record. Record deviations and cleanup. Start without AI; graduated hints are optional. Each exercise can be performed in a disposable directory, with no external publication. Do not edit the guided test or skip requirements to manufacture a pass.

### E1 — version decision and documentation review (foundation)

**Problem:** A stable library at 1.3.4 exports `clean_code(raw)` and promises lowercase ASCII identifiers, `ValueError` for blanks. Proposed changes: (a) improve docs, (b) add optional validation mode with unchanged default, (c) remove lowercase normalization, (d) repair a bug where a blank was accepted. For each choose a version or no release, explain policy assumptions and note consumer impact. Design a change log and release note for one compatible feature and one breaking change, including migration examples and supported-version statement. Compare `1.3.5rc1`, `1.3.5` and `1.3.5.post1` using `Version`. Inputs: supplied changes; output: table, changelog and version-ordering script. Constraints: do not infer compatibility from signatures only. Hints: identify existing valid calls; define stable policy; verify comparisons using a trusted parser. Test normal and invalid version strings, boundary constraints and preview selection in your chosen resolver if available. Acceptance: justified choices, correct ordering, no false compatibility or release claims. Remediate by reviewing sections 3–4.

### E2 — preflight and version management (intermediate)

**Problem:** Design a small preflight script for a fresh Git repo with static project metadata, an annotated local tag, README and changelog. Inputs: reviewed checkout and expected canonical version; outputs: explicit pass or nonzero failure with specific diagnostic and full resolved commit. It must reject a dirty tree, wrong tag commit, tag/version mismatch, missing or stale documentation heading and malformed version. Test duplicate tags and a missing tag as distinct failures; do not force-rewrite existing tags. Use `subprocess.run` argument arrays, `tomllib` and `packaging.version.Version`; no `shell=True`. Document which fields are authoritative and which are generated. Hints: inspect exit statuses; resolve a tag as a commit; compare canonical values; keep source export separate. Acceptance: independent test matrix with actual negative outcomes, clear evidence, no global Git configuration or remote changes. Consider how a dynamic version backend would change the contract, but don't implement it unless justified. Clean up only your new fixture.

### E3 — artifact gate with independent approval (advanced)

**Problem:** Implement a local gate that accepts an immutable expected manifest digest and staged directory plus destination identifier, not a user-controlled shell command. It must reject missing/extra files, wrong digest, renamed file, unapproved destination, invalid schema, failed tests and preexisting release identity. Inputs: synthetic tiny wheel or dummy data in a local test directory, explicit trusted approval fixture; outputs: accepted copy and evidence or fail-closed diagnostic. Use streaming SHA-256 and bounded size; ensure manifest filenames are basenames, reject symlinks and unsafe paths, avoid concurrent writes. Model atomic promotion or describe its limitations and test simulated interruption. Hints: separate validate and move; compare entire inventory; bind destination and manifest in approval; create a new temporary staging directory before committing a local promotion. Do not implement actual authentication or network publishing. Acceptance: positive and controlled failure evidence, independent approval fixture not recomputed from tampered data, existing release untouched. Document that a hash does not establish authenticity; revisit file 06 if needed.

### E4 — corrective release and consumer compatibility (advanced)

**Problem:** Extend an independently implemented library with a new optional behavior; build a baseline and new candidate, introduce a controlled breaking regression and use a test that detects it. Design a correction and rehearse restoring an approved older artifact into a fresh environment. Include one dependent consumer that cannot use the baseline unless its own code is rolled back. Input: synthetic strings or numbers; output: two approved artifact sets and a quarantined failure, changelog, release notes and recovery instructions. Use a reviewed build environment; no external account or repository. Hints: define old behavior first; preserve test oracle; verify import origin; compare manifest digests; choose a new version policy. Acceptance: actual tests distinguish accepted/rejected releases, recovery verifies old bytes and compatible consumer, notes identify limitations, no test weakening. If platform tools absent, document blocker rather than fabricating output. Review cost and maintenance trade-offs.

## 15. Integrated mini-project — release a reusable feature-validation library locally

**Business context:** two teams need a shared validator, and they need auditable upgrades without publishing internal code. Implement a small package with two functions of your own choosing (e.g., validate feature labels and count invalid rows) with documented input/output and exception contracts. This is not the original module project brief; it is a scoped lesson exercise that prepares for `Projects/01-build-and-install-a-local-wheel.md`.

**Prerequisites and stack:** sections 1–14; Python 3.13, standard library, reviewed setuptools and build frontend, pip/venv, Git, packaging parser, unittest (or reviewed pytest). Use a disposable repo with `pyproject.toml`, `README.md`, `CHANGELOG.md`, `src/<your_import_name>/`, tests and local scripts. Create all files only in your learning workspace. No GPU, cloud, external publishing or service. Use an approved local tool environment and independent test oracles. Limit artifact sizes and test time; no secret or real business data.

**Architecture:** domain functions are pure where practical; tests exercise public behavior; release preparation writes version/docs; builder produces distributions from committed source; verifier checks metadata, clean-installed API and hashes; approval gate binds inventory and allowed local destination; recovery selects retained approved artifacts. Use functions rather than a framework unless complexity justifies it. Document dependency direction and failure behavior. Runtime dependencies should be zero unless justified; if added, record compatible requirements and use approved offline resolution, not `--no-deps` to bypass them.

**Implementation milestones:**

1. Define contract, acceptance tests, supported Python range and version policy; make a reviewed baseline commit and tag.
2. Write a changelog and release notes for a compatible feature. Create a version preparation procedure; do not duplicate version authority unnecessarily.
3. Build wheel and sdist from exact source; inspect metadata, compatibility and included files. Record environment, tool versions and artifact hashes. Verify a clean install outside the checkout.
4. Add a controlled incompatible change to a candidate. Preserve baseline tests, verify rejection and capture diagnosis. Create a corrective version and retest without rewriting approved history.
5. Implement a separate local approval and promotion policy; test invalid approval and tampering. Prepare a CI job diagram with permission boundaries; keep actual publication disabled.
6. Restore approved older artifact and demonstrate compatible consumer, then explain when a forward fix is safer. Write a concise ADR and operational runbook with limitations and resource cleanup. Independently review dependencies and license status; do not claim legal compliance without evidence.

**Acceptance:** 100% required functional tests pass for each approved artifact; negative candidate fails intended behavior and cannot promote; no extra or altered artifact is accepted; old approved digest remains unchanged; version/tag/metadata/docs consistent; clean consumer import proven; no external actions; evidence includes logs, diff, manifest and approval decision; documented support scope matches tested environments. For source and installed tests record independent expected values. Run applicable approved static checks (Ruff and mypy from Module 08) or explicitly record why unavailable. Do not count static checks as behavior tests. Include one deliberate dependency or configuration failure and demonstrate recovery. Project deliverables: local repo, contract, change log, notes, two or more approved artifact manifests, failed-candidate evidence, test results, ADR, recovery runbook, and short review. No complete reference solution is supplied; design choices are part of the assessment.

## 16. Knowledge assessment and independent technical defence

Answer without AI or notes initially. For each, give the reason, a counterexample and evidence where applicable; compare with lesson after the attempt. Do not just memorize command flags.

1. Distinguish a version, commit, tag object, wheel and deployed environment.
2. Why can two builds of one commit have different hashes?
3. When is SemVer meaningful? Is 0.x necessarily stable?
4. Which version change is appropriate for removal of a public parameter, and why?
5. Explain why PEP 440 and SemVer are not interchangeable, with a concrete suffix example.
6. Order `2.0.dev1`, `2.0a1`, `2.0b1`, `2.0rc1`, `2.0`, `2.0.post1` and explain why string comparison fails elsewhere.
7. What is the difference between `~=1.4` and `~=1.4.2`? Does either prove compatibility?
8. How might a resolver treat pre-releases? Why should a preview environment use explicit selection?
9. What is a public API behavior change without a signature change?
10. Explain the difference between a changelog, release note and Git log.
11. Why should the changelog and README be synchronized with metadata before a release?
12. How does an annotated tag differ from a signed tag and a branch?
13. What does peeling a tag to a commit prove? What does it not prove?
14. Compare static project version with backend-derived version. What could fail in a source archive?
15. Why might a library keep maintenance branches? When is one main branch simpler?
16. Why must the release test run against the installed wheel outside the checkout?
17. What is the difference between `pip check`, smoke testing and contract testing?
18. In the guided lab, why can the new feature test pass even when normalization is broken?
19. Why compare the entire artifact inventory and not only one expected file?
20. Why does hashing both the manifest and wheel fail to prove identity if an attacker controls approval?
21. Explain build-once promotion and how it differs from reproducible-build verification.
22. Where should CI receive publishing permissions? Why must pull-request tests not have them?
23. Explain what yanking does not do. How would you decide between rollback and corrective release?
24. If AI proposes changing an expected test value to make a candidate pass, how do you independently evaluate its claim and preserve test integrity?

**Practical defence:** in a new fixture reproduce a tag/version failure and artifact tampering failure without referring to the guided driver; explain each command, why the failure is relevant, and how a correct change is distinguished from suppression. Draw the data and trust flow on paper. Explain why the approval digest in the guided code is a simulation, not real identity authentication. Explain the memory and time costs of hashing and how you would change them for larger files. Compare a manual process and automated process for your package, and justify the chosen level of automation.

## 17. Completion evidence, mastery gate and remediation

Record evidence in your own learning notes or approved completion-evidence template when available. Use the following local evidence structure as a temporary teaching convention, not a replacement for the official template.

| Field | Learner entry (fill after execution) |
|---|---|
| Environment | Python implementation/version, OS/arch, pip, Git, uv, backend, packaging, approved source |
| Source identity | Commit and candidate tag, clean-source proof, diff review |
| Contract | Public behavior, supported range, change classification and version rationale |
| Artifacts | Names, metadata, SHA-256, manifest and approved destination |
| Tests | Actual command/exit status, normal/boundary/invalid cases, failed candidate diagnostics |
| Recovery | Previously approved artifact identity, consumer compatibility and corrective result |
| Security | Dependency source, credential-free local workflow, simulated vs real controls |
| Limitations | Untested Python/OS/build modes, missing tools, assumptions and open risks |
| Independent defence | What you implemented without AI, why changes are correct, remaining gaps |

Proposed lesson rubric (100 points): version policy and metadata 20; changelog/tag/source reasoning 15; build and installed tests 20; evidence/integrity and authorization 20; corrective/recovery strategy 10; independent implementation and defence 15. A proposed threshold of 80/100 is a study aid, not the official stage gate. Hard vetoes: unsupported claims of actual publication, unsafe external actions, secrets in evidence, missing intended negative result, weakened acceptance tests, unexplained material changes, unverified artifacts or unresolved critical security/correctness issue. A high numerical score cannot override a veto. Learner mastery requires independent evidence; reading the lesson or reproducing the author run is not enough.

Remediate by topic: if versions are confused, compare `Version` objects and specifiers; if tag/source mismatch is confusing, inspect the local Git objects and repeat E2; if metadata comparison fails, read normalized internal values; if installation tests fail, confirm interpreter/import origin; if digest gate fails, identify expected approved bytes before changing any hash; if automation/security reasoning is weak, revisit file 06 and draw the privilege boundaries. Repeat the negative cases with an independent fixture, then retest. Use AI only after your initial attempt; review actual diffs, tests and docs, never accept fabricated tool outputs, and explain every change without assistance. The author run is evidence for the local teaching implementation, not evidence of your execution or production readiness.

## 18. Summary and next scheduled lesson

Release engineering coordinates version policy, consumer communication, source identity, build, verification, authorization and recovery. SemVer communicates compatibility intent; PEP 440 makes Python version identifiers comparable. A tag is a source reference, not an artifact signature. A manifest binds the exact files to recorded evidence, but requires a trusted approval mechanism. Build and test before promotion; promote the same verified bytes; do not publish a broken candidate or overwrite a published identity. Preview, stable and corrective releases require deliberate decisions. Restore operational state with known safe, compatible artifacts and preserve incident evidence. A package version does not establish the correctness of an ML model or system.

Next scheduled file: [11-build-install-smoke-test-and-release-checklist.md](11-build-install-smoke-test-and-release-checklist.md) (category 52/77, module 10/18; link becomes available when generated). It expands the release-readiness gate; file 09 and file 10 establish private-index and supply-chain preflight before actual publication. Do not proceed until you have completed the prerequisite and mastery checks or recorded remediation.
