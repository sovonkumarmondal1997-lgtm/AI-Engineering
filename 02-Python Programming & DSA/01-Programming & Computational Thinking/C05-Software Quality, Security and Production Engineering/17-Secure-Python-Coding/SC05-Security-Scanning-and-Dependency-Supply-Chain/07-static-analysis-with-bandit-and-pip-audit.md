# 07 — Static Analysis with Bandit and pip-audit

**Module:** 17-Secure-Python-Coding  
**Subcategory:** SC05-Security-Scanning-and-Dependency-Supply-Chain  
**Discipline:** 02-Python Programming & DSA → 01-Programming & Computational Thinking → C05-Software Quality, Security and Production Engineering  
**Lesson position:** 17.07; scheduled file 27/69, module file 11/18  
**Baseline:** CPython 3.13; local, authorized educational laboratory  
**Suggested study time:** 4–6 hours, excluding environment remediation and independent project work.

## 1. Purpose, readiness and learning outcomes

You have learned how to validate inputs, protect files and subprocesses, parameterize queries, handle secrets and constrain outbound HTTP requests. A real Python service may have thousands of lines of code and hundreds of direct and indirect dependencies. Reviewing every change manually is necessary but expensive. Automated security analysis gives the engineer a repeatable way to find selected problems early. It is not a replacement for understanding the code or testing its security requirements.

The objective of this lesson is to build an evidence-based security review habit: identify the scope, scan source and dependencies independently, interpret findings, remediate carefully, rerun checks and record residual risk. You will also learn how to distinguish a genuine clean result from a tool that failed, a file that was excluded, or a package that could not be audited.

### 1.1 Prerequisites and diagnostic

| Prerequisite | You should be able to do | If not, revisit |
|---|---|---|
| M08 packages and environments | Identify the active interpreter, direct/transitive dependencies, lock files and approved package sources | `08-Modules-Packages-Dependencies-and-Code-Quality/` |
| M09 testing | Specify expected behavior independently, run pytest, explain a failing regression | `09-Testing-and-Systematic-Debugging/` |
| M06/M07 | Raise explicit exceptions, distinguish bytes and text, close files | Exceptions and practical Python modules |
| M17.01 | Trace untrusted input to a sensitive operation | [Untrusted input](../SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/01-untrusted-input-and-injection-risks.md) |
| M17.08/.10 | Describe assets, boundaries, threats, evidence and resource budgets | Threat modelling and resource limits |
| M17.02–.11 relevant controls | Explain why safe APIs, authorization, secret handling and verification are distinct | Previous lessons in M17 |

Before starting, answer without AI: Why is a Python `assert` not sufficient to reject external data? What is a transitive dependency? If a test suite passes, can an authorization defect still exist? How would you prove that a scanner actually analyzed the intended source files? If you cannot answer, review those prerequisites. Do not confuse reading a lesson with demonstrating readiness.

### 1.2 What you will be able to do

1. Explain static application security testing (SAST) and software composition analysis (SCA) and why both matter.
2. Explain Bandit's AST and rule-based approach, rule IDs, severity, confidence and limitations.
3. Run Bandit on an owned Python source tree with explicit configuration and interpret text and JSON reports.
4. Explain how pip-audit associates Python distribution versions with public advisories, audit a chosen environment or a complete pinned inventory and interpret skips, aliases and fix versions.
5. Triage true/false positives, false negatives, incomplete scans and residual risks; apply tightly scoped, time-limited exceptions only when justified.
6. Correct a source defect without weakening tests; plan a safe dependency upgrade and verify it separately.
7. Construct a local review workflow that does not accept missing, stale or failed security evidence.
8. Independently explain and defend the limits of these tools in a Python, data or AI system.

### 1.3 Learning sequence and safety

Read sections 2–5, predict findings in the source example, implement the fixed code and tests, perform the scanner lab if the required tools and approved access are available, then implement the independent exercises in section 8. Capture evidence from actual runs, not expected outputs. Study the report fixtures even if installation or advisory access is blocked; mark the scanner tasks BLOCKED rather than substituting simulated results for real scans.

Use only your own disposable source, synthetic inputs and approved package inventories. Never execute a vulnerable example or install deliberately vulnerable dependencies. Do not scan live services, unknown repositories, arbitrary requirements files or private package inventories against public services without approval. Package resolution may run build-related code; an isolated virtual environment is dependency isolation, not a security sandbox. Run with an ordinary unprivileged account in a private directory. Do not expose credentials, raw source snippets or internal package names in shared reports. No real secret or vulnerability exploitation is needed.

## 2. Foundations — two complementary kinds of evidence

### 2.1 What is a vulnerability?

A defect is a deviation from an intended requirement. A vulnerability is a weakness that can enable a security property to be violated under relevant conditions. A finding is an observation from a tool or reviewer; it is not automatically a confirmed vulnerability. An advisory is a published record describing a known issue and affected products or versions. A control reduces risk; a residual risk is what remains after controls are applied. A threat is a potential cause of harm. Exploitability depends on the environment, inputs, reachability and attacker capabilities.

Imagine an expense-report service. A developer introduces an unsafe validation mechanism. That is a source problem. The service also imports a third-party parser that contains a published security defect. That is a dependency problem. Correcting the developer's own validation will not update the parser. Updating the parser will not correct the validation. The two problems require different evidence.

### 2.2 Comparing the analysis layers

| Dimension | Bandit (Python SAST) | pip-audit (Python SCA) |
|---|---|---|
| Primary question | Does the selected source contain suspicious patterns? | Are known advisories associated with the selected distribution versions? |
| Input | Python source and scanner settings | Installed environment or dependency specification/inventory |
| Mechanism | Parse code into an abstract syntax tree; apply plugins | Collect versions and compare with vulnerability-service records |
| Typical result | File, line, rule ID, severity, confidence, explanation | Package, version, advisory ID, possible fixed versions or skip |
| What it does not establish | Runtime reachability, complete data flow, correct business authorization | Absence of unknown flaws, malicious packages, reachability, complete supply-chain integrity |
| Example remediation | Replace unsafe API; fix boundary validation | Upgrade or replace an affected dependency, or mitigate and track |

SAST is analysis of software without running the target application. A SAST tool itself still executes software on the scanning machine. SCA examines components and their metadata; it may produce an inventory or match known vulnerabilities. Dependency resolution, build metadata and advisory queries introduce their own trust and network boundaries. Neither tool is a penetration test, secret manager, license review, infrastructure scanner, test suite or formal proof.

```text
               owned repository / reviewed dependency inventory
                      |                           |
                 Python files                name + version
                      |                           |
                 AST + rules                advisory matching
                      |                           |
                 Bandit findings              pip-audit report
                      +------------+--------------+
                                   |
                         human triage + tests
                                   |
                     fix / approved exception / block
                                   |
                      fresh evidence and release decision
```

An audit must be attributable to a specific revision, environment and time. A report from last week or from a different virtual environment may be useful historical evidence but does not establish today's state. A tool reporting zero findings has only answered its own question under its own scope.

### 2.3 Threat model for the scanning workflow

Assets: integrity of source, dependency provenance, release decisions, confidential metadata, tool configuration and evidence. Actors: developer, reviewer, package publisher, advisory service, CI runner; an untrusted contributor can influence source and manifests. Entry points: files, dependency specifications, scanner configuration, report artifacts, environment variables and network endpoints. Trust boundaries separate the reviewed workspace, scanning runtime, package indexes and advisory service.

