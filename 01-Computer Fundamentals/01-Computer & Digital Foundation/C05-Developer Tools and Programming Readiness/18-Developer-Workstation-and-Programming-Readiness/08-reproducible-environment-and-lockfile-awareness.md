# Module 18 — Lesson 08: Reproducible Environment and Lockfile Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**File:** `08-reproducible-environment-and-lockfile-awareness.md`

## 1. Lesson orientation, learning objectives and prerequisites

### 1.1 The engineering problem

In Lesson 05 you learned to identify the actual interpreter. Lesson 06 established project-local dependency isolation. Lesson 07 explained how package installers and resolvers select and install software. This lesson connects those ideas into a repeatable development workflow.

Imagine that you build a small data-processing program today. It works on your workstation. Three months later, a colleague downloads the same source files, creates an environment and installs the named libraries. The program fails, even though neither of you changed the source code. Why? Perhaps the interpreter changed, a dependency range allowed a new release, an indirect dependency was updated, or a platform-specific binary is unavailable. Source code alone does not describe all the software needed to run a project.

A reproducible environment is an environment that can be reconstructed from sufficiently specified inputs, within a stated compatibility scope, and verified against defined expectations. Reproducibility is not simply making a copy of a folder. It is a process involving a description of the intended environment, an actual reconstruction and a comparison of evidence.

Here you will create two fresh, dependency-free virtual environments, verify the same supplied program in both and compare their software inventories. You will also learn to read dependency declarations and lockfiles. If an approved uv installation is available, you can generate and verify a real lockfile for a separate project without downloading third-party packages. You do not need to write an application, publish a package, use a cloud service or manage a production dependency graph.

### 1.2 Learning objectives

By the end, you should be able to:

- Explain environment reconstruction, repeatability, portability and behavioral verification, including their limitations.
- Distinguish direct dependencies, transitive dependencies, dependency declarations, version ranges, pins, environment markers and resolved versions.
- Read a small `pyproject.toml` and a requirements file, and distinguish each from an installed-state snapshot.
- Explain why `pip freeze` is not a resolver-generated lockfile, and what its default exclusions and `--all` option mean.
- Explain what `pip check` verifies and what it cannot establish.
- Recognize the purposes of `uv.lock` and the standardized `pylock.toml` format without treating them as interchangeable.
- Explain the sequence of declaration, resolution, locking, synchronization and verification.
- Recognize the roles of interpreter compatibility, platform-specific artifacts, hashes, source provenance and tool versions.
- Reconstruct a dependency-free workspace using the same approved base interpreter and independently created environments.
- If uv is available and approved, check an offline lock, synchronize a disposable project and verify its actual interpreter and behavior.
- Diagnose stale locks, inconsistent environments, unavailable artifacts and mismatched runtime assumptions safely.
- Document what was observed, what remains unverified and what should be tracked for later software and AI projects.

### 1.3 Prerequisite checkpoint

| Earlier topic | Required understanding | Recall question |
|---|---|---|
| Module 10 — filesystems and persistence | File trees, paths, text files, backups and integrity | Does copying a directory guarantee that its executables will still work elsewhere? |
| Module 11 — terminal and shell | Working directory, command arguments, standard streams and exit status | Which directory does a relative path use? |
| Module 12 — programs and runtimes | Program, interpreter, standard library and runtime | Is the standard library installed as a separate third-party requirement? |
| Module 14 — security and reliability | Trusted sources, least privilege, credential protection | Does a matching hash prove that code is safe? |
| Lesson 05 | Version, executable, PATH and import search | Can two environments report the same Python version but contain different packages? |
| Lesson 06 | Virtual environments, prefixes, direct execution and activation | Must a venv be activated to use its Python? |
| Lesson 07 | Package distributions, dependency resolution, pip and uv | What is a transitive dependency? |

**Recall answers:** No; the executing process's working directory; normally no, it accompanies the interpreter; no; yes; no; a requirement introduced through another dependency. If any answer is unclear, review the corresponding earlier lesson before proceeding. Version control operations will be taught in Lessons 10–12 and 16; here you will only learn which files should eventually be versioned.

### 1.4 Scope and study sequence

Follow sections 2–5 conceptually before running any commands. Use section 6 as the command reference, section 7 as the guided activity, sections 8–9 for reasoning and troubleshooting, then complete sections 10–12 without copying the guided answers. Advanced build systems, publishing, resolver algorithms, enterprise dependency governance, CI/CD and cross-platform lock maintenance are deferred. No independent Python programming is required.

## 2. Fundamental concepts — what must be reproduced?

### 2.1 Environment versus environment description

A Python development environment includes the interpreter and its runtime libraries, installed distributions, configuration and the operating context in which code executes. A description of that environment is a collection of files and recorded assumptions from which another environment can be constructed.

```text
Environment description                     Actual environment
-----------------------                     ------------------
Source files                                Executable Python
Python requirement + selected version       Standard library
Dependency declarations / resolution   -->  Installed distributions
Setup instructions                          Local environment directories
Platform and tool assumptions               Runtime settings
Expected behavior                           Running program
```

The arrow means reconstruction, not a file-for-file copy. The description is an input; the environment is the result of applying it. Verification compares the result with expectations.

A virtual environment provides a separate location for project packages. It normally still uses the base installation's standard library and depends on that Python installation. The environment may contain executable links, copies and scripts referencing local paths. Moving a venv or copying it across operating systems is therefore not a generally reliable way to reproduce a project. Recreate it in the target location instead.

### 2.2 Four related engineering properties

| Property | Practical meaning here | Example | What it does not establish |
|---|---|---|---|
| Isolation | Project-specific dependency state | Two venvs have separate package directories | A security sandbox |
| Repeatability | Repeating a procedure under the stated conditions gives matching selected results | Same machine, same Python, same Hello World result | All possible outputs agree |
| Reproducibility | Another authorized environment can be reconstructed from specified inputs and verified within a defined scope | A colleague follows the README using matching Python and dependencies | Every machine will behave identically |
| Portability | The project or its description can be used across defined platforms | A lock describes Linux and Windows dependency alternatives | Binary files or copied venvs run everywhere |

These terms have more specialized definitions in scientific research and reproducible-build engineering. In this lesson we use the operational meanings in the table. Always state the exact property tested. Reproducing stdout for a one-line program is much narrower than reproducing a trained model or obtaining bit-for-bit identical compiled artifacts.

### 2.3 Direct and transitive dependencies

A direct dependency is one explicitly requested by your project. A transitive dependency is required through one or more other dependencies.

```text
Project
  |-- A (direct)
  |     `-- C (transitive)
  `-- B (direct)
        `-- C (also transitive)
```

A and B share C. A resolver must consider requirements imposed on C by both. If your project itself declares C, then C is also a direct dependency of the project. These classifications depend on the relationship to a particular project, not on a permanent property of the package.

The standard library is supplied with Python and is not ordinarily listed as an external project distribution. An empty dependency declaration does not mean Python has no libraries. It means the project declares no external dependencies in that declaration.

### 2.4 Version constraints and version selection

A constraint limits the acceptable versions; a resolution chooses actual compatible versions. The following names and versions are fictional and are never to be downloaded.

| Requirement string | Meaning for ordinary final releases | Examples |
|---|---|---|
| `example-library>=1,<2` | At least 1 and below 2 | 1.0, 1.4 and 1.5 fit; 2.0 does not |
| `example-library==1.4` | Equality to the specified version under Python version matching rules | 1.4 fits; 1.5 does not |
| `example-library>=1.4` | Lower bound; no upper bound specified | 1.4 and 2.0 may fit |
| `example-library~=1.4.0` | Compatible release within the 1.4 series, at least 1.4.0 | 1.4.2 fits; 1.5.0 does not |

Real packaging also has rules for pre-releases, post-releases, local version identifiers and normalization. For example, `1.4` and `1.4.0` compare as equivalent release numbers under Python's version rules. Do not infer that a string pin selects exactly one byte sequence or filename. A distribution release may have several wheels and a source archive.

A version range expresses flexibility, not a promise that every permitted version has been tested. A pin reduces version-selection variation but does not freeze the entire transitive graph, interpreter, native libraries or artifacts unless these are separately addressed.

### 2.5 Worked example — time changes the resolution

Suppose the declaration says `example-library>=1,<2`. On Day 1, available compatible final releases are 1.2 and 1.4. A hypothetical resolver selects 1.4. On Day 2, version 1.5 is available; a new resolution may select 1.5. Neither violates the declaration. The selected version can also depend on other constraints and resolver policy.

| | Day 1 | Day 2 without previous lock | Day 2 using valid lock from Day 1 |
|---|---|---|---|
| Declared range | `>=1,<2` | `>=1,<2` | `>=1,<2` |
| Compatible releases | 1.2, 1.4 | 1.2, 1.4, 1.5 | 1.2, 1.4, 1.5 |
| Illustrative selection | 1.4 | 1.5 | 1.4 |

The final column assumes the locked version and artifact remain available, the lock matches the project and target, and the installation succeeds. A lock is a deliberate choice to retain a known resolution, not a requirement to keep it forever.

### 2.6 Worked example — constraints across a graph

Suppose A 1.0 requires C `>=1,<3` and B 2.0 requires C `>=2,<4`. Available C releases: 1.5, 2.1, 2.8 and 3.0.

1. A accepts 1.5, 2.1 and 2.8.
2. B accepts 2.1, 2.8 and 3.0.
3. Their intersection contains 2.1 and 2.8.
4. A hypothetical valid selection is C 2.8; C 2.1 also satisfies the constraints.
5. A resolved record might therefore include A 1.0, B 2.0 and C 2.8.

If B instead required C `>=3`, there would be no shared version satisfying both requirements. Pinning C 2.8 cannot make that conflict disappear. A resolver may need to select different compatible releases of A or B if allowed; otherwise the requirements must be reconsidered. Never bypass a dependency conflict merely to force an install.

## 3. Dependency declarations, snapshots and lockfile formats

### 3.1 The artifact map

```text
Human-maintained intention       Resolver output             Observed state
--------------------------       ---------------             --------------
pyproject.toml              -->  uv.lock or pylock.toml --> Installed packages
requirements input             (tool-dependent)             pip list / freeze
Python compatibility rules                                  pip check
        |                                                        |
        +----------- README and expected behavior ---------------+
