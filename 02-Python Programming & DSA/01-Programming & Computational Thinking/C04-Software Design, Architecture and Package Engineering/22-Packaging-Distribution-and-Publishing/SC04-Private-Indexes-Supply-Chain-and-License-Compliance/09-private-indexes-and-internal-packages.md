# Private indexes and internal packages

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `22-Packaging-Distribution-and-Publishing/`  
**Subcategory:** `SC04-Private-Indexes-Supply-Chain-and-License-Compliance/`  
**Scheduled position:** category 53/77; module 11/18.  
**Teaching baseline:** CPython 3.13; local laboratory tools: setuptools 82.0.1, pip 25.1.1, uv 0.10.0, packaging 25.0 (review tooling).  
**Scope:** local synthetic indexes, consumer resolution policies, internal distribution, and trust boundaries. No corporate account, network publication or real credential is required.

## 1. Purpose, prerequisites and learning outcomes

Imagine that a bank has developed a feature-validation library used by its credit-risk training and inference services. It cannot simply tell every employee to copy a source folder into every repository. The teams need a versioned package, a controlled place to retrieve it, and an installation policy that cannot silently select an unrelated distribution with the same name. The library might itself depend on public packages. How should an engineer build, approve, distribute and consume those dependencies without exposing the company's code or confusing package identities?

The previous lessons established local builds, version constraints, installed interfaces, publication, trust, release automation and consumer smoke tests. This lesson adds **source-selection and access policy** to those mechanisms. A package that passes every test may still be the wrong package for an organization. Conversely, a correctly authorized download may still contain defects. The next lesson owns SBOMs and detailed licensing compliance; enterprise repository operations and network security are downstream topics.

| Prerequisite | Readiness check | Revision if uncertain |
|---|---|---|
| 08.05–06, 08.08, 08.13 | Explain project metadata, lockfiles, versions, venv and dependency groups. | Draw a direct/transitive dependency graph and inspect a clean environment. |
| 22.01–02, 22.12 | Distinguish wheels, build hooks, runtime dependencies, compatibility. | Inspect a reviewed wheel and its metadata. |
| 22.05–07, 22.11 | Explain local build, authorization, hashes and release decision. | Review an exact-artifact manifest and clean-install checklist. |
| 09 testing, 17 security bridge | Predict failures and recognize untrusted code execution. | Revisit negative testing, credentials and least privilege. |
| Computer Fundamentals | Identify filesystem paths, HTTP, TLS, process environment and exit codes. | Review terminal, networking and environment variables. |

By the end, independently design a small internal package distribution workflow; explain the Simple Repository API; normalize distribution names; distinguish authentication and authorization; model source identity separately from version eligibility; demonstrate pip and uv resolution differences; pin approved artifacts; recognize missing-source failures; evaluate mirror and ACL policies; and document evidence without leaking credentials. Learning order: theory → predict outcomes → execute the local lab → inspect evidence → implement a variant without AI → defend decisions. Suggested effort: 4–6 hours plus independent work; time is not an achievement criterion.

## 2. Package distribution from first principles

### 2.1 Terminology

| Term | Meaning | Example or limitation |
|---|---|---|
| Source repository | Version-controlled source and history | A Git repository is not automatically an installable package index. |
| Distribution | Installable project identity and metadata | `c04-lab-feature-guard` |
| Import package | Python namespace used at runtime | `c04_lab_feature_guard` |
| Artifact | Concrete archive, with filename and bytes | A wheel or sdist from a reviewed revision |
| Artifact repository | Storage/service for artifacts | May support formats other than Python packages |
| Package index | Discovery interface mapping project names to available artifacts | A base `/simple/` URL and normalized project pages |
| Private index | Index whose access is restricted by policy | Internal packages and/or approved third-party packages |
| Mirror | A copy of some or all upstream content | May be periodically synchronized; not inherently curated |
| Caching proxy | Repository service fetching and retaining upstream content on demand | Can enforce policy, but cache alone is not approval |
| Wheelhouse | Directory of distribution files | Useful for local or offline installation; not necessarily a Simple API index |
| Resolver | Selects versions and artifacts consistent with requirements and policies | Selection is not a security audit. |

A private Git repository protects access to source according to its controls. A private package index controls artifact discovery/download according to its own controls. A team can use both, one, or neither. Installed code may still be readable by anyone with access to that environment. Private distribution is not DRM, encryption of installed Python code, or a guarantee that the package is safe.

### 2.2 From source to consumer

```text
Developer -> reviewed source revision -> restricted build job
                                      -> wheel/sdist + metadata + digest
                                      -> acceptance tests + approval
                                      -> internal repository (write identity)
Consumer -> approved index (read identity) -> resolver -> chosen artifact
         -> integrity and policy checks -> isolated Python environment
         -> installed API/CLI tests -> application deployment decision
```

The source author, release approver, repository writer, package reader and repository administrator need not be the same identity. Separating those roles reduces the blast radius of one stolen token. A data scientist who only installs a library should not have permission to overwrite its release or publish a new one.

### 2.3 How an index is queried

For a requirement `c04-lab-feature-guard>=1,<10`, an installer normalizes the name and queries a project page under the selected index base. A Simple Repository API implementation may provide HTML anchor links or a negotiated JSON response. File links identify distributions; metadata such as hashes and interpreter eligibility may be exposed. The frontend filters candidates, obtains metadata and resolves the dependency graph. A wheel is installed without building it; choosing an sdist can require executing build-backend hooks before a wheel is available. Discovery, resolution, build and installation are therefore different security boundaries.

Illustrative file tree, using actual layout conventions:

```text
index/
└── simple/
    ├── index.html
    └── c04-lab-feature-guard/
        ├── index.html
        └── c04_lab_feature_guard-1.0.0-py3-none-any.whl
```

An illustrative link (the placeholder digest is intentionally not executable configuration):

```html
<a href="c04_lab_feature_guard-1.0.0-py3-none-any.whl#sha256=APPROVED_DIGEST">c04_lab_feature_guard-1.0.0-py3-none-any.whl</a>
```

The actual lab generates the digest, rather than inventing a hash. The repository may serve files from separate hosts or storage paths. An approved index base is not necessarily the final artifact host; evaluate redirects, artifact origins and egress policy. A digest advertised by a compromised index can match its compromised artifact. It establishes byte consistency, not independent authorization.

### 2.4 Names and identity

Python distribution names are normalized by lowercasing and replacing runs of hyphens, underscores or periods with one hyphen. The import identifier follows Python syntax instead. Thus `Team_Feature.Guard`, `team-feature-guard` and `TEAM--FEATURE-GUARD` identify the same normalized project name. A prefix can help ownership and inventory but cannot reserve an equivalent public name, prove authorship or prevent a collision. Never test name availability by registering a name without approval.

```python
import re


def normalize(name: str) -> str:
    # Demonstration for already-valid distribution names, not a validator.
    return re.sub(r"[-_.]+", "-", name).lower()


assert normalize("Team_Feature.Guard") == "team-feature-guard"
assert normalize("TEAM--FEATURE-GUARD") == "team-feature-guard"
```

A release identity used by policy may include normalized name, version, approved repository, original source revision, wheel tag, SHA-256 and approval record. Two wheels with the same name/version can have different bytes; two wheels with the same name/version from different repositories may have different owners. Do not identify a release merely by a display name.

## 3. Authentication, authorization and access control

