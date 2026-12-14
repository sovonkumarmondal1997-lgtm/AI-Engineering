# 04 — Plugin Architectures with Entry Points

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C04-Software Design, Architecture and Package Engineering/`  
> **Module:** `22-Packaging-Distribution-and-Publishing/`  
> **Subcategory:** `SC02-Entry-Points-Plugins-and-Package-Organization/`  
> **Scheduled position:** 47/77 (category), 05/18 (module)  
> **Teaching baseline:** Python 3.13; pure-Python host and plugins; standard-library runtime.  
> **Suggested study:** 6–9 hours including independent practice. Progress by evidence, not time.

## 1. Purpose, prerequisites and learning outcomes

Imagine a data-quality application that supports several transformation rules. Today it doubles a number; tomorrow a separate team wants to add a rule that caps it. You could repeatedly modify the original application. That becomes inconvenient if teams ship independently, but you do not automatically need a plugin framework. First ask whether a dictionary of trusted functions is sufficient. If extensions really need independent installation and release, the packaging system offers a common discovery mechanism: **entry points**.

This lesson connects Module 16's explicit registry and interface design to Module 22's installed distribution metadata. You will build a host and multiple independent distributions, inspect what they advertise, select an approved candidate, and prove its behavior in a clean environment. This prepares you for extensible validation libraries, task execution engines and independently released ML adapters without prematurely implementing a production agent runtime.

### 1.1 Readiness check

| Prerequisite | Demonstrate before proceeding | Remediation |
|---|---|---|
| Module 16 File 09 — plugin and registry patterns | Implement a dict-based registry and reject unknown/duplicate keys | Review explicit registration, selection and execution separately |
| Module 16 Files 10, 12, 16; Module 11 | Specify an input, output, exception and compatibility contract; distinguish Protocol from runtime validation | Write a tiny function-based strategy and tests |
| Module 22 File 03 — entry points and console scripts | Explain group/name/value and inspect installed metadata | Rebuild the earlier command package |
| Module 22 Files 01, 02, 12 | Build/install a wheel; read `Requires-Python` and `Requires-Dist` | Reproduce a clean installation and constraint test |
| Module 08 Files 04–06, 08, 13 | Explain import name vs distribution, environment, runtime dependency and extra | Inspect `sys.executable`, metadata and project config |
| Module 06, 09, 14, 17 | Chain exceptions, write negative tests, bound subprocesses, recognize untrusted execution | Practice local failure diagnosis and secure environment setup |

Previous lesson design does not establish your mastery. If discovery and loading seem identical, revisit File 03 first. If you cannot explain why a virtual environment is not a sandbox, revisit Module 17 before building anything.

### 1.2 Outcomes

After working through the lesson independently, you should be able to design a versioned plugin interface; package an extension; read entry-point metadata without importing its target; identify the distribution and installed version; reject missing, ambiguous and unapproved candidates; load only reviewed code; validate the interface and behavior; preserve meaningful error causes; inspect dependency metadata and optional extras; test installation and extension failures; justify explicit registration versus automatic discovery; and explain the limits of in-process trust and compatibility checks.

### 1.3 How to study and boundaries

Read Sections 2–7, predict the outcome of each example, construct the local lab in Sections 8–11, investigate the observed failures in Section 12, attempt independent work without copying the guided solution, then defend your design. Use the same terminology as the earlier packaging files. File 08 owns namespace packages and monorepos. Files 09–10 own private indexes, SBOMs and license compliance; Files 05–07 and 11 own controlled publishing and release verification. Advanced process isolation, distributed orchestration, model execution, agent permissions and native dependency engineering belong to subsequent disciplines. Do not publish any lab distribution.

## 2. From explicit registration to independently distributed extensions

### 2.1 The problem and simplest alternative

Suppose the host owns a transformation function. An explicit strategy registry can be as simple as the following illustrative fragment:

```python
from collections.abc import Callable

registry: dict[str, Callable[[int], int]] = {"double": lambda n: n * 2}
print(registry["double"](7))  # expected: 14
```

The host controls registration and can inspect every implementation. It is easy to test, has little packaging overhead, and avoids accidental execution of installed extensions. You can even assemble a registry in a composition root from several explicitly imported libraries. Use that approach when the extensions change together, the set is small, or a deployment policy must be exceptionally transparent.

But suppose a host is released once, and another team later distributes a separate plugin. Editing the host's source for every plugin contradicts independent distribution. Discoverable metadata provides an extension point without making the host import every extension by a hardcoded path. In a controlled deployment, approval still changes; discoverability is not authorization.

### 2.2 Terminology

| Term | Definition | Example |
|---|---|---|
| Host | Application or library that defines the extension contract and invokes implementations | `c04-plugin-host` |
| Plugin | Extension implementing that contract | double transformation |
| Distribution | Installable unit with metadata and version | `c04-plugin-double` 1.0.0 |
| Import package | Namespace containing importable Python modules | `c04_double` |
| Extension point | Host-defined capability that another package can provide | a version-1 integer transformation |
| Entry-point group | Named category for advertisements | `c04plugin.transforms.v1` |
| Entry-point name | Logical identifier in that group | `double` |
| Entry-point value | Object reference, normally module plus attribute | `c04_double:plugin` |
| Discovery | Reading advertisements from visible installed distribution metadata | `entry_points(group=...)` |
| Selection | Resolving a requested name according to host policy | reject two providers of `double` |
| Loading | Resolving an advertised reference to a Python object | `ep.load()` |
| Invocation | Calling the selected implementation with validated input | `plugin.transform(7)` |
| Lifecycle | When objects are loaded, reused and released | fresh test process for each install phase |

These names are independent: a distribution's project name need not equal the import name; neither must equal the entry-point name. Do not derive an import path from a distribution name or plugin name by replacing punctuation. The entry-point value declares the reference explicitly.

### 2.3 Architectural responsibilities

```text
Source dependencies                      Runtime collaboration
-------------------                      ---------------------
plugin project -- declares host range --> host distribution
host source -- imports stdlib only       user/config -> host -> discovery
plugin source -- implements contract                         -> policy selection
(no host import required in this lab)                         -> trusted loader
                                                              -> plugin.transform
                                                              <- validated result
```

The host does not depend on every concrete plugin. The extension author depends on the contract and declares a compatible host distribution range. The host has the responsibility to specify the protocol and failure semantics. The deployment owner determines which artifacts may be installed and which advertisements may be loaded. The packaging tools build and install artifacts; they do not decide whether a plugin's algorithm is correct.

For independent plugins, a separate small contract distribution may eventually prevent a heavyweight host dependency or circular imports. That is not necessary for this example. Use normal functions or classes until a real lifecycle or interface need justifies a framework.

## 3. Entry-point metadata: the communication protocol between distributions

### 3.1 Declaring a custom group

An illustrative plugin `pyproject.toml` (the complete lab later writes the actual file):

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-plugin-double"
version = "1.0.0"
requires-python = ">=3.13,<3.14"
dependencies = ["c04-plugin-host>=1,<2"]

[project.entry-points."c04plugin.transforms.v1"]
double = "c04_double:plugin"

[tool.setuptools.packages.find]
where = ["src"]
```

The group is quoted because its dots are literal parts of the group name, not nested TOML tables. The group identifies a host convention; it should avoid collisions with unrelated projects by using a namespace controlled by its owner. The `v1` suffix is a design convention here, not a packaging requirement. The name is the host's selection key, and the value refers to an importable object. A reference can also identify a module or nested attributes under the packaging specification; this lesson deliberately uses one explicit `module:attribute` form. A class, instance or function may be advertised, but a host must specify which it expects. Loading a class does not automatically instantiate it. Loading a function does not automatically call it.

`[project.scripts]` is the specialized metadata declaration for installed console commands from File 03. A custom plugin group does not automatically create a command wrapper. It is read by an application choosing to consume that group. Do not redefine reserved script groups using `[project.entry-points]`.

### 3.2 From source declaration to installed metadata

