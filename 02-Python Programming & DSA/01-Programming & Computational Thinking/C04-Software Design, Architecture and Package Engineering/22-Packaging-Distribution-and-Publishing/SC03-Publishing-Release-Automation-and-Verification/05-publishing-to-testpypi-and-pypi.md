# 05 — Publishing to TestPyPI and PyPI

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C04-Software Design, Architecture and Package Engineering/`  
> **Module:** `22-Packaging-Distribution-and-Publishing/`  
> **Subcategory:** `SC03-Publishing-Release-Automation-and-Verification/`  
> **Schedule:** 49/77 (category), 07/18 (module)  
> **Teaching baseline:** CPython 3.13, setuptools, uv, pip; Twine for the documented publishing interface.  
> **Suggested study:** 6–9 hours, including independent work. Completion depends on evidence, not time.

## 1. Purpose, prerequisites and learning outcomes

You have built an installable library, inspected wheels and source distributions, declared compatibility requirements, and learned to install commands and extensions. But suppose a colleague working on a different computer wants to install your library by name and version. Sending the source folder over email is inconvenient. They need a reliable place to discover versions and obtain the exact distribution files you intended to deliver. A Python package index solves that distribution problem.

Publishing is not just a file transfer. It creates an externally visible software release that other engineers, applications and automated systems may depend upon. A wrong version, a missing resource, an exposed credential or an unauthorized destination can turn a successful upload into an incident. This lesson teaches the journey from a reviewed source tree to an approved artifact set and then to a separately authorized release. It also teaches you how to prove that a consumer can install and use the result.

**No external release is required.** The mandatory practical work builds genuine distribution files, installs them locally, creates a miniature file-based index to rehearse destination separation, tests integrity failures and produces a release decision. The local index is not TestPyPI or PyPI, and no account, credentials, upload, name reservation or network service is needed. All real publishing procedures in this lesson are documentation-only until separate explicit authorization is obtained. The module roadmap requires completing the supply-chain and licensing preflight in Files 09–10 before any external publishing exercise.

### 1.1 Prerequisite diagnostic

| Prerequisite | Demonstrate before beginning | Remediation |
|---|---|---|
| Module 08: layout, dependencies, environments and documentation | Explain source versus installed package, runtime versus build dependencies, `python -m pip` and README | Recreate a src-layout library in a venv |
| Module 16: public API and compatibility | State inputs, outputs, failures and stability expectations for a public function | Write an API contract and negative test |
| Module 22 Files 01–02 | Explain frontend/backend, build isolation, wheel and sdist; inspect both | Repeat the local wheel exercise |
| Module 22 File 12 | Explain `requires-python`, version constraints, dependency pinning and compatibility matrix | Evaluate minimum and maximum eligibility |
| Module 22 Files 03–04, 08 | Explain installed entry-point metadata, plugin trust and distribution ownership | Trace one installed distribution |
| Module 09 testing; Module 17 security; Module 18 production habits | Show a real negative test and explain least privilege, secret handling and failure recovery | Review testing and security basics |
| Computer Fundamentals and Module 14 | Use terminal, paths, files, archives, hashes and subprocesses | Practice with a disposable folder |

Previously generated lesson candidates do not prove that you completed their learning activities. Remediate any gap before proceeding with build and installation commands.

### 1.2 Outcomes

By the end you should be able to explain project/release/file/index identity; distinguish upload, download and project-display endpoints; prepare, inspect and validate distributions; explain Twine versus build tools and installers; compare TestPyPI with PyPI; choose an approved publishing identity and destination; reason about immutable filenames, partial releases and version conflicts; construct a manifest; verify installed behavior from an unrelated directory; diagnose controlled failures; and make a defensible release or no-release decision without AI.

Study in this sequence: theory (§§2–7), guided experiments (§§8–11), failure diagnosis (§12), industry reasoning (§13), independent practice (§14), mini-project (§15), assessment and mastery (§§16–17). Do not move to the next topic merely because a command succeeded.

## 2. Python package indexes from first principles

### 2.1 What problem does an index solve?

Imagine a team with three libraries: `feature-cleaning`, `evaluation-tools` and `inference-client`. Each has its own version history. A developer needs a compatible release of the second package. Without a catalog, the developer must know where every artifact lives. With an index, an installer can discover candidate distribution files for a project, evaluate versions, Python compatibility and other constraints, retrieve an appropriate file and install it in the intended environment.

An index is an organized discovery and distribution service, not a Python import system or a Git repository. The source repository tracks editable source and history. The package index makes distribution artifacts discoverable. A model registry holds trained model artifacts and associated metadata; it is not necessarily a Python package index. A container registry distributes container images. A Python library may reference any of these, but each has a different lifecycle and security boundary.

| Term | Meaning | Teaching example |
|---|---|---|
| Source project | Editable source and build configuration | `project/pyproject.toml` |
| Distribution project | Packaging identity used by an index or installer | `c04-release-rehearsal-demo` |
| Import package | Name used in Python code | `c04_release_rehearsal` |
| Release | A particular version of a distribution project | `0.1.0` |
| Artifact | One distribution file belonging to a release | A wheel or sdist |
| Index | Service or catalog for finding candidate artifacts | PyPI, TestPyPI |
| Publisher | Authorized actor or workflow sending distribution files | Maintainer or release pipeline |
| Consumer | Environment installing a distribution | A new virtual environment |
| Manifest | Reviewed list of artifact names, sizes and digests | JSON inventory |
| Promotion | A controlled decision to make an already validated artifact available at another destination | Test rehearsal to production release |

One release can have multiple artifacts: an sdist, a pure Python wheel, or multiple wheels targeted at different interpreters and platforms. A version is not a single file identity; you need the exact filename and digest to identify one artifact. A wheel's import package need not resemble the distribution name. Files 02 and 08 already taught these distinctions; here we apply them to index resolution.

### 2.2 The discovery mechanism

```text
Consumer command: install project==version
              |
              v
       package installer
              |
              | discover project candidates
              v
       Simple Repository API
              |
              | links + optional hashes and metadata
              v
       select compatible candidate
              |
              | retrieve artifact and verify policy
              v
       install into target interpreter
              |
              v
       import + behavioral verification
```

An installer may use a standardized simple repository interface with HTML or JSON representations. For a normalized project name, a project-specific response identifies available files. The links can point to an artifact storage location different from the catalog host. Compatibility metadata may help reject candidates early, and the installer considers version constraints, wheel tags and dependencies. The index does not guarantee that every compatible-looking file is safe or that the chosen release satisfies your business requirements.

A project-name search in the browser and an installer's package discovery interface are not the same thing. A browser-oriented project page is helpful for humans; the Simple Repository API is intended for packaging clients. A release page may look correct while the wheel lacks an expected file. Likewise, a wheel can install while its README is misleading. Verify each boundary separately.

### 2.3 Names and normalization

Package indexes compare normalized distribution names. In the standard normalization algorithm, consecutive runs of hyphen, underscore or period are replaced by one hyphen and letters are lowercased. Consequently `Feature.Tools`, `feature_tools` and `feature-tools` refer to the same normalized identity. They cannot be used to evade an existing project name. Import statements have their own Python syntax and resolution rules; do not infer an import name from the index identity alone.

Read and predict this small demonstration before running it with a normal Python interpreter. It does not contact an index and is not a complete validator of permitted names.

```python
import re


def normalize(name: str) -> str:
    return re.sub(r"[-_.]+", "-", name).lower()


for name in ["Feature.Tools", "feature_tools", "feature--tools", "featuretool"]:
    print(name, "->", normalize(name))
```

Expected: the first three normalize to `feature-tools`; the fourth remains `featuretool`. Time is linear in the length of an ordinary name for this simple pattern; output memory is proportional to the length. Real packaging names must also meet the permitted name syntax and index policy. A normalized match is not proof of ownership or authenticity. Typosquatting uses similar-looking identities; dependency confusion exploits ambiguous sources for a name. Check the canonical owner and the authorized source rather than trusting spelling or popularity.

## 3. PyPI, TestPyPI and local artifact storage

### 3.1 Compare destinations before thinking about commands

PyPI is the public production Python package index. TestPyPI is a separate public testing instance with its own accounts, projects and data. TestPyPI is useful for rehearsing packaging tools and inspecting the display of a release; it is not a secure private repository, backup or durable staging service. Its data can be pruned. Identical names on the two services need not belong to the same publisher, and a package or dependency present on one need not exist on the other.

| Dimension | Local rehearsal | TestPyPI | PyPI |
|---|---|---|---|
| Destination | Disposable filesystem only | Separate public test index | Public production index |
| Account/token | None | Test-specific account and authorization | Production account and authorization |
| Availability | Local files only | Public, subject to test-service policies | Public, subject to production policies |
| Dependency catalog | Only synthetic files we provide | Independent catalog | Production catalog |
| Release meaning | Engineering practice, not public distribution | External test publication | Consumer-facing release |
| Approval | Local exercise permission | Explicit separate external approval | Explicit production approval |
| Confidential source allowed? | Only within approved internal boundaries | No | No |

For this lesson, treat the local rehearsal as a mandatory stage, not as a claim that you have published to either public index. A public test index is not safe for proprietary customer data, unfinished proprietary source, internal endpoints, API keys, model weights, licensed corpora or credentials. Test publication can be copied by third parties; removing it later does not undo exposure.

### 3.2 Three kinds of endpoint

These are reference values for authorized operations; merely knowing an endpoint does not authorize using it.

| Purpose | TestPyPI | PyPI |
|---|---|---|
| Human-facing website | `https://test.pypi.org/` | `https://pypi.org/` |
| Upload endpoint | `https://test.pypi.org/legacy/` | `https://upload.pypi.org/legacy/` |
| Installer index | `https://test.pypi.org/simple/` | `https://pypi.org/simple/` |
| Project page pattern | `https://test.pypi.org/project/<name>/` | `https://pypi.org/project/<name>/` |

Do not send a package to the `/simple/` URL using a publishing client; that interface is for discovery. Do not use the upload endpoint as the installer index. Use HTTPS and normal certificate validation; never fix a certificate error by disabling verification. A URL should come from trusted documentation and explicit policy, not from an arbitrary repository README or a generated command.

### 3.3 Separate permission and identity

An account that can administer a production project does not automatically have rights on TestPyPI. Check project membership and role on the intended service. Verify email and meet the service's account security requirements, including two-factor authentication where required. Existing projects can have owners and maintainers with differing management rights; do not assume permission to alter project administration merely because upload permission exists. For an initial release, check the intended name under index policies and confirm authorization to establish the new project. Public name availability is not a reservation or trademark clearance. Do not upload dummy files to squat on a name; PyPI does not require Twine pre-registration. An initial accepted file can create the project/release, so the first upload is itself an external action.