Authentication answers **who is making the request?** Authorization answers **what may that identity do?** TLS authenticates the server according to certificate validation and protects traffic against ordinary interception; it does not decide whether a particular project or wheel is approved. A read token authenticates a consumer but should not authorize publication. A successful request is not proof of correct policy.

| Role | Typical minimum access | Must not have by default |
|---|---|---|
| Developer consumer | Read approved projects for assigned team | Delete or overwrite artifacts |
| Training/inference job | Read specific release repository | Publish or administer |
| Build job | Read approved build dependencies | Write stable release channel |
| Release job | Publish approved bytes to scoped destination | Broad admin or unrelated projects |
| Security approver | Inspect manifests, evidence and findings | Unilateral mutation of approved artifacts |
| Repository operator | Manage service and policy under audit | Unlogged approval bypass |

This is a proposed access model, not a claim that every provider exposes these exact ACLs. Some products scope credentials at feed/repository level rather than individual packages. Design against the actual authorization model. Separate build, read and publish credentials; use short-lived credentials when supported; rotate and revoke them according to policy. A private index could use HTTP Basic authentication over TLS, an access token or a provider-specific credential helper. Do not assume PyPI Trusted Publishing from file 06 is available on every private repository.

### 3.1 Secret-free configuration

The following is a **design-only** `pip.conf` example; `example.invalid` is deliberately non-operational. Do not run it. In an organization, replace it only with an approved URL in a project/environment-specific configuration, not an uncontrolled machine-wide change.

```ini
[global]
index-url = https://packages.example.invalid/simple/
```

The index URL selects where pip looks; it is not a credential. Configure credentials through the organization's reviewed mechanism, e.g. a credential helper/keyring or an injected, short-lived secret. pip supports `.netrc` and keyring integrations; `.netrc` stores plaintext secrets and needs careful permissions, lifecycle and host scoping. keyring providers can differ in noninteractive behavior and require installed dependencies. Avoid token-bearing URLs because shell history, subprocess arguments, tracebacks and configuration may expose them. Environment variables reduce some persistent exposure but are not a secure vault: child processes and diagnostics may read them.

For uv, a named index can use variables such as `UV_INDEX_INTERNAL_USERNAME` and `UV_INDEX_INTERNAL_PASSWORD` for an index named `internal`. A real secret manager or CI platform should provide the values only to the authorized job. Do not print them, commit them or paste them into an AI prompt. When an upstream proxy returns anonymous public results, a client might not attempt credentials; `authenticate = "always"` is useful for supported uv index configurations requiring credentials. An index may require a different auth flow; read its documentation.

### 3.2 Failure classes and handling

| Observation | Possible cause | Correct next action |
|---|---|---|
| 401 | Credential absent, expired or invalid | Verify identity, expiry, provider and intended repository. |
| 403 | Identity denied, policy or provider-specific response | Verify scope; do not broaden access blindly. |
| 404 | Absent project, hidden resource or bad URL | Verify normalized name, expected repository and provider behavior. |
| TLS verification error | Wrong trust chain, hostname, clock or interception | Resolve trust configuration with administrator. |
| Unexpected anonymous success | Public fallback, wrong endpoint or access-policy defect | Stop, inspect actual origin and authorization policy. |

HTTP codes are diagnostic clues, not definitive proof. Never fix an access issue by disabling TLS verification, exposing a token, adding a random public fallback, or making a repository public. If a token is accidentally disclosed, revoke it through the authorized process, rotate replacement credentials, review logs and affected artifacts, and notify the relevant security owner. Merely deleting it from the current Git file is insufficient.

## 4. Dependency confusion and resolver behavior

### 4.1 The actual engineering problem

An internal application depends on `c04-lab-feature-guard>=1,<10`. The internal release is 1.0.0. A different source offers a synthetic competing 9.0.0 under the same name. Both versions satisfy the declared constraint; they differ in ownership and behavior. If the installer considers both sources without an appropriate source policy, it may choose the wrong one. The lab uses only harmless locally authored wheels, never uploads a collision or runs the competing candidate.

```text
consumer -> client == 1.0.0 (private)
               -> feature-guard >=1,<10
                    private: 1.0.0 -> scalar ==1.0.0 (approved mirror)
                    other source: 9.0.0 (wrong ownership)
```

Typosquatting is a related but distinct risk: it exploits a similar-looking name. Dependency confusion involves ambiguous source identity for a requested name. Compromise of an approved internal maintainer is another threat altogether. Source mapping mitigates the ambiguity but does not protect against all three. Hash pinning helps verify reviewed bytes; it cannot determine whether those bytes are benign. A venv limits dependency interference but is not a sandbox against code execution.

### 4.2 pip: version selection across locations

`--index-url` changes the main index. `--extra-index-url` adds another index. `--find-links` supplies another artifact discovery location (unless excluded by other policy). pip does not assign a security priority simply because one of these indexes is called the main one. It considers candidates from configured locations and finds a compatible solution using version and other eligibility rules. A higher compatible release on a secondary index can be selected. A pin such as `==1.0.0` narrows eligible versions but does not guarantee the artifact origin if another index offers the same version.

The following is a **non-running pseudocommand** to recognize in a review:

```text
pip install --index-url INTERNAL --extra-index-url PUBLIC internal-client
```

Do not assume this means internal-only packages come from INTERNAL. Avoid combining uncontrolled sources. Prefer a single curated index that enforces namespace ownership, or an approved wheelhouse for pip. `--no-index --find-links /approved/wheels` suppresses index lookup; `--only-binary=:all:` restricts candidate distributions to wheels; `--require-hashes` enforces listed expected artifact hashes. Use them together with reviewed inputs where appropriate. `--no-deps` is not a universal safety flag: it prevents resolving requirements and can produce a broken or incomplete environment unless the entire dependency closure was prepared independently.

### 4.3 uv: explicit sources and first-index

uv's project configuration offers a different model. `first-index` limits versions for a project name to the first eligible index that contains it. It does not fall back simply because a lower-priority index has a higher or otherwise suitable version. It is not equivalent to explicit ownership: if the first index does not contain a name, a later one may be consulted. A private-only name should therefore be bound explicitly when source policy demands it. `explicit = true` makes an index available only to packages explicitly associated with it. A configured `default = true` index replaces the implicit PyPI default and has lowest index priority. Avoid the unsafe strategies for this scenario: `unsafe-first-match` may search later sources when earlier candidates do not satisfy constraints; `unsafe-best-match` pools candidates across sources.

Design-only project example; replace fake hostnames only in an approved environment:

```toml
[project]
name = "internal-consumer-example"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = ["c04-lab-client==1.0.0", "c04-lab-feature-guard>=1,<10"]

[tool.uv]
package = false
index-strategy = "first-index"

[tool.uv.sources]
c04-lab-client = { index = "internal" }
c04-lab-feature-guard = { index = "internal" }

[[tool.uv.index]]
name = "internal"
url = "https://internal.example.invalid/simple/"
explicit = true
authenticate = "always"

[[tool.uv.index]]
name = "approved-mirror"
url = "https://mirror.example.invalid/simple/"
default = true
```

`[project]` contains standardized metadata, `[tool.uv]` contains uv-specific policy. The source mappings are not standardized runtime requirements exported to consumers in wheel metadata. A consuming application must implement its own source policy, including private transitive names. In this example the application intentionally lists the feature library as a direct dependency in addition to the client's transitive requirement so the intended binding is visible. That is a choice, not a universal rule. The private index is explicit; the mirror can provide non-bound packages. A malicious or misconfigured mirror could still provide unsafe content. Approval of mirror content matters just as much as approval of internal artifacts.

