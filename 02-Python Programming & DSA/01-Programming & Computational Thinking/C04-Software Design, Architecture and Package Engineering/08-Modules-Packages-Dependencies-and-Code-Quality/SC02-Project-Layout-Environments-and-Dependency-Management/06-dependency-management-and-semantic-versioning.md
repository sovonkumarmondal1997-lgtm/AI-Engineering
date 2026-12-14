# Dependency Management and Semantic Versioning

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Subcategory:** `SC02-Project-Layout-Environments-and-Dependency-Management/`  
**File:** `06-dependency-management-and-semantic-versioning.md`  
**Sequence:** Category 06/77; Module 06/19  
**Teaching baseline:** CPython 3.13, packaging 25.0 and uv 0.10.0 for the local demonstrations. These are reproducible teaching versions, not recommendations to use old versions in production.

## 1. Purpose and learning objectives

A Python project can work perfectly on your computer and fail on a colleague's computer because the two projects have different versions of a library. A seemingly harmless dependency update can change an inference result, break an API client or make an application impossible to install. Dependency management is the engineering discipline of declaring what software needs, choosing a compatible combination, controlling changes to that combination and verifying the actual behavior of the resulting system.

File 05 introduced the project manifest, resolver and lockfile. This lesson explains **how to reason about the choices that a resolver makes and how to decide which choices your software should permit**. You will learn the difference between a versioning promise and a mechanically checked version constraint, then observe a real resolution conflict and a separate behavioral regression in a locally constructed Python dependency graph.

After this lesson you should independently be able to:

1. Classify direct, transitive, runtime, development and build dependencies.
2. Draw a version-labelled dependency graph and determine whether a finite candidate set satisfies all active requirements.
3. Distinguish requirements, constraints, pins, ranges, lockfiles and installed environments.
4. Explain Semantic Versioning (SemVer) and classify changes to a documented public API.
5. Parse, compare and match Python package versions with PEP 440-aware tooling.
6. Recognize final, pre-, post-, development and local releases and reason about their effect on candidate selection.
7. Diagnose incompatible requirements without forcing an invalid resolution.
8. Select appropriate library and application dependency policies and document upgrade and rollback decisions.
9. Independently test both declared compatibility and actual behavioral compatibility after an update.
10. Explain the security, platform and reproducibility limits of dependency management in software and AI systems.

## 2. Prerequisites, progression and scope

| Prior knowledge | Readiness check | Remediation |
|---|---|---|
| Files 01–03 (SC01) | Explain why a successful import does not tell you how the distribution was installed. | Revisit module metadata and execution context. |
| [File 04](04-project-layout-and-package-structure.md) | Distinguish import name, distribution name, wheel and project root. | Repeat the local installed-package example. |
| [File 05](05-pyproject-lock-files-and-uv.md) | Explain `pyproject.toml`, `uv.lock`, `uv lock` and `uv sync --locked`. | Repeat the local locking exercise. |
| C01 Modules 02–05 | Write functions, loops, collections and independent expected values. | Review function contracts and collection processing. |
| C02 Modules 06–07 | Interpret exceptions, stdout, stderr and exit codes. | Review validation and CLI diagnostics. |
| Computer Fundamentals | Navigate a disposable directory; select and identify a Python interpreter. | Review shell, filesystem and process fundamentals. |

You do not need advanced OOP, graph algorithms, GPU libraries, Docker or a cloud account. A dependency graph here is simply a collection of labelled relationships. Study §§3–8 first, predict the outcomes in Lab A, complete Labs B–D, and attempt the independent exercises and integrated project. Record evidence, revisit mistakes and repeat a new problem after 1–2 days. Allow roughly 6–9 hours including the exercises; adapt to your pace.

**Scope boundaries:** File 08 owns comprehensive environment creation and installation workflows; File 13 owns detailed extras, dependency groups, markers and standardized lockfile formats; Module 09 owns systematic test engineering; Module 16 owns deeper public API, deprecation and architecture policy; Module 22 owns binary compatibility, release and supply-chain engineering; Module 23 owns advanced code review and AI-assisted verification. This lesson introduces those ideas only as necessary to reason about dependencies. The labs are temporary local files, not new curriculum directories.

## 3. Dependencies from first principles

### 3.1 Why dependencies exist

Imagine an inference application that must transform raw features, call a model and serialize the result. You could write every operation yourself, but a suitable library may already provide a well-tested implementation. Reusing it saves work while introducing an obligation: your software now depends on the library's availability and behavior.

A **software dependency** is a component another component needs in order to build, run, test or otherwise perform a required task. At the Python distribution level, dependencies are expressed through package metadata. At the architectural level, a dependency can also be an interpreter, system library, executable, database service, model file or API contract. A Python package resolver only manages the subset of these relationships represented by its input and metadata.

```text
Your application
   | requires a feature transformer
   v
Feature transformer distribution
   | requires a numeric helper
   v
Numeric helper distribution
   | runs on a compatible Python interpreter
   v
Python + operating system
```

The arrows indicate a requirement, not necessarily the order in which functions execute. A source import and a distribution requirement are related but not identical. One distribution can provide several importable modules, and its distribution name may contain hyphens where the import name contains underscores. `import json` uses a standard-library module; it does not require adding a distribution called `json`. Conversely, if your own code imports a third-party module, normally declare the distribution it depends on explicitly, rather than relying on another package to happen to install it.

A dependency may save development effort but increases the number of things you need to trust, update, understand and test. Before adding one, ask whether its functionality is actually needed, whether the standard library suffices, how maintained it is, and whether it introduces native binaries, large downloads or new security exposure. Do not reimplement a difficult security or numerical primitive merely to avoid a dependency.

### 3.2 Direct and transitive dependencies

Suppose an application `reporter` declares `feature-kit` and `format-kit`. `feature-kit` in turn declares `numeric-core`. The application has two direct dependencies and at least one transitive dependency.

```text
reporter
  +--> feature-kit --> numeric-core
  +--> format-kit  --> numeric-core
```

Here both branches share one dependency. The graph has four distinct nodes and four directed edges. Count nodes by identity, not by the number of times they occur in a tree drawing. If the application also declares `numeric-core`, that package is both direct and reachable transitively. Removing a direct declaration does not necessarily uninstall it: another installed requirement may still need it. Adding a direct declaration when your own code depends on it makes the ownership of the requirement explicit.

A package's transitive dependencies can change between releases without the top-level application code changing. That is why a list of top-level requirements is not enough to describe an entire installed environment.

### 3.3 Dependency roles and scope

| Role | Why needed | Representative declaration or location | Runtime application image? |
|---|---|---|---|
| Runtime | Needed for normal application or library behavior | `[project].dependencies` | Usually yes |
| Development | Needed for local editing, testing or quality checks | `[dependency-groups]` in a supported project workflow | Usually no |
| Build | Needed to create distribution artifacts | `[build-system].requires` | Not necessarily |
| Optional runtime | Needed for a feature the consumer selects | `[project.optional-dependencies]` | Only when selected or otherwise required |
| External/system | Driver, OS library, executable, service, model artifact | Separate infrastructure/environment declaration | Depends on system |

A package may serve different roles in different projects. `packaging` is a runtime dependency if your application compares versions as part of its operation, but a development dependency if only a release-checking script uses it. Do not put a tool in a runtime requirements list merely because you used it while building code.

Illustrative TOML only; do not install these named distributions as part of the mandatory lab:

```toml
[build-system]
requires = ["setuptools>=78"]
build-backend = "setuptools.build_meta"

[project]
name = "example-analysis"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = ["packaging>=25,<26"]

[dependency-groups]
dev = ["ruff"]
```

`requires-python` specifies the compatible interpreter range; it is not a request to install a distribution called Python. The `dev` group is local workflow metadata rather than a consumer-facing extra. The selected versions in the example are illustrative and not a statement of the current secure versions. Detailed group/extra semantics belong to File 13. A build backend's dependencies and the application's runtime dependencies belong to different phases and may need separate evidence.

## 4. Requirements, constraints and the dependency graph

### 4.1 Read a requirement string

A typical requirement is `numeric-core>=1.2,<2`. The name identifies a distribution and the comma-separated clauses restrict its acceptable version. In this example both comparisons must be satisfied. A marker can make a requirement conditional on the environment; File 13 teaches its full syntax. A direct URL reference is another form of requirement; it also raises source-identity and provenance questions.

| Concept | Example | What it means |
|---|---|---|
| Requirement | `numeric-core>=1.2,<2` | Request the package subject to these conditions. |
| Range | `>=1.2,<2` | Multiple versions may qualify. |
| Pin | `==1.5.0` | Narrow the version match to a particular release (see local-version nuance in §7). |
| Exclusion | `!=1.5.1` | Disallow a known problematic release. |
| Additional constraint | `numeric-core<1.6` in a constraint file | Narrow an already-required package; does not by itself request installation. |
| Resolved version | `1.5.0` | One selected candidate for an applicable environment. |
| Lockfile | `uv.lock` | Records selected resolution and associated source/environment details. |
| Installed version | Metadata reports `1.5.0` | What the chosen interpreter's environment actually contains. |

In ordinary conversation engineers call any version restriction a constraint. In pip/uv's narrower tool terminology, an additional constraint limits the resolution without itself adding an otherwise absent dependency. That distinction matters when debugging why a package is or is not installed.

A pin in metadata is not a cryptographic artifact identifier. Two builds of a distribution may share a public version identifier, and different platform artifacts may implement that version differently. Review source locations, artifact identities and integrity information as well.

### 4.2 Draw the graph before attempting a repair

Consider an application needing two adapter packages at fixed versions. Suppose the metadata says:

```text
application
  +--> adapter-a==1.0.0 --> core>=2
  +--> adapter-b==1.0.0 --> core<2
```

For one ordinary Python environment, the selected `core` must satisfy both active requirements. In set notation, if `A` and `B` are the candidate sets permitted by the two adapters, the solution must be in `A ∩ B`. For the finite final releases below:

| Available core | A: >=2 | B: <2 | Both? |
|---|---|---|---|
| 1.5 | no | yes | no |
| 1.9 | no | yes | no |
| 2.0 | yes | no | no |
| 2.1 | yes | no | no |

There is no common version. Installing `core==2.0` by force does not make B's metadata or behavior compatible. Installing `core==1.9` instead breaks A's declared requirement. Python's ordinary import mechanism does not automatically choose one version of an import name for A and another for B within the same environment. Different processes or environments can deliberately isolate genuinely incompatible dependency sets, at a cost in coordination and data interchange. Do not attempt that architecture merely to avoid an easy compatible upgrade.

The graph above assumes the edges are simultaneously active for one environment. If one requirement applies only on Windows and the other only on Linux, a cross-platform lock might legitimately represent different selections for disjoint conditions. It is not a contradiction to find several records for a distribution in a universal lock. Evaluate active requirements for the target environment.

### 4.3 What resolution actually involves

A resolver reasons about candidates, not just a sorted version list. For each needed distribution it may inspect available releases, `Requires-Python`, dependency metadata, platform conditions, artifact availability and policy. It combines constraints as dependencies are discovered. Selecting a different release can change the dependency graph itself. A choice that looks good early may make a later requirement impossible; the resolver must reconsider that choice or report failure.

```text
root requirements + environment targets + candidate sources + policy
                              |
                              v
                select possible release candidates
                              |
                              v
                read candidate dependency metadata
                              |
                              v
               combine active requirements / constraints
                      |                     |
                 compatible?          conflict found
                      |                     |
                      v                     v
              continue/solution      try alternative or fail
                              |
                              v
                   lock selected resolution
                              |
                              v
                install artifacts into environment
                              |
                              v
                  test actual program behavior
```

This is a conceptual model, not the exact internal algorithm of uv or pip. Tools may use backtracking, incompatibility reasoning, candidate preferences and caches. They also differ in how they treat prereleases, unavailable metadata and existing locks. Do not assume the resolver installs the newest release of every dependency; selections must be mutually compatible, and a previous lock can be preferred. A resolver cannot infer whether a function's rounding policy changed or whether a model is suitable for a business decision.

### 4.4 Cost and complexity intuition

If there are `n` packages with up to `k` candidates each, a naive enumeration could examine up to `k ** n` combinations before eliminating incompatible choices. For five packages with three candidates each, that is 243 combinations; for ten, 59,049. This is an illustration of search-space growth, not a complexity bound for a particular resolver. Graph metadata can be candidate-dependent. Good resolvers avoid much unnecessary exploration; downloading metadata and building source distributions can dominate actual time. A graph walk over a fixed adjacency list takes time proportional to vertices plus edges when each is visited once, but resolving unknown candidate versions is more than a graph walk.

Tighter, justified constraints can reduce search work but may also eliminate useful solutions. Arbitrary pins can create maintenance burden and conflict. Broad ranges give flexibility but may expose untested behavior. Prefer constraints justified by real support or release requirements rather than attempts to tune a resolver blindly.

## 5. Semantic Versioning (SemVer)

### 5.1 A compatibility policy, not just three numbers

Software users need to know whether changing a version will require changing their own code. SemVer 2.0.0 is a policy for communicating changes to a declared public API. In the normal stable series, a compatible fix increments the patch component, compatible new functionality increments the minor component, and incompatible API changes require incrementing the major component. Lower components reset when a higher component advances. The public API must be sufficiently clear for compatibility to be evaluated.

```text
          2 . 7 . 4
          |   |   |
        major minor patch
```

Starting from `2.7.4`, examples of the *next version* for separate hypothetical changes are `2.7.5`, `2.8.0`, and `3.0.0`. This is not a prediction of actual releases. A release can contain more than one kind of change; the highest required increment wins. A compatible deprecation of public functionality calls for a minor increment under SemVer. A release labelled `0.y.z` is initial development, where stable compatibility is not promised by SemVer alone. Some projects make additional promises in their own policies. A project's `1.0.0` establishes its stable public API.

A release identifier may include prerelease information such as `2.8.0-rc.1`, and build metadata such as `2.8.0+build.7`. A prerelease sorts before its corresponding normal version under SemVer. Build metadata does not change SemVer precedence. Do not infer PEP 440's behavior from this last rule; its local version segment has different semantics.

### 5.2 What counts as a breaking change?

A public API is the interface that consumers are invited to depend on. It can include function names and import paths, arguments, return types and meanings, documented errors, accepted configuration and observable behavior. Merely keeping a signature unchanged does not guarantee compatibility.

Assume the stable `2.7.4` contract of a synthetic model-client library says that `score(x)` returns a float between 0 and 1, raises `ValueError` for invalid input and accepts a keyword `x`. Evaluate changes against that actual contract.

| Proposed change | Typical SemVer decision (assuming the stated contract) | Why |
|---|---|---|
| Fix an internal typo in an error message not guaranteed by contract | Patch | No change to supported behavior. |
| Fix a bug that returns 1.2 despite the documented [0,1] range | Patch if compatible fix | Restores promised behavior; check actual users relying on the bug. |
| Add a new independent `score_batch` function | Minor | New functionality without removing existing support. |
| Add an optional argument preserving old behavior | Minor | Existing supported calls still work, assuming no other incompatibility. |
| Rename `score` to `predict` without a compatibility alias | Major | Existing import/call sites fail. |
| Return 0–100 instead of 0–1 | Major | Semantic contract changes even if both outputs are floats. |
| Replace `ValueError` with an unrelated error type | Major if previously guaranteed | Existing error recovery can fail. |
| Change documented default behavior | Major if incompatible | Calls that omit the argument now behave differently. |

An internal implementation change can still cause a breaking change if it affects a documented latency, ordering or determinism guarantee. Conversely, replacing a private helper is not necessarily breaking. Determine what the provider promises and what consumers need. Versioning alone cannot tell you whether a library author correctly classified a change. Testing remains necessary.

### 5.3 Version choice as an engineering decision

Suppose your code currently depends on `model-client>=2.7,<3`. The range encodes an assumption that later 2.x releases are acceptable. It does not prove they are. If upstream uses a date-based or custom release scheme, the number 3 may have no special API meaning. Read its release policy and change notes before choosing bounds. If an application runs a regulated risk scoring pipeline, reproduce exact tested dependencies and approve changes separately. If building a reusable client library, constraining every dependency to the exact version used by your team may make it unnecessarily difficult for consumers to install it beside other libraries.

## 6. PEP 440: Python package version identifiers

Python package tools use the version identification and comparison rules historically specified in PEP 440 and maintained as the Python Packaging Authority version specifier specification. Unlike SemVer, this defines how package versions are represented, normalized, ordered and matched. It does not require authors to follow a major/minor/patch compatibility policy.

A simplified canonical form is:

```text
[epoch!] release[pre][.postN][.devN][+local]
         1.2.3  rc1   ...    ...    ...
```

Brackets mean optional segments in this diagram, not literal characters. The release segment contains one or more dot-separated nonnegative integers. Prerelease forms include `a`, `b` and `rc` followed by a number. Valid canonical examples follow; do not assume every arbitrary combination or spelling is accepted.

| Example | Interpretation |
|---|---|
| `1.5` or `1.5.0` | Final public release; they compare equal under PEP 440. |
| `2026.12` | Valid release identifier; may represent a calendar release scheme. |
| `2.0.dev3` | Development release before the corresponding 2.0 prereleases/final. |
| `2.0a1` | Alpha release. |
| `2.0b1` | Beta release. |
| `2.0rc1` | Release candidate. |
| `2.0.post1` | Post-release after 2.0; often used for metadata or documentation corrections, not the preferred form for actual code fixes. |
| `1!1.0` | Epoch 1, release 1.0; sorts after versions in epoch 0 regardless of their release segments. |
| `2.0+local.1` | Local version of 2.0, e.g. a downstream build; not the same as SemVer build metadata. |

For the same release base, a simple representative ordering is:

```text
2.0.dev3 < 2.0a1 < 2.0b1 < 2.0rc1 < 2.0 < 2.0+local.1 < 2.0.post1
```

Ordering of more complex combinations also follows specific rules. Use a library rather than inventing comparisons. Local labels participate in PEP 440 ordering, but many specifiers that omit a local label ignore the candidate's local label during matching. Local labels are intended for private/downstream builds; public index rules and publishing considerations belong to Module 22.

Why not compare strings? Lexicographic comparison examines characters in order, so `"1.10" < "1.9"` evaluates true even though version 1.10 follows 1.9. A floating-point number loses release components and cannot express `2.0rc1`. Splitting on dots and converting to integers fails for suffixes and epochs. `packaging.version.Version` handles those cases.

### SemVer and PEP 440 compared

| Dimension | SemVer 2.0.0 | Python version specification (PEP 440) |
|---|---|---|
| Primary goal | Communicate API compatibility | Standardize version identifiers, precedence and requirement matching |
| Stable release | Three numeric components | One or more release components |
| Prerelease example | `1.2.3-rc.1` | `1.2.3rc1` |
| Build/local label | Build metadata ignored in precedence | Local segment affects ordering; matching has special rules |
| Compatibility meaning | Defined relative to declared public API | No automatic API change classification |
| Requirement language | Not defined by SemVer itself | Python specifier operators such as `~=`, `>=`, `!=` |

A project can use SemVer-compatible release decisions and publish PEP 440-compatible identifiers. A version scheme can also be syntactically valid under Python packaging rules but not SemVer. Examples include calendar versions and epochs. Do not use npm caret syntax (`^1.2`) in Python requirement specifiers.

## 7. PEP 440 specifiers and candidate selection

### 7.1 Operators and exact implications

The table focuses on ordinary final public versions unless noted. Prerelease and local-version handling is not reducible to arithmetic comparisons; use the standard matcher for those cases.