| Risk | Control | Evidence / residual risk |
|---|---|---|
| R1 unsafe source pattern missed | Scan all intended source, test known pattern, review manual controls | Rule coverage is finite |
| R2 vulnerable dependency omitted | Audit complete resolved inventory for each target | Platform-dependent dependencies need separate inventory |
| R3 unknown package runs during resolution | Reviewed artifacts and complete pinned inventories; avoid resolving unknown inputs | Provenance must still be verified |
| R4 scanner fails or skips input | Check process status, coverage of scope, report errors/skips | Services can be temporarily unavailable |
| R5 suppression hides defects | Narrow exceptions, independent approval, expiry, recheck unsuppressed | Risk remains while exception active |
| R6 report leaks secret/source/internal names | Private artifacts, allowlisted summaries, authorized service | Scanner outputs themselves may be sensitive |
| R7 remediation breaks behavior | Isolated branch, regression tests, fresh scans, reviewed lock diff | Tests cannot cover every production condition |
| R8 stale or altered evidence accepted | Bind evidence to source, inventory, tool version, timestamp and trusted run | Hashes alone do not authenticate producer |

The developer owns the fix; the security reviewer approves exceptions; the release owner decides whether unresolved risks meet policy. These roles may be different people or distinct responsibilities in a small team.

## 3. Bandit — static Python security analysis

### 3.1 Source, tokens and AST

An abstract syntax tree (AST) represents source code as structured nodes. Python parses text into statements, expressions, function calls and their arguments. For example, `return len(items)` contains a Return node and a Call node whose function is a Name node. A tool can examine the structure without executing the call. This is more useful than searching for arbitrary strings because a comment containing an API name is not an actual function call. It is still not a complete semantic model: runtime imports, reflection, aliases, dynamic dispatch and cross-module flows may be difficult to resolve.

Bandit visits Python syntax and applies registered checks to relevant nodes, such as calls, imports and string literals. Some checks inspect arguments and surrounding context. A rule can flag a suspicious construct even if the code never runs. The result is a candidate for investigation, not a proof that a malicious input can reach that construct. Scanning a file does not mean importing or running the target file; do not import unknown scanner plugins or execute the target to inspect it.

### 3.2 Rule families and examples

| Rule | Typical concern | Engineering interpretation |
|---|---|---|
| B101 | `assert` in source | An assertion may disappear under optimized Python; enforce boundary contracts explicitly. Tests can legitimately use assertions. |
| B105/B106/B107 | Possible hard-coded password-like strings | Inspect whether the literal is a credential or harmless fixture. Never copy real findings into public chat. |
| B311 | Non-cryptographic pseudorandom generator | Fine for a simulation, wrong for bearer tokens; use a cryptographic source for secrets. |
| B324 | Weak hash usage | Choose primitives for purpose; a non-security checksum differs from password storage or integrity protection. |
| B301 | Pickle-related unsafe loading concern | Do not load untrusted serialized objects; inspect provenance and format. |
| B602 | Subprocess invocation with shell enabled | Investigate shell interpretation and input flow; prefer fixed arguments or Python APIs. |
| B608 | Suspected SQL string construction | Bind values and allowlist identifiers; separately check authorization. |
| B501 | Certificate verification disabled in recognized HTTP calls | Keep TLS verification enabled; it does not replace destination authorization. |

The documented ID families include B1xx (miscellaneous), B2xx (application/framework configuration), B3xx (restricted calls), B4xx (restricted imports), B5xx (cryptography and related security settings), B6xx (injection) and B7xx (cross-site scripting). These are organizational groupings, not an exhaustive taxonomy of vulnerabilities. Rule IDs identify checks, not CVE identifiers, and behavior varies by installed version. Rule-specific documentation and actual local behavior are the authority. B101 can flag legitimate internal invariants; this does not justify global suppression. B311 may flag legitimate deterministic numerical sampling. B324 does not tell you that a fast hash is a safe password storage mechanism. Bandit is not a comprehensive taint-analysis engine.

### 3.3 Severity versus confidence

Severity describes the rule's assessment of potential harm, and confidence represents the check's degree of certainty about its pattern. Both are normally categorized as LOW/MEDIUM/HIGH (or unspecified for certain results). These are tool labels, not calibrated probabilities. A high-confidence finding can be low severity; a low-confidence finding can warrant urgent review if it touches a high-value asset. Never multiply numeric conversions of these labels and call the result a calibrated risk score.

Example: a weak random generator in a synthetic simulation has no secret-generation responsibility; the same API in an authentication token generator is a serious design problem. Determine business impact and reachability from the contract, not solely from a scanner label. Severity is also not CVSS, an externally specified vulnerability scoring system.

A report normally points to the file, line or range, test ID, message, severity, confidence, and may include a CWE reference or documentation URL. A CWE identifies a class of weakness. A CVE identifies a publicly catalogued vulnerability; not all weaknesses have CVEs and not every advisory uses a CVE as its primary ID.

### 3.4 Commands and configuration

The following commands are for the private lab after the approved tools are installed. Run from the lab root, not your home folder. Record version and help before use. Use `python -m bandit` or the console command from the selected environment. The latter may be ambiguous if your PATH points to another environment.

```shell
python -m bandit --version
python -m bandit --help
python -m bandit -r src
python -m bandit -r src -f json -o evidence/bandit.json
python -m bandit -r src -t B101
python -m bandit -r src --severity-level medium --confidence-level medium
python -m bandit -r src --ignore-nosec
```

`-r` descends into directories; `-f json` chooses machine-readable output; `-o` selects its destination; `-t` runs only listed checks; `-s` skips specified checks. Thresholds filter reported issues; they do not fix excluded problems. A focused `-t B101` scan is useful during a targeted investigation but cannot replace a full-policy scan. `--ignore-nosec` reveals issues hidden by line comments. Do not enable `--exit-zero` in a blocking gate: it intentionally makes findings nonblocking. Read stderr, report errors and metrics in addition to process status.

A version-controlled configuration makes the selected scope reviewable. Example `bandit.yaml` for a source tree with no generated subtree:

```yaml
exclude_dirs: []
```

Run `python -m bandit -c bandit.yaml -r src -f json -o evidence/bandit.json`. Do not add broad exclusions casually. `.bandit` INI can supply options; explicit YAML or TOML files use `-c`. In TOML use `[tool.bandit]`, with appropriate optional TOML support for the chosen version. `exclude` in INI differs from `exclude_dirs` in YAML/TOML. Prefer explicit invocation and review both file and CLI settings. A baseline JSON report can restrict attention to newly detected findings; legacy findings are still risks and must remain tracked. Do not treat a baseline as blanket approval.

### 3.5 Interpreting output and failure

Imagine an illustrative (not executed) B101 report for `src/counts.py`, line 2, severity LOW and confidence HIGH. Inspect the actual source and contract. If the assertion guards an external report count, replace it with an explicit validation error. If it is a private invariant in test code, classify it differently. Check that the intended source paths are actually represented in the report; investigate parse errors, exclusions and skipped files. A scanner can fail before producing valid JSON. A file left over from yesterday is not evidence of a successful scan today.

Bandit normally returns a nonzero status when findings trigger its configured reporting policy. Other failures may also be nonzero. Zero with an empty result set does not necessarily mean every intended file was successfully processed. Inspect `errors`, per-file metrics and scope; a syntax error may lead to incomplete scanning. Do not build a gate based on console color or the last line of terminal output. Use the locally recorded version, return status, report, scope and diagnostics together.

## 4. pip-audit — known vulnerabilities in Python dependencies

### 4.1 Distribution names, dependency graphs and advisory matching

A distribution is an installable Python package artifact described by metadata. The distribution name may not match its import name (for example, `PyYAML` versus `yaml`). A direct dependency is declared by your application. A transitive dependency is required by a dependency. Extras, Python version, operating system and markers can change the resolved dependency graph. A version constraint such as `>=2` describes permitted candidates, not the exact version deployed. A lock or resolved inventory records actual selections for an environment.