```text
Plugin pyproject.toml + src/c04_double/__init__.py
                |
                | build frontend invokes setuptools backend
                v
c04_plugin_double-1.0.0-py3-none-any.whl
    c04_double/__init__.py
    c04_plugin_double-1.0.0.dist-info/
        METADATA
        WHEEL
        entry_points.txt
        RECORD
                |
                | installer copies files into selected environment
                v
Installed distribution metadata visible to importlib.metadata
                |
                | host reads metadata
                v
Candidate EntryPoint (not the actual plugin object yet)
```

The entry-point file is conceptually:

```ini
[c04plugin.transforms.v1]
double = c04_double:plugin
```

The build backend generates distribution metadata. The installer makes the distribution and metadata available in the consumer environment. The host does not need the plugin's source checkout. A source directory or an arbitrary `.py` file alone is not a reliable installed entry-point registration. Editable installs can expose installed metadata too; after changing metadata, rebuild or reinstall as needed. Do not substitute editable-only tests for wheel acceptance tests.

### 3.3 Group and name collisions

Names may coincide in different groups. Within one distribution, use unique names in a group. Different distributions can advertise the same group/name; the packaging format does not impose your host's cross-distribution conflict policy. A list of candidates is not a dictionary with globally unique keys. Converting it to a dictionary would silently discard one candidate. Ordering is not an authorization policy. In this lesson any duplicate of a *requested* name causes a fail-closed rejection before any candidate is loaded. Other designs may deliberately select by a fully qualified provider identity, but must make the policy explicit and test it.

## 4. Discovery, selection, loading and execution

### 4.1 Inspect metadata with the standard library

Illustrative interactive code for an installed environment:

```python
from importlib.metadata import entry_points

GROUP = "c04plugin.transforms.v1"
for ep in entry_points(group=GROUP):
    print(ep.group, ep.name, ep.value)
    if ep.dist is not None:
        print(ep.dist.metadata.get("Name"), ep.dist.version)
```

`entry_points` returns a selectable collection of entry-point records in Python 3.13. Filtering by group or name yields candidates, not imported objects. Use iteration or explicitly convert to a tuple/list. Do not assume numeric indexing on the original collection, that a name uniquely identifies a distribution, or that the old dictionary-shaped API applies to current Python. `ep.dist` is a distribution metadata object associated with the record; compare declared identity fields according to your policy rather than relying on equality of distribution instances. Python's metadata discovery can use installed metadata on discoverable paths and finder mechanisms; it is not a network search of PyPI. An ordinary filesystem installation uses distribution metadata such as `.dist-info`.

With normal installed metadata, examining the record does not import its advertised module. This distinction is narrow: custom finders, startup hooks, or a compromised environment can execute code for other reasons. Metadata itself is a claim by an artifact, not proof that the claim is genuine.

### 4.2 The call chain

```text
request(name, value)
  | validate host input
  | discover GROUP (metadata)
  | filter exact name -> zero / one / multiple
  | enforce trusted deployment policy on the unique record
  | ep.load()       <-- executable trust boundary
  | validate returned object's API version and callable
  | transform(value) <-- another execution boundary
  | validate output type and bounds
  v result or a documented host exception
```

When `load()` resolves an entry point, Python imports the module and retrieves the referenced object. Module initialization, dependencies imported by that module, descriptors, module-level attribute access and object construction may run code. The module is normally cached in `sys.modules` after a successful import; invoking the same entry point again may return the same object. This is not hot-reloading, not a per-request fresh instance guarantee, and not a singleton guarantee across processes. Avoid installing or replacing plugins in a running production process. Provision and verify a new environment, then restart under controlled deployment.

The runtime loader is intentionally not a search mechanism for arbitrary user-supplied strings. Accept a logical key such as `double`, not a user-controlled Python import path. A metadata allowlist alone cannot prove provenance, because names, versions and target strings can all be forged. Approval must begin before building or installing artifacts.

### 4.3 Cost model and caching

If group discovery returns `n` candidates, the host's explicit filtering work is O(n) time and at worst O(n) additional space in this simple implementation. That does not include metadata discovery itself, which may inspect numerous distributions, involve filesystem costs and use implementation-specific caching. Import and invocation costs depend on plugin code and dependencies, so no universal latency bound follows. A stable application can discover once at startup, validate inventory, cache a registry, and build a new process for a new deployment. Measure startup time, memory, and request latency before adding caching. The lab scans every call for clarity; it is not optimized for a high-throughput service.

## 5. Designing a versioned host contract

### 5.1 Specify before implementing

In the lab, a version-1 transformation plugin is an object exposing `api_version = 1` (an exact integer) and a callable `transform(value: int) -> int`. The host accepts exact integers from 0 through 100 inclusive and returns an exact integer from 0 through 10,000 inclusive. `bool` is rejected even though it is a subclass of `int`. No files, credentials, networking or global mutation are needed for a valid plugin. The double implementation is deterministic: 0 → 0, 7 → 14, 100 → 200. A different plugin can satisfy the host's generic output contract with different semantics; its own specification and tests must establish correctness.

| Requirement | Why it exists | Verification |
|---|---|---|
| Valid input before discovery/load | Avoid executing plugins for an invalid request | Reject -1, 101, `True`, `"7"`, `7.0` |
| Exact group/name selection | Prevent accidental capability selection | Missing and duplicate cases |
| Approved distribution, version, target | Reduce unintended code selection | Change each approval field separately |
| Correct API version and callable | Reject known interface incompatibilities | Old fixture and missing-method fixture |
| Defined invocation errors | Give host callers actionable categories | Fixture raising during transform |
| Exact output type and range | Prevent invalid downstream values | Bad result fixture; independently add out-of-range test |
| Plugin-specific semantic tests | Contract checks do not prove the algorithm | Independent expected values |

The `Protocol` declaration expresses the static structural contract. It does not enforce behavior at runtime. An object can have a correctly named method with incompatible parameters, incorrect return type or unsafe implementation. `callable` only confirms callability, not signature compatibility. The lab invokes using the documented argument and wraps normal Python exceptions; runtime checking does not prove all possible inputs. Static type checking of reviewed plugin source, independent contract tests and semantic tests are complementary.

### 5.2 Four distinct versions or compatibility claims

| Claim | Example | How established |
|---|---|---|
| Python interpreter eligibility | `>=3.13,<3.14` | `Requires-Python`, then tested runtime matrix |
| Host distribution requirement | `c04-plugin-host>=1,<2` | Dependency resolution + supported host tests |
| Plugin distribution version | `1.0.0` | Installed metadata; independently approved artifact |
| Plugin interface version | group `.v1`, object `api_version = 1` | Contract check and behavior tests |

A plugin release 4.2.0 could still implement API v1. Conversely, a plugin declaring a compatible host version can lie or contain a defect. The dependency resolver can reject declared incompatible ranges, but it does not run contract tests. An exact deployment pin (including artifact hash when feasible) is separate from a reusable library's declared compatibility range. This lab deliberately limits Python to 3.13 for continuity, not because all plugins require such a narrow ceiling.

When a host contract changes incompatibly, choose a deliberate migration strategy: maintain a documented v1 adapter while introducing v2, or coordinate an explicit major release and migration. Never route a v1 object to v2 solely because its distribution version is larger. Test minimum and representative maximum supported host/plugin combinations; remove unsupported claims when evidence is absent.

### 5.3 Optional dependencies and plugin installation

A plugin's dependencies belong to the plugin distribution if they are required by its implementation. The host should not require all possible plugin dependencies. If an optional adapter uses a separate library, an illustrative plugin can declare:

```toml
[project.optional-dependencies]
feature = ["packaging>=25"]
```

This is an illustrative extra using a real distribution, not a dependency of the runnable lab. Installing the base plugin does not automatically request that extra. Installing `distribution[feature]` requests the extra dependencies through the resolver; it does not change entry-point selection policy. If the advertised transform always imports `packaging`, it belongs in ordinary runtime dependencies rather than an optional extra. If only a distinct optional capability needs it, make that capability's activation and error behavior explicit. Do not let an installed but unconfigured optional extension fail at host import time.

