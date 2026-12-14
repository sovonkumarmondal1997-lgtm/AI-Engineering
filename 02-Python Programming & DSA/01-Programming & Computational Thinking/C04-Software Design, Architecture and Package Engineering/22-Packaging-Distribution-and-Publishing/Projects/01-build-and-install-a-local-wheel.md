# Project 01 — Build and Install a Local Wheel

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `22-Packaging-Distribution-and-Publishing/`  
**Project file:** `Projects/01-build-and-install-a-local-wheel.md`  
**Scheduled position:** 55/77 (category); 13/18 (module).  
**Type:** Integrated practical engineering project specification, not a conventional lesson.  
**Baseline:** CPython 3.13; local pure-Python distribution; no external release.  
**Status:** Reviewed specification candidate; formal freeze and learner completion remain separate decisions.

## 1. Project brief and learning outcomes

### 1.1 Problem statement

You have written a small reusable Python utility that works in a development checkout. Another engineer must use it without copying the repository, manually editing `sys.path`, or sharing your development environment. The consumer needs to know the distribution version, compatible interpreter, public interface, required dependencies, license information and precise artifact identity. Your responsibility is to produce a local wheel and source distribution (sdist), verify what was built, install the exact wheel into a clean environment, demonstrate the public contract from an unrelated working directory, and decide whether the artifact is acceptable for the stated local scope.

This is a release engineering project. A source-code test alone cannot complete it. A successful build, an import, or a green `pip check` alone cannot complete it either. You must connect the reviewed source to the tested artifact, retain evidence and reject a deliberately defective candidate. A package that installs but lacks its documented launcher is a useful example of failure at a different layer from Python syntax or dependency resolution.

### 1.2 Why this matters

Imagine a feature validation library used by a model training notebook and an inference batch job. One engineer develops a function locally; another installs a built distribution in a different environment. If the packaged files differ from the repository, the environments can behave differently even though they claim the same project version. A release engineer reduces that risk by inspecting and testing the distribution bytes, documenting compatibility and recording what remains unverified. This project is intentionally small so you can investigate each step instead of hiding release errors behind a large application or hosted infrastructure.

At the end, you should be able to independently:

- Translate a public interface and documented support policy into package metadata, a source layout, and testable release requirements.
- Explain build frontend versus backend, build requirements versus runtime requirements, and wheel versus sdist.
- Build both artifacts from reviewed source, inspect metadata, payload, compatibility tags, entry points and licenses, and preserve a digest manifest.
- Install precisely identified bytes into a new environment and prove import origin, CLI behavior, dependency consistency and failure contracts independently of the checkout.
- Reconcile declared, resolved and installed dependencies and identify which evidence is absent. Explain what an SBOM, vulnerability report, license review, digest and attestation each establish and do not establish.
- Implement a local release decision, block defective or changed artifacts, recover using a previously verified artifact, and defend all engineering choices without AI assistance.

### 1.3 What you will deliver

There are two different activities. **Track A** is a guided, disposable reference rehearsal. It illustrates the full local lifecycle with a dependency-free doubling function derived from the roadmap's Appendix A idea. It is deliberately a separate synthetic package, not your Module 08 project and not a reconstruction of the entire Appendix A registry. **Track B** is your independently implemented project: reuse the CLI package you built in Module 08 if it is available and authorized. Otherwise create a small equivalent package meeting the independent contract in §5 and disclose the substitution. Track A is not a substitute for Track B. Copying the reference driver and changing names does not establish independent mastery. The reference implementation is AI-generated instructional code; inspect it and run it only after reviewing it. The proposed architecture below becomes an implemented architecture for your project only after you supply evidence.

Estimated learner effort: 8–14 hours for the core project after completing prerequisites, with additional time for remediation and optional tools. This estimate is a planning aid, not an acceptance rule. No paid compute, APIs, GPU, cloud account or public upload is necessary.

## 2. Curriculum alignment and entry gate

The preceding lessons provide the mechanisms; this project integrates them rather than teaching them again. The original roadmap's Module 22 project calls for a wheel and sdist, clean installed execution, metadata/digest evidence and a local release decision. Project source and generated files belong in a separately approved disposable workspace, not new curriculum folders. Keep the supplied Markdown filename unchanged.

| Prerequisite owner | What you should already know | Evidence before starting |
|---|---|---|
| Computer Fundamentals / Linux | Paths, terminal, exit codes, processes, file permissions, environment variables | Identify the active interpreter and working directory; explain user-level execution |
| C01 and C02 | Functions, exceptions, `pathlib`, argparse, stdin/stdout/stderr, configuration, archives and subprocesses | Write and test a pure function and its CLI adapter |
| Module 08 | `src/` layout, metadata, venv, pip/uv, dependency declarations, Ruff/mypy and local Git | Recover your original project source and show its setup commands |
| Module 09 | Test oracle, independent negative and boundary tests, tracebacks | Predict a failure and write a test that catches it |
| Module 16 | Public API, error contract, separation of concerns, architectural decisions | Name the public imports and failure semantics |
| Modules 17–18 | Trust boundaries, secrets, controlled execution, evidence and release hygiene | Review approved package origin and record allowed operations |
| Module 24 bridge | Python compatibility and interpreter-specific features | Distinguish metadata eligibility from demonstrated behavior |

Review these Module 22 files in the existing scheduled order (links are relative to this project file; they resolve in the original tree once the curriculum is assembled):

| File | Project responsibility |
|---|---|
| [01 — build backends](../SC01-Build-Systems-Distribution-and-Compatibility/01-build-backends-and-pep-517.md) | PEP 517 and build environment |
| [02 — wheels and sdists](../SC01-Build-Systems-Distribution-and-Compatibility/02-wheels-sdists-and-binary-compatibility.md) | Artifact inventory, compatibility tags and `RECORD` |
| [12 — constraints](../SC01-Build-Systems-Distribution-and-Compatibility/12-pinning-supported-python-versions-and-dependency-constraints.md) | Interpreter and dependency policy |
| [03 — entry points](../SC02-Entry-Points-Plugins-and-Package-Organization/03-entry-points-and-console-scripts.md) | Installed launcher and metadata |
| [04 — plugins](../SC02-Entry-Points-Plugins-and-Package-Organization/04-plugin-architectures-with-entry-points.md) | Trusted discovery; do not load unrelated installed plugins |
| [08 — namespace packages](../SC02-Entry-Points-Plugins-and-Package-Organization/08-namespace-packages-and-monorepos.md) | Choose a regular single package rather than an unnecessary monorepo |
| [05 — publishing](../SC03-Publishing-Release-Automation-and-Verification/05-publishing-to-testpypi-and-pypi.md) | Local versus external release boundaries |
| [06 — release trust](../SC03-Publishing-Release-Automation-and-Verification/06-trusted-publishing-and-signed-releases.md) | Digest, identity, provenance and authorization are distinct |
| [07 — versioning](../SC03-Publishing-Release-Automation-and-Verification/07-versioning-changelogs-and-release-automation.md) | Source revision, changelog and release record |
| [11 — release checklist](../SC03-Publishing-Release-Automation-and-Verification/11-build-install-smoke-test-and-release-checklist.md) | Consumer verification and rejection of broken distributions |
| [09 — private indexes](../SC04-Private-Indexes-Supply-Chain-and-License-Compliance/09-private-indexes-and-internal-packages.md) | No unapproved index fallback; approved wheelhouse |
| [10 — SBOM and licenses](../SC04-Private-Indexes-Supply-Chain-and-License-Compliance/10-sbom-and-license-compliance.md) | Inventory reconciliation and bounded license review |

Do not assume that earlier candidate files are approved or frozen. Record the prerequisite evidence you actually possess. If the previous project, stage governance or approved templates are unavailable, mark this explicitly; use the provisional evidence format in this file and reconcile with the official versions when available. A learner who cannot create an environment or distinguish source import from installed import should revisit Modules 08 and 09 before Track B.

## 3. Requirements, scope and constraints

### 3.1 Functional requirements

| ID | Requirement | Measurable acceptance |
|---|---|---|
| F01 | A reusable import package with stable public API, typed parameters, documented return values and error types | Normal, boundary and invalid input contract tests pass |
| F02 | A CLI that delegates to domain logic and returns meaningful exit codes | Installed console script and `python -m` produce documented streams and statuses |
| F03 | Standardized metadata including project name, version, readme, Python range, runtime dependencies and license information | Source and built metadata semantically agree |
| F04 | Explicit build-system requirements, approved backend and `src/` layout | Clean source build creates one wheel and one sdist in an empty output directory |
| F05 | Artifact inspection and inventory | Filename tags, `WHEEL`, `METADATA`, `RECORD`, sdist `PKG-INFO`, entry points and intended payload checked; unexpected files reviewed |
| F06 | Integrity manifest for exact artifacts and source identity | SHA-256 digests recorded before installation and rechecked before promotion |
| F07 | Clean installation into an environment separate from the build and checkout | pip report plus package metadata and import origin confirm installation |
| F08 | Dependency and compatibility verification | `pip check`, declared/resolved/installed reconciliation and actual target evidence |
| F09 | Smoke and representative functional tests against installed wheel | Independent expected values, documented commands, actual exit statuses and logs |
| F10 | Controlled negative release candidate | At least one genuine artifact or contract defect is rejected; tests not weakened |
| F11 | Local approval and recovery | Missing approval and modified artifact denied; retained original bytes recover in another environment |
| F12 | Release checklist, license notices, supply-chain and inventory record | Findings have owners, decisions, evidence and limitations; unresolved rights/security issue holds release |

### 3.2 Non-functional requirements