```text
application
  +-- library A 2.4.0 (direct)
  |     +-- parser B 1.6.0 (transitive)
  +-- client C 3.0.1 (direct)
```

Suppose a fictional advisory affects B versions before 1.7.0. Your program never imports B directly, yet its installed graph includes B 1.6.0. Updating A could update B, but only if the new resolution actually selects a corrected version. Review the entire dependency diff. Never assume the newest version is compatible or has no other defects.

An advisory generally records an identifier, affected versions or ranges, descriptions, references and possibly fixed versions. Different feeds can represent the same underlying issue with aliases such as CVE and PYSEC/GHSA identifiers. Deduplicate only when reliable alias evidence identifies the same issue. A single package can have multiple distinct advisories; multiple packages can be affected by one underlying issue. Do not count every alias as a separate vulnerability. Python version comparison follows packaging rules; lexical string comparison is not a valid general implementation (for example, `1.10` is newer than `1.9`). Use established version-aware tooling rather than reimplementing version matching.

### 4.2 What happens during an audit?

pip-audit collects package names and exact versions from the selected source, queries the selected vulnerability service and produces results. By default it uses the PyPI vulnerability service, with OSV as another supported service. Requirements input may require dependency resolution, which can involve pip and build machinery. A resolver may fetch metadata and select transitive dependencies; the audit is not a safe sandbox for untrusted requirements. Audit a reviewed preinstalled environment or a complete reviewed pinned list to avoid unnecessary resolution. Even a no-resolution audit may contact the advisory service; it is not an offline mode.

A result contains package/version and known advisory IDs; fixed versions may be absent. A package that could not be audited should be identified as skipped with a reason. `--strict` requests failure for dependency collection problems; it is not a guarantee against all omissions. Verify actual report coverage and status independently. An advisory can be newly published, withdrawn, corrected or missing. A package can be malicious without a known advisory. Native shared libraries, container OS packages, model artifacts, JavaScript dependencies and infrastructure are outside the general Python distribution audit scope.

### 4.3 Audit commands and safe inventory selection

After installation in an approved environment:

```shell
python -m pip_audit --version
python -m pip_audit --help
python -m pip list --format=json
python -m pip_audit --local --strict -f json -o evidence/audit-environment.json
python -m pip_audit --strict --no-deps --disable-pip -r requirements-audit.txt -f json -o evidence/audit-inventory.json
```

The first audit targets the active environment's local packages; it may include developer tools and not match production. The second uses a reviewed list of exact versions including all transitive dependencies for a specific target. Do not run it until that file actually exists and has been reviewed. `--no-deps` prevents dependency resolution; `--disable-pip` prevents using pip for resolution and requires a suitable pinned or hashed input. If you supply only direct dependencies, neither option discovers missing transitive dependencies. In a reviewed complete hashed requirements workflow, `--require-hashes` is another supported mechanism; hashes support artifact integrity, not publisher trust. A production inventory needs separate evidence from the actual target and may differ by platform, Python version and enabled extras.

For this lesson, use an already approved synthetic lab environment with only reviewed dependencies, or a separately reviewed inventory supplied by a mentor. Do not use a vulnerable version intentionally or send a company's private inventory to public services. If an advisory endpoint is unavailable or no authorized input exists, record BLOCKED. No live service is necessary for the offline report contract exercise.

Use `--vulnerability-service osv` only if approved, noting that feeds and cache freshness can differ. `--dry-run` without fix does not perform the vulnerability audit; do not count it as clean evidence. `--fix` can change dependency versions; do not use it casually. Prefer an explicit update on a branch, review versions, re-resolve the lock, verify compatibility, rerun tests and audit again. `--ignore-vuln ID` excludes a particular advisory; review aliases and scope before use. Do not use an ignored finding as proof of safety.

### 4.4 Interpreting a report

Hypothetical output for a fictional inventory (not actual package/advisory data):

| Name | Version | Advisory | Candidate fix | Decision |
|---|---|---|---|---|
| lab-parser | 1.6.0 | LAB-001 | 1.7.0 | Evaluate compatible upgrade |
| lab-client | 3.0.1 | LAB-002 | None listed | Assess use, mitigation or replacement |
| lab-local | 0.1.0 | Skipped | Unknown | Obtain internal advisory review; do not mark clean |

The scanner's normal completed audit status is 0 for no known findings and 1 when known findings are found. Execution failures can also be nonzero, so do not infer cause from status alone. Inspect the JSON, diagnostics, package coverage and skips. The pip-audit 2.9.0 JSON formatter emits an object with `dependencies` and `fixes` lists; some older documentation examples show a bare array. In the object format, the `dependencies` list contains records with each audited package's `name`, `version` and `vulns`; skipped records may contain `skip_reason`. Advisory entries may include `id`, `fix_versions`, `aliases` and optional descriptions. Schema and output formats are version-sensitive: capture a real example and verify it before automating decisions. The offline exercise uses a deliberately restricted subset and rejects unsupported structures.

Do not count the example rows as an actual vulnerability audit. They are instructional data. The correct response to an unknown package is investigation, not fabrication of a known CVE or a claim that no CVEs exist.

## 5. Triage, suppression and remediation

### 5.1 A repeatable investigation sequence

1. Establish scope: source revision, dependency environment, tool versions, configuration, advisory service and time.
2. Check execution health: status, expected artifact, errors, skips, file/package completeness. If incomplete, record BLOCKED.
3. Read the finding; locate the source or distribution and confirm it belongs to the scanned target.
4. Trace data and privileges to the affected operation. For advisories, read affected versions, applicable features, platform constraints and fix notes. Do not test exploit payloads.
5. Decide whether it is a confirmed weakness, a credible potential problem, a false positive, an accepted residual risk or incomplete evidence.
6. Prefer corrective change over suppression. Choose a safe API or reviewed dependency version.
7. Rerun an independent regression suite, scan the same scope and review the diff. Preserve original findings and evidence.
8. Assign a reviewer, owner, deadline and residual risk. Release only under the applicable policy.

A false positive is a reported concern that does not represent the claimed risk in the investigated context. A false negative is a missed actual issue. A skipped package is not a false positive; it is incomplete evidence. A finding that is real but mitigated by external controls is a residual risk, not automatically a false positive. A high-severity advisory in unused code can still warrant an upgrade because future usage and deployment assumptions may change.

### 5.2 Exception policy

Consider a deterministic simulation that legitimately uses non-cryptographic random sampling. A narrow `# nosec B311` comment may be justified only if its use is demonstrably non-security-sensitive. Document a tracked rationale, owner, reviewer, date, expiry and conditions that invalidate the decision. An exception should never be approved just to make a report green. Prefer narrowly scoped exceptions rather than broad rule exclusions, generic `# nosec`, `--exit-zero`, ignoring all advisory IDs or excluding whole production directories. Run periodic unsuppressed scans and review changed contexts. For dependency exceptions, verify exact advisory identifiers/aliases and impacted package versions; `--ignore-vuln` can hide matching records more broadly than a single package, so independently validate the effective scope.

Example exception record (fictional):

| Field | Value |
|---|---|
| Finding | B311, simulation-only module, fixed reviewed line |
| Rationale | Output is used solely in reproducible numerical tests, never credentials |
| Evidence | Call-site review and tests; no security sink |
| Owner / reviewer | Module maintainer / independent reviewer |
| Expiry | 30 days after approval, or earlier on relevant code change |
| Residual risk | Future reuse for security-sensitive values |
| Recheck | Unsuppressed scan and call-site review before expiry |

This is a proposed lab policy, not a universal compliance standard. If the same code is later called by a token generator, the exception must be reevaluated. Never suppress a boundary validation defect that can be corrected cheaply. No exception mechanism is implemented in the offline gate below: it intentionally blocks any finding and requires separate human review.