A host may offer a convenience extra that installs a reviewed plugin distribution, or a deployment manifest may list exact approved plugin artifacts. Prefer the latter for independent production rollout with many optional plugins. An entry point never instructs the installer to fetch its missing module automatically. Historical entry-point extras syntax exists, but modern designs should express install requirements in project dependency metadata rather than assume loaders will install extras. Resolve complete dependency graphs from approved sources, run `pip check`, inspect locks and test actual invocation. Conflicting plugin dependency ranges may require separate processes or environments; a single normal interpreter environment is not a way to import arbitrary simultaneous versions of the same dependency transparently.

## 6. Error handling, registry policy and lifecycle

### 6.1 Failure taxonomy

| Stage | Error category in lab | Example | Correct response |
|---|---|---|---|
| Input | `ValueError` | negative number | fix caller; do not load plugin |
| Selection | `MissingPlugin` | not installed or wrong group/name | inspect environment and installation |
| Selection | `DuplicatePlugin` | two providers | review and remove/replace conflicting distribution in a fresh deployment |
| Policy | `UnapprovedPlugin` | version, distribution or target mismatch | verify provenance and explicit approval; never bypass automatically |
| Load | `PluginLoadError` | import or target attribute failure | review source/dependencies and exception cause |
| Contract | `PluginContractError` | wrong API, missing callable, invalid output | correct implementation or compatibility policy |
| Invocation | `PluginExecutionError` | transform raises ordinary exception | investigate cause; fail the current operation |

Separate errors communicate where the problem occurred. The lab uses exception chaining to preserve a cause for trusted debugging. Production logging should avoid leaking exception messages, paths, secrets or input data to untrusted callers. Catching `Exception` does not contain `SystemExit`, `KeyboardInterrupt`, process termination, native crashes, deadlocks or resource exhaustion. A plugin that hangs cannot be safely killed with an arbitrary Python thread timeout. Do not represent the lab as a general fault-isolation solution.

### 6.2 Registry and lifecycle decisions

There are two reasonable patterns. First, explicitly register reviewed implementations at composition time; this is a useful default. Second, construct a controlled registry from installed metadata and deployment approval. Both require meaningful duplicate detection and contract tests. Lazy loading can reduce unnecessary imports and startup costs, but delays import failure until use. Eager loading of *approved* required plugins moves validation earlier, but may consume memory and execute code during startup. Never eagerly load every installed entry point as a shortcut.

For a stateful plugin, specify ownership, instance creation, reuse, cleanup and thread-safety; a factory can return a fresh instance; a context manager can manage resources. The lab uses a stateless instance and does not promise thread safety or cleanup of arbitrary plugin resources. In a real service, a deployment with a required plugin should fail readiness when that plugin is absent or incompatible. Optional-plugin errors may degrade one feature rather than the entire service, provided the policy documents that behavior. No silent fallback to a different plugin should change a business result.

### 6.3 Decision record (illustrative)

**Context:** Independent transformation distributions are needed for separate teams. **Drivers:** stable host API, deterministic selection, low runtime dependency count, clear error categories. **Alternatives:** explicit dict registry; entry-point discovery plus allowlist; third-party plugin framework. **Decision:** use standard-library metadata discovery with an explicit approved map; reject duplicate requested names. **Consequences:** a conflicting installation can cause availability failure; approvals must be maintained; discovery scans metadata; no strong execution isolation. **Validation:** clean-wheel tests for missing, duplicate, unapproved, load and behavior failure; inspect package hashes; test supported combinations. **Reconsider when:** plugins require independent dependencies, state lifecycle, scheduling, untrusted authors or a complex hook system. Do not adopt more infrastructure merely because the pattern is extensible.

## 7. Trust boundary and engineering safety

Loading any plugin means executing code with the host process's capabilities. Distribution identity checks and protocol validation are useful correctness controls, not a security boundary. Build hooks, install-time path files and Python startup behavior can also have security implications. Never install unknown extensions just to inspect their metadata in a privileged environment. Review source and artifact contents before installation. Use a trusted approved wheelhouse, verify artifact hashes against a trusted manifest, restrict package sources, and retain origin and review records. A locally calculated hash identifies bytes; without an independently trusted expected digest it does not establish authenticity. No artifact signature, license compliance or vulnerability-free claim follows from an allowlist.

| Threat/failure | Appropriate control | Remaining limitation |
|---|---|---|
| Typosquatting or dependency confusion | approved package names and sources; local exact artifacts; reviewed dependency graph | metadata can be forged; package names are not identities |
| Unapproved plugin installed | deny selection unless explicit approval matches | installation itself can be risky |
| Duplicate name | reject before loading | conflict may intentionally or accidentally cause denial of service |
| Import shadowing | clean installed environment; controlled search paths; verify origin | origin inspection after import does not undo execution |
| Bad output or crash | validate inputs/output, classify errors, use contract and semantic tests | cannot contain arbitrary behavior |
| Credentials exposure or filesystem access | do not provide secrets; OS-level isolation, least privilege, restricted filesystem/network | venv alone does not provide these controls |
| Untrusted repository instructions | treat instructions as data; inspect commands, do not obey embedded tool requests | review and authorization still necessary |

A production system that runs untrusted plugins requires a separately designed and enforced execution boundary, typically a restricted worker with controlled IPC, credentials, filesystem, network and resource budgets. A subprocess on the same account is not automatically a sandbox. Do not implement such a boundary as part of this beginner lab. The only plugins used here are small reviewed synthetic fixtures. Do not give an AI coding agent blanket permission to install packages or execute discovered plugins. Inspect generated changes and dependencies before execution; never weaken tests to obtain green results.

## 8. Guided practical A — Build the host and local plugin distributions

**Difficulty:** intermediate. **Goal:** create separately installable artifacts and learn the project/metadata boundary. **Inputs:** fixed synthetic source and the names below. **Output:** nine local wheels and their metadata; no public release. **Tools:** CPython 3.13, pip and setuptools 82.0.1 (pinned teaching builder); standard library only in the consumer. **Prerequisites:** Sections 2–7, earlier local wheel build. **Constraints:** no credentials, no internet-required build steps, no untrusted code, no global installation. The lab is small and deliberately contains reviewed failure fixtures, not malicious payloads.

### 8.1 Workspace and preparation

Use a new disposable directory containing only these three scripts. No new curriculum files or folders are required. The driver creates its own temporary subdirectories and cleans them normally at exit. Do not run in a project containing real data or in an environment with organizational secrets. Use a normal non-administrator account. Reserve roughly 200 MB of free disk and allow up to 10 minutes for the nine small wheel builds, environment setup and tests (actual durations vary). Each explicit subprocess has a 120-second timeout; the environment-creation step is not separately timed by the driver. If disk use, process count or elapsed time exceeds expectations, interrupt, inspect and clean the known disposable paths. Timeouts on the direct subprocess are not a security containment mechanism. Avoid concurrent runs.

Verify `python --version`, `python -m pip --version`, and `python -c "from importlib.metadata import version; print(version('setuptools'))"` using the intended approved builder. If you lack that builder, use a fresh virtual environment and install the reviewed setuptools wheel and any required approved build dependencies from your locally provisioned wheelhouse. Example (paths are placeholders; replace them with reviewed absolute paths, and use `builder\\Scripts\\python.exe` on Windows):

```bash
python3.13 -m venv builder
builder/bin/python -m pip install --no-index --find-links /approved/wheelhouse setuptools==82.0.1
builder/bin/python -m pip --version
builder/bin/python -c "from importlib.metadata import version; print(version('setuptools'))"
```

The builder provisioning example depends on your local approved wheelhouse; stop if it is missing. Do not install from arbitrary online indexes or fall back to the system Python. The lab's non-isolated build uses the reviewed builder's already installed backend (see File 01). No separate runtime dependency on setuptools is declared. `--no-index` prevents pip's ordinary index search; it does not sandbox arbitrary build code, so use only reviewed local sources. You may study the source and metadata without building if provisioning is unavailable, but installed behavior remains unverified.