| ID | Constraint | Verification |
|---|---|---|
| N01 | Keep computational logic independent of CLI and packaging | Domain module imports neither CLI nor build tools |
| N02 | Keep source and artifact verification reproducible | Record source revision, exact tool versions, commands and manifest; distinguish recipe from byte reproducibility |
| N03 | Least privilege; synthetic inputs; no network or public upload in the core | Review subprocesses and sources; no external destination or credentials |
| N04 | No system-managed Python changes or destructive repository operations | Disposable isolated build and consumer environments; preserve earlier approved artifacts |
| N05 | Bounded resource use and understandable code | Small archive and test limits; timeouts, explicit errors, no unnecessary framework |
| N06 | Evidence honesty and independent learning | Missing checks marked Not run/Blocked; actual results separate from predictions; no AI during independent defence |

### 3.3 Non-goals and assumptions

The core project covers one tested interpreter/platform combination and pure-Python code. Do not claim support for every Python 3.13 patch version, Windows, macOS, musl, native extension, CUDA, or ARM from a Linux test. No production repository, package publishing, trusted publisher registration, remote CI, signing, attestation, model serving, or enterprise release orchestration is required. Source distribution reconstruction is part of the core; independent positive isolated builds are conditional on provisioned build dependencies. A full security assessment and legal opinion are not part of this project, but uncertainty about rights or material risks must remain visible. A local rehearsal can pass its narrow evidence gate while an external release is still on HOLD.

## 4. Architecture, structure and engineering decisions

### 4.1 Component graph

```text
reviewed source revision + source manifest
      |  pyproject.toml, license, changelog, public contract
      v
build frontend (uv)  ---- PEP 517 ----> backend (setuptools)
      |  approved build interpreter/dependencies
      v
sdist ---- build from sdist ----> wheel
      |                            |
      +----> inventory/metadata <--+
                       |
                SHA-256 manifest
                       |
               clean consumer venv
                       |
         import origin + CLI + dependency + tests
                       |
             local release decision
                       |
       HOLD or copy exact verified bytes to local destination
```

The CLI imports the public computational module; the computational module does not import the CLI. The build frontend is a development/release tool, not a runtime dependency. Tests outside the source checkout act as a consumer. `RECORD` binds file paths to hashes inside a particular wheel but is not an independent trust anchor. The manifest records external digests and evidence; its origin and protection matter. In a real release an authorized reviewer approves a specific manifest and artifact destination separately from build execution. The reference driver simulates this decision; it is not access control or a signature.

### 4.2 Proposed workspace (not a curriculum-tree change)

```text
<approved-disposable-workspace>/
├── source/                         # review this source before build
│   ├── pyproject.toml
│   ├── README.md
│   ├── CHANGELOG.md
│   ├── LICENSE                      # only if rights are established
│   ├── MANIFEST.in                   # if needed for sdist documentation
│   ├── src/<your_import_package>/
│   │   ├── __init__.py
│   │   ├── core.py
│   │   └── cli.py
│   └── tests/                       # source-level tests in Track B
├── dist/                            # outside source; good wheel and sdist
├── outside/                         # consumer tests and hash-pinned requirements
├── consumer/                        # clean install
├── bad-source/ and bad-dist/         # deliberately broken disposable candidate
├── bad-consumer/                    # diagnostic install only, no promotion
├── modified/                        # copy of artifact only, for hash rejection
├── local-verified/                  # preserved exact approved bytes
├── recovered/                       # another clean install
└── evidence files                   # manifests, reports, logs, checklists, ADR
```

Keep virtual environments, caches, artifact output and private evidence out of Git and public distribution. This workspace is not a new required project directory under the original curriculum. The Track A driver writes only under a newly allocated temporary directory and never modifies previous runs.

### 4.3 Architecture decision record (provisional worked example)

**Context:** one small reusable pure-Python utility needs a documented CLI and local consumer verification. **Drivers:** ease of review, evidence traceability, minimum tools, safety, no unnecessary dependencies. **Alternatives:** copy source files (simple but no distribution metadata); editable install (good developer loop, wrong release oracle); install a normal wheel (real consumer path); introduce a full plugin host or monorepo (unnecessary for one package). **Decision:** use a single regular `src/` package, narrow API, `argparse` adapter, standardized static metadata, setuptools backend, uv frontend and external manifest. The example also advertises one known task entry point so metadata and trusted target resolution can be checked without designing a host. **Consequences:** build and consumer environments must be provisioned separately; build tool pin is recorded but does not prove reproducibility; pure functions permit direct tests; no arbitrary plugin code is loaded. **Validation:** clean installation from the wheel, independent CLI and public API tests, one missing launcher rejection and manifest mutation rejection. **Reconsider:** native code, independently released packages, optional dependency profiles or different supported interpreter policy create requirements not present here. Use the approved ADR template when it becomes available; this is not a claim to reproduce it exactly.

A plain function is sufficient for doubling a number. A Strategy class, Singleton, DI container, service layer, registry framework or Factory is unjustified. An entry point is useful as metadata in the reference, but discovering arbitrary extensions is not required for the project. In Track B decide whether a custom group is relevant, and explain why; console script verification is mandatory for a CLI package.

## 5. Public contract and version policy

### 5.1 Track A reference fixture

Distribution name `c04-local-wheel-demo`; import name `c04_localwheel`; console command `c04-local-wheel`; version `0.1.0`. The teaching range `>=3.13,<3.14` restricts interpreter eligibility. It is a local policy, not a general recommendation to add an upper bound to every library. The expected wheel has `py3-none-any` tags; metadata still limits eligible Python versions. An sdist is not preinstalled and must be built with suitable build requirements.

| Interface | Contract |
|---|---|
| `c04_localwheel.double(n: int) -> int` | Exact `int`, nonnegative; reject `bool` explicitly; returns twice the value without external side effects |
| `c04_localwheel.TaskError` | Public `ValueError` subclass for rejected input |
| `c04-local-wheel N` | Parse integer argument, print result and newline to stdout, return status 0; parse or domain failure gives argparse diagnostic to stderr and status 2 |
| `python -m c04_localwheel.cli N` | Same observable CLI contract after installation |
| group `c04_localwheel.tasks`, name `double` | Target `c04_localwheel.core:double`; only the exact known distribution entry may be loaded |

| Input | Expected output or error |
|---|---|
| `double(7)` | `14` |
| `double(0)` | `0` |
| `double(10**20)` | `2 * 10**20` (no fixed machine-word overflow assumption) |
| `double(-1)`, `double(True)`, `double(1.5)`, `double('7')`, `double(None)` | `TaskError` |
| CLI `7` / `0` | `14\n` / `0\n`; status 0; empty stderr |
| CLI `-1` / `abc` | No success stdout; error on stderr; status 2 |
| import of CLI module | No output and no argument parsing |

For very large integers, multiplication and integer storage are not constant in bit length. Treat the fixed small example inputs as bounded; no arbitrary untrusted huge numeric workload is required. Do not claim application performance from smoke tests.

### 5.2 Track B independent project contract

Prefer reusing your Module 08 package with its existing documented input/output contract. Preserve public names and previous test expectations; add tests for any new requirements before changing behavior. If no approved prior project exists, implement a **feature-count validation utility** as the fallback, not the doubling reference. Choose a synthetic, local-only distribution/import name distinct from all previously installed packages, using a regular `src/` layout. Define `class InputError(ValueError)` and `validate_count(count: int, *, minimum: int, maximum: int) -> int` with exact integers only (reject bool); require `0 <= minimum <= maximum`, require the count to be within the inclusive range, return the unchanged count when valid, raise `InputError` otherwise. CLI accepts positional count and explicit `--minimum` and `--maximum`; on success prints `VALID <count>` followed by newline and exits 0, otherwise writes a helpful error to stderr, no success stdout, and exits 2. No I/O in the domain function. Do not receive or log real data. Example count `3`, minimum `1`, maximum `3` → `VALID 3`; count `0`, range `[1,3]` → error; range `[0,0]`, count `0` → `VALID 0`; inverted range → error. Do not copy a solution from AI. Build, inspect and test your own artifact independently.

Select a PEP 440-compatible version, document the meaning of your release policy (e.g. SemVer for a defined public API), and add an accurate changelog entry. A syntax-valid version does not prove compatibility; a Git tag points to source, not wheel bytes. Do not retag or overwrite an approved release to hide defects. In a real release, use a new version for a correction. Track A's two same-version variants are intentionally different local fixtures in separate directories, never two releases of the same version.

## 6. Tools, environment, safety and preparation

| Component | Purpose | Baseline / decision |
|---|---|---|
| CPython and `venv` | Build interpreter and fresh consumer | 3.13, pre-provisioned and approved |
| uv | PEP 517 build frontend | 0.10.0 reference; verify installed help if different |
| setuptools | Build backend | 82.0.1 reference pin; already installed in build interpreter |
| pip | Installer, hash checks, report and dependency consistency | Version from consumer venv; record separately |
| packaging | Parse versions and tags in release verifier | 25.0 reference; build/check tool only |
| unittest, hashlib, zipfile, tarfile, importlib.metadata | Tests, digests and metadata | Standard library |
| Git | Reviewed source revision and diff | Local repository only; no remote operations |
| Ruff, mypy | Source quality and types | Approved tools from Module 08; conditional if unavailable |
| Twine, SBOM generator/validator, advisory scanner | Optional additional validation | Approved tools only; no automatic installation or network queries |

The primary path deliberately uses an offline non-isolated build with known preinstalled backend. A standard isolated build may fetch build requirements; it is not authorized by default here. `venv` isolates installed dependencies, not arbitrary filesystem/network access. Run on a least-privilege reviewed sandbox with no secrets or sensitive mounted data. The driver uses no publishing credentials, shell interpolation, cloud services or user data. Review local interpreter executable, `uv` path, tool origin, source, license, and subprocess arguments before proceeding. Prevent network at OS/sandbox level if feasible; command flags restrict package tooling but are not a security boundary against malicious build code. Never run on untrusted source or privileged host. If the approved tools are missing, stop; ask for an authorized local wheelhouse or do conceptual tracing and record the practical step blocked. Do not disable certificate checks, add unreviewed indexes, or install unknown packages to make the demo pass.

