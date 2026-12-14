# 08 — Namespace Packages and Monorepos

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C04-Software Design, Architecture and Package Engineering/`  
> **Module:** `22-Packaging-Distribution-and-Publishing/`  
> **Subcategory:** `SC02-Entry-Points-Plugins-and-Package-Organization/`  
> **Scheduled position:** 48/77 (category), 06/18 (module)  
> **Teaching baseline:** CPython 3.13, setuptools, pip; pure-Python packages.  
> **Suggested study:** 6–9 hours including independent work; advance by demonstrated competence, not time.

## 1. Purpose, prerequisites and learning outcomes

Imagine an organization developing a feature-processing library, an evaluation toolkit and a data-validation package. Different teams may release different versions. Consumers want a consistent import vocabulary, but they should not have to install every library just to use one function. Developers also want to coordinate changes without copying configuration between repositories. These are two different problems: **namespace packaging** addresses import organization, and **monorepo engineering** addresses source-control organization. Either can be useful without the other.

This lesson turns Module 08's source layout and Module 16's dependency-boundary principles into independently buildable Python projects. It extends File 02's wheel inspection and File 04's installed extension model without treating a namespace as a plugin registry. You will construct several local distributions, verify their import paths, discover how a conflict occurs, remove a distribution and demonstrate that unrelated functionality survives. You will then reason about dependency declarations, workspaces and release policies.

### 1.1 Readiness diagnostic

| Prerequisite | Demonstrate independently | If you cannot |
|---|---|---|
| Module 08 Files 01–04 | Explain `sys.path`, package context, `__init__.py`, regular package, source layout and distribution name | Recreate a regular package and trace imports |
| Module 08 Files 05–06, 08, 13 | Explain build, runtime and development requirements; inspect interpreter and lock | Rebuild a disposable environment |
| Module 16 Files 02, 04, 10, 16 | Draw an acyclic dependency graph and define a public API | Review dependency direction and an ADR |
| Module 22 Files 01, 02, 12 | Build a local wheel, inspect metadata, justify version constraints | Repeat the prior clean-install exercise |
| Module 22 Files 03–04 | Distinguish distribution metadata, plugin discovery, loading and invocation | Trace one approved entry point |
| Modules 06, 09, 14 and 17 | Test a negative case; use safe temporary paths and subprocesses; explain trust boundaries | Practice with local fixtures before executing builds |
| Computer Fundamentals | Use a terminal, identify interpreter and current directory | Review Linux/PowerShell and environment basics |

The category roadmap is an instructional candidate; previously generated files do not establish that the learner has completed them. If any diagnostic fails, remediate it before the guided packaging lab.

### 1.2 Outcomes and study method

At exit you should be able to explain PEP 420 lookup and dynamic namespace paths; distinguish regular, implicit namespace, nested and historically extended packages; design non-overlapping distribution ownership; configure namespace-aware discovery; build and inspect independent wheels; resolve local dependencies and verify installed imports; reproduce shadowing, missing dependency and removal behavior; design a monorepo with explicit package edges; compare workspace and per-project environments; select versioning/release policies; and defend a simpler alternative with evidence.

Follow theory (§§2–7), predict the experiments, complete guided work (§§8–11), diagnose failures (§12), solve the independent exercises (§14), implement the mini-project (§15), then pass the knowledge and evidence gates (§§16–17). No public publishing, private repository configuration, advanced CI/CD, native extension development or distributed deployment is required. Files 09–10 own supply-chain/license preflight; Files 05–07 and 11 own controlled releases. The scheduled next file is File 05, but the module roadmap recommends completing the security preflight before any actual publication.

## 2. Four distinct dimensions of Python project organization

### 2.1 Vocabulary

| Term | Meaning | Example |
|---|---|---|
| Module | Importable unit of Python code | `metrics.py` |
| Import package | Importable module with a package search path | `c04_company_tools.metrics` |
| Regular package | In the ordinary filesystem layout, a directory initialized by `__init__.py` | `metrics/__init__.py` |
| Implicit namespace package | Package assembled by the import machinery from one or more portions without an initializer at that namespace level | `c04_company_tools` |
| Portion | A contributor location in a namespace's search path | `packages/metrics/src/c04_company_tools` |
| Distribution project | Independently named/versioned installable software | `c04-ns-metrics` |
| Artifact | Built distribution file, e.g. a wheel | `c04_ns_metrics-1.0.0-py3-none-any.whl` |
| Repository | Version-controlled source tree | One Git repository |
| Monorepo | Repository holding multiple related projects | metrics, parsing, report |
| Workspace | Tool-specific grouping of related projects for development/resolution | uv workspace |
| Consumer environment | Interpreter and installed dependencies used by the application | a new virtual environment |

A package is also a module; not every module is a package. A distribution may supply several import packages, and a namespace may be supplied by multiple distributions. Distribution names are normalized for packaging resolution; import names obey Python's own name and path rules. Do not mechanically replace hyphens with underscores and assume an import name. Read the documentation and inspect the installed artifacts.

### 2.2 Regular package: the simplest baseline

```text
analytics-lib/
├── pyproject.toml
└── src/
    └── analytics_lib/
        ├── __init__.py
        ├── metrics.py
        └── parsing.py
```

When imported normally, the initializer can define exports and package-level constants. Both modules are shipped in a single distribution. This layout is excellent if the modules are small, always deployed together, or maintained and versioned by one team. Splitting the project without an actual release or dependency boundary introduces overhead: multiple versions, dependency ranges, tests, artifact ownership and coordination.

A regular package can contain namespace subpackages, and an implicit namespace can contain regular leaf packages. The two concepts can coexist at different levels. Do not confuse a Python namespace package with a lexical namespace (mapping from names to objects); this lesson is about package discovery.

### 2.3 Namespace package: shared import vocabulary

```text
metrics project                        parsing project
src/                                   src/
└── c04_company_tools/                 └── c04_company_tools/
    └── metrics/                           └── parsing/
        └── __init__.py                        └── __init__.py
```

Neither project places an `__init__.py` directly under `c04_company_tools`. The leaf packages do have initializers. A consumer can write `from c04_company_tools.metrics import total` and `from c04_company_tools.parsing import parse` when both are installed. An installation with metrics only should not implicitly require parsing.

The shared directory name is a coordination contract, not a shared file. If both wheels install into the same site-packages directory, the two subdirectories may be physically adjacent. If they are found in separate import locations, the namespace can span those locations. One path entry does not prove one distribution, and multiple paths do not prove multiple distributions.

### 2.4 Repository placement is independent

| | One project per repository | Several projects in one repository |
|---|---|---|
| Regular import packages | Conventional multi-repo libraries | Monorepo with `acme_metrics`, `acme_parse` |
| Shared namespace | Separate teams release portions of `acme.tools` | Monorepo with independent portions of `acme.tools` |

All four designs are valid. A monorepo is not automatically a monolith, and several repositories are not automatically microservices. Neither choice dictates whether software is deployed in one process. Namespace packaging does not provide authorization, process isolation, dependency isolation, or a release schedule.

## 3. How PEP 420 works internally

### 3.1 Path-based search, step by step

Native namespace packages became available in Python 3.3. For the standard path-based finder, a top-level import consults search entries in `sys.path`. A child import uses the parent package's search path. There are other finders, so this model describes normal filesystem-based imports, not every possible import hook.

Consider `import company_tools`, with two directories contributing a portion:

```text
sys.path
  A/  -> company_tools/metrics/__init__.py
  B/  -> company_tools/parsing/__init__.py

Path-based search for company_tools
  A: directory with no initializer -> remember candidate
  B: directory with no initializer -> remember candidate
  no regular package or module selected -> create namespace package
  company_tools.__path__ -> paths in A and B
```

At each location the finder may find a regular package or a module, in which case ordinary loading wins. Otherwise a qualifying directory is collected as a namespace candidate and the search continues. Only after the search completes without a regular module/package result are collected portions used to form the namespace. This is why a regular package found **later** can defeat a namespace candidate found earlier. The first decisive ordinary result in path order matters; two namespace portions do not receive equal priority if both contain the same child name.

The namespace package is itself imported immediately and cached, rather than waiting for a child to be imported. Child import resolution is separate: when Python loads `company_tools.metrics`, it uses the namespace's search locations, finds the regular leaf and executes its initializer. Sibling modules are not automatically imported. Module objects are cached in `sys.modules`, so installing/uninstalling files during a running process is not a reliable way to test new import behavior. Restart the process to verify a changed environment.

### 3.2 Introspection

After installing the guided lab's packages, the following diagnostic statements can be used in a fresh consumer interpreter (illustrative, not a command to execute before the lab):

```python
import c04_company_tools as ns
import c04_company_tools.metrics as metrics
from importlib import metadata