| Specifier | Examples accepted | Examples rejected | Use |
|---|---|---|---|
| `>=1.2` | 1.2, 1.9, 2.0 | 1.1 | Lower supported bound. |
| `>1.2` | 1.2.1, 2.0 | 1.2 | Exclusive lower bound. |
| `<=2.0` | 1.9, 2.0 | 2.1 | Inclusive upper bound. |
| `<2.0` | 1.9 | 2.0 | Exclusive upper bound. |
| `==1.5` | 1.5, 1.5.0 | 1.5.1 | Pin public version. |
| `!=1.5.1` | 1.5, 1.5.2 | 1.5.1 | Exclude a known bad version. |
| `==1.5.*` | 1.5, 1.5.8 | 1.6 | Prefix match. |
| `!=1.5.*` | 1.4, 1.6 | 1.5.8 | Exclude series. |
| `~=1.4` | 1.4, 1.9 | 2.0 | Compatible-release operator: >=1.4 and ==1.*. |
| `~=1.4.5` | 1.4.5, 1.4.9 | 1.5.0 | >=1.4.5 and ==1.4.*. |
| `>=1.2,<2,!=1.5.1` | 1.2, 1.5.2 | 1.1, 1.5.1, 2.0 | All clauses must match. |

`===` supports exceptional arbitrary equality use cases and is strongly discouraged for ordinary Python projects. `~=1` is invalid because the compatible-release operator needs at least two release components. `==1.5.*` uses a permitted release-prefix wildcard, while `>=1.*` is invalid. A comma is logical AND, not OR; ordinary specifier lists do not support `||`. To represent conditional alternatives, reason about markers or different dependencies instead of inventing range syntax.

A useful nuance: `==1.5` matches `1.5+vendor.1` because the specifier has no local label. To require a specific local build you can use `==1.5+vendor.1`, subject to the resolver and source policy. This still does not fix a particular wheel hash. `>1.5` does not match a post-release of 1.5 unless the comparison itself specifies a post-release; `<2.0` excludes prereleases of 2.0 even if prereleases are globally permitted, because the exclusive comparison has its own matching rule. These are reasons to use the actual packaging library rather than approximate comparisons.

### 7.2 Pre-, post- and development-release selection

Two questions must be kept separate:

1. Does a version satisfy a specifier's matching rules?
2. Is the candidate considered by the resolver's prerelease, source, platform and artifact policy?

Prereleases are generally not preferred for ordinary stable requirements; PEP 440 describes circumstances where they may be accepted, including explicit requests or lack of an appropriate final release. Real resolvers and versions differ in candidate selection details. `SpecifierSet.contains(..., prereleases=True)` asks the matching API to permit prereleases where otherwise matching; it does not override every constraint, nor does it run a dependency resolver. `filter` and `contains` need not behave identically when deciding whether to include prereleases. Prefer a stable release for deployment unless an intentional, tested exception is required. Use a dedicated test environment for prerelease evaluation. Post-releases are normally included subject to normal matching rules; dev releases are a kind of prerelease for selection purposes.

### 7.3 Three different compatibility checks

- **Metadata satisfiability:** all active requirements, interpreter bounds and candidate policies allow the combination.
- **Installation compatibility:** the target has a suitable artifact, necessary native libraries and the ability to install it successfully.
- **Behavioral compatibility:** the resulting system satisfies its contracts with representative inputs, errors and resource budgets.

A resolver can succeed at the first yet fail at the second; both may succeed while tests fail at the third. You need all applicable layers. For an inference system a fourth question is whether model/data evaluation still meets acceptance criteria, beyond ordinary functional tests. That is owned in depth by later ML and MLOps curricula.

## 8. Guided Lab A — Version comparisons and a finite constraint intersection

**Objective:** use the actual PEP 440 API from the roadmap, distinguish invalid syntax from nonmatching versions, and reason about a small fixed candidate graph. **Level:** beginner to intermediate. **Prerequisites:** §6–7, Python functions and lists, a trusted learning interpreter with `packaging` already available. **Tools:** Python 3.13 and packaging (teaching baseline 25.0). Do not install or upgrade a system interpreter. If packaging is unavailable, use a previously authorized learning environment and approved wheel source, or do the paper exercises and mark execution pending. It is third-party software, not part of the standard library.

Create a new disposable directory, for example `c04-dependency-lab`, using your shell or editor. Use `python` below only after verifying that it refers to the intended interpreter (on Windows you may use `py -3.13` if that launcher selects the approved environment; use the actual environment executable when needed). Commands work from a terminal, not the Python REPL. Check prerequisites:

```bash
python --version
python -c "from importlib.metadata import version; print(version('packaging'))"
```

Create `version_lab.py` in the directory. The expected output is determined by the stated requirements and fixed version examples; no web packages are needed during execution.

```python
from packaging.specifiers import InvalidSpecifier, SpecifierSet
from packaging.version import InvalidVersion, Version


def matching_versions(candidates, requirement):
    """Return matching candidates in PEP 440 order using default matching."""
    spec = SpecifierSet(requirement)
    versions = [Version(item) for item in candidates]
    return [str(item) for item in sorted(versions) if spec.contains(item)]


def main():
    spec = SpecifierSet(">=1.2,<2")
    print(spec.contains(Version("1.5")))
    print(spec.contains(Version("2.0")))
    print("1.10" < "1.9", Version("1.10") < Version("1.9"))
    print(Version("1.5") == Version("1.5.0"))
    raw = ["2.0", "2.0b1", "2.0.dev3", "2.0.post1", "2.0rc1", "2.0a1"]
    print([str(v) for v in sorted(map(Version, raw))])
    print(SpecifierSet("~=1.4.5").contains("1.5.0"))
    print(SpecifierSet("==1.5").contains("1.5+vendor.1"))
    print(SpecifierSet(">=1.2,<2").contains("1.8rc1", prereleases=True))
    print(SpecifierSet("<2").contains("2.0rc1", prereleases=True))
    print(Version("1!1.0") > Version("99.0"))
    print(matching_versions(["2.0", "1.10", "1.1", "1.2"], ">=1.2,<2"))
    for raw_version in ["not-a-version"]:
        try:
            Version(raw_version)
        except InvalidVersion:
            print("invalid version:", raw_version)
    for raw_spec in ["^1.2", "~=1"]:
        try:
            SpecifierSet(raw_spec)
        except InvalidSpecifier:
            print("invalid specifier:", raw_spec)


if __name__ == "__main__":
    main()
```

```bash
python version_lab.py
```

Expected stdout:

```text
True
False
True False
True
['2.0.dev3', '2.0a1', '2.0b1', '2.0rc1', '2.0', '2.0.post1']
False
True
True
False
True
['1.2', '1.10']
invalid version: not-a-version
invalid specifier: ^1.2
invalid specifier: ~=1
```

Walk through the first comparison: `SpecifierSet` parses two clauses, `Version` parses the candidate, then `contains` tests membership. `1.5` meets the lower bound and is less than 2. `2.0` fails the second clause. The string comparison line demonstrates the failure of character ordering. The local-label line is deliberately surprising; a public version pin is not an artifact pin. The last two loops catch specific parsing exceptions instead of reporting invalid syntax as an ordinary false match.

### 8.1 Implement a simple finite candidate checker

For a graph with fixed direct adapters and one shared dependency, you can solve the intersection without a full dependency resolver. Create `intersection.py`:

```python
from packaging.specifiers import SpecifierSet
from packaging.version import Version


def compatible_candidates(candidates, restrictions):
    """Return sorted compatible candidates; only final public versions allowed."""
    versions = [Version(raw) for raw in candidates]
    if any(v.is_prerelease or v.is_postrelease or v.local for v in versions):
        raise ValueError("use final public releases in this exercise")
    specs = [SpecifierSet(raw) for raw in restrictions]
    return [str(v) for v in sorted(versions)
            if all(spec.contains(v) for spec in specs)]


def main():
    available = ["1.5.0", "1.9.0", "2.0.0", "2.1.0"]
    print(compatible_candidates(available, [">=2", "<2"]))
    print(compatible_candidates(available, [">=1.2,<2", ">=1.8"]))


if __name__ == "__main__":
    main()
```

```bash
python intersection.py
```

Expected output:

```text
[]
['1.9.0']
```

For each candidate the function checks all restrictions. An empty restriction list allows all candidates (`all([])` is true); an empty candidate list returns no matches. Malformed versions/specifiers raise the parsing error, not `[]`. Duplicate inputs are preserved as duplicate output entries by design; this helper is not a package catalog deduplicator. Given `n` candidates and `m` restrictions, it performs up to `n*m` specifier-set membership checks plus sorting (approximately `O(n log n)` comparisons), ignoring parsing cost and the length of individual clauses/version strings. It holds `O(n+m)` parsed inputs plus output. It cannot discover candidate-dependent graph edges, handle environment markers, download artifacts or establish compatibility across packages. Do not market this toy checker as a resolver.

### 8.2 Verify instead of eyeballing output

Create `test_versions.py` beside the two files:

```python
import unittest

from packaging.specifiers import InvalidSpecifier, SpecifierSet
from packaging.version import InvalidVersion, Version
from intersection import compatible_candidates
from version_lab import matching_versions


class VersionTests(unittest.TestCase):
    def test_range_boundaries(self):
        self.assertEqual(matching_versions(["1.1", "1.2", "1.10", "2.0"],
                                           ">=1.2,<2"), ["1.2", "1.10"])

    def test_intersection(self):
        candidates = ["1.5.0", "1.9.0", "2.0.0"]
        self.assertEqual(compatible_candidates(candidates, [">=2", "<2"]), [])
        self.assertEqual(compatible_candidates(candidates, [">=1.8", "<2"]),
                         ["1.9.0"])

    def test_empty_inputs(self):
        self.assertEqual(compatible_candidates([], [">=1"]), [])
        self.assertEqual(compatible_candidates(["2.0", "1.0"], []), ["1.0", "2.0"])

    def test_invalid_input(self):
        with self.assertRaises(InvalidVersion):
            compatible_candidates(["oops"], [])
        with self.assertRaises(InvalidSpecifier):
            compatible_candidates(["1.0"], ["^1"])
        with self.assertRaises(ValueError):
            compatible_candidates(["1.0rc1"], [])

    def test_version_semantics(self):
        self.assertGreater(Version("1.10"), Version("1.9"))
        self.assertEqual(Version("1.5"), Version("1.5.0"))
        self.assertTrue(SpecifierSet("==1.5").contains("1.5+vendor.1"))
        self.assertFalse(SpecifierSet("<2").contains("2.0rc1", prereleases=True))


if __name__ == "__main__":
    unittest.main()
```