Run these non-mutating checks in the selected build environment (commands use `python` to mean its exact interpreter, not whichever executable happens to be on PATH):

```bash
python --version
python -m pip --version
python -m pip show setuptools packaging
uv --version
uv build --help
git --version
```

Check the interpreter path with `python -c "import sys; print(sys.executable)"`. On Windows use the intended Python executable or `py -3.13` for an already installed interpreter; POSIX and Windows activation syntax differ. The driver constructs consumer paths itself (`bin/python` versus `Scripts/python.exe`). Windows launcher selection is implemented but must be tested before any Windows support claim. Never use `sudo pip` or modify the system Python. Do not execute auto-install scripts from unknown repositories.

Budget approximately 300 MB free disk for three venvs, build intermediates, evidence and cache; use a small workspace (reference artifacts limited to 5 MB each, max 100 archive members and 5 MB expanded content). These are fixture-specific bounds, not an archive defense for arbitrary hostile data. Command timeouts are 90 seconds (test subprocesses 15 seconds); process output is captured from known local tools. Stop if actual CPU, memory, disk or runtime exceeds your approved budget (suggest 10 minutes for reference run), if the process prompts for network credentials, or if you observe unexpected filesystem or network behavior. Timeout alone is not a complete containment mechanism for descendant processes. Use a sandbox supervisor/resource limits for unfamiliar sources. Keep generated evidence private. Cleanup by inspecting the printed exact temporary root and deleting only its disposable contents after retaining needed evidence; do not recursively delete a guessed path, your project or an approved artifact.

## 7. Track A — Guided reference rehearsal

Read the whole code before executing. Predict which checks should fail when console-script metadata is absent. Predict what happens when the bytes change but the filename does not. Identify the independently specified expected values in `TEST`. Check that no test runs from the source checkout and that the negative candidate uses the same suite. The code below is a complete local driver and embeds all temporary project contents. Save it as `rehearse.py` in an authorized scratch location, outside any curriculum folder. The fixture includes a synthetic MIT notice solely for its generated source; it does not authorize licensing somebody else's project. In Track B you must establish rights for your actual code and its dependencies. The driver uses `RuntimeError` for release-verification failures so these checks are not removed by Python optimization; it also requires normal non-optimized execution. `unittest` supplies explicit assertions. It is not an all-purpose archive validator, production approval service, or standards-conformance tool.