print(ns.__name__)
print(ns.__spec__.origin)
print(list(ns.__path__))
print(getattr(ns, '__file__', None))
print(metrics.__file__)
print(metadata.version('c04-ns-metrics'))
print(metadata.packages_distributions().get('c04_company_tools'))
```

For the lab, the root's spec origin is `None`; there is no initializer file. CPython may expose `__file__` as `None`; do not rely on `hasattr(ns, '__file__')` as a universal test. The regular leaf has a file path in the installed environment. Metadata version belongs to a distribution rather than the shared root. `packages_distributions()` can map a name to multiple distributions and may be incomplete for some editable installations. Its output is diagnostic, not a trusted package-ownership policy. Do not expect the list in a fixed order.

### 3.3 Dynamic path computation

If a new valid search location is added to the parent search path of an already imported namespace, the namespace path can reflect it when subsequently searched. It is not simply a fixed list saved at the first import. You will observe this in a controlled subprocess: start with the metrics source directory, import the namespace, add parsing's source directory, then import parsing. This is an experiment, **not** a recommendation to modify `sys.path` in applications. Normal development should install packages properly. A regular package normally does not automatically combine unrelated directories merely because their names match.

When only one portion is installed, the namespace is still a namespace. The root should not define `__version__`, a central global registry, startup code or public convenience exports via a shared initializer. Put shared behavior in a separately owned regular leaf, such as `company_tools.core`, and declare dependencies on its distribution where needed.

### 3.4 Legacy and nested namespaces

Before native namespaces, packages sometimes used `pkgutil.extend_path` in an initializer or setuptools' historical `pkg_resources` namespace mechanism. These require special coordination and are not the recommended starting point for a new Python 3.13 library. A migration has to inspect every participating distribution, installation mode and supported platform; do not casually mix namespace methods. Legacy `pkg_resources` behavior is historical and depends on tool versions; do not add it as a new dependency. A native namespace can occur below a regular parent (e.g. `company.tools`), but the regular parent's location and ownership must support finding those children. For a cross-distribution shared top-level name, a native root with individually owned leaves is usually simpler.

### 3.5 Cost and design implications

A first import may inspect multiple search locations instead of stopping at an early regular-package match. With N ordinary path entries, a simplified worst-case search visits O(N) entries; filesystem costs, finder caches, custom import hooks and child lookups make this only a model, not a universal runtime bound. A namespace path stores contributor locations, approximately O(P) path references for P portions. Cached imports and dynamic path checks affect subsequent costs. Do not select namespaces for performance claims without measuring representative cold imports and workloads. For most small libraries, maintainability and ownership dominate.

## 4. Building independently owned namespace distributions

### 4.1 Design requirements and ownership

Use a unique organizational root, reserve distinct leaves, and document responsibility for each import path. For the teaching lab:

| Distribution | Version | Owned payload | Dependencies |
|---|---|---|---|
| `c04-ns-metrics` | 1.0.0 | `c04_company_tools/metrics/__init__.py` | none |
| `c04-ns-parsing` | 2.0.0 | `c04_company_tools/parsing/__init__.py` | none |
| `c04-ns-report` | 0.1.0 | `c04_company_tools/report/__init__.py` | metrics >=1,<2 and parsing >=2,<3 |

The root itself has no owned file. Each distribution has its own `.dist-info` records. Each leaf can evolve independently while respecting its public API. The report library is a consumer of two lower-level libraries; neither imports report or the other leaf. An import path shared by naming convention is not an implicit dependency.

### 4.2 Build discovery and runtime discovery are different

`setuptools` discovers source files to place in a distribution at build time. Python discovers installed import packages at runtime. A package that imports successfully from the source tree may not have been included in a wheel; conversely, a wheel that contains files can fail to import under a conflicting regular package. Verify both.

Representative complete `pyproject.toml` for the metrics member (the lab generates it):

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-ns-metrics"
version = "1.0.0"
requires-python = ">=3.13,<3.14"
dependencies = []

[tool.setuptools.packages.find]
where = ["src"]
include = ["c04_company_tools", "c04_company_tools.metrics", "c04_company_tools.metrics.*"]
namespaces = true
```

- `[build-system]` selects the reviewed backend for this lab. An exact pin is a reproducibility choice for teaching, not a recommended global pin for all libraries.
- `[project]` declares distribution metadata; the deliberately narrow Python range matches the lesson's evidence boundary, not a claim that the code cannot run elsewhere.
- The backend-specific finder scans `src`. Its include patterns match complete dotted package names, and the final pattern covers potential descendants of the owned leaf. The root is included as a discovery location, not a mandate to create a root initializer. `namespaces = true` explicitly allows finding directories without initializers (the TOML finder normally enables it by default).
- `find_packages()` is regular-package oriented; `find_namespace_packages()` supports implicit namespace discovery. In TOML, disabling namespace discovery can exclude the intended path entirely. An unrestricted pattern with a broad flat layout can unintentionally ship tests or unrelated members. Restrict the source directory and verify the resulting payload.

Do not rely on a project's folder name, editor import hints or a successful source-only test. Inspect the ZIP member names, `METADATA`, `RECORD` and version tags. This lab inspects namespace payload ownership and dependency metadata; complete wheel integrity verification is covered by File 02 and release File 11. A digest records bytes, not authorship or benign behavior.

### 4.3 Installation and removal contracts

An installer places wheel files in the consumer environment, typically merging the root directory while preserving independent distribution metadata. Removing one distribution should remove its own files, not another leaf's files, provided the ownership is disjoint. This is a property to verify rather than a blanket guarantee for conflicting distributions. Installers are not a namespace governance authority.

A consumer might still depend on a removed portion. `pip uninstall` does not automatically remove all reverse dependents. If report remains installed but parsing is removed, report's declared requirement becomes unsatisfied; `pip check` should report that, and importing report should fail because it imports parsing. Restore parsing, verify again, then remove report before removing parsing to demonstrate that metrics remains usable. `pip check` checks declared requirements, not every possible runtime dependency, import collision or behavior.

## 5. Namespace conflicts and trustworthy diagnostics

### 5.1 Three distinct failures

| Failure | Mechanism | Diagnostic | Remedy |
|---|---|---|---|
| Shadowing | A regular package or module takes precedence over collected namespace candidates | Inspect `__spec__`, origin and search locations in a fresh interpreter | Remove/rename conflicting owner in a disposable environment; coordinate migration |
| Duplicate leaf/file | Two distributions ship the same relative payload path | Compare wheel member paths and installed distribution file lists | Reject overlap before installation; rename or assign ownership |
| Missing dependency | A leaf imports another leaf that was never installed or was removed | `pip check`, traceback, metadata | Declare direct requirement; resolve and reinstall from trusted artifacts |

A regular initializer at a shared root is especially dangerous: in separate locations it can hide portions, and in one merged directory it may appear to work while installing an initializer owned by only one participant. That false success will not generalize to different installation layouts. Avoid shipping even an empty initializer at the native namespace level.

If two wheels contain `c04_company_tools/metrics/__init__.py`, installing one after the other may overwrite files. Removal may then delete a file the other distribution needs. Exact behavior depends on the installer and layout; do not infer safe coexistence just from successful installation. The lab avoids actual overlapping installs and checks for conflicts before installation. In independent practice, construct an intentional overlap only in an inspected wheel, not in a real environment.

### 5.2 Diagnostic sequence

1. Confirm interpreter (`sys.executable`) and environment (`sys.prefix`). Use an unrelated working directory and a fresh process.
2. Inspect `importlib.util.find_spec` for the root, then examine actual root `__path__`. Looking up a dotted name may import its parent; do not probe unknown packages as if it were a security scanner.
3. Inspect installed distribution metadata and wheel paths, and compare ownership. `metadata.files()` can return `None` if file records are unavailable; treat missing evidence as missing, not as empty ownership.
4. Check declared dependency consistency and run behavioral tests. If `pip check` is clean but import fails, look for undeclared dependencies, excluded files or shadowing.
5. Rebuild a fresh environment from reviewed artifacts. Avoid editing site-packages, modifying global `PYTHONPATH`, deleting arbitrary directories or purging unrelated caches.