```

The distinction is by purpose, not only filename. A requirements file can be hand-authored, generated with pins, or derived from a lock; inspect how it was produced before deciding how to use it. Some lock formats can be used as installation inputs by supporting tools. A lockfile is not the installed environment, and an installed inventory does not by itself establish a valid resolution for a different machine.

### 3.2 `pyproject.toml` — a project declaration

TOML is a structured text format. Square brackets introduce a table; a key and value use `=`; strings are quoted; an array uses square brackets and comma-separated items. In this lesson you only need to recognize these elements.

**Illustrative only — fictional package names, not installation instructions:**

```toml
[project]
name = "example-workspace"
version = "0.1.0"
requires-python = ">=3.10,<4"
dependencies = [
    "example-library>=1,<2",
    "example-report>=2,<3",
]
```

| Field | Meaning |
|---|---|
| `[project]` | Standard project metadata table |
| `name` | Name of this project, not an instruction to install a remote package with that name |
| `version` | Version of this project, not the Python version |
| `requires-python` | Declared range of compatible Python versions |
| `dependencies` | Direct runtime dependency specifiers declared for this project |

A project may have other sections for tooling, build requirements, optional dependencies or dependency groups. They can influence the complete environment. You do not need to create such sections in the core exercise. `requires-python` is a compatibility declaration, not proof of the Python version actually used, nor an installation command by itself. A project can support a range while a particular execution records an exact interpreter version. The examples use a lower bound of 3.10 for illustration; it is not a recommendation to install that release or a mandatory curriculum version. Use an approved, currently supported, compatible Python.

### 3.3 Requirements files

A pip requirements file contains installation inputs in pip's supported format. `requirements.txt` is a conventional filename, not a universal standard for all package managers. Here are two paper examples.

**Input with ranges (fictional):**

```text
example-library>=1,<2
example-report>=2,<3
```

**Pinned list (fictional):**

```text
example-library==1.4
example-report==2.2
example-shared==3.1
```

The first describes allowed versions. The second contains selected versions and includes an indirect dependency. A fully reviewed pinned list can improve repeatability within its applicable scope; it is still not automatically a complete cross-platform lock. A requirements file may also contain options, local paths, URLs or references to other files. Do not execute an unknown requirements file simply because it contains text. Installation can run build code and obtain untrusted artifacts. Review its provenance, contents, compatibility and intended target first.

A constraints file has a different purpose in pip: it restricts versions considered for packages required elsewhere, rather than requesting installation merely by naming a package. The detailed workflow is deferred to later packaging studies.

### 3.4 `pip list`, `pip freeze` and `pip check`

| Command | Main purpose | Limitation |
|---|---|---|
| `python -m pip list` | Human-readable inventory of installed distributions and versions | Does not identify which were intended direct dependencies |
| `python -m pip freeze` | Reports installed distributions in requirements-style output | Not a solver-produced lock or a portability guarantee |
| `python -m pip freeze --all` | Includes the bootstrap tools normally omitted by default | Still not a complete system or runtime inventory |
| `python -m pip check` | Checks installed distributions for missing or incompatible declared requirements | Does not test application behavior, security or correspondence to every project declaration |

Use the Python executable of the intended environment, not an ambiguous global pip. The default `freeze` output excludes some bootstrap packages: pip's documented behavior for Python 3.11 and earlier omits pip, setuptools, wheel and distribute, while for Python 3.12 and later it omits pip. Verify applicable pip-version behavior when using older software. Consequently a fresh venv with only pip on a newer Python can produce no lines from `pip freeze`; this is expected, not automatically an error. `--all` is useful when comparing tooling as part of an inventory.

**Illustrative snapshot:**

```text
example-library==1.4
example-report==2.2
example-shared==3.1
```

A freeze records installed state at the time of inspection. It may contain an unnecessary package, a local editable installation or a direct reference rather than an ordinary version pin. It does not record why each package was chosen, solve a graph, or generally record artifact hashes, all platform alternatives or interpreter constraints. A freeze from an unhealthy environment can faithfully record an unhealthy state. The result may contain private paths or credential-bearing URLs; inspect privately before sharing. Never blindly use or publish a freeze from a shared or production environment.

`pip check` normally exits zero when no broken installed requirements are detected and nonzero for detected inconsistencies. A successful check on an empty environment does not prove a separate project's missing dependencies are satisfied; the tool checks installed distribution metadata. It is not an import test, a security scanner or an application test.

### 3.5 What a lockfile records

A lockfile is a machine-readable record of resolved dependency choices in a particular tool or standard format. Depending on the format, it can include selected versions, relationship information, markers, supported interpreter range, artifact sources, hashes and other metadata. Different formats have different semantics: do not assume every lock contains every field.

The following is a **conceptual diagram**, not valid lockfile syntax and not a file to install:

```text
Resolution record
  Project Python compatibility: stated range
  Package A: version 1.0
    requires C: version selected for applicable target
  Package B: version 2.0
    requires C: version selected for applicable target
  Package C: version 2.8
    artifact: compatible wheel or source distribution
    integrity: recorded digest where provided
    condition: applicable Python/platform markers
```

The record helps a supporting installer select previously resolved software instead of making unrelated new choices. It can still fail if an artifact is missing, incompatible, inaccessible or not trusted. A lock does not execute code or verify that the project behaves correctly.

### 3.6 `uv.lock` and `pylock.toml`

| Aspect | `uv.lock` | `pylock.toml` |
|---|---|---|
| Format | uv-specific project lock format | Standardized Python packaging lock format (PEP 751) |
| Intended use | uv project resolution and synchronization | Interoperable resolved installation inputs for tools that support the specification |
| Target handling | Universal resolution can record alternatives across marker-defined Python/platform conditions | Format can represent target applicability, selected packages and artifact information under its specification |
| Generation and use | uv project commands, including `uv lock` and `uv sync` | Depends on the chosen compatible tool and release |
| Important limit | Does not guarantee every OS, native dependency, hardware or runtime scenario works | Standardization does not mean all tools or older versions implement it or produce identical locks |

A uv project lock is designed to capture relevant alternatives across supported environments rather than just the packages installed on the current machine. The actual subset installed depends on the environment and selected options. For example, marker conditions can select different packages for different Python versions. A universal resolution is not universal executable compatibility.

The standardized format uses TOML and has defined fields and validation requirements. The conventional name is `pylock.toml`; named variants are also permitted by the specification. Do not rename `uv.lock` to `pylock.toml`: different schemas require a compatible export or generation workflow. Some pip versions provide lock-related functionality and support for the standardized format; this is version-dependent. Do not confuse such functionality with `pip freeze`, and do not assume that a command exists in your installed pip without checking. Advanced lock generation/export and cross-tool conversion are not required here.

In the optional exercise, let uv generate the actual `uv.lock` and read what exists. Do not invent package records, hashes or a fixed lockfile layout. Even a dependency-free project has a meaningful lock because it records a resolution and project metadata. It may contain a project record rather than external packages.

### 3.7 Comparison and worked classification

| Item | Question it answers | Classification |
|---|---|---|
| `requires-python = ">=3.10"` | Which Python versions are declared acceptable? | Compatibility declaration |
| `example-library>=1,<2` in project metadata | Which direct dependency versions are permitted? | Dependency declaration |
| `example-library==1.4` from `pip freeze` | Which version is installed in this observed environment? | Installed-state snapshot |
| The same pin in a reviewed requirements file | Which version is requested by the installer? | Pinned installation input |
| A generated `uv.lock` | What resolution should uv use for this project? | Tool-specific lock |
| A valid generated `pylock.toml` | What resolved installation data is represented in the standard format? | Standardized lock |
| `.venv/` | What local environment was actually created? | Generated environment |
| README and observed output | How can I reconstruct it, and did it satisfy selected expectations? | Procedure and verification evidence |

Notice how identical strings can have different roles depending on provenance. A pinned requirements line is not inherently a lock record simply because it contains `==`.

## 4. Internal working mechanisms — from declaration to verified environment

### 4.1 Resolution and synchronization are different operations

```text
Project description + compatibility scope + available metadata
                           |
                           v
                   Dependency resolver
           (constraints and candidate selection)
                           |
                           v
                     Resolved lock
                           |
                  target Python and platform
                           |
                           v
                  Installer / synchronizer
                           |
                           v
                  Project-local environment
                           |
             identity + inventory + behavior checks
                           |
                           v
                    Verification report