### 5.3 Remediation and verification of dependency changes

Do not simply install the first listed fix version. Check the package identity and approved source, version constraints, changelog, compatible Python/runtime/OS targets, changed transitive dependencies and tests. A fix version in an advisory means a version listed as addressing that reported issue, not a claim that every other risk is solved. If no compatible fix exists, consider disabling the affected feature, replacing the package, isolating the component or blocking release. Record the justification and verify the mitigation. Keep a reviewed rollback plan, but reverting to an affected version requires its own security decision. Module 17.12 owns deeper package-source defenses and M18 owns ongoing dependency maintenance.

### 5.4 Metrics and engineering trade-offs

Imagine a synthetic inventory with 20 expected distributions, 18 audited and 2 skipped. Inventory coverage is 18/20 = 90%. It does not measure the percentage of vulnerabilities detected. If the 18 audited distributions have zero known findings, the correct conclusion remains incomplete evidence for the target of 20. If a source report covers 9/10 expected files, scope coverage is 90%, not a security score. A completed scan of 10/10 files can still miss a design flaw.

Scanning cost grows with source size, AST size, enabled plugins, dependency count and resolver/advisory behavior. Parsing typically needs memory proportional to source representation and AST nodes; individual checks can have additional cost. Do not infer a universal linear-time bound for Bandit. Dependency resolution can require substantial time and backtracking; advisory lookup involves network latency, caching and service limits. Use focused local feedback for development, full policy at review and scheduled rescans for advisory freshness. Avoid scanning irrelevant generated files without reviewing coverage. Use process isolation, bounded runtime and private artifact retention for large jobs. No benchmark or speedup is claimed here.

## 6. Guided practical laboratory — source remediation and evidence gate

### 6.1 Problem, contract and setup

**Level:** Intermediate. **Goal:** identify a security-sensitive source pattern, repair it, demonstrate a regression test and design an evidence gate that refuses incomplete scans. You will practice M09 test design and M17 boundary validation. This exercise is a local specimen, not a complete scanner integration or release system.

A local report tool accepts an integer record count between 1 and 10 inclusive. A Boolean, floating-point value, string or out-of-range integer is invalid. The application has no external side effects. Reject invalid data with `ValueError` and a stable generic message. For the review workflow, use two deliberately synthetic reports representing expected tool report subsets. The gate returns one of `REVIEWABLE`, `FINDINGS` or `BLOCKED`.

- `REVIEWABLE` means the supplied evidence satisfies the restricted lab contract, not that software is secure or approved for release.
- `FINDINGS` means a complete, internally consistent pair of reports shows at least one finding. No automatic suppressions are accepted.
- `BLOCKED` means missing, malformed, incomplete or inconsistent evidence. This takes precedence over findings: retain any known findings and investigate the incomplete run.

The trusted manifest comes from an independently reviewed source inventory and dependency inventory, not from the reports. Process statuses must come from the actual tool invocation in a real workflow. A caller must separately establish artifact authenticity, freshness, full scanner configuration, suppression review and source/inventory identity; this small function cannot establish those properties. The demonstration intentionally does not invoke subprocesses, external advisory services or unknown source.

**Lab structure (learner-created scratch files, not additions to the curriculum tree):**

```text
scan-lab/
├── specimens/
│   └── counts_before.py.txt
├── src/
│   ├── __init__.py          # empty
│   ├── counts.py
│   └── evidence_gate.py
├── tests/
│   └── test_scan_lab.py
├── evidence/                # private, new per run
├── bandit.yaml
└── requirements-audit.txt   # only when approved complete list available
```

Create these directories in a new private workspace. Use `python -m venv .venv`, then activate with `source .venv/bin/activate` on Bash or `.venv\Scripts\Activate.ps1` on PowerShell (or call the environment interpreter directly if activation is restricted). Use the same interpreter for every command. Record `python --version`, `python -m pip --version`, `python -m pytest --version`. Use already vetted wheels and a reviewed complete pinned and hashed tool requirements file from your M08 workflow. Example offline installation command when the wheelhouse and requirements actually exist:

```shell
python -m pip install --no-index --find-links=wheelhouse --require-hashes -r tools-locked.txt
```

The tool lock must include the chosen compatible Bandit, pip-audit, pytest and transitive dependencies. Do not invent a lock or install from arbitrary mirrors. Obtain the exact approved artifacts and versions from your organization/mentor or approved repository. Record actual versions. If either scanner cannot be installed, complete offline testing but label that tool's actual execution BLOCKED. Do not change global Python, disable certificate verification or use sudo to work around installation problems. Python 3.13 is the curriculum baseline, not a guarantee that every release of every scanner supports it.

### 6.2 Source-only negative specimen and AST inspection

Save the following as `specimens/counts_before.py.txt`. **Do not import or execute this file.** It is a deliberately flawed static source specimen for inspection and an optional Bandit scan of a disposable `.py` copy. The code uses an assertion for an external contract. Optimized Python may omit assertions, so this is not an adequate runtime validation mechanism.

```python
# File: specimens/counts_before.py.txt (static inspection only)
def validate_count(count: object) -> int:
    assert type(count) is int and 1 <= count <= 10
    return count
```

The `type(count) is int` requirement intentionally excludes `bool`, a subclass of `int`. The short-circuit `and` avoids comparing incompatible types if the type test is false. However, the assertion can be removed with optimization; moreover `AssertionError` is the wrong public exception contract. The defect is not the presence of a Boolean expression; it is reliance on a debugging invariant for external validation.

Save the corrected implementation below as `src/counts.py` and an empty `src/__init__.py`. The input is an object; the function must validate at runtime, not trust annotations. It returns the same integer when accepted and has no mutation or I/O.

```python
# File: src/counts.py
def validate_count(count: object) -> int:
    if type(count) is not int or not 1 <= count <= 10:
        raise ValueError("invalid report count")
    return count
```

Trace the cases:

| Input | First condition | Range check | Outcome |
|---|---|---|---|
| 1 | False | In range | 1 |
| 10 | False | In range | 10 |
| 0 | False | Outside | ValueError |
| True | True | Not evaluated | ValueError |
| `"3"` | True | Not evaluated | ValueError |

To understand the AST mechanism, save the following standalone demonstration as `inspect_ast.py` in the lab root. It parses the two trusted small local specimens as source, finds Assert nodes and prints only counts. This is not Bandit, and its result is not a security scan. It does not run either target.

```python
# File: inspect_ast.py
import ast
from pathlib import Path

for filename in ("specimens/counts_before.py.txt", "src/counts.py"):
    with Path(filename).open("rb") as stream:
        raw = stream.read(4097)
    if len(raw) > 4096:
        raise ValueError("specimen too large")
    tree = ast.parse(raw, filename=filename)
    count = sum(isinstance(node, ast.Assert) for node in ast.walk(tree))
    print(f"{filename}: Assert nodes={count}")
```

Expected output (derive it by reading source before running):

```text
specimens/counts_before.py.txt: Assert nodes=1
src/counts.py: Assert nodes=0
```

The absence of Assert nodes in this fixed file establishes only one syntactic property. A function without an assertion could still be incorrect. Test the function independently. Also note that `ast.parse` can consume substantial resources for hostile input; the demonstration is restricted to two small known files. A size cap alone is not complete parser isolation.

### 6.3 Evidence gate — restricted report contract

