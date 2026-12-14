# Build, install, smoke test and release checklist

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `22-Packaging-Distribution-and-Publishing/`  
**Subcategory:** `SC03-Publishing-Release-Automation-and-Verification/`  
**File:** `11-build-install-smoke-test-and-release-checklist.md`  
**Scheduled position:** 52/77 (category), 10/18 (module).  
**Teaching baseline:** CPython 3.13; locally reviewed tools: setuptools 82.0.1, uv 0.10.0, packaging 25.0.  
**Scope:** verification of exact local release candidates; no publication, credentials, remote repository or production deployment.

## 1. Purpose, prerequisites and outcomes

You have learned to make a distribution, declare compatibility, install console scripts, discover plugins, manage releases and understand publishing trust. Now learn to prove that the artifact a consumer actually receives is usable. This is the final integration lesson in SC03, not a replacement for the upcoming supply-chain preflight or the module project.

Imagine a feature-quality library that reads a threshold from a JSON resource. The development tests pass because the JSON exists beside the source code. The developer builds a wheel, uploads it and tells the ML team to upgrade. In the training environment the import succeeds but the first quality classification fails because the JSON was omitted from the wheel. A package installation and import alone could not detect this defect. An installed-artifact functional test could have prevented the release. The lab in this lesson reproduces this exact category of error, safely and locally.

| Prerequisite | Readiness question | Remediation |
|---|---|---|
| Module 08: project layouts, environments, metadata and dependency versions | Can you find the active interpreter and explain `src/` layout? | Create a disposable environment; print the interpreter and module path. |
| Module 09: testing and debugging | Can you write independent expected results and distinguish a failure from an error? | Revisit test design and traceback diagnosis. |
| Module 16: public API and contract design | Can you state valid inputs, outputs and error behavior before implementing? | Write a small contract table first. |
| Module 22 files 01, 02, 12 | Can you explain a frontend/backend, wheel/sdist and `Requires-Python`? | Inspect a local wheel and its tags. |
| Module 22 files 03–08 (scheduled prior lessons) | Can you identify installed command, distribution, release identity, digest and publishing authorization? | Review entry-point and publishing lessons; draw the identity flow. |
| Modules 17 and 24 bridges | Can you recognize untrusted execution and distinguish declared compatibility from tested support? | Revisit security and version guidance. |

You will learn to design a release contract, produce a clean artifact set, inspect metadata and inventory, record digests, install the exact wheel in a fresh environment, test from a neutral directory, verify command exit status and dependencies, distinguish failures by layer, evaluate supported environments, and produce a release checklist with evidence and a hold decision. You must be able to perform these tasks without copying the guided driver. Estimated study time: 4–6 hours plus independent work; time is not a gate.

Study sequence: sections 2–7 (theory and predictions), section 8 (guided driver), sections 9–11 (trace and diagnose), sections 12–13 (engineering decisions and applications), sections 14–16 (independent work), section 17 (mastery), section 18 (next lesson).

## 2. Release readiness from first principles

### 2.1 What is being verified?

A source tree is the developer's collection of files. A build produces distribution archives. The archive is an artifact with its own identity and bytes. An installer interprets metadata, selects compatible artifacts, copies files and generates scripts. A consumer invokes the installed API or command. A release decision determines whether a particular artifact set may be distributed to a particular destination. Deployment happens when an application selects and operates that release.

These are distinct states. A build success means that a build frontend completed its requested operation, not that the contents satisfy the contract. An install success means the installer accepted the chosen distribution and completed its operation. An import success means that a specific interpreter resolved and initialized the module. A smoke test is a small, fast check of critical installed behavior. A representative functional suite exercises selected behavior and edge cases. A release gate is a policy that uses verified evidence and authorization to accept, reject or hold a candidate.

```text
reviewed revision + build inputs + release contract
                          |
                 clean build workspace
                          |
                   sdist -> wheel(s)
                          |
        inspect inventory / metadata / hashes
                          |
         exact wheel -> fresh consumer environment
                          |
    import + CLI + dependency checks + functional tests
                          |
           compatibility + docs + security + license
                          |
           evidence bound to artifact digests
                          |
             release decision / approval
               /                       \
          HOLD or REJECT          eligible for authorized
          fix and retest          promotion of SAME bytes
```

A failure can occur at any transition. Stop at the first failed mandatory check; do not hide a nonzero exit code, replace the test oracle, or skip a missing resource. In a controlled lab you may deliberately continue with a defective candidate solely to collect additional evidence. It must never enter a release destination.

### 2.2 The verification layers

| Check | Example evidence | What it cannot prove |
|---|---|---|
| Source unit tests | Selected input/output assertions | Contents of wheel |
| Build | Frontend exit status, exact output inventory | Installed API works |
| Archive inspection | Required resources, metadata, manifest | All behavior is correct |
| Integrity | Digest compared with independently approved value | Artifact is benign or publisher is trusted |
| Installation | Exact wheel selected, pip exit 0 | No runtime defects |
| Dependency consistency | `pip check` exit 0 | Undeclared imports work, numerical results are correct |
| Smoke | Installed CLI and representative import/API call | Full coverage, resilience or load capacity |
| Functional/contract tests | Normal, boundary and invalid-input results | Universal compatibility or correctness |
| Compatibility matrix | Actual named interpreter/platform/dependency rows | All possible consumer combinations |
| Security/license review | Reviewed dependency provenance, findings and notices | Absence of unknown vulnerabilities or legal risk |
| Approval | Named decision, scope, digest and destination | Future operational safety without monitoring |

A smoke test is normally a rapid signal before more expensive tests. Its purpose is not to maximize coverage. The right smoke test crosses the smallest meaningful consumer boundary: for a feature library, import it, read its packaged policy, classify a known score and verify the generated command. A larger suite may check input types, boundaries, policy schema, behavior across versions, performance, concurrency or resource failures. Those tests complement the smoke test rather than changing its meaning.

### 2.3 Contracts and independent oracles

Before coding, state the package contract. For this lesson the teaching function `classify(score)` accepts an actual integer (not `bool`) from 0 to 100 inclusive. It returns `pass` when score >= 70 and `review` otherwise. A non-integer raises `TypeError`; an integer outside the range raises `ValueError`. A packaged resource stores the threshold. The console script consumes a textual integer, writes one label and a newline to stdout on success, and exits 2 with a diagnostic for malformed or out-of-range input. The CLI is a different interface from the Python function: textual `70` is accepted by the command but not directly by the function.

| Interface | Input | Expected output or failure |
|---|---|---|
| Python API | 0, 69 | `review` |
| Python API | 70, 100 | `pass` |
| Python API | -1, 101 | `ValueError` |
| Python API | `True`, `"70"`, `70.0`, `None` | `TypeError` |
| CLI | `70` | stdout `pass`, exit 0 |
| CLI | `69` | stdout `review`, exit 0 |
| CLI | `101`, `abc` | empty stdout, diagnostic on stderr, exit 2 |
| Distribution | missing `policy.json` | reject at inspection; observed functional failure if installed diagnostically |

The test oracle is the table, not a second call to `classify`, not the package's returned label, and not the policy file read by the implementation. A test that recomputes the output from the very same defective implementation can confirm the defect instead of detecting it. Explicit independent expected values are especially important in ML preprocessing: a training and serving pipeline can share the same wrong behavior.

## 3. Clean builds and artifact generation

### 3.1 Three distinct environments

A source workspace should correspond to a reviewed revision with no unintended changes or generated leftovers. A build environment contains the frontend and the backend requirements plus any native build tools. A consumer environment contains the installed package and its runtime requirements, not the backend just because it built the package. Test runners may add development tools, but a smoke test should also succeed with only the intended runtime closure.

A fresh source checkout prevents stale build directories and `egg-info` manifests from accidentally carrying obsolete files into a distribution. It does not establish source authenticity by itself. Prefer a reviewed revision and record it. A build frontend using PEP 517 isolation can provision declared build dependencies separately; build hooks still execute code with the process's authority. A virtual environment and build isolation do not enforce OS-level sandboxing. For unfamiliar dependencies or source, review provenance before execution, use restricted workers without secrets and enforce network and filesystem restrictions at the OS/container layer.

The lab uses newly generated synthetic source directories and a pre-provisioned reviewed backend to run offline. This is a clean *source* workspace but not a freshly provisioned isolated build environment. It explicitly disables build isolation, which is an exception to the normal preference for clean isolated builds. Never use the exception to conceal missing build requirements. Build dependencies can affect generated bytes independently of runtime dependencies. The lab's pinned backend is a teaching version, not a universal release policy.

### 3.2 Build commands and meanings

For a separately authorized real release candidate in a reviewed clean build environment, typical commands are:

```bash
python -m build
# OR
uv build
```