```

Each stage has a distinct responsibility. The declaration expresses intent. The resolver explores candidate distributions and their requirements, evaluating applicable constraints and compatibility information. A lock-producing workflow serializes the selected resolution. Installation selects and obtains the required artifacts for the target, and places their contents into the environment according to the installer and packaging rules. Synchronization may also remove packages that are not part of the selected environment. Verification examines what actually happened rather than assuming the intended state was achieved.

A failed resolution does not mean the interpreter is broken. A successful resolution does not mean every artifact is available or installable. A successful installation does not establish that the correct interpreter will later execute your application. A successful program exit does not establish that its output meets the intended contract. These are different engineering checkpoints.

### 4.2 The interpreter and platform are part of the input

A resolver may encounter a distribution that supports Python 3.11 but not a newer release, or an artifact that is built for one operating system and processor architecture only. A `requires-python` restriction expresses a version condition. Environment markers express conditions attached to particular requirements.

**Illustrative declaration — fictional names; read only:**

```toml
[project]
name = "example-platform-demo"
version = "0.1.0"
requires-python = ">=3.10,<4"
dependencies = [
    "example-core>=1,<2",
    "example-windows-helper==2.0; sys_platform == 'win32'",
    "example-compat-helper==1.0; python_version < '3.12'",
]
```

Here the first requirement applies without the shown marker restrictions. The second applies when the marker `sys_platform` equals `win32` (this is the conventional Python marker value for Windows, not a claim of a 32-bit processor). The third applies when the marker expression evaluates true for the target Python version. The marker `python_version` represents the major/minor version; full-version conditions use a different field. Markers do not download software themselves. A resolver evaluates applicable requirements as part of choosing a resolution.

| Example target | `example-core` | Windows helper | Compatibility helper |
|---|---|---|---|
| Windows with Python 3.11 | Required | Required | Required |
| Windows with Python 3.12 | Required | Required | Not selected by this marker |
| Linux with Python 3.11 | Required | Not selected by this marker | Required |
| macOS with Python 3.12 | Required | Not selected by this marker | Not selected by this marker |

These are results of the shown marker expressions only, not proof that any package exists or is compatible. Other dependencies could independently require the same helper. A platform marker can express architecture conditions as well; processor identifiers may differ by environment. A distribution's wheel compatibility tags are a separate mechanism: a wheel must be acceptable to the target Python implementation, ABI and platform. Two machines may both install release 1.4 but receive different wheel files. Source distributions may be built using different compilers or external libraries.

### 4.3 Lock freshness, environment consistency and behavior

Treat these as three separate questions.

| Question | Evidence | A counterexample |
|---|---|---|
| Does the lock still match the declaration? | Tool-specific freshness check | Someone adds a dependency to project metadata but does not update the lock |
| Does the environment match the desired state? | Synchronization result and environment verification | A valid lock exists, but a package was manually installed or removed |
| Does the program behave as required? | Output and other appropriate tests | All dependency versions match but an input file is missing |

For uv, `uv lock` creates or updates the lock; `uv lock --check` checks whether a resolution would leave the lock up to date. It is not a check of installed packages. A newly available version does not by itself make a compatible existing lock stale. A changed requirement can invalidate the lock, but a constraint change that still permits the existing selection need not require a new version selection. Let the tool evaluate the applicable metadata rather than guessing from timestamps.

`uv sync --locked` requires an up-to-date lock and synchronizes the project environment without silently updating the resolution. By default uv performs exact synchronization, so extraneous packages may be removed. This is why the optional exercise uses a separate disposable project. `--frozen` has different semantics: it uses the existing lock without checking freshness. It is not a stronger verification option than `--locked`. Do not use it to conceal a known mismatch. Some project operations, including `uv run` without appropriate options, can lock and sync automatically. Treat them as potentially state-changing, not as pure inspection.

### 4.4 Artifact integrity and provenance

An artifact is a specific installable distribution file, such as a wheel or source archive. A cryptographic hash is a digest calculated from bytes. An expected digest obtained from an approved source can help verify that received bytes match the expected artifact. It does not prove the source is legitimate, the code is benign, the package has no vulnerabilities, or the package will work on your platform. A compromised publisher could distribute harmful software and a matching hash.

```text
Reviewed artifact identity + trusted expected digest
                           |
               compare with computed digest
                           |
            match? ----- no -----> stop and investigate
               |
              yes
               |
      integrity evidence for these bytes
      (not proof of safety or correctness)
```

A lock may record multiple compatible artifacts and their hashes. Different targets can legitimately install different artifacts from the same release. Hash-checking modes in supporting installers can strengthen reproducibility if all required artifacts and trusted hashes are correctly specified. Do not calculate a fresh hash for an unexpected download merely to silence a mismatch. Do not disable verification or use unauthorized indexes. An actual hash-checking installation is outside the core dependency-free lesson.

### 4.5 Reproducibility boundary — same dependencies are not everything

Think of an ML training job. The inputs include more than Python distributions:

```text
Code revision + data version + dependency resolution + Python version
        + OS / CPU / GPU / drivers + native libraries + configuration
        + random seeds / numerical settings + execution procedure
                                  |
                                  v
                           Model training
                                  |
                                  v
                   Metrics, artifacts and observations
```

Different numerical libraries, GPU drivers, thread scheduling, input order, random operations and hardware kernels may produce differences even with matching package versions. A backend service may require database state, configuration or remote APIs. A data pipeline may read a changed input dataset. Lockfiles help control a subset of the inputs; they do not capture the entire system or guarantee identical outcomes. In later modules you will learn how to define suitable test and numerical tolerances, capture code and data revisions and control deployment infrastructure. Here your verification contract is much smaller: matching runtime version, fresh isolated environments and exact supplied text output plus process status.

## 5. Reproducibility design, trade-offs and evidence

### 5.1 What belongs in a project versus local generated state?

```text
example-project/              # source and reproducibility description
|-- hello.py                  # provided source
|-- README.md                 # setup, execution, expected behavior
|-- pyproject.toml            # if using project metadata
|-- uv.lock                   # if using uv project lock workflow
|-- requirements.txt          # if using a reviewed requirements workflow
|-- .gitignore                # later version-control lesson
`-- .venv/                    # generated local state, not committed
```

This is a conceptual example, not a requirement to maintain all three dependency files. Choose a coherent workflow. A requirements export, when needed, should have a clear generation process and relationship to the authoritative declaration/lock. Avoid three independently edited, competing dependency sources.

| File or record | Normal treatment in a small project | Why |
|---|---|---|
| Source and safe setup README | Preserve and later version | Defines code and reconstruction procedure |
| Project declaration | Preserve and later version | Defines intended compatibility and dependencies |
| Application lockfile, when used | Preserve and later version after review | Shares the selected resolution |
| Reviewed requirements file | Preserve when part of chosen workflow | Reconstructs or constrains intended installs |
| `.venv/` and caches | Recreate or retain locally as authorized; do not version | Generated, machine-dependent state and resource cost |
| Private inventory, logs and raw paths | Keep in private evidence; share redacted summaries only | May expose user paths, source URLs or credentials |
| Secrets and private keys | Do not place in a project record or lock | Protect credentials and access boundaries |