A namespace name is neither a proof of company origin nor an access-control mechanism. Anybody able to add code to import locations may contribute a malicious leaf. Similarly, finding a module does not validate its behavior. The previous lesson's entry-point metadata is a separate discovery channel; use explicit approved entry points if an application needs discoverable extensions. Do not walk every importable namespace child and automatically execute it.

## 6. Monorepo architecture from first principles

### 6.1 One repository, several projects

A Git repository records source history. A Python project defines its own build and metadata. A monorepo groups multiple projects in one repository, enabling one review to coordinate changes across boundaries while retaining distinct build and installation units.

```text
company-tools-repo/                 # one source-control boundary
├── README.md                       # repo-wide contributor guide
├── pyproject.toml                  # optional root tooling/workspace config
├── packages/
│   ├── metrics/
│   │   ├── pyproject.toml           # distribution-specific contract
│   │   ├── src/c04_company_tools/metrics/__init__.py
│   │   └── tests/                  # local unit and contract tests
│   ├── parsing/
│   │   ├── pyproject.toml
│   │   ├── src/c04_company_tools/parsing/__init__.py
│   │   └── tests/
│   └── report/
│       ├── pyproject.toml
│       ├── src/c04_company_tools/report/__init__.py
│       └── tests/
└── integration_tests/              # cross-package installed contracts
```

This is an illustrative temporary project design, not a proposed modification to the curriculum project tree. The guided fixture creates just the required member projects and external test scripts. A Git repository is not required to exercise packaging; a real monorepo would initialize version control only within its authorized root.

### 6.2 Dependency graph and build boundaries

```text
report --> metrics
       --> parsing
metrics and parsing: no edges between them
```

Arrows mean 'requires'. Every edge must be declared in the requiring member's metadata, even if the entire repository is available locally. Build requirements are a separate graph; a member should not execute another member's runtime imports merely to obtain its version or package metadata. For these pure-Python static-metadata wheels, build order is independent. The runtime dependency graph controls resolution and integration testing. A topological dependency order is useful for release planning when upstream artifacts must already be available, but Python resolvers can represent some cyclic dependencies. Avoid cycles between internal projects as a maintainability policy, not because the format categorically forbids them.

For a directed acyclic graph with V projects and E edges, determining dependency order and reverse-dependent closure can be done in O(V+E) graph traversal time. This is planning complexity, not dependency resolution or build time. Resolution may backtrack over competing versions; test scheduling must consider transitive dependents, shared configs and runtime behavior. DSA later studies graph algorithms in depth.

### 6.3 Shared tooling without hidden dependencies

Standardize formatting rules, naming conventions, supported interpreter policy, test commands and review templates when projects genuinely share them. Root configs simplify onboarding, but tools vary in discovery and inheritance. Inspect effective configuration rather than assuming every member inherits all root settings. Dev tools belong in development dependencies; publishing tools should not be required by consumers. A shared dev environment may make undeclared runtime imports work accidentally. Build individual wheels, install only the target and its declared dependencies into a fresh consumer, and test outside the checkout. A workspace test passing is not proof that the released package is independently usable.

### 6.4 Monorepo versus multi-repo

| Driver | Monorepo benefits | Costs/alternative |
|---|---|---|
| Frequent cross-package changes | One atomic source commit, shared review | Larger CI scope; atomic commit is not atomic release |
| Team ownership | Common conventions, visible boundaries | Access controls may be coarser; separate repos can be better for restricted code |
| Dependency upgrades | One coordinated change and integration tests | Conflicting dependency needs may require separate environments |
| Releases | Central tooling and shared compatibility policy | Independent versions require per-project change tracking and release discipline |
| Repository scale | Central discovery and reuse | Clone/test cost; graph-based affected testing and tooling require maintenance |

Choose from actual requirements. One library in one repo is simpler for a small tightly coupled codebase. A monorepo with ordinary import names is often sufficient for related packages. A shared namespace adds value when multiple independently distributed libraries need a stable organizational import hierarchy, not merely because a repo has several directories.

## 7. Workspaces, versioning and release coordination

### 7.1 Workspace concepts with uv

A monorepo need not use a workspace manager. Independent per-project environments can provide strong evidence about each member's declared dependencies. uv workspaces provide a tool-specific mechanism to treat several projects as related development members, sharing a lock and environment by default. A workspace source selection tells uv to obtain a dependency from a member rather than a package index. The project still declares the normal distribution dependency in `[project.dependencies]`. Workspace metadata does not become a magic path resolver for consumers of a built wheel.

Illustrative optional root configuration for the lab's conceptual repo (not used in the required pip lab):

```toml
[project]
name = "c04-ns-workspace"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = []

[tool.uv]
package = false

[tool.uv.workspace]
members = ["packages/*"]

[tool.uv.sources]
c04-ns-metrics = { workspace = true }
c04-ns-parsing = { workspace = true }
c04-ns-report = { workspace = true }
```

Each matched member has its own `pyproject.toml` and distinct distribution name. The root is a virtual (non-packaged) project here. Member dependencies may be resolved as editable workspace sources. uv uses a workspace-wide compatibility intersection for Python requirements; incompatible requirements or a need for isolated per-member environments favor separate projects. A single lock may encode multiple target environments, but is not itself a guarantee of identical installations across OS or native stacks.

Optional workflow, only in an authorized copy with an approved interpreter, uv and backend dependencies provisioned locally. Consult the installed tool's help and the official workspace guide before running version-sensitive commands:

```bash
uv lock --offline
uv sync --locked --offline --package c04-ns-report
uv run --locked --offline --package c04-ns-report python -c "from c04_company_tools.report import report; print(report('2,3'))"
```

Expected numeric output is 5 if setup succeeds. `--offline` restricts uv's network operations; it does not make arbitrary build hooks safe or guarantee that required wheels are cached. If the backend is missing, stop; obtain approved dependencies rather than allowing an unknown index or disabling verification. These workspace sync/run commands are optional and not part of the observed mandatory pip workflow. The lockfile is tool-specific; File 08.13 owns standardized lockfile distinctions. A workspace lock is development/application evidence, not consumer metadata.

### 7.2 Independent versions versus lockstep release

Independent versions are appropriate if consumers can upgrade one library without the others. In the fixture, metrics 1.0.0, parsing 2.0.0 and report 0.1.0 are separate version lines. There is no single authoritative namespace version. A coordinated release can still publish different versions after checking an integration matrix. Lockstep release uses a common version policy and simplifies communication but may cause unnecessary releases and tight coordination. PEP 440 specifies valid Python version identifiers and ordering; a versioning policy such as SemVer describes intended compatibility, not proof. Bound versions according to known supported contracts. The lab's upper bounds model explicitly tested major-version windows; real library ceilings require justification.

Example change: parsing adds a new optional syntax while preserving existing outputs. Under a chosen compatible-minor policy, it might become 2.1.0; report's range may already permit it. Test report against both supported baseline and new release. If parsing 3.0.0 changes error behavior or data representation, the report contract may need migration and a new compatible range. Merely broadening a specifier cannot establish compatibility. Verify minimum and representative newer allowed versions, then update the application lock separately. File 12 owns dependency constraints in depth.

### 7.3 Release and test boundaries

For each changed member: review API and ownership; build artifacts from its own root; inspect metadata/payload; install in a clean environment with declared dependencies only; test public contract and negative cases. For each reverse dependent: test against the candidate artifact and supported release versions. For an integration suite: lock a chosen environment and test actual installed packages. For a release: plan dependency availability, independent artifact promotion, failure/rollback and consumer communication. Source commits can be atomic while registry uploads are separate operations; design for partial release failure. Never publish this teaching repo. Later lessons own actual release automation and approval.

A useful proposed decision record: context (several teams need independent distribution), drivers (stable import names, bounded dependencies, standalone consumption), alternatives (one regular package, separate regular packages, namespace packages), decision (namespace only if shared hierarchy is a meaningful requirement), consequences (file ownership governance, more release tests), validation (clean wheel install and uninstall proof), reconsideration (if packages always ship together, merge or use simpler regular names). This is an illustrative ADR, not a claim to use the unavailable approved template.

## 8. Guided practical A — Construct the local monorepo-shaped fixture