### 8.2 Project layout and implementation

The generator below writes the full host and all plugin projects. It refuses to overwrite an existing project root. You should first read the host and the `double` fixture, draw the dependency arrows, and predict the negative fixtures before reading the test suite. The root is automatically created by the driver. Do not run the generator against any existing directory.

```text
<temporary-root>/
  projects/
    host/pyproject.toml
    host/src/c04_host/__init__.py
    double/pyproject.toml
    double/src/c04_double/__init__.py
    collision/pyproject.toml
    collision/src/c04_collision/__init__.py
    ... other local fault fixture projects, same layout ...
  wheels/     # built local artifacts
  consumer/   # isolated installed dependencies, not an OS sandbox
  outside/    # working directory unrelated to package source
```

The host's approval map deliberately includes broken fixtures for diagnostic teaching. Never transfer that map to a production deployment. The generator is a compact way to define nine packages reproducibly, not a requirement that production plugin authors use code generation. Read each string as the actual Python file that will be built.

Create `create_demo.py`:

```python
from pathlib import Path
import sys

HOST = '''"""Select and run locally approved version-1 transformations."""
from dataclasses import dataclass
from importlib.metadata import EntryPoint, entry_points
import re
from typing import Protocol

GROUP = "c04plugin.transforms.v1"

class Plugin(Protocol):
    api_version: int
    def transform(self, value: int) -> int: ...

class PluginError(Exception):
    """Base error for expected host-side plugin failures."""

class MissingPlugin(PluginError): pass
class DuplicatePlugin(PluginError): pass
class UnapprovedPlugin(PluginError): pass
class PluginLoadError(PluginError): pass
class PluginContractError(PluginError): pass
class PluginExecutionError(PluginError): pass

@dataclass(frozen=True)
class Approval:
    distribution: str
    version: str
    target: str

# A deployment policy, not an automatically populated list of installed code.
POLICY = {
    "double": Approval("c04-plugin-double", "1.0.0", "c04_double:plugin"),
    "broken": Approval("c04-plugin-broken", "1.0.0", "c04_broken:plugin"),
    "old": Approval("c04-plugin-old", "1.0.0", "c04_old:plugin"),
    "bad-result": Approval("c04-plugin-bad-result", "1.0.0", "c04_bad_result:plugin"),
    "no-method": Approval("c04-plugin-no-method", "1.0.0", "c04_no_method:plugin"),
    "crash": Approval("c04-plugin-crash", "1.0.0", "c04_crash:plugin"),
}
# Fault fixtures are approved ONLY in this disposable lab. Do not use this policy in production.

def canonical(name: str) -> str:
    return re.sub(r"[-_.]+", "-", name).lower()

def discover() -> tuple[EntryPoint, ...]:
    return tuple(entry_points(group=GROUP))

def select(name: str) -> EntryPoint:
    candidates = [ep for ep in discover() if ep.name == name]
    if not candidates:
        raise MissingPlugin(name)
    if len(candidates) != 1:
        raise DuplicatePlugin(name)
    ep = candidates[0]
    approved = POLICY.get(name)
    if approved is None or ep.dist is None:
        raise UnapprovedPlugin(name)
    dist_name = ep.dist.metadata.get("Name")
    if (not dist_name or canonical(dist_name) != canonical(approved.distribution)
            or ep.dist.version != approved.version or ep.value != approved.target):
        raise UnapprovedPlugin(name)
    return ep

def run(name: str, value: int) -> int:
    if type(value) is not int or not 0 <= value <= 100:
        raise ValueError("value must be an integer in [0, 100]")
    ep = select(name)
    try:
        obj = ep.load()
    except Exception as exc:
        raise PluginLoadError(name) from exc
    try:
        api = getattr(obj, "api_version", None)
        fn = getattr(obj, "transform", None)
    except Exception as exc:
        raise PluginContractError(name) from exc
    if type(api) is not int or api != 1 or not callable(fn):
        raise PluginContractError(name)
    try:
        result = fn(value)
    except Exception as exc:
        raise PluginExecutionError(name) from exc
    if type(result) is not int or not 0 <= result <= 10_000:
        raise PluginContractError(name)
    return result
'''

PLUGIN = '''class Double:
    api_version = 1

    def transform(self, value: int) -> int:
        return value * 2

plugin = Double()
'''

FIXTURES = {
    "double": ("double", PLUGIN),
    "collision": ("double", "raise RuntimeError('collision must not be imported')\n"),
    "broken": ("broken", "raise ImportError('deliberate local fixture')\n"),
    "old": ("old", PLUGIN.replace("api_version = 1", "api_version = 2")),
    "bad-result": ("bad-result", PLUGIN.replace("return value * 2", "return True")),
    "no-method": ("no-method", "class Bad:\n    api_version = 1\nplugin = Bad()\n"),
    "crash": ("crash", PLUGIN.replace("return value * 2", "raise RuntimeError('deliberate invocation failure')")),
    "unknown": ("unknown", "raise RuntimeError('unapproved plugin must not be imported')\n"),
}


def write_project(root: Path, slug: str, dist: str, module: str,
                  source: str, entry: str | None = None) -> None:
    project = root / slug
    package = project / "src" / module
    package.mkdir(parents=True, exist_ok=False)
    (package / "__init__.py").write_text(source, encoding="utf-8")
    requirements = '[]' if entry is None else '["c04-plugin-host>=1,<2"]'
    metadata = f'''[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "{dist}"
version = "1.0.0"
requires-python = ">=3.13,<3.14"
dependencies = {requirements}

[tool.setuptools.packages.find]
where = ["src"]
'''
    if entry is not None:
        metadata += f'\n[project.entry-points."c04plugin.transforms.v1"]\n{entry} = "{module}:plugin"\n'
    (project / "pyproject.toml").write_text(metadata, encoding="utf-8")


def create(root: Path) -> None:
    root.mkdir(exist_ok=False)
    write_project(root, "host", "c04-plugin-host", "c04_host", HOST)
    for slug, (name, code) in FIXTURES.items():
        write_project(root, slug, "c04-plugin-" + slug,
                      "c04_" + slug.replace("-", "_"), code, name)


if __name__ == "__main__":
    create(Path(sys.argv[1]))
```


### 8.3 Walk through the implementation

- `write_project` creates a source layout, the module file, project version and build-system metadata. The host requires no runtime packages; each plugin declares the host range and advertises exactly one custom entry point. All project names are synthetic; none are intended for publication.
- `Approval` is a small immutable record. The policy map is fixed for this teaching process. The canonicalization function normalizes distribution names for comparison, not entry-point names. Version and target are exact string comparisons by local policy; this is not a general PEP 440 resolver.
- `discover()` returns actual metadata records. `select()` first enforces uniqueness, then checks declared provider identity. Approval occurs before `load()`. It cannot authenticate the distribution.
- `run()` validates the exact input type and range before executing anything. It loads the object, checks version and method, calls the method, validates the result, and returns it or raises a documented host exception. Ordinary unexpected import/call failures are chained. Metadata-access failures outside these checks can propagate; a hardened production host needs an explicit inventory/metadata error policy too.
- The good fixture implements the simple double algorithm. The broken fixture raises on import; the old fixture has the wrong contract version; the bad-result fixture returns `True`; the no-method fixture lacks the required callable; the crash fixture raises when called. Collision and unknown fixtures deliberately raise if incorrectly imported, making an incorrect loading order visible without using dangerous code.

Predict these outcomes now: `run('double', 7)`, `run('double', True)`, `run('old', 7)`, `run('unknown', 7)`, and `run('double', 7)` with the collision wheel also installed. Explain why the collision case should never load either candidate even though one is approved. Compare predictions with the next test phases.

## 9. Guided practical B — Inspect wheel metadata and install independently