For a library intended for others to consume, broad compatibility declarations and a locked development/test environment can serve different purposes. A library's own development lock does not necessarily govern a consuming application's resolution. You do not need to publish a library in this lesson.

### 5.2 Flexibility versus stability

| Design choice | Benefit | Cost or limitation |
|---|---|---|
| Broad version range | Allows compatible updates and easier combination with other requirements | Different resolution over time; needs testing |
| Exact version pin | Reduces chosen-version variability | Can become outdated; does not identify all artifacts |
| Locking the graph | Preserves transitive choices and other recorded conditions | Needs intentional updates and compatible tooling |
| Universal lock | Records alternatives for defined target conditions | Targets and native dependencies still require validation |
| Fresh environment | Exposes hidden dependence on previous installed state | Takes time and storage; may need artifacts |
| Reusing existing environment | Faster iteration | Hidden or extraneous state may mask missing dependencies |
| Offline practice | Low cost, avoids unauthorized downloads | Cannot prove availability of external artifacts |

Do not equate stability with never updating. A locked version may contain a known vulnerability or lose compatibility. Plan updates deliberately: inspect the intended changes, use the owning resolver, review the changed lock, reconstruct a fresh test environment, verify behavior and record the decision. Do not routinely delete a lock and resolve from scratch as a troubleshooting shortcut. Detailed update policies and automated checks belong to later modules.

### 5.3 Minimum reconstruction contract

For a minimal project record:

- Source files and their intended contents.
- Python implementation and selected exact version; declared compatible range if applicable.
- Operating system and architecture, and relevant external libraries if any.
- Dependency strategy (dependency-free, requirements-driven, or lock-based).
- Relevant tool versions and approved source policy.
- The procedure to create a fresh environment and the command to run the supplied program.
- Expected stdout, stderr and exit status for the chosen verification case.
- Actual observations and limitations, with dates and evidence classification.

Do not include machine-specific absolute paths in portable instructions; describe how to discover the local path. Keep private actual paths in private notes, redacting them for sharing. The contract should distinguish a declared Python range from the version actually tested.

### 5.4 What evidence means in this lesson

| Evidence class | Meaning |
|---|---|
| SUPPLIED | Fixture code or instructions given to you |
| EXPECTED | Predicted output or state based on defined behavior |
| ILLUSTRATIVE | Fictional graph, version list or example scenario |
| OBSERVED | Personally executed or inspected result with scope and timestamp |
| PENDING | An unavailable or unauthorized check |

A predicted `True`, a paper lockfile or a copied transcript is not an observed result. A command executed in a different environment is not proof about your workstation. A successful dependency-free experiment demonstrates minimal reconstruction only; do not extrapolate to arbitrary third-party packages or a GPU workload.

## 6. Tools, commands and cross-platform procedures

### 6.1 Safety and platform contract

Use an authorized local computer, an approved editor and the interpreter verified in Lesson 05. The core exercise uses two new venvs and bundled pip. No external package install, administrative privileges, cloud account, GPU or paid service is required. Check available disk space and create only new learner-owned directories. Do not change system-managed Python, shell execution policy, global PATH, private package configuration or an existing project environment.

Use Bash/zsh commands on an appropriate Unix-like shell, or PowerShell commands on Windows. Windows Command Prompt syntax is not PowerShell syntax; use the separate notes below. WSL uses its Linux interpreter and directory layout; do not reuse Windows venvs inside WSL. The commands assume trusted shell/tool configuration from earlier lessons. If a managed policy, unusual environment variable, alias, wrapper, existing directory or unauthorized network operation is encountered, stop and consult the environment owner. Do not bypass a restriction to complete the activity.

### 6.2 Choose and verify the base interpreter

In a newly opened terminal without an activated virtual environment, use the identity procedure from Lesson 05. The example assumes `python3` has already been verified on Unix-like systems or `python` has been verified on Windows. A Windows launcher/manager may choose another runtime or initiate downloads under certain configurations. Do not run an unresolved alias or manager that might install Python; use the verified executable directly if needed.

Bash/zsh:

```bash
command -v python3
python3 --version
python3 -c "import sys; print(sys.executable); print(sys.prefix == sys.base_prefix)"
```

PowerShell:

```powershell
Get-Command python -All
python --version
python -c "import sys; print(sys.executable); print(sys.prefix == sys.base_prefix)"
```

If the command is absent, resolves unexpectedly, or reports an environment rather than the intended base, stop and apply Lesson 05. A prefix comparison of `True` is expected for the ordinary base interpreter used in this exercise; it is not proof of all aspects of runtime provenance. Record the exact version and actual executable. For both environment creations use this same verified base. If you need to invoke a path containing spaces, quote the path; PowerShell uses the call operator `&` before a quoted executable path.

| Command component | Purpose |
|---|---|
| `command -v` | Reports shell command resolution information (may identify a function or alias) |
| `Get-Command ... -All` | Lists matching PowerShell commands in resolution order |
| `--version` | Reports version, not unique runtime identity |
| `-c` | Executes the supplied Python statement string |
| `sys.executable` | Reports the interpreter executable path when available |
| `sys.prefix == sys.base_prefix` | Tests whether these prefixes match in the running Python |

### 6.3 Create environments from the verified base

From each new project root, ensure `.venv` is absent before creating it. Do not create into an existing environment directory. Use the applicable command only.

Bash/zsh:

```bash
python3 -m venv .venv
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
```

PowerShell:

```powershell
python -m venv .venv
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
```

`-m venv` runs the venv module using the selected base. `.venv` is the target directory relative to the current working directory. It writes an environment configuration and executable/links and normally bootstraps pip using bundled facilities. It does not require a third-party package download for this standard workflow. The direct executable syntax avoids activation. Expect the same Python version as the chosen base, a project-specific executable path and a prefix difference of `True`. If Python or pip is missing, use approved platform guidance or mark pending; never install into system Python to work around a missing venv capability.

### 6.4 Inspect pip inventory and dependency state

Bash/zsh (from each project root):

```bash
./.venv/bin/python -m pip --version
./.venv/bin/python -m pip --disable-pip-version-check list
./.venv/bin/python -m pip --disable-pip-version-check freeze
./.venv/bin/python -m pip --disable-pip-version-check freeze --all
./.venv/bin/python -m pip --disable-pip-version-check check
echo $?
```

PowerShell:

```powershell
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip --disable-pip-version-check list
& .\.venv\Scripts\python.exe -m pip --disable-pip-version-check freeze
& .\.venv\Scripts\python.exe -m pip --disable-pip-version-check freeze --all
& .\.venv\Scripts\python.exe -m pip --disable-pip-version-check check
$LASTEXITCODE
```

These are inspection commands. `-m pip` selects pip from the invoked Python. `--disable-pip-version-check` suppresses pip's optional version-check request; it is not a general network isolation mechanism. No package installation is requested. `list` shows installed distributions; `freeze` and `freeze --all` differ as described in section 3.4. `check` verifies declared installed requirements; capture the process status immediately. Expect zero for a healthy dependency-free environment. Exact bootstrap packages and versions depend on the interpreter and platform. Stop if outputs unexpectedly show private or unrelated packages; verify the target and configuration before proceeding. Never share raw output containing sensitive paths or URLs.

In Command Prompt, the direct executable path is `.venv\Scripts\python.exe` (quote the path if it contains spaces); do not prefix it with PowerShell's `&`. Capture the most recent native process status on the next separate command line using `echo %ERRORLEVEL%`. For command lookup `where.exe python` lists candidate paths, not necessarily every shell-resolution mechanism. The main Windows track here is PowerShell.

### 6.5 Optional uv lock/check/sync command reference

Use only an existing approved uv installation, a separate new project and an approved base interpreter. Confirm availability with `uv --version` and examine `uv help lock` and `uv help sync`. If your version lacks the options used here, do not upgrade or substitute a network-enabled command for this exercise. Mark the optional activity pending.