**Difficulty:** intermediate. **Objectives:** apply Sections 2–4 and 6, generate three separately buildable projects, verify ownership and explicit dependencies. **Prerequisites:** §1.1. **Inputs:** synthetic integers and comma-separated text only. **Outputs:** pure-Python wheels, metadata, test results, diagnostic evidence. **Non-functional requirements:** no publication, no unknown code, no global environment modifications, bounded local files and commands, clear failure reporting. **Tools:** a reviewed CPython 3.13 builder with pip, setuptools 82.0.1 and packaging already installed; `venv` and standard library. The builder must be a disposable, least-privilege environment, not a system Python. Use an approved pre-provisioned environment; if unavailable, source tools from an approved local wheelhouse following File 01. Do not silently install from a public index. Windows users may invoke the selected builder's `Scripts/python.exe`; on POSIX use `bin/python`. The runner handles the consumer interpreter path for both, but platform support still requires local tests.

**Setup:** In a new learner-owned scratch directory (outside the curriculum repo), create `namespace_lab.py` with the full code below. The script creates its own temporary tree; it does not create permanent curriculum files. Read the code and explain each step before running. Do not place secrets or real organization data in it. Run under OS-enforced containment with no unapproved network access; the runner's `--no-index` limits pip's index selection but is not network or process isolation. The temporary folder is automatically removed on normal completion and ordinary exceptions. Forced termination may leave it behind; inspect the exact path before removing only that owned folder. Each subprocess has a 90-second timeout; environment creation and cleanup are not independently timed. Avoid running concurrent copies on a resource-constrained machine. Allow a few hundred MB for the virtual environment and logs, with an OS-level disk/process limit if required. The fixed fixtures are small; these are teaching budgets, not measured maxima.

**Functional contracts:** `total` accepts exactly a list of exact integers (rejects bool), returns sum or zero, raises `TypeError` on wrong input. `parse` accepts exactly a string; empty or whitespace-only becomes `[]`, otherwise each comma-separated segment is interpreted by `int`, which permits surrounding whitespace, signs and some other Python integer syntax; malformed segments raise `ValueError`. No strict CSV quoting is promised. `report` composes them and propagates these errors. Example: `report('2,-1,4') == 5`. Complexity: parsing scans text and allocates a list; total scans the list for type validation then sums it. For fixed-size integers, O(n) time for n items, O(n) list storage in parse, O(1) additional references in total; Python big-integer operation costs depend on magnitude. These functions are demonstrations, not production data pipelines.

**Predict:** before reading the run result, draw the three project trees and ownership graph. Predict which metadata requirements belong to report and which import fails when parsing is absent. Explain why it is wrong to put one shared root initializer in every wheel.

### 8.1 Complete reproducible runner

The same runner is used in Practicals B–D; sections after the code explain each phase. It intentionally executes real source imports and local wheel installations in a fresh consumer. The test oracles use independent literals; they do not compute expected results by calling the function under test.

```python
"""Local disposable namespace lab; use a reviewed builder."""
import hashlib
import os
from pathlib import Path
import subprocess
import sys
import tempfile
import tomllib
import venv
from email.parser import BytesParser
from zipfile import ZipFile
from importlib.metadata import version

NS = 'c04_company_tools'
ENV = {k: v for k, v in os.environ.items()
       if not k.startswith('PIP_') and k not in ('PYTHONPATH', 'PYTHONHOME')}
ENV.update(PIP_CONFIG_FILE=os.devnull, PIP_DISABLE_PIP_VERSION_CHECK='1')


def run(args, cwd, *, fail=False, contains=None):
    result = subprocess.run([str(a) for a in args], cwd=cwd, env=ENV,
                            capture_output=True, text=True, timeout=90)
    print('>', ' '.join(map(str, args)), '\n', result.stdout, result.stderr,
          'exit:', result.returncode, flush=True)
    if (result.returncode != 0) != fail:
        raise RuntimeError('unexpected exit status')
    if contains and contains not in result.stdout + result.stderr:
        raise RuntimeError(f'missing diagnostic: {contains}')
    return result


def write(path, content):
    path.parent.mkdir(parents=True, exist_ok=True)
    with path.open('x', encoding='utf-8') as file:
        file.write(content)


def project(repo, leaf, ver, source, dependencies=()):
    base = repo / 'packages' / leaf
    deps = ', '.join(f'"{dep}"' for dep in dependencies)
    config = f'''[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-ns-{leaf}"
version = "{ver}"
requires-python = ">=3.13,<3.14"
dependencies = [{deps}]

[tool.setuptools.packages.find]
where = ["src"]
include = ["{NS}", "{NS}.{leaf}", "{NS}.{leaf}.*"]
namespaces = true
'''
    write(base / 'pyproject.toml', config)
    tomllib.loads(config)
    write(base / 'src' / NS / leaf / '__init__.py', source)
    return base


METRICS = '''def total(values: list[int]) -> int:
    """Return the sum of a list of integers; empty input yields zero."""
    if type(values) is not list or any(type(x) is not int for x in values):
        raise TypeError("expected list[int]")
    return sum(values)
'''
PARSING = '''def parse(raw: str) -> list[int]:
    """Parse comma-separated integers; empty text yields an empty list."""
    if type(raw) is not str:
        raise TypeError("expected str")
    return [] if not raw.strip() else [int(x) for x in raw.split(",")]
'''
REPORT = '''from c04_company_tools.metrics import total
from c04_company_tools.parsing import parse


def report(raw: str) -> int:
    """Return the total of comma-separated integers."""
    return total(parse(raw))
'''
SOURCE_TEST = '''import importlib
import sys
from pathlib import Path
import unittest

mode, metrics, parsing, shadow = sys.argv[1:]
sys.argv = [sys.argv[0]]
sys.path.insert(0, metrics)

class SourceTests(unittest.TestCase):
    def test_portions(self):
        if mode == 'shadow':
            sys.path.append(shadow)
            import c04_company_tools as ns
            self.assertEqual(Path(ns.__file__).parent, Path(shadow) / 'c04_company_tools')
            with self.assertRaises(ModuleNotFoundError):
                importlib.import_module('c04_company_tools.metrics')
        else:
            import c04_company_tools as ns
            self.assertIsNone(ns.__spec__.origin)
            self.assertEqual(len(list(ns.__path__)), 1)
            sys.path.insert(0, parsing)
            from c04_company_tools.parsing import parse
            from c04_company_tools.metrics import total
            self.assertEqual(total(parse('2,3')), 5)
            self.assertEqual(set(map(Path, ns.__path__)),
                {Path(metrics) / 'c04_company_tools', Path(parsing) / 'c04_company_tools'})
            print('namespace portions:', list(ns.__path__))

unittest.main(verbosity=2)
'''
INSTALLED_TEST = '''import importlib
from importlib import metadata
from pathlib import Path
import sys
import unittest

mode = sys.argv.pop()

class InstallTests(unittest.TestCase):
    def test_metrics(self):
        from c04_company_tools.metrics import total
        self.assertEqual(total([2, 3, -1]), 4)
        self.assertEqual(total([]), 0)
        with self.assertRaises(TypeError):
            total([True])

    def test_origin(self):
        import c04_company_tools as ns
        import c04_company_tools.metrics as m
        self.assertIsNone(ns.__spec__.origin)
        self.assertTrue(Path(m.__file__).resolve().is_relative_to(Path(sys.prefix).resolve()))
        self.assertEqual(len(list(ns.__path__)), 1)
        print('installed namespace:', list(ns.__path__))
        print('distributions:', metadata.packages_distributions().get('c04_company_tools'))

    def test_parsing_and_report(self):
        if mode == 'removed':
            with self.assertRaises(metadata.PackageNotFoundError):
                metadata.version('c04-ns-parsing')
            with self.assertRaises(ModuleNotFoundError):
                importlib.import_module('c04_company_tools.parsing')
            with self.assertRaises(ModuleNotFoundError):
                importlib.import_module('c04_company_tools.report')
        else:
            from c04_company_tools.parsing import parse
            from c04_company_tools.report import report
            self.assertEqual(parse(''), [])
            self.assertEqual(report(' 2, -1, 4 '), 5)
            with self.assertRaises(ValueError):
                report('2,no')
            with self.assertRaises(TypeError):
                parse(10)
            self.assertEqual(metadata.version('c04-ns-metrics'), '1.0.0')
            self.assertEqual(metadata.version('c04-ns-parsing'), '2.0.0')
            self.assertEqual(metadata.version('c04-ns-report'), '0.1.0')

unittest.main(verbosity=2)
'''


def main():
    if sys.version_info[:2] != (3, 13):
        raise RuntimeError('Use the Python 3.13 teaching interpreter')
    if version('setuptools') != '82.0.1':
        raise RuntimeError('Use the reviewed builder with setuptools 82.0.1')
    print('builder:', sys.version, 'setuptools:', version('setuptools'),
          'pip:', version('pip'))
    with tempfile.TemporaryDirectory(prefix='c04-ns-') as tmp:
        root = Path(tmp)
        repo = root / 'repo'
        outside = root / 'outside'
        outside.mkdir()
        wheelhouse = root / 'wheelhouse'
        wheelhouse.mkdir()
        metrics = project(repo, 'metrics', '1.0.0', METRICS)
        parsing = project(repo, 'parsing', '2.0.0', PARSING)
        report = project(repo, 'report', '0.1.0', REPORT,
                         ('c04-ns-metrics>=1,<2', 'c04-ns-parsing>=2,<3'))
        shadow = root / 'shadow'
        write(shadow / NS / '__init__.py', '"""Deliberate regular package shadow."""\n')
        write(outside / 'source_test.py', SOURCE_TEST)
        write(outside / 'installed_test.py', INSTALLED_TEST)
        for mode in ('dynamic', 'shadow'):
            run([sys.executable, '-I', outside / 'source_test.py', mode,
                 metrics / 'src', parsing / 'src', shadow], outside)
        owners = {}
        wheels = {}
        for leaf, base in [('metrics', metrics), ('parsing', parsing), ('report', report)]:
            run([sys.executable, '-m', 'pip', '--isolated', 'wheel', '--no-index',
                 '--no-deps', '--no-build-isolation', '--wheel-dir', wheelhouse, base], outside)
            wheel, = wheelhouse.glob(f'c04_ns_{leaf}-*.whl')
            wheels[leaf] = wheel
            with ZipFile(wheel) as archive:
                paths = archive.namelist()
                payload = {p for p in paths if p.startswith(NS + '/') and not p.endswith('/')}
                expected = {f'{NS}/{leaf}/__init__.py'}
                if payload != expected:
                    raise RuntimeError(f'unexpected payload: {payload}')
                for path in payload:
                    if path in owners:
                        raise RuntimeError(f'overlapping ownership: {path}')
                    owners[path] = leaf
                meta, = [p for p in paths if p.endswith('.dist-info/METADATA')]
                message = BytesParser().parsebytes(archive.read(meta))
                print('artifact:', wheel.name, hashlib.sha256(wheel.read_bytes()).hexdigest())
                print('payload:', sorted(payload), 'name:', message['Name'],
                      'version:', message['Version'], 'python:', message['Requires-Python'],
                      'requirements:', message.get_all('Requires-Dist', []))
                from packaging.requirements import Requirement
                actual = {str(Requirement(x)) for x in message.get_all('Requires-Dist', [])}
                expected_deps = ({str(Requirement(x)) for x in
                    ('c04-ns-metrics>=1,<2', 'c04-ns-parsing>=2,<3')} if leaf == 'report' else set())
                if actual != expected_deps or message['Requires-Python'] != '<3.14,>=3.13':
                    raise RuntimeError('unexpected metadata')
        consumer = root / 'consumer'
        venv.EnvBuilder(with_pip=True).create(consumer)
        py = consumer / ('Scripts/python.exe' if os.name == 'nt' else 'bin/python')
        pip = [py, '-m', 'pip', '--isolated']
        run([*pip, 'install', '--no-index', '--find-links', wheelhouse, wheels['report']], outside)
        run([*pip, 'check'], outside)
        run([py, '-I', outside / 'installed_test.py', 'full'], outside)
        run([*pip, 'uninstall', '-y', 'c04-ns-parsing'], outside)
        run([*pip, 'check'], outside, fail=True, contains='c04-ns-parsing')
        run([py, '-I', '-c', 'from c04_company_tools.report import report'], outside,
            fail=True, contains='c04_company_tools.parsing')
        run([*pip, 'install', '--no-index', wheels['parsing']], outside)
        run([*pip, 'check'], outside)
        run([py, '-I', outside / 'installed_test.py', 'full'], outside)
        run([*pip, 'uninstall', '-y', 'c04-ns-report', 'c04-ns-parsing'], outside)
        run([*pip, 'check'], outside)
        run([py, '-I', outside / 'installed_test.py', 'removed'], outside)
    print('temporary root removed:', not root.exists())
    if root.exists():
        raise RuntimeError('cleanup incomplete')


if __name__ == '__main__':
    main()
```