For a fully audited run the Bandit-like fixture must contain the required fields `errors`, `metrics` and `results` (extra fields are tolerated); `errors` must be an empty list and `metrics` must include `_totals` and exactly the expected file keys after excluding `_totals`. The gate only checks the presence of per-file metric objects, not the accuracy of each metric. Each finding must identify a file in scope and a nonempty test ID. The pip-audit-like fixture must contain a `dependencies` list with exactly the expected package/version pairs, no duplicates or skips, and each vulnerability record must contain a nonempty ID. Names and versions are compared exactly to pre-normalized expected strings. This is a restricted fixture convention, not a general PEP 503 or PEP 440 normalizer. Do not use it on arbitrary reports until adapting and validating against the actual versions in use.

For the lab, both tools are modeled with status 0 when their respective result lists are empty and 1 when they contain findings. Any different status or mismatch blocks acceptance. Actual tools can fail with 1 too; independently inspect stderr, logs and scope, and never use a synthetic exit status as real evidence. A forged but internally consistent report can pass this gate; authenticity must be established outside it.

Save as `src/evidence_gate.py`:

```python
# File: src/evidence_gate.py
from enum import Enum


class Decision(str, Enum):
    REVIEWABLE = "REVIEWABLE"
    FINDINGS = "FINDINGS"
    BLOCKED = "BLOCKED"


MAX_FILES = 100
MAX_PACKAGES = 100
MAX_FINDINGS = 200


def nonempty_text(value: object) -> bool:
    return type(value) is str and 0 < len(value) <= 256


def evaluate(
    bandit: object,
    audit: object,
    bandit_status: object,
    audit_status: object,
    expected_files: frozenset[str],
    expected_packages: dict[str, str],
) -> Decision:
    """Evaluate synthetic, already-parsed report subsets; no I/O."""
    if (
        type(expected_files) is not frozenset
        or not 1 <= len(expected_files) <= MAX_FILES
        or not all(nonempty_text(x) and x != "_totals" for x in expected_files)
        or type(expected_packages) is not dict
        or not 1 <= len(expected_packages) <= MAX_PACKAGES
        or not all(nonempty_text(k) and nonempty_text(v)
                   for k, v in expected_packages.items())
    ):
        return Decision.BLOCKED
    if any(type(x) is not int or x not in (0, 1)
           for x in (bandit_status, audit_status)):
        return Decision.BLOCKED
    if type(bandit) is not dict or type(audit) is not dict:
        return Decision.BLOCKED

    errors = bandit.get("errors")
    metrics = bandit.get("metrics")
    results = bandit.get("results")
    deps = audit.get("dependencies")
    if type(errors) is not list or errors:
        return Decision.BLOCKED
    if (type(metrics) is not dict
            or len(metrics) != len(expected_files) + 1
            or set(metrics) != expected_files | {"_totals"}
            or any(type(v) is not dict for v in metrics.values())):
        return Decision.BLOCKED
    if type(results) is not list or len(results) > MAX_FINDINGS:
        return Decision.BLOCKED
    if type(deps) is not list or len(deps) != len(expected_packages):
        return Decision.BLOCKED

    for issue in results:
        if type(issue) is not dict:
            return Decision.BLOCKED
        filename = issue.get("filename")
        if (not nonempty_text(filename) or filename not in expected_files
                or not nonempty_text(issue.get("test_id"))):
            return Decision.BLOCKED

    seen: set[str] = set()
    advisory_count = 0
    for dep in deps:
        if type(dep) is not dict or "skip_reason" in dep:
            return Decision.BLOCKED
        name = dep.get("name")
        version = dep.get("version")
        vulns = dep.get("vulns")
        if (not nonempty_text(name) or name in seen
                or name not in expected_packages
                or not nonempty_text(version)
                or expected_packages[name] != version
                or type(vulns) is not list
                or len(vulns) > MAX_FINDINGS - advisory_count):
            return Decision.BLOCKED
        seen.add(name)
        for vuln in vulns:
            if type(vuln) is not dict or not nonempty_text(vuln.get("id")):
                return Decision.BLOCKED
        advisory_count += len(vulns)

    if seen != set(expected_packages):
        return Decision.BLOCKED
    if bandit_status != int(bool(results)) or audit_status != int(bool(advisory_count)):
        return Decision.BLOCKED
    if results or advisory_count:
        return Decision.FINDINGS
    return Decision.REVIEWABLE
```

**Walkthrough:** The gate first checks the trusted manifest and statuses. It validates report shape before iteration. It checks exact file coverage; it refuses scanner errors. For every finding it requires the expected location and a rule ID. The audit loop refuses skipped, duplicate, unknown or wrong-version packages; it tracks every expected package and a bounded count of advisory records. Status/report disagreement blocks. Only then does it distinguish findings from reviewable evidence.

**Precondition:** input consists of small, already-parsed plain built-in objects from private synthetic data. This is not an untrusted JSON loader. Do not read arbitrary scanner output without a byte limit, parse policy and protected artifact storage. A caller should reject duplicate JSON keys and oversized files before parsing, protect paths and use a trusted schema adapter. The function does not inspect irrelevant nested fields or guarantee report authenticity; it is not an adversarial object sandbox. It assumes the expected manifest is controlled by the reviewer and not concurrently mutated.

**Complexity:** given F expected files, P packages and I validated finding/advisory entries, the gate uses approximately O(F + P + I) operations under ordinary bounded strings and expected hash-table behavior. It allocates O(F + P) auxiliary set entries, excluding input reports and parser memory. Lists with excessive counts are rejected before per-item traversal. There is no claim of worst-case hash-table complexity or a general memory limit. Report objects themselves may already be large; enforce resource policies at the input boundary (M17.10).

### 6.4 Automated verification

Use independent expected outcomes, not the implementation's predicates. Keep tests outside the source scan scope explicitly; test code should still be reviewed. The fixture returns a fresh report pair each time. All fictional package names and IDs below are inert test values: never install them or query them as actual package records.

Save as `tests/test_scan_lab.py`:

```python
# File: tests/test_scan_lab.py
import pytest

from src.counts import validate_count
from src.evidence_gate import Decision, evaluate


FILES = frozenset({"src/counts.py", "src/evidence_gate.py"})
PACKAGES = {"lab-parser": "1.7.0", "lab-client": "3.0.1"}


@pytest.fixture
def reports():
    bandit = {
        "errors": [],
        "metrics": {"_totals": {}, "src/counts.py": {}, "src/evidence_gate.py": {}},
        "results": [],
    }
    audit = {"dependencies": [
        {"name": "lab-parser", "version": "1.7.0", "vulns": []},
        {"name": "lab-client", "version": "3.0.1", "vulns": []},
    ]}
    return bandit, audit


def decision(reports, b=0, a=0):
    return evaluate(*reports, b, a, FILES, PACKAGES)


@pytest.mark.parametrize("value", [1, 2, 5, 9, 10])
def test_valid_count(value):
    assert validate_count(value) == value


@pytest.mark.parametrize("value", [0, 11, -1, True, False, 1.0, "3", None, []])
def test_invalid_count(value):
    with pytest.raises(ValueError, match="^invalid report count$"):
        validate_count(value)


def test_complete_clean_is_reviewable(reports):
    assert decision(reports) is Decision.REVIEWABLE


def test_source_finding(reports):
    reports[0]["results"].append({"filename": "src/counts.py", "test_id": "B101"})
    assert decision(reports, b=1) is Decision.FINDINGS


def test_dependency_finding_without_fix(reports):
    reports[1]["dependencies"][0]["vulns"].append({"id": "LAB-001", "fix_versions": []})
    assert decision(reports, a=1) is Decision.FINDINGS


def test_both_findings(reports):
    reports[0]["results"].append({"filename": "src/counts.py", "test_id": "B101"})
    reports[1]["dependencies"][0]["vulns"].append({"id": "LAB-001"})
    assert decision(reports, b=1, a=1) is Decision.FINDINGS


@pytest.mark.parametrize("b,a", [(1, 0), (0, 1), (2, 0), (0, -1), (False, 0), (0, "0")])
def test_status_invalid_or_inconsistent(reports, b, a):
    assert decision(reports, b, a) is Decision.BLOCKED


def test_missing_source_metric(reports):
    del reports[0]["metrics"]["src/counts.py"]
    assert decision(reports) is Decision.BLOCKED


def test_unexpected_source_metric(reports):
    reports[0]["metrics"]["src/other.py"] = {}
    assert decision(reports) is Decision.BLOCKED


def test_parse_error_even_with_zero_status(reports):
    reports[0]["errors"].append({"reason": "synthetic parse error"})
    assert decision(reports) is Decision.BLOCKED


def test_skipped_dependency(reports):
    reports[1]["dependencies"][0] = {"name": "lab-parser", "skip_reason": "synthetic"}
    assert decision(reports) is Decision.BLOCKED


def test_missing_dependency(reports):
    reports[1]["dependencies"].pop()
    assert decision(reports) is Decision.BLOCKED


def test_duplicate_dependency(reports):
    reports[1]["dependencies"][1] = reports[1]["dependencies"][0].copy()
    assert decision(reports) is Decision.BLOCKED


def test_wrong_version(reports):
    reports[1]["dependencies"][0]["version"] = "1.6.0"
    assert decision(reports) is Decision.BLOCKED


def test_unknown_dependency(reports):
    reports[1]["dependencies"][0]["name"] = "lab-unknown"
    assert decision(reports) is Decision.BLOCKED


def test_malformed_advisory(reports):
    reports[1]["dependencies"][0]["vulns"] = [{}]
    assert decision(reports, a=1) is Decision.BLOCKED


def test_source_finding_outside_scope(reports):
    reports[0]["results"] = [{"filename": "src/other.py", "test_id": "B101"}]
    assert decision(reports, b=1) is Decision.BLOCKED


def test_source_finding_status_mismatch(reports):
    reports[0]["results"] = [{"filename": "src/counts.py", "test_id": "B101"}]
    assert decision(reports) is Decision.BLOCKED


def test_dependency_finding_status_mismatch(reports):
    reports[1]["dependencies"][0]["vulns"] = [{"id": "LAB-001"}]
    assert decision(reports) is Decision.BLOCKED


def test_incomplete_takes_precedence_over_findings(reports):
    reports[0]["results"] = [{"filename": "src/counts.py", "test_id": "B101"}]
    reports[1]["dependencies"].pop()
    assert decision(reports, b=1) is Decision.BLOCKED


@pytest.mark.parametrize("field", ["errors", "metrics", "results"])
def test_missing_bandit_field(reports, field):
    del reports[0][field]
    assert decision(reports) is Decision.BLOCKED


def test_missing_audit_field(reports):
    del reports[1]["dependencies"]
    assert decision(reports) is Decision.BLOCKED


@pytest.mark.parametrize("bad", [None, [], "not a report"])
def test_wrong_report_type(reports, bad):
    assert decision((bad, reports[1])) is Decision.BLOCKED
    assert decision((reports[0], bad)) is Decision.BLOCKED


@pytest.mark.parametrize("count,want", [(200, Decision.FINDINGS), (201, Decision.BLOCKED)])
def test_source_finding_limit(reports, count, want):
    reports[0]["results"] = [{"filename": "src/counts.py", "test_id": "B101"}] * count
    assert decision(reports, b=1) is want


@pytest.mark.parametrize("count,want", [(200, Decision.FINDINGS), (201, Decision.BLOCKED)])
def test_advisory_limit(reports, count, want):
    reports[1]["dependencies"][0]["vulns"] = [{"id": "LAB-001"}] * count
    assert decision(reports, a=1) is want


def test_empty_manifest_blocks(reports):
    assert evaluate(*reports, 0, 0, frozenset(), {}) is Decision.BLOCKED
```

Run from the lab root:

```shell
python inspect_ast.py
python -m pytest --collect-only -q
python -m pytest -q
python -O -c "from src.counts import validate_count; validate_count(True)"
```

The last command should terminate nonzero with `ValueError: invalid report count`; it is an intentional rejection demonstration, not a failed test run. Verify `validate_count(10)` succeeds normally. In optimized mode the explicit runtime check remains in place. Do not run the entire pytest suite under `-O` as a substitute for explicit validation testing.

For a controlled negative control, work in a disposable copy of the lab. In `evaluate`, remove only `or errors` from the condition checking the `errors` list. Keep tests unchanged and rerun `python -m pytest -q -k parse_error_even_with_zero_status`. The test must fail because an incomplete source scan becomes reviewable. Restore the original file and rerun the full suite. Record the failing assertion and restored outcome; do not change the test to make it green. This is a targeted regression demonstration, not a measured mutation score.

### 6.5 Real scanner workflow (requires approved installations and advisory access)

1. Start with a fresh `evidence/` directory for each run; never overwrite prior evidence. Record tool versions, date/time, interpreter, source commit, tool configuration and manifest hashes. Make a separate scan-only copy of `counts_before.py.txt` named `counts_before.py` inside `specimens/`. Do not execute or import it. Run `python -m bandit -t B101 specimens/counts_before.py` to demonstrate the rule; expect a candidate B101 finding. Capture actual process status and inspect the report. Run `python -m bandit -t B101 src/counts.py` and verify that this specific finding is absent. Then run full-policy scan against `src`, compare its file metrics to the reviewed list of actual Python files (including `__init__.py`) and address any remaining findings. Do not use the offline fixture's file inventory as an actual scan manifest.
2. Create a complete approved dependency inventory for the chosen target. Record exact versions and review its provenance. Run the approved pip-audit command from section 4.3. Inspect actual results, skipped entries, advisory service and timestamps. Do not install a vulnerable package just to produce a positive finding. If your inventory has findings, document rather than blindly upgrade. If no inventory is authorized or no network is available, mark the live task BLOCKED.
3. Save actual reports separately from fixture data. A simple Bash status capture for one source scan is below; use a new output directory each time and avoid a pipeline that loses the scanner status. In PowerShell capture `$LASTEXITCODE` immediately after invocation. Record failure without deleting the old artifacts.

```bash
python -m bandit -c bandit.yaml -r src -f json -o evidence/bandit.json
scan_status=$?
printf '%s\n' "$scan_status" > evidence/bandit.exit
```

In a shell configured to exit immediately on failure, use an explicit conditional to retain the status; do not silently mask it. The status-capture example is not itself a gate and should not be treated as CI success. If the report is missing, malformed or incomplete, block. For a complete real run, check the actual report schema against tool version and adapt the restricted gate only with independent tests. Do not assume the lab's shape or status model covers every version. Store a manifest of source and package inventory, hashes, flags, outputs, stderr, status and reviewer decision. A hash detects unexpected byte changes when the expected hash is trustworthy; it does not authenticate the tool or source by itself.

4. Rerun independent functional and negative tests after any fix. Compare source and dependency changes, confirm tool and scan scope unchanged or explain why they changed, and investigate any skipped files or packages. If all scoped checks are complete with no unresolved issues, mark the run reviewable; final release approval remains separate. A genuine known finding must not disappear merely because the scanner configuration changed.

### 6.6 Measurable acceptance and evidence

| ID | Requirement | Evidence |
|---|---|---|
| A1 | Valid count 1–10 accepted; invalid types and boundaries rejected | pytest and optimized-mode rejection |
| A2 | Static specimen recognized without execution | AST demo and actual focused Bandit run if available |
| A3 | Complete clean synthetic reports reviewable | positive fixture test |
| A4 | Either source or dependency finding blocks clean review | source-only, dependency-only, combined tests |
| A5 | Missing files, parse errors, missing/skipped/wrong-version dependencies block | negative fixture tests |
| A6 | Bad shape, unexpected status, inconsistent status or excessive entries block | negative and boundary tests |
| A7 | One deliberate regression detected and restored | failing test, unchanged test digest, restored green suite |
| A8 | Actual full source and dependency scans with scope and no unapproved suppressions | real tool artifacts; BLOCKED if unavailable |