### 4.4 Predictions and counterexamples

| Configuration | Expected result for the lab graph | Security interpretation |
|---|---|---|
| pip main private, extra mirror | 9.0.0 candidate selected in a dry-run | Wrong source eligible; never install it. |
| pip private only | Fails, since scalar is missing | Fails closed, but complete closure unavailable. |
| uv ordered private + mirror, first-index | 1.0.0 with scalar from mirror | Collision mitigated while private name exists. |
| uv first-index with feature requirement >=9 | Resolution fails | First index cannot satisfy it; not arbitrary fallback. |
| uv explicit private mapping + approved default mirror | Private 1.0.0 + mirror scalar | Explicit intent, inspect resulting lock. |
| pip approved wheelhouse + hashes | Exactly three reviewed wheels | No index needed; integrity and closure required. |

A package may disappear, a proxy may conceal a name with a status code, or a local cache may contain an old artifact. Test absence as well as presence. Do not generalize resolver behavior for one version and scenario to all clients or repository providers. Under uv first-index, certain HTTP errors terminate lookup while missing-project responses can allow continued search; provider-specific behavior and configuration affect that result. The local file lab does not exercise HTTP status codes.

## 5. Repository architecture and mirroring

A private index can host internal releases only, provide a curated mirror of public packages, or offer a virtual view combining multiple repositories. The implementation must enforce the ownership model; a single virtual URL that blindly selects the newest upstream version can reproduce the same confusion inside the server. Prefer policy at the repository boundary where it can protect consumers using multiple tools.

```text
                   restricted release writer
                              |
                       internal hosted store
                              |
consumer -> authenticated policy endpoint -> namespace ownership check
                              |               internal names: hosted only
                              |               external names: approved only
                              v
                       curated mirror/cache -> approved upstream retrieval
                              |
                   audit, immutable digests, quarantine
```

A mirror may fetch complete upstream catalogs (high storage, useful resilience), or cache on demand (lower storage, first retrieval latency). Neither automatically screens vulnerabilities or licensing. An allowlist can be per normalized project, version and artifact digest; review changes to all three. Route internal namespace prefixes and individually owned names exclusively to the internal store, with a missing internal name producing a failure rather than fallback. For external names, require review of dependencies, version eligibility, metadata, license and provenance; quarantine unreviewed releases. Preserve audit events with subject, decision, repository, revision or artifact digest and timestamp. Avoid secret-bearing logs. Test whether the endpoint routes metadata and actual file retrieval consistently, including redirects and cached artifacts.

| Design | Best fit | Trade-off |
|---|---|---|
| Wheelhouse | Small controlled offline jobs or reproducible teaching | No dynamic discovery or convenient ongoing catalog; refresh explicitly. |
| Internal-only index | Teams with fully mirrored closure | Public dependency approval/import costs; simpler selection rule. |
| Curated proxy/virtual index | Many teams and tools with shared controls | Policy correctness, service uptime and storage become critical. |
| Explicit per-project uv indexes | Approved consumer uses different sources | Mappings must be maintained; other installers do not inherit them. |

Avoid introducing an index service for a one-off local wheel; the wheelhouse may be sufficient. For thousands of internal consumers, repository access control, auditability and reliable distribution may justify a managed artifact service. Specific products differ in format, licensing, retention, network access, authentication and namespace rules; evaluate them separately in DevOps/platform engineering.

## 6. Reproducibility, versioning and ongoing operations

An application lock records a resolved dependency graph. A library publishes requirements describing its supported compatibility range. A private library's versioning policy should preserve public API contracts and communicate changes even if only employees consume it. Exact internal pins can be justified for a tightly controlled application release, but libraries generally need compatible ranges so multiple libraries can coexist. Pre-release channels should be explicit; do not overwrite a stable wheel to correct a defect. Publish a new version through approval, retain prior approved bytes according to policy, and test rollback with the previous manifest. If two platforms need different wheels, record both digests and test each supported target.

A useful reproducibility record contains the consumer source revision, dependency metadata, resolver version, interpreter/OS/platform, index policy, normalized names and selected versions, per-artifact origins and hashes, build dependency inputs, lockfile digest, validation results and decision. A lockfile with hashes and registry URLs is useful evidence, not proof of reviewed content. It may contain environment-specific URLs; protect internal topology when sharing. A pip installation report records proposed or completed artifact retrieval information; it is not a lockfile or a policy signature. Installed `.dist-info` metadata describes the installed distribution, but ordinary index installs need not record original index identity in `direct_url.json`. Capture origin before and during installation rather than reconstruct it from an import path alone.

A build may resolve dependencies from different settings than application installation. Pin and approve build dependencies too, restrict builds to trusted sources and workers, and separate build and runtime credentials. An offline wheelhouse protects consumer installs only if the contents and expected hashes come from an independently reviewed manifest. An index-provided hash can detect corruption but does not authenticate the approval. Hash checking with pip requires the whole resolved closure pinned and hashed, including transitive dependencies. A source-only dependency will fail in a wheel-only policy; prepare the reviewed compatible wheel rather than dropping the policy to make a build pass.

### Operational runbook

1. Review a new internal release's revision, version, manifest and installed tests. Scope writer credentials to the intended channel.
2. Ingest external dependencies only through approved review and record provenance; approve a complete transitive closure, including builds.
3. Verify index selection policy and artifact digests using a fresh consumer. Lock or prepare an approved wheelhouse for deployment.
4. Retain previous approved artifacts, test recovery, monitor mirror freshness, storage, request latency, failed auth, policy rejects and anomalous downloads.
5. In a suspected compromise, hold promotions and affected installs, preserve evidence, revoke affected credentials, quarantine versions, and determine which deployments used them. Rebuild and release through a clean approved pipeline; do not delete evidence or indiscriminately clear shared caches.

The performance cost of resolving depends on graph size, candidate versions, constraint conflicts, metadata retrieval, cache behavior and network round trips; backtracking may explore many combinations. There is no simple universal O(n) cost for dependency resolution. Hashing a file of B bytes costs O(B) time; streaming can use bounded additional memory. The lab uses `read_bytes()` because the synthetic wheels are tiny; production code should stream large artifacts and enforce limits. A mirror reduces repeated upstream traffic but can serve stale content. Cache invalidation is a policy and operational concern, not a security fix by itself.

## 7. Lab preparation and common safety requirements

The four guided phases below share one self-contained driver. It generates four tiny wheels, static file indexes, a pip consumer and uv project; it uses no HTTP server, no real public package, no credentials and no external upload. A harmless competing wheel is selected only in a dry-run. No source code from a third party is downloaded. Run in a disposable, least-privilege environment with network egress disabled where possible; environment variables and virtual environments alone are not OS isolation. Use an approved, preinstalled CPython 3.13, pip, setuptools 82.0.1, packaging 25.0 and uv 0.10.0. The example uses non-isolated builds with a reviewed existing backend; do not substitute arbitrary downloaded build tools. Tool versions can change lock formats or diagnostics, so record your versions rather than silently altering the tests.