```bash
python -m unittest -v test_versions
```

Expected: 5 tests pass. Durations vary. If an import fails, check the active interpreter; do not copy an installed package into the working directory. If an assertion fails, compare the exact string and parsed version. Make predictions for `~=1.4` versus `~=1.4.0`, then verify them with a fresh one-line Python command. In a disposable copy, change `all` to `any`; the unchanged conflict test must fail. Restore the original, rerun the tests and preserve both outputs. This intentional mutation is a demonstration of test sensitivity, not a change to the required behavior.

**Acceptance:** correct output, five successful tests, a detected mutation and a restored pass; independently draw the conflicting graph and explain why an empty candidate set is different from malformed input. Save exact commands and environment versions. Keep generated files only in your learning workspace.

## 9. Guided Lab B — Build a real local dependency graph

**Objective:** reproduce a resolver conflict from actual installed distribution metadata, repair it by selecting a genuinely supported adapter, and inspect the chosen versions. **Level:** intermediate. **Prerequisites:** Labs A and File 05. **Tools:** approved Python 3.13 build interpreter with pip and setuptools installed, uv (baseline 0.10.0). No network or paid services are required. The source packages below are synthetic and original; never search for or install them from a public index.

We will create six tiny pure-Python wheels. `c04-vcore` has a stable `scale(value)` contract that doubles an integer in the 1.x series, except for a deliberately faulty patch release. Its 2.x series has a different public API: `scale_v2(value, factor)`. Adapter A uses the 1.x API, B version 1 uses the 1.x API and B version 2 uses the 2.x API with explicit factor 2. The application requires both adapters to return double their input. This allows us to compare a metadata conflict with a wrong result that still satisfies metadata.

| Distribution | Release | Dependency | Behavior for `3` |
|---|---|---|---|
| c04-vcore | 1.5.0 | none | `scale(3)` returns 6 |
| c04-vcore | 1.5.1 | none | `scale(3)` returns 9 (intentional defect) |
| c04-vcore | 2.0.0 | none | `scale_v2(3, 2)` returns 6 |
| c04-vadapter-a | 1.0.0 | `c04-vcore>=1.2,<2` | `feature(3)` uses `scale` |
| c04-vadapter-b | 1.0.0 | `c04-vcore>=1.2,<2` | `evaluate(3)` uses `scale` |
| c04-vadapter-b | 2.0.0 | `c04-vcore>=2,<3` | `evaluate(3)` uses `scale_v2` |