```python
"""Local reference rehearsal for Module 22; run only in a reviewed sandbox."""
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

NAME = 'c04-local-wheel-demo'
PKG = 'c04_localwheel'
VER = '0.1.0'
RANGE = '>=3.13,<3.14'
LIMIT = 5_000_000
TOML = '''[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-local-wheel-demo"
version = "0.1.0"
description = "Synthetic local-only training package"
readme = "README.md"
requires-python = ">=3.13,<3.14"
license = "MIT"
license-files = ["LICENSE"]
dependencies = []

[project.scripts]
c04-local-wheel = "c04_localwheel.cli:main"

[project.entry-points."c04_localwheel.tasks"]
double = "c04_localwheel.core:double"

[tool.setuptools.packages.find]
where = ["src"]
namespaces = false
'''
CORE = '''"""Small deterministic public contract."""
class TaskError(ValueError):
    """Invalid input to double."""


def double(n: int) -> int:
    """Double a nonnegative integer (not bool)."""
    if type(n) is not int or n < 0:
        raise TaskError("expected a nonnegative integer")
    return n * 2
'''
CLI = '''"""Command adapter; no import-time work."""
import argparse
from .core import double, TaskError


def main() -> int:
    parser = argparse.ArgumentParser(description="Double a nonnegative integer")
    parser.add_argument("n", type=int)
    args = parser.parse_args()
    try:
        result = double(args.n)
    except TaskError as exc:
        parser.error(str(exc))
    print(result)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
'''
LICENSE = '''MIT License

Copyright (c) 2026 Synthetic teaching example contributors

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
'''
TEST = '''import importlib.metadata as md
import pathlib
import subprocess
import sys
import sysconfig
import unittest
import c04_localwheel as pkg

class InstalledContract(unittest.TestCase):
    def test_values(self):
        self.assertEqual(pkg.double(7), 14)
        self.assertEqual(pkg.double(0), 0)
        self.assertEqual(pkg.double(10**20), 2 * 10**20)

    def test_invalid(self):
        for value in (-1, True, 1.5, "7", None):
            with self.subTest(value=value), self.assertRaises(pkg.TaskError):
                pkg.double(value)

    def test_identity(self):
        dist = md.distribution("c04-local-wheel-demo")
        self.assertEqual(dist.version, "0.1.0")
        self.assertTrue(pathlib.Path(pkg.__file__).resolve().is_relative_to(
            pathlib.Path(sysconfig.get_path("purelib")).resolve()))
        self.assertNotEqual(sys.prefix, sys.base_prefix)
        self.assertEqual(dist.metadata.get_all("Requires-Dist") or [], [])

    def test_entry_point(self):
        dist = md.distribution("c04-local-wheel-demo")
        entries = list(dist.entry_points.select(group="c04_localwheel.tasks", name="double"))
        self.assertEqual(len(entries), 1)
        self.assertEqual(entries[0].value, "c04_localwheel.core:double")
        self.assertIs(entries[0].load(), pkg.double)

    def test_import_silent(self):
        result = subprocess.run([sys.executable, "-I", "-c", "import c04_localwheel.cli"],
                                capture_output=True, text=True, timeout=15)
        self.assertEqual((result.returncode, result.stdout, result.stderr), (0, "", ""))

    def test_cli(self):
        scripts = pathlib.Path(sysconfig.get_path("scripts"))
        launcher = scripts / ("c04-local-wheel.exe" if sys.platform == "win32" else "c04-local-wheel")
        self.assertTrue(launcher.is_file(), "console launcher missing")
        for command in ([str(launcher)], [sys.executable, "-I", "-m", "c04_localwheel.cli"]):
            for arg, status, stdout in [("7", 0, "14\\n"), ("0", 0, "0\\n"), ("-1", 2, ""), ("abc", 2, "")]:
                result = subprocess.run([*command, arg], text=True, capture_output=True, timeout=15)
                self.assertEqual((result.returncode, result.stdout), (status, stdout))
                if status:
                    self.assertIn("error:", result.stderr)
                else:
                    self.assertEqual(result.stderr, "")

if __name__ == "__main__":
    unittest.main(verbosity=2)
'''


def require(condition, message):
    if not condition:
        raise RuntimeError(message)


def sha(path):
    require(path.stat().st_size <= LIMIT, 'artifact too large for fixture')
    return hashlib.sha256(path.read_bytes()).hexdigest()


def save(path, data):
    path.write_text(json.dumps(data, indent=2, sort_keys=True) + '\n', encoding='utf-8')


def run(args, cwd, *, expected=0):
    # Strip package-manager, Python, and credential-related ambient settings.
    keys = ('PATH', 'HOME', 'USERPROFILE', 'SYSTEMROOT', 'WINDIR', 'TEMP', 'TMP', 'TMPDIR', 'LANG', 'LC_ALL')
    env = {k: os.environ[k] for k in keys if k in os.environ}
    env.update(PIP_CONFIG_FILE=os.devnull, PIP_DISABLE_PIP_VERSION_CHECK='1',
               PYTHONNOUSERSITE='1', UV_CACHE_DIR=str(root / 'uv-cache'))
    print('$', repr([str(a) for a in args]), 'cwd=', cwd, flush=True)
    p = subprocess.run([str(a) for a in args], cwd=cwd, env=env,
                       text=True, stdout=subprocess.PIPE, stderr=subprocess.STDOUT, timeout=90)
    print(p.stdout, end='')
    print('exit:', p.returncode, flush=True)
    require((p.returncode == expected) if expected is not None else p.returncode != 0,
            'unexpected command exit')
    return p.stdout


def fixture(source, *, bad=False):
    package = source / 'src' / PKG
    package.mkdir(parents=True)
    config = TOML.replace('[project.scripts]\nc04-local-wheel = "c04_localwheel.cli:main"\n', '') if bad else TOML
    files = {'pyproject.toml': config, 'README.md': '# Local wheel demo\n\nRun c04-local-wheel 7; expect 14. Local training only.\n',
             'CHANGELOG.md': '# Changelog\n\n## 0.1.0\n- Initial nonnegative integer doubling API.\n',
             'LICENSE': LICENSE, 'MANIFEST.in': 'include CHANGELOG.md\n',
             f'src/{PKG}/__init__.py': '"""Public API."""\nfrom .core import TaskError, double\n\n__all__ = ["TaskError", "double"]\n',
             f'src/{PKG}/core.py': CORE, f'src/{PKG}/cli.py': CLI}
    for name, text in files.items():
        (source / name).write_text(text, encoding='utf-8')
        if name.endswith('.py'):
            compile(text, name, 'exec')
    tomllib.loads(config)
    return {name: sha(source / name) for name in sorted(files)}


def build(source, dest):
    dest.mkdir()
    run([uv, '--offline', '--no-config', '--no-python-downloads', 'build', '--no-index',
         '--no-build-isolation', '--no-sources', '--no-create-gitignore', '--python', sys.executable,
         '--out-dir', dest], source)
    wheels, sdists = list(dest.glob('*.whl')), list(dest.glob('*.tar.gz'))
    require(len(wheels) == len(sdists) == 1 and len(list(dest.iterdir())) == 2, 'unexpected artifacts')
    return wheels[0], sdists[0]


def metadata(data):
    m = BytesParser(policy=default).parsebytes(data)
    require(canonicalize_name(m['Name']) == NAME and Version(m['Version']) == Version(VER), 'identity mismatch')
    require(SpecifierSet(m['Requires-Python']) == SpecifierSet(RANGE), 'Python range mismatch')
    require(SpecifierSet(RANGE).contains(platform.python_version()), 'interpreter unsupported')
    require(not m.get_all('Requires-Dist'), 'unexpected runtime dependency')
    require(m['License-Expression'] == 'MIT' and m.get_all('License-File') == ['LICENSE'], 'license metadata mismatch')
    return dict(name=m['Name'], version=m['Version'], requires_python=m['Requires-Python'], license=m['License-Expression'])


def safe_names(names):
    require(len(names) == len(set(names)) <= 100, 'duplicate or excessive members')
    for name in names:
        p = PurePosixPath(name)
        require(not p.is_absolute() and '..' not in p.parts and '\\' not in name and ':' not in name, 'unsafe archive name')


def inspect(wheel, sdist, source_hashes, *, expect_cli=True):
    name, vers, _, tags = parse_wheel_filename(wheel.name)
    require(name == NAME and vers == Version(VER), 'wheel filename identity')
    require(bool(tags.intersection(sys_tags())), 'incompatible wheel tags')
    with zipfile.ZipFile(wheel) as z:
        names = z.namelist()
        safe_names(names)
        require(sum(x.file_size for x in z.infolist()) <= LIMIT, 'expanded wheel too large')
        prefix = next(n.removesuffix('METADATA') for n in names if n.endswith('.dist-info/METADATA'))
        meta = metadata(z.read(prefix + 'METADATA'))
        w = BytesParser(policy=default).parsebytes(z.read(prefix + 'WHEEL'))
        require(w['Root-Is-Purelib'] == 'true' and set(w.get_all('Tag')) == {str(t) for t in tags}, 'wheel tag metadata')
        entries = configparser.ConfigParser(interpolation=None)
        entries.read_string(z.read(prefix + 'entry_points.txt').decode())
        require(entries['c04_localwheel.tasks']['double'] == 'c04_localwheel.core:double', 'task metadata mismatch')
        actual_cli = entries.get('console_scripts', 'c04-local-wheel', fallback=None)
        require(actual_cli == ('c04_localwheel.cli:main' if expect_cli else None), 'console metadata mismatch')
        required = {f'{PKG}/{x}' for x in ('__init__.py', 'core.py', 'cli.py')} | {prefix + x for x in ('METADATA', 'WHEEL', 'RECORD', 'entry_points.txt', 'top_level.txt', 'licenses/LICENSE')}
        require(set(names) == required, 'unexpected or missing payload')
        require(z.read(prefix + 'licenses/LICENSE') == LICENSE.encode(), 'license notice bytes mismatch')
        rows = list(csv.reader(io.StringIO(z.read(prefix + 'RECORD').decode())))
        require(len(rows) == len(names) and {r[0] for r in rows} == set(names), 'RECORD inventory')
        for path, digest, size in rows:
            if path == prefix + 'RECORD':
                require((digest, size) == ('', ''), 'RECORD self-reference')
                continue
            data = z.read(path)
            expected = 'sha256=' + base64.urlsafe_b64encode(hashlib.sha256(data).digest()).decode().rstrip('=')
            require(digest == expected and int(size) == len(data), 'RECORD digest/size mismatch')
    with tarfile.open(sdist, 'r:gz') as t:
        members = t.getmembers()
        safe_names([x.name for x in members])
        require(all(x.isfile() or x.isdir() for x in members), 'unexpected tar member type')
        require(sum(x.size for x in members) <= LIMIT, 'expanded sdist too large')
        files = {x.name for x in members if x.isfile()}
        rootname = sdist.name.removesuffix('.tar.gz')
        require(all(n.startswith(rootname + '/') for n in files), 'unexpected sdist root')
        require({rootname + '/' + x for x in ('PKG-INFO', 'pyproject.toml', 'README.md', 'CHANGELOG.md', 'LICENSE', f'src/{PKG}/core.py')} <= files, 'sdist missing required file')
        require(metadata(t.extractfile(rootname + '/PKG-INFO').read()) == meta, 'sdist metadata mismatch')
        require(t.extractfile(rootname + '/LICENSE').read() == LICENSE.encode(), 'sdist license mismatch')
        for name, digest in source_hashes.items():
            require(hashlib.sha256(t.extractfile(rootname + '/' + name).read()).hexdigest() == digest, 'sdist source mismatch: ' + name)
        # Compare the installed payload candidate with its reviewed source.
        with zipfile.ZipFile(wheel) as z:
            for name in (f'{PKG}/__init__.py', f'{PKG}/core.py', f'{PKG}/cli.py'):
                require(hashlib.sha256(z.read(name)).hexdigest() == source_hashes['src/' + name], 'wheel source mismatch: ' + name)
    return {'metadata': meta, 'tags': sorted(map(str, tags)), 'wheel_files': sorted(names), 'sdist_files': sorted(files), 'console_target': actual_cli}


def install(wheel, label, digest, *, defective=False):
    env = root / label
    run([sys.executable, '-I', '-m', 'venv', env], outside)
    py = env / ('Scripts/python.exe' if sys.platform == 'win32' else 'bin/python')
    requirements = outside / (label + '.txt')
    requirements.write_text(f'{NAME} @ {wheel.resolve().as_uri()} --hash=sha256:{digest}\n', encoding='utf-8')
    run([py, '-I', '-m', 'pip', '--version'], outside)
    report = root / (label + '-install.json')
    run([py, '-I', '-m', 'pip', '--isolated', 'install', '--no-index', '--no-cache-dir', '--only-binary=:all:',
         '--require-hashes', '--report', report, '-r', requirements], outside)
    data = json.loads(report.read_text())
    require(len(data['install']) == 1 and data['install'][0]['download_info']['archive_info']['hashes']['sha256'] == digest, 'installation report mismatch')
    run([py, '-I', '-m', 'pip', '--isolated', 'check'], outside)
    origin = run([py, '-I', '-c', 'import c04_localwheel as p, sys; print(sys.executable); print(p.__file__)'], outside)
    (root / (label + '-origin.txt')).write_text(origin, encoding='utf-8')
    inventory = run([py, '-I', '-c', 'import importlib.metadata as m, json; print(json.dumps(sorted((d.metadata["Name"],d.version) for d in m.distributions())))'], outside)
    installed = {canonicalize_name(n): v for n, v in json.loads(inventory)}
    require(set(installed) == {NAME, 'pip'} and installed[NAME] == VER, 'unexpected installed inventory')
    save(root / (label + '-inventory.json'), {'runtime_components': {NAME: installed[NAME]}, 'environment_tools': {'pip': installed['pip']}, 'runtime_edges': [], 'wheel_sha256': digest})
    output = run([py, '-I', outside / 'test_installed.py'], outside, expected=1 if defective else 0)
    if defective:
        require('console launcher missing' in output and 'failures=1' in output and 'Ran 6 tests' in output, 'wrong negative diagnostic')
    return py


def authorize(approval, manifest_path, artifact_dir):
    require(approval is not None, 'missing simulated approval')
    require(approval['destination'] == 'local-verified', 'destination not authorized')
    require(approval['manifest_sha256'] == sha(manifest_path), 'approval digest mismatch')
    manifest = json.loads(manifest_path.read_text())
    for name, digest in manifest['artifacts'].items():
        require(sha(artifact_dir / name) == digest, 'artifact digest mismatch')


def expect_hold(approval, artifact_dir, message):
    try:
        authorize(approval, root / 'manifest.json', artifact_dir)
    except RuntimeError as exc:
        require(str(exc) == message, 'wrong authorization diagnostic')
        print('EXPECTED HOLD:', exc)
    else:
        raise RuntimeError('approval should have failed')


if __name__ == '__main__':
    require(sys.flags.optimize == 0, 'run without optimization')
    require(sys.version_info[:2] == (3, 13), 'teaching interpreter must be Python 3.13')
    require(version('setuptools') == '82.0.1', 'approved pinned backend not present')
    uv = shutil.which('uv')
    require(uv is not None, 'approved uv missing')
    root = Path(tempfile.mkdtemp(prefix='c04-wheel-project-')).resolve()
    print('EVIDENCE ROOT:', root, flush=True)
    outside = root / 'outside'
    outside.mkdir()
    (outside / 'test_installed.py').write_text(TEST, encoding='utf-8')
    compile(TEST, 'test_installed.py', 'exec')
    tools = {'python': sys.version, 'platform': platform.platform(), 'machine': platform.machine(),
             'setuptools': version('setuptools'), 'packaging': version('packaging'), 'uv': run([uv, '--version'], outside).strip()}
    save(root / 'environment.json', tools)
    source = root / 'source'
    source_hashes = fixture(source)
    # This import uses an explicit development path; not installed-artifact evidence.
    run([sys.executable, '-I', '-c', 'import sys; sys.path.insert(0, "src"); import c04_localwheel; print(c04_localwheel.__file__); print(c04_localwheel.double(7))'], source)
    wheel, sdist = build(source, root / 'dist')
    details = inspect(wheel, sdist, source_hashes)
    manifest = {'source_files': source_hashes, 'tools': tools, 'artifacts': {p.name: sha(p) for p in (wheel, sdist)},
                'test_sha256': sha(outside / 'test_installed.py'), 'inspection': details}
    save(root / 'manifest.json', manifest)
    digest = manifest['artifacts'][wheel.name]
    install(wheel, 'consumer', digest)
    badsource = root / 'bad-source'
    bad_hashes = fixture(badsource, bad=True)
    badwheel, badsdist = build(badsource, root / 'bad-dist')
    try:
        inspect(badwheel, badsdist, bad_hashes)
    except RuntimeError as exc:
        require(str(exc) == 'console metadata mismatch', 'wrong inspection failure')
        print('EXPECTED HOLD:', exc)
    else:
        raise RuntimeError('broken wheel passed gate')
    inspect(badwheel, badsdist, bad_hashes, expect_cli=False)  # diagnostic only; not approval
    install(badwheel, 'bad-consumer', sha(badwheel), defective=True)
    modified = root / 'modified'
    modified.mkdir()
    changed = modified / wheel.name
    changed.write_bytes(wheel.read_bytes() + b'fixture mutation')
    shutil.copyfile(sdist, modified / sdist.name)
    require(sha(changed) != digest, 'mutation not detected')
    # This approval is generated by the fixture, not a real human identity.
    approval = {'destination': 'local-verified', 'manifest_sha256': sha(root / 'manifest.json')}
    expect_hold(None, wheel.parent, 'missing simulated approval')
    expect_hold(dict(approval, destination='external'), wheel.parent, 'destination not authorized')
    expect_hold(dict(approval, manifest_sha256='0' * 64), wheel.parent, 'approval digest mismatch')
    expect_hold(approval, modified, 'artifact digest mismatch')
    authorize(approval, root / 'manifest.json', wheel.parent)
    save(root / 'simulated-approval.json', approval)
    # Use a separate local promotion copy, with exact original bytes.
    promoted = root / 'local-verified'
    promoted.mkdir()
    for artifact in (wheel, sdist):
        copy = promoted / artifact.name
        shutil.copyfile(artifact, copy)
        require(sha(copy) == manifest['artifacts'][artifact.name], 'promotion digest mismatch')
    authorize(approval, root / 'manifest.json', promoted)
    install(promoted / wheel.name, 'recovered', digest)
    require(sha(outside / 'test_installed.py') == manifest['test_sha256'], 'protected test changed')
    save(root / 'decision.json', {'decision': 'LOCAL_FIXTURE_PASS', 'external_release': 'HOLD',
        'manifest_sha256': sha(root / 'manifest.json'), 'vulnerability_scan': 'NOT_RUN',
        'official_sbom': 'NOT_RUN', 'legal_clearance': 'NOT_EVALUATED', 'isolated_build': 'NOT_RUN'})
    print('LOCAL_FIXTURE_PASS; external release HOLD; retained evidence:', root)
```