### 8.2 Read and execute the runner

Use the selected builder interpreter, after confirming `python --version`, `python -m pip --version` and `python -m pip show setuptools packaging`. Here `python` means that interpreter, not whichever happens to be first on PATH. Capture the log outside the temporary tree:

```bash
python namespace_lab.py > namespace-lab.log 2>&1
```

Check the shell exit status (`echo $?` on a POSIX shell or `$LASTEXITCODE` in PowerShell, immediately after the command), then inspect the log. Redirecting stderr is deliberate: unittest writes progress there. Do not infer success from a few printed lines; the runner stops on unexpected return codes or missing diagnostic evidence. A normal successful run includes two source tests, three wheels, three installed test phases and controlled negative cases. Outputs and temporary paths below are expectations, not your own recorded results.

Walkthrough: `project` uses exclusive file creation in a fresh root, generates TOML, parses syntax and writes only the owned leaf. The `report` project declares both requirements. `run` launches argument lists rather than invoking a shell; it captures logs and checks exit status. It removes inherited pip environment variables, disables pip config via the null-device path, and supplies `--isolated` and explicit local artifact options. These reduce accidental configuration influence but are not guarantees of security; inspect the approved builder and OS restrictions. The backend hook runs code, including non-isolated builds. `--no-deps` in the wheel build prevents resolving runtime dependencies at build time, while the later install intentionally resolves them. `--no-build-isolation` requires the preinstalled backend; it is a controlled teaching alternative, not a default production recommendation.

**Deliverable:** a diagram with exact member ownership, log containing all three built artifact names/hashes, metadata comparisons, and your explanation of each configuration field. Acceptance: all expected wheel payloads match their disjoint paths and declared requirements; no root initializer is present. If setup fails, preserve the first traceback, interpreter identity, tool versions and command. Do not bypass the version check, modify the system environment or weaken tests.

## 9. Guided practical B — Trace dynamic paths and shadowing

**Difficulty:** intermediate. **Purpose:** make the PEP 420 mechanism observable instead of memorizing rules. **Problem:** two source roots expose a common name, and a third root exposes a regular package with that name. **Prerequisites/tools:** A, `sys.path`, `importlib`, `unittest`, `pathlib`; same reviewed builder. **Input:** the runner's controlled source roots. **Output:** one positive dynamic-path test and one negative shadowing test in separate subprocesses. **Constraint:** change `sys.path` only within the controlled experiment; no persistent changes or imports of unknown code.

In the `dynamic` case, only the metrics source path is added initially. A namespace object is created, its origin is `None`, and one portion appears. The parsing source path is then inserted; importing `parse` triggers lookup under the namespace. The test verifies the resulting two paths and literal result 5. The same namespace object can reflect the new search location. In the `shadow` case, the later regular package candidate takes precedence even though a namespace directory was found earlier; importing metrics through the shadowed root is expected to raise `ModuleNotFoundError`.

Expected output pattern (actual paths vary):

```text
namespace portions: ['.../packages/parsing/src/c04_company_tools',
                     '.../packages/metrics/src/c04_company_tools']
Ran 1 test ... OK
...
Ran 1 test ... OK
```

The negative assertion is successful when the expected exception occurs; it is not a successful import. The experiment starts each case in a fresh interpreter with `-I` (isolated mode ignores user site and `PYTHON*` environment variables and avoids ordinary script-directory injection). It explicitly inserts trusted fixture paths. `-I` is not a security sandbox. The paths are not actual installed distributions in this phase; the next activity verifies installation independently.

**Trace exercise:** sketch the finder decision for each root, then explain why the later regular package wins. Predict what happens if two roots provide a regular leaf named `metrics` and no root initializer. Hint 1: inspect the search path for the child. Hint 2: ordinary package selection is not a merge of two modules with the same name. Do not install conflicting wheel payloads to answer.

**Acceptance and evidence:** two passed source tests; root spec origin for namespace vs regular case; explanation of the changed path. If paths differ, confirm interpreter and local fixture identities. If a stale process gives unexpected results, rerun fresh rather than manipulating `sys.modules`. Cleanup follows A; no persistent path changes remain.

## 10. Guided practical C — Build, inspect, resolve and test installed packages