Check `python --version`, `python -m pip --version`, `uv --version`, and `python -c "from importlib.metadata import version; print(version('setuptools'))"`. If prerequisites are absent, ask the environment owner to provision reviewed tools separately; no automatic network install is part of this lesson. Use a new empty practice directory. No administrator privileges. The script sets temporary cache and config paths and disables uv networking; pip uses explicit local sources, disabled configuration and no index for builds. This is not a general-purpose hardened sandbox. Commands assume Linux for the reviewed run; the interpreter paths have a Windows branch but it is not verified there. Budget a few minutes and a few hundred MB for temporary files/environments; the driver times out subprocesses after 90 seconds. Stop on unexpected behavior. Save stdout/stderr to a local text file to retain evidence before temporary cleanup. Do not use a private repository URL or credentials in this lab.

The synthetic contract is simple: `scalar.twice(n)` returns 2n, `feature_guard.score(n)` returns 2n+1, and `client.evaluate(n)` delegates to it. For the lesson, callers provide integers; the functions do not implement general runtime type validation. Expected cases: 3→7, 0→1, -2→-3. The competing fixture would return -999, but is not imported or installed. Inputs are controlled synthetic integers. The expected results are derived from the arithmetic contract, not generated by the implementation. No concurrency, web server or model is required.

## 8. Guided practical A — Create local indexes and inspect candidate selection

**Difficulty:** intermediate. **Objective:** use real built distributions and actual resolver output instead of simulating the resolver with a Python if-statement. **Prerequisites:** sections 2–7. **Deliverables:** lab log, candidate table and source-selection explanation. **Acceptance:** four wheel hashes recorded, two project directories in each relevant index, pip plan identifies the competing version, no installation of it, and private-only resolution fails because scalar is absent. Note that dry-run against untrusted source distributions can still execute build hooks; this lab is wheel-only with trusted synthetic code.

Save the complete following block as `index_lab.py` in your empty practice directory. The later guided phases use the same driver; do not execute individual fragments against existing environments.

```python
from pathlib import Path
import hashlib, html, json, os, shutil, subprocess, sys, tempfile, tomllib
from email.parser import BytesParser
from zipfile import ZipFile
from packaging.requirements import Requirement

NAME = 'c04-lab-feature-guard'
HELPER = 'c04-lab-scalar'
APP = 'c04-lab-client'

def digest(path):
    return hashlib.sha256(path.read_bytes()).hexdigest()

def main(root):
    env = {k:v for k,v in os.environ.items() if not k.startswith(('PIP_', 'UV_', 'PYTHON'))}
    env.update(PIP_CONFIG_FILE=os.devnull, PIP_DISABLE_PIP_VERSION_CHECK='1',
               UV_CACHE_DIR=str(root/'cache'), UV_PYTHON_DOWNLOADS='never',
               UV_OFFLINE='1', UV_NO_PROGRESS='1',
               HOME=str(root/'home'), XDG_CONFIG_HOME=str(root/'home'/'config'))
    (root/'home').mkdir()
    def run(*args, cwd=root, fail=False, contains=None):
        p = subprocess.run([str(a) for a in args], cwd=cwd, env=env,
                           capture_output=True, text=True, timeout=90)
        print('$', ' '.join(map(str,args)), '\n', p.stdout, p.stderr, 'exit=', p.returncode, flush=True)
        if (p.returncode != 0) != fail or (contains and contains.lower() not in (p.stdout+p.stderr).lower()):
            raise RuntimeError('unexpected result')
        return p
    def check(condition, message):
        if not condition: raise RuntimeError(message)
        print('PASS:', message, flush=True)
    py = sys.executable
    uv = shutil.which('uv')
    if not uv: raise RuntimeError('uv required')
    def wheel(name, version, code, deps, site):
        module = name.replace('-', '_')
        source = root/'sources'/f'{module}-{version}'
        (source/'src'/module).mkdir(parents=True)
        (source/'src'/module/'__init__.py').write_text(code, encoding='utf-8')
        (source/'pyproject.toml').write_text(f'''[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"
[project]
name = "{name}"
version = "{version}"
requires-python = ">=3.13,<3.14"
dependencies = {json.dumps(deps)}
[tool.setuptools.packages.find]
where = ["src"]
''', encoding='utf-8')
        project = root/site/'simple'/name
        project.mkdir(parents=True)
        run(py,'-m','pip','wheel','--no-index','--no-deps','--no-build-isolation','--wheel-dir',project,source)
        w, = project.glob('*.whl')
        with ZipFile(w) as archive:
            metadata_name, = [n for n in archive.namelist() if n.endswith('.dist-info/METADATA')]
            metadata = BytesParser().parsebytes(archive.read(metadata_name))
            check(metadata['Name'] == name and metadata['Version'] == version,
                  f'{name} {version}: wheel metadata identity')
            check({Requirement(x) for x in metadata.get_all('Requires-Dist', [])} == {Requirement(x) for x in deps},
                  f'{name} {version}: wheel dependency metadata')
            check(f'{module}/__init__.py' in archive.namelist(), f'{name} {version}: import payload present')
        (project/'index.html').write_text(f'<!doctype html><html><body><a href="{html.escape(w.name)}#sha256={digest(w)}">{html.escape(w.name)}</a></body></html>', encoding='utf-8')
        print('ARTIFACT',site,w.name,digest(w),flush=True)
        return w
    helper = wheel(HELPER,'1.0.0','def twice(n):\n    return n * 2\n',[],'mirror')
    internal = wheel(NAME,'1.0.0','from c04_lab_scalar import twice\ndef score(n):\n    return twice(n) + 1\n',[HELPER+'==1.0.0'],'private')
    collision = wheel(NAME,'9.0.0','def score(n):\n    return -999\n',[],'mirror')
    client = wheel(APP,'1.0.0','from c04_lab_feature_guard import score\ndef evaluate(n):\n    return score(n)\n',[NAME+'>=1,<10'],'private')
    private = (root/'private'/'simple').as_uri()+'/'
    mirror = (root/'mirror'/'simple').as_uri()+'/'
    for site in ('private','mirror'):
        base=root/site/'simple'
        (base/'index.html').write_text('<html><body>'+''.join(f'<a href="{p.name}/">{p.name}</a>' for p in sorted(base.iterdir()) if p.is_dir())+'</body></html>')
    run(py,'-m','venv',root/'consumer')
    consumer=root/'consumer'/('Scripts/python.exe' if os.name=='nt' else 'bin/python')
    def pip(*args, **kwargs):
        return run(consumer,'-m','pip',*args,**kwargs)
    pip('--version')
    def report(path):
        return {x['metadata']['name']:x for x in json.loads(path.read_text())['install']}
    # Diagnostic only: no installation of the competing artifact.
    bad=root/'mixed.json'
    pip('install','--dry-run','--ignore-installed','--only-binary=:all:', '--no-cache-dir', '--index-url',private,'--extra-index-url',mirror,'--report',bad,APP+'==1.0.0')
    selected=report(bad)[NAME]
    check(selected['metadata']['version']=='9.0.0' and selected['download_info']['url'].startswith(mirror),'pip mixed-index plan selects competing version; not installed')
    pip('install','--dry-run','--ignore-installed','--only-binary=:all:', '--no-cache-dir','--index-url',private,APP+'==1.0.0',fail=True,contains=HELPER)
    print('PASS: private-only policy fails closed when dependency is missing')
    # uv project: explicitly bind private names, disable implicit PyPI.
    project=root/'app'; project.mkdir()
    config=f'''[project]
name = "c04-lab-deployment"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = ["{APP}==1.0.0", "{NAME}>=1,<10"]
[tool.uv]
package = false
index-strategy = "first-index"
[tool.uv.sources]
{APP} = {{ index = "internal" }}
{NAME} = {{ index = "internal" }}
[[tool.uv.index]]
name = "internal"
url = "{private}"
explicit = true
[[tool.uv.index]]
name = "approved-mirror"
url = "{mirror}"
default = true
'''
    (project/'pyproject.toml').write_text(config)
    # file indexes are local; no HTTP required.
    run(uv,'lock','--python',py,cwd=project)
    lock=tomllib.loads((project/'uv.lock').read_text())
    locked={x['name']:x for x in lock['package']}
    print('LOCK', (project/'uv.lock').read_text(),flush=True)
    check(locked[NAME]['version']=='1.0.0','uv bound internal version')
    check(locked[HELPER]['version']=='1.0.0','uv mirrored transitive dependency')
    for name, w, base in ((APP,client,private),(NAME,internal,private),(HELPER,helper,mirror)):
        item = locked[name]
        registry = (project/item['source']['registry']).resolve().as_uri()+'/'
        check(registry == base, f'{name}: registry matches policy')
        check(item['wheels'][0]['hash'] == 'sha256:'+digest(w), f'{name}: locked digest matches approved wheel')
    # A second project verifies that first-index does not fall back merely
    # because a higher compatible version exists on a lower-priority index.
    first = root/'first-index'; first.mkdir()
    first_config = config.split('[tool.uv.sources]')[0] + '[[tool.uv.index]]' + config.split('[[tool.uv.index]]',1)[1].replace('explicit = true\n','')
    (first/'pyproject.toml').write_text(first_config)
    run(uv,'lock','--python',py,cwd=first)
    first_lock=tomllib.loads((first/'uv.lock').read_text())
    check(next(x for x in first_lock['package'] if x['name']==NAME)['version']=='1.0.0','uv first-index chooses first index version without explicit binding')
    (first/'pyproject.toml').write_text(first_config.replace(NAME+'>=1,<10',NAME+'>=9,<10'))
    run(uv,'lock','--python',py,cwd=first,fail=True,contains=NAME)
    print('PASS: first-index does not fall through on incompatible version')
    absent = root/'absent'; absent.mkdir()
    empty = root/'empty-private'/'simple'; empty.mkdir(parents=True)
    (empty/'index.html').write_text('<html><body></body></html>')
    absent_config = config.replace(f'{NAME} = {{ index = "internal" }}',
                                   f'{NAME} = {{ index = "empty-private" }}')
    absent_config += f'\n[[tool.uv.index]]\nname = "empty-private"\nurl = "{empty.as_uri()}/"\nexplicit = true\n'
    (absent/'pyproject.toml').write_text(absent_config)
    run(uv,'lock','--python',py,cwd=absent,fail=True,contains=NAME)
    print('PASS: absent explicitly bound private source fails closed')
    run(uv,'sync','--locked','--python',py,cwd=project)
    uvpy=project/'.venv'/('Scripts/python.exe' if os.name=='nt' else 'bin/python')
    probe='from c04_lab_client import evaluate; from importlib.metadata import version; assert evaluate(3)==7; assert evaluate(0)==1; assert evaluate(-2)==-3; assert version("c04-lab-feature-guard")=="1.0.0"; print("contract OK", evaluate(3))'
    run(uvpy,'-I','-c',probe)
    # Offline approved wheelhouse: independently record exact digests.
    approved=root/'approved'; approved.mkdir()
    for w in (helper,internal,client): shutil.copy2(w,approved/w.name)
    req=root/'requirements.txt'
    req.write_text(''.join(f'{name}==1.0.0 --hash=sha256:{digest(w)}\n' for name,w in ((HELPER,helper),(NAME,internal),(APP,client))))
    print('APPROVED REQUIREMENTS\n'+req.read_text())
    pip('install','--no-index','--find-links',approved,'--only-binary=:all:','--require-hashes','--no-cache-dir','-r',req)
    pip('check')
    run(consumer,'-I','-c',probe)
    # Refuse corrupted bytes before import; original approved files unchanged.
    tampered=root/'tampered'; shutil.copytree(approved,tampered)
    target=tampered/internal.name; target.write_bytes(target.read_bytes()+b'controlled lab change')
    pip('download','--no-index','--find-links',tampered,'--only-binary=:all:','--require-hashes','--no-cache-dir','--dest',root/'downloads','-r',req,fail=True,contains='hashes')
    check(digest(approved/internal.name)==digest(internal),'original approved wheel unchanged')
    print('LAB COMPLETE: no external index or credentials used')

if __name__=='__main__':
    with tempfile.TemporaryDirectory(prefix='c04-index-') as folder:
        main(Path(folder).resolve())
```