Choose one frontend. `build` is an external package, not part of Python. A normal invocation builds an sdist and a wheel from it; the backend selected in `pyproject.toml` generates them. `uv build` normally builds an sdist and a wheel from that sdist as well. Use a fresh, empty output directory, never mix versions or platform builds from earlier attempts. A wheel is a built distribution; an sdist contains the inputs for downstream builds and needs an appropriate build environment. Inspect both if both will be distributed. When a wheel is rebuilt independently from an sdist, test the rebuilt bytes separately; do not substitute them for an approved artifact simply because the filenames match.

The guided lab uses an offline `uv` command explained later. It does not need PyPI, TestPyPI, GitHub or GPU access. In real isolated builds, provision a verified build wheelhouse or controlled index before running. If the isolation step cannot obtain requirements, hold the release until provisioning works; an offline non-isolated rehearsal may still teach the packaging mechanism.

### 3.3 Output inventory

For this pure-Python lab the expected artifact names are:

```text
c04_releasecheck_demo-0.1.0-py3-none-any.whl
c04_releasecheck_demo-0.1.0.tar.gz
```

A version can have multiple platform-specific wheels and a source archive. `py3-none-any` is a wheel tag, not a promise of support for every Python 3 release. `Requires-Python` further restricts eligibility. Metadata, filename and actual payload must agree. Distribution names use normalized comparison, so hyphen and underscore variants of this distribution name compare equal. Import names use Python identifier rules and need not equal the distribution name. The lab import is `c04_releasecheck`.

## 4. Artifact inspection, integrity and metadata

### 4.1 Inspect without importing the package

An ordinary wheel is a ZIP archive. It contains importable modules, possibly resources, and metadata under a `.dist-info` directory. At minimum the wheel metadata directory contains `METADATA`, `WHEEL` and `RECORD`. Console scripts are declared in `entry_points.txt` when present. The `.dist-info/licenses` directory contains declared license files for applicable modern metadata. An sdist is normally a gzip-compressed tar archive with a versioned root directory and `pyproject.toml` and `PKG-INFO` under it. Source distributions may contain tests, build inputs and documentation that are intentionally not installed by the wheel.

Inspect expected and unexpected paths, archive size, duplicate names, path traversal risks, special files, required resources, distribution identity, version, interpreter constraints, runtime requirements, license metadata and entry-point targets. Never blindly extract an untrusted archive into your project. Inspection is a data-processing action and can itself be attacked through oversized archives or malicious paths. Use a reviewed local fixture, bounds on member counts and sizes, and do not extract it in this lab. This is not a general hostile-archive validator; high-risk inspection requires stronger containment, decompression limits and tooling.

For a trusted wheel, a manual listing is possible with `python -m zipfile -l <exact-wheel-path>`; for a trusted sdist use `python -m tarfile -l <exact-sdist-path>`. Replace the placeholders with local paths; do not use angle brackets literally in a shell. The guided driver performs stricter checks for its known fixture.

### 4.2 Metadata contract

| Field | Required for this exercise | Why check |
|---|---|---|
| Name | normalized `c04-releasecheck-demo` | Correct distribution |
| Version | `0.1.0` | Correct release identity |
| Requires-Python | `>=3.13,<3.14` | Intended narrow lab range |
| Requires-Dist | absent | Standard-library-only runtime |
| License-Expression | `MIT` | Archive license declaration for synthetic example |
| License-File | `LICENSE` | License file must accompany the archive |
| WHEEL tag | `py3-none-any` | Expected pure-Python artifact |
| entry point | `c04-quality = c04_releasecheck.cli:main` | Installed launcher contract |
| policy payload | `{"threshold": 70}` | Behavior-affecting resource |

Order-sensitive textual comparison of version specifiers is a common error. `>=3.13,<3.14` and `<3.14,>=3.13` have the same meaning here. Parse them with `packaging.specifiers.SpecifierSet` instead. Comparing two specifier sets this way is suitable for these syntactic reorderings, but it is not a general theorem prover for all logically equivalent expressions. Evaluate the actual interpreter separately. Verify supported-version execution in section 7 rather than treating the constraint as proof.

### 4.3 Internal and external integrity

A wheel's `RECORD` lists archive paths with digests and lengths (the `RECORD` entry itself has no hash or size; specifications also have special rules for signature files). The lab validates its particular unsigned fixture with SHA-256 and the complete file inventory. The SHA-256 value in `RECORD` is a URL-safe base64 representation of digest bytes without padding, not the hex string printed by many hash utilities. This is an internal consistency check; someone who modifies both a file and `RECORD` can construct a different internally consistent archive.

The external manifest records each complete artifact's filename and SHA-256 hex digest. A trusted approval record must be protected separately and associated with the revision, build environment, evidence and permitted destination. Compare exact byte digests just before installation and before promotion. A digest is not a signature and a signature does not prove correct or safe code. Consult file 06 for identity, attestations and provenance. The local driver only retains its manifest in the process and temporary directory; it neither authenticates a publisher nor provides durable approval.

A hash pass cannot compensate for a missing policy file. Conversely, even if all behavioral tests pass, a changed digest invalidates previous evidence for the original artifact. Hold the changed candidate; verify new bytes from trusted source rather than editing the expected hash to make a check pass.

### 4.4 Metadata rendering and Twine

A release pipeline should validate the presentation metadata using an appropriate tool. In a reviewed environment with Twine installed, run `python -m twine check --strict` followed by the explicit paths to the intended wheel and sdist. The check concerns distribution metadata/long-description rendering, and strict mode treats warnings as failures. It does not install or execute the package, perform a full security scan, certify licensing or authenticate the uploader. The lab's built-in metadata checks are a useful alternative exercise when Twine is not installed, not an equivalent replacement for its rendering check. If your release policy mandates Twine, the gate remains pending until it is executed. No upload command is required for this lesson.

## 5. Clean installation and consumer-level testing

### 5.1 Why test outside the source tree?

A development environment can include the project root on `sys.path`, an editable installation, a dependency that was never declared, or cached artifacts. In an editable install the installer creates a mechanism to import development source; this is convenient for editing but not proof that a normal wheel contains all code and data. A fresh environment and an unrelated working directory help expose these accidental dependencies. An isolated-mode Python invocation (`-I`) ignores Python environment variables and user site packages and avoids the usual unsafe path prepending; it is not a security sandbox. Check the actual import origin against the selected environment, not just a successful `import`.

The lab uses `venv` with default site-package isolation. It does not activate an environment: it invokes the environment's interpreter by absolute path. On Linux/macOS this is `consumer/bin/python`; on Windows `consumer\Scripts\python.exe`. Installer-generated launchers normally live in the same scripts directory (a Windows console script may use an `.exe` launcher). Inspect the actual file and run it by absolute path, not an ambiguous name found on PATH. Python activation merely changes shell selection; it is not required for these calls.

### 5.2 Installation policy

In the lab, install from a known local wheel URI using a requirements file with the exact digest, `--require-hashes`, `--only-binary=:all:`, `--no-index` and `--no-cache-dir`. The wheel has no runtime dependencies. Pip verifies hashes of the selected distributions. For a real project with dependencies, use an approved, complete pinned and hashed runtime closure for each applicable target plus a controlled local wheelhouse; hash mode requires hashes for all resolved dependencies. Do not disable dependencies just to get a green gate. `--no-deps` is useful for isolated diagnostic tasks when the closure has been separately verified, but is not a substitute for resolving and testing normal installation. `--no-index` alone is not a firewall; direct URLs, tool configuration or executing build code may still matter. Limit network at the worker boundary where necessary.

Run `python -m pip check` in the consumer environment. It checks that installed packages' declared dependencies are present and compatible, returning nonzero for problems. It does not discover undeclared imports or resource files, detect all native loader problems, evaluate the API contract, or identify security vulnerabilities. The broken wheel in our lab deliberately passes this check.

### 5.3 Test the public surface

Verify distribution metadata and installed import origin with `importlib.metadata.distribution` and the imported module's `__file__` (where applicable). Call a public API using known synthetic input. Read packaged resources using `importlib.resources.files`, not a working-directory-relative path. Run the generated script and capture exit status and streams; test `python -m` separately where it is part of the supported contract. Test invalid inputs, boundary conditions and resource access. For a plugin host, use a trusted installed fixture and validate discovery/contract only if the product exposes that feature (file 04 owns the detailed mechanism).

The `unittest` suite in this lesson intentionally runs from outside the source tree and does not mock the resource access or installed metadata. It has six test methods, some with several subtests. A single failing subtest blocks release even if many others pass. Counting tests is not a substitute for identifying meaningful contract coverage.

## 6. Documentation, security, license and release decision

Documentation is part of the delivered interface. Read the README from the source archive and confirm the examples using the actual installed package. Check supported Python versions, install steps, public API, configuration defaults, errors, upgrade notes, and known limitations. The lab README gives the two threshold examples and error contract; the test run exercises those examples. For a real package, have a fresh consumer follow setup instructions without hidden steps. A passing documentation build does not prove the instructions work.