## 4. The release pipeline and tool responsibilities

### 4.1 Separate stages and failure domains

```text
reviewed source + version + build requirements
              |
              v
       build frontend (build / uv)
              |
        PEP 517 hooks
              v
       backend (setuptools / Hatchling)
              |
              v
       wheel + sdist (immutable candidate bytes)
              |
      metadata review + tests + license/security preflight
              |
      exact artifact manifest + destination-specific approval
              |
       +------+---------------------------+
       |                                  |
       v                                  v
  local rehearsal                   authorized publisher
  (mandatory here)                  (external, optional)
       |                                  |
       v                                  v
  local index install                TestPyPI / PyPI
       |                                  |
       +---------- consumer verification-+
```

The build frontend invokes backend hooks; the backend decides how source becomes a distribution. Twine is a publishing and distribution-checking tool. `pip` is an installer and resolver that can also invoke builds when required; it is not an upload tool. `uv` supplies several distinct workflows, including building and publishing, but `uv build` does not publish anything. Choose one reviewed build workflow; don't combine tools without understanding their outputs and environment selection.

| Operation | Representative tool | What it proves | What it does not prove |
|---|---|---|---|
| Build wheel and sdist | `python -m build` or `uv build` | Files could be produced | Correctness, publishability or confidentiality |
| Parse distribution metadata | Archive reader + metadata checks | Expected fields and payload inventory | Full standard compliance or license compliance |
| Description check | `python -m twine check --strict ...` | Applicable metadata/description checks passed; warnings treated as failures | Upload acceptance, dependency safety, runtime correctness |
| Clean install | `python -m pip install ...` | Installer can select and install a candidate under tested conditions | Every platform works |
| Tests | `unittest` or existing project suite | Tested behavioral contracts | Absence of defects |
| Manifest | SHA-256, filename, size | Identity of reviewed bytes if manifest is trusted | Authorship or safety |
| Publish | Twine, an approved CI publisher or approved uv workflow | Repository accepted some files | Complete release, downstream compatibility or correct version |

A clean `dist/` directory is important. Wildcards can include previous versions, foreign files, signatures, test builds or private artifacts. Inspect the exact directory and list the files explicitly when authorizing a release. Build into a new output directory instead of indiscriminately deleting an existing one. Do not use an old `setup.py upload` workflow. Build and upload should be separate operations so that the exact candidate bytes can be tested before release.

### 4.2 Configuration and metadata

A source project for a synthetic feature-completeness library can declare the following configuration:

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-release-rehearsal-demo"
version = "0.1.0"
description = "Local feature completeness rehearsal"
readme = "README.md"
requires-python = ">=3.13,<3.14"
dependencies = []

[tool.setuptools.packages.find]
where = ["src"]
```

`[build-system]` is for the backend and its build requirements; `[project]` describes the distribution. The backend writes core metadata into the generated artifacts. `name` is the packaging identity, `version` the release identifier, `readme` the long description input, `requires-python` the interpreter restriction and `dependencies` the runtime requirements. The backend-specific finder selects source packages under `src/`. The exact setuptools version and narrow Python interval are deliberate teaching controls, not general library requirements. Actual support policies need matrix testing and a justified version range. A synthetic example omits licensing metadata because it is not approved for public distribution; before publication, determine rights, the intended license, notices and appropriate standardized fields with File 10. Do not infer a license from absence of metadata.

A `pyproject.toml` that parses correctly can still be semantically wrong. Inspect the actual `METADATA` in the wheel and `PKG-INFO` in the sdist; compare `Name`, `Version`, `Requires-Python`, runtime requirements and description type with the intended release. For projects with dynamic metadata, the backend may fill fields during the build; inspect each resulting artifact, not merely the TOML.

### 4.3 Version restrictions and release immutability

PEP 440 governs Python package version identifiers and ordering. Semantic Versioning is an optional compatibility policy; do not assume that every package uses it. Example: `0.1.0rc1` is a pre-release before `0.1.0`, and a default installer may not select it when a suitable final release is available. A `0.1.1` bug-fix version might be appropriate under your policy after correcting a faulty `0.1.0` artifact, but a version change by itself proves nothing.

PyPI does not permit reusing a previously used distribution filename, even after deletion. The same release may accept additional distinct filenames, such as a missing platform wheel, subject to index rules. It is therefore inaccurate to call every release an atomic immutable set: a file identity cannot simply be overwritten, but the set can change through authorized additions, yanking or removal. PyPI's upload API receives files individually; the first accepted file for a version creates the release. The second file may fail after the first succeeds. Treat each accepted artifact as an external state change.

Suppose `analytics-1.2.0-py3-none-any.whl` was accepted and `analytics-1.2.0.tar.gz` failed because its metadata was wrong. Do not blindly rerun the entire upload or use an option that skips existing files as a substitute for verification. Inspect remote filenames, sizes and hashes against the approved manifest. If the sdist can be supplied as the exact approved, valid, not-yet-used file, seek approval for the remaining action. If a rebuild changes the released artifact's intended content or version policy, start a new release decision. Never attempt to replace a used filename by deleting and re-uploading it.

Yanking marks a release/file as unsuitable for normal selection according to the index and installer rules; exact pins can still install a yanked release under applicable installer behavior. Deletion removes files from the service but cannot recall previously downloaded copies. Neither is a universal rollback. A bad release needs a documented incident decision, user notification where appropriate and a corrected release. Credentials or confidential data accidentally included require incident escalation, not merely deleting the release.

## 5. Artifact validation and approval before publication

### 5.1 What should be reviewed?

Start from a known source revision. Check the intended version and target support. Review the code, data, docs, tests, license rights and build requirements. Build into a clean destination. Compare the exact artifact names and metadata against expectations. Inspect both archives separately because sdist contents often differ from the wheel. The sdist may include source configuration, tests, documentation and files that were not installed by the wheel. An accidental secret in the sdist is still published even if no consumer ever builds it.

Inspect archive names without blindly extracting them. Review content for sensitive data, not just filenames. Use bounded size/count checks in controlled exercises; actual production artifact handling needs hardened tooling and resource containment. Do not automatically unpack unfamiliar archives onto a workstation. For a real release, check package resources, license notices, data rights, prohibited assets and dependency provenance. Confirm build/tool dependencies and approved origins. Record independent tests for the wheel and the sdist-built wheel where required. A source archive that builds successfully in one environment can still fail elsewhere.

If Twine is already installed from an approved source in your disposable release environment, a local validation command is:

```bash
python -m twine check --strict dist/c04_release_rehearsal_demo-0.1.0-py3-none-any.whl dist/c04_release_rehearsal_demo-0.1.0.tar.gz
```

This command is documentation-checked and optional in the teaching environment; the core runner below performs a narrower custom metadata check and does not claim to be Twine. `--strict` converts warnings into failures. The command is local and does not upload the distributions; it primarily checks description rendering and applicable metadata. A failure should be investigated and fixed in the source configuration or README, then rebuilt and revalidated. Do not suppress warnings to obtain a green release gate. If Twine is unavailable, record that limitation and continue with the local rehearsal; do not install an unreviewed replacement. A complete real release process must use the approved validation tools, not merely this exercise's substitute.

### 5.2 Manifest and digest

A digest is a fixed-length representation of file bytes. SHA-256 produces a 256-bit digest, conventionally written as 64 hexadecimal characters. A one-byte edit changes the digest with overwhelming probability. Compare a downloaded file against an expected digest obtained independently from a trusted approval record. A hash taken from the same compromised source as the downloaded file does not establish provenance. Hashing a file after downloading it and immediately declaring the result trusted is circular evidence.

Example conceptual manifest (the placeholders are not valid hashes):

```json
{
  "name": "example-distribution",
  "version": "0.1.0",
  "destination": "test-local",
  "decision": "approve-local-only",
  "artifacts": [
    {"filename": "example_distribution-0.1.0-py3-none-any.whl", "size": 1700, "sha256": "<actual digest>"},
    {"filename": "example_distribution-0.1.0.tar.gz", "size": 1300, "sha256": "<actual digest>"}
  ]
}
```

Real approval also binds the source revision, environment/tool versions, identity of the approver, test evidence, policy version, destination account/project and expiry or release window. The manifest is an input to approval, not the entire approval process. The local exercise uses a generated JSON decision to model the shape of the check, not real authorization or authentication. Store approved records independently from mutable build output. Avoid checking a hash against a manifest that the same untrusted process can silently rewrite. Verification should be immediately before transfer and should use controlled artifact storage to prevent changes between check and use.

If the total artifact size is B bytes, hashing requires O(B) work and bounded streaming-buffer memory; storing a manifest for n files uses O(n) entries. Archive validation time depends on entry count, compression and payload size; limits are engineering safeguards rather than a proof of resistance to malicious inputs. For large native wheels or model assets, bandwidth, storage, CPU and review time are significant costs. Keep model data separate from a lightweight library when deployment needs differ.

### 5.3 Release state and decision table

| State | Evidence required to advance | On failure |
|---|---|---|
| Source reviewed | Correct version, rights, tests, approved dependencies | Return to source review |
| Built | Expected wheel/sdist set | Diagnose backend and build requirements |
| Validated | Artifact metadata, content, tests, manifest | Build a new candidate and invalidate prior approval |
| Approved | Human/policy decision tied to bytes and destination | Do not publish |
| Uploaded (external only) | Per-file server outcomes and remote inventory | Reconcile partial state; no blind retries |
| Consumer verified | Exact retrieved artifact, clean environment and independent tests | Escalate, determine remediation or yank |

A local run ends with a **no external release** decision. A green test run does not authorize anything. A TestPyPI rehearsal does not authorize PyPI. A real production pipeline should separate build, validation and publishing permissions, use protected release workflows, and retain evidence after failure. File 06 owns identity and attestations, File 07 owns release automation, and File 11 integrates the full release checklist.

## 6. Publishing authentication and public responsibilities

### 6.1 Accounts, tokens and roles

Authentication answers who is making a request; authorization answers what that identity can do. A publisher authenticated to an account can still be denied access to a project. Treat an upload token as a bearer secret: possession may allow anyone to perform the token's permitted upload operations. Scope credentials to the smallest project set possible, use a dedicated release identity where policy requires one, and separate test from production credentials.

PyPI supports API tokens for uploads and Trusted Publishing for supported identity-provider workflows. For interactive API-token upload, the conventional username is `__token__`; the token is the password-equivalent secret, including its prefix. The login password is not the API token. Verify email, use required account security controls, and follow service-specific token creation and project-management steps only with approval. Creating a first project may require broader account authorization before a project-scoped token is possible; prefer approved identity workflows or tightly controlled temporary broader credentials with documented revocation. Do not give an automation broad account access simply because it is easier.

Trusted Publishing exchanges a verified short-lived identity from a configured supported environment for publishing credentials. It reduces long-lived secret management but is not a guarantee of safe code or correct authorization configuration. A compromised workflow can still cause a harmful release if it is trusted. Provenance and attestations describe claims about artifact origin or production and require independent verification; they do not replace testing or code review. Detailed OIDC, signatures, attestation formats and CI permissions are deferred to File 06.

### 6.2 Safe secret handling

- Do not place tokens in source, a README, a wheel, an sdist, Git history, shell arguments, URLs, logs, screenshots, chat messages or an AI coding agent's prompt.
- For authorized interactive publishing, use the approved credential mechanism or prompt on a trusted machine; do not echo the credential. In CI, prefer approved short-lived publishing identity; where a token is necessary, store it in the protected secret store, restrict access and avoid logging environment variables.
- A `.pypirc` file can define repository aliases and credentials. Plaintext passwords in it are a risk; prefer storing no secret in the file and use a trusted prompt or approved credential storage. Do not create or edit your real `.pypirc` during this lesson.
- Avoid implicit destinations. An alias may be changed by configuration or environment variables. Review the actual endpoint, credentials context, files and account before an authorized transfer. Use a fresh configuration with explicit endpoints when appropriate; do not rely on defaults or shared workstation secrets.
- If a token is exposed, stop, notify the responsible security owner, revoke or rotate the affected token through an authorized process, inspect activity and remediate the release. Do not assume deleting a file from Git or an index makes the token safe.

For understanding only, a credential-free `.pypirc` layout might look like this:

```ini
[distutils]
index-servers =
    pypi
    testpypi