| Command / option | Purpose | State affected and interpretation |
|---|---|---|
| `uv --version` | Reports uv version | Inspection; not environment identity |
| `uv help lock` / `uv help sync` | Shows installed command usage | Inspection |
| `uv lock --offline --no-python-downloads --python PATH` | Resolve and write project lock using the selected existing interpreter for the invocation | May write `uv.lock` and local cache; no network or Python download requested |
| `uv lock --check --offline --no-python-downloads --python PATH` | Assert the lock would remain current | Fails if missing/outdated; not a check of installed packages |
| `uv sync --locked --offline --no-python-downloads --python PATH` | Synchronize project environment while requiring a current lock | Creates/modifies target environment, potentially removes extraneous packages; refuses stale lock |
| `--offline` | Prohibits uv network access | Uses available local files/cache only; unavailable artifacts can cause failure |
| `--no-python-downloads` | Prevents automatic Python downloads | Use an existing compatible interpreter |
| `--python PATH` | Requests a verified existing interpreter | Does not make the entire resolution specific only to that interpreter when uv performs universal resolution |
| `--locked` | Requires a current resolution, rather than updating it | Does not mean the environment is read-only |

`PATH` in this table is a placeholder for an actual absolute executable path, not the shell PATH variable. Never type it literally. The full shell commands are in section 7.6. uv configuration can change its target, cache and behavior; verify the actual scope before synchronization. A project environment created by uv may not contain pip by default. Do not install pip simply to obtain a freeze from it; use the runtime check and uv's own supported inspection tools, if needed. Keep the standard venv/pip exercise and uv project exercise separate.

### 6.6 Command results and safety checklist

Read-only inspection still has privacy implications. Record only relevant output, redacted for sharing. A nonzero status can represent a deliberate check failure (e.g. stale lock) rather than damage to the machine. A zero status means the command reported success; verify its intended effect independently. A command that writes a new lock or environment must target only the disposable project. If a command fails, do not rerun it with privileges, disable TLS, remove locks or overwrite a known working environment. Inspect the error and verify assumptions first.

## 7. Guided practical activity — reconstruct a minimal Python environment

### 7.1 Objective and required resources

Demonstrate that the same supplied source and declared dependency-free setup can be reconstructed in two distinct directories using the same approved base interpreter. Verify environment identity, pip inventory, declared dependency consistency and exact program behavior. Compare the results, not the environment directory bytes.

**Required:** approved editor or plain-text editor; authorized local private workspace; compatible Python with `venv` and bundled pip; PowerShell or Bash/zsh. **Optional:** existing approved uv. No Git repository, real credentials, external packages, administrator rights or network access are required. Keep this lesson activity separate from the integrated Module 18 laboratory and earlier exercises. If any core tool is missing, use the paper alternative in section 7.8 and record the practical gate pending.

### 7.2 Step 1 — establish a source fixture and reconstruction contract

Using the file manager, create a new private directory named `lesson08-rebuild-practice` in the approved learning workspace. Within it, create two new empty directories `run-a` and `run-b`. Ensure you are not inside another project's environment, existing repository, shared or production location. Use a third sibling `uv-demo` only for the optional exercise.

```text
lesson08-rebuild-practice/
|-- run-a/
|   |-- hello.py
|   `-- README.md
|-- run-b/                    # initially empty
|-- uv-demo/                  # optional, initially empty
`-- evidence-private/         # private notes; not inside either project
```

Create `hello.py` in `run-a` using the editor. Save the following exact supplied program (no independent coding required):

```python
print("Hello, Module 18!")
```

Python's built-in `print` writes the supplied text and a newline to standard output. It does not need a separately installed package. The expected result is stdout `Hello, Module 18!` followed by a newline, no stderr and exit status 0. The program uses no external data or network connection.

Create `README.md` in `run-a` using this small contract, completing the actual environment details privately:

```markdown
# Lesson 08 reconstruction demonstration

Purpose: reproduce one supplied dependency-free Python program.

Python: use the approved base interpreter recorded during the exercise.
External runtime dependencies: none.
Setup: create a fresh project-local .venv using that base interpreter.
Run: invoke the new environment's Python executable against hello.py.
Expected stdout: Hello, Module 18! (followed by a newline).
Expected stderr: empty.
Expected process exit status: 0.
Verification: compare interpreter version, prefixes, pip inventory,
dependency check and the supplied program's result.
Limitations: no external dependency installation or cross-platform
compatibility is demonstrated by this exercise.
```

Supplement the README with the applicable commands from section 6 and 7.3, the actual interpreter implementation and version, OS/architecture and the pip version when observed. Do not add personal absolute paths or secrets to the portable README. Place any sensitive raw evidence in the private sibling directory. No existing files should be overwritten.

### 7.3 Step 2 — create environment A and verify behavior

Open `run-a` in the approved editor. Open a terminal at the project root and verify the current directory with `pwd` or `Get-Location`. Inspect the file tree (`ls -a` or `Get-ChildItem -Force`). Confirm `hello.py` and `README.md` are saved with their intended names and `.venv` is absent. Run the base identity commands from section 6.2. If the selected base changed since Lesson 05, reconcile the identity before creating anything.

Run the matching environment creation and prefix verification commands from section 6.3. Then run all pip inspection commands from section 6.4. Record the actual results, including status of `pip check` and the output of both freeze variants. Check the pip path belongs to the new environment. If you expected only bundled pip but see unrelated packages, stop and investigate. Some platforms seed other tools; compare with the verified installation's documented behavior rather than assuming a universal inventory.

Now run the supplied program using the direct interpreter. Bash/zsh:

```bash
./.venv/bin/python hello.py
echo $?
```

PowerShell:

```powershell
& .\.venv\Scripts\python.exe hello.py
$LASTEXITCODE
```

The first command executes the saved file with the specified interpreter. The second displays the native process's immediately preceding exit status. No activation is required. If you run another command first, you may lose the relevant status. Expect `Hello, Module 18!` and status 0. The terminal may visually combine output streams; a screen showing the expected line is not a separate capture of stderr. If your approved evidence procedure does not capture stderr separately, record that limitation rather than claiming independent stream verification. The later program-execution lesson will study streams and status in more depth.

**Optional separate capture:** If required and authorized, use the standard shell redirection syntax below in this new workspace only. These commands create output files in the project directory and may overwrite existing ones, so first confirm `stdout-a.txt` and `stderr-a.txt` do not exist. Keep the files private and never run redirection against an existing record.

Bash/zsh:

```bash
./.venv/bin/python hello.py > stdout-a.txt 2> stderr-a.txt
echo $?
```

PowerShell:

```powershell
& .\.venv\Scripts\python.exe hello.py > stdout-a.txt 2> stderr-a.txt
$LASTEXITCODE
```

`>` directs stdout to a file and `2>` directs the native command's error stream to a separate file. PowerShell versions differ in encoding and native-stream handling; inspect the actual text, not assumed identical bytes across shells. Open the new files using the approved editor. The expected result is the supplied text and an empty stderr file. Record status before opening them. Do not assume that a file containing only a newline or a byte-order marker is identical to a truly zero-byte file across tools. Keep these output files out of the source copies in the next step.

### 7.4 Step 3 — reconstruct environment B independently

Using the file manager, copy only the reviewed `hello.py` and completed `README.md` into `run-b`. Confirm the destination is empty before copying, and verify the source text after copying. Do not copy `.venv`, caches, package directories, private outputs, machine-specific metadata or previous evidence.