For safety, inspect both the source and artifacts for accidentally included credentials, internal paths, private datasets, trained models, unwanted executables and generated files. Review build/runtime dependency provenance and names, use approved sources and review known vulnerabilities with a current approved vulnerability database. A no-network lab cannot certify absence of vulnerabilities. Avoid mixing public and private indexes without policy; dependency confusion and typosquatting are supply-chain risks. Detailed index, SBOM and license compliance tasks belong to files 09 and 10. Complete that preflight before any public or internal production publishing exercise, even though those lessons are scheduled after this one.

An SPDX license expression identifies the declared license of a distribution archive; a declared `MIT` string alone is not a legal conclusion. Verify license file content, actual ownership/permissions, third-party code and bundled dependencies, notices and obligations. A project may distribute artifacts with different applicable terms. The synthetic example has a teaching MIT notice and no third-party runtime dependency, but the build tools and interpreter still have their own licenses. A formal licensing review and SBOM are not performed by the sample. Do not distribute if permission is unclear.

### 6.1 Practical release checklist

The following is a proposed engineering checklist for this curriculum, not a universal legal or industry mandate. Mark each line `PASS`, `FAIL`, `PENDING`, or `N/A (reason)`. The owner records evidence linked to an exact artifact manifest. `PENDING` is not a pass. Do not waive a mandatory gate merely to ship.

| ID | Mandatory for the stated release scope | Evidence / stop condition |
|---|---|---|
| M01 | Reviewed revision, clean source and agreed contract | Commit or source snapshot; stop for unknown changes |
| M02 | Approved build environment, backend and dependency inputs | Tool versions and provisioning record; stop for unknown dependency |
| M03 | Build intended artifact inventory in empty output location | Logs, status and names; reject unexpected or missing files |
| M04 | Verify wheel and sdist metadata and contents | Identity, versions, requirements, entry points, resources; fail on mismatch |
| M05 | Verify archive integrity and exact artifact digests | Record hash manifest and reference; hold on mismatch |
| M06 | Clean install every intended wheel on applicable targets | Exact file, interpreter and installation log; no source fallback |
| M07 | Build from sdist and test result if sdist is distributed | Build log and digest-bound installed evidence |
| M08 | Installed import, resource and command smoke tests | Actual path, output and exit status |
| M09 | Representative contract and regression tests | Independent expected values, positive and negative scenarios |
| M10 | Runtime dependency consistency and closure review | `pip check`, approved dependency inventory; reject unresolved conflicts |
| M11 | Supported interpreter/platform/dependency matrix | Actual minimum/maximum relevant rows; hold unsupported claims |
| M12 | README, usage, version and changelog agreement | Fresh consumer rehearsal and reviewed documentation |
| M13 | Security and license preflight appropriate to risk | Secrets/payload review, provenance, vulnerability and license findings; pending if unavailable |
| M14 | Required metadata/rendering checks | e.g. Twine strict check for public package workflow; record result |
| M15 | Destination and explicit approval of exact digests | Authorized owner and independent approval; no credentials in logs |
| M16 | Recovery plan and post-promotion verification | Previous known-good artifact, consumer recovery and monitoring plan |

Optional improvements unless mandated by the product, risk or release policy: independently reproduce byte-identical builds; expanded property/fuzz tests; cross-platform and dependency-min/max matrices beyond promised scope; benchmark and size regression budgets; automated attestations and SBOM diff; richer CI evidence dashboards. A native/regulated package may make several of these mandatory. Set the policy before observing results. A local educational exercise does not have external publishing authorization: M15 is pending, public release decision HOLD regardless of all other passes.

### 6.2 Failure handling

Separate a defective candidate (reject, fix, rebuild with new evidence) from a missing environment/tool/approval (hold, provision or obtain authorization, rerun). Preserve original failure output and do not change the baseline contract. If a version was already distributed, do not overwrite it; use a reviewed corrective release and consumer rollback where possible, as covered by file 07. If a candidate was never released, a corrected local fixture can reuse the teaching version in a new directory, but still requires fresh identity evidence and no mixing of artifacts. In this lab the recovery reinstalls the original known-good bytes; it does not rebuild them. A local rollback demonstration is not a live production rollback.

## 7. Supported versions, reproducibility and practical preflight

### 7.1 A compatibility matrix is evidence, not metadata

A package may claim a Python range and publish compatible tags. These determine eligibility; the only direct evidence of behavior is testing a representative environment. For the lab the declared range is Python 3.13 only, selected for continuity with earlier files. The expected wheel tag is platform independent, but only the actual local CPython/Linux row is observed. Use a wider tested range in a real reusable library where justified; do not add arbitrary upper bounds simply because the lab uses one.

| Target | Eligibility prediction | Required evidence |
|---|---|---|
| CPython 3.13 Linux x86-64 | eligible | actual build/install and contract suite |
| CPython 3.13 Windows x86-64 | eligible by declared range/tag | native Windows launcher, paths, streams and suite |
| CPython 3.13 macOS arm64 | eligible by declared range/tag | actual target install and suite |
| Python 3.12 or 3.14 | ineligible for this teaching range | specifier evaluation, actual installer rejection where possible |

For a library with runtime dependencies, test meaningful minimum and newest allowed combinations, plus realistic consumer closures. Native ML stacks add ABI, shared libraries, CPU instruction sets, driver and accelerator requirements. A wheel tag or metadata cannot guarantee GPU support. Estimate matrix cost as build targets × consumer variants × test duration; optimize by building once per required target and reusing exact artifacts across consumer tests. Never prune an explicitly supported environment silently.

### 7.2 Reproducibility and evidence

Record Python implementation/version, OS/architecture, build frontend/backend, installer, dependency closure, input source identity, exact build/installation commands, environment controls, artifact inventory and SHA-256, test code revision, expected/observed output, exit statuses, matrix and review decision. Reproducible installation selects the same verified artifacts and dependencies under a specified environment; byte-for-byte reproducible builds are a separate claim requiring independent rebuild comparison. Hashes calculated on different builds may vary due to timestamps, build dependencies or platform data. Do not assert equality without comparing it. The lab proves reuse of unchanged bytes, not reproducible archives across builds.

### 7.3 Safety and environment setup for all guided phases

Use a disposable, least-privilege Python 3.13 environment with reviewed `setuptools==82.0.1`, `packaging` (25.0 in the observed environment), uv (0.10.0 in the observed environment) available on PATH, and pip bootstrapped by venv. Obtain those tools from an approved source before the lab; never install arbitrary similarly named packages or download unknown executables. If unavailable, read and trace the driver and record blocked execution; do not pretend that tracing verifies it. No external runtime dependencies are needed. The driver checks the backend version, not its provenance. Confirm the uv executable path is trusted and check tool versions manually. Use no production credentials or sensitive data and no admin/root rights. Review the driver before running it; if a generated instruction requests secrets, remote actions, disabling controls or unfamiliar code, stop.

```bash
python --version
python -m pip --version
python -m pip show setuptools packaging
uv --version
```

Use a fresh working directory of your choosing. Save the complete driver in section 8 as `release_lab.py` in that directory. Run `python -m py_compile release_lab.py` and then `python release_lab.py`. Do not put it into the official curriculum tree. The script creates a uniquely named temporary directory and three consumer environments; it does not modify your source repository. Budget about 400 MB free space for environments and caches, and stop if your sandbox exceeds its disk or process quota. Each subprocess has a 90-second timeout; set an external wall-clock budget (e.g. 10 minutes) and restricted disk/memory/network policy. The script bounds archive member count and expanded size for its tiny trusted fixture but does not cap all subprocess output or enforce OS quotas. If interrupted, inspect the exact temporary directory and remove only that lab-owned directory after checking it contains no wanted files. Do not recursively delete a broad temp path. On success normal context-manager cleanup removes temporary files and caches; retain the terminal log and manifest summary in your own evidence notes before closing. No publication, credentials, account creation or external service interaction is authorized.

## 8. Guided Practical A — Build and inspect a release candidate

**Difficulty:** intermediate. **Objective:** establish artifact identity, verify metadata and payload, detect a defect that normal installation would not catch. **Inputs:** synthetic source, Python 3.13, pre-provisioned build tools. **Outputs:** one good wheel and sdist, inspection result, digest manifest. **Contract:** section 2.3, metadata table in section 4.2. **Non-functional requirements:** local-only operations, no real data, bounded artifact inspection, deterministic behavior for known inputs. **Architecture:** core function reads a package resource; CLI is an adapter; release driver orchestrates external tools and checks independent contract assertions. Keep package source separate from consumer tests and output files.

```text
TemporaryDirectory/
├── source/
│   ├── pyproject.toml
│   ├── README.md
│   ├── LICENSE
│   └── src/c04_releasecheck/
│       ├── __init__.py
│       ├── core.py
│       ├── cli.py
│       └── policy.json
├── dist/                   # exact good wheel and sdist
├── manifest.json           # expected digests
├── outside/test_contract.py # independent consumer suite
├── consumer/               # clean good install
├── bad-source/ and bad-dist/ # deliberately defective fixture
├── bad-consumer/           # diagnostic only
├── modified/               # copy of good wheel with changed bytes
└── recovered/              # clean recovery install
```