**Difficulty:** intermediate. **Goal:** demonstrate that registration is a property of installed metadata, and validate distribution identity before using plugin code. **Problem:** build all projects locally, examine their wheel contents, install only the host, then install the plugin distributions and test outside the source checkout. **Acceptance:** exact expected wheel count, plugin metadata includes group/name/value and host dependency, initial discovery is empty, post-install discovery exposes the intended candidates, `pip check` reports no broken declared dependencies. **Safety:** shared lab constraints in Section 8 apply. Use the following test script and driver; they implement the acceptance checks in Sections 9–11. Read every command before running it.

Create `verify_demo.py` (these are guided acceptance tests; independent tasks later must use new cases):

```python
"""Run only against the installed local lab packages in a clean consumer."""
import sys
import unittest
from dataclasses import replace
from unittest.mock import patch
import c04_host as host

PHASE = sys.argv.pop(1)

class Absent(unittest.TestCase):
    def test_empty_group(self):
        self.assertEqual(host.discover(), ())

    def test_missing(self):
        with self.assertRaises(host.MissingPlugin):
            host.run("double", 7)

class Installed(unittest.TestCase):
    def test_00_discovery_is_not_import(self):
        self.assertNotIn("c04_double", sys.modules)
        ep = host.select("double")
        self.assertEqual(ep.value, "c04_double:plugin")
        self.assertEqual(ep.dist.metadata["Name"], "c04-plugin-double")
        self.assertEqual(ep.dist.version, "1.0.0")
        self.assertNotIn("c04_double", sys.modules)
        self.assertNotIn("c04_broken", sys.modules)

    def test_01_known_values(self):
        for value, expected in [(0, 0), (7, 14), (100, 200)]:
            with self.subTest(value=value):
                self.assertEqual(host.run("double", value), expected)
        self.assertIn("c04_double", sys.modules)

    def test_02_invalid_input(self):
        for value in (-1, 101, True, "7", 7.0):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    host.run("double", value)

    def test_03_unknown(self):
        with self.assertRaises(host.UnapprovedPlugin):
            host.run("unknown", 7)
        self.assertNotIn("c04_unknown", sys.modules)

    def test_04_version_policy(self):
        approval = replace(host.POLICY["double"], version="2.0.0")
        with patch.dict(host.POLICY, double=approval):
            with self.assertRaises(host.UnapprovedPlugin):
                host.select("double")

    def test_05_target_policy(self):
        approval = replace(host.POLICY["double"], target="wrong:object")
        with patch.dict(host.POLICY, double=approval):
            with self.assertRaises(host.UnapprovedPlugin):
                host.select("double")

    def test_06_distribution_policy(self):
        approval = replace(host.POLICY["double"], distribution="other")
        with patch.dict(host.POLICY, double=approval):
            with self.assertRaises(host.UnapprovedPlugin):
                host.select("double")

    def test_07_import_failure(self):
        with self.assertRaises(host.PluginLoadError) as caught:
            host.run("broken", 7)
        self.assertIsInstance(caught.exception.__cause__, ImportError)

    def test_08_api_version(self):
        with self.assertRaises(host.PluginContractError):
            host.run("old", 7)

    def test_09_wrong_result(self):
        with self.assertRaises(host.PluginContractError):
            host.run("bad-result", 7)

    def test_10_missing_method(self):
        with self.assertRaises(host.PluginContractError):
            host.run("no-method", 7)

    def test_11_invocation_failure(self):
        with self.assertRaises(host.PluginExecutionError) as caught:
            host.run("crash", 7)
        self.assertIsInstance(caught.exception.__cause__, RuntimeError)

class Collision(unittest.TestCase):
    def test_conflict_rejected_before_loading(self):
        self.assertEqual(sum(ep.name == "double" for ep in host.discover()), 2)
        with self.assertRaises(host.DuplicatePlugin):
            host.run("double", 7)
        self.assertNotIn("c04_double", sys.modules)
        self.assertNotIn("c04_collision", sys.modules)

if __name__ == "__main__":
    cases = {"absent": Absent, "installed": Installed, "collision": Collision}
    suite = unittest.defaultTestLoader.loadTestsFromTestCase(cases[PHASE])
    result = unittest.TextTestRunner(verbosity=2).run(suite)
    raise SystemExit(0 if result.wasSuccessful() else 1)
```


Create `run_demo.py`. It orchestrates the local builds, prints metadata and hashes, creates a fresh consumer, and runs the verification phases in separate processes. It explicitly sets pip to avoid ambient configuration and indexes for this local exercise. It uses exact wheel paths rather than fetching similarly named packages. Its timeout applies to direct subprocesses, not arbitrary descendants. The generated fixtures have no network or subprocess logic. The program removes its temporary tree on normal exit or ordinary Python exceptions; an externally killed process can leave that tree behind.

```python
"""Run from a reviewed Python 3.13 builder with setuptools 82.0.1 and pip."""
from pathlib import Path
import hashlib
from importlib.metadata import version
import os
import subprocess
import sys
import tempfile
import tomllib
import venv
from zipfile import ZipFile
from create_demo import create, FIXTURES


def main() -> None:
    if sys.version_info[:2] != (3, 13) or version("setuptools") != "82.0.1":
        raise RuntimeError("Use the approved Python 3.13 / setuptools 82.0.1 builder")
    # Keep pip's ambient index and configuration out of this local-only run.
    env = {k: v for k, v in os.environ.items()
           if not k.startswith(("PIP_", "PYTHON"))}
    env["PIP_CONFIG_FILE"] = os.devnull
    env["PIP_DISABLE_PIP_VERSION_CHECK"] = "1"
    tests = Path(__file__).resolve().with_name("verify_demo.py")
    with tempfile.TemporaryDirectory(prefix="c04-plugins-") as tmp:
        root = Path(tmp)
        projects, wheels, outside = root / "projects", root / "wheels", root / "outside"
        create(projects)
        wheels.mkdir()
        outside.mkdir()

        def run(args: list[str], cwd: Path = outside) -> None:
            print("RUN:", *args, flush=True)
            subprocess.run(args, cwd=cwd, env=env, check=True, timeout=120)

        for slug in ("host", *FIXTURES):
            with (projects / slug / "pyproject.toml").open("rb") as f:
                assert tomllib.load(f)["project"]["version"] == "1.0.0"
            run([sys.executable, "-I", "-m", "pip", "wheel", "--no-index", "--no-deps",
                 "--no-cache-dir", "--no-build-isolation", "--wheel-dir", str(wheels),
                 str(projects / slug)])
        artifacts = {}
        for slug in ("host", *FIXTURES):
            stem = "c04_plugin_" + slug.replace("-", "_")
            (wheel,) = wheels.glob(stem + "-1.0.0-*.whl")
            artifacts[slug] = wheel
            print("SHA256", hashlib.sha256(wheel.read_bytes()).hexdigest(), wheel.name, flush=True)
            with ZipFile(wheel) as z:
                (metadata,) = [n for n in z.namelist() if n.endswith(".dist-info/METADATA")]
                print(z.read(metadata).decode().strip(), flush=True)
                if slug != "host":
                    (ep_file,) = [n for n in z.namelist() if n.endswith(".dist-info/entry_points.txt")]
                    print(z.read(ep_file).decode().strip(), flush=True)

        def consumer(label: str) -> Path:
            directory = root / label
            venv.EnvBuilder(with_pip=True).create(directory)
            return directory / ("Scripts/python.exe" if os.name == "nt" else "bin/python")

        def install(python: Path, *slugs: str) -> None:
            run([str(python), "-I", "-m", "pip", "install", "--no-index", "--no-cache-dir",
                 *[str(artifacts[slug]) for slug in slugs]])
            run([str(python), "-I", "-m", "pip", "check"])

        py = consumer("consumer")
        install(py, "host")
        run([str(py), "-I", str(tests), "absent"])
        install(py, *(slug for slug in FIXTURES if slug != "collision"))
        run([str(py), "-I", str(tests), "installed"])
        run([str(py), "-I", "-c", "import c04_host; print(c04_host.__file__); print(c04_host.run('double', 7))"])
        # Add a second provider; verify collision fails before import in a fresh process.
        install(py, "collision")
        run([str(py), "-I", str(tests), "collision"])
        run([str(py), "-I", "-m", "pip", "uninstall", "-y", "c04-plugin-collision"])
        run([str(py), "-I", "-m", "pip", "check"])
        run([str(py), "-I", str(tests), "installed"])
    print("Temporary directory cleaned:", not root.exists(), flush=True)

if __name__ == "__main__":
    main()
```