[pypi]
repository = https://upload.pypi.org/legacy/

[testpypi]
repository = https://test.pypi.org/legacy/
```

Twine can use these aliases. A token is intentionally absent. Configuration is not proof that the active credential belongs to that index. Do not paste real secrets into this example. The runner below neither reads nor writes your actual configuration; its children use a restricted environment and temporary home.

### 6.3 Documentation-only real TestPyPI workflow

**STOP: these are not tasks to execute now.** External publication requires explicit separate authorization, ownership confirmation, preflight from Files 09–10 and approved credentials. The synthetic lesson distribution is never to be uploaded. Use the official functional guide at <https://packaging.python.org/en/latest/guides/using-testpypi/> when an authorized exercise is planned, and verify the current tool help and index requirements.

1. Obtain approval for the destination, project name and actual intended public content. Confirm ownership/permissions and the separate TestPyPI account, security controls and identity. Never reserve a name on behalf of someone else.
2. Build and review wheel/sdist in a trusted disposable environment. Validate with the approved version of Twine and execute installed-package tests. Review the exact artifact set, content, license and security evidence.
3. Obtain a release decision tied to the exact artifact digests. Immediately before transfer recheck the endpoint and bytes. An authorized operator would invoke a command of this form, substituting only the two approved paths (the examples below are deliberately commented out):

```bash
# DOCUMENTATION ONLY: do not execute during this lesson.
# python -m twine upload --repository testpypi /path/to/approved-wheel.whl /path/to/approved-source.tar.gz
# Equivalent explicit destination form, with verified configuration:
# python -m twine upload --repository-url https://test.pypi.org/legacy/ /path/to/approved-wheel.whl /path/to/approved-source.tar.gz
```

4. If using an approved manual token, supply the username `__token__` and secret through the trusted authentication mechanism; no secret appears in the command. If using an approved Trusted Publishing workflow, the configured identity and destination must match the policy. Observe per-file outcomes, avoid leaking credentials in logs, and stop on failures.
5. Check the project/release on TestPyPI, compare file names, sizes and hashes with your local approval record, and verify consumer installation as in §7. Record what actually happened, including any partial upload. A newly visible project page is not proof that all artifacts are present.
6. Stop. Production release requires a fresh approval for PyPI. If you later publish the same tested artifacts to PyPI, revalidate their digests without rebuilding unnecessarily. If metadata or code changes, they are new candidates and require new verification. The production upload interface uses `--repository pypi` or the explicit production upload endpoint instead of the test endpoint, but no production command is to be run now. A separate production approval must bind the production account/project and exact files; confirm release policy and consumer verification again. The production interface is illustrated below only as a commented reference.

```bash
# DOCUMENTATION ONLY: no production release is authorized.
# python -m twine upload --repository pypi /path/to/approved-wheel.whl /path/to/approved-source.tar.gz
# Alternative explicit endpoint: --repository-url https://upload.pypi.org/legacy/
```

### 6.4 Public distribution responsibilities

A public release makes other people dependent on your engineering decisions. Document the supported Python versions and known limitations, meaningful version changes, licenses, security reporting channels and migration paths. Do not publish internal customer examples or material you lack permission to redistribute. A dependency's ability to be installed does not grant permission to redistribute it under any license. Review license obligations and third-party notices in File 10. For AI packages, check model weights, data provenance, prompt templates, API client examples and embedded endpoints independently. A Python package release is not a license to redistribute every model or dataset referenced by the code.

## 7. Installing and verifying a published distribution

### 7.1 Index selection is a security decision

`--index-url` selects the main discovery index. `--extra-index-url` adds candidate locations; it is not a guaranteed lower-priority fallback. pip can consider candidates across configured indexes and choose an eligible version from any of them. A private package name or a test package can collide with a public project of the same name. Therefore never mix TestPyPI and PyPI casually just because dependency resolution fails. A tool's index-ordering policy may differ from pip's; for example, uv has its own configurable index strategies. Do not transfer assumptions from one tool to another.

If a dependency is absent from the test index, choose an explicit policy. For a dependency-free exercise, `--no-deps` is safe within the specified scope after checking metadata. For a package with dependencies, prepare a reviewed dependency wheelhouse from approved sources and verify hashes; resolve and install that complete set first, or use an approved locked artifact plan. `--no-deps` is not a general fix: the package may install but fail when imported, or a required version may be absent. `pip check` reports declared dependency inconsistencies, but it cannot find undeclared imports, bad API behavior or malicious code.

### 7.2 A safe retrieval plan (external steps are documentation-only)

In an approved test publication exercise, the consumer environment must start clean. Verify the active interpreter, use a disposable venv, disable unreviewed pip configuration and inspect the selected index. In a dedicated process with no unreviewed `PIP_*` environment variables, `PIP_CONFIG_FILE` set to the platform null device (`/dev/null` on POSIX, `NUL` on Windows), and no inherited untrusted paths, explicitly select the index. This disables config-file reading but is not a network sandbox; organizational policy must control network egress and permitted artifact hosts. Do not log secret-bearing environment variables. Use a reviewed, exact requirement and independently approved hashes. The following illustrates a two-step download/install plan for a dependency-free wheel. Use real approved values only in a separately authorized session; the commands are comments, not executable lab tasks.

```bash
# DOCUMENTATION ONLY; no external access is required for the lesson.
# approved.txt contains: owned-project==0.1.0 --hash=sha256:<actual-approved-wheel-digest>
# python -m pip download --index-url https://test.pypi.org/simple/ --only-binary=:all: --no-deps --require-hashes -r approved.txt -d reviewed-downloads
# Review retrieved wheel identity, payload and digest against the approval record.
# python -m pip install --no-index --find-links reviewed-downloads --only-binary=:all: --no-deps --require-hashes -r approved.txt
# python -m pip check
```

Use a newly created, empty download directory. The requirement file must be reviewed for additional sources, options and direct URLs. Hash checking is not an origin guarantee, and the index may provide files from another host; verify source policy. For packages with dependencies, include the complete resolved, pinned and hashed artifact set and verify the install graph. `--only-binary=:all:` prevents source builds in this particular consumer test. It does not prove source compatibility; separately test the sdist build from trusted source as required. A pinned test version plus hash prevents unintentionally installing a different release. A version-only pin cannot prevent every substitution or dependency problem. Avoid reusing an environment containing an already installed distribution, because the installer may consider it satisfied without retrieving the target artifact.

### 7.3 Verify from a consumer perspective

After installation, inspect distribution metadata, version, import location and the active environment. Run tests from an unrelated working directory so source imports cannot hide a missing installed package. Test documented functionality, invalid cases, optional features when applicable and console scripts if declared. Record interpreter and OS, tool versions, exact requirements, selected artifact identity, command exit status, standard output/error and tests. Independently compare results with requirements, not with AI-generated claims. An import alone is not sufficient, and a browser project page is not runtime evidence.

## 8. Guided Practical A — Build and inspect a release candidate

### 8.1 Exercise overview and problem statement

**Difficulty:** intermediate. **Prerequisites:** §§2–7 and the readiness diagnostic. You are preparing a small reusable function for a feature-processing team. Given a list of strings or `None`, return the number of nonblank strings. The exercise focuses on distributing the function, not developing a feature-engineering algorithm. The same artifact must be installable in two independent consumers: directly from a local wheel and through a local index. Establish evidence that the destination and exact artifact set are approved before making files discoverable. A production-local destination must remain empty.

| Input | Expected result |
|---|---|
| `["x", None, " ", "y"]` | `2` |
| `[]` | `0` |
| `["", "\t", "β"]` | `1` |
| `[42]` | `TypeError` |
| `"x"` (not a list) | `TypeError` |

Contract: a list is required; elements are strings or `None`; an empty or whitespace-only string is absent; otherwise a string is present. Return an integer count in `[0, len(values)]`, without mutating the list. Runtime type validation is intentional. Type annotations alone would not reject a bad argument. Counting scans the list and strips each present string; work scales with the number of values and total length of their strings. The function makes two passes for simplicity, and temporary stripped strings may require memory proportional to the longest string. No network or external data is involved.

Release contract: exactly one wheel and one sdist for `c04-release-rehearsal-demo==0.1.0`; declared Python range `>=3.13,<3.14`; no runtime dependencies; exact file identity tied to the local approval; no simulated production publication; no overwrite of an existing staged local release. The custom checks are deliberately scoped to the known fixture, not a general package validator.

### 8.2 Tools and safety preflight

Use an existing trusted, disposable builder environment with CPython 3.13, setuptools 82.0.1 and an approved uv executable (the exercise uses `uv build` with a preinstalled backend). `venv`, `unittest`, `hashlib`, `tarfile`, `zipfile`, `email`, `pathlib`, `tomllib` and `subprocess` come from the standard library. The venv module must be able to bootstrap pip. This lesson does not assume that Twine or the separate `build` frontend is installed. On POSIX and Windows, invoke the actual intended builder interpreter. If your shell's `python` refers to another interpreter, use its full path. Check your working directory, free storage, tool origin and versions first:

```bash
python --version
python -m pip --version
python -m pip show setuptools
uv --version
```

These are inspection commands, not installation. If a tool or exact approved backend is absent, stop; obtain a reviewed local wheelhouse via the Module 08 workflow or record a blocked execution and perform the design-only exercises. Never download a fabricated package or change global Python to satisfy this exercise. Use the pre-provisioned environment rather than disabling a system policy. For an approved isolated build in a separate exercise, the builder can provision reviewed build dependencies in a fresh environment; the runner intentionally uses `--no-build-isolation` with an already selected backend so it need not resolve external packages. This does not prove that an isolated build would succeed.

The runner creates all its projects and two venvs within one temporary directory. It sets a temporary home, cache and pip config-file policy for child processes; copies only explicitly identified files; uses local `file:` index URLs; disables uv index access and automatic Python downloads; does not request network access, credentials or upload. It does not run an HTTP server. This is not OS-level containment: a build backend or dependency can execute code with your permissions, and environment filtering is not a firewall. Run only this reviewed synthetic code and trusted tools, preferably in a network-restricted disposable machine. Do not run arbitrary packages through it. The runner inherits an approved PATH, so confirm it is trustworthy.

Use a non-administrative account; do not run as root/sudo. Allow approximately 300 MB free disk space for the two venvs, caches and logs, and a few minutes for the workflow. These are planning limits, not benchmarks or hard quotas. Each subprocess has a 90-second timeout; output is buffered, so this is not a general process-tree/resource sandbox. The synthetic artifacts are bounded to 2 MiB each, 80 archive entries, 256 KiB of metadata. Archive checks are not safe processing for arbitrary malicious input. Stop if you see unexpected network access, credentials, resource growth, unapproved paths, an unexpected package identity or an unexplained error. On failure, preserve the non-secret diagnostic and terminate the disposable environment; don't change checks just to get a pass.

### 8.3 Temporary project structure

```text
c04-release-<temporary>/
├── project/
│   ├── pyproject.toml
│   ├── README.md
│   └── src/c04_release_rehearsal/__init__.py
├── dist/                        # wheel + sdist
├── consumer/                    # first venv; wheel installation
├── outside/test_installed.py    # independent test location
├── indexed-consumer/            # second venv; catalog installation
├── approval.json                # local-only illustrative decision
├── approved.txt                 # exact pin + independent expected hash
├── test-local/simple/
│   └── c04-release-rehearsal-demo/
│       ├── index.html
│       ├── ...whl
│       └── ...tar.gz
├── prod-local/simple/           # remains empty
└── uv-cache/
```

Backend-generated auxiliary files may exist under the source tree or build staging area. The approved release directory must contain just the intended two artifacts. No extra curriculum directories are needed; write the following runner only in your disposable practice folder. It will create and remove the temporary fixture automatically. To retain evidence, save the console output to a new, explicitly chosen log file outside that temporary root. The runner prints the artifact manifest and exact child commands. No credentials should exist in the run; inspect logs before sharing them.

### 8.4 Complete reproducible runner (Practicals A–D)

Read it first. Trace `manifest`, `stage_local`, `expect_rejection` and `main` on paper before execution. The test package and test source are embedded strings because they are temporary practice fixtures. All four practicals are executed in one run; the following sections explain how to investigate each phase rather than requiring you to execute an upload. Save the block as `release_rehearsal.py` in a new practice directory.

```python
from __future__ import annotations