Before running, predict whether omission of the resource will cause build failure, import failure, dependency check failure or runtime failure. Predict how the external manifest and `RECORD` differ. The full driver below performs phases A–D in a single run so the files remain available between phases. Read it completely, including the deliberate diagnostic bypass. It is not a general release tool or archive validator. The source and test strings contain complete runnable code, and the TOML is generated for both candidates.

```python
"""Offline release verification exercise; no publication or network required."""
import base64
import configparser
import csv
import hashlib
import io
import json
import os
import platform
import shutil
import subprocess
import sys
import tarfile
import tempfile
import textwrap
import tomllib
import zipfile
from email.parser import BytesParser
from email.policy import default
from importlib.metadata import version
from pathlib import Path, PurePosixPath
from packaging.specifiers import SpecifierSet
from packaging.tags import sys_tags
from packaging.utils import canonicalize_name, parse_wheel_filename
from packaging.version import Version

NAME = 'c04-releasecheck-demo'
IMPORT = 'c04_releasecheck'
VERS = '0.1.0'
PYTHON_RANGE = '>=3.13,<3.14'
LIMIT = 5_000_000
UV = shutil.which('uv')


def require(condition, message):
    if not condition:
        raise RuntimeError(message)


def write(path, content):
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(textwrap.dedent(content).lstrip('\n'), encoding='utf-8')


def sha(path):
    require(path.stat().st_size <= LIMIT, 'artifact too large')
    return hashlib.sha256(path.read_bytes()).hexdigest()


def run(args, cwd, env, expected=0):
    args = [str(a) for a in args]
    p = subprocess.run(args, cwd=cwd, env=env, capture_output=True,
                       text=True, encoding='utf-8', errors='replace', timeout=90)
    print('$', subprocess.list2cmdline(args), flush=True)
    print(p.stdout + p.stderr, end='', flush=True)
    print('exit:', p.returncode, flush=True)
    require(p.returncode == expected, f'expected {expected}, got {p.returncode}')
    return p


def source(root, *, omit_resource=False):
    write(root / 'pyproject.toml', '''
        [build-system]
        requires = ["setuptools==82.0.1"]
        build-backend = "setuptools.build_meta"
        [project]
        name = "c04-releasecheck-demo"
        version = "0.1.0"
        description = "Local feature-quality teaching library"
        readme = "README.md"
        requires-python = ">=3.13,<3.14"
        dependencies = []
        license = "MIT"
        license-files = ["LICENSE"]
        [project.scripts]
        c04-quality = "c04_releasecheck.cli:main"
        [tool.setuptools]
        package-dir = {"" = "src"}
        include-package-data = false
        [tool.setuptools.packages.find]
        where = ["src"]
        [tool.setuptools.package-data]
        c04_releasecheck = ["policy.json"]
    ''')
    if omit_resource:
        p = root / 'pyproject.toml'
        p.write_text(p.read_text().replace('["policy.json"]', '[]'), encoding='utf-8')
    write(root / 'README.md', '''
        # Feature-quality demo 0.1.0
        Local teaching artifact, not for publication.
        Run `c04-quality 70` (pass); `c04-quality 69` (review).
        Inputs are integers in [0, 100]; invalid input exits 2.
        Python 3.13 only for this exercise.
    ''')
    write(root / 'LICENSE', '''
        MIT License

        Copyright (c) 2026 C04 teaching example contributors

        Permission is hereby granted, free of charge, to any person obtaining a copy
        of this software and associated documentation files (the "Software"), to deal
        in the Software without restriction, including without limitation the rights
        to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
        copies of the Software, and to permit persons to whom the Software is
        furnished to do so, subject to the following conditions:

        The above copyright notice and this permission notice shall be included in all
        copies or substantial portions of the Software.

        THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
        IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
        FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
        AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
        LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
        OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
        SOFTWARE.
    ''')
    pkg = root / 'src' / IMPORT
    write(pkg / '__init__.py', 'from .core import classify\n\n__all__ = ["classify"]\n')
    write(pkg / 'policy.json', '{"threshold": 70}\n')
    write(pkg / 'core.py', '''
        import json
        from importlib.resources import files

        def classify(score: int) -> str:
            """Classify an integer score in [0, 100]; reject other values."""
            if type(score) is not int:
                raise TypeError("score must be an integer")
            if not 0 <= score <= 100:
                raise ValueError("score outside [0, 100]")
            policy = json.loads(files("c04_releasecheck").joinpath(
                "policy.json").read_text(encoding="utf-8"))
            return "pass" if score >= policy["threshold"] else "review"
    ''')
    write(pkg / 'cli.py', '''
        import argparse
        from .core import classify

        def main() -> int:
            parser = argparse.ArgumentParser(description="Classify a quality score")
            parser.add_argument("score", type=int)
            args = parser.parse_args()
            try:
                label = classify(args.score)
            except ValueError as exc:
                parser.error(str(exc))
            print(label)
            return 0

        if __name__ == "__main__":
            raise SystemExit(main())
    ''')
    meta = tomllib.loads((root / 'pyproject.toml').read_text())
    require(meta['project']['version'] == VERS, 'source version drift')


def build(root, dist, outside, env):
    dist.mkdir()
    run([UV, '--offline', '--no-config', '--no-python-downloads', 'build',
         '--no-index', '--no-build-isolation', '--no-sources',
         '--no-create-gitignore', '--python', sys.executable,
         '--out-dir', dist, root], outside, env)
    wheels = list(dist.glob('*.whl'))
    sdists = list(dist.glob('*.tar.gz'))
    require(len(wheels) == len(sdists) == 1 and len(list(dist.iterdir())) == 2,
            'unexpected artifact inventory')
    return wheels[0], sdists[0]


def safe_names(names):
    require(len(names) <= 100 and len(set(names)) == len(names), 'archive member inventory')
    for n in names:
        p = PurePosixPath(n)
        require(not p.is_absolute() and '..' not in p.parts and '\\' not in n
                and ':' not in n, 'unsafe archive name')


def metadata(raw):
    m = BytesParser(policy=default).parsebytes(raw)
    require(canonicalize_name(m['Name']) == NAME, 'distribution name')
    require(Version(m['Version']) == Version(VERS), 'version')
    require(SpecifierSet(m['Requires-Python']) == SpecifierSet(PYTHON_RANGE), 'Python range')
    require(SpecifierSet(m['Requires-Python']).contains(platform.python_version()), 'current interpreter ineligible')
    require(not m.get_all('Requires-Dist'), 'unexpected runtime dependency')
    require(m['License-Expression'] == 'MIT' and m.get_all('License-File') == ['LICENSE'],
            'license declaration')
    return m


def inspect_wheel(wheel):
    name, v, _, tags = parse_wheel_filename(wheel.name)
    require(name == NAME and v == Version(VERS), 'wheel filename identity')
    require(bool(tags & set(sys_tags())), 'incompatible wheel tags')
    with zipfile.ZipFile(wheel) as z:
        infos = z.infolist()
        names = z.namelist()
        safe_names(names)
        require(sum(i.file_size for i in infos) <= LIMIT, 'expanded wheel too large')
        prefix = [n.removesuffix('/METADATA') for n in names if n.endswith('.dist-info/METADATA')]
        require(len(prefix) == 1, 'metadata count')
        prefix = prefix[0]
        metadata(z.read(prefix + '/METADATA'))
        w = BytesParser(policy=default).parsebytes(z.read(prefix + '/WHEEL'))
        require(w['Root-Is-Purelib'] == 'true' and w.get_all('Tag') == ['py3-none-any'], 'wheel tags')
        ep = configparser.ConfigParser(interpolation=None)
        ep.read_string(z.read(prefix + '/entry_points.txt').decode('utf-8'))
        require(ep['console_scripts']['c04-quality'] == IMPORT + '.cli:main', 'entry point')
        record = prefix + '/RECORD'
        rows = list(csv.reader(io.StringIO(z.read(record).decode('utf-8'))))
        require(len(rows) == len(names) and {r[0] for r in rows} == set(names), 'RECORD inventory')
        for path, digest, size in rows:
            if path == record:
                require(digest == size == '', 'RECORD self entry')
                continue
            data = z.read(path)
            actual = base64.urlsafe_b64encode(hashlib.sha256(data).digest()).decode().rstrip('=')
            require(digest == 'sha256=' + actual and int(size) == len(data), 'RECORD mismatch: ' + path)
        require(prefix + '/licenses/LICENSE' in names, 'missing license file')
        require(b'MIT License' in z.read(prefix + '/licenses/LICENSE'), 'license payload')
        require(IMPORT + '/policy.json' in names, 'missing packaged policy.json')
        require(json.loads(z.read(IMPORT + '/policy.json')) == {'threshold': 70}, 'policy payload')
        print('wheel verified:', wheel.name, 'members:', len(names), flush=True)


def inspect_sdist(sdist):
    require(sdist.stat().st_size <= LIMIT, 'sdist too large')
    with tarfile.open(sdist, 'r:gz') as t:
        members = []
        total = 0
        for m in t:
            members.append(m)
            total += m.size
            require(len(members) <= 100 and total <= LIMIT, 'expanded sdist limit')
            require(m.isfile() or m.isdir(), 'unexpected TAR member type')
        names = [m.name for m in members]
        safe_names(names)
        roots = {PurePosixPath(n).parts[0] for n in names}
        require(len(roots) == 1, 'sdist root')
        root = roots.pop()
        for n in ('pyproject.toml', 'README.md', 'LICENSE', 'src/' + IMPORT + '/policy.json'):
            require(root + '/' + n in names, 'missing sdist member: ' + n)
        with t.extractfile(root + '/PKG-INFO') as f:
            metadata(f.read())
        print('sdist verified:', sdist.name, 'members:', len(names), flush=True)


def manifest(paths, destination):
    result = {p.name: sha(p) for p in paths}
    write(destination, json.dumps(result, indent=2, sort_keys=True) + '\n')
    print('manifest:', json.dumps(result, sort_keys=True), flush=True)
    return result


def verify_manifest(paths, expected):
    require({p.name: sha(p) for p in paths} == expected, 'artifact manifest mismatch')


def reject(label, fn, message):
    try:
        fn()
    except RuntimeError as exc:
        require(message in str(exc), f'unexpected failure: {exc}')
        print('EXPECTED REJECTION:', label, str(exc), flush=True)
    else:
        raise RuntimeError('unexpected success: ' + label)


TESTS = '''
import unittest
import sys
from pathlib import Path
from importlib.metadata import distribution
from importlib.resources import files
import c04_releasecheck
from c04_releasecheck import classify

class Contract(unittest.TestCase):
    def test_identity(self):
        self.assertEqual(distribution("c04-releasecheck-demo").version, "0.1.0")
        self.assertTrue(Path(c04_releasecheck.__file__).resolve().is_relative_to(
            Path(sys.prefix).resolve()))
    def test_resource(self):
        self.assertTrue(files("c04_releasecheck").joinpath("policy.json").is_file())
    def test_normal(self):
        self.assertEqual(classify(80), "pass")
        self.assertEqual(classify(40), "review")
    def test_boundary(self):
        for score, expected in [(0,"review"),(69,"review"),(70,"pass"),(100,"pass")]:
            with self.subTest(score=score):
                self.assertEqual(classify(score), expected)
    def test_invalid_range(self):
        for score in (-1, 101):
            with self.assertRaises(ValueError):
                classify(score)
    def test_invalid_type(self):
        for score in (True, "70", 70.0, None):
            with self.assertRaises(TypeError):
                classify(score)

if __name__ == "__main__":
    unittest.main(verbosity=2)
'''


def install(wheel, venv, outside, env, expected_hash):
    run([sys.executable, '-I', '-m', 'venv', venv], outside, env)
    py = venv / ('Scripts/python.exe' if os.name == 'nt' else 'bin/python')
    req = venv / 'artifact.txt'
    write(req, f'{wheel.as_uri()} --hash=sha256:{expected_hash}\n')
    run([py, '-I', '-m', 'pip', '--disable-pip-version-check', 'install',
         '--no-index', '--no-cache-dir', '--only-binary=:all:', '--require-hashes', '-r', req], outside, env)
    run([py, '-I', '-m', 'pip', '--version'], outside, env)
    run([py, '-I', '-m', 'pip', 'check'], outside, env)
    return py


def smoke(py, outside, env, tests, *, broken=False):
    run([py, '-I', '-c', 'import c04_releasecheck; print(c04_releasecheck.__file__)'], outside, env)
    test_result = run([py, '-I', tests], outside, env, expected=1 if broken else 0)
    if broken:
        require('FileNotFoundError' in test_result.stderr and
                'FAIL: test_resource' in test_result.stderr, 'wrong negative test result')
    script = py.parent / ('c04-quality.exe' if os.name == 'nt' else 'c04-quality')
    if broken:
        p = run([script, '70'], outside, env, expected=1)
        require('FileNotFoundError' in p.stderr, 'wrong missing-resource diagnosis')
    else:
        for arg, value in [('70', 'pass'), ('69', 'review')]:
            p = run([script, arg], outside, env)
            require(p.stdout == value + '\n' and not p.stderr, 'CLI contract')
        for arg in ('101', 'abc'):
            p = run([script, arg], outside, env, expected=2)
            require(not p.stdout and 'error:' in p.stderr, 'CLI error contract')
        p = run([py, '-I', '-m', IMPORT + '.cli', '70'], outside, env)
        require(p.stdout == 'pass\n', 'module CLI contract')


def main():
    require(sys.version_info[:2] == (3, 13), 'use teaching Python 3.13')
    require(UV is not None and version('setuptools') == '82.0.1', 'reviewed uv/setuptools required')
    print('environment:', sys.version, platform.platform(), 'packaging', version('packaging'), flush=True)
    with tempfile.TemporaryDirectory(prefix='c04-release11-') as d:
        root = Path(d).resolve()
        outside = root / 'outside'
        outside.mkdir()
        home = root / 'home'
        home.mkdir()
        # Preserve only essential OS variables. This is not a security sandbox.
        env = {k: v for k, v in os.environ.items() if k.upper() in
               {'PATH', 'SYSTEMROOT', 'WINDIR', 'COMSPEC', 'PATHEXT', 'TEMP', 'TMP', 'TMPDIR'}}
        env.update(HOME=str(home), USERPROFILE=str(home), UV_CACHE_DIR=str(root / 'uv-cache'),
                   PIP_CONFIG_FILE=os.devnull, PIP_DISABLE_PIP_VERSION_CHECK='1',
                   PYTHONNOUSERSITE='1')
        run([UV, '--version'], outside, env)
        tests = outside / 'test_contract.py'
        write(tests, TESTS)
        print('PHASE A: build and inspect', flush=True)
        src = root / 'source'
        source(src)
        wheel, sdist = build(src, root / 'dist', outside, env)
        inspect_wheel(wheel)
        inspect_sdist(sdist)
        original = manifest([wheel, sdist], root / 'manifest.json')
        print('PHASE B: clean installed tests', flush=True)
        py = install(wheel, root / 'consumer', outside, env, original[wheel.name])
        smoke(py, outside, env, tests)
        print('PHASE C: missing resource and wrong digest', flush=True)
        badsrc = root / 'bad-source'
        source(badsrc, omit_resource=True)
        badwheel, badsdist = build(badsrc, root / 'bad-dist', outside, env)
        reject('missing resource', lambda: inspect_wheel(badwheel), 'missing packaged policy.json')
        # Deliberate diagnostic bypass ONLY in this disposable lab; never promote it.
        badpy = install(badwheel, root / 'bad-consumer', outside, env, sha(badwheel))
        smoke(badpy, outside, env, tests, broken=True)
        modified = root / 'modified'
        modified.mkdir()
        copy = modified / wheel.name
        shutil.copyfile(wheel, copy)
        with copy.open('ab') as f:
            f.write(b'controlled mutation')
        reject('changed bytes', lambda: verify_manifest([copy, sdist], original), 'manifest mismatch')
        # Verify that pip also rejects a changed file against the original digest.
        bad_req = root / 'wrong-digest.txt'
        write(bad_req, f'{copy.as_uri()} --hash=sha256:{original[wheel.name]}\n')
        p = run([py, '-I', '-m', 'pip', '--disable-pip-version-check', 'install',
                 '--no-index', '--no-cache-dir', '--force-reinstall', '--only-binary=:all:',
                 '--require-hashes', '-r', bad_req], outside, env, expected=1)
        require('DO NOT MATCH THE HASHES' in p.stderr, 'unexpected hash failure')
        print('PHASE D: recover exact tested bytes', flush=True)
        verify_manifest([wheel, sdist], original)
        recovered = install(wheel, root / 'recovered', outside, env, original[wheel.name])
        smoke(recovered, outside, env, tests)
        verify_manifest([wheel, sdist], original)
        print('LOCAL VERIFICATION PASS; public release HOLD (external gates not evaluated)', flush=True)
    require(not root.exists(), 'temporary directory cleanup')
    print('temporary directory cleaned', flush=True)


if __name__ == '__main__':
    main()
```