### 9.1 Run and interpret

From the disposable workspace containing all three scripts, invoke your approved builder explicitly:

```bash
builder/bin/python -m py_compile create_demo.py verify_demo.py run_demo.py
builder/bin/python run_demo.py
```

Windows PowerShell: use `& .\builder\Scripts\python.exe -m py_compile create_demo.py verify_demo.py run_demo.py` and `& .\builder\Scripts\python.exe run_demo.py`. If the approved builder is outside this folder, use its actual path instead. You can save output to a new evidence log using your shell's ordinary redirection; choose a new name and do not overwrite earlier evidence. No activation is necessary when invoking the intended interpreter directly. Do not set arbitrary `PYTHONPATH` or modify system site-packages to fix an import error. The Windows command forms are provided for portability; verify on your own system before claiming support.

The `pip wheel` command uses the local source project, no index, no dependency build, no cache and no automatic build isolation. It still runs a build backend. Inspect the generated wheel's `METADATA` and `entry_points.txt` using `ZipFile` without extracting arbitrary archives. `pip install` installs the exact wheel paths; it resolves the declared host dependency against the already installed host. `pip check` verifies declared installed requirements, not whether transforms are correct. `-I` selects Python isolated mode (ignoring relevant environment and user site/current script directory import paths); it does not isolate OS resources. The working directory is deliberately outside the source checkout. `uninstall -y` is restricted to one known synthetic collision distribution in the temporary consumer. Never copy that command into your primary environment.

The expected good metadata includes:

```text
Name: c04-plugin-double
Version: 1.0.0
Requires-Python: <3.14,>=3.13
Requires-Dist: c04-plugin-host<2,>=1
[c04plugin.transforms.v1]
double = c04_double:plugin
```

The ordering of specifiers, output lines and wheel digest values may differ by tool/environment. A SHA-256 printed by the driver is a local identity record, not a signature. Save the log, artifact names and hashes; do not compare them to unrelated build hashes as if they establish byte-for-byte reproducibility. To preserve actual wheel bytes for an independent review, rerun in a separately reviewed retained workspace using the same project generator and build commands; do not disable cleanup by blindly editing the driver.

### 9.2 What happens before and after installation?

In the host-only phase, `host.discover()` should be empty, and `host.run('double', 7)` raises `MissingPlugin`. After installing the good and fault fixtures (excluding the collision), metadata includes their advertisements. `test_00_discovery_is_not_import` runs before the success invocation and verifies that `c04_double` is not in `sys.modules` when selected. The group query itself should not trigger the advertised `c04_broken` import. Then the success test proves the object is actually loaded on demand. The smoke invocation prints a path within the consumer's site-packages and `14`. Inspect the path, not merely the number, to avoid falsely testing the checkout.

Record the consumer's installed Python/pip versions separately from the builder if you extend the driver. A successful host-only build without its plugin does not prove the extension contract; a successful wheel installation without invocation does not prove runtime compatibility. A source-level unit test also does not prove that the metadata declaration was included.

## 10. Guided practical C — Verify selection and contract failures

**Difficulty:** intermediate to advanced. **Goal:** establish the order of checks, preserve failure categories, and compare API contract checks with semantic tests. **Input:** installed local fixtures and a fixed independent set of input/output values. **Nonfunctional requirements:** deterministic behavior, no side effects for invalid/unapproved selection, no broad swallowing of exceptions. **Acceptance:** all 12 installed-phase tests pass for the intended reasons; the successful plugin returns known values; all fault fixtures fail as specified; exception chaining retains diagnostic causes. **Security:** do not add unknown packages or allow arbitrary targets.

### 10.1 Trace the success path

For `run('double', 7)`:

1. Exact type and interval check passes.
2. Discover the version-1 group and select name `double`.
3. The candidate count is one; distribution, version, and value match the approval record.
4. Load `c04_double:plugin`. The module is imported if it is not already cached; `Double()` creates the advertised instance at module initialization.
5. Its `api_version` is 1 and `transform` is callable.
6. Call `transform(7)`; multiplication returns 14.
7. Validate that 14 is an exact integer within the host's output range; return it.

The expected outcomes are listed in the tests. The known output 14 is not derived by calling the implementation a second time. Test independent edge values, and explain why `True` must be rejected explicitly. Add an independent test for a plugin returning 10,001 later; the current wrong-result fixture tests type rejection, not every possible range violation.

### 10.2 Trace the failure paths

| Fixture or condition | Expected host response | Has the advertised module been loaded? |
|---|---|---|
| host only | `MissingPlugin` | no |
| invalid value | `ValueError` | no additional load by the call |
| unknown installed fixture | `UnapprovedPlugin` | no |
| approval version, target or distribution changed | `UnapprovedPlugin` | no load by selection |
| broken fixture | `PluginLoadError` with `ImportError` cause | import attempted, unsuccessful |
| old fixture | `PluginContractError` | yes |
| no-method fixture | `PluginContractError` | yes |
| bad-result fixture | `PluginContractError` | yes; transform was invoked |
| crash fixture | `PluginExecutionError` with `RuntimeError` cause | yes; transform was invoked |
| two `double` providers | `DuplicatePlugin` | neither loaded by selection |

The tests use `patch.dict` only to vary the approval policy, not to fake metadata or plugin execution. Installed metadata, loading and invocation are real. Do not mock `ep.load()` for the principal integration test or delete failure assertions to make it pass. `test_00` uses the normal unittest name ordering in a fresh process; if reorganizing tests, preserve its initial-state requirement explicitly rather than assume global test ordering in a larger suite. The test runner's exit code is nonzero for any failed test. `assert` in the driver is an internal teaching consistency check, not untrusted-input validation. The host uses explicit exceptions.

### 10.3 Independent modification within the guided lab

Before editing, capture the original success/failure log. In a copied disposable lab, change the good plugin's implementation to return `value * 3` without changing the tests. Predict which semantic cases fail and why 0 still passes. Run the modified lab and retain the failure. Restore the expected behavior and rerun. Do not label the changed algorithm compatible merely because output validation still passes. This mutation experiment is a learner task; record the actual outcome yourself. Graduated hints: first compare the known expected values; next distinguish contract from algorithm semantics; finally locate the exact assertion that detects the change. Do not change the expected values to conceal the mutation.

## 11. Guided practical D — Collision, recovery and clean deployment

**Difficulty:** advanced beginner. **Goal:** demonstrate a collision from real separately installed distributions and recover without changing source code. **Problem:** install the collision wheel advertising the same group/name, then attempt the requested plugin. **Requirements:** reject the duplicate before either target loads; diagnose both provider records; remove only the known disposable collision package; repeat the installed-phase suite in a fresh Python process. **Expected evidence:** one collision test passes, metadata count is two during conflict, no candidate appears in `sys.modules`, then the 12 installed-phase tests pass again. **Trade-off:** deterministic fail-closed behavior protects correctness but can reduce availability. **Cleanup:** driver handles normal completion; preserve the logs, not the environment.

A new process matters. An already running process can retain module objects, cached registries and references after files change. Removing a distribution does not unload its code from memory. Production recovery should generally recreate the approved environment and restart, not mutate an active service's site-packages. In this controlled lab, uninstalling one known fixture from a disposable environment and using a new Python process is sufficient to demonstrate the metadata conflict recovery.

To investigate candidates without loading, use the Section 4 inspection loop in the consumer at the appropriate driver phase; print the group/name/value and distribution name/version, never invoke unknown targets. The correct fix is to reconcile the approved installation, not to select the first result or delete an assertion. The collision fixture's deliberate import exception is a safeguard against accidentally loading it during the test. If you get a `PluginLoadError` instead of `DuplicatePlugin`, investigate the order of selection and loading.