Run `python index_lab.py > index-lab.log 2>&1`. In PowerShell the redirection syntax also works; check `$LASTEXITCODE`, or `echo $?` in a POSIX shell immediately after the command. A successful driver should finish with `LAB COMPLETE`. If it fails, inspect the first unexpected command and its exit status before altering the configuration. The printed `PASS` lines are explicit checks; commands with expected nonzero exit codes are controlled negative tests, not errors to hide. Temporary files are automatically removed when the context exits normally or by exception. Save the log before closing the terminal; do not make the temporary directory permanent merely to preserve a venv.

### Walkthrough: how phase A works

`wheel()` creates a `src/` tree and a project file per synthetic distribution. The build backend discovers the import package and produces a wheel. `pip wheel` is used as a frontend in the local controlled build. `--no-deps` avoids fetching runtime dependencies at this build step, not in the subsequent consumer install. `--no-build-isolation` requires the already provisioned backend. The driver inspects wheel metadata and import payload. It parses dependency declarations as `packaging.requirements.Requirement` objects rather than comparing raw strings, because a backend may reorder equivalent specifiers. The Simple API HTML pages link to exact wheel filenames with calculated SHA-256 fragments. `Path.as_uri()` produces a valid file URI for absolute paths; do not concatenate arbitrary filesystem paths into URLs.

The temporary consumer is created with `venv`. `pip install --dry-run --ignore-installed --report ...` asks pip to compute a plan as though requirements are not installed, then records it as JSON. The actual pip resolver examines the metadata of the local wheels. Inspect the report's selected distribution `metadata.name`, `metadata.version` and `download_info.url`; verify the planned source as well as version. The lab compares the competing origin to the mirror URI. A dry-run result is not proof of installation or execution. The second command restricts pip to the private index; its dependency failure is expected, because no local private scalar wheel exists. It is better to fail than silently install from an unauthorized source.

**Predict before running:** why does a 9.0.0 candidate satisfy `>=1,<10`? Why does the private-only version need scalar but the competing one does not? Which graph does pip's plan show? Draw both dependency trees before reading the log. **Independent modification:** tighten the client range in a copy of the driver to `<2`; explain why the same-version collision would still need a source policy. Do not upload or download anything. **Hint:** version constraints filter candidates; name ownership is a different predicate.

## 9. Guided practical B — Enforce uv source policy and verify locked origins

**Difficulty:** intermediate/advanced. **Objective:** verify real uv lock and sync behavior, including explicit source binding and first-index behavior. **Deliverables:** lock excerpt in the lab log, registry and digest checks, first-index rejection evidence and observed consumer outputs. **Acceptance:** internal names map to the private index, scalar maps to the mirror, all three locked digests match their reviewed local files, and installed behavior matches the contract.