### 8.1 Walkthrough: construction, build and inspection

`source()` writes a project using a `src/` layout. The `package-data` table explicitly includes the policy resource, while `include-package-data = false` avoids relying on implicit inclusion. The fixture uses a static version and a license declaration supported by the selected setuptools backend. `core.classify` validates the type and range before reading the packaged JSON. Note that `bool` subclasses `int`, so the intentional `type(score) is int` check rejects `True` and `False`. A real library may choose a different integer-like input contract; record the decision before tests. The resource is read each call for simplicity: a real high-throughput inference pipeline may load and validate policy once and manage explicit lifetime and updates.

`run()` invokes an argument vector with no shell, reports the exit code, and stops on unexpected status. A minimal environment strips inherited Python/pip/uv configuration and credentials as far as the allowlist goes; `PIP_CONFIG_FILE` points to the null device and uv uses a temporary cache. Environment sanitization reduces accidental inputs but cannot enforce containment. Check PATH and executable trust separately. The driver uses ordinary exceptions for release checks rather than `assert` so optimized Python execution cannot disable these gates. Tests use `unittest` assertions.

`build()` calls uv with global `--offline` (disable its network access), `--no-config` (ignore discovered configuration) and `--no-python-downloads`; the build command uses `--no-index` (no registry), `--no-build-isolation` (preinstalled backend), `--no-sources` (ignore uv source overrides), `--no-create-gitignore` (avoid an additional output file), `--python` (select interpreter) and `--out-dir` (empty artifact destination). With no explicit `--wheel` or `--sdist`, uv produces an sdist and builds the wheel from that sdist. The log should say so. This is not a fresh isolated dependency provisioning test. The expected inventory contains exactly two files. The backend may create intermediate files in the new source tree; never use such a modified workspace as proof of a clean revision in a real release.