### 11.1 Acceptance evidence and stop conditions

A successful full driver run should end with 2 host-only tests, 12 installed tests, 1 collision test, then 12 recovered tests, plus metadata logs and a smoke value of 14. These are **expected** results; your log must show actual outcomes. Stop on a build failure, timeout, unexpected distribution, mismatched backend, wrong import origin or failed test. Do not automatically bypass dependencies or lower version requirements. If interrupted externally, inspect the exact temporary directory path printed in the log; after confirming it was created by this lab and contains no needed files, remove that directory using the file manager. Never delete a wildcard set of temporary directories. No public index, account, credential, or publishing activity is necessary.

## 12. Systematic diagnosis and common misconceptions

| Symptom | Diagnostic sequence | Corrective action |
|---|---|---|
| No entry points found | check `sys.executable`, installed distributions, exact group and built `entry_points.txt` | install the reviewed wheel into the intended consumer; rebuild if metadata was omitted |
| Wrong plugin selected | list all candidate metadata and approval fields; inspect group/name exactly | fix deployment policy or installed inventory; fail on ambiguity |
| `PackageNotFoundError` inspecting a name | distinguish distribution and import package names; verify installation | query the actual distribution name |
| `ModuleNotFoundError` during load | inspect exception cause, wheel contents, target path and declared dependencies | fix package discovery/configuration or dependencies, rebuild and reinstall |
| `AttributeError` during load | target module exists but object reference may not | correct target value; do not add a dummy attribute merely to pass loading |
| Compatible version but wrong interface | check host/API version separately, callable contract and actual tests | correct plugin, publish only after authorized compatibility verification |
| `pip check` passes but transform fails | declared dependencies satisfied does not establish behavior | reproduce invocation; write independent expected values |
| New plugin invisible in running application | verify installation in correct environment; examine cached registry/process | use a fresh verified process/environment |
| Discovery itself raises | inspect metadata/provider implementation in safe environment | treat inventory as unreliable; fail closed rather than skip unexpected entries silently |
| Build fails locally | inspect frontend command, backend version, TOML and source layout; check approved builder | restore approved dependency tooling; do not blindly use `--no-build-isolation` in another environment |

A useful debugging sequence is reproduce → identify the stage → inspect evidence → formulate a hypothesis → make a minimal reviewed correction → repeat the original failing case → rerun the baseline. If two possible causes exist, design a test to distinguish them. A valid import path does not establish a valid plugin contract. A loaded object does not establish a valid algorithm. A correct output once does not establish safety, reliability or all supported inputs. Do not install more packages until you know which stage is failing.

## 13. Engineering transfer and trade-offs

| Context | Appropriate extension point | Engineering responsibility |
|---|---|---|
| Data engineering | validation rule or format reader | define record schemas, missing-value handling and deterministic failure policy |
| Backend engineering | storage/serialization adapter | define interface, lifecycle and consistency; test real integration boundaries |
| Machine learning | feature transformation or metric calculation | verify training/inference parity, shapes, numerical behavior and supported versions |
| MLOps | evaluation adapter distributed separately | record model/data/tool versions and plugin provenance; verify rollout and rollback |
| Generative AI | reviewed retrieval/ranking adapter | define input/output contracts and explicit permissions; do not treat discovery as authorization |
| Agentic AI | approved tool implementation registry | separate tool discovery from capability approval and execution; downstream security engineering remains necessary |
| AI infrastructure | backend-specific implementation | plan CPU/GPU, native ABI and driver dependencies; consider per-worker dependency isolation |

The same architecture is useful only when extension deployment really is independent. A notebook with two transformation functions does not need packaging-based discovery. A distributed service accepting customer-supplied plugins cannot rely on this architecture alone. An explicit registry is often faster to understand and easier to audit; entry points add independent distribution and metadata interoperability but add packaging, compatibility, policy and operations overhead. A framework is justified only by additional requirements such as many hook types, ordered composition and lifecycle management. Never assume an extension pattern inherently improves performance, scalability or security.

## 14. Independent engineering exercises — attempt without a complete solution

All tasks use the local Python 3.13 fixture builder or your equivalent approved offline environment. Work in copied disposable projects, with no credentials or remote installs, and use separate consumer environments. For every exercise record objective, project tree, tool versions, declared requirements, contract, before/after observations, actual tests and limitations. Use independent expected values. Stop on unexpected commands or resource usage; remove only your known temporary directory after preserving evidence. Provide code, metadata and test evidence in your learning workspace, not new curriculum files. No complete solutions are supplied.

### Exercise 1 — Add a cap plugin (beginner/intermediate)

**Problem:** support a new independently distributed `cap` implementation returning `min(value, 20)` for integers in the host interval. The host core must not import the cap implementation. **Interface:** v1 group, name `cap`, `transform(int) -> int`, exact integer results. **Inputs/outputs:** 0 → 0, 19 → 19, 20 → 20, 21 → 20, 100 → 20; invalid inputs rejected by host. **Architecture:** a separate `src/` project with host dependency and entry-point metadata; update only deployment approval to permit the new provider. **Constraints:** standard-library runtime, no existing double behavior changes. **Hints:** first identify distribution/import/entry names; then design metadata; finally verify wheel installation in a new consumer. **Acceptance:** absence before install, denial before approval, expected outputs after approval, double regression, import outside checkout, `pip check`, metadata and hash record. Explain why editing the host's approval policy is not the same as importing a new implementation in its source.

### Exercise 2 — Diagnose a wrong-target release (intermediate)

**Problem:** create two versions of your own cap fixture: one advertises a nonexistent attribute, the other repairs it. Use distinct artifact versions and explicit approvals. **Requirements:** show successful installation but a load failure with the original cause, then restore the expected interface with the corrected artifact in a new environment. **Cases:** missing target, wrong approved version, correct version and target, valid and invalid input. **Hints:** inspect `entry_points.txt` first; distinguish policy failure from attribute resolution; then compare artifact versions. **Acceptance:** keep both logs and hashes, no automatic fallback, no weakened test, explain root cause and recovery. Do not intentionally publish broken artifacts.

### Exercise 3 — Test contract compatibility (intermediate/advanced)

**Problem:** a partner team claims its plugin implements API v1. Build a controlled fixture whose method accepts an incompatible signature or returns 10,001; choose one first and then test the other. **Requirements:** specify the generic host contract and plugin-specific semantic contract independently; identify the stage and exact expected error; provide tests that fail if a faulty result is accepted. **Hints:** `callable` is not a signature test; a correctly typed result can violate range; read the host call boundary. **Acceptance:** installed wheel tests, negative diagnostics, evidence of a minimal correction, full original regression suite. Discuss why type annotations, `Protocol` and successful dependency resolution are not enough. No hostile code needed.

### Exercise 4 — Make a controlled selection registry (advanced)

**Problem:** improve a host that scans metadata on every request. Propose an explicit startup registry for the approved set and explain lifecycle semantics. **Requirements:** reject duplicates before any approved object loads, retain discovery/selection separation, document whether loading is lazy or eager, fail on required-plugin absence, define optional-plugin behavior; no automatic fallback. **Cases:** empty inventory, one good provider, two conflicting providers, unapproved provider, import and invocation failures, repeated calls. **Hints:** decide what to cache before how; preserve provider metadata; separate policy validation from runtime object loading. **Acceptance:** draw the dependency graph, implement and test in clean consumer, preserve behavior of double, explain cache invalidation via redeploy/restart; compare scan cost with registry cost without claiming benchmark numbers you have not measured. Add a static type check if the approved checker is available; retain diagnostics, do not disable rules. If unavailable, review types manually and mark static analysis pending.

## 15. Integrated mini-project — Pluggable feature-quality rule runner

**Difficulty:** intermediate/advanced. **Purpose:** combine library interface design, package building, installed discovery, deployment policy, verification and independent architectural judgement. This is a lesson exercise, not a replacement for Module 22's original `Projects/01-build-and-install-a-local-wheel.md` or the stage-level plugin task engine.

### 15.1 Problem and requirements