For A8, do not invent a scanner report or test result. A1–A7 can be demonstrated offline; A8 requires actual tools. The lab is not complete until all applicable requirements are satisfied, including an independent review of the actual findings. Save a short evidence note containing command, version, input hash, actual status, collected/passed/failed/skipped test counts, limitations, correction diff and remaining risks. Keep reports private. Do not log actual secret values.

## 7. Troubleshooting, design trade-offs and industry transfer

| Symptom | Hypothesis and investigation | Corrective action |
|---|---|---|
| Tool not found | Check active interpreter, installed distribution, PATH and approved wheelhouse | Install reviewed compatible artifacts in private environment; otherwise BLOCKED |
| Dependency audit cannot reach service | Check approved network/service status, proxy and certificate policy without revealing credentials | Use authorized connectivity; do not disable TLS; record blocked audit |
| Unexpected zero findings | Wrong directory, exclusions, threshold, stale report, scanner failure | Compare actual files, config, status, metrics and report time |
| Same advisory appears twice | Different identifier aliases or distinct affected packages | Read advisory details; preserve affected package/version evidence |
| Audit skips internal package | Public service lacks metadata or access | Use approved internal vulnerability process; don't declare clean |
| Upgrade breaks tests | Changed interface, runtime support or transitive resolution | Reproduce in isolated branch; review lock diff and compatibility; choose appropriate fix or block |
| Suppression hides a new finding | Broad rule skip or expired exception | Inspect unsuppressed output, narrow or remove exception |
| Fixture gate says REVIEWABLE but report is old | Gate does not authenticate provenance/freshness | Bind actual run to manifest and trusted artifact producer; block stale evidence |

**Systematic debugging:** begin with the smallest reproducible failure. Separate tool setup failure, scanner finding, incomplete report, functional regression and policy rejection. Record the command, expected status, actual status and safe diagnostics. Change one variable at a time. If an audit reports a package you did not expect, inspect the dependency graph and actual environment before changing source. If a security fix breaks a test, identify the requirement rather than weakening the test. Rerun the complete relevant suite after targeted fixes.

**Architecture:** place scanning in a separate quality assurance stage that consumes reviewed source and inventories and produces immutable private artifacts. Application runtime should not require scanning tools as production dependencies. Separate scanner execution, report adapters, triage policy and approval. A gate should fail closed on missing evidence, but an availability failure in an advisory service is not itself proof of a vulnerability; classify it clearly and route it to an owner. Centralize version/configuration policy so teams do not silently diverge. Full CI orchestration is M20 and the DevOps discipline; this lesson establishes the local contract.

**Trade-offs:** scanning each edit gives fast feedback but repeated dependency resolution and network queries can be costly. Targeted checks help investigation, but complete review is needed before release. Strict policies can block legitimate work when tooling fails; that is an operational problem requiring recovery, not a reason to mark false success. Broad suppressions reduce noise at the cost of missed findings. Dependency upgrades reduce known risk but may introduce incompatible behavior; test before release. Pinning improves reproducibility but needs maintenance. A security review also needs manual data-flow and architecture analysis, authentication/authorization tests, resource limits, secrets handling and incident processes.

| Domain | Application and remaining gap |
|---|---|
| Software/backend | Scan API, CLI and repository code; audit production dependency inventory. Still test ownership and authorization. |
| Data engineering | Audit parsers/connectors and pipeline code, check exact deployment environment. Still validate schemas, resource bounds and access. |
| DevOps/SRE/platform | Record scanner configuration and reports, enforce review policy and scheduled advisory rechecks. Still scan container OS and infrastructure separately. |
| ML engineering/MLOps | Audit model-serving and preprocessing dependencies; scan artifact loaders. Still check model provenance, numerical behavior and accelerator/native libraries. |
| GenAI/agent engineering | Scan tool adapters, secret handling and query code; audit SDKs and orchestration packages. Still verify prompt-injection boundaries, action authorization, output policy and model behavior. |
| AI infrastructure | Review Python control-plane packages and code; separately track runtimes, kernels, drivers and container images. Scanner output is not an end-to-end infrastructure assurance report. |

A useful engineering decision ties each finding to an asset, requirement, control, test and owner. A clean scan cannot prove that a model is safe, a pipeline is fair, or an agent will honor user permissions. Such requirements need their own verification disciplines.

## 8. Independent practical exercises

Complete the exercises without using AI-generated solutions on the first attempt. Use the same Python 3.13 baseline, private workspace, approved tools and synthetic data. For every exercise keep a small `README`, `src/`, `tests/` where relevant and private `evidence/` directory. Record actual commands/results, version, assumptions and safe cleanup. No live target or deliberate installation of vulnerable dependencies is required. When scanners are unavailable, report the live stage blocked and do not count simulated results as scanner evidence.

### Exercise 1 — Repair a source-level validation defect (foundation)

**Objective:** recognize the difference between an assertion and boundary validation, test the correction, and connect a static finding to an actual behavioral contract. **Prerequisites:** M06/M09 and sections 2–3. **Problem:** a report service accepts a retry-count integer from 0 through 3 inclusive; booleans and strings are invalid. A colleague proposes `assert` for this boundary. Build a corrected `validate_retries(value: object) -> int` in `src/retries.py`; use explicit `ValueError("invalid retry count")` and no I/O. Create a static-only specimen for the proposed assertion version; do not execute it. Predict expected Bandit rule, inspect its AST and scan that source-only file if available. Run pytest and an optimized-mode rejection check. Cases: 0, 3 accepted; -1, 4, `True`, `"2"`, `None` rejected. Use exactly the defined contract, not an implementation copied from the test.

**Hints:** identify the type test first; short-circuit before comparisons; compare exact boundary values. **Troubleshooting:** if the rejection raises `TypeError`, the ordering is wrong; if `True` passes, check the Boolean/integer relationship. **Acceptance:** all stated cases pass; intentional invalid call under `-O` rejects; report records source-only rule result or BLOCKED, fixed code and remaining risks. Do not suppress B101. Submit a before/after diff and explain why zero findings cannot prove correctness. Keep specimen isolated and remove it when the exercise is archived.

### Exercise 2 — Audit inventory triage (intermediate)

**Objective:** distinguish direct/transitive dependencies, version matches, advisory aliases and skipped packages. **Prerequisites:** M08 and section 4. **Problem:** use the following fictional resolved graph: app → `lab-alpha 2.0.0` → `lab-beta 1.4.0`; app → `lab-gamma 3.0.0`. A hypothetical advisory LAB-010 (alias LAB-ALIAS-010) affects beta 1.4.0, lists 1.5.0 as a possible fix; gamma is skipped due to missing metadata. All names are fictional and must not be installed or submitted to advisory services. Produce `inventory.json`, `triage.md` and a synthetic `audit.json`. Identify which package is transitive and why a direct-only manifest would be inadequate. Model the skipped record and one known advisory; decide whether an upgrade of alpha that resolves beta to 1.5.0 is acceptable, using a written compatibility and rollback plan rather than actually installing it.

**Expected outcome:** 2 of 3 packages audited (66.7%, rounded to one decimal), one distinct known advisory in the audited set, incomplete overall status. A repaired synthetic inventory with beta 1.5.0 is not automatically a real clean audit. **Hints:** use exact name/version pairs; distinguish alias count from advisory count; no fix listing is not a reason to ignore. **Acceptance:** scope matches graph, skip blocks, one issue is tracked once with its alias, plan includes tests, fresh advisory check, lock diff and residual risk. Record why the proposed upgrade is illustrative. For a separately approved actual inventory, optionally run pip-audit and record real results independently.