`inspect_wheel()` checks filename identity and the intersection of wheel tags with the builder interpreter's supported tags. It reads the `METADATA` using a message parser, checks constraints semantically and verifies the currently running interpreter. The entry-point parser checks the intended launcher target without executing it. It checks that `RECORD` accounts for every fixture member, verifies individual SHA-256 digests and sizes and requires the resource and license. `inspect_sdist()` checks source structure and metadata without extracting members to disk. For this controlled source it limits archive size and types; it does not implement the entire wheel/sdist spec, cryptographic trust or exhaustive input hardening. `manifest()` hashes both archives and prints the exact values. For tiny bounded files `read_bytes()` is simple; for multi-gigabyte ML artifacts stream blocks into SHA-256 to keep memory bounded. A full scan costs O(B) time for B bytes of archive payload; memory is proportional to the largest buffer plus inventory, and ZIP/TAR decompression can add cost. A digest of the full archive and internal record checks complement each other.

**Expected phase A observations:** successful source and wheel build, one wheel and one sdist, `wheel verified`, `sdist verified`, manifest with two hexadecimal digests. If you have a build error, stop; inspect the backend, interpreter and flags, and rerun in a fresh temporary workspace. Do not resolve a failure by relaxing the artifact inventory. For independent modification, add a second small required resource and extend the inventory and contract tests. Hint: update source, explicit package data and expected behavior together. Acceptance: explain which gate detects omission, record both archive paths and digests, show the successful result.

## 9. Guided Practical B — Clean installation and smoke testing

**Difficulty:** intermediate. **Purpose:** prove an actual consumer uses the release artifact rather than source or an editable install. **Prerequisites:** successful phase A, section 5. **Input:** exact good wheel and digest, separate test file. **Output:** a fresh environment, dependency check, import-origin log, test results and command output. **Contract:** no runtime dependency other than the Python standard library; all section 2.3 cases pass. No network, no changes to system Python.

Trace `install()` in the driver. It creates a new venv and uses the venv interpreter, not the build interpreter, for pip. The `artifact.txt` line uses the wheel URI and approved hex digest. Because this fixture has no other runtime dependencies, it is sufficient for the lab. Real packages need a complete dependency closure. `pip check` should print `No broken requirements found.` (exact wording may vary by pip). The launcher is generated by the installer from the entry point, not shipped as a handwritten shell script. There is no activation step and no use of a global console command. The `outside` directory contains the independent tests, not the source package. The Python `-I` invocation reduces path contamination. The test uses `Path(...).is_relative_to(sys.prefix)` to verify the resolved import location in this controlled environment; for unusual import loaders or namespace packages adapt the test appropriately.

Trace `smoke()`. It logs a basic import, then runs the six-method `unittest` suite. The separate CLI calls check real launcher stdout, stderr and return code. It also runs the module entry point through `python -m`. This deliberately separates import success, metadata consistency and behavioral success. Predict the following before executing (illustrative expected results, not your observed evidence):

```text
.../consumer/lib/python3.13/site-packages/c04_releasecheck/__init__.py
Ran 6 tests ... OK
c04-quality 70 -> stdout: pass, exit 0
c04-quality 69 -> stdout: review, exit 0
c04-quality 101 -> diagnostic, exit 2
c04-quality abc -> diagnostic, exit 2
python -m c04_releasecheck.cli 70 -> pass, exit 0
```

Windows paths differ. The runner logs stdout and stderr combined for readability but checks them separately in captured results. Do not count a CLI exit 0 with unexpected output as a pass. The Python API rejects a boolean and a floating-point score; CLI parsing rejects invalid text before the API is called. A malformed config or missing resource can raise a different exception, which is an operational defect for this teaching release rather than an invalid user argument. This lab does not implement a full domain-specific configuration error hierarchy.

**Independent task:** create an additional independent test for the resource's documented threshold contract and one for import origin without using the production function as the oracle. Hint: write the expected value before running it. A version check using `importlib.metadata` answers which distribution is installed, whereas `__file__` helps determine which module was imported. Show both. Acceptance: reproduce the good install, explain why running from the checkout is weaker, retain test count and exact exit statuses. If static tools are available in your reviewed environment, save the generated source text as a separate local project and apply the Module 08 lint/type workflow; document actual results, do not assume that annotations enforce runtime type safety.

## 10. Guided Practical C — Reject a plausible but incomplete artifact

**Difficulty:** intermediate to advanced. **Objective:** isolate a packaging defect from a dependency or algorithm defect and show that integrity checks are not interchangeable with functional checks. **Inputs:** new synthetic source without explicit `policy.json` package data; changed copy of the valid wheel. **Output:** controlled rejection evidence and failed installed tests. **Constraint:** never publish or promote the defective candidate; never change the original archive. Phase C intentionally bypasses one failed inspection to examine the broken artifact in a dedicated throwaway consumer. In a real pipeline the first rejection stops the candidate.

`source(..., omit_resource=True)` removes the data inclusion list in a different clean source directory. The JSON still exists in the source tree, so source-based behavior could appear correct. The backend can produce an internally consistent wheel missing the file. Predict the check outcomes:

| Check | Prediction for missing-resource wheel |
|---|---|
| build | succeeds |
| metadata and hashes of listed members | can be internally consistent |
| required resource inventory | rejects |
| diagnostic installation using that candidate's own digest | succeeds |
| dependency consistency | passes because no runtime dependency is declared |
| import | succeeds because the function reads the resource when called |
| normal and boundary behavior | fails with missing-resource error |
| invalid input tests | still pass because validation happens before resource loading |

The `reject()` helper checks a specific expected message and fails if the operation unexpectedly succeeds. The broken installed suite requires a nonzero status and the missing-resource diagnostics. A test failure is not automatically the one you intended; inspect the traceback, identify the exact missing path and compare source, archive and installed paths. The source was not missing the file; build inclusion was wrong. The correct remedy is package configuration, not a random `sys.path` change or catching and ignoring `FileNotFoundError`. A permissive fallback threshold could silently change risk decisions. For recovery, compare to the known-good manifest and use the already tested bytes.

In the second negative scenario, a copy of the good wheel receives appended bytes. Even if an archive reader could still open it, the whole-file digest changes. The manifest check rejects the changed copy, and pip hash-checking also rejects it against the original expected digest. The diagnostic forced reinstall targets only the disposable consumer and is expected to fail before installing the modified artifact. Never force reinstall an unknown candidate into an actual production environment. A changed file must not be assigned a new trusted digest just to pass validation. If a digest does not match a trusted source, stop, investigate and retrieve verified bytes again.

**Independent task:** design another fault where the archive and installation succeed but the installed CLI fails (e.g. incorrect callable target), and one fault where metadata makes the interpreter ineligible. Hint: change one variable at a time and preserve the original candidate. Specify expected failing layer before running. For an advanced challenge, build a tiny trusted local dependency declared by your package, omit it from the approved wheelhouse, and demonstrate resolver rejection without using the public index. Do not weaken the contract. Acceptance: explain the difference between metadata, resolution, artifact identity and runtime failures; save negative evidence and a recovery plan.

## 11. Guided Practical D — Recover verified bytes and decide release readiness

**Difficulty:** advanced integration. **Purpose:** prove recovery does not invalidate artifact identity. **Input:** original manifest, original wheel and sdist, independent tests. **Output:** re-verified inventory, fresh recovery environment and local verification decision. **Requirements:** do not rebuild, overwrite or reuse the defective environment; digest and tests must match the original contract. `verify_manifest()` checks complete filename-to-digest equality against the original mapping. It is sufficient for this controlled in-memory reference, not for a remote approval service. The third clean consumer installs the original wheel and repeats the same tests and CLI checks. Only the already verified good archive is selected. A final manifest verification confirms the originals were not modified by the fault exercise.

The final printed line means the local verification phases completed and public publication is still on HOLD. A real release gate must bind the result to a protected approval, version, source identity and destination. If a correction actually changes a candidate, build a new candidate and repeat all applicable checks. If the version was already released, follow the corrective-release policy in file 07. Preserve previous approved artifacts; do not rely on deleting remote versions or rebuilding them during rollback. A deployment may also need data migration or configuration rollback, which the lab does not model.