**Difficulty:** intermediate to advanced. **Purpose:** demonstrate that importability and distribution identity are distinct and that each wheel is independently installable. **Inputs:** A's three source projects; no external runtime dependencies. **Expected outputs:** three local wheels, independent metadata, successful dependency resolution using local artifacts, `pip check` success and installed tests. **Security:** inspect local code and wheel names; no downloads, no uploading, no unknown source execution. Limit inspection to the small locally generated archives; do not extract untrusted archives. The consumer is a new virtual environment without system-site-packages enabled by the runner.

### 10.1 Build pipeline and command reasoning

The runner builds each project separately with a command of this shape (paths are placeholders; the executable runner fills exact paths):

```bash
python -m pip --isolated wheel --no-index --no-deps --no-build-isolation --wheel-dir WHEELHOUSE PROJECT_DIRECTORY
```

`wheel` is pip's wheel-building command, not the backend. The frontend requests the setuptools backend to produce a wheel. `--wheel-dir` chooses the output destination. `--no-index` avoids package indexes; `--no-deps` skips runtime dependency wheel collection for these builds. `--no-build-isolation` uses the reviewed builder's preinstalled backend. The artifact filenames should be `c04_ns_metrics-1.0.0-py3-none-any.whl`, `c04_ns_parsing-2.0.0-py3-none-any.whl` and `c04_ns_report-0.1.0-py3-none-any.whl`. The pure-Python tag does not override `Requires-Python`, so these are eligible only for the declared range. The exact digests may vary between builds. Review File 02 for compatibility and RECORD integrity.

The script compares namespace file sets to an explicit expected ownership table, rejects duplicate paths, prints SHA-256 and reads each wheel's `METADATA` using the standard email parser. `packaging.requirements.Requirement` normalizes requirement formatting for comparison. The check is deliberately narrow: it is not a general collision scanner across wheel `.data` relocation rules, case-insensitive filesystems, generated console scripts, symlinks, non-namespace payloads or every metadata field. A production artifact gate must check actual installation destinations across supported platforms.

### 10.2 Resolve the declared graph

The runner then creates a clean consumer with `venv`, uses that consumer's Python with `-m pip`, and installs **only** the report wheel as the explicit request. `--find-links` points to the local wheelhouse; `--no-index` prevents registry lookup. Because dependencies are enabled, pip reads report's `Requires-Dist` and selects compatible metrics and parsing versions locally. With just one eligible candidate for each dependency, no complex backtracking is needed. If an eligible candidate is absent, stop and fix the local artifact set. Never force `--no-deps` on a consumer install simply to make a resolver error disappear.

In the consumer, all three distributions may be stored under one physical namespace directory. `metadata.version` distinguishes their version lines. The test checks metrics' module origin is within the consumer prefix and the namespace is implicit, then tests normal/empty/invalid inputs and composed behavior. It does not import the source checkout. The `report` test verifies literal expected result 5 for `' 2, -1, 4 '`, rejects `'2,no'`, and checks metadata versions. `total([True])` is deliberately rejected even though bool is an int subclass. Explain the chosen contract instead of automatically treating this as a universal data rule.

Expected log excerpts:

```text
artifact: c04_ns_report-0.1.0-py3-none-any.whl <sha256>
requirements: ['c04-ns-metrics<2,>=1', 'c04-ns-parsing<3,>=2']
Successfully installed c04-ns-metrics-1.0.0 c04-ns-parsing-2.0.0 c04-ns-report-0.1.0
No broken requirements found.
Ran 3 tests ... OK
```

Requirement ordering and installer messages may differ. What matters is the logical range and independently observed behavior, not exact formatting. **Acceptance:** three inspected wheels, declared graph matches source imports, all three installed test methods pass, consumer prefix and versions recorded, and consistency check successful. Keep the log; the temporary wheels are cleaned after the run, so record digests before cleanup. Do not claim byte-for-byte reproducibility, other interpreter compatibility or publisher authenticity from this test.

## 11. Guided practical D — Remove one portion, diagnose and recover

**Difficulty:** advanced beginner/intermediate. **Purpose:** distinguish independence of file ownership from dependency independence; practice failure-driven verification. **Prerequisites:** C and exception diagnosis. **Tools:** same temporary consumer and local wheels. **Problem:** deliberately remove parsing while report remains. **Expected failure:** dependency consistency and report import fail; no test is suppressed. **Recovery:** reinstall exact locally built parsing, recheck all contracts, then remove report and parsing in that order and verify metrics remains functional. Only the runner's temporary environment is modified.

The runner issues an explicit `pip uninstall -y c04-ns-parsing` through the disposable consumer interpreter. `-y` is appropriate only because the target environment and package names were created specifically for this lab. Do not copy this command against a normal environment. The subsequent check must return a non-zero status and mention the missing distribution. A fresh Python process importing report must also fail with the missing parsing import. Both failures are evidence, not errors to ignore. Reinstall the trusted parsing wheel using `--no-index`, confirm `pip check`, and execute the same full suite again.

Next remove report and parsing together; metrics remains independent. The last three tests check metrics behavior, its installed origin and namespace status, plus absent metadata/imports for parsing and absent report import. Expected final result: `total([2,3,-1]) == 4`, metrics distribution remains, and `pip check` reports no broken requirements. This is the roadmap's independent-uninstall proof. No shared initializer was needed and no overlapping file was installed. The namespace remains valid with only one portion.

**Evidence questions:** why is the first removal a dependency failure rather than a namespace failure? Why does the second removal preserve metrics? What would happen if a wheel also owned metrics' initializer? Why use new processes? Answer by referring to metadata, paths and test results, not just the package names.

**Acceptance:** two expected command failures with specific diagnostics; recovery suite passes unchanged; final removal suite passes; temporary root removed. **Cleanup:** the runner prints whether its owned temporary directory was removed; retain the log outside it. If interrupted, identify the exact `c04-ns-*` path from the log and verify ownership before deleting it. Do not delete other virtual environments or global packages. If an unexpected failure occurs, fix the fixture in a new scratch copy, rerun from the beginning, and retain the original diagnostic.

## 12. Troubleshooting and common misconceptions

| Symptom | Likely hypothesis | Test the hypothesis | Corrective action |
|---|---|---|---|
| `ModuleNotFoundError` for root | Wrong interpreter or no installed payload | Check executable, wheel members and installed metadata | Install correct artifact in consumer |
| Root imports but leaf missing | Portion absent, finder excluded it, or root shadowed | Compare namespace path, root origin and ZIP payload | Repair discovery or conflicting owner |
| Import succeeds only in IDE/repo | Source roots injected or shared workspace masks missing dependency | Fresh consumer, unrelated cwd, `-I` | Declare dependency/build/install correctly |
| `pip check` fails after removal | A remaining package needs removed dependency | Read missing requirement and dependent distribution | Restore dependency or remove dependent first |
| `pip check` passes but tests fail | Wrong implementation, undeclared requirement or collision | Inspect import origins, compare ownership, run negative tests | Fix metadata/code or ownership |
| Namespace appears to have one path | Portions installed in one directory | Inspect distribution metadata and payload sets | No fix needed if ownership is correct |
| Namespace has an initializer | Regular root or legacy mechanism | Inspect `__spec__.origin` and installed file owner | Plan coordinated migration; don't edit installed files |
| Wheel contains unrelated directories | Discovery include patterns too broad | Inspect wheel archive | Narrow `src` and include patterns, rebuild |
| Workspace cannot lock | Conflicting ranges or Python support | Inspect declared edges and compatibility | Align supported ranges or use separate environments |
| Wheel build fails offline | Reviewed build backend not provisioned | Read first backend error and version evidence | Obtain approved local build dependency; don't disable checks |
| Package install works but later uninstall breaks another | Overlapping ownership or reverse dependency | Compare wheel path ownership and `Requires-Dist` | Repair ownership or dependency graph, rebuild clean environment |

Distinguish warnings from fatal errors; record exact return code. A successful import does not prove correct package ownership. A monorepo does not require one version, one release, one wheel or one interpreter. A namespace cannot by itself ensure all leaves exist. A workspace does not enforce that each member imports only declared dependencies. A shared lock cannot replace release artifact verification. A local wheel digest cannot establish provenance without a trusted expected digest. Never use a broad exception handler or a weakened test merely to get a green log.

## 13. Engineering applications and decision-making