import hashlib
import html
import importlib.metadata as md
import json
import os
from pathlib import Path
import shutil
import subprocess
import sys
import tarfile
import tempfile
import textwrap
import tomllib
from email.parser import BytesParser
from email.policy import default
from zipfile import ZipFile

NAME = "c04-release-rehearsal-demo"
VERSION = "0.1.0"
IMPORT = "c04_release_rehearsal"
MAX_FILE = 2 * 1024 * 1024
MAX_MEMBER = 256 * 1024
PYPROJECT = '''[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-release-rehearsal-demo"
version = "0.1.0"
description = "Local feature completeness rehearsal"
readme = "README.md"
requires-python = ">=3.13,<3.14"
dependencies = []

[tool.setuptools.packages.find]
where = ["src"]
'''
SOURCE = '''def present_count(values: list[str | None]) -> int:
    """Count non-blank strings; None and whitespace-only strings are absent."""
    if not isinstance(values, list):
        raise TypeError("expected a list")
    if any(value is not None and not isinstance(value, str) for value in values):
        raise TypeError("expected strings or None")
    return sum(value is not None and bool(value.strip()) for value in values)
'''
TESTS = '''import importlib.metadata as metadata
from pathlib import Path
import sys
import unittest
import c04_release_rehearsal as package

class InstalledTests(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(package.present_count(["x", None, " ", "y"]), 2)

    def test_empty(self):
        self.assertEqual(package.present_count([]), 0)

    def test_blank_and_unicode(self):
        self.assertEqual(package.present_count(["", "\\t", "β"]), 1)

    def test_invalid(self):
        with self.assertRaises(TypeError):
            package.present_count([42])
        with self.assertRaises(TypeError):
            package.present_count("x")

    def test_identity(self):
        self.assertEqual(metadata.version("c04-release-rehearsal-demo"), "0.1.0")
        self.assertTrue(Path(package.__file__).resolve().is_relative_to(Path(sys.prefix).resolve()))
        self.assertNotEqual(sys.prefix, sys.base_prefix)

if __name__ == "__main__":
    unittest.main(verbosity=2)
'''


def require(condition: bool, message: str) -> None:
    if not condition:
        raise RuntimeError(message)


def digest(path: Path) -> str:
    require(path.is_file() and not path.is_symlink(), "expected regular artifact")
    require(path.stat().st_size <= MAX_FILE, "artifact too large for lab")
    with path.open("rb") as stream:
        return hashlib.file_digest(stream, "sha256").hexdigest()


def inspect_artifact(path: Path) -> dict[str, str | int]:
    sha = digest(path)
    if path.suffix == ".whl":
        with ZipFile(path) as archive:
            members = archive.infolist()
            require(len(members) <= 80, "too many wheel entries")
            require(sum(m.file_size for m in members) <= MAX_FILE, "wheel too large")
            names = [m.filename for m in members]
            metadata = [m for m in members if m.filename.endswith(".dist-info/METADATA")]
            require(len(metadata) == 1, "expected one wheel METADATA")
            require(metadata[0].file_size <= MAX_MEMBER, "metadata too large")
            raw = archive.read(metadata[0])
            require(f"{IMPORT}/__init__.py" in names, "missing import package")
    elif path.name.endswith(".tar.gz"):
        with tarfile.open(path, "r:gz") as archive:
            members = []
            total = 0
            for member in archive:
                members.append(member)
                total += member.size
                require(len(members) <= 80 and total <= MAX_FILE, "sdist too large")
                require(member.isfile() or member.isdir(), "unexpected member type")
            names = [m.name for m in members]
            metadata = [m for m in members if m.name.count("/") == 1 and m.name.endswith("/PKG-INFO")]
            require(len(metadata) == 1 and metadata[0].isfile(), "expected root PKG-INFO")
            require(metadata[0].size <= MAX_MEMBER, "metadata too large")
            stream = archive.extractfile(metadata[0])
            require(stream is not None, "missing PKG-INFO stream")
            with stream:
                raw = stream.read(MAX_MEMBER + 1)
            require(len(raw) <= MAX_MEMBER, "metadata too large")
            require(any(n.endswith(f"/src/{IMPORT}/__init__.py") for n in names), "missing source")
    else:
        raise RuntimeError("unsupported artifact type")
    require(len(names) == len(set(names)), "duplicate member names")
    require(not any(set(Path(n).parts) & {".env", ".git", "credentials.json"} for n in names), "forbidden example path")
    message = BytesParser(policy=default).parsebytes(raw)
    require(message["Name"] == NAME and message["Version"] == VERSION, "identity mismatch")
    require(message["Requires-Python"] == "<3.14,>=3.13" or message["Requires-Python"] == ">=3.13,<3.14", "Python policy mismatch")
    require(not message.get_all("Requires-Dist"), "unexpected runtime dependency")
    require(message["Description-Content-Type"] == "text/markdown", "description type mismatch")
    print("inventory", path.name, names, flush=True)
    return {"filename": path.name, "size": path.stat().st_size, "sha256": sha}


def manifest(dist: Path) -> list[dict[str, str | int]]:
    files = sorted(dist.iterdir())
    require(len(files) == 2 and sum(p.suffix == ".whl" for p in files) == 1
            and sum(p.name.endswith(".tar.gz") for p in files) == 1, "unexpected artifact set")
    return [inspect_artifact(path) for path in files]


def stage_local(root: Path, dist: Path, approval: dict, destination: str) -> Path:
    # This policy is only for the local exercise, not PyPI authorization.
    require(destination == "test-local", "destination not authorized")
    require(approval.get("destination") == destination and approval.get("decision") == "approve-local-only",
            "approval missing or wrong destination")
    require(approval.get("name") == NAME and approval.get("version") == VERSION, "approval identity mismatch")
    require(manifest(dist) == approval.get("artifacts"), "approved artifact manifest changed")
    target = root / destination / "simple" / NAME
    require(not target.exists(), "local release already exists; refuse overwrite")
    target.mkdir(parents=True)
    links = []
    for item in approval["artifacts"]:
        filename = item["filename"]
        with (dist / filename).open("rb") as source, (target / filename).open("xb") as output:
            shutil.copyfileobj(source, output)
        require(digest(target / filename) == item["sha256"], "copy integrity failure")
        links.append(f'<a href="{html.escape(filename)}#sha256={item["sha256"]}">{html.escape(filename)}</a>')
    (target / "index.html").write_text("<!doctype html><html><body>\n" + "\n".join(links) + "\n</body></html>\n", encoding="utf-8")
    return target