**Evidence record for phases A–D:** copy the command log, tool versions, two original artifact digests, inventory counts, test results, rejection messages, recovery evidence and cleanup result into your learning notes. Complete checklist M01–M16 with explicit status; mark external verification and actual untested matrix rows pending. The lab automatically removes temporary files, so save evidence from the terminal before closing it. If you need retained artifacts, copy only your trusted local artifacts into an explicitly selected lab evidence directory *before* cleanup via a reviewed modification; do not copy credentials or arbitrary archives. For independent implementation, replace the in-memory manifest with a separately stored expected manifest and simulate an unauthorized change. Hint: define who can write the approved reference and how integrity is established. Acceptance: demonstrate a mismatch blocks local approval and explain why a passing hash is not evidence of signer identity.

## 12. Systematic troubleshooting and common misconceptions

Start by locating the failed layer. Record the command, exit code, current directory, interpreter, distribution identity and artifact digest. Compare the evidence against the expected contract. Reproduce in a disposable workspace with exactly one controlled change. Preserve the first diagnostic and test it again after correction.

| Symptom | Investigate first | Corrective action |
|---|---|---|
| Frontend cannot load backend | `[build-system]`, available build requirements, selected interpreter | Provision reviewed requirements; do not bypass isolation for an unknown reason |
| Wrong/multiple artifacts | output directory and source version | create new clean output directory; rebuild and reverify |
| Wheel missing module/resource | package discovery, data inclusion, sdist contents | correct source/config and inspect rebuilt wheel |
| Version mismatch | metadata, filename, source/tag and docs | correct versioning policy; re-run full gate |
| Wheel rejected by pip | Python constraint, ABI/platform tags, dependency availability | select actual supported artifact/environment; do not rename wheel |
| `ModuleNotFoundError` | active interpreter, installed distribution, import origin | fix installation or dependency declaration |
| import succeeds but callable fails | contract/resource loader, actual installed path | inspect artifact and runtime behavior; fix source or inclusion |
| command not found | environment scripts directory, `[project.scripts]` and install status | use exact environment path; verify entry point |
| command starts but wrong exit/output | launcher target and CLI contract | exercise normal and invalid input, capture streams |
| `pip check` reports conflict | declared requirements and installed versions | resolve approved compatible closure; do not ignore or force arbitrary versions |
| `pip check` passes but runtime fails | undeclared imports/resources/native libraries | add meaningful installed tests and correct packaging |
| `twine check` fails | metadata and long-description content type/rendering | fix docs/metadata, rebuild and revalidate |
| SHA-256 mismatch | expected manifest, actual file origin, accidental rebuild or tampering | quarantine candidate and retrieve trusted file |
| security/license check unavailable | tool, source inventory, legal owner | mark pending/hold; obtain review rather than claiming safety |
| test passes only in development tree | editable install, cwd, stray dependencies | recreate clean consumer and exercise exact wheel |

Misconceptions to reject: "build successful means ready"; "wheel tag means all versions supported"; "pip check is a vulnerability scan"; "all smoke tests passing means correctness"; "hash verifies publisher"; "a signed wheel has no vulnerabilities"; "an MIT metadata field makes all bundled code MIT"; "rebuild after approval is harmless". For each, identify the missing evidence. If an AI agent proposes removing a failing test, patching `sys.path`, changing the expected digest, adding a fake dependency or marking a skipped check passed, reject the proposal until independently justified and tested.

## 13. Engineering applications and trade-offs

A release pipeline has distinct responsibilities: source review, build, artifact inspection, installed testing, security/license review, policy decision and authorized distribution. A small local tool can run these serially. A larger organization may split them across CI jobs and platform workers. Pass exact artifacts with immutable identity between jobs, never rebuild at the publish boundary. A publishing job should have only the required permissions and identity; build/test jobs should not have publication credentials. Protected environments and approvals help enforce policy, not prove correctness. This lesson does not provide a runnable hosted workflow or perform any publishing action.

| Engineering domain | Example release gate | Additional evidence beyond this lab |
|---|---|---|
| Software/backend engineering | SDK wheel API + installed command | network/service contract tests, backwards compatibility |
| Data engineering | transformation library schema/resource validation | data contract, representative synthetic rows, integration with pipeline |
| ML engineering | feature library identical training/serving behavior | numerical tolerances, dependency minimums, data drift/feature schema checks |
| MLOps | exact inference dependency and model-adapter release | model evaluation, runtime/driver compatibility, deployment canary and recovery |
| GenAI/agent engineering | tool SDK installed interface and plugin policy | evaluation fixtures, tool authorization, prompt-injection and safety checks |
| AI infrastructure | optimized inference extension package | native ABI, GPU/driver matrix, memory/performance regressions, signed provenance |
| DevOps/platform | build-once artifact promotion with evidence | managed identities, policy enforcement, artifact retention, operational monitoring |

Do not force the same gate on every project. A pure library can use small deterministic contract tests and a narrow compatibility matrix; a GPU extension needs real target hardware. Small projects can use standard library tools, while larger release workflows benefit from validated archive tooling, CI matrices and independent review. Build isolation increases provisioning work but reduces hidden dependencies; reusing an approved offline environment can lower network cost but needs stronger version and provenance control. Hashing and inspection add I/O time proportional to artifact size; build once and cache only content-addressed, verified artifacts. More tests increase time and cost; prioritize critical consumer contracts, risk and promised compatibility. Avoid mock-heavy smoke tests that never exercise the real artifact. A passing test suite cannot replace review of security, licensing, performance or recovery in its own scope.

## 14. Independent engineering exercises — attempt before asking for solutions

For all exercises, use the shared lab safety and environment requirements in section 7.3, the contract-first method and mandatory evidence checklist. Use only disposable local fixtures. No external package publication, system-wide installs or unreviewed tools. Write the expected outcome before code. Do not reuse the guided runner unchanged; a reviewer should be able to identify your own decisions. The following tasks provide requirements and graduated hints, not full solutions.

### Exercise 1 — Installed resource regression (foundation to intermediate)

**Problem:** create a tiny package `c04-resource-practice` that returns a label based on a packaged threshold of 50. Create `pyproject.toml`, `src/`, README, LICENSE and an external test file. Accept integer values 0–100, reject invalid types/ranges; 49 -> `review`, 50 -> `pass`. Provide a command that prints a label, errors with status 2 for invalid arguments. Build a wheel and sdist in empty output directory and test both the resource presence and real installed call. Remove inclusion in a separate source copy. Diagnose the failure and fix the inclusion without deleting tests.

**Hints:** first draw source-to-wheel-to-install file paths; next compare archive members; then use `importlib.resources` and check the consumer path. **Acceptance:** clean install succeeds for good artifact, the defective one is rejected, and recovery is evidenced. Deliver a small tree, contract tests, manifests, logs, and a one-paragraph explanation. Run lint/type checks if provisioned and record unverified checks. Delete only lab-owned directories after capturing evidence.

### Exercise 2 — Dependency and compatibility gate (intermediate)

**Problem:** create two synthetic distributions in independent directories: a dependency exposing `normalize(value)` and a consumer package requiring a documented version range. Provide two compatible local dependency versions and one deliberately incompatible candidate. Declare a tested Python range and a consumer command. Test an allowed local closure, then demonstrate a missing dependency or version conflict without contacting a public index. Inspect `Requires-Dist`, run `pip check` in clean environments, verify outputs and failure diagnostics. Use only known synthetic wheels. Provide a target compatibility table and explicitly mark absent interpreters as untested.

**Hints:** separate library version range from application's pinned closure; make an approved local wheelhouse; hash every artifact in the closure; test independently chosen expected values rather than implementation-generated outputs. **Acceptance:** reproducible local install with declared dependencies, negative resolution case, restored compatible environment, precise explanation of why metadata is not behavioral proof. Evidence: exact versions, artifacts, hash list, stdout/stderr/exit codes, test report and limitations. Keep within the section 7 resource budget.

### Exercise 3 — Evidence-bound gate and tamper detection (advanced)

**Problem:** implement a small release-check program with explicit `PASS`, `FAIL`, `PENDING`, `N/A` states. Inputs: an expected artifact manifest and test result records for the checklist. Outputs: local decision and explanation. Mandatory checks must never pass by default; `N/A` requires a scope reason. A modified wheel, missing mandatory result, wrong artifact identity, duplicated filename or unapproved destination must block approval. A fully verified local candidate may be marked locally eligible; public distribution always remains on HOLD in this exercise. Keep expected digest reference separate from candidate bytes. Do not attempt to implement real production authorization or a signature protocol.

**Hints:** define a state-transition table before programming; compare sets and digests; separate pure policy decisions from I/O; design negative tests that change one field. **Acceptance:** meaningful tests cover valid, invalid, boundary and missing-evidence cases, no blanket exception suppression, no remote action, clear audit evidence. Explain where a protected approval/signature service would be necessary. Deliver code, test results, example input and output records, decision rationale and cleanup record.