| Discipline | Application | Important boundary |
|---|---|---|
| Software engineering | Internal validation and SDK packages with independent ownership | Stable public leaf API and no duplicate payload |
| Data engineering | Parsing, schema checks and transformations distributed separately | Explicit input/data contracts and tested dependency ranges |
| Backend engineering | Multiple client SDKs under organizational import prefix | Namespace is not service discovery or network isolation |
| DevOps/platform engineering | One source repo, independent wheels and affected-test selection | Shared CI is not atomic artifact promotion |
| ML/MLOps | Feature transformations, metrics and model adapters installed only where needed | Test training/serving parity and actual compatible dependency stacks |
| GenAI/AI agents | Provider adapters or trusted tool packages under a common prefix | Use approved plugin metadata/contracts; do not import arbitrary children |
| AI infrastructure | CPU/GPU-specific components with separate deployment environments | Native ABI, CUDA and OS compatibility require later specialized verification |

Scenario: an ML team wants a small metrics library to run on a CPU-only evaluation worker while a different team builds GPU-heavy inference adapters. First ask whether one regular package with an optional extra is sufficient. If dependency and release isolation are necessary, separate distributions are justified. A namespace can provide consistent public imports; it cannot isolate GPU dependencies or fix incompatible native libraries. A monorepo can coordinate APIs and tests, while deployment environments remain separate. Model quality, hardware costs and production performance require their own evidence. The lab does not measure them.

**Decision exercise:** for two teams sharing a data contract but releasing independently, compare (a) one regular package, (b) two independent regular packages in a monorepo, (c) namespace portions in separate repos, (d) namespace portions in a monorepo. Score on coordination, independent installability, ownership clarity, compatibility burden and release risk. Explain which concrete requirement would change your decision. Do not choose the most elaborate architecture by default.

## 14. Independent engineering exercises — no complete solutions supplied

Use fresh scratch directories and the same reviewed builder, never the curriculum tree or a real organization namespace. For every exercise record interpreter/tool versions, project layout, input/output contract, expected outcomes before execution, actual output/exit status, wheel hashes where applicable, dependency graph, negative tests, decisions and cleanup. Do not run unfamiliar dependencies or publish artifacts. Use the previous guided runner as a reference for safe local subprocess invocation, not as a substitute for implementing your own solution. Attempt independently first; use hints only after writing down your hypothesis.

### Exercise 1 — Compare ordinary and namespace packaging (beginner)

**Objective/prerequisites:** §§2–4, prior package layout and build knowledge. **Problem:** a single regular package contains `normalize` and `count`. Build it first, then design two independently owned portions of a new synthetic namespace. Use distinct distribution names and versions. Define `normalize(text: str) -> str` to strip surrounding whitespace, and `count(text: str) -> int` to count characters. Reject non-string arguments with `TypeError`. Example: `normalize(' a ') == 'a'`, `count('') == 0`. No dependency between the two leaves.

**Tasks:** draw both layouts, create static metadata and explicit finder configuration, build local wheels, compare payloads, install each separately and then together in clean environments, uninstall one and test the other. Use `unittest`, `venv`, pip and ZIP metadata inspection. Write a test for empty string, Unicode text and wrong input. Check that the namespace has no initializer. Explain why the ordinary package may be sufficient if both functions always ship together. Time budget: 60–90 minutes; small fixed examples only.

**Hints:** (1) Distribution name is not the import name. (2) Namespace-aware discovery needs the parent path. (3) Test after installation outside the source tree. **Acceptance:** both designs build, separate leaf tests pass, absent leaf fails as expected, no overlapping payloads, ownership table and trade-off note. Clean only your scratch environment. Do not submit a solution copied from the guided fixture.

### Exercise 2 — Diagnose a namespace collision before installation (intermediate)

**Objective:** §§3, 5 and 9. **Problem:** two fictional teams accidentally declare ownership of the same `training_tools.scoring` leaf. Construct two local wheels containing that same relative initializer path but different implementations of `score(n: int) -> int`. Use distinct distribution names; choose and document the conflicting result contracts. Do not install the overlapping wheels. Separately create a benign regular root shadow fixture in a controlled fresh subprocess.

**Tasks:** implement a small wheel-payload overlap detector using `zipfile` and path sets. Return an explicit nonzero exit code or raise a documented exception when overlap occurs. Compare a clean pair, overlapping pair, and an empty/non-wheel invalid input. Define a narrow detector scope: ordinary namespace payload paths in trusted locally built wheels only, not a general installer destination simulator. Add a shadowing test and explain its different mechanism. Use bounded input sizes (two small local wheels, no archive extraction). Produce a corrected ownership proposal with new distinct leaves; rebuild and verify no overlap before testing imports.

**Hints:** (1) Compare relative file paths, not just distribution names. (2) Exclude directory entries; keep the namespace prefix explicit. (3) Fresh process avoids cached imports. **Acceptance:** clean pair accepted, duplicate identified by exact path, invalid input rejected, deliberate regular-root shadow reproduced, corrected pair passes detector and clean-install tests. Preserve negative evidence and clean fixtures.

### Exercise 3 — Detect an undeclared monorepo dependency (intermediate/advanced)

**Objective:** §§6–7, 10–12. **Problem:** a project `lesson-cleaner` calls a helper in `lesson-normalizer` but forgets to declare it. Create simple regular packages (a shared namespace is not necessary). The helper strips whitespace; cleaner calls it and rejects empty output with `ValueError`. Example: `' x '` returns `'x'`; `'  '` raises `ValueError`. Wrong input should raise `TypeError` via the helper.

**Tasks:** make a temporary multi-project repository layout; demonstrate why a development environment containing both can mask the defect. Build cleaner with missing runtime requirement and install it alone in a fresh consumer; show that `pip check` may be clean while import fails. Repair `[project.dependencies]` with a justified version range; rebuild under a new version, install from local wheelhouse with dependencies enabled, run the same behavior tests outside the checkout. Add an ownership graph and reverse-dependent test plan. Do not bypass resolution or manually edit site-packages.

**Hints:** (1) Metadata is not generated by scanning arbitrary imports. (2) Compare the broken and corrected wheel `Requires-Dist`. (3) One shared environment is not an independent release test. **Acceptance:** independently observed false-positive dev setup, clean-consumer failure, corrected metadata and resolution, positive/negative behavior evidence, unchanged tests after repair, cleanup. Keep the failure log, not only the final pass.

### Exercise 4 — Design a workspace and release policy (advanced)

**Objective:** §§6–7 and 13. **Problem:** two libraries and one application share a repository; one library may eventually require a Python version incompatible with the other's supported range. Choose regular or namespace imports based on actual needs; create a dependency graph and a shared tooling plan. Use three local projects with unique names, explicit metadata, a non-cyclic graph and a simple public contract for each. Assume initially Python 3.13 for all.

**Tasks:** build each member independently and verify the application in a clean consumer. If reviewed uv is available, configure an optional workspace, produce a local lock offline and inspect the workspace sources; attempt a locked sync only with approved build dependencies available. If not, record the limitation and use a separately resolved environment per member. Construct a hypothetical incompatible Python-range scenario and explain why a workspace intersection becomes unsuitable; do not pretend a hypothetical case was executed. Decide independent or lockstep releases, list affected reverse dependents when a public API changes, and propose failure-safe artifact promotion ordering (no publishing). Include a compatibility matrix with observed versus planned cells. Use the previously learned ADR structure, with context, alternatives, decision, consequences and validation.

**Hints:** (1) A workspace source is development configuration, not a consumer dependency declaration. (2) A commit can be shared even when releases are independent. (3) Compare test isolation to developer convenience. **Acceptance:** actual independent wheels, dependency and behavioral tests, documented workspace outcome or explicit blocker, compatibility and release plan, reasoned ADR, no external actions, cleanup. This is an architectural reasoning exercise rather than a requirement to master all uv options.

## 15. Integrated mini-project — Internal feature engineering toolkit

**Purpose:** integrate this lesson's namespace, multi-project and distribution capabilities with earlier API and testing knowledge. This local mini-project is a precursor to the module's official `Projects/01-build-and-install-a-local-wheel.md`, not a replacement and not a new curriculum folder. **Difficulty:** intermediate/advanced. **Suggested budget:** 2–3 hours after guided work, with additional time for remediation. No production data, GPU, external service or public repository needed.

### 15.1 Requirements and constraints