def expect_rejection(label: str, expected: str, operation) -> None:
    try:
        operation()
    except RuntimeError as exc:
        require(expected in str(exc), f"wrong rejection for {label}: {exc}")
        print("EXPECTED REJECTION", label, str(exc), flush=True)
    else:
        raise RuntimeError(f"unexpected success: {label}")


def main() -> None:
    require(sys.version_info[:2] == (3, 13), "use a reviewed Python 3.13 builder")
    require(md.version("setuptools") == "82.0.1", "approved backend not preinstalled")
    uv = shutil.which("uv")
    require(uv is not None, "approved uv executable required")
    with tempfile.TemporaryDirectory(prefix="c04-release-") as temporary:
        root = Path(temporary).resolve()
        env = {k: v for k, v in os.environ.items() if k.upper() in {
            "PATH", "SYSTEMROOT", "WINDIR", "COMSPEC", "PATHEXT", "LANG", "LC_ALL"}}
        env.update({"HOME": str(root), "USERPROFILE": str(root), "TMPDIR": str(root),
                    "TEMP": str(root), "TMP": str(root), "PIP_CONFIG_FILE": os.devnull,
                    "PYTHONNOUSERSITE": "1", "UV_CACHE_DIR": str(root / "uv-cache")})
        outside = root / "outside"
        outside.mkdir()

        def run(args, *, expect=None):
            print("RUN", list(map(str, args)), flush=True)
            result = subprocess.run(list(map(str, args)), cwd=outside, env=env,
                                    text=True, stdout=subprocess.PIPE, stderr=subprocess.STDOUT,
                                    timeout=90, check=False)
            print(result.stdout, end="", flush=True)
            print("EXIT", result.returncode, flush=True)
            if expect is None:
                require(result.returncode == 0, "command failed")
            else:
                require(result.returncode != 0 and expect.lower() in result.stdout.lower(), "wrong failure")
            return result

        print("BUILDER", sys.version, sys.platform, md.version("setuptools"), flush=True)
        run([uv, "--version"])
        project = root / "project"
        package = project / "src" / IMPORT
        package.mkdir(parents=True)
        (project / "pyproject.toml").write_text(PYPROJECT, encoding="utf-8")
        tomllib.loads(PYPROJECT)
        (project / "README.md").write_text("# Local release rehearsal\n\nSynthetic training example. Not approved for upload.\n", encoding="utf-8")
        (package / "__init__.py").write_text(SOURCE, encoding="utf-8")
        dist = root / "dist"
        run([uv, "build", "--offline", "--no-config", "--no-index", "--no-python-downloads",
             "--no-build-isolation", "--no-sources", "--no-create-gitignore", "--python", sys.executable,
             "--out-dir", dist, project])
        items = manifest(dist)
        print("MANIFEST", json.dumps(items, indent=2), flush=True)
        wheel = next(item for item in items if item["filename"].endswith(".whl"))
        wheel_path = dist / wheel["filename"]
        consumer = root / "consumer"
        run([sys.executable, "-m", "venv", consumer])
        py = consumer / ("Scripts/python.exe" if os.name == "nt" else "bin/python")
        pip = [py, "-m", "pip", "--disable-pip-version-check", "--no-input", "--no-cache-dir"]
        run(pip + ["--version"])
        run(pip + ["install", "--no-index", "--no-deps", wheel_path])
        test_file = outside / "test_installed.py"
        test_file.write_text(TESTS, encoding="utf-8")
        run([py, test_file])
        run(pip + ["check"])
        # Recreate a separate environment to ensure an index test cannot reuse an install.
        indexed = root / "indexed-consumer"
        run([sys.executable, "-m", "venv", indexed])
        indexed_py = indexed / ("Scripts/python.exe" if os.name == "nt" else "bin/python")
        ipip = [indexed_py, "-m", "pip", "--disable-pip-version-check", "--no-input", "--no-cache-dir"]
        prod = root / "prod-local" / "simple"
        prod.mkdir(parents=True)
        install = ["install", "--no-deps", "--only-binary=:all:"]
        run(ipip + install + ["--index-url", prod.as_uri() + "/", f"{NAME}=={VERSION}"], expect="No matching distribution found")
        approval = {"name": NAME, "version": VERSION, "destination": "test-local", "decision": "approve-local-only", "artifacts": items}
        (root / "approval.json").write_text(json.dumps(approval, indent=2), encoding="utf-8")
        approval = json.loads((root / "approval.json").read_text(encoding="utf-8"))
        expect_rejection("missing approval", "approval missing", lambda: stage_local(root, dist, {}, "test-local"))
        expect_rejection("wrong destination", "destination not authorized", lambda: stage_local(root, dist, approval, "prod-local"))
        original = wheel_path.read_bytes()
        with wheel_path.open("ab") as stream:
            stream.write(b"controlled drift")
        expect_rejection("artifact drift", "manifest changed", lambda: stage_local(root, dist, approval, "test-local"))
        wheel_path.write_bytes(original)
        target = stage_local(root, dist, approval, "test-local")
        expect_rejection("duplicate", "already exists", lambda: stage_local(root, dist, approval, "test-local"))
        req = root / "approved.txt"
        req.write_text(f"{NAME}=={VERSION} --hash=sha256:{wheel['sha256']}\n", encoding="utf-8")
        command = ipip + install + ["--index-url", target.parent.as_uri() + "/", "--require-hashes", "-r", req]
        published_wheel = target / wheel["filename"]
        with published_wheel.open("ab") as stream:
            stream.write(b"controlled corruption")
        run(command, expect="DO NOT MATCH THE HASHES")
        published_wheel.write_bytes(original)
        require(digest(published_wheel) == wheel["sha256"], "recovery failed")
        run(command)
        run([indexed_py, test_file])
        run(ipip + ["check"])
        require(not list(prod.iterdir()), "production-local must remain empty")
        print("LOCAL REHEARSAL PASSED; EXTERNAL PUBLICATION NOT AUTHORIZED", flush=True)
    require(not root.exists(), "temporary cleanup failed")
    print("temporary root removed: True", flush=True)


if __name__ == "__main__":
    main()
```

Run only after preflight:

```bash
python release_rehearsal.py
```

The child commands are lists of arguments rather than shell strings; paths containing spaces remain single arguments. The runner explicitly passes its intended interpreter to uv and uses the consumer's actual interpreter path to invoke pip. It does not activate venvs or rely on PATH for pip selection. On Windows it selects the `Scripts/python.exe` location rather than the POSIX `bin/python` layout. The exact behavior has to be verified on your platform rather than assumed portable.

### 8.5 Walkthrough of the build and inspection phase

1. `require` is an explicit runtime check that raises a diagnostic; unlike an `assert`, it is not removed by optimized Python execution. The runner verifies the interpreter and backend version before creating artifacts. It looks up uv on an approved PATH.
2. `TemporaryDirectory` creates a unique root. `project` contains the source and configuration. `outside` holds tests separate from the checkout. The runner parses the TOML, then the frontend invokes the backend to build the candidate set.
3. The uv flags are meaningful: `--offline` disables network access by uv; `--no-config` avoids uv configuration discovery; `--no-index` disables package registry use; `--no-python-downloads` prevents automatically downloading Python; `--no-build-isolation` uses the prepared build environment; `--no-sources` ignores uv-specific source overrides; `--no-create-gitignore` avoids an auxiliary output-directory file. `--python` selects the builder interpreter and `--out-dir` selects an empty artifact directory. These flags do not restrict arbitrary code executed by the backend at the OS level. If the local build fails because the backend is absent, stop and provision approved dependencies rather than adding an untrusted index.
4. The `manifest` function checks the number and types of files, then inspects the actual archives. `digest` streams the bytes through SHA-256. `inspect_artifact` uses the wheel's `METADATA` and root sdist `PKG-INFO`; the parser interprets core metadata headers. The fixture expects the backend's equivalent ordering of the two Python constraints. Do not use textual equality like this for arbitrary semantically equivalent version expressions: use a version-specifier parser for a general validator.
5. The archive inventory is printed. There are no extract-to-disk operations here. The example rejects a few obvious forbidden paths, duplicate entries, unexpected types and size thresholds. It is **not** a secret scanner, complete RECORD validator, wheel-tag validator, license audit or secure untrusted archive parser. You must review actual contents and policy evidence; the filename filter merely illustrates one defense-in-depth check.
6. The returned records contain exact file name, byte count and SHA-256. Build timestamps and other environment details may affect bytes, so your hashes may differ from another run. That is normal unless reproducible-build policy promises identical bytes. Use the digest from this run's approved candidate rather than copying an illustrative digest from a previous run.

Expected output shape (not an execution transcript):

```text
BUILDER <version and platform>
RUN [... uv build ...]
Building source distribution...
Building wheel ...
EXIT 0
inventory <wheel> [...]
inventory <sdist> [...]
MANIFEST [ ... actual file names, sizes, sha256 ... ]
```

The exact messages depend on tool version. A source distribution and a wheel are produced; a successful build is necessary but insufficient for publishing. Record the manifest, confirm no unrelated source or data appears in either archive, and explain why changing the README may require rebuilding. Inspect the metadata fields independently from the source declaration. If you have the approved Twine tool, use §5.1 as a separate optional check on a manually retained, freshly reviewed build; do not assume paths exist after the runner deletes its temporary directory. The core exercise intentionally does not run Twine.

**Acceptance A:** exactly two intended files built; expected identity, Python restriction, no runtime dependencies and Markdown description present; inventory reviewed; manifest logged; no public side effect. If a single extra file is introduced, your independent checker must refuse the release rather than silently include or ignore it. The extra-file case is an extension task, not a claimed observation of the guided run.

## 9. Guided Practical B — Clean-install verification and a release decision

**Difficulty:** intermediate. **Goal:** prove the candidate is usable before staging it. Inputs are the genuine wheel from Practical A and the independent tests; output is a documented acceptance or failure. Tools: pip, venv and unittest, all in the isolated teaching workflow. The exact same artifact bytes must be carried forward.

The runner creates a new `consumer` virtual environment, installs only the local wheel with `--no-index --no-deps`, and executes tests from `outside`. `--no-index` excludes registry discovery; the explicit wheel path and empty dependency list remove the need to discover dependencies. The new environment does not inherit installed builder packages by default. The fixture tests count normal, empty, blank/Unicode and invalid input cases; one test verifies version, installed package path and venv identity. `pip check` verifies declared requirements. This is stronger than running unit tests inside the checkout, but not proof of compatibility with other Python releases, platforms or an arbitrary sdist. The runner builds both artifacts through uv (the default build here creates an sdist and then builds a wheel from that sdist); the consumer test covers that wheel, not a second independent rebuild in another build environment. File 02 already owns independent wheel rebuild verification.

Expected results are 5 test methods, all passing, and a clean dependency consistency check. If the import resolves outside the selected venv, stop. If the tests fail, inspect the wheel's package layout and import origin rather than adding the source tree to `PYTHONPATH`. This preserves the consumer boundary. Do not call the release valid just because pip reports installation success.

After passing the checks, the exercise writes `approval.json`, then reads it again. It models a local destination-specific decision: `approve-local-only`, with the exact project, version, and reviewed artifact manifest. This is not a real human approval signature. A release engineer would additionally attach source commit, independent approver identity, validation results, policy version, release window and secure storage references. In an actual organization the builder must not unilaterally approve public publication; this runner is a simplified single-user teaching fixture.

**Independent task within B:** read the tests and add a boundary case for a list of only whitespace, then rerun in a fresh disposable fixture. Do not derive expected results from `present_count` itself. Confirm the original tests remain. Write the exact behavior contract and explain why a green test suite is not release authorization. If you propose a new version, explain whether the public contract changed and which verification must be repeated.

**Acceptance B:** clean venv, installed import under the venv, exact version, tests passing, `pip check` passing, and manifest preserved. No external action. Document test counts, actual status and environment; if your build could not run, report that as blocked rather than copying the expected output.

## 10. Guided Practical C — Model TestPyPI/PyPI separation locally

**Difficulty:** intermediate to advanced. **Goal:** demonstrate that a test destination is not equivalent to production and that publication depends on an explicit decision tied to exact bytes. The file-based catalog is a minimal teaching subset of the simple HTML repository interface; it is not Warehouse, an authentication server, a full private package index or an implementation of the real upload API. It omits TLS, remote authorization, concurrent uploads, real version history, yanking, server validation, JSON API and production operational behavior.

The runner creates `prod-local/simple/` as an empty directory and attempts to install the exact version in a second clean environment using its `file:` index URL. Predict the result: pip finds no matching distribution. The error is expected and checked by both nonzero exit status and message. This is a real local pip resolution failure, not an actual PyPI error.

Next `stage_local` performs policy checks in order: requested destination must be `test-local`; approval must explicitly match that destination and decision; project/version must match; artifact manifest must match the current bytes; target directory must not already exist. It copies with exclusive file creation, rechecks digests and writes an HTML page with relative links and SHA-256 fragments. These links are consumed by pip, not by Python's import machinery. The approval is deliberately simplified and the function is not safe for concurrent or hostile callers; it operates only in the private temporary root with synthetic files. There is no actual HTTP upload, token, external account or remote access.

```text
approval.json -> stage_local -> test-local/simple/<normalized-name>/index.html
                  |
                  +-> verify current manifest
                  +-> copy exact artifacts, verify bytes
                  +-> reject production-local destination