### Exercise 3 — Harden the evidence gate (advanced within scope)

**Objective:** design an independent adapter for small trusted report files and prevent accidental acceptance of stale or malformed artifacts. **Prerequisites:** M07/M17.10/M17.02/.03, sections 5–6. **Problem:** the current gate consumes already parsed objects. Write a separate `load_lab_report(path)` for a known private temporary directory and fixed filenames, with a maximum of 8192 bytes per file. Return plain JSON objects or raise a stable `ReportError` for missing, oversized, malformed, duplicate-key or wrong-top-level inputs. Do not read arbitrary paths. Implement a manifest record with expected source digest, inventory digest, run ID and tool version, and require exact match to independently supplied expected values before invoking the gate. The manifest is not a signature. Do not implement an external authentication protocol. Use only synthetic files and `tmp_path` tests.

**Cases:** valid small report, 8192 and 8193 bytes using a valid object plus bounded whitespace, invalid UTF-8, duplicate key, missing file, wrong digest, wrong run ID and already-failed scanner. **Hints:** read at most limit+1 bytes before parsing; use a duplicate-key hook; keep loader separate from policy; verify both status and report scope. **Acceptance:** no data accepted when manifest mismatches; explicit error types; handles closed on rejection; fixture files removed; tests prove no downstream evaluation for invalid input. Discuss stale/fabricated evidence and filesystem race assumptions. Do not assume checking path containment makes hostile writable directories safe. No independent full solution is provided.

### Exercise 4 — Design a review and exception policy (advanced within scope)

**Objective:** build a traceable local quality gate and defend a narrow exception. **Prerequisites:** M09.10, M17.05/.07, sections 3–7. **Problem:** a fictional scientific simulation uses a deterministic pseudo-random generator, and a token adapter uses the same generator for a credential. A dependency audit also reports a known issue with no fix version, plus a skipped internal dependency. In `review-policy.md`, classify the risks, decide which source finding must be fixed, write an exception record for the simulation only if justified and give the owner, reviewer, expiry and invalidation condition. Create an evidence table and a pseudocode state machine for complete, findings, blocked and approved-exception review. Do not implement a real token generator using insecure randomness. Use only static sketches and synthetic reports.

**Cases:** expired exception, modified call site, stale report, missing audit artifact, clean complete reports, tool failure, known advisory without fix. **Hint:** exceptions need separate approval; a skip is an evidence gap; an approved risk is not a false positive. **Acceptance:** no green state from missing evidence; separate status and findings; no broad suppressions; actual scan task separately recorded; independent reviewer can reproduce the decision and explain limitations. Submit the policy, sample triage and evidence manifest. Keep review artifact private and clean temporary data.

## 9. Knowledge assessment and mastery verification

### 9.1 Recall and reasoning questions

Answer before rereading the relevant sections. Give a counterexample or concrete explanation for each; definitions alone are insufficient.

1. What is a finding versus a confirmed vulnerability?
2. What input does Bandit analyze, and what does pip-audit analyze?
3. Why is an AST useful for a security scanner?
4. Why might an AST check miss a dangerous runtime path?
5. Explain B101 in the boundary-validation example.
6. Why can a B311 finding be legitimate in a simulation but serious in a token generator?
7. How do severity and confidence differ from business risk and CVSS?
8. What is the difference between a rule ID, CWE and an advisory identifier?
9. Why is a package import name not always the distribution name?
10. Why must a transitive dependency appear in an audit inventory?
11. Why is a version constraint not an exact installed version?
12. Why is dependency resolution a trust boundary?
13. What does `--no-deps` not do?
14. Why can a complete pinned audit still need network access?
15. What does an empty fix-version list mean, and what does it not mean?
16. Distinguish a false positive, false negative, skipped record and accepted residual risk.
17. Why are blanket `# nosec` and `--exit-zero` inappropriate for a blocking gate?
18. If 18 of 20 dependencies are audited and none has known findings, what can you conclude?
19. Why can a tool return zero while its report is insufficient for a release decision?
20. How do you detect a stale report? Why is its hash alone insufficient?
21. Why does changing the scanner configuration not constitute remediation?
22. How would you test a dependency upgrade without installing a deliberately vulnerable version?
23. What additional controls are needed for an AI agent even if both scanners are clean?
24. Explain the exact negative control in section 6 and why unchanged tests matter.

Self-review criteria: answers 1–8 explain source analysis and interpretation; 9–15 explain dependency graph, advisory and tool trust boundaries; 16–22 distinguish evidence, risks and remediation; 23–24 transfer to engineering and verification. Revisit the relevant section if you cannot explain the mechanism and limitations. Have a reviewer choose an unseen case with a skipped package, a contradictory status and a legitimate finding; independently classify it and defend the decision.

### 9.2 AI-assisted coding verification

First implement the exercises without AI. If you use an assistant afterward, provide only synthetic data and small authorized snippets. Do not upload actual reports containing secrets or internal inventory. Review every proposed command, dependency, config change and test assertion. Verify package names and versions with approved documentation and sources. Reject suggestions to add broad suppressions, delete tests, mock the policy under test, fake tool output or install arbitrary dependencies. Ask an independent reviewer for a holdout case where the report has zero findings but missing scope. Reproduce the result yourself, explain each branch, and make one independent code change (e.g., change a limit and add boundary tests). A copied answer or a green test suite is not mastery.

### 9.3 Completion gate for this lesson

All of the following are necessary for lesson mastery (not a formal module freeze):

- Explain SAST/SCA, AST, advisory matching, severity/confidence and scanner limitations without notes.
- Demonstrate the source-only specimen, corrected validation and regression tests, including optimized-mode rejection.
- Run both actual tools on the approved scope, record versions/configuration/status/reports, inspect omissions and explain findings. If tools or advisory service unavailable, mark this criterion BLOCKED and finish when the environment is ready; offline tests alone do not meet it.
- Pass the offline evidence gate tests and controlled regression without changing the test oracle.
- Complete all four independent exercises and defend a novel variation without AI.
- Provide a reviewed evidence packet with scope, inputs, commands, actual outputs, failed/skipped tests, residual risks and remediation decisions. No unapproved exceptions or unsafe activities.

Suggested assessment rubric: concept explanation 20%, source reasoning and testing 25%, dependency triage 20%, evidence completeness and policy 25%, independent defense 10%. These are instructional weights, not industry standards; security/safety and actual tool execution are hard gates that a high score cannot offset. A blocked criterion is not a failed learner if the environment is unavailable, but it prevents a mastery claim. Record remediation and retest.

## 10. Curriculum connections and next step

The next scheduled lesson is [12 — Dependency confusion, typosquatting and trusted package indexes](12-dependency-confusion-typosquatting-and-trusted-package-indexes.md). It builds on the distinction between known-vulnerability scanning and package provenance. Do not infer that hashes, a recognized index or a clean audit establish trust. Reuse the report evidence and review process in the [secure file and command validation lab](../Projects/01-secure-file-and-command-validation-lab.md) and later M18 dependency maintenance and M20 CI quality gates. For prior lessons, revisit the [resource limits lesson](../SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/10-trust-boundaries-resource-exhaustion-and-input-size-limits.md) and [secure configuration and redaction lesson](../SC03-Secrets-Cryptography-and-Secure-Configuration/11-secure-configuration-and-secret-redaction-tests.md) before implementing a real report loader. These are curriculum navigation targets; availability depends on the repository's completion state.

**Key principle:** Scan both source and dependencies, establish scope and execution integrity, investigate findings, remediate and verify. Treat missing evidence as missing evidence — never as proof of safety.