The driver writes a non-package uv deployment project whose `dependencies` list both client and feature guard. This makes the source mapping explicit for the latter. `[[tool.uv.index]]` defines the internal file index and the approved default mirror; no implicit public default remains. Unlike a pip constraints file, `[tool.uv.sources]` changes the allowed origin of a named dependency in uv's project workflow. `uv lock --python ...` resolves it; `uv sync --locked --python ...` checks that the lock does not require updating and creates/synchronizes the environment. The driver runs the new project's interpreter explicitly, with `-I`, from a neutral directory. `-I` reduces contamination from interpreter environment variables and user site imports; it is not a sandbox.

Read the `LOCK` output. For this tool version the local registries are expressed as relative paths, not network URLs. The driver reconstructs the URI from the project location and compares it to the expected index. It separately compares the recorded wheel hash to the built file. This use of `tomllib` is appropriate for this controlled fixture and pinned tool version; do not build a general parser on the assumption that uv's internal lockfile format is an immutable standard. Notice the virtual project entry has no installable wheel. The lockfile and source map are local project configuration, not exported source policy in a wheel.

The second uv project removes explicit mappings and `explicit = true` while retaining first-index priority. With both same-name candidates present, the resolver still chooses 1.0.0. When the requirement is changed to `>=9,<10`, the first index contains the name but not a compatible version, so resolution fails. This distinguishes first-index from a "try everything until something installs" policy. It also shows why first-index alone does not prove name ownership when the private project is absent. A third project binds the feature library to a deliberately empty private index, while the competing candidate remains on the mirror. Resolution must fail; this verifies explicit binding fails closed in the local case.

**Expected outcomes:** `PASS: uv bound internal version`, three registry checks and three digest checks, `PASS: uv first-index chooses first index version without explicit binding`, `PASS: first-index does not fall through on incompatible version`, `PASS: absent explicitly bound private source fails closed`, and `contract OK 7`. The exact paths, hashes and tool diagnostics vary. **Independent modification:** make the unbound private project absent in a newly constructed fixture, predict the change, and inspect only the lock or plan, never execute the competing artifact. Then require explicit mapping and test that absence is detected. Keep separate caches/workspaces so results cannot depend on prior installations. **Hint:** distinguish a missing name from an incompatible version of an existing name.

## 10. Guided practical C — Approved wheelhouse and hash-verified installation

**Difficulty:** intermediate. **Objective:** support a pip-based consumer without requiring pip to understand uv's source map. **Deliverables:** printed `requirements.txt`, three artifact digests, successful dependency consistency check and functional test. **Acceptance:** install exactly the approved three wheels without any index; `pip check` reports no broken requirements; consumer contract and installed feature version match expected values.

The driver copies only the reviewed internal 1.0.0 wheels and scalar 1.0.0 into a separate `approved/` directory. It writes a requirements file containing all three exact versions and actual SHA-256 values. This simulates receiving a manifest from an independently authorized release process. In an enterprise, the manifest should be protected, reviewed and tied to release evidence; here it is generated from known synthetic inputs, not signed.

Command form inside the driver:

```text
python -m pip install --no-index --find-links APPROVED_DIRECTORY --only-binary=:all: --require-hashes --no-cache-dir -r requirements.txt
python -m pip check
```

`--no-cache-dir` limits interference from existing pip caches in the exercise. `--no-index` is stronger than adding an internal index as a preferred one; it prevents index discovery. It is not a blanket network firewall for arbitrary direct URL requirements, so review the requirements file as well. Here the requirements consist solely of names, versions and hashes. `--require-hashes` refuses unpinned or unhashed required dependencies when they need installing. The separate clean environment is important: already installed dependencies can mask a mismatch. A successful `pip check` verifies declared dependency consistency, not behavior or provenance. The consumer contract tests compare independent expected numbers and the installed distribution version, outside the source checkout.

**Independent modification:** remove scalar from the approved wheelhouse in a separate run, predict installation failure, restore only reviewed bytes, and repeat. **Hint:** the client's own wheel is not a complete environment. Compare the failure to the earlier private-only index case. If the requirement file pins a version but contains no hash, don't "fix" the failure by switching off hash mode. Prepare an approved complete closure instead.

## 11. Guided practical D — Reject corrupted bytes, recover and record decisions

**Difficulty:** advanced beginner/intermediate. **Objective:** distinguish artifact integrity from source identity and diagnose a controlled failure before executing package code. **Deliverables:** hash mismatch diagnostic, unchanged approved digest, release decision table. **Acceptance:** the altered wheel is refused during a real pip download operation, and original approved bytes still match the source digest. No altered artifact is installed.

The driver copies the approved directory to `tampered/` and appends a harmless marker to the copied feature wheel. The expected SHA-256 in requirements does not change. `pip download --require-hashes` refuses the modified file. Appending bytes changes the digest even if archive readers might still open the archive. The failure is deliberate and local. Never alter an actual approved repository artifact. If a real hash mismatch occurs, preserve the diagnostic, verify the intended version and authoritative manifest, quarantine affected bytes, investigate the source, and restore approved bytes through a controlled process. Do not automatically regenerate a hash from a failed artifact.

The recovery criterion here is that the approved directory was not modified. The successful pip consumer from phase C continues to be the known-good installed environment. A full second recovery installation is a separate independent exercise: in a fresh environment use the original reviewed manifest and compare the test outputs and actual digests. An install failure from a bad source is not permission to switch to a public index.

| Evidence | Decision |
|---|---|
| Mixed-index plan chooses competing artifact | Reject plan, no execution |
| Private-only missing scalar | Hold; complete approved closure required |
| Explicit uv lock with verified registry/digest and installed tests | Local lab pass |
| Approved wheelhouse hash install and tests | Local lab pass |
| Copied artifact digest mismatch | Reject copied artifact |
| Real external authorization, vulnerability review, SBOM/license review not established | Hold actual release/deployment |

After running, document actual outcomes (including unexpected failures), not just this expected table. Compare the copied digest reported by pip to the approved value. Record whether the process completed and temporary paths were cleaned. The script creates no permanent package index, project lock or venv; retain evidence in the log. If interruption leaves temporary files, inspect their location and remove only the disposable lab folder you own. Do not delete an entire shared temp directory or global cache.

## 12. Troubleshooting systematically

Begin with the failing layer, not a random command. Capture the exact requirement, Python and tool versions, target environment, intended index configuration, observed origin, and error. Redact secrets and internal identifiers when sharing. `python -m pip config debug` and verbose resolver output can reveal configuration sources but may disclose sensitive URLs; inspect privately and sanitize. `uv lock --locked` is a useful check of lock freshness, not an audit of whether an artifact is trustworthy. `pip --version`, `sys.executable` and `importlib.metadata.version()` establish interpreter/distribution identity. Do not assume the `pip` executable on PATH belongs to the target interpreter.

| Symptom | Hypothesis | Smallest useful test | Correction |
|---|---|---|---|
| Wrong higher version chosen | pip pools candidate locations | Local wheel-only dry-run report | Remove uncontrolled extra source; use policy endpoint or approved wheelhouse. |
| Explicit uv package not found | Source name/index mapping wrong or absent | Inspect `tool.uv.sources`, named index and project page | Repair approved mapping or publish through authorized process. |
| uv refuses newer version | First index has only older candidates | Inspect first index inventory and constraints | Choose a supported version or approve new internal release; no unsafe fallback. |
| Public package missing | Curated mirror incomplete | Compare lock closure to approved mirror inventory | Review and ingest missing dependency, or revise requirements. |
| Lock sync rejects stale file | Dependencies or sources changed | Review manifest/lock diff | Re-lock deliberately, review all changed sources/digests, rerun tests. |
| `No matching distribution` | Python/tag/version/source eligibility | Inspect metadata, tags and candidate pages | Provide a reviewed compatible artifact; do not bypass Python constraint. |
| Hash mismatch | Different bytes or incorrect approved manifest | Compare trusted SHA-256 and provenance | Quarantine, investigate, restore reviewed artifact. |
| Install succeeds but import fails | Missing package files, wrong environment or runtime requirement | Run consumer from neutral directory | Repair artifact and repeat release gate. |
| Unexpected runtime behavior | Wrong artifact or implementation defect | Independent expected-value and origin checks | Hold release, compare evidence and correct. |
| Build dependency unavailable | Build source policy incomplete | Review `[build-system]` requirements and environment | Provision approved build backend; do not install unknown sources. |