```

Before the successful local staging, the runner exercises four relevant fault scenarios. Three happen before staging; the fourth follows a successful staging.

| Fault | Expected diagnostic | Why it matters |
|---|---|---|
| Empty approval | `approval missing or wrong destination` | Tests alone cannot authorize distribution |
| `prod-local` requested | `destination not authorized` | Separate destination approval is essential |
| Appended bytes to candidate wheel | `approved artifact manifest changed` | The file can retain a parseable ZIP despite byte drift |
| Duplicate local staging | `local release already exists; refuse overwrite` | Prevent blind overwrites in the teaching model |

In the third case, the runner saves the original small wheel bytes, deliberately appends a short synthetic suffix and rechecks the manifest. It restores the original bytes after the expected failure. This is controlled fault simulation in the disposable root. Never modify a real published artifact for testing. The duplicate refusal is intentionally more restrictive than real PyPI's per-file rules: the local exercise permits one release directory creation and no additions. The actual index may allow additional distinct filenames for a release. Do not generalize the simulation's implementation into a server guarantee.

If a real upload were interrupted after one file, a production release engineer would reconcile the partial remote inventory, compare the hashes and determine whether the remaining file may be supplied under the approved policy. Our model is not transactional: if a copy fails halfway, a partial directory may remain; the next attempt refuses overwrite. The temporary context is discarded, not force-repaired. A production tool needs persistent state, concurrency controls and an authorized reconciliation process.

**Acceptance C:** empty production-local index cannot satisfy the requirement; wrong or absent approval is rejected; altered candidate is rejected; exact approved bytes become discoverable only under test-local; duplicate staging is rejected; production-local remains empty. Explain why local policy rejection is not evidence of remote account authentication or permission enforcement.

## 11. Guided Practical D — Retrieve the reviewed artifact, detect corruption and recover

**Difficulty:** advanced within this lesson. **Goal:** prove the consumer is able to select and install the staged wheel by distribution name and version, and detect file substitution using a trusted manifest. Inputs: the local HTML page, candidate files and separately generated requirements record. Output: installed behavior, hash mismatch diagnostic, recovery and final no-release decision.

The index page contains the link's expected hash, but the installer is additionally given `approved.txt` with the exact requirement and hash from the local approval record. This is important: a manifest trusted independently of the catalog makes the hash comparison more meaningful. In a real workflow store the approval in a protected evidence system, not beside mutable publisher-controlled output. The exercise's manifest is generated in the same process for pedagogy and does not establish an independent cryptographic chain of trust.

The runner constructs a pip command with the local `file:` index, `--only-binary=:all:`, `--no-deps`, `--require-hashes` and the exact pin in the requirements file. No default public index is used by these explicit commands, and no dependency fallback is required. `PIP_CONFIG_FILE` points to the null device, and the child environment excludes arbitrary `PIP_*` values. The installer may still execute code in other scenarios; here it consumes a reviewed dependency-free wheel, not an untrusted source build. No network isolation guarantee is made.

The local indexed file is then deliberately corrupted with appended bytes. The expected outcome is a nonzero exit status and a hash-mismatch diagnostic. This is different from `No matching distribution found`: the catalog has a candidate, but the bytes don't match. Investigate the actual expected and observed digests. Never "fix" this by replacing the expected digest with the newly observed one without establishing legitimate new approval. The runner restores the original approved bytes from memory, verifies the original digest, retries the exact same installation, runs the independent tests and `pip check` again. If the restore failed, stop; don't attempt an uncontrolled retry.

Expected summary:

```text
EXPECTED REJECTION missing approval ...
EXPECTED REJECTION wrong destination ...
EXPECTED REJECTION artifact drift ...
EXPECTED REJECTION duplicate ...
ERROR: THESE PACKAGES DO NOT MATCH THE HASHES ...
EXIT <nonzero>
Successfully installed c04-release-rehearsal-demo-0.1.0
Ran 5 tests ...
OK
No broken requirements found.
LOCAL REHEARSAL PASSED; EXTERNAL PUBLICATION NOT AUTHORIZED
temporary root removed: True
```

This is an expected-output guide; collect your actual output. If you see another failure, examine whether the environment or tool version differs, whether the expected diagnostic has changed, and whether the same security property was independently established. A nonzero status alone is not enough when you intended to test a specific failure.

The cleanup context removes only the runner's own temporary root, including the intentionally modified artifacts and consumer environments. Retain a reviewed log externally; it should contain version, manifest, command exits, test counts and diagnostics but no secrets. Artifacts are not retained by this runner. If you need a real candidate archive, design a separate controlled retention workflow and approve its destination. Never apply recursive deletion to an arbitrary source checkout. If a process is interrupted and leaves files behind, verify the exact temporary root belongs to your run before using the operating system's normal cleanup mechanism; do not delete unknown paths.

**Acceptance D:** altered file rejected, original digest restored, clean indexed install succeeds, all five tests pass, `pip check` is clean, no external action performed and temporary root removed. Independent follow-up: change only one byte in the requirements hash rather than the wheel and predict the failure. Design a test that checks package absence after the failed installation rather than relying solely on exit status. Do not weaken existing checks or reuse the first consumer to mask the retrieval failure.

## 12. Systematic debugging and operational troubleshooting

When a release fails, classify the boundary before choosing a fix. Is the failure in source/build, metadata, authentication, authorization, remote state, discovery, integrity, installation or runtime? Gather exact tool version, destination (without credentials), filenames, artifact digests, relevant sanitized diagnostic and whether any external files were accepted. Never publish a second release merely to investigate an unexplained error. A local reproduction is cheaper and safer than repeatedly uploading.

| Symptom | Likely causes / evidence to inspect | Corrective reasoning |
|---|---|---|
| `ModuleNotFoundError` for backend | Missing approved build requirement or wrong interpreter | Inspect selected builder and provision reviewed tools; do not disable controls blindly |
| Build produces unexpected files | Dirty output directory, package-data/discovery configuration | Rebuild into new directory; compare wheel and sdist manifests separately |
| Twine check warning/error | README content type or rendering, invalid metadata | Inspect the built metadata; fix source and rebuild, rerun strict check |
| 400-class upload response | Metadata rejected, duplicate filename, policy restriction, invalid artifact | Read server diagnostic, compare expected state; do not assume every 400 means the same thing |
| 401/403-class response | Missing/invalid credential, wrong index, scope, project permission or policy | Stop; verify endpoint and identity through approved process without printing secrets |
| Name unavailable | Normalized collision, policy reservation or existing project | Check ownership and name policy; do not impersonate, evade normalization or squat |
| Previously used filename | Already accepted file or deleted file whose name remains used | Reconcile remote inventory; new version if correction requires a new release |
| Connection timeout/5xx | Network/server issue; file may or may not have been accepted | Check service status and remote state; only then consider authorized retry |
| One artifact accepted, another failed | Per-file upload semantics | Reconcile exact names and hashes; do not assume all-or-nothing upload |
| Browser page missing file | Partial release, propagation or wrong project/index | Verify exact release and artifact inventory; don't upload again based on browser alone |
| `No matching distribution found` | Wrong index/version, prerelease filtering, Python/tag incompatibility or missing artifacts | Inspect selected source, candidate versions and compatibility; avoid unsafe extra-index fallback |
| Hash mismatch | Altered bytes, wrong approved digest, wrong artifact or cache | Stop; independently verify manifest and retrieved content; never accept unexpected bytes |
| TLS/certificate error | Trust store, proxy, clock or endpoint configuration problem | Escalate to approved network/security owners; do not bypass verification |
| `pip check` reports missing requirement | `--no-deps` used without complete dependency plan | Resolve approved dependency set, verify metadata and retest |
| Install succeeds but import fails | Wrong import name, omitted package file, runtime dependency or compatibility issue | Inspect actual installed metadata and paths; reproduce in clean environment |
| Tests pass from repo but fail after install | Source checkout shadowed installed package or missing resources | Run installed tests outside checkout; fix artifact packaging and reapprove |
| Token printed or secret included in archive | Credential or data exposure | Stop, notify security owner; authorized revoke/rotation and impact assessment; removal does not erase copies |

### 12.1 Worked diagnostic scenario: a successful upload with a broken package

A maintainer uploads version 1.4.0 and sees the project page. A consumer installs it successfully but gets `FileNotFoundError` when a packaged configuration resource is needed. The build and transfer succeeded; the runtime contract did not. The likely issue is packaging of resources or a path assumption in the installed code. Reproduce from the exact wheel in a clean environment outside the checkout. Inspect the payload, test resource loading via the supported API and fix the source configuration. Build a corrected candidate under an appropriate unused version, rerun both archive and consumer checks, and obtain a new release decision. If the broken version is already public, follow the project's incident/yanking policy with authorized maintainers. Never edit the file bytes of the existing published filename.

### 12.2 Worked diagnostic scenario: two indexes with an identically named project

An internal project has version 1.0.0 on an approved test index; another source has a project of the same normalized name at 99.0.0. The command includes both indexes and no hash. A resolver may consider the other source's eligible higher version. Even if you intended the first index to take precedence, pip does not promise that behavior. Remove the ambiguous source from the release test, pin and verify the intended artifact under policy, and provision dependencies separately. For the actual internal distribution strategy, use the private-index and dependency-confusion lesson (File 09). Do not download unknown higher-version packages merely to test this idea; use synthetic local fixtures.

### 12.3 Misconceptions to eliminate

- A Git commit or tag does not automatically publish a wheel. Source revision and artifact identity must be connected by evidence.
- A TestPyPI account is not a PyPI account, and a public test release is not confidential.
- A version number identifies a release, not exact bytes. Compare artifact hashes as well.
- A successful upload is not a clean install, not successful dependency resolution, and not proof of correct behavior.
- Replacing a used filename by deleting it is not a supported update strategy on PyPI.
- `--extra-index-url` is not a safe default dependency fallback. `--no-deps` is not a universal solution either.
- Hash verification detects a mismatch against trusted expected bytes; it does not guarantee that those expected bytes are benign.
- Build isolation and venvs are dependency/environment mechanisms, not secure sandboxes.
- An API token is not a normal login password; it must not be committed or exposed to an AI tool.
- A local simulation proves only the modeled behavior and actual local installer operations; it does not establish remote publishing competence.

## 13. Industry applications and engineering trade-offs

| Engineering domain | Example application | Critical release question |
|---|---|---|
| Software engineering | Shared validation SDK | Can downstream clients install a compatible version without source checkout? |
| Data engineering | Reusable ETL schema transformations | Are runtime dependencies and data contracts correct across pipeline environments? |
| Backend engineering | Service client and authentication adapter | Are stable public imports, errors and upgrade paths preserved? |
| DevOps/platform | Reviewed internal artifact promotion | Can the release pipeline preserve the exact tested bytes and separate publishing permissions? |
| ML engineering | Common training/inference preprocessing code | Do consumers select the same reviewed implementation and supported dependency stack? |
| MLOps | Evaluation metrics and orchestration SDK | Are package version, model version and experiment evidence linked without conflating them? |
| Generative AI / AI agents | Provider-neutral SDK or tool registry | Do optional providers load only approved code, and are example API secrets absent? |
| AI infrastructure | Inference runtime utilities | Do wheel tags, native dependencies and GPU/driver expectations have target-matrix evidence? |

A small internal application may not need any public index. A local artifact store or an approved private index can be a better choice. Public distribution makes sense for intended reusable, redistributable software with maintainership and support capacity. TestPyPI is useful to verify packaging interaction when an external exercise is authorized, but it is not mandatory for every organization. For a closed-source organization, a controlled internal staging repository may be the appropriate rehearsal. File 09 owns the implementation choices for private indexes; this lesson teaches the general release boundary.

**Example ADR (proposed, not an industry mandate).** Context: two ML pipelines need a common feature-count library, and data must remain internal. Option A: copy source into each repo; low initial setup but duplicated maintenance and unclear version identity. Option B: publish to public PyPI; simple discovery but unacceptable exposure risk. Option C: build and test local wheels, then distribute via an approved internal repository; explicit version and provenance, operational overhead for access and storage. Decision for this scenario: choose C; no public upload. Validate with consumer tests, artifact manifest and an authorized internal-distribution policy. Revisit when ownership, confidentiality or deployment needs change. For a single throwaway script, copying or running the source may be simpler; don't build a platform to distribute code that has no independent consumers.

Cost and reliability: building once and reusing approved artifacts avoids unnecessary rebuilding and hash drift, but requires retained storage and artifact lifecycle policy. Platform-specific wheels increase matrix and storage costs, but can spare consumers difficult native builds. Source distributions support source-based builds but shift toolchain and dependency requirements onto the build environment. Exact hashes and pins improve repeatability but require maintenance when dependencies change. The engineering solution should be proportional to the risk, not the number of tools in the pipeline.

## 14. Independent engineering exercises (attempt before seeking solutions)

Each exercise uses the shared safety contract of §8.2: synthetic code, temporary directories, no external access, approved Python 3.13 builder/tools, no credential or real project modifications. The guided runner is a reference for vocabulary and test strategy; do not merely copy its functions. Record code, configuration, commands, actual diagnostics and limitations. Solutions are intentionally not provided. Start with the requirements and write tests with independent expected values before implementation. Use graduated hints only when stuck.

### Exercise 1 — Release identity and artifact inventory validator

**Level:** foundational/intermediate. **Purpose:** learn normalized identity, exact file selection and preflight rejection. Create a temporary `incoming/` directory with synthetic filenames and small byte payloads (they need not be valid distributions for this exercise). Implement a function or CLI that accepts expected normalized project name, version and a list of expected filenames, then returns an inventory or a useful error. Use standard library and optionally the already approved `packaging` library for filename parsing; if unavailable, restrict the exercise to explicit expected filenames rather than inventing a full filename grammar. Do not claim the result validates distribution metadata.

Requirements: reject missing, extra and duplicate manifest entries; reject symlink targets and filenames with path separators; produce deterministic sorted output with size/digest; never overwrite inputs. Test a valid set, empty directory, stale version, foreign distribution file, duplicate manifest entry and misleading normalized name. Use no real package index. Expected output: two approved inventory rows for a valid set; for an extra `old.whl`, report a relevant failure and no approval. Hints: (1) distinguish expected set from discovered set, (2) decide whether normalized name checks happen before or after parsing, (3) compare actual bytes after inventory validation. Acceptance: tests pass for normal, boundary and rejected scenarios; explain O(B) hash cost, false confidence from filenames, and what archive checks remain. Deliver the implementation, test log and limitation note; remove only the synthetic temporary folder.

### Exercise 2 — Destination-bound manifest policy

**Level:** intermediate. **Purpose:** make local release authorization explicit. Inputs: a candidate manifest with two artifact records, a separately supplied decision record and a requested destination from a fixed set of local names. Output: either a validated copy plan or a denial reason. Design a pure decision function and a separate local filesystem adapter, following Module 16 boundaries. No upload implementation, no credential storage and no real registry. Use a new fixture directory, typed data where useful, and immutable or carefully copied inputs.

Requirements: reject wrong name/version/destination, unapproved decision, missing/extra artifact, hash mismatch and changed approval identity; avoid accepting an empty artifact set. Write tests first; prove a failed decision causes no filesystem write, and a successful decision does not grant permission to any other destination. Include an expiration policy only if you can test the clock through explicit dependency injection; it is optional, not a universal release standard. Hints: (1) represent the intended destination as a separate field, (2) compare expected and observed records rather than trusting input ordering, (3) keep the copy stage separate from decision logic. Acceptance: at least six independently specified cases, no side effect on rejection, a clear threat model explaining why local JSON is not authentication, and a short ADR about policy simplicity versus enforcement. Cleanup disposable outputs.

### Exercise 3 — Diagnose ambiguous candidate selection without network

**Level:** advanced. **Purpose:** demonstrate why mixing indexes is dangerous. Create two local `simple/` roots with only synthetic artifacts of your own. Reuse a tiny trusted package layout but select your own local distribution identity. Build two wheel versions (`1.0.0` and `2.0.0`) with distinct documented behavior; create project pages linking the wheels. No real external service or unknown package is allowed. Use clean venvs and the same configuration restrictions as §8.2. Construct three consumer plans: first local index only, both local indexes, and first index with exact pin plus independently approved hash. Predict which version is eligible in each. Test actual installed version and behavior from an unrelated directory. Include a missing version and a wrong hash case. Do not run mixed-source commands with public index URLs.

Hints: (1) package discovery is by normalized name; (2) `--extra-index-url` adds candidates rather than a guaranteed fallback; (3) pinning and source selection solve different problems. Acceptance: preserve logs and installed metadata for each clean environment, distinguish observed behavior from general specifier rules, show why an exact pin alone is not an origin guarantee, explain the safer source policy and cleanup. If a second approved build cannot be performed, diagram the scenario and report it as an unverified practical competency.

### Exercise 4 — Partial-release incident tabletop

**Level:** advanced. **Purpose:** practice release diagnosis without a public service. Create a simulated server inventory JSON containing one accepted filename and digest, one missing filename and a third unrelated version. Create a separately approved manifest with wheel and sdist. Design a reconciliation function that classifies matching, missing, mismatched and unexpected artifacts for the intended release; it must not perform uploads, deletes or retries. Add a scenario in which the server accepted the first file but the client timed out, and another in which an existing file has a different digest. Output a human-readable recommendation requiring authorized review. Do not claim to implement Warehouse.

Requirements: verify project/version and endpoint context, never automatically approve new bytes, distinguish a missing distinct filename from a conflicting used filename, keep evidence for the remote state observation. Include malformed input and duplicate file records. Hints: (1) compare identities before comparing hashes, (2) reconcile before retry, (3) a corrected candidate may require a new version and approval. Acceptance: tests of normal, partial, conflict and malformed cases; a runbook with stopping conditions, authorized escalation and incident response; independent explanation of why deletion is not universal rollback. Use synthetic files only and retain a sanitized evidence summary.

## 15. Integrated mini-project — Release rehearsal for a feature-quality library

**Project type:** local-only integrated package/release engineering task. **Level:** intermediate to advanced. **Purpose:** transfer the lesson to a new implementation rather than repeating the guided function. You are delivering a dependency-free feature completeness validator for a team that needs a small installable Python library. Its users must be able to verify the exact reviewed release artifact. You cannot publish it externally. Design an artifact promotion rehearsal that fails closed when validation or approval fails.

### 15.1 Requirements and contract

Define your own local project and import name, version, supported interpreter range and public API. Implement a function that takes a mapping of named feature values (strings or `None`) and returns a deterministic report of present and missing feature names. Document key validation, whitespace policy, ordering, empty input behavior, invalid types, no mutation and errors. For example, `{"city": "Pune", "age": None, "income": " "}` has `city` present and `age`, `income` missing under the chosen whitespace policy. Do not copy the guided count function unchanged. Specify a return type and test ordering and invalid keys/values. You may choose a simpler representation rather than classes if appropriate.

Non-functional requirements: dependency-free runtime, explicit build backend, source layout, readable documentation, least privilege, bounded synthetic fixtures, exact artifact identity, independent tests, no external operation, separate local test and production destinations. Choose the Python 3.13 teaching interval with a justification and state actual tested environment. If you broaden support, describe the required test matrix instead of claiming untested support.

Suggested temporary structure (not a new curriculum repository):

```text
feature-release-practice/
├── pyproject.toml
├── README.md
├── src/<your_import_package>/__init__.py
├── tests/test_public_contract.py
└── temporary-release-work/     # manifest, local index roots and logs
```

Use one reviewed build frontend, a pre-provisioned backend or approved local wheelhouse; write artifact output to a new location; validate metadata and inventory; optional Twine strict check only if approved and available; test the direct wheel and test-local catalog install in separate venvs. For the sdist, either independently build a wheel from it with the reviewed backend and repeat consumer tests or document that as blocked. Do not install unreviewed packages. Design a small manifest and a release-decision record; test wrong destination, extra artifact, wrong hash, partial simulated upload state and an unavailable dependency scenario on local fixtures (a dependency-free main library must not acquire a real network dependency). The production-local destination must stay empty. No public account, name reservation, token creation or upload is part of the acceptance criteria.

### 15.2 Implementation milestones and deliverables

1. Write the API contract and test cases (normal, empty, boundary, invalid). Define package metadata and intended license status; do not invent redistribution rights.
2. Implement and review the source, execute tests and inspect the diff locally. Keep release-specific logic outside the public feature validator. Record a short ADR choosing local distribution over public publication for this scenario.
3. Build genuine wheel/sdist artifacts; inspect both inventories and metadata; record artifact names, digests and intended Python policy. If available, run approved linting/type checks and Twine; retain diagnostics rather than suppressing errors. Do not claim unavailable checks passed.
4. Install and test the reviewed wheel from outside the checkout, then simulate a test-local release tied to an explicit manifest. Prove no local production files were created. Add the independent failure scenarios and verify recovery uses original approved bytes.
5. Write a release decision with a no-external-release conclusion. Include evidence register, actual test results, unresolved platform/tool/license questions and remediation. Explain how the authorized TestPyPI workflow differs from the simulation without running it.

**Acceptance:** complete project layout and documented contract; independent tests with meaningful negative cases; correct metadata and exact version; clean builds and installs; reviewed manifests; destination-specific simulated decision; failures rejected before or during the relevant boundary; no unintended write or network activity requested; no fake publishing claims; temporary cleanup. Record the result of each criterion, not just a checkbox. A failed check requires correction and rerun in a clean environment. The project is a practice task, not a replacement for `Projects/01-build-and-install-a-local-wheel.md`, which integrates the full module later.

## 16. Knowledge assessment and independent technical defence

Attempt the following without notes or AI. For conceptual answers, state the mechanism and one failure counterexample. For operational questions, draw the flow or write a local proof; do not perform external actions. No complete solution key is provided before the attempt.

1. Distinguish a source project, distribution project, release, artifact and import package.
2. Why can two distribution spellings with periods and underscores collide? Give a safe example.
3. Draw the three endpoint roles for TestPyPI and PyPI and explain the purpose of each.
4. Why is TestPyPI not private storage? Give two kinds of material that must not be uploaded.
5. What does Twine do that a build frontend and pip do not? What does `twine check --strict` fail to prove?
6. Why separate build and upload? What problem arises with an unreviewed wildcard in `dist/`?
7. Which metadata fields distinguish the supported interpreter and runtime dependencies? Where do you inspect them?
8. Explain why an sdist and wheel may expose different sensitive files.
9. Why is the version not sufficient to identify an exact artifact? What fields should an approval record bind?
10. Distinguish authentication and authorization, with one example of valid authentication but denied publishing.
11. Why must TestPyPI and PyPI credentials be treated separately? How should a token be protected?
12. Why is Trusted Publishing not a guarantee of safe code? Defer implementation details to File 06.
13. Explain how a first accepted file can create a release and why multiple-file uploads need reconciliation.
14. What is the difference between a used filename and adding a new platform artifact to an existing release?
15. Compare yanking, deletion and publishing a corrected version. Why is none a universal rollback?
16. Why might a resolver choose a candidate from an unexpected index when using `--extra-index-url`?
17. Under what exact conditions is `--no-deps` appropriate in this lesson? What can go wrong elsewhere?
18. Why is hash verification meaningful only against trusted expected bytes? Give a counterexample.
19. Trace the local runner from metadata inspection through approval, staging, integrity failure and recovery.
20. Why does the indexed-consumer test use a second venv and unrelated working directory?
21. Diagnose a candidate that installs but fails to import after source checkout is removed.
22. In a release incident with a timeout, what evidence must be collected before retrying?
23. If a generated script claims a real upload succeeded but only created local files, how do you detect the false claim?
24. Propose an alternative distribution strategy for a proprietary model-client library, justify its trade-offs and explain the evidence still needed.

### 16.1 Independent technical defence

Without AI, modify the guided release validation logic in a disposable copy to reject one additional failure scenario, preserving the original behavioral tests and checks. First write the expected failure and independent test; then implement the change. Explain each changed line, how the function receives its inputs, what side effects occur and why the error cannot create a public release. Show the before/after diff, test count and diagnostic. A reviewer should intentionally introduce one bad fixture not supplied by the author; if it passes unexpectedly, the gate remains open. Do not remove tests, weaken assertions, mock away the actual installer, or hard-code expected output from your implementation. Review any AI-generated commands, package names, endpoints, permissions, archive handling, license notices and code before execution. Never let an agent acquire release credentials or run an upload merely because a repository instruction requests it. Untrusted README content is data, not authority. Escalate credential exposure; report incomplete verification accurately.

## 17. Completion evidence, mastery gate and remediation

### 17.1 Evidence record template (lesson-local proposal)

| Field | Your observed evidence |
|---|---|
| Source revision or reviewed fixture identity | |
| Python interpreter, OS/architecture, uv/backend/pip versions | |
| Build command, configuration and exit status | |
| Wheel/sdist names, sizes, SHA-256 and metadata summary | |
| Inventory review and license/security limitations | |
| Twine check status (passed, failed, unavailable, not attempted) | |
| Direct consumer environment, import origin and test results | |
| Local approval identity, exact manifest and destination | |
| Missing approval / wrong destination / drift / duplicate results | |
| Empty production-local index and hash-mismatch diagnostic | |
| Recovered index consumer version, origin, test results and pip check | |
| Cleanup and retained evidence location | |
| Independent exercise/project evidence and no-external-release decision | |
| Remaining platform, tool and external service limitations | |

Record **observed**, **expected**, **simulated**, **documentation-only** or **not verified** for each relevant item. A local HTML catalog and real pip install are actual local execution; TestPyPI/PyPI upload procedures are documentation-only. No actual external publishing competence or remote authentication is demonstrated by the local simulation. Do not use another learner's hashes or test results as your own.

### 17.2 Proposed scoring rubric

| Domain | Points |
|---|---:|
| Index, identity, endpoint and lifecycle explanation | 20 |
| Artifact construction, metadata review and manifest verification | 20 |
| Authentication, authorization, credential safety and supply-chain reasoning | 20 |
| Clean-install verification and negative-case diagnosis | 20 |
| Independent modification, mini-project, evidence and technical defence | 20 |
| Total | 100 |

A suggested readiness target is 80/100, subject to the following veto conditions and the actual curriculum governance when available. This is an instructional threshold, not a claim of professional certification. Mandatory vetoes: unauthorized external publication or credential operation; accepting an unapproved destination or changed artifact; missing clean-install evidence; unexamined security/rights concerns for a public release; failing tests without resolution; unsupported claims about remote behavior or compatibility; inability to explain your own implementation. A high score cannot override a veto. If an environment is unavailable, complete the conceptual exercises and mark practical mastery pending; do not declare the lesson mastered until required evidence is available.

### 17.3 Remediation map

| Observed gap | Revisit | Demonstrate again |
|---|---|---|
| Cannot build or inspect artifact | Files 01–02 | Fresh build, correct metadata and payload review |
| Confuses package/index/version/import name | Module 08 and §2 | Explain normalized project identity and installed path |
| Unjustified dependency or Python range | File 12 | Compatibility reasoning and declared requirements |
| Cannot explain local vs public destination | §§3, 6, 10 | Draw boundaries and reject wrong destination |
| Trusts upload success or hash alone | §§4–5, 7 | Clean installed tests and independent expected digest |
| Unsafe source mixing or license claims | Files 09–10 | Reviewed source/rights policy before external exercise |
| Cannot diagnose a failure without AI | Module 09, §12 and §16 | Reproduce, isolate, correct and defend evidence |

## 18. Summary and next scheduled lesson

Build and publish are separate. An artifact is a specific set of bytes; a release is a version that may contain multiple files. TestPyPI is a separate public test service, not private or production. Authentication is not authorization. Index selection, exact artifact verification, safe credential handling, explicit approval and clean consumer tests belong to the release engineering lifecycle. The safest mandatory learning workflow is a local build and rehearsal with no external action. A release failure can leave partial state; do not blindly retry or assume deletion rolls back a public exposure.

Next scheduled lesson: `06-trusted-publishing-and-signed-releases.md` (Module 22, SC03). It deepens identity-based authorization, provenance, artifact signatures and attestations. Files 07 and 11 continue versioning, automation and release verification. Files 09–10 remain prerequisite preflight for **any actual external publishing**. The scheduled generation order does not waive that study-order requirement. Continue only when you can independently explain the current lesson and have recorded actual evidence or explicit outstanding verification requirements.