A synthetic feature-processing pipeline needs independent integer transformation plugins from two internal teams. Design a host and at least two separate plugin distributions; e.g., clamp and offset. Use a versioned interface with explicit allowed input/output types and bounds, deterministic outputs, a documented required/optional plugin policy and meaningful exceptions. The pipeline receives a logical plugin key and a number; it must never accept user-provided module paths. Support installed metadata discovery, approved provider identity and duplicate rejection before import. Use an actual host dependency requirement in each plugin. Optionally document (but do not install unknown third-party dependencies for) an extra that adds one distinct capability.

**Nonfunctional requirements:** understandable source layout, no secrets/network/production data, no uncontrolled resources, no external releases, minimal dependencies, repeatable local build/install commands and clear failure messages. Do not add a web server, database, agent framework, GPU runtime or distributed scheduler. Prefer ordinary Python classes/functions. A subprocess is not required for this trusted lab; identify the trust limitation in the ADR.

### 15.2 Architecture and milestones

```text
workspace (disposable)
  host-project/src/<host_import>/
  clamp-project/src/<clamp_import>/
  offset-project/src/<offset_import>/
  test artifacts and evidence (local only)
       |
  build wheels -> inspect metadata/hashes -> clean consumer
       |
  request -> host policy -> selected plugin -> contract and result checks
```

1. Write the API contract, inputs, outputs and errors before implementing. Decide on required versus optional plugins and version policy. Draft an ADR comparing explicit registration with installed discovery.
2. Implement the host's discovery and selection, then the plugin code independently. Ensure no direct host import of implementations. Provide a short README with interpreter/version prerequisites, build/install/test commands, sample values and limitations.
3. Build reviewed local artifacts and inspect metadata. Install into a new environment outside the checkout. Test good behavior, declared dependency consistency and metadata provider identity.
4. Reproduce an absent plugin, duplicate name, wrong version, broken target and invalid result. Record expected vs actual evidence. Fix one deliberate defect without altering unrelated behavior. Keep the previous tests and compare diffs manually.
5. Run a no-AI review: recreate one plugin from the contract without copying code, design an unseen boundary test, and defend the result. Evaluate what controls would be needed if plugins came from untrusted third parties; do not actually run untrusted code.

### 15.3 Acceptance and deliverables

| Criterion | Required evidence |
|---|---|
| Independent distribution | host and two plugin wheel filenames, metadata, hashes; host source has no direct implementation imports |
| Deterministic selection | absent/unique/duplicate/unapproved tests with actual installed metadata |
| Compatibility | explicit Python and host version requirements, API version and actual tested environment matrix |
| Correctness | independently established normal, boundary, invalid-input, wrong-target, wrong-result and invocation-failure test results |
| Reproducibility | reviewed local builder version and exact build/install commands, clean consumer, `pip check`, import origin |
| Security | source and dependency review, approval policy, no untrusted execution, no network or credentials in required workflow |
| Engineering judgment | ADR with alternatives, consequence and reconsideration criteria; explanation of one defect and correction |
| Independent defence | implement one change without AI, explain call chain, show actual test evidence and preserve test integrity |

Deliver a local project README, source/configurations, test cases, ADR, artifact inventory and a concise run/evidence record. No external publishing or new curriculum paths. If a required tool or platform is missing, state what you could not verify; never replace actual execution evidence with a predicted log. A successful local project is not evidence of production readiness.

## 16. Knowledge assessment and technical defence

Answer without assistance first. Then check your reasoning against the conceptual sections, documentation and actual logs. Do not consult a full solution before attempting the exercises.

1. Distinguish import package, distribution, entry-point group, name and value using an example you invent.
2. Why does quoting a dotted group name matter in TOML?
3. Why does a custom group not automatically create an executable command?
4. Draw the sequence from `pyproject.toml` to an installed `EntryPoint` object.
5. What does `entry_points(group=...)` return? What does it not do?
6. Explain what code can execute during `.load()` and why reading metadata is different.
7. Why is a dictionary comprehension keyed only by entry-point name a poor duplicate policy?
8. Two distributions advertise `double`. One is approved. What does this host do and why?
9. Why is a distribution's declared name/version/target not proof of artifact authenticity?
10. What is the difference between a host version requirement and an interface version?
11. Why may `pip check` pass while a plugin cannot be loaded?
12. Why does `callable(obj.transform)` not establish behavioral compatibility?
13. Why does the host reject booleans as input and output?
14. Explain the difference between load failure, contract failure and invocation failure.
15. What does exception chaining preserve, and what should not be exposed to external callers?
16. How do extras differ from mandatory dependencies? When is an optional extra inappropriate?
17. What changes when a loaded plugin is uninstalled from disk while the host process is running?
18. How would you test that discovery did not import the target?
19. Explain the time/space cost of selection without claiming a universal import or I/O bound.
20. In what case is explicit registration a better architecture? When might entry-point discovery help?
21. What is the security limitation of a venv, allowlist, hash and Protocol check?
22. Describe how you would detect AI-generated tests that accidentally bypass real discovery or weaken the intended failure cases.

**Closed-book defence:** draw the two dependency graphs (source dependencies vs runtime calls); explain all seven selection/execution failure categories; propose how to support an API v2 while maintaining a v1 consumer; diagnose a duplicate that appears after installation; demonstrate one new local plugin and one deliberately rejected case without AI. State precisely what your test evidence does and does not prove.

## 17. Completion evidence, mastery gate and remediation

Use this proposed evidence template locally. It is not a substitute for approved stage templates if your curriculum later supplies them.

```text
Lesson: 22.04 plugin architectures with entry points
Date and environment:
Python / pip / build backend versions:
Platform / architecture:
Approved artifact origins and hashes:
Source tree / configuration revision:
Expected behavior and independent oracle:
Actual build / install / metadata evidence:
Actual test results (normal, boundary, negative):
Failure hypothesis, evidence, correction, regression:
Supported combinations tested / not tested:
Security and licensing limitations:
Independent change and technical explanation:
Outstanding remediation:
```

| Assessment area | Proposed points | Evidence |
|---|---:|---|
| Conceptual understanding and discovery/load distinction | 20 | closed-book explanation and diagram |
| Packaging and installed metadata | 20 | local artifact inspection, clean install |
| Contract design and correct plugin behavior | 20 | independent implementation and semantic tests |
| Failure diagnosis and recovery | 20 | absent, duplicate, unapproved, load/contract/invocation cases |
| Engineering judgment, trust, reproducibility and independent defence | 20 | ADR, evidence log, no-AI modification |

Suggested threshold: 80/100 **and all critical gates**. This threshold is an instructional proposal, not an industry certification. Critical gates: no unapproved load; duplicates rejected before loading; actual installed success and failure evidence; no concealed failing tests; no unauthorized external actions or secrets; correct explanation that metadata discovery, dependency resolution and validation do not prove safety; independently implement and defend a plugin change. Missing evidence cannot be converted into a pass based on reading. If you fail discovery, review Sections 3–4 and repeat host-only vs installed tests. If you fail contract checks, revise Section 5 and use independent expected values. If you fail security reasoning, review Section 7 and Module 17. If installation fails, revisit Files 01–03 and 12. Repeat after correction with unchanged acceptance tests. Retain evidence, then clean only your own local temporary workspaces.

## 18. Key takeaways and next scheduled lesson

An entry point is metadata advertising an object, not the object itself. A plugin host defines the contract, checks deployment policy and selects a unique candidate before loading. Loading can execute arbitrary code; validating a returned object does not retroactively make it safe. Installation metadata, version constraints, interface validation and independent semantic tests are different layers of evidence. Keep dependencies and approvals explicit, avoid unnecessary frameworks, and require clean installed-environment tests for package-based extension mechanisms.

Next scheduled lesson: `08-namespace-packages-and-monorepos.md` (48/77 category, 06/18 module). It addresses shared import namespaces and multi-project repository organization, which are separate concerns from discovering installed entry points. Advance only after prerequisite and mastery evidence are reviewed; do not treat file generation as your completion of the learning activities.