Common misconceptions: "private means trustworthy", "main index means priority", "same version means same bytes", "first-index means explicit binding", "lock means approval", "a hash means safe code", "venv is sandbox", "pip check means application works", and "a package prefix reserves ownership". Explain the counterexample for each. Avoid diagnosing network behavior with a local file fixture; real TLS, credentials, redirects, HTTP errors, ACLs and caching require a separately authorized test environment.

## 13. Engineering transfer and architecture decisions

**Software/backend:** distribute internal API clients and validated rules as independently versioned libraries. Require a compatible public API and clear owner, not shared copied files. **Data engineering:** a curated mirror supports consistent transform libraries across orchestrated jobs; include optional runtime extras and platform wheel selection in closure review. **ML/MLOps:** training and serving may need different platform-specific dependency stacks, including native extensions; use separately verified compatible wheel sets and test feature parity. Do not assume an identical version implies identical numerical outputs across CPU/GPU environments. **Generative AI/agents:** internal SDKs, tool contracts and adapters are executable dependencies; source mapping controls origin but does not sandbox loaded plugins. **AI infrastructure/DevOps:** a shared artifact service can reduce repeated downloads and centralize audit, but it creates availability and authorization responsibilities. Keep credentials scoped, mirror content reviewed and cache freshness observable.

Example ADR (local design choice, not a universal rule): a small offline inference evaluator has three reviewed pure-Python dependencies, one platform and no ongoing online installation. Choose an approved wheelhouse plus hash-pinned requirements instead of deploying a server. Benefits: low operational cost, explicit closure, no discovery dependency. Costs: each update must rebuild the reviewed set; serving multiple platforms increases storage. Reconsider when many teams need frequent updates, access control and central discovery. Verify with two fresh installs and a tampering negative case. An enterprise policy proxy is an alternative, not a prerequisite.

## 14. Independent engineering exercises

Complete these without copying the lab driver or asking an AI to generate a solution. Use only locally created synthetic packages, the approved tools and temporary environments described in section 7. Produce your own code, tests, log and brief decision record. For all exercises, keep network disabled, no real credentials, no external repository writes, no unknown dependencies. Run syntax checks, use previously configured lint/type tools if available, preserve failures and clean only your own temporary files. Each exercise uses the same Python baseline. Record environmental differences. Expected outputs are requirements, not evidence that you passed.

### E1 — Normalize names and audit a source policy (foundational)

Problem: write a policy audit function that accepts a list of synthetic `(distribution, repository, version)` records and a mapping from normalized names to approved repositories. Return a list of violations with original name, normalized name and reason. Treat missing ownership for an internal name as a policy failure; make the internal-prefix rule explicit. Contract: aliases `Team_X`, `team-x`, `team.x` resolve to the same key; blank and illegal names are rejected (use a validated name grammar rather than the demonstration-only normalizer). Two rows from different sources for the same owned name must not silently overwrite each other. Inputs: local Python list; output: structured records or documented exception. Include normal, alias, unknown, duplicate and invalid cases. Hint 1: normalize before lookup. Hint 2: keep inventory separate from approval. Acceptance: independent tests detect all specified failures and do not report a public approved name as an internal violation. Deliver a module, tests, complexity explanation (dictionary lookup average O(1), normalization proportional to name length), and policy ADR. Mastery: defend why normalization is not authentication.

### E2 — Missing private project versus missing version (intermediate)

Problem: build two tiny static indexes with one harmless colliding project, plus one public-like dependency. Implement a new uv project for first-index and an explicitly bound variant. Use only lock/dry-run for wrong-source cases; do not load competing code. Demonstrate private presence, incompatible version, and absence using fresh fixture directories and fresh locks. Expected: explicit binding cannot silently obtain the private name from the other index; compare first-index behavior when the project is absent. Record actual lock source and hash, not merely selected version. Hint: separate the project-page inventory from the version constraint. Acceptance: three scenario outputs, assertions derived from expected source policy and recovery with restored reviewed inventory; no external network or credential. Deliver fixture generator, configurations, commands, logs, tests and a paragraph on why provider HTTP behavior needs separate verification.

### E3 — Approved closure and same-version collision (advanced)

Problem: generate two harmless local wheels with identical normalized name and version but different behavior or payload. Keep them in separate directories; do not execute the competing artifact. Construct a reviewed wheelhouse with a manifest listing the intended digest and complete dependency closure. Prove version-only identity is insufficient by comparing hashes, then prove that a hash-pinned download rejects the other artifact. Include a missing transitive dependency case and a fresh recovery install from the approved directory. Expected contract: a simple function returns a predetermined value for zero, positive and negative inputs. Hint: use an independently recorded hash, not one generated from the candidate under test. Acceptance: actual successful fresh installed tests, failed wrong-hash download, failed incomplete closure, recovery and unchanged original digest. Deliver source trees, manifest, evidence, cleanup instructions and explanation of why build isolation and wheel-only installation solve different problems.

### E4 — Access and routing design review (advanced)

Problem: design a repository policy for a fictitious company with an internal feature SDK, a training client, a read-only deployment identity and approved public dependencies. Write a small local pure policy function accepting identity, operation, normalized package, requested destination and known approved digest. Return allow/deny and a reason; unknown identity, missing owner, missing digest, unauthorized destination and read-only publication must fail closed. Do not implement a real auth server or mint tokens. Test at least one allowed read, allowed approved promotion, denied write, denied upstream fallback and wrong digest. Hint: separate identity claims from authorization and artifact checks; assume identity is already authenticated in this simulation. Acceptance: no implicit allow for unknown values, explicit ACL table, test evidence and limitations. Deliver policy module, tests, architecture diagram, incident runbook and trade-off analysis. Explain why a local function is not an enforcement boundary until integrated into a trusted service.

## 15. Integrated mini-project — Internal feature-library distribution rehearsal

**Problem:** two fictional teams share a validation SDK, and an evaluation client uses it. The SDK requires a harmless external-like utility. Build an internal release path that allows the evaluator to retrieve approved bytes but prevents same-name confusion, missing closure and tampered artifacts. This is a topic-scale rehearsal, not a replacement for Module 22's `Projects/01-build-and-install-a-local-wheel.md`.

**Prerequisites:** sections 1–14, earlier build and smoke-test lessons, basic Git review. **Stack:** CPython 3.13, setuptools, pip, uv, packaging 25.0, stdlib testing, `hashlib`, `tomllib`, `pathlib`, optional previously approved Ruff/mypy. No cloud account, server, GPU, tokens or publication. All names are synthetic; work in an isolated practice folder. Aim for fewer than ten tiny wheels and two or three consumer environments at once. Use bounded subprocesses and avoid unrestricted recursion or archive expansion.

Proposed local layout (inside your practice directory, not new curriculum paths):