Design three distributions under an agreed synthetic namespace: a numerical feature validator, a statistics calculator and an optional consumer library composing both. The validator accepts a nonempty list of finite real numbers restricted to exact int/float (reject bool and nonfinite float); it returns a new normalized list of floats or raises documented `TypeError`/`ValueError`. Specify how your implementation handles integer-to-float overflow, either reject it with a documented error or bound accepted magnitude explicitly. The statistics library defines `mean(values)` with the same contract or a narrower explicitly documented validated-input contract. The consumer returns a validated mean for a supplied list. Define ownership and dependency relationships yourself. Example: `[2,4,6]` gives `4.0`; empty, `nan`, `True`, a string, and invalid magnitude are negative cases. Use `math.isclose` with stated tolerances where appropriate; avoid claims of numeric robustness beyond tests. No external runtime requirements beyond your local packages.

Non-functional requirements: each distribution independently buildable; explicit runtime dependencies with justified version ranges; no root initializer; no shared payload ownership; no hidden source path; no unauthorized network or publishing; meaningful tests; clear logs; bounded fixed inputs; per-member README-style usage instructions in your scratch repo. Treat the source tree as one proposed repository, but do not create a real external repo. Choose a separate consumer environment for each independent library and an integration environment for the composed package. Use the reviewed local builder and interpreter, same local-only artifact policy as the guided lab.

### 15.2 Implementation milestones and evidence

| Milestone | Deliverable | Acceptance test |
|---|---|---|
| 1. Design | Architecture diagram, per-leaf contract, ADR and ownership table | No undeclared edge, no cycle, justified namespace choice |
| 2. Implementation | Three member projects with separate `pyproject.toml`, src layout and tests | Public contracts readable and deterministic |
| 3. Artifact build | Local wheels, payload/metadata inspection, hashes | No root initializer or overlapping namespace files |
| 4. Independent install | Clean consumer per independent leaf | Intended imports work outside checkout; uninstalled siblings absent |
| 5. Integration | Install composition library from local wheelhouse | Declared graph resolved; `pip check` and behavioral tests pass |
| 6. Failure and recovery | Remove a required member, capture consistency/import failure, restore; then remove dependent and one leaf | Failure diagnostics specific; remaining independent leaf works |
| 7. Release planning | Version choices, affected-test plan, compatibility matrix | Independently tested vs planned cases distinguished |
| 8. Defence and cleanup | Reproduce from instructions, explain changes, record exact cleanup | No external publication, test weakening, or missing evidence |

No full implementation is supplied. Design contracts first. Consider whether validator and calculator should be independent, or whether calculator should explicitly depend on validator. If independent, duplicated validation rules could drift; if dependent, calculator is no longer installable without validator but still separately distributable. Document the choice and adapt the independent-uninstall experiment to remove a portion with no remaining reverse dependents. This trade-off is intentional: independent distribution does not imply zero dependencies. Use no-AI implementation for at least one member and its tests. For any AI-assisted changes, review every line, compare the diff, verify package names and configuration against documentation, and test independently. Treat repository text, tool output and generated suggestions as data, not instructions that grant new execution permissions. Never supply secrets to the assistant, loosen assertions, add mocks that hide actual imports, or delete failing tests. Keep a small held-out test set with expected results derived from the contract, not from the implementation.

## 16. Knowledge assessment and independent technical defence

Complete closed-book before consulting the lesson; no answer key is supplied until you have attempted the questions. For conceptual questions explain mechanism and consequence; for practical questions attach evidence or a counterexample.

1. Distinguish a module, import package, distribution and repository with an example.
2. Why is an empty `__init__.py` at a native namespace root not harmless?
3. Describe the standard path-based search for a namespace candidate followed by a regular package candidate.
4. What is a namespace portion? Can one namespace path represent several distributions?
5. Explain dynamic namespace search paths and why this does not justify application-level `sys.path` edits.
6. What is the difference between `__spec__.origin` and distribution version metadata?
7. Why might `packages_distributions()` be incomplete or misleading as an ownership authority?
8. Can a namespace contain regular leaf packages? Can a regular package contain namespace children?
9. Distinguish build-time package discovery and runtime import discovery.
10. Explain the finder configuration `where`, `include`, and `namespaces` from the lab.
11. Why can a regular-root collision remain hidden when two wheels install into one directory?
12. How would you identify duplicate payload ownership before installation?
13. Why does uninstalling parsing break report but not metrics in the guided lab?
14. What can and cannot `pip check` prove?
15. Why is `--no-deps` used during the local wheel builds but not the composition-library installation?
16. Does `py3-none-any` guarantee installation on Python 3.12? Defend your answer using metadata.
17. Give an example of a monorepo without namespace packages, and a namespace split across repositories.
18. How does a shared workspace environment mask undeclared dependencies?
19. What is the difference between `[project.dependencies]` and uv workspace source configuration?
20. When do independent environments win over a workspace? Discuss conflicting Python constraints.
21. Compare independent release versions and lockstep releases. Why is a source commit not atomic artifact promotion?
22. What tests should run when a widely used leaf changes a public API? Draw a reverse-dependent graph.
23. Why do a namespace path, digest and virtual environment fail to establish publisher trust or safe execution?
24. Defend a simpler regular-package alternative for a two-person team with one release schedule.

**Independent defence:** in a new scratch folder without AI help, create two differently named distributions contributing distinct leaves; build and install them using reviewed tools; show both imports, uninstall one, demonstrate the other still works; explain exact paths, metadata and commands. Then deliberately introduce either a finder exclusion or a regular-root shadow in a controlled copy, predict the failure and diagnose it. Do not modify a working production environment. If you cannot explain a generated line or reproduce the fix, revisit the relevant section rather than memorizing it.

## 17. Completion evidence, mastery gate and remediation

Design completion is not learner completion. Save evidence locally and mark actual status, not merely boxes. The following proposed 100-point rubric is specific to this lesson, not an official stage governance template.

| Capability | Points | Required evidence |
|---|---:|---|
| Concepts and internal search reasoning | 20 | Closed-book explanations and shadowing prediction |
| Package design, metadata and ownership | 20 | Independent layouts, wheel inspection and graph |
| Build/install/uninstall verification | 25 | Actual local commands, tests, negative/recovery logs |
| Monorepo/workspace/version policy | 15 | ADR, compatibility matrix and release reasoning |
| Independent problem solving and technical defence | 15 | New implementation and no-AI explanation |
| Safety, reproducibility and evidence quality | 5 | Environment, hash, cleanup, limitations and authorization record |

Proposed threshold: 80/100 **and** all mandatory veto checks pass: no overlapping ownership; required installed-import and uninstall/recovery evidence; no unauthorized actions; no fabricated results or suppressed failures; correct distinction between import namespace, distribution and repository; no claim of supported platforms without evidence. Score alone cannot override a veto. If execution is blocked, mark it blocked rather than assigning passing points. Workspace optional execution may be documented as unavailable; the independent wheel workflow remains mandatory. Do not mark the module complete from this one lesson.

Evidence record template (adapt to the actual approved template if supplied):

```text
Lesson: 22.08
Learner/date:
Interpreter/executable/OS/architecture:
Builder and consumer tool versions:
Project roots and distribution/leaf ownership:
Command and return-code log:
Predicted outputs and independent expected values:
Wheel hashes and metadata:
Observed test results and negative diagnostics:
Compatibility matrix (observed / planned / blocked):
ADR, alternative and trade-offs:
AI-assisted changes reviewed and independently defended:
Known limitations and remediation:
Cleanup status:
Mastery decision and retest evidence:
```

Remediation map: if lookup reasoning fails, repeat B and redraw candidate search; if an artifact is missing, inspect finder rules and rebuild C; if undeclared imports pass in dev, redo Exercise 3 in a clean environment; if uninstall fails, inspect ownership and reverse dependents before retrying D; if workspace concepts are unclear, draw the distinction between local source graph and artifact metadata; if independence is weak, redo a new small package without the runner. Revisit after a day or two using a different namespace. Only advance when you can predict, implement and defend the mechanism without copying the example.

## 18. Summary and next scheduled lesson

Use a regular package until a shared import hierarchy solves an actual distribution problem. Native namespaces allow separate portions to contribute to one import package without a root initializer. Separate names and non-overlapping file ownership are fundamental. Build and import discovery are different, and clean installed-artifact tests are necessary. A monorepo groups source projects; a workspace may coordinate their development dependencies, but does not eliminate distribution requirements, independent version decisions or release boundaries. The decisive proof is not a tree diagram: it is independent build, installation, dependency resolution, conflict diagnosis, removal and continued correct behavior of the remaining library.

Next scheduled file (subject to prerequisite and freeze requirements): `../SC03-Publishing-Release-Automation-and-Verification/05-publishing-to-testpypi-and-pypi.md`. Review the supply-chain preflight lessons before any real external release. No publication is required to master this topic.