```text
run-a/                         run-b/
|-- hello.py  ------ copy ----> hello.py
|-- README.md ------ copy ----> README.md
`-- .venv/    (do not copy)      .venv/ will be created independently
```

Open `run-b` and a fresh terminal there. Follow only the reconstruction contract and the matching commands in section 6. Create `.venv` with the same verified base executable. Check the exact version again before creation. Repeat the pip inventory, default and full freeze, and dependency consistency check. Run the supplied program and capture status immediately as in section 7.3. For optional separate stream files use new names `stdout-b.txt` and `stderr-b.txt` after confirming they are absent.

Verify that environment B's executable and prefix point to `run-b`, not `run-a`. A venv executable may be a symbolic link on Unix-like systems; two links can target the same base binary without making the environments the same. The environment prefix, its directory and package paths distinguish them. Do not compare only the underlying executable file's hash or resolved symlink target.

### 7.5 Step 4 — compare the actual evidence

The table below is a comparison contract, not an observation. Fill in both actual columns with your own results.

| Check | Expected relationship | A observed | B observed |
|---|---|---|---|
| Source contents | Same supplied source | — | — |
| Base interpreter identity | Same chosen base | — | — |
| Python version | Same exact version | — | — |
| Environment location | Different directories | — | — |
| Prefix differs from base | `True` in each | — | — |
| pip association | Each belongs to its own environment | — | — |
| Installed inventory | Matching relevant bootstrap distribution versions under same setup; explain any difference | — | — |
| Default freeze | Compare actual lines; possibly empty in both | — | — |
| Full freeze | Compare bootstrap tools included | — | — |
| `pip check` | No detected broken requirements, status 0 in each | — | — |
| Program stdout | Same specified line | — | — |
| Program stderr | Empty if independently captured; otherwise record capture limitation | — | — |
| Program status | 0 in each | — | — |
| Downloads | No external packages requested | — | — |

**Interpretation example (EXPECTED, not actual evidence):** two different venv paths, the same approved Python version, matching bootstrap inventory, passing installed-requirement checks and the same specified program result support repeatability of this dependency-free procedure under the tested conditions. If a tool version or output differs, explain the difference and determine whether it violates the contract. An unexplained mismatch is not a pass. If the paths match unexpectedly, do not mark successful reconstruction even if the program prints the right line.

Write a short conclusion stating the exact scope: this is a fresh minimal environment reconstruction, not an external-package lock replay, an installer security test or a guarantee of cross-platform or ML reproducibility.

### 7.6 Optional step — actual uv project lock and synchronization

Use this step only if uv is already approved and available and a disposable local project is authorized. It is a separate sibling, not `run-a`, `run-b`, or an existing project. Do not install uv just to complete the lesson. The activity uses no external packages and no Python downloads. Any missing prerequisite can be recorded as pending without preventing completion of the core venv exercise.

#### A. Check scope before a state-changing operation

Open the new empty `uv-demo` folder in a fresh shell (no activated venv). Verify that neither the current folder nor its parents belong to an existing uv project/workspace; if they do, choose another approved isolated location. Confirm there are no inherited uv configuration overrides or preview features that alter environment placement or project scope, and that `.venv`, `uv.lock` and `.uv-cache` do not already exist. Review applicable project/user/system configuration with the owner if managed; do not change it or display private configuration values. Stop if any settings cannot be safely verified. Do not use `--active`, shared environments, absolute external project-environment targets or a system Python prefix.

```text
uv-demo/                       # new, separate project root
|-- pyproject.toml             # supplied metadata
|-- hello.py                   # same supplied source
|-- uv.lock                    # generated after locking
|-- .venv/                     # generated after synchronization
`-- .uv-cache/                 # local exercise cache, if created
```

Use the editor to create `pyproject.toml` exactly as follows. The version range and name are instructional choices, not a recommendation to obtain an old interpreter. The compatible base interpreter must already be approved and available.

```toml
[project]
name = "module18-demo"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = []

[tool.uv]
package = false
```

`package = false` is a uv-specific setting that tells uv not to install this project itself as a distribution. There are no declared third-party dependencies, so the exercise avoids a build and external dependency downloads. Copy the supplied `hello.py` into this folder. The project name is local metadata; do not search for or install a package with this name.

#### B. Create and check the lock, then synchronize

Run `uv --version`, `uv help lock` and `uv help sync`. Check support for the options in section 6.5. Choose the exact approved **base** executable from section 6.2, not a venv executable. Replace the sample path in the variable assignment below; it is deliberately a placeholder. Do not execute until it refers to the verified executable. Check the value before continuing. The variable is a local shell variable holding the interpreter path; it is not a change to global PATH.

Bash/zsh:

```bash
base_python='/absolute/path/to/verified/python'
"$base_python" --version
"$base_python" -c "import sys; print(sys.executable); print(sys.prefix == sys.base_prefix)"
export UV_PROJECT_ENVIRONMENT=.venv
export UV_CACHE_DIR="$PWD/.uv-cache"
uv lock --offline --no-python-downloads --python "$base_python"
uv lock --check --offline --no-python-downloads --python "$base_python"
uv sync --locked --offline --no-python-downloads --python "$base_python"
```

PowerShell:

```powershell
$basePython = 'C:\path\to\verified\python.exe'
& $basePython --version
& $basePython -c "import sys; print(sys.executable); print(sys.prefix == sys.base_prefix)"
$env:UV_PROJECT_ENVIRONMENT = '.venv'
$env:UV_CACHE_DIR = Join-Path (Get-Location).Path '.uv-cache'
uv lock --offline --no-python-downloads --python $basePython
uv lock --check --offline --no-python-downloads --python $basePython
uv sync --locked --offline --no-python-downloads --python $basePython
```

Run each line individually; stop after any unexpected result. The environment variables above apply only to this disposable shell and its child processes. They explicitly choose a project-relative `.venv` and a cache under the verified project directory. They do not change persistent configuration; close this lab terminal when finished. If organization policy does not permit setting these variables, skip the optional activity. The cache location is not a guarantee that every uv internal state file remains there; use only authorized existing uv configuration and a trusted device. No administrator privileges, network access or new interpreter download should be necessary.

- `uv lock` resolves the empty dependency graph and writes project lock metadata; the exact lock structure depends on tool version.
- `uv lock --check` verifies freshness and should succeed without replacing the valid lock. It is not an inventory check.
- `uv sync --locked` creates or synchronizes the local environment using the current lock. It can change environment contents, so verify the target before invoking it. The empty project should require no external distributions.
- `--offline` and `--no-python-downloads` prevent uv from obtaining new network resources or automatically downloading a runtime. If a required artifact or compatible interpreter cannot be found locally, record pending and stop. Do not remove the flags to make the exercise succeed.

Pause after the first operation, before running the freshness check or sync. Inspect `uv.lock` as text in the editor. Note its format revision/version if present, recorded Python compatibility and any package records. The project itself may have a local or virtual source entry even though it has no third-party dependencies. Do not edit the generated lock, assume it is empty, or fabricate a hash for a nonexistent artifact. If comparing lock contents, preserve a private copy with a unique name or record a trusted read-only digest from the earlier integrity lesson now, before checking or syncing. After the check and sync, compare the current lock against that original evidence. The valid lock is expected to remain unchanged for this specific workflow, not for every future uv release/configuration.

#### C. Verify the actual environment and program

Bash/zsh:

```bash
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
./.venv/bin/python hello.py
echo $?
```

PowerShell:

```powershell
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
& .\.venv\Scripts\python.exe hello.py
$LASTEXITCODE
```

Verify that the executable is in `uv-demo/.venv`, the base version is the approved version, the prefixes differ and the supplied program meets its output/status contract. If uv reports a different selected interpreter, stop and investigate rather than treating the version request as proof of actual execution. A uv-created venv may not have pip; that does not make this environment invalid. Do not alter it with a pip installation. Record uv lock freshness, actual runtime identity and program result separately.

#### D. Optional negative check — missing lock in a new project

This is a safe way to observe a failure without deleting or damaging a valid lock. Create a separate new sibling `uv-no-lock`, copy only the reviewed `pyproject.toml` and `hello.py`, not the lock or environment. Verify there is no parent project/workspace and no existing generated state. In a new authorized shell repeat the scope checks and variable setup from B with the new root/cache path. Run only the `uv lock --check --offline --no-python-downloads --python ...` command using the same verified base. Expect a nonzero status because a lock is absent. Read the actual error; do not mark it as successful reconstruction. Do not run `uv sync` as a shortcut unless intentionally performing a new authorized resolution. No modification of the original `uv-demo` lock is required. Close the temporary shell after recording evidence.

### 7.7 What each activity proves — and what it does not

| Activity | Supported conclusion if observed | Not established |
|---|---|---|
| Two fresh venvs with matching source/version/result | Minimal procedure can be repeated within this tested scope | Arbitrary third-party package reproducibility |
| `pip freeze` and full freeze comparison | Installed snapshots have the observed matching/differing entries | A complete resolver-produced portable lock |
| `pip check` succeeds | No detected inconsistency in installed declared requirements | Project correctness or security |
| Offline uv lock and check succeed | This project declaration has a current resolution according to tested uv | All packages in other projects can resolve offline |
| Locked sync creates environment and program runs | This minimal locked workflow works in the observed target | Cross-platform artifact availability, security or deterministic ML training |
| Missing-lock check fails as predicted | The check distinguishes missing lock from a current lock | Every type of stale lock has been exercised |

Keep approved files as long as needed for assessment, subject to storage limits. When no longer needed, close lab terminals, preserve source and authorized evidence, and clean only the exact disposable directories you personally created after verifying their locations and contents. Use your file manager's normal safe removal process; do not run recursive deletion commands against ambiguous paths. An existing shared cache or interpreter is not a disposable exercise artifact.

### 7.8 Alternative learning track

If Python, pip or the required authorized workspace is unavailable, draw the two environment trees and fill the **expected** comparison table using the supplied contract. Classify a dependency declaration, a freeze and a lock. Explain why the two virtual environment paths should differ and identify the exact commands and safe environment you would need. Mark actual execution, recreation and tool validation pending. This can establish conceptual understanding but cannot substitute for demonstrated local workspace reconstruction. Missing uv alone does not block core practical mastery; record the optional activity pending separately.