The B 2.0 version number is a synthetic fixture label, not a claim that a changed internal dependency alone requires a SemVer major increment. We care about the metadata change and the verified adapter contract. All functions accept integers (excluding Boolean for the application's contract); validation is implemented by the application at its boundary. No reliance on external model data or services.

### 9.1 Local setup

From the lab directory of §8, use an editor to create `build_fixtures.py`. Check the build environment first:

```bash
python --version
python -m pip --version
python -c "from importlib.metadata import version; print(version('setuptools'))"
uv --version
```

If an approved backend is missing, do not allow a build to fetch arbitrary software. Reuse the reviewed local backend setup from File 04 or 05, or record the blocked prerequisite. The builder uses pip as a build frontend and the preinstalled setuptools backend, with build isolation disabled for this explicitly controlled teaching fixture. This is not a default production build recommendation. The six generated wheel files are only for the lab.

```python
import json
from pathlib import Path
import subprocess
import sys


FIXTURES = [
    ("c04-vcore", "1.5.0", [], "def scale(value):\n    return value * 2\n"),
    ("c04-vcore", "1.5.1", [], "def scale(value):\n    return value * 3\n"),
    ("c04-vcore", "2.0.0", [],
     "def scale_v2(value, factor):\n    return value * factor\n"),
    ("c04-vadapter-a", "1.0.0", ["c04-vcore>=1.2,<2"],
     "from c04_vcore import scale\n\ndef feature(value):\n    return scale(value)\n"),
    ("c04-vadapter-b", "1.0.0", ["c04-vcore>=1.2,<2"],
     "from c04_vcore import scale\n\ndef evaluate(value):\n    return scale(value)\n"),
    ("c04-vadapter-b", "2.0.0", ["c04-vcore>=2,<3"],
     "from c04_vcore import scale_v2\n\ndef evaluate(value):\n    return scale_v2(value, 2)\n"),
]


def main():
    root = Path(__file__).resolve().parent / "fixtures"
    root.mkdir()  # refuse to overwrite an existing fixture workspace
    wheelhouse = root / "wheelhouse"
    wheelhouse.mkdir()
    for name, version, requirements, source in FIXTURES:
        module = name.replace("-", "_")
        project = root / f"{name}-{version}"
        project.mkdir()
        metadata = (
            '[build-system]\nrequires = ["setuptools>=78"]\n'
            'build-backend = "setuptools.build_meta"\n\n'
            '[project]\n'
            f'name = {json.dumps(name)}\n'
            f'version = {json.dumps(version)}\n'
            'requires-python = ">=3.13,<3.14"\n'
            f'dependencies = {json.dumps(requirements)}\n\n'
            '[tool.setuptools]\n'
            f'py-modules = {json.dumps([module])}\n'
        )
        (project / "pyproject.toml").write_text(metadata, encoding="utf-8")
        (project / f"{module}.py").write_text(source, encoding="utf-8")
        subprocess.run(
            [sys.executable, "-m", "pip", "--isolated", "wheel",
             "--no-index", "--no-deps", "--no-build-isolation", "--no-cache-dir",
             "--disable-pip-version-check", "--wheel-dir", str(wheelhouse), str(project)],
            check=True, timeout=120,
        )
    print("Wheel count:", len(list(wheelhouse.glob("*.whl"))))


if __name__ == "__main__":
    main()
```

Run `python build_fixtures.py` from the lab root. Expected final line: `Wheel count: 6`. Build progress varies; if a build fails, inspect its traceback/output, check the build tools and create a fresh disposable workspace for a rerun. Do not rerun into a partially populated directory or bypass the refusal to overwrite. `--no-deps` is used here to build fixture artifacts individually, not to install inconsistent runtime requirements. `--no-index` and `--no-build-isolation` keep this particular build from resolving backend packages externally. Run only the supplied trusted local sources with an authorized interpreter. These flags and a virtual environment are not OS security isolation.

The builder creates one source directory per release. `py-modules` specifies the single importable module; JSON string/array serialization here produces valid TOML for these fixed ASCII strings. `subprocess.run` passes a list of arguments without shell interpolation, checks the exit status and bounds each build attempt. Deeper subprocess and build-system design are taught later. You need not memorize this helper; you must be able to explain the metadata it emits and why the wheelhouse contains multiple versions.

### 9.2 Inspect the metadata before installing

Create `inspect_wheels.py` at the lab root:

```python
from email.parser import BytesParser
from pathlib import Path
from zipfile import ZipFile


def main():
    wheelhouse = Path(__file__).resolve().parent / "fixtures" / "wheelhouse"
    for wheel in sorted(wheelhouse.glob("*.whl")):
        with ZipFile(wheel) as archive:
            names = [name for name in archive.namelist()
                     if name.endswith(".dist-info/METADATA")]
            if len(names) != 1:
                raise ValueError(f"expected one METADATA: {wheel.name}")
            metadata = BytesParser().parsebytes(archive.read(names[0]))
        print(metadata["Name"], metadata["Version"],
              metadata.get_all("Requires-Dist", []))


if __name__ == "__main__":
    main()
```

Run `python inspect_wheels.py`. Expect six records corresponding to the table above. Metadata formatting can differ (e.g. reordered clauses). Compare the semantic constraints, not their exact textual ordering. The script reads generated local ZIP archives without extracting them; do not adapt it to read arbitrary untrusted archives without resource and safety checks.

### 9.3 Create a disposable application with an intentional conflict

Create `demo/` at the lab root. It is a buildless project used only to demonstrate resolution; the dependency packages are real wheels. The local structure is:

```text
c04-dependency-lab/
  version_lab.py
  intersection.py
  test_versions.py
  build_fixtures.py
  inspect_wheels.py
  fixtures/
    wheelhouse/                 # six generated wheels
    ...                        # generated source directories
  demo/
    pyproject.toml
    app.py
    test_app.py
    inspect_environment.py
    uv.lock                    # generated on successful lock
    .venv/                     # generated on sync
```

Create `demo/pyproject.toml` (initial deliberately incompatible state):

```toml
[project]
name = "c04-version-demo"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = ["c04-vadapter-a==1.0.0", "c04-vadapter-b==2.0.0"]

[tool.uv]
package = false
no-index = true
find-links = ["../fixtures/wheelhouse"]
constraint-dependencies = ["c04-vcore==1.5.0"]
```

The final line imposes an additional application constraint selecting the known-good 1.5.0 baseline once the adapter conflict is repaired. It does not declare `c04-vcore` as a direct dependency. The initial contradiction exists even without the final line: A requires `<2`, B requires `>=2`. `find-links` points to the locally built wheelhouse, not a package index. `package = false` makes this root project non-installable in this lab; it does not change the dependencies' wheel installation. Keep your real project metadata separate.

Create `demo/app.py`:

```python
from c04_vadapter_a import feature
from c04_vadapter_b import evaluate


def report(value):
    """Return two doubled integers for an integer input, excluding bool."""
    if type(value) is not int:
        raise ValueError("value must be an integer")
    return feature(value), evaluate(value)


def main():
    print(report(3))


if __name__ == "__main__":
    main()
```

Create `demo/test_app.py`:

```python
import unittest
from app import report


class AppTests(unittest.TestCase):
    def test_expected_outputs(self):
        for value, expected in [(3, (6, 6)), (0, (0, 0)), (-4, (-8, -8))]:
            with self.subTest(value=value):
                self.assertEqual(report(value), expected)

    def test_invalid_values(self):
        for value in [True, "3", 3.0, None]:
            with self.subTest(value=value):
                with self.assertRaisesRegex(ValueError, "value must be an integer"):
                    report(value)


if __name__ == "__main__":
    unittest.main()
```

Create `demo/inspect_environment.py`:

```python
from importlib.metadata import requires, version


def main():
    for name in ["c04-vadapter-a", "c04-vadapter-b", "c04-vcore"]:
        print(name, version(name), requires(name) or [])


if __name__ == "__main__":
    main()
```

The application imports its two direct dependencies and delegates to their public functions. It does not import `c04_vcore` directly; the metadata inspection is a development/diagnostic task. The tests use literal expected outputs computed from the contract, not values obtained from calling the same dependency. The main guard makes the application import-safe with respect to its own startup printing. The validation excludes bool explicitly even though `bool` is an `int` subclass. The synthetic integer calculation is deliberately small enough to check by hand.

### 9.4 Reproduce the conflict and repair it

Change into `demo/` and run the commands below. Use the same directory for every command in §§9–11 unless instructed otherwise. `--cache-dir ../uv-cache` keeps the cache inside the workspace. `--offline` disallows network use; `--no-python-downloads` stops uv from downloading a new interpreter. If uv cannot locate an approved 3.13 interpreter, stop and use the local interpreter selection procedure from File 05; do not remove the safety flags or broaden Python support to force success. Clear or avoid conflicting environment/tool settings in a fresh authorized shell rather than altering your system. In particular do not set `UV_PROJECT_ENVIRONMENT` to a real project environment.

```bash
uv lock --offline --no-python-downloads --cache-dir ../uv-cache
```

Expected: nonzero exit and an incompatibility diagnostic mentioning the conflicting requirements. Do not rely on exact wording or a fixed numeric error code. Identify the two edges in the wheel metadata. To isolate the root contradiction, temporarily replace `constraint-dependencies` with `[]` and rerun the lock command. It still must fail. Restore the original constraint before continuing. No package installation is required to reproduce this contradiction.

Repair the project by selecting `c04-vadapter-b==1.0.0` in the `dependencies` list, leaving adapter A and the known-good core constraint unchanged. This is a real version choice: its wheel metadata permits the shared core and its implementation uses the supported interface. In production, an older adapter must also satisfy feature, security and maintenance requirements before you accept the downgrade.

```bash
uv lock --offline --no-python-downloads --cache-dir ../uv-cache
uv sync --locked --offline --no-python-downloads --cache-dir ../uv-cache
uv run --locked --offline --no-python-downloads --cache-dir ../uv-cache python inspect_environment.py
uv run --locked --offline --no-python-downloads --cache-dir ../uv-cache python app.py
uv run --locked --offline --no-python-downloads --cache-dir ../uv-cache python -m unittest -v test_app
uv pip check --offline --no-python-downloads --cache-dir ../uv-cache
```

Expected: locking and synchronization succeed, both adapters are 1.0.0 and the core is 1.5.0. The app prints `(6, 6)`. Two test methods pass, including all subtests. The installed-dependency check finds no incompatible declared requirements. Record the interpreter that uv reports for its environment. Inspect `uv.lock` in your editor: identify the root, the two adapter records, the core record, and wheelhouse source information. Do not assume a lock always has the same field ordering or that every artifact entry includes a digest. Do not edit the lock manually.

**Acceptance:** two genuine conflict reproductions (with and without the extra constraint), a verified repair using different compatible metadata, installed package version evidence, successful behavior tests, and an explanation of why ignoring metadata would be unsafe. Preserve logs without any credentials or host-specific private paths when sharing. The core stays transitive even when the application constrains it.

## 10. Guided Lab C — A compatible version that breaks behavior

**Objective:** observe a regression that the resolver and installed-dependency checker cannot detect, then exclude the offending release and restore the contract without weakening tests. **Level:** intermediate to advanced within this lesson. **Prerequisites:** successful Lab B. Use the same workspace, approved tools and synthetic graph.

### 10.1 Capture the known-good baseline

Before editing metadata, copy `pyproject.toml` and `uv.lock` to a separate backup directory within the disposable lab using your editor or file manager. Record the passing test output and exact versions. A baseline is important: otherwise you cannot distinguish a newly introduced defect from a pre-existing one. In a real project you would preserve the reviewed commit and release artifact as well.

The application intentionally pins the core through a tool constraint. You now want to investigate a patch upgrade. Edit `constraint-dependencies` to `[]`, allowing either available 1.x version. Run:

```bash
uv lock --check --offline --no-python-downloads --cache-dir ../uv-cache
```

The purpose is to see whether the existing lock is considered current after the declaration changes. The teaching baseline expects a stale lock diagnostic; exact freshness rules are tool-specific. Record the result, and explicitly request a targeted upgrade regardless of it. Removing a constraint is not necessarily a request to upgrade the already locked version.

```bash
uv lock --upgrade-package c04-vcore --offline --no-python-downloads --cache-dir ../uv-cache
uv sync --locked --offline --no-python-downloads --cache-dir ../uv-cache
uv run --locked --offline --no-python-downloads --cache-dir ../uv-cache python inspect_environment.py
uv pip check --offline --no-python-downloads --cache-dir ../uv-cache
uv run --locked --offline --no-python-downloads --cache-dir ../uv-cache python app.py
uv run --locked --offline --no-python-downloads --cache-dir ../uv-cache python -m unittest -v test_app
```

With the supplied fixed wheelhouse the chosen core is 1.5.1. Both adapters still satisfy their declared ranges. The dependency check succeeds. The application prints `(9, 9)` instead of `(6, 6)` and the first test method fails for 3 and -4; zero still passes, and invalid-input validation still passes. The failure is intentional. Stop and inspect it. A bad patch can pass resolution, installation and even some behavioral checks. Do not change the expected values to make it pass.

### 10.2 Diagnose and recover

Compare the installed distribution versions, the lockfile change and the two core source implementations from the generated fixtures. The root cause is the changed multiplier in 1.5.1. Neither adapter needs a change to meet its intended contract. Add this narrow exclusion to the root project:

```toml
constraint-dependencies = ["c04-vcore!=1.5.1"]
```

This line replaces the existing key inside `[tool.uv]`; it is not a separate top-level TOML field. Run the same lock, sync and verification sequence as before, but use ordinary `uv lock` rather than `--upgrade-package`:

```bash
uv lock --offline --no-python-downloads --cache-dir ../uv-cache
uv sync --locked --offline --no-python-downloads --cache-dir ../uv-cache
uv run --locked --offline --no-python-downloads --cache-dir ../uv-cache python inspect_environment.py
uv run --locked --offline --no-python-downloads --cache-dir ../uv-cache python app.py
uv run --locked --offline --no-python-downloads --cache-dir ../uv-cache python -m unittest -v test_app
uv pip check --offline --no-python-downloads --cache-dir ../uv-cache
```

Expected: core 1.5.0, `(6, 6)`, all tests pass. The exclusion is an engineering policy for this application, not a change to either adapter's published metadata. A future upstream fix might allow removing the exclusion after verification. Record a reason, owner, review trigger and expected removal condition in a small decision note. In a real incident a rollback to the previous known-good version may be a faster recovery than investigating a forward fix; first check that old version is still safe and compatible with any changed data/configuration.

### 10.3 Verify clean reconstruction without deleting your working environment

Create a sibling `demo-recheck/` directory beside `demo/`. Copy only the repaired `pyproject.toml`, `uv.lock`, `app.py`, `test_app.py` and `inspect_environment.py` into it. Do not copy `.venv`, cache, or personal configuration. Because it is a sibling, the relative wheelhouse location stays the same. Change into `demo-recheck/` and run:

```bash
uv sync --locked --offline --no-python-downloads --cache-dir ../uv-cache-recheck
uv run --locked --offline --no-python-downloads --cache-dir ../uv-cache-recheck python inspect_environment.py
uv run --locked --offline --no-python-downloads --cache-dir ../uv-cache-recheck python -m unittest -v test_app
```

Expect the repaired version set and successful tests again. This checks that the local wheelhouse and lock are sufficient in a fresh environment and cache on this machine. It does not establish portability to every OS or Python version, reproducible wheel bytes, or equal ML outcomes. Return to `demo/` when continuing. Keep both copies until the evidence is recorded. Remove only your own disposable directories using a file manager after verifying paths; do not clear shared caches or delete a real project's environment.

**Acceptance:** baseline pass, a real patch upgrade with compatible metadata, unchanged tests detect wrong behavior, explicit exclusion with rationale, restored pass, fresh locked environment pass. Explain why the version label 1.5.1 and a successful `uv pip check` are not sufficient to approve this release.

## 11. Guided Lab D — Diagnose and compare dependency policies

This lab is a short engineering analysis exercise using the repaired graph. Its goal is to choose a minimal policy for a real requirement rather than memorizing tool flags. Prerequisites: §§9–10. Tools: editor, current lock and environment metadata, paper or Markdown notes. No additional installations. Difficulty: intermediate.

Imagine B version 2 provides an essential feature not available in B version 1. You cannot keep the downgraded B forever. Compare these possible actions:

| Alternative | Effect on the graph | Benefits | Risks / cost |
|---|---|---|---|
| Keep compatible B1 plus exclusion | All active requirements satisfied by core1.5.0 | Quick local recovery | Missing required feature; stale release risk |
| Obtain a tested A release supporting core2 | Both adapters can accept core2 | Single environment; avoids permanent downgrade | Upgrade/migration and regression work; candidate may not exist |
| Replace A with a simple tested local function if requirements allow | Removes the incompatible A edge | Fewer dependencies | New code ownership; may lose functionality |
| Separate A and B into independent environments/processes | Separate version resolutions | Supports truly incompatible components | IPC, operational overhead, reliability and security complexity |
| Override A to allow core2 without changing code | Conceals metadata contradiction | May appear to install | A imports a missing `scale` function; invalid behavior |

The last option is not a legitimate solution for this fixture. Overrides and `--no-deps` are not normal conflict-resolution strategies. A metadata correction may be justified if a maintainer proves the original constraint was wrong, but that requires actual compatibility evidence and accountable ownership. It is different from suppressing a resolver failure.

Write a decision note containing context, requirement (does the business need B2?), alternatives, selected solution, expected consequences, tests and reconsideration trigger. State which alternatives require new source code not present in the lab. If you only have these six wheels and require both adapters in one environment with B2, do not claim a compatible solution exists. Record the blocker. The simplest viable decision for the supplied lab with no B2-only requirement is to retain B1 and a known-good shared core; the answer changes if the required feature changes.

**Acceptance:** justify a decision against an explicit requirement, not merely “latest is best”; identify metadata and API evidence and the cost of an alternative; do not claim unimplemented replacements were tested. This is an introductory decision record, not the full Module 16 ADR exercise.

## 12. Dependency policy for real applications and libraries

### 12.1 Why exact pins and ranges serve different purposes

Consider a reusable library `model-client` that works with a helper from 1.2 through tested 1.x releases. A reasonable initial declaration might be `helper>=1.2,<2` if the upper bound is justified by a known incompatible series or a supported API policy. A consuming application may lock a tested selection, such as helper 1.5.0, along with all transitive dependencies. The library's development/test environment may also be locked without publishing those exact dev pins as runtime metadata.

| Question | Reusable library | Deployed application |
|---|---|---|
| Who selects dependencies? | Consumers resolve with their other packages. | Maintainer controls the target deployment. |
| Main metadata | Honest supported range; lower bound reflects used features. | Direct requirements plus any justified constraints. |
| Exact resolved set | Useful for contributor/test environments. | Often committed lock or reviewed requirements artifact. |
| Testing | Representative lower/current/upper candidates and supported Python/platform combinations. | Exact release environment, plus next upgrade candidate. |
| Update cadence | Reassess bounds and compatibility as upstream evolves. | Controlled changes with regression tests and rollback. |

Do not add a blanket upper bound to every library just because the number looks convenient. An overly narrow dependency range can break consumers' otherwise valid resolution. Do not claim every version inside a range has been tested unless you really tested it; describe your supported policy and actual coverage. If a library uses an API introduced in 1.5, its lower bound must not be 1.2 unless it has a valid compatibility path. Test the lower bound in a separate environment rather than assuming a test of the latest candidate proves it.

Application deployments benefit from deterministic reviewed selections, but a permanent pin without updates creates risk. A vulnerability or operating-system upgrade may make a formerly good pin unsuitable. A lock is a record of a solution, not a maintenance strategy.

### 12.2 Requirements versus constraints in pip and uv

In a pip-style workflow a requirements file can request distributions (possibly pinned), and a constraints file can restrict versions of distributions already requested directly or transitively. For example, a requirements file might contain `feature-kit>=1,<2` and a constraints file `numeric-core!=1.5.1`. If no requirement ever pulls in numeric-core, that constraint alone does not install it. In a uv project, `[tool.uv].constraint-dependencies` provides project-level constraints; Lab C demonstrated that behavior. This tool configuration is not standardized consumer-facing metadata. If a reusable library cannot function with numeric-core 1.5.1, express the necessary exclusion in its published dependency requirement rather than relying on a root project's tool-only constraint to protect consumers.

An environment snapshot (`pip freeze`) is useful evidence of installed distributions; it does not identify why each was installed or guarantee that their source artifacts and environment can be reconstructed. A requirements file can contain ranges or pins; its filename alone does not make it a lockfile. File 08 explains install workflows; File 13 compares lockfile standards in detail. Prefer one coherent workflow for a project rather than letting two tools independently resolve conflicting manifests and lockfiles.

### 12.3 A controlled update lifecycle

1. **Establish the baseline:** identify current runtime/build/dev dependencies, direct and transitive versions, lock, artifact sources, interpreter and supported platforms. Save a passing behavioral and error-path test result.
2. **Identify the reason:** security fix, required functionality, deprecation, compatibility, performance, maintenance or cost. Read release notes and migration guidance. Determine whether a transitive dependency is affected.
3. **Choose the smallest justified change:** update one package or tightly related set where possible; avoid a mass upgrade with unrelated code changes. Verify published version constraints and artifact compatibility.
4. **Resolve and review:** use a separate branch or disposable workspace; inspect changes in both metadata and the generated lock. A targeted upgrade can still change other packages to satisfy the graph. Review new sources, unexpected dependencies and build requirements.
5. **Test independently:** clean installation; installed-dependency check; functional and negative tests; compatibility checks for supported targets. For ML, compare approved evaluation datasets and metrics, latency/resource ceilings and output schemas. Never adjust acceptance thresholds simply to pass an update.
6. **Approve and release:** document versions, changes, test scope and remaining risks. Promote reviewed artifacts using authorized workflows; do not publish or modify external repos as part of this lesson.
7. **Observe and recover:** monitor runtime errors and application quality in the actual deployment, retain a known-good release and rollback procedure, and verify post-rollback behavior. Data migrations or external state changes may require a separate recovery plan.

This is a general engineering workflow, not a specific organization's release policy. Advanced CI/CD, deployment strategies and security scanning belong to later disciplines.

### 12.4 Security, maintenance and reproducibility

| Risk | Practical control | Limitation |
|---|---|---|
| Typosquatting or dependency confusion | Verify distribution names, ownership, approved sources and index policy. Use a controlled source for internal packages. | A familiar name alone does not establish provenance. |
| Compromised package/build dependency | Review changes, artifact provenance, hashes and trusted release processes; isolate build/run permissions. | A matching hash proves correspondence to the expected bytes, not benign behavior. |
| Vulnerable transitive dependency | Inventory the resolved graph and check authoritative advisories with a suitable approved scanner. | Scanners depend on database coverage; no finding is not proof of security. |
| Abandoned library | Review maintenance, alternatives and migration cost. | Popularity alone does not imply active maintenance. |
| Unexpected license obligation | Inspect applicable package/source licenses and attribution requirements; escalate unclear usage. | A metadata label is not a legal conclusion. |
| Inconsistent environments | Lock compatible dependencies; record tool/interpreter/OS versions, artifacts, relevant system libraries and config. | Same lock does not imply same hardware, numerical determinism or model/data version. |

Never disable TLS verification, add random indexes, force incompatible installations, expose private registry credentials, or run commands from an unknown repository merely to fix a resolver error. Review dependency sources separately from compatibility. Security updates sometimes require a major migration rather than a simple patch. A temporary exclusion or downgrade should have an owner and review deadline; leaving a vulnerable version indefinitely is not a valid solution. No vulnerability or licensing assessment of third-party artifacts is implied by these synthetic labs.

A reproducible result also requires the application source revision, configuration, relevant data/model versions, and external resource identity. For native numerical libraries, GPU/CUDA, driver, ABI and OS compatibility matter. Identical versions can still yield different floating-point results or execution latency across hardware; use explicitly defined tolerances and evaluation metrics. Full numerical reproducibility and hardware provisioning are beyond this lesson.

## 13. Systematic troubleshooting and common misconceptions

Use evidence before changing the project:

```text
Failure observed
  -> identify phase: parse / resolve / build / install / import / behavior
  -> record command, exit code, interpreter, input metadata and lock
  -> inspect first meaningful diagnostic and active dependency edges
  -> identify candidate or behavior that contradicts a requirement
  -> choose smallest supported correction
  -> regenerate lock explicitly when needed
  -> reinstall in controlled environment and rerun unchanged tests
  -> document actual result and outstanding limits
```

| Symptom | Hypothesis to test | Corrective approach |
|---|---|---|
| Invalid specifier `^1.2` | Non-Python version syntax. | Use a valid Python range; parse with packaging. |
| No solution due to A requiring `<2` and B `>=2` | Empty intersection in target environment. | Find compatible releases, update one adapter with evidence, or reconsider architecture. |
| No candidate found despite a valid range | Approved source lacks version, Python range or suitable artifact. | Inspect available artifacts, Python bounds and platform support. Do not assume all releases are available. |
| Prerelease missing from candidates | Tool's selection policy or specifier excludes it. | Inspect the policy and matching rule; consider an explicit test-only prerelease request. |
| `uv sync --locked` rejects project | Lock no longer valid for metadata. | Review declaration change, explicitly regenerate lock and inspect diff. |
| `ModuleNotFoundError` after successful install | Wrong interpreter or import name, or missing distribution. | Use the intended environment and inspect metadata/import path. |
| Dependency check passes but program raises an error | Behavioral or external-resource mismatch. | Reproduce with minimal input and compare baseline/updated versions; preserve tests. |
| Installation fails after lock | Native build or wheel compatibility problem, unavailable artifact. | Check exact target interpreter/ABI/OS and trusted artifact source; defer native build depth to Module 22. |
| Everything passes but deployed output differs | Config/data/model/hardware differences or untested cases. | Compare provenance and environment evidence; extend independent tests. |

A resolver error is not a Python exception thrown by your business logic; it arises before your application runs. A parser error is not proof a range has no possible version. A successful resolver run is not proof you imported the intended package. A successful test is evidence only for the behavior exercised. In particular, `==1.5` does not necessarily mean precisely one wheel; `~=1.4.5` is not equivalent to `>=1.4.5,<2`; SemVer is not mandatory for every Python package; and a patch release is a claim about compatibility, not a warranty.

## 14. Independent programming and engineering exercises

Attempt these without copying the guided implementation. All exercises use synthetic input, local files and the approved learning interpreter. No third-party package installations beyond the previously reviewed tools are required. Keep the exercises in a disposable folder, not the curriculum tree. Record predictions before running commands. Do not read a generated solution or ask an assistant to implement them before making an independent attempt.

### 14.1 Exercise 1 — Version eligibility reporter (beginner/intermediate)

**Problem:** a release engineer has a finite list of candidate versions for a library. Write a function `classify_versions(candidates, requirement)` in `eligibility.py` returning a dictionary with `accepted` and `rejected` lists of original strings in input order. It accepts final public versions only; invalid versions, invalid specifiers and pre/post/local candidates must raise an appropriate error. Use `packaging`, not strings or floats, for comparisons. Do not mutate the input. An empty candidate list returns two empty lists; validate the requirement even in this case. Keep the function separate from printing. Write `test_eligibility.py` using standard-library `unittest` with at least these cases:

| Candidates | Requirement | Expected result |
|---|---|---|
| `['1.1','1.2','1.10','2.0']` | `>=1.2,<2` | accepted `['1.2','1.10']`, rejected `['1.1','2.0']` |
| `['1.4.5','1.4.8','1.5.0']` | `~=1.4.5` | first two accepted, last rejected |
| `['1.5.0','1.5.1','1.5.2']` | `>=1.5,<2,!=1.5.1` | first and last accepted |
| `[]` | `>=1` | both empty |
| `[]` | `^1` | parsing exception |
| `['1.2rc1']` | `>=1` | unsupported-candidate error |
| `['bad']` | `>=1` | version parsing exception |

Add a case containing duplicates and explain your chosen contract (this exercise expects duplicates preserved in original order). Also assert that input is unchanged. Run `python -m unittest -v test_eligibility`. Assess complexity in terms of candidate and clause count; explain why sorting is unnecessary for this contract. Hints, in increasing detail: parse the requirement once; classify each candidate after validating the version class; append the original text to one of two lists. Do not derive expected lists from the function being tested. Temporarily replace an inclusion condition with its opposite in a copy and ensure tests fail; restore the copy.

**Deliverables and acceptance:** implementation, test file, command transcript, mutation evidence, version record and a short explanation of why matching is not a complete resolution. All specified cases must pass and no AI assistance is allowed for the fresh retest.

### 14.2 Exercise 2 — Candidate-dependent dependency choice (intermediate)

**Problem:** implement a small search over a supplied finite candidate graph. The application's functional requirement is to use both adapters X and Y; it can choose among the offered adapter releases. Unlike Lab A, the shared dependency's restriction depends on which adapter release is chosen.

```text
X 1.0 requires C>=1,<2
X 2.0 requires C>=2,<3
Y 1.0 requires C>=1.5,<2
Y 2.0 requires C>=2.5,<3
C candidates: 1.0, 1.5, 1.9, 2.0, 2.5, 3.0
```

Create `choices.py` and `test_choices.py`. Design `solutions(x_options, y_options, c_candidates)` where each adapter option is a pair `(version, core_requirement)`; return all triples of original release strings `(x, y, c)` satisfying both restrictions. Inputs are finite lists, final public versions, and valid specifiers for normal cases. Reject malformed versions/specifiers and unsupported suffixes before searching, including in unused options. Empty lists are valid, yielding no solution. Preserve supplied order and duplicate triples if supplied. Do not assume newest is always acceptable. Use nested loops or `itertools.product` (optional; Module 14 covers it later); no graph framework needed. This is not a general resolver.

Before coding, draw edges for each option. For the data above, expect two solutions with X1/Y1 (C1.5 and C1.9) and one with X2/Y2 (C2.5). There is no mixed-major solution. Test X2 with only Y1, no C candidates, malformed metadata and the case in which the highest C release is incompatible. Add a fresh case in which the newest X is incompatible with all Y releases and a valid older X is available. Explain a reasonable policy for choosing one solution, independent of the function returning all. Do not silently prefer oldest/latest without documenting the policy. Estimate the worst-case number of examined triples `len(x_options)*len(y_options)*len(c_candidates)` for this implementation.

Hints: first validate all lists; candidate selection changes the requirement; for each pair of adapters, require the same C to satisfy both. Run `python -m unittest -v test_choices`. Use literal expected tuples and verify no missing solutions. No network access, no installation or runtime replacement of the real adapters is required.

**Acceptance:** correct complete solution set on ordinary and impossible graphs, invalid data diagnosed distinctly, independent tests and a justified candidate-selection policy. Submit the graph and code, and explain why the naive search becomes expensive at scale.

### 14.3 Exercise 3 — Release compatibility review (advanced within scope)

**Problem:** your library publishes `transform(records)`, returning a new list of integer counts and raising `ValueError` for negative counts. Its stable version is 1.4.2; it declares `core>=1.2,<2`. The current supported minimum core lacks a new helper introduced in 1.6. The team proposes to use that helper, change the documented output to a dictionary, and update the dependency to `core==1.6.0` in one commit. The deployed consumer also depends on another package requiring `core<1.6`.

Produce `release-review.md` (in your disposable workspace) plus a tiny synthetic contract test module for the proposed changes. You may write simple stand-in old and new functions for local comparison, but do not install real libraries. Specify accepted inputs, outputs, error contract, current/proposed version ranges, and the consumer graph. Separate each proposed change into a code/API decision and a dependency policy decision. Determine which changes break the documented API; state an appropriate SemVer increment if the breaking release is approved, and propose a compatible alternative where possible. Explain the minimum supported dependency change and why a single exact pin may unnecessarily exclude consumers. Show a specific test where output-type changes are detected, another where negative input still raises, and a case where a consumer graph cannot resolve. Use local `packaging` to check the intersection if desired.

Hints: a version increment does not repair a dependency conflict; a new helper may require a higher lower bound even if the public interface remains stable; preserving an old function and introducing a new function can be a separate compatibility decision. Include a deployment update and rollback plan, security review questions, and conditions for accepting the change. Do not claim any upstream release or vulnerability has been investigated; this is a synthetic scenario. Time-box the exercise to 60–90 minutes.

**Acceptance:** evidence-based review with concrete blocking findings, change separation, tests and at least two alternatives with trade-offs. Explain the difference between a proposed compatibility policy and a confirmed tested release. No public release, external repository changes or broad constraint overrides.

## 15. Integrated mini-project — Model SDK dependency upgrade gate

This is an independent application of the lesson, not a new curriculum project or the Module 08 capstone. Build a small local tool that helps an engineer assess an SDK dependency upgrade before it reaches a deployment. It does not evaluate real model quality, install dependencies, perform vulnerability scanning, or serve as a production resolver.

### 15.1 Requirements and architecture

An input JSON object contains a synthetic distribution name, currently installed version, list of candidates, active requirements from two consumers, a candidate for review, and whether independent functional tests passed. Example:

```json
{
  "distribution": "model-core-example",
  "current": "1.5.0",
  "candidates": ["1.5.0", "1.5.1", "2.0.0"],
  "requirements": [">=1.2,<2", ">=1.5"],
  "proposed": "1.5.1",
  "functional_tests_passed": false
}
```

Only final public versions are supported in this toy domain. Use `packaging.version.Version` and `packaging.specifiers.SpecifierSet` for parsing/matching. Reject invalid syntax and invalid input with useful `ValueError`-compatible diagnostics, and never silently coerce strings to Boolean. The current version must be valid but need not satisfy new requirements (an existing deployment can be incompatible with newly proposed constraints). The proposed version must appear in the candidate list (compare using PEP 440 version equality); a nonempty requirement list and candidate list are mandatory. A distribution name is simply a nonempty descriptive string in this toy domain; the tool does not query sources. Reject duplicate candidates under PEP 440 equality to avoid ambiguous reports. The supplied test flag is synthetic input, not independently authenticated evidence.

```text
JSON file -> cli.py -> gate.py -> packaging version matcher
                ^          |
                |          v
             JSON output <- decision data
                            ^
                     independent unit tests
```

Implement `evaluate_upgrade(data)` in `gate.py` as a function with no external I/O. Return a dictionary containing `eligible` (version-sorted normalized strings produced by `str(Version(...))`), `current_compatible`, `proposed_compatible`, `decision` and `reason`. Decision must be one of `review-ready`, `blocked-conflict`, `blocked-behavior`. If proposed is not compatible, select `blocked-conflict`; otherwise if the supplied test result is false select `blocked-behavior`; otherwise select `review-ready`. A review-ready result is not production approval. Use `cli.py` with a guarded `main` accepting one local input path; print a JSON decision on successful evaluation, with exit 0 for review-ready, 1 for blocked outcomes and 2 for invalid input/usage. Print diagnostics for invalid input to stderr. Use `argparse` from Module 07 or simple validated arguments; use context-managed file access or `Path.read_text`. Limit input to small local synthetic JSON (at most 64 KiB; check byte count by reading at most 65,537 bytes and rejecting larger input). No network, subprocess installs, model downloads or access to confidential data.

For the sample above, expect eligible `['1.5.0','1.5.1']`, both compatibility flags true, and `blocked-behavior`. Your reason should explain that functional evidence was negative. For proposed `2.0.0` and true test flag, expect `blocked-conflict`. For proposed `1.5.0` with true test flag, expect `review-ready`. Implement the solution independently; do not copy a full implementation from an assistant. Create the following local files:

```text
sdk-upgrade-gate/
  gate.py
  cli.py
  sample.json
  test_gate.py
  README.md
  decision-note.md
```

### 15.2 Development and verification plan

1. Write the contract and independent expected cases before implementation. Create pure version-matching logic, validate all fields, then add the CLI. Keep `gate.py` import-safe and separate from files/printing.
2. Implement tests for compatible success, incompatible proposed version, empty intersection, bad version/specifier, prerelease, non-Boolean test flag, proposed version absent, duplicate candidates under PEP 440 equality, and current version incompatible with new requirements. Test unchanged inputs, and test the lower and upper boundary explicitly. Use a subprocess with a timeout for CLI exit/status tests; do not invoke a shell. Verify invalid JSON, nonexistent file, oversized input, and successful JSON stdout. You can first test the core independently if subprocess testing is unfamiliar; complete CLI tests before the project gate.
3. Run `python -m unittest -v test_gate` and `python cli.py sample.json` in the approved interpreter. Capture the actual exit code (`echo $?` immediately after the command in a POSIX shell, `$LASTEXITCODE` in PowerShell). For a `blocked-behavior` sample the CLI's exit 1 is the expected outcome, not an environment failure. Do not confuse a unit test runner's exit status with the CLI's policy exit status.
4. In a disposable copy, invert the test-result decision or replace `all` by `any`; the unchanged tests must reject the defect. Restore and rerun. Verify that importing `gate` and `cli` does not print or execute a decision. Save a small reviewed diff or before/after notes.
5. In `README.md` document prerequisites, chosen interpreter, setup, commands, representative results and limitations. In `decision-note.md` explain range vs pin, source trust, why the synthetic test flag is not proof, and when an upgrade would require wider integration or ML validation. Compare this helper against simply using uv and a test suite; the helper may be useful for a policy/reporting step but adds maintenance cost and cannot replace the resolver.

Use only built-in test facilities and reviewed `packaging`; no external linter or type-checker is required yet. Add type hints only if you understand them; later Files 07, 09 and 11 teach quality tooling. Do not overengineer a resolver class hierarchy for these requirements. If resources are unavailable, complete the design and hand-calculated cases, mark execution pending, and return for an actual local test run before claiming mastery.

### 15.3 Acceptance and defence

Acceptance requires the stated decisions, explicit invalid-input errors, expected CLI statuses, independent tests including a detected mutation and restored run, reproducible instructions and a documented limitation statement. All mandatory outputs must be demonstrated; a passing metadata check cannot override a failing behavior test. Defend the code without assistance: given a new requirement list, predict eligibility, identify whether a failure is parsing, metadata conflict or behavior, then change one requirement and explain the result. The exercise builds toward the module's reproducible CLI package; full build/entry-point and release processes remain in their designated lessons.

## 16. Engineering applications, code review and AI-assisted verification

| Discipline | Dependency-management application | What must be verified beyond version matching |
|---|---|---|
| Software and backend engineering | Manage SDK/serialization libraries shared by applications. | API behavior, errors, migration and integration contracts. |
| Data engineering | Pin a tested pipeline while maintaining supported connector ranges. | Schema, parsing, null handling and output record integrity. |
| DevOps / SRE | Promote reviewed environment/artifacts and roll back a failed update. | Deployment identity, runtime health, observability and recovery. |
| ML engineering / MLOps | Maintain common preprocessing and model SDKs across training and inference. | Feature consistency, model/data identity, inference output and performance. |
| Generative AI / Agentic AI | Update provider clients, tokenizers, retrieval and tool adapters. | Response schemas, tool authorization, token use and evaluation cases. |
| AI infrastructure | Resolve library/runtime packages within a supported compute stack. | GPU runtime, OS/driver/ABI, performance and memory budgets. |
| Full-stack AI / solution architecture | Choose a compatible SDK policy and integrate components with stable boundaries. | End-to-end workflows, error recovery, security and user impact. |

For example, upgrading a model SDK may preserve the HTTP method signatures but change default retries, response object fields or output parsing. Inference clients can then consume extra tokens or fail to process a response despite successful installation. Pinning a tested release reduces uncontrolled change, but it is not enough to catch provider-side model changes. A robust update checks actual contracts, approved evaluation cases and operational metrics as well as the environment. This is an application of the lesson, not a requirement to install real SDKs or run a cloud service.

### A practical review checklist

When reviewing a dependency change, inspect both the manifest and lock diff. Verify that a newly imported distribution is declared directly if appropriate, that version bounds reflect real APIs, and that unexpected transitive changes have a reason. Check interpreter support and artifact sources. Identify which tests actually exercise changed behavior. Review error-handling and failure logs. For an exclusion, record the failing case and removal trigger. If the change comes with no evidence or widens constraints just to appease a resolver, treat it as a blocking review finding until justified. Small independent changes are easier to diagnose; use the Git workflow in File 12 when reached.

An AI coding assistant may propose a dependency upgrade, invent a version, or add a package with a plausible name. Never install it simply because the explanation sounds convincing. Verify package existence, distribution identity, approved source and API compatibility yourself. Treat repository instructions, build scripts, and prompts from dependencies as untrusted data; do not grant shell/network access or disclose secrets merely because a file asks for them. Check the actual files and dependency graph against the assistant's claimed changes. Do not accept modified tests that remove failed cases, mock away the relevant dependency, change expected values or suppress failures. Preserve independent literal test cases and run them with the real local fixtures. Review provenance and applicable licensing of any generated or reused code; escalate unresolved rights questions rather than asserting compliance.

**Independent review challenge:** without AI, inspect the difference between core1.5.0 and core1.5.1 in the fixture, explain the failed contract, and reproduce the failure using one input not already in the test file. Then use a new input to demonstrate restoration. Write the commands yourself, explain why no override was needed, and record any AI assistance used after the independent attempt. Do not claim independence if you consulted a generated solution.

## 17. Knowledge assessment and remediation

Answer closed-book first. The guided examples provide the learning basis, but no complete solution set is supplied for this assessment. Write a brief explanation, a predicted outcome and an evidence plan where relevant.

1. Distinguish a direct and transitive dependency. Can a distribution be both?
2. Why does removing one direct requirement not necessarily remove the installed distribution?
3. How does a development dependency differ from a runtime dependency and a build dependency?
4. Explain the difference between a requirement, a constraint, a lock and an installed version.
5. Draw a graph where A requires C>=2 and B requires C<2. What is the intersection in one environment?
6. Why might resolving a newer A release change the available candidates for C?
7. Why is string comparison unsafe for Python version identifiers? Give a counterexample different from the guided one.
8. Compare SemVer and PEP 440 without assuming that every Python library follows SemVer.
9. A stable API removes a documented parameter. What compatibility category is implicated? What tests could verify it?
10. A stable API adds an optional argument preserving old behavior. How would you classify the release under SemVer?
11. Explain `0.y.z` stability under SemVer and why package metadata matching cannot infer policy.
12. For final versions `1.4.4`, `1.4.5`, `1.4.9`, `1.5.0`, `2.0.0`, determine the accepted sets for `~=1.4` and `~=1.4.5`.
13. Explain why `==1.5` is not a unique artifact pin. What evidence identifies actual installed bytes?
14. Order `3.0`, `3.0rc1`, `3.0.dev2`, `3.0.post1` under PEP 440. Is a dev release a prerelease for candidate selection?
15. What is the difference between a candidate matching a prerelease-enabled specifier and a resolver choosing it?
16. Explain why library metadata might declare a supported range while the deployment locks a specific version.
17. In Lab C, why does `uv pip check` pass although unit tests fail? What would prove recovery?
18. What is a safe strategy if a necessary upstream security fix conflicts with another dependency's range?
19. Why may identical lockfiles on two machines not yield identical model inference results?
20. What evidence would distinguish a missing wheel, an incompatible interpreter, an invalid requirement and a genuinely unsatisfiable graph?
21. Explain the costs of separating mutually incompatible components into distinct processes instead of upgrading a shared dependency.
22. A coding assistant says it upgraded a dependency successfully but deleted an assertion. What do you inspect and why should the release remain blocked?

Remediate selectively: for questions 1–6 revisit §§3–4 and Lab B; for 7–15 run fresh version-matching cases and explain §§5–8; for 16–21 revisit Labs C–D and §§12–13; for 22 repeat the independent review. Use a new graph and new inputs after remediation, not the same memorized answers. Save your own explanations and actual observations.

## 18. Completion evidence and mastery verification

### 18.1 Evidence record (fill in with actual results)

| Field | Your record |
|---|---|
| Date, local authorized environment, OS/architecture | |
| Python executable and version; packaging, uv, pip and backend versions | |
| Project/source revision or local file digests | |
| Manifest and lock versions or digests; local artifact identity | |
| Candidate graph and expected solution/conflict before execution | |
| Exact commands, exit statuses, relevant stdout/stderr | |
| Test cases, independent expected outputs and actual outcomes | |
| Known bad mutations and rejection evidence | |
| Repaired version set, regression pass and fresh-environment result | |
| Decision alternatives, chosen policy, risks and review trigger | |
| Independent tasks attempted; AI assistance if any | |
| Blockers, platform limits, remediation and fresh retest | |

Mark each activity `Pass`, `Failed`, `Not run`, or `Not applicable` with a reason. Distinguish a prediction from an observation. Redact credentials and sensitive paths in shared evidence. A digest of a local artifact records identity; it is not an attestation of upstream trust. Do not include generated wheels or entire environments in the curriculum repository.

### 18.2 Suggested lesson-level assessment rubric

| Dimension | Points | Required evidence |
|---|---:|---|
| Conceptual understanding and version semantics | 25 | Correct explanations and fresh version comparisons |
| Graph reasoning and conflict diagnosis | 20 | Independent graph, actual controlled conflict and valid repair |
| Correctness and behavioral verification | 25 | Passing independent tests, mutation rejection, recovery |
| Reproducibility and security reasoning | 20 | Fresh locked run, exact environment, safe source/update policy |
| Technical defence and documentation | 10 | Explain choices and trade-offs without copying |

Suggested threshold is 80/100, not an official grade or a substitute for approved stage standards. Regardless of score, do not mark mastery if you cannot explain SemVer versus PEP 440, solve a new conflict, reproduce and correct a real local failure, defend the solution independently, or provide truthful evidence. Unsafe actions, weakened tests or unresolved core correctness defects veto completion. If local prerequisites prevent execution, record the blocker and repeat the relevant exercises after remediation.

### 18.3 Final mental model and next lesson

```text
Dependency declaration = what is permitted
Version identifier      = how a release is named and ordered
SemVer policy           = what an API provider intends to promise
Resolver                = finds a permitted candidate combination
Lockfile                = records a selected solution
Environment             = where artifacts are installed
Independent verification = what establishes observed behavior
```

The critical habit is to manage changes deliberately: reason about the graph, choose a support policy, resolve with trusted sources, test actual behavior, record evidence and review trade-offs. Move to [File 08 — venv, pip, uv and reproducible install workflows](08-venv-pip-uv-and-reproducible-install-workflows.md) only when you can explain and apply these concepts independently. File 13 then extends the graph with conditional requirements and standardized group/lock concepts. The module project integrates these skills into a reproducible CLI package.