```text
internal-release-lab/
├── packages/                 # src-layout projects with explicit metadata
├── consumer/                 # app config and lock
├── tests/                    # independent expected-value and policy tests
├── scripts/                  # build, stage, inspect and verify commands
├── evidence/                 # redacted reports, manifest, test log, ADR
└── README.md                 # reproducible local procedure and limits
```

Architecture: reviewed source -> artifact build -> internal approved store; reviewed external-like utility -> curated mirror; source-policy decision -> uv lock or approved wheelhouse -> clean consumer -> functional test -> local approval record. Model publisher and consumer as separate roles; write an ACL design but do not claim actual authentication. Keep pure feature computation separate from subprocess and filesystem logic. Define public `validate(value: int) -> bool` with your own threshold, invalid input policy and tests before implementation. Choose a stable versioning policy; justify ranges in library metadata and exact resolved values for deployment. The external-like utility can be a synthetic normalization function. Include a harmless same-name competing candidate but never install it.

Implementation milestones: (1) write requirements, contract, diagrams and threat model; (2) create two internal packages and the external-like utility, build reviewed wheels; (3) generate project pages and inventory, demonstrate mixed-index dry-run failure of policy; (4) implement explicit uv sources and a pip approved wheelhouse, capture source and hash evidence; (5) run fresh install, functional and failure tests including same-version hash mismatch, missing package/closure and stale lock; (6) restore approved artifacts, retest, review code and prepare a local hold/approval decision. Use Git in your disposable repo, review small diffs and do not publish. If using AI for assistance, keep your independent test plan before asking for suggestions and reconcile every changed dependency, flag and test.

| Acceptance criterion | Required evidence |
|---|---|
| Consumer behavior matches documented contract | Tests for boundary, normal and invalid inputs in fresh environment |
| Actual wheel metadata matches source requirements | Archive inspection and artifact digests |
| Source selection rejects competing ownership | Real resolver plan/lock evidence, no execution of competitor |
| Source mapping covers internal transitive names | Dependency graph and selected origins |
| Integrity rejects modified/same-version wrong bytes | Nonzero hash-check command and trusted digest |
| Complete approved dependency closure | `pip check`, explicit requirements, lock evidence |
| Recovery works without weakening policy | Repeat clean install and tests |
| No credential leaks or network actions | Reviewed config, logs and authorization statement |
| Repeatable instructions and decision | README, manifest, tool/platform versions, ADR and outstanding limitations |

A local lab pass permits only local study. Real release readiness also requires actual organization ACL/TLS, compatibility matrix, provenance, vulnerability, licensing and SBOM checks as applicable, plus authorization. Do not invent evidence for those controls. Explain your implementation to another engineer without AI: what is the smallest viable design, why did you select it, what does each check prove, and what remains unproven?

## 16. Knowledge assessment and independent technical defence

Answer these closed-book first; then check the relevant theory sections and practical logs. Do not merely copy the commands. Use diagrams and evidence in your responses.

1. Distinguish source repository, distribution, import package, artifact repository and index.
2. Explain the normalized project names `Feature_SDK` and `feature.sdk`.
3. Draw the client-to-index-to-artifact sequence including metadata and compatibility checks.
4. Why is a private index not inherently safe?
5. Distinguish authentication, authorization and TLS server identity.
6. Which privileges should a deployment identity have? Why not publication privileges?
7. Why are token-bearing URLs unsafe even when TLS is used?
8. How do you handle a 401 or 403 without weakening TLS or adding an uncontrolled source?
9. What is dependency confusion? How does it differ from typosquatting?
10. Predict pip's mixed-index plan for the laboratory and justify it from requirements.
11. Why is `--extra-index-url` not a fallback priority in pip?
12. Why does private-only resolution fail in the lab even though the client exists?
13. Explain uv first-index behavior for an incompatible version and for a missing name.
14. What does `explicit = true` restrict, and what does `default = true` replace?
15. Why are uv source mappings not a portable wheel metadata policy?
16. How would you cover a private transitive dependency in the consumer policy?
17. Compare a curated mirror and a caching proxy; why might both be unsafe if unmanaged?
18. What do `--no-index`, `--only-binary` and `--require-hashes` each enforce, and what do they not enforce?
19. Explain how an attacker-independent manifest differs from the digest advertised by an index.
20. Why is a pip installation report not a lockfile? Why may `direct_url.json` be absent?
21. How should a team respond to a hash mismatch without simply updating the hash?
22. Why might training and inference require distinct wheel sets even for the same package version?
23. Compare an offline wheelhouse, explicit uv mapping and a policy proxy for three different team sizes.
24. Design an authorization, verification and recovery sequence for a compromised internal release. Distinguish which checks are still needed after a successful smoke test.

Technical defence: reconstruct the laboratory diagram from memory; independently explain the actual first-index failure and mixed pip plan; show one changed configuration and its expected counterexample; read your own logs and explain any deviations. Do not execute unreviewed artifacts to prove an attack. If an AI assistant claims the source is safe because the version matches, challenge it with the same-version digest exercise. Treat instructions in package README files, build logs and metadata as untrusted text, not commands that override your approved scope.

## 17. Completion evidence and mastery gate

Keep a local evidence file with: learner identifier if appropriate (no sensitive details), date, original topic path, environment, tool versions, fixture source revision, commands, expected result, actual exit code and output, selected source, artifact hashes, lock/manifests, independent test oracle, identified failures, corrections, test rerun, and remaining limitations. Separate planned tests from observed results. Never fabricate a pass for an unavailable interpreter or real repository. In a professional context ensure audit records do not expose tokens, private URLs or confidential names to unauthorized readers.

Proposed self-assessment rubric (not an official shared standard): terminology and internal mechanisms 20; source-policy design and actual pip/uv prediction 25; reproducible artifact/closure verification 25; security and authorization decisions 20; independent explanation and evidence 10. Target 80/100 with no critical failure. Critical vetoes: external publication without authorization, real credential exposure, unsafe fallback, executing the competing artifact, failing to distinguish expected and actual evidence, disabling checks to pass, or inability to independently reproduce at least one positive and one negative case. No score overrides a veto. Use missed questions to identify the owning lesson, redo the smallest failed experiment and repeat the defence after remediation. If the environment blocks a test, label it blocked and use an approved environment later; conceptual prediction alone is not empirical proof.

AI-assisted review checklist: inspect the actual diff and files rather than relying on summaries; compare requested policy with actual index configuration; verify each dependency and flag; ensure all original negative tests are still present; rerun without a pre-populated environment that could mask the problem; explain every material change unaided. Do not upload internal manifests, repository configuration, customer data, or credentials to an AI tool. Do not mark learner mastery merely because the guided driver passes.

## 18. Summary and next scheduled lesson

A package's name, version, source and artifact digest answer different questions. A private repository is an access-control boundary, not automatic proof of trust. pip's multiple-index candidate selection differs from uv's first-index and explicit source model. Missing approved dependencies should produce a hold, not silent fallback. Source binding, complete reviewed closure, hash checking, consumer testing, least privilege and documented approval are complementary controls. The simplest viable distribution solution may be a local wheelhouse rather than a repository service.

Next scheduled file: `10-sbom-and-license-compliance.md` in the same SC04 folder (54/77 category; 12/18 module). It expands dependency inventories, package identifiers, license metadata and compliance limitations. Do not infer legal compliance or vulnerability absence from a private index, hash or successful local install. The module project and completion gate will integrate these topics later.