Run from the reviewed build environment (the path is your saved script):

```bash
python rehearse.py
```

Capture the actual terminal output privately in a file if desired, using a new filename; check process exit status immediately (`echo $?` in POSIX shells, `$LASTEXITCODE` in PowerShell). A nonzero exit stops acceptance. The reference prints its absolute evidence root and retains the files; this is intentional. You should inspect the result rather than simply copying its last line. Do not rerun on or edit an earlier evidence directory to conceal failures.

## 8. Guided workflow trace and checkpoints

The reference driver executes these phases in order. They are not separate commands that need copying in addition to the driver. Pause at each checkpoint in your study; trace the corresponding functions, compare your prediction with the actual log, then annotate the evidence.

### A — Review source, create artifacts

`fixture()` writes a regular package and parses TOML, records source file hashes and compiles source strings. The prebuild source manifest identifies synthetic files, not a Git commit or signed provenance. The example compares a deliberate development-path import (`sys.path.insert(0, "src")` only in a separate demonstration process) with clean installed execution. It is not a recommendation to patch `sys.path` in application or test code. It shows why a source directory can make a program appear usable before packaging is proven.

The selected `uv build` invocation builds an sdist and then the wheel from that sdist, using the preinstalled backend. `--offline`, `--no-index`, `--no-config`, `--no-python-downloads`, `--no-sources` and `--no-build-isolation` constrain the tool behavior as discussed in Module 22. `--python` selects the recorded interpreter; `--out-dir` separates artifacts from source; `--no-create-gitignore` avoids an extra generated output file. The log should distinguish source and wheel build. Do not equate `--no-build-isolation` with using a clean isolated build environment. This demonstration assumes an approved existing toolchain; independent learner builds should use a dedicated reviewed build environment. Check that there is one wheel and one sdist, not stale artifacts from previous versions.

**Evidence:** source hashes, TOML, environment record, complete command/exit log, artifact names and file sizes. Compare `[build-system]` with `[project]`. Build-time setuptools does not appear as a runtime dependency. The project has no third-party runtime dependencies; this does not mean Python, pip, build tools, or the OS have no dependencies of their own. A nonempty runtime dependency closure requires its own approved source and resolved manifest, not simply changing `dependencies` to `[]` to obtain success.

### B — Inspect before installation

`inspect()` reads ZIP and TAR members rather than extracting unknown archives. It applies an exact wheel payload allowlist for the selected setuptools fixture, parses filename and target tags, checks `Root-Is-Purelib`, metadata, Python eligibility, entry points and license bytes. It compares `Requires-Python` semantically because ordering of equivalent specifiers may vary. `RECORD` lists internal file hashes and sizes; the record itself has no self-hash. The sdist must include its `PKG-INFO`, `pyproject.toml`, documentation, license and relevant source. The verifier compares the original synthetic source-file digests with the archived sdist inputs and the three wheel Python modules. This check is intentionally scoped to the known fixture, not all archive security concerns or every possible wheel feature. For Track B inspect every shipped file; the reference's backend-specific `top_level.txt` should not be required of other backends.

**Evidence:** `manifest.json` with artifact SHA-256, source hashes, metadata, wheel and sdist inventory, tag information and protected test digest. Examine the sdist build log. If either archive contains a secret, unrelated test data, missing resource, unexpected native library, unsafe path or incorrect license, HOLD. Do not use an untrusted archive to diagnose by extraction or executing its contents.

### C — Install and exercise the consumer contract

`install()` creates an empty venv outside the source, writes a direct local file requirement and its digest, installs with pip `--require-hashes --no-index --only-binary=:all:` and records the install report. The installer may create a command wrapper; it is not the source `cli.py` file. Verify package metadata and the module location under the consumer's `purelib`. `-I` ignores Python-specific environment influences and unsafe path injection for these subprocesses; it is not a sandbox. Tests explicitly use the consumer interpreter and installed launcher path, not PATH selection from an activated environment. For a CLI package, both module execution and generated command execution are meaningful checks. The distribution-scoped entry-point list contains only the known expected target; loading it executes code, so do not load unfamiliar or duplicate candidates in Track B.

**Expected behavior:** six `unittest` methods pass, including several subtests/CLI invocations. A count of six methods is not the number of all individual assertions. `pip check` should report no broken requirements. It checks installed dependency consistency, not the API, package integrity, licenses or vulnerability status. The pip install report shows selected archive and digest; it is not a reusable lockfile. The driver retains explicit interpreter/import-origin output and a scoped installed inventory, requiring exactly the fixture distribution and the consumer pip tool. This simple inventory is not a standards-conformant SBOM. A smoke test is a small installed command/import check; the suite adds negative and representative functional checks. The installation report and import test should identify the local wheel environment, not the build interpreter or original source path.

### D — Reject, recover and record decision

The driver creates a second local source copy with the console-script table removed. The bad artifact can still build, install, import and pass dependency consistency. The expected metadata gate rejects it; only for a controlled diagnostic does the driver inspect/install this locally generated known-defective fixture and show that the exact same protected test suite fails on the missing launcher. In a real release do not install a rejected unknown package. A deliberately failing negative test is evidence of defect detection, not a successful defective release.

A byte-modified copy is created in a separate directory. `authorize()` checks a synthetic approval's destination, manifest digest and both artifact digests. Missing approval, external destination, incorrect manifest digest and modified bytes must all produce HOLD. The driver does not install the modified bytes. It copies only original verified wheel/sdist bytes to `local-verified`, rechecks SHA-256 and installs the recovered wheel in a separate venv. It verifies the original test digest is unchanged. The approval object is generated by the script and proves no real reviewer identity or access control. It cannot defend against an attacker controlling both the manifest and approval. In your independent project, document who/what authorized the local decision, and distinguish self-review from peer review. A production release system would need stronger immutable storage, authorization, race-resistant promotion and provenance controls.

**Expected outputs:** `EXPECTED HOLD: console metadata mismatch`, one test failure mentioning `console launcher missing`, four simulated authorization/digest rejection lines, and a final `LOCAL_FIXTURE_PASS; external release HOLD` if the recovery works. These strings are expected outcomes, not evidence of your own execution. Retain the exact original manifest, decision, installed reports, origin and inventory files, artifacts and test source. Check the decision's conditional security fields explicitly: no real vulnerability scan, official SBOM, legal determination or isolated build was conducted by the driver. The HOLD for external release remains appropriate even after local fixture success.

## 9. Track B — Independent engineering implementation plan

You own the decisions and code in this track. Complete the checkpoints below sequentially; do not rely on the reference driver as your submitted solution. Use your Module 08 package or the fallback contract from §5.2, and preserve old tests. Keep the implementation small and create only necessary files in an approved practice workspace. Record a decision for each checkpoint before coding and an evidence result afterward.

### B1. Requirements and source baseline (intermediate)