### Exercise 4 — Review a misleading release report (advanced)

**Problem:** a colleague supplies a report: “`pip install -e .` succeeded; `pip check` clean; 100% tests passed; wheel is safe to publish; rebuilt after approval to fix README.” Design a review that rejects unsupported claims. Build a tiny synthetic wheel demonstrating one omitted resource or incorrect launcher. Retain original tests and design one independent acceptance test that fails on the bad artifact. Produce a revised report with exact hashes, observed failures, pending security/license checks and a hold/recovery plan. Compare the cost of source-only tests with actual installed testing.

**Hints:** ask which bytes were tested; check import origin; distinguish a documentation-only source change from an archive digest change; review tests for mocks, deleted assertions and oracle reuse. **Acceptance:** independent evidence disproves at least one false claim; no fabricated scan, lint, security or compatibility result; the revised report correctly distinguishes expected, observed and not executed. Deliver a review diff, logs and a five-minute technical defence without AI assistance.

## 15. Integrated mini-project — Release verification for an ML feature utility

**Overview:** implement a dependency-light feature-quality library that categorizes input records and exposes an installed CLI. Use synthetic examples only. This is a practice project inside this lesson, not a new curriculum folder or the later formal Module 22 project. The problem is to prevent a local training pipeline from consuming an incomplete or incompatible wheel.

**Requirements and contract:** design a public function `validate_score(score)` accepting integers 0–100 and returning `accepted` at >=80 and `review` below. Reject bool/float/text inputs with `TypeError` and out-of-range values with `ValueError`. Store threshold and a policy version in a packaged JSON resource; validate its schema and document failure behavior. Expose `quality-check` as a console script: valid inputs write one label and exit 0; invalid input emits an appropriate diagnostic and nonzero status. Include project metadata, README, license information appropriate to your own synthetic code, changelog, source layout and independent tests. Declare a Python support range you can justify. Optional extension: a tiny local approved dependency and an explicit locked consumer closure. No actual ML model or GPU is needed.

```text
local practice workspace/
├── feature-project/ (metadata, docs, src/feature_quality/)
├── build-output/   (one sdist and applicable wheels)
├── consumer-tests/ (outside source)
├── evidence/       (manifest, test logs, checklist, decision)
└── gate.py         (your local orchestration, optional)
```

**Implementation milestones:** (1) write the contract and expected test table; (2) create code and resource with source-level tests; (3) build from a clean source snapshot and inspect both artifacts; (4) create fresh consumer and install exact verified wheel; (5) run smoke and representative functional tests, verify CLI, dependency consistency and origin; (6) verify docs and license file presence and record security preflight limits; (7) create one broken candidate and one changed-artifact copy, prove rejection; (8) recover approved original bytes in a new environment, and write an evidence-bound local decision. Test a source build if distributing an sdist. Where a supported interpreter/platform is not available, mark that matrix row pending and do not claim support was verified. Add optional lint/type checks using Module 08 tooling when available.

**Quality requirements:** review every dependency and executable, no secrets, no network required, no destructive operations on main repositories, timeouts and bounded local fixtures, stop on unexpected failure. Document exact environment, commands, expected outputs and observed outputs. A source test, checksum or mock does not replace installed integration. Keep approved digest records separate. Make the checklist mandatory/optional distinction explicit, and maintain a no-publication policy. Recovery should restore known-good bytes, not rely on regenerating a similarly named file. Review the security and license evidence; a complete external vulnerability or legal assessment remains separate.

**Acceptance criteria:** good artifacts and metadata match contract; a real clean installed package executes normal/boundary/invalid cases; installer uses expected artifact; dependency check succeeds for the good environment; intentional broken candidate and digest modification are rejected; baseline recovery passes; no unauthorized action; docs and checklist show pending checks; learner can explain the pipeline and correct a new fault without a supplied solution. Deliver local evidence, a simple architecture diagram, test suite, metadata/configuration, artifacts/manifest (if retained safely), checklist and review report. Do not mark the formal module project complete on this basis.

## 16. Knowledge assessment and technical defence

Attempt the questions closed-book. For prediction questions, write the expected result and reasoning before running a program. For open questions, provide one concrete counterexample and evidence. Do not ask AI to solve the independent assessment first.

1. What is the difference between a source tree, distribution, artifact, release and deployment?
2. Why can source tests pass while an installed wheel fails?
3. Which dependency environment does a PEP 517 frontend isolate, and what does it not isolate?
4. Why did the lab disable build isolation, and what production evidence is missing?
5. What is the purpose of building a wheel from the sdist?
6. Distinguish a wheel tag and `Requires-Python`.
7. Why can `py3-none-any` be ineligible for Python 3.12 in this lab?
8. How can two metadata specifier strings represent the same constraint?
9. Explain `METADATA`, `WHEEL`, `RECORD` and `entry_points.txt`.
10. Why are `RECORD` checks and external SHA-256 checks different?
11. What does a hash fail to prove about the publisher and software behavior?
12. How do an editable installation and normal wheel installation differ for testing?
13. What does running outside the source tree protect against? What risks remain?
14. Why invoke the target environment's Python explicitly?
15. What does `pip check` validate? Give two defects it cannot detect.
16. Predict the import, dependency check and functional test outcomes when `policy.json` is missing.
17. What stdout, stderr and exit status should the CLI produce for 69, 70 and `abc`?
18. Why is `True` rejected by the teaching API despite being an `int` subclass?
19. What does Twine's check evaluate, and why is it not a replacement for smoke tests?
20. Why is a license expression not a full license-compliance review?
21. What makes a supported-version matrix different from a declaration of support?
22. How should a pipeline respond if a validly tested wheel is rebuilt with different bytes?
23. Distinguish reject, hold, locally verified, authorized promotion and deployment.
24. How would you detect an AI-generated test suite that silently weakens the original contract?

**Independent defence:** in a new disposable project, implement an installed resource and a test that fails when it is omitted. Explain frontend/backend roles, version/tag semantics, import origin, test oracle, manifest identity, failure classification and the specific reason public release must remain on HOLD. Demonstrate the fix and rerun the original test unchanged. Ask a reviewer to select an unannounced boundary case or defect. Do not count memorization or guided copying as mastery.

## 17. Completion evidence, mastery gate and remediation

Record a table for your own work:

| Evidence field | Learner entry |
|---|---|
| Date, source revision/snapshot and contract | pending |
| Python, platform, frontend/backend, pip, dependency set | pending |
| Build commands, inventory and SHA-256 | pending |
| Artifact metadata, resource, license and entry-point checks | pending |
| Clean installation and import-origin evidence | pending |
| Positive and negative test output, actual exit statuses | pending |
| Supported-version matrix and limitations | pending |
| Documentation rehearsal, security/license status | pending |
| Negative fault evidence and independent recovery | pending |
| Release decision, outstanding checks, scope/authorization | pending |
| Independent modification and technical defence | pending |

Proposed instructional scoring rubric (not a universal industry standard): theory and terminology 15; contract/oracle 15; build/inventory/metadata 15; clean installation and testing 20; negative diagnosis and recovery 15; safety, license/security and release gate 10; evidence/independent defence 10. Aim for 80/100 and all essential checks within the local exercise. Essential vetoes: inability to reproduce a good clean install, missing negative evidence, unjustified skipped tests, false compatibility/security/publication claims, unsafe or unauthorized operation, unexplained material code changes or fabricated results. A high score cannot override these. Public publication is not a learning requirement. Unknown external checks remain pending, not waived. This is a proposed lesson-level gate; the approved stage/module governance owns the final completion rules.

Remediate by layer: review file 01 for backend failures, file 02 for artifact tags/inventory, file 12 for constraints, file 03 for launcher errors, file 06 for trust/digest versus signatures, file 07 for version/recovery, Module 09 for test design, Module 17 for security and upcoming files 09/10 for supply-chain preflight. Re-run the original failing test after correction and then the full relevant suite. Record new evidence without overwriting the original diagnostic. If a tool or target is unavailable, document what was actually demonstrated and what remains unverified. Do not claim completion of learning activities solely because this file exists.

## 18. Summary and next scheduled lesson

A release is an evidence-bound decision, not a successful build command. Build the intended artifacts from reviewed inputs, inspect both content and metadata, preserve identity, test from a clean installed consumer outside the source tree, cover representative behavior and failure paths, evaluate actual compatibility, and review documentation, security and license requirements. Promote only authorized, tested bytes. A smoke test establishes a small usability signal, not comprehensive software correctness, security, compatibility or production readiness.

Next scheduled file (category 53/77, module 11/18): [`09-private-indexes-and-internal-packages.md`](../SC04-Private-Indexes-Supply-Chain-and-License-Compliance/09-private-indexes-and-internal-packages.md). Study internal distribution, controlled indexes and dependency confusion before performing any authorized remote publishing. The next file may not yet exist. Progress only after independently demonstrating this lesson's contract and verification tasks, and subject to the curriculum's outstanding review and freeze requirements.