## 8. Engineering applications and best practices

### 8.1 How this scales to professional work

| Engineering domain | Reproducibility challenge | Application of this lesson |
|---|---|---|
| Software engineering | Different developer environments create inconsistent behavior | Share source, reviewed dependency inputs, compatible Python requirement and repeatable setup instructions |
| Data engineering | Parser versions and native connectors change pipeline behavior | Record dependency resolution, input schema, external libraries and a controlled fixture result |
| DevOps and platform engineering | Build agents recreate environments without hidden workstation state | Use declarative inputs, fresh environments, controlled artifacts and explicit verification; automation comes later |
| Backend engineering | A service depends on database drivers, configuration and remote services | Lock Python dependencies and separately document compatible runtime and service requirements |
| Machine learning | Training results depend on data, numerical libraries and hardware | Record Python/dependencies alongside model code, data versions and runtime assumptions |
| MLOps | Training and serving environments can drift | Define separate compatible environment contracts and verify each against its intended workload |
| GenAI and AI engineering | SDK upgrades, local inference libraries and external model behavior can change results | Track dependency and SDK versions, model identifiers/configuration and observable evaluation outcomes; a package lock cannot freeze a provider's service behavior |

### 8.2 Reasoning about a handoff

A colleague says, “I copied the environment folder and it works on my computer.” That can be useful immediate evidence, but it is not a reliable reconstruction contract. Ask which base interpreter exists, whether scripts reference the old path, which package versions and artifacts were used, and whether the source's expected behavior was checked. Prefer a clean replay based on recorded inputs. Document the successful target, not a claim about every computer.

A second colleague says, “We cannot upgrade because we have a lock.” A lock is a record of selected dependencies, not a ban on updates. Use controlled updates with compatibility and security review. An intentionally changed lock should be reviewed together with the corresponding declaration. It should not be manually edited just to suppress a resolver error.

### 8.3 Practical rules of thumb

Use one clear owner for the dependency workflow. Keep declarations and the appropriate generated lock together. Do not mix a manually mutated pip environment with a uv-managed environment and then assume either tool's desired state is satisfied. Keep generated environments and caches out of version control. Record the actual interpreter and relevant tools, not just a project name. Inspect output for privacy before sharing. Verify a fresh reconstruction rather than relying on a previously populated environment. Choose appropriate compatibility scope and update deliberately. Use the simplest method meeting the requirements; a dependency-free exercise does not require an enterprise package platform.

## 9. Evidence-based troubleshooting

### 9.1 Investigation sequence

1. Identify the intended source, project root, base interpreter, environment and dependency strategy.
2. Verify the actual working directory and executable; compare against the README.
3. Inspect declarations and determine whether the relevant package is direct, transitive or conditionally required.
4. Inspect the lock if used and perform the correct tool-specific freshness check.
5. Inspect actual installed state and the relevant dependency check.
6. Compare expected and actual runtime behavior, keeping output and status separate.
7. Formulate the smallest plausible explanation; distinguish missing evidence from a confirmed cause.
8. Select a safe scoped action, preferably testing a fresh disposable environment, not overwriting a working one.
9. Recheck the affected behavior and record the result, including limitations.

### 9.2 Failure scenarios

| Symptom | Evidence to inspect | Safe next step | Avoid |
|---|---|---|---|
| `pip freeze` has no lines | Python/pip version, `pip list`, `freeze --all` | Determine whether only excluded bootstrap distributions exist | Installing random packages to make output nonempty |
| Freeze unexpectedly contains unrelated packages | Executable, prefixes, pip path, configuration, package inventory | Stop, check intended environment; reconstruct separately | Sharing private package URLs or deleting unrelated packages |
| `pip check` reports missing dependency | Installed metadata and intended declaration | Identify missing requirement and owning workflow; document next approved action | Forcing installation or bypassing constraints |
| `pip check` passes but import fails | Executable, installed distributions, import name, package compatibility | Check runtime identity and correct module name; review source | Assuming pip check tests imports |
| New resolution selects a different allowed version | Range, available releases, prior lock and resolver policy | Use reviewed previous lock if appropriate or validate deliberate update | Assuming a range is an exact pin |
| `uv lock --check` fails | Correct project root, declaration, lock presence and tool version | Review mismatch; use approved lock regeneration in a disposable test project | Editing the lock manually or hiding mismatch with `--frozen` |
| `uv sync --locked` fails offline | Lock freshness, local artifact/cache availability, Python compatibility | Record the actual error; obtain approval for any future retrieval | Removing offline protection or switching to an untrusted index |
| `uv sync` changes packages unexpectedly | Project root, selected environment, config, selected groups | Stop, inspect scope and lock; seek help if another environment affected | Running more sync commands blindly |
| uv environment has no pip | Environment creation tool and configuration | Use direct interpreter checks and compatible uv inspection tools | Installing pip unnecessarily |
| Same version, different runtime paths | `sys.executable`, prefixes, pip association | Determine which environment ran the program | Comparing version alone |
| Copied venv fails in a new location | Base interpreter, paths and launcher scripts | Recreate from verified inputs in a fresh directory | Editing internal executable paths randomly |
| Lock replays on Linux but not Windows | Platform markers, artifact tags, native libraries, Python version | Investigate supported target and artifacts; test on authorized target | Claiming universal portability |
| Hash mismatch | Expected digest provenance, exact artifact identity | Stop; obtain independently trusted verification | Disabling hashes or accepting the unexpected digest |
| Output differs despite matching dependency versions | Source/input revision, runtime config, external dependencies, status | Compare smallest differing input and rerun safely | Blaming only package version or claiming reproducibility |

### 9.3 Worked diagnostic scenario

**SUPPLIED (fictional):** `pyproject.toml` declares `example-library>=1,<2`; a valid previous resolution selected 1.4. The observed package list supplied for analysis says 1.5. The Python version is the same in two terminals; one points to `run-a`, the other to `run-b`.

Reasoning: both releases satisfy the declared range, so the range alone does not establish lock compliance. The different executable paths may be intentional for the two environments, but you need to associate each observation with its environment. The 1.5 result could be a fresh unconstrained-by-lock resolution or a manual change; the supplied information does not prove which. First verify project root, executable and whether the lock is current. Inspect the actual environment using its own tool. If the project should follow the lock, reconstruct a separate environment using the supported locked workflow and compare behavior. Do not downgrade a shared environment based solely on a version difference. Document evidence and remaining uncertainty.

## 10. Independent practice and evidence collection

Complete these tasks without copying the guided answers. Use only supplied source and fictional package examples. No independent programming or real package downloads are required.

### 10.1 Paper task — choose and classify

A project declares A `>=1,<2` and B `==2.0`. A 1.3 requires C `>=2,<4`; B 2.0 requires C `>=3,<5`. Available C releases: 2.5, 3.0, 3.6 and 4.1. Identify direct and transitive dependencies, the valid intersection for C, and one possible resolution. Explain how a new C release 3.8 could affect a fresh resolution but not necessarily a previously valid lock. Classify each of these as declaration, installed snapshot, generated lock, or runtime evidence:

- A range in a project file.
- An exact version line obtained from `pip freeze`.
- A generated uv lock containing the selected versions.
- The executable path printed by the running interpreter.

**Check after attempting:** A and B are direct, C transitive. C must be at least 3 and below 4; 3.0 and 3.6 qualify in the initial list. A 1.3, B 2.0 and C 3.6 form one possible valid selection. Version 3.8 can become another candidate, but its availability does not automatically invalidate a previously current compatible lock. The classifications are declaration, snapshot, lock and runtime evidence, respectively.

### 10.2 Practical task — rebuild from the contract

Create a new independent learner-owned project directory with the supplied `hello.py` and your reviewed README only. Repeat the core reconstruction using your own reasoning. Do not copy a previous `.venv`. Compare with a previous observed core result only if that evidence was actually obtained. If the earlier exercise was pending, complete two fresh reconstructions before claiming a comparison. Intentionally identify one assumption that must hold, such as base interpreter availability, and explain what would happen if it changed. Do not deliberately damage an interpreter or modify the system to simulate failure.

If authorized uv is available, use a separate dependency-free project for a lock/check/sync exercise. For an additional paper challenge, explain how you would diagnose a changed declaration with an unchanged lock. Do not change a real project's lock or download a package for this task. Optional uv access status must be stated separately.

### 10.3 Evidence template