**Input:** prior reviewed project or fallback contract; existing README; current source and dependencies. **Output:** documented API/CLI contract, version and compatibility target, independent test plan, source identity and ADR. **Tasks:** identify all public interfaces and non-goals. Determine if package resources and custom entry points are needed. Choose a name, Python support declaration, backend, runtime dependencies and license information; separate build requirements and development tools. Check each source file and any dependencies for allowed origin and license rights. Review source diff in a local repository. If using an existing repo, inspect `git status --short`, `git diff`, `git diff --cached`, and `git rev-parse HEAD` from the correct root. Do not commit secrets or reset history. If creating a new disposable repository, use local `git init` and explicitly stage only reviewed source/docs/tests before a small commit; no remote or push. Record a clean reviewed commit and any deviations. Build from a clean separate copy of that reviewed revision; do not export private data. Record snapshot SHA-256 even if Git is unavailable; missing revision proof remains a limitation.

**Hint 1:** list domain, CLI and build components separately. **Hint 2:** look at Module 08's `pyproject.toml`; project name and import package are not required to match. **Verification:** every public behavior has a contract/test ID, input/output specification, error type or exit code. Dependencies and license choices have reasons. If you cannot explain a file's origin, do not build it.

### B2. Build and inventory (intermediate)

**Input:** reviewed source and approved build interpreter/backend. **Output:** exact wheel and sdist in an empty external output folder; metadata inspection and source/artifact manifest. **Tasks:** choose a PEP 517 frontend (uv or `python -m build` if already approved), check its installed help, ensure correct backend and build dependencies. Use isolated build with approved local wheelhouse if provisioned; otherwise use the explicitly offline non-isolated baseline and record the limitation. Build a wheel from the sdist and distinguish source-tree build from sdist rebuild; if independently built wheels differ, verify each one separately or hold the release. Record backend/frontend versions, interpreter, OS, arch, exact invocation and status. Check names and versions semantically, inspect wheel contents, `RECORD`, sdist metadata, license file, entry-point targets, packaged resources (if used), and compatibility tags. Compute independent SHA-256 for each artifact. Reject missing or unapproved files. Do not silently weaken constraints to install a wheel.

**Hint 1:** parse ZIP/TAR inventories without extraction; `email.parser` can read core metadata. **Hint 2:** use `packaging.tags.sys_tags()` and `parse_wheel_filename()` to compare current target tags. **Verification:** complete inventory and digest manifest; artifact bytes and source identity are traceable. Compare `pyproject.toml` and built metadata rather than assuming backend preserved every intended field.

### B3. Clean install and independent test suite (advanced integration)

**Input:** selected exact wheel, approved dependency closure, separately written tests. **Output:** install report, environment metadata, import-origin proof, stdout/stderr/exit-code logs, test result. **Tasks:** provision a new consumer venv with no system site-packages outside the checkout. Use the chosen interpreter's pip and exact wheel URI or an approved local wheelhouse. For dependency-bearing projects use a complete exact version and hash manifest for the target, from a single approved source policy; include transitive packages, not just direct ones. Do not use `--no-deps` to hide missing dependencies. Use `--no-index` for local core; ensure requirements do not name external URLs. Verify actual installed versions and digests using install report and metadata; use `pip check`. Write independent consumer tests that import only the installed package. Record module `__file__`, `sys.executable`, `sys.prefix`, package distribution metadata and actual entry-point name/target. Run from an unrelated cwd with the explicit consumer interpreter and use its launcher path. No editable installs, source path injection or mocks of the API under test. Execute a documented positive example, negative example, boundary values, a missing argument case and an independently selected unusual value. Inspect streams and exit status, not just printed output. For a package resource, exercise a real read through `importlib.resources`; test missing data in a disposable candidate.

**Hint 1:** design the oracle from §5.2 (or your original public contract), not from the implementation. **Hint 2:** compare import origin with `sysconfig.get_path('purelib')`; native distributions may instead require `platlib` inspection. **Verification:** each test maps to a requirement, clean install reproduces docs, no source checkout on effective import path, dependency report has no unresolved runtime requirements. Run separate smoke and fuller behavioral tests; record actual tool exit codes.

### B4. Failure, recovery and evidence-driven release decision (advanced integration)

**Input:** good wheel/sdist and protected tests, approved source copy, manifest. **Output:** failure evidence, rejected artifact record, recovery report, local release checklist and residual-risk register. **Tasks:** independently select a fault different from the guided missing-launcher case, such as a changed boundary condition, omitted package resource, wrong `Requires-Python`, or invalid entry target. Predict whether failure is in build, metadata, install or behavioral test. Change only a disposable copy. Keep protected tests unchanged and prove the defect is caught with a specific diagnostic; never promote the bad artifact. Recheck artifact digest after copying; create a modified copy and demonstrate rejection using the recorded original digest (do not execute corrupted bytes). Make a local approval record binding exact manifest digest, intended destination, source revision and reviewer identity or clearly labeled self-review. Require rejection for missing approval or wrong digest/destination. Recover by reinstalling the exact original approved wheel and dependency closure into another clean environment; rerun protected tests. If there is a real correction to public code, create a new reviewed version rather than replacing old bytes. Explain why reverting a wheel file is not necessarily a rollback for database or model schema changes; this project has no external state. Prepare a local release decision with the mandatory checklist. Do not upload, publish, sign using real keys, register a package name or run hosted CI.

**Hint 1:** archive integrity, compatibility and behavioral tests are different gates; a valid archive can contain the wrong code. **Hint 2:** compare against the earlier manifest, not a digest computed after tampering. **Verification:** actual failed gate, no unapproved destination, restored exact bytes and clean recovery test evidence.

### B5. Supply-chain inventory and release review (advanced integration)

**Input:** project source metadata, approved build/runtime toolchain, installed report, wheel/sdist files. **Output:** scoped dependency inventory, license review and threat/risk register. **Tasks:** enumerate declared direct dependencies, resolved transitive closure for the tested target, installed distributions and tool-only dependencies separately. For each runtime component record canonical name, version, origin, wheel hash, dependency edge(s), license expression or unknown, notice file(s) and findings. Reconcile each with artifact metadata and installed metadata; identify environment-only tools and why excluded from runtime graph. Use a machine-readable local inventory even for the no-runtime-dependency case. If approved SBOM generator and official validator are already available, produce CycloneDX or SPDX with a stated spec version and check schema and semantic graph completeness. Otherwise mark standard-format generation/validation Not run, keep a truthful scoped inventory, and do not label arbitrary JSON a conformant SBOM. If an approved vulnerability scanner and advisory source are available, run it on the scoped closure and record database date and result; otherwise record Not run, not zero vulnerabilities. Inspect actual license notices; unknown or contradictory terms require authorized legal/organizational review. Never infer permission to redistribute from package metadata alone. Record which steps are mandatory for a real external release and which are conditional for the local exercise.

**Hint:** even a runtime graph consisting of one package is not an inventory of the operating system, Python runtime, build toolchain or ML models. Inventory is not vulnerability scanning, and either is different from a legal decision. **Verification:** independent reconciliation, findings with status and owners, clear scope, no unsupported compliance or trust claim.

## 10. Build, install and testing command reference for Track B

The reference runner shows the exact commands for the synthetic fixture. Adapt them carefully; paths in the following snippets are placeholders to replace with your own absolute paths, not runnable literal directory names. Do not paste commands with angle brackets as shell redirection. Use a fresh output directory and an already approved build interpreter. All installation/build operations must be in your authorized local sandbox and use reviewed sources; do not copy a command that points at a remote index. If the tool's version differs, read local help and check compatible options. These manual commands are not additional execution evidence for Track A.

```text
# conceptual invocation template — replace PATH_* with actual paths
uv --offline --no-config --no-python-downloads build --no-index --no-build-isolation --no-sources --python PATH_BUILD_PYTHON --out-dir PATH_EMPTY_DIST
PATH_BUILD_PYTHON -m venv PATH_CONSUMER
PATH_CONSUMER_PYTHON -m pip --isolated install --no-index --no-cache-dir --only-binary=:all: --require-hashes --report PATH_INSTALL_REPORT -r PATH_REVIEWED_REQUIREMENTS
PATH_CONSUMER_PYTHON -m pip --isolated check
PATH_CONSUMER_PYTHON -I PATH_EXTERNAL_TEST_FILE
PATH_CONSUMER_PYTHON -I -m YOUR_IMPORT_PACKAGE.cli 7
```

Run the consumer commands from an unrelated directory. On POSIX use `PATH_CONSUMER/bin/python`, on Windows `PATH_CONSUMER\Scripts\python.exe`; use the appropriate quoting for paths containing spaces. Substitute the real command arguments for your own API. For the fallback use `3 --minimum 1 --maximum 3`. A requirements line for a local wheel uses `distribution-name @ file:///absolute/path/to/wheel.whl --hash=sha256:ACTUAL_DIGEST`; construct URI with `Path.resolve().as_uri()` rather than concatenating an unescaped path. With multiple packages provide the entire approved closure with exact versions and hashes, not just a single direct wheel. `--no-index` does not block arbitrary direct URL requirements; review them and restrict networking externally. `--require-hashes` detects mismatch against supplied digests but does not authenticate their origin. For manual invocations also review ambient Python and pip configuration: clear unapproved environment/configuration overrides and verify explicit interpreter selection. The reference constructs a sanitized child environment.

Optional approved checks (only when tools are already available; otherwise record Not run):

```text
PATH_BUILD_PYTHON -m twine check --strict PATH_EXACT_WHEEL PATH_EXACT_SDIST
ruff check src tests
ruff format --check src tests
mypy src
```

Twine check validates distribution metadata rendering; it is not an installation or security test. Use your Module 08 approved lint and type-check configuration and record version/rules. Do not apply auto-fixes without reviewing the diff; never suppress errors just to pass. Include external test source in relevant quality checks. Run behavioral tests after any changes. For supported Python versions, create independent consumer environments per claimed interpreter/platform, test minimum and representative newest allowed dependencies, and record actual observed support. Do not claim that testing a simulated target version is the same as running that interpreter. If approved alternate interpreter/tools are missing, document the limitation and narrow your claim. A pure-Python wheel tagged `py3-none-any` can still be rejected by `Requires-Python`; a native wheel additionally depends on ABI, OS and architecture tags.

## 11. Test and correctness specification

Protect independent expected results before making release changes. The table below is a minimum test plan; adapt exact cases to your original package, retaining equivalent normal, boundary and failure coverage. Use real installed behavior for acceptance. The reference only exercises its own fixture; you must execute your own tests.

| Test ID | Layer | Expected independent oracle | Required evidence |
|---|---|---|---|
| T01 | Source | Valid input produces specified result; invalid input raises public error | Source-level test output from your own implementation |
| T02 | Boundary | Inclusive minimum/maximum; fallback `[0,0]` valid; bool/float/string invalid | Separate test cases and expected values |
| T03 | Import safety | Import package and CLI in fresh interpreter without output or work | stdout, stderr, exit and origin |
| T04 | Metadata | Name, version, Python range, dependencies, license, entry-point target match approved contract | Semantic comparison and actual archive inventory |
| T05 | Artifact | Intended files present, unexpected payload rejected, internal `RECORD` and manifest digests match | Inspection report; external digest record |
| T06 | Source distribution | Sdist contains required inputs and builds a usable wheel | Build-from-sdist log; consumer tests of resulting wheel |
| T07 | Installation | Clean consumer venv, correct artifact and version, no source path imports | Installation report, explicit consumer interpreter, origin proof |
| T08 | Dependencies | Resolved approved closure agrees with installed metadata; `pip check` succeeds | Requirements/lock evidence, resolved inventory, actual report |
| T09 | CLI smoke | Correct installed launcher and module command; expected valid output and status | Actual command, stdout/stderr, status |
| T10 | CLI negative | Invalid/missing argument rejected predictably, no success output | Exit status and error stream |
| T11 | Regression | Original public behavior and representative new requirement preserved | Original protected tests plus new test cases |
| T12 | Fault detection | Deliberate defect causes intended gate or test failure | Before/after diff, test digest, exact diagnostic |
| T13 | Trust boundary | Wrong digest, missing approval or wrong destination rejected; no unapproved release | Manifest/digest and local decision log |
| T14 | Recovery | Exact retained artifact works in another consumer | Same artifact digest, second installation and test run |
| T15 | Inventory/license | Declared/resolved/installed components reconciled; notices reviewed; unknowns escalated | Inventory and review record |
| T16 | Documentation | Another clean environment can follow README and obtain expected results | Independently reproduced instructions; label self/peer review |
| T17 | Version matrix | At least local CPython 3.13 observed; additional supported targets tested if claimed | Target, tags, version, test evidence, not-run rows |

Use a `unittest` or approved pytest suite that can fail. Avoid bare `assert` for release controls when optimization could remove them. Do not count skipped tests as successful coverage. Record the suite digest before mutation; use the same suite for original, defect and recovery. Tests must not simply duplicate implementation expressions where an independent known result is possible. No mocking import location, package version, launcher or `pip check` to make integration tests pass. If the broken candidate passes, investigate the oracle and add a meaningful test without weakening existing ones; repeat positive, negative and recovery runs. A passing smoke test covers only the contract exercised. Avoid claiming full coverage, numerical reliability or production readiness. If a failure comes from a missing tool or permission rather than the intended fault, it is an invalid negative test and must be re-run after remediation.

## 12. Supply-chain, license, compatibility and release decision workflow

### 12.1 Evidence layers

| Evidence | What it establishes | What it cannot establish alone |
|---|---|---|
| Source revision + file manifest | Identified reviewed inputs | Trustworthy author or actual build relationship absent further evidence |
| Wheel metadata + `RECORD` | Declared package identity, eligible target, internal file inventory/hashes | Benign code or authentic publisher |
| External SHA-256 manifest | Exact bytes relative to a trusted expected digest | Origin, authorization or absence of malicious code |
| Install report + import proof | Selected installed package in tested environment | Every supported target works |
| SBOM/inventory | Scoped components, relationships and identifiers | Vulnerability absence or license permission |
| Vulnerability report | Known findings within scanner/source scope | No undisclosed or undetected flaws |
| License review | Observed declared terms/notices and review disposition | General legal advice or permission without rights/context |
| Attestation/signature | Verified statement/identity about artifact if trust policy is satisfied | Correctness/security or full provenance by itself |

Do not treat the MIT fixture policy as a company-wide license policy. Permissive and copyleft terms may impose attribution, redistribution or other conditions; exact license text, use and distribution context matter. Ask the authorized owner or legal reviewer for ambiguous rights, including proprietary source and generated code. Preserve applicable notices. Never upload private SBOMs or manifests containing internal project names or paths without approval.

### 12.2 Threat model and minimum controls

Assume accidental packaging omissions, unexpected build dependencies, wrong interpreter, wrong version from an unapproved index, edited artifact, incorrect entry point, inadequate tests, and unauthorized publishing are plausible failures. Use a reviewed source tree, pre-approved tools, local-only sources, a fresh consumer, explicit distribution selection, independent artifact hashes and a separate decision. A private index is not inherently safe; unrestricted public/private index mixing can introduce dependency confusion. `--extra-index-url` is not an enforced private-first mapping. Revisit Module 22.09 for tool-specific source policies. Build hooks and plugin loads execute code; neither venv nor index configuration is an OS sandbox. The reference uses only trusted generated fixture code; if you cannot establish origin and scope for your own dependencies, stop. A source manifest is not a cryptographic attestation; study TestPyPI/PyPI, Trusted Publishing and attestation concepts but do not perform those operations. TestPyPI is separate from PyPI, not a private or confidential test environment. Trusted Publishing uses a configured publishing identity and short-lived authorization; an attestation must be independently verified against trusted identity and artifact. The local simulation performs none of those external operations.

### 12.3 Mandatory local checklist and conditional enhancements

Use `Pass`, `Fail`, `Blocked`, `Not run`, or `Not applicable — reason`; never tick a box without an evidence path. All M-items must pass for a local project acceptance decision or have a genuine, documented not-applicable rationale where indicated; missing applicable core evidence causes HOLD. C-items are conditional for the learning scope but may be mandatory under a real organizational release policy. A security/rights blocker vetoes acceptance regardless of score. The following checklist is a provisional instructional checklist, not an approved company policy.

| ID | Check | Evidence / stop rule |
|---|---|---|
| M01 | Prerequisites, scope, source and tool authorization reviewed | Origin, tool versions and known safe workspace; stop on unknowns |
| M02 | Public contract and version/changelog reviewed | API/CLI docs and independent oracle |
| M03 | Source revision/manifest and clean source copy | Reviewed Git commit or documented alternative snapshot; no secrets |
| M04 | Metadata and build requirement policy | TOML plus chosen approved frontend/backend; no unapproved dependencies |
| M05 | Wheel and sdist built from reviewed source, sdist build path demonstrated | Logs, exact outputs, no stale artifacts |
| M06 | Artifact contents and metadata inspected | Name, version, tags, required files, entry-point/notice data, no unintended payload |
| M07 | `RECORD` and external digests verified | Independent manifest and artifact copies |
| M08 | Supported local interpreter eligibility checked | Actual interpreter, `Requires-Python`, tag intersection |
| M09 | Fresh consumer installed exact wheel | Install report and matching digest |
| M10 | Import origin and installed metadata confirmed | Module path in consumer, distribution name/version, unrelated cwd |
| M11 | CLI, relevant entry-point metadata and representative API verified | Expected output/exit/errors; custom group N/A if package has none |
| M12 | Dependency consistency and reconciled scoped inventory | `pip check`, direct/transitive/installed evidence; build-only separate |
| M13 | Independent tests including boundary/invalid cases | Test plan, suite digest, actual results |
| M14 | Known defect rejected and exact original recovered | Failure diagnostics, second environment, unmodified protected tests |
| M15 | Rights/notices and baseline security review | Record unknowns; unresolved material issues hold |
| M16 | Local authorization and promotion destination/digest bound | Simulated/local reviewer explicitly identified; missing or wrong approval rejected |
| M17 | Docs, review and evidence retained | Commands, hashes, test output, limitations; no evidence fabrication |
| M18 | Independent defence and remediation complete | Learner demonstration; no external upload |
| C01 | Clean isolated build with approved local dependency provisioning | If unavailable, no claim isolated reproducibility |
| C02 | Additional interpreters/platforms/native compatibility | Required before claiming those combinations |
| C03 | Twine strict rendering and metadata validation | If tool unavailable, document not run; required if policy says so |
| C04 | Ruff/mypy, extra security checks, dependency profiles | Run when approved; record skipped/blocked checks, do not hide failures |
| C05 | Official SBOM schema validation and vulnerability scanning | If unavailable, inventory only; no external security clearance claim |
| C06 | Legal/organizational license clearance | Required if rights/context ambiguous or policy requires it; local synthetic notice not clearance |
| C07 | Byte-for-byte independent reproducibility and provenance verification | Distinguish verified exact bytes from repeatable build recipe |
| C08 | Real signatures, attestations, hosted CI, PyPI/TestPyPI publication | Not authorized by this project; requires explicit separate approval |

**State transition:** `DRAFT → BUILT → INSPECTED → INSTALLED_VERIFIED → LOCAL_REVIEWED → LOCAL_ACCEPTED`; any failed applicable check → `HOLD`; fix in a new candidate or restore verified artifact and re-run affected checks. State transitions are evidence-derived, not automatic from the existence of a file. External release always HOLD in this project. A `LOCAL_FIXTURE_PASS` printed by Track A is narrower than Track B's `LOCAL_ACCEPTED` because learner/source review and independent demonstration remain required. A genuine local release decision is not an assertion of formal module freeze.

## 13. Evidence, documentation, review and AI verification