| Field | Your actual record |
|---|---|
| Date and authorized scope | |
| Project and environment identities (redacted) | |
| OS, architecture, Python implementation/version | |
| Tool versions | |
| Source and dependency strategy | |
| Predicted result | |
| Command/action and observed result | |
| Comparison between fresh environments | |
| Lock/check/sync status (if applicable) | |
| Safety or access limitations | |
| Interpretation and next action | |
| Evidence class and pass/remediate/pending | |

Record failing results as observed, not as a defect in the educational example without investigation. Preserve relevant redacted evidence and identify whether the discrepancy is in instructions, environment, assumptions or tool behavior. Record only what you actually inspected. A package inventory or lock is not a safe place to store credentials.

## 11. Knowledge assessment — attempt before reviewing answers

### 11.1 Questions

1. What is the difference between a Python environment and its reconstruction description?
2. Why is copying `.venv` generally a poor reconstruction strategy?
3. A project declares A; A requires B. Which are direct and transitive relative to the project?
4. Which of 1.4, 1.9 and 2.0 satisfy `>=1,<2` for ordinary final releases?
5. Why can the same dependency range produce a different resolution next month?
6. Does pinning a direct dependency necessarily pin its transitive requirements?
7. In `pyproject.toml`, what is the difference between `version` and `requires-python`?
8. Does an empty `dependencies` array mean Python has no standard library or bootstrap packages?
9. Can a requirements file contain ranges, exact pins or direct references? Why review it before use?
10. What does `pip freeze` report, and why is it not a solver-produced lock?
11. Why might a dependency-free environment produce an empty default freeze but nonempty `freeze --all`?
12. What does `pip check` establish? Name two things it does not establish.
13. How does a lockfile differ from the actual installed environment?
14. Distinguish `uv.lock` and `pylock.toml`. Can they be made interchangeable by renaming?
15. What is an environment marker? What does `sys_platform == 'win32'` mean?
16. Why might two machines use different wheels for the same package version?
17. What does a matching cryptographic digest verify, and why is it insufficient for safety?
18. What does `uv lock --check` verify? Does a new package release automatically make a valid lock stale?
19. Why must `uv sync --locked` be scoped to the intended environment even though it preserves the lock?
20. How does `--frozen` differ from `--locked` in the uv project workflow?
21. What should you do if offline uv synchronization needs an unavailable artifact?
22. What observations are necessary to show two fresh dependency-free environments were actually used?
23. Why can two ML training runs differ even with identical Python dependency versions?
24. Which project inputs should normally be preserved, which generated state should not be versioned, and how should private freeze output be handled?

### 11.2 Answers and reasoning

1. The environment is the actual runtime and installed state; its description specifies the intended inputs and reconstruction procedure. The latter does not execute the program by itself.
2. Venvs may depend on the base interpreter, local paths, platform binaries and launcher scripts. Reconstructing at the destination avoids assuming those machine-specific details are transferable.
3. A is direct; B is transitive, unless the project also declares B directly.
4. 1.4 and 1.9 satisfy the range; 2.0 is excluded by the upper bound.
5. Available candidates, other requirements, compatible artifacts and resolver policy may change. A range defines acceptable values, not a single selected result.
6. No. Other requirements can still permit several versions unless the complete relevant resolution is recorded or constrained.
7. `version` identifies the project release; `requires-python` declares Python version compatibility. Neither reports the exact running interpreter.
8. No. The standard library accompanies Python, and venv bootstrap distributions such as pip can exist even without project dependencies.
9. Yes. Requirements files are installation inputs and may include options and references. Untrusted input could fetch or execute software, target unauthorized sources or expose information.
10. It reports installed distribution state in requirements-style form. It does not resolve the graph or generally describe all target alternatives, artifact identities and interpreter conditions.
11. The default omits certain bootstrap packages based on Python/pip version; `--all` includes them. Check the inventory before treating blank output as an error.
12. It detects inconsistencies in declared installed distribution requirements. It does not establish security, import correctness, complete project conformance or application correctness.
13. The lock describes a resolution; the installed environment is the result of applying a workflow to a target. A valid lock can coexist with an unsynchronized environment.
14. `uv.lock` is uv's project format; `pylock.toml` is a standardized packaging lock format. Renaming cannot convert schemas or semantics; a supporting tool must generate/export the correct representation.
15. It is a conditional requirement expression evaluated for the applicable environment. The `win32` marker value identifies Windows in this context, not necessarily a 32-bit architecture.
16. Wheel compatibility can depend on Python implementation, ABI, architecture and OS; different artifacts may implement the same release for different targets.
17. A digest comparison supports byte integrity against a trusted expected digest. It does not prove publisher trust, lack of vulnerabilities or benign behavior.
18. It checks that the current resolution remains up to date for the project. New available releases alone do not automatically invalidate an existing compatible lock.
19. Synchronization changes installed environment state and can remove extraneous packages. A correct lock does not make an incorrectly targeted write safe.
20. `--locked` requires lock freshness; `--frozen` uses the existing lock without checking freshness. Do not use frozen mode to conceal an unresolved mismatch.
21. Stop, record the missing resource and seek appropriate authorization for a future retrieval or compatible alternative. Do not disable offline safeguards or use an untrusted source.
22. Verify distinct project-local paths/prefixes, the chosen base version, pip target and inventory, and the specified output/status in each. Creating or copying a directory alone is insufficient.
23. Source, data, random operations, drivers, hardware kernels, native libraries, configuration and external systems can differ. A lock controls only part of the input space.
24. Preserve reviewed source, README, applicable declarations and lock or requirements inputs; recreate generated venvs and avoid committing caches. Inspect freeze output privately and redact or withhold sensitive URLs, paths or credentials before sharing.

**Suggested formative target:** at least 20 out of 24 correct, with correct reasoning on questions 2, 9, 10, 12, 17, 19, 20, 21 and 24. This is a lesson-level learning target, not a replacement for the module's project acceptance criteria. If a safety or core conceptual question is missed, revise the corresponding section and answer a new equivalent question. A quiz score alone cannot establish practical mastery.

## 12. Mastery verification and curriculum transition

### 12.1 Explain the architecture without notes

Draw the following conceptual chain in your own words: declaration and Python compatibility → resolution → lock → target-specific environment → runtime and dependency checks → behavior verification → documented evidence. Explain which stages are optional for a dependency-free core exercise and why an installed snapshot is not a substitute for a resolver record. Explain why new releases, stale locks, environment drift and runtime failures are separate diagnostic categories.

### 12.2 Mastery gates

| Gate | Demonstration | Pass condition |
|---|---|---|
| Conceptual distinction | Classify declaration, snapshot and lock | Accurate distinction including requirements-file provenance |
| Constraint reasoning | Solve a fictional direct/transitive graph | Valid intersection and explanation of permissible vs selected versions |
| Interpreter identity | Show both environment paths/prefixes and versions | Distinct fresh local environments created from intended base |
| Dependency inspection | Show actual pip target, inventory, freeze and dependency check | Correct interpretation and no unexplained inconsistency |
| Rebuild behavior | Run the supplied program independently in both environments | Required output and zero status observed; separate stream limitations stated |
| Lock awareness | Explain uv and standardized lock formats, freshness vs sync | Correct explanation; optional real uv execution reported independently |
| Safety and provenance | Explain hash, credential, offline and scoped-write safeguards | No unauthorized operation, real credential exposure or unsafe target |
| Evidence quality | Provide actual comparison and reconstruction README | Clear expected/observed distinction, reproducible instructions and honest scope |
| Limits | Explain what the experiment does not prove | No claims of arbitrary dependency, cross-platform or ML reproducibility |

Use **PASS** when the required understanding and actual core evidence satisfy the gate; **REMEDIATE** when a fix or learning gap is identified; **PENDING** when a tool/access/evidence requirement cannot be completed; **STOP** if authorization, credential safety or unique work is compromised. Resolve safety problems through the appropriate owner before continuing. Optional uv execution is not a mandatory core gate. Paper-only work cannot certify actual environment reconstruction. Do not mark a practical gate passed on the basis of a supplied expected result.

### 12.3 Prepare for later module work

Keep the safe reconstruction contract and private evidence for the integrated laboratory. In the later Git lessons you will learn how to track declarations, appropriate locks and README instructions while excluding environment folders and credentials. The later workspace health check will assess actual interpreter identity, dependency state, supplied program results, repository state and repeatable handoff together. This lesson alone does not certify Stage 1 readiness, and it does not replace the integrated capstone or later Linux and Python learning stages.

**Next scheduled file:** `09-formatter-linter-and-debugger-purpose.md`

Proceed only after reviewing the current lesson, completing its applicable mastery checks and receiving the mentor's explicit instruction. The next lesson introduces code quality tools and controlled debugging using supplied programs, not independent application programming.