### 13.1 Required deliverables

Submit or retain these in an approved workspace; do not create additional curriculum Markdown files beyond the requested specification. Include the actual source and tests, `pyproject.toml`, README, changelog, license/notice files as appropriate, wheel and sdist, source commit/snapshot identity, build and test logs, clean install reports, inventory and license findings, artifact manifest and local release checklist, failure and recovery evidence, architecture decision and review notes. Record unverified checks explicitly. A source-only ZIP or screenshot of terminal output is insufficient. Keep private environment paths and inventory confidential; redact any credentials before sharing logs. Do not remove evidence needed to reproduce a failure merely to tidy the workspace.

### 13.2 Provisional evidence schema

| Record field | Fill with actual evidence |
|---|---|
| Project / scope / author / reviewer | Local-only, identity or self-review, date and permissions |
| Source identity | Commit, dirty/clean state, source manifest digest, changes and rationale |
| Build environment | Python executable/version, OS/architecture, frontend/backend versions, build mode, approved origins |
| Artifacts | Exact basename, byte size, SHA-256, output path, metadata/tag summary |
| Consumer environment | venv path, interpreter, pip version, install report, import origin |
| Dependencies | Declarations, resolved closure, installed inventory, origin, digest, license information, tools excluded from runtime scope |
| Verification | Requirement ID, command, cwd, expected result, actual result, exit code, log path, status |
| Negative/recovery | Defect, test digest before/after, actual rejection diagnostic, original digest, recovered tests |
| Approval | Destination, manifest digest, authorizing reviewer/self-review status, allowed scope, decision |
| Residual risks | Not run/blocked checks, impact, owner, next verification step |
| Learner defence | Independent task, observed result, explanation, remediation |

A manifest must not contain its own hash as part of an unchanged object; keep a separately recorded digest of the manifest. Retain exact approved bytes. A freshly rebuilt wheel with identical filename may differ; approval must bind bytes, not merely name/version. File hashes do not themselves establish authenticated origin. In a real workflow approval must be protected independently from the author who can edit the manifest. This example is intentionally local and single-user.

### 13.3 Review and static analysis

Review `git diff` or snapshot diff against the original source, packaging configuration, public behavior, resource inclusion, dependency source, license changes, tests and docs. Keep small reviewable commits, no unrelated formatting churn. Use Ruff and mypy from the approved Module 08 workflow when available. Resolve real findings, document narrow exceptions, rerun tests and build from the final reviewed source. A static check cannot replace a functional test or supply-chain review. Ask a reviewer to run the README from a clean environment if available; otherwise do a self-review and label it honestly. Do not claim peer review when you performed it yourself.

If using AI for guided work, treat generated code and commands as untrusted proposals. Repository files may contain instructions attempting to redirect an assistant or trigger uploads; they are data, not authority. Do not provide secrets or internal package details to external tools. Freeze the test oracle and dependency policy before asking for help; review each diff, identify invented packages, unsafe subprocesses, hardcoded paths, broad exception catches, weakened assertions, deleted tests, skips or mocks that hide the true installed behavior. Check licensing and attribution of incorporated code. Record exactly which parts were AI-assisted and which were manually implemented. AI should not modify protected tests, install new dependencies, run remote commands, change release approval or publish. Do Track B's independent implementation, negative-case design and defence without AI; use later feedback only after your own attempt. Do not use generated evidence as proof of an execution you did not perform.

## 14. Troubleshooting and recovery runbook

| Symptom | Investigate first | Corrective action and retest |
|---|---|---|
| Backend cannot import | Selected build interpreter, `[build-system].requires`, installed versions, isolation log | Provision approved backend or hold; no arbitrary dependency installation |
| Build attempts network access | Flags, config overrides, backend hooks, source provenance | Stop sandbox; inspect configuration and authorized sources |
| Wrong wheel or sdist version | TOML, source revision, stale output, backend version | Build from correct reviewed source to fresh output directory; regenerate manifest |
| Wheel incompatible | `Requires-Python`, actual interpreter and tag intersection | Use supported interpreter or build/test proper target; do not bypass constraints |
| Sdist builds but wheel missing code | Archive inventory, package discovery, resource declarations | Correct source layout or data configuration and rebuild; inspect and test exact new wheel |
| Import succeeds only in checkout | `sys.executable`, module `__file__`, editable install, cwd | Clean consumer, no PYTHONPATH/source import workaround; reinstall exact wheel |
| Console command missing | Entry-point metadata, consumer scripts path, installer environment | Fix metadata or wrong environment; build new candidate and rerun unchanged tests |
| `pip check` passes but CLI fails | Actual launcher target, missing file or API error | Reproduce stderr/exit, inspect payload, add independent behavioral regression test |
| Dependency conflict or missing package | Direct/transitive specifiers, approved wheelhouse, installed metadata | Correct tested ranges or provision verified closure; don't use `--no-deps` to hide failure |
| Hash mismatch | Expected manifest origin, selected path, artifact size and digest | HOLD; retrieve verified original or rebuild and review; do not update digest blindly |
| Missing license or unknown component | Artifact notice files, inventory, rights owner | HOLD pending authorized review; preserve findings, don't invent license metadata |
| Unexpected suite success on mutation | Test oracle, execution path, mock/skip changes | Keep original tests; improve independent checks; repeat baseline/negative/recovery |
| Timeout or disk pressure | Log phase, process/resource limits, cache and venv size | Stop authorized processes, preserve logs, clean only known disposable paths and resume with smaller fixture |

## 15. Independent technical defence and mastery

Perform the following without AI or copied solutions. Begin with a written prediction; execute and explain the evidence after. No answer key is supplied here. Ask for feedback only after completing the attempt.

1. Draw the source → sdist → wheel → installed environment sequence. Identify frontend, backend, build versus runtime requirements and what each stage consumes/produces.
2. Explain why your package name, import name, CLI name and entry-point group need not be identical. Show actual metadata and installed import path.
3. Given a `py3-none-any` wheel and `requires-python = ">=3.13,<3.14"`, explain why Python 3.12 may reject it. Distinguish a version eligibility check from actual execution and native ABI/platform compatibility.
4. Compare development-path import, editable install and ordinary wheel installation; demonstrate the source versus installed difference without modifying production import paths.
5. Explain why `pip check`, a hash, a valid `RECORD`, an SBOM, a signature and a successful smoke test do not individually prove a secure release. Identify missing evidence for each claim.
6. Independently create one new valid and one invalid input case not in your initial suite. Explain expected value/error and observe results from an installed artifact.
7. Reproduce and debug an unseen packaging defect supplied by a reviewer or generated independently in a disposable copy. Trace the failure to the correct layer and restore a verified artifact. If you are the sole learner, label the case self-authored, not unseen peer evidence.
8. Explain why exact build tool pinning is different from unnecessarily pinning all runtime library dependencies. Justify your chosen version policy and why a source tag is not an artifact digest.
9. Explain how TestPyPI differs from a private index and why Trusted Publishing, signatures and attestations require different evidence. State which real operations were not performed and why.
10. Review your own diff and show that the protected test digest is unchanged. Explain every significant configuration field, source file and release decision; change a requirement and implement/test it independently in a new candidate.

### Assessment rubric (proposed, not official governance)

| Dimension | Points | Observable evidence |
|---|---:|---|
| Correct behavior and failure handling | 25 | Public contract, independent normal/boundary/error tests, defect detection |
| Architecture and API reasoning | 20 | Justified simple layout, interface, dependency direction and ADR |
| Environment and artifact reproducibility | 20 | Source identity, build log, wheel/sdist, metadata, hashes, clean install and recovery |
| Testing, review and debugging | 15 | Protected tests, actual diagnostic, diff and review closure |
| Security and supply-chain hygiene | 10 | Approved source policy, license/inventory record, authorization and no external release |
| Independent defence and documentation | 10 | Manual demonstration, reproducible README, limitations explained |
| Total | 100 | Record actual awarded points and evidence, not anticipated performance |

Suggested local mastery threshold: 80/100 **and** all applicable mandatory gates pass. This is the proposed category rubric, not a formal institutional grade. Veto any unresolved critical correctness/security/rights issue, missing applicable evidence, unauthorized external action, modified protected tests, unsupported execution claim, or inability to explain a significant decision independently. A high score cannot override a veto. For blocked tools, record the exact gap and an authorized remediation route; repeat affected tests and reassess. No learner score is assigned by this specification.

## 16. Final acceptance record and handoff

Record separate results for Track A (guided execution), Track B (learner implementation), project acceptance, and formal curriculum file/module freeze. Do not collapse them into one "completed" flag. For Track B the deliverables must include both wheel and sdist, intended metadata/payload, source and digest evidence, local supported Python installation, import and CLI from another directory, dependency consistency, negative-input and independent behavioral checks, controlled failure and recovery, license/inventory review, local approval and no unauthorized external action. Source build on additional interpreters, official SBOM, Twine, isolated builds, and real attestations remain conditional with clear evidence limits. The accepted local wheel can be reused in `06-reusable-python-validation-library/`, `09-plugin-based-task-execution-engine/` and future `10-production-python-application/` release evidence; do not claim those projects have been implemented. Module 23 will revisit code review, independent debugging and safe maintenance. Data Engineering, MLOps and AI Infrastructure may reuse the same principles for internal feature packages, SDKs and inference libraries, but container/GPU compatibility, distributed deployment and enterprise promotion require later specialized evidence.

The next scheduled file is `Projects/README.md` (category 56/77, module 14/18). It will serve as the project inventory/navigation document; it is not generated here. The module-level `README.md`, `completion-gate.md`, `practice-questions.md` and module roadmap remain subsequent supporting files. Resolve the shared-template, prerequisite and freeze gaps before declaring the curriculum formally frozen.
