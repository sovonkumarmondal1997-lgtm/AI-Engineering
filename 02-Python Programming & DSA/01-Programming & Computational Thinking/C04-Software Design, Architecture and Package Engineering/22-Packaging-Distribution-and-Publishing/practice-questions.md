# Module 22 — Practice Questions and Independent Engineering Assessment

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `22-Packaging-Distribution-and-Publishing/`  
**Document:** `practice-questions.md` — module root.  
**Scheduled position:** Category 59/77; module 17/18.  
**Teaching baseline:** Python 3.13.  
**Status:** Reviewed assessment candidate; no learner results or formal curriculum freeze established.

## 1. How to use this assessment

This question bank checks whether you can independently reason about Python packaging, build a usable distribution, inspect its contents, install and verify it in a clean environment, and make a defensible local release decision. It covers the twelve numbered lessons in Module 22. It does not replace their practical activities, the independent project, or the [completion gate](completion-gate.md).

Begin with the [module README](README.md) and [project guide](Projects/README.md). Review Module 08 (imports, project layout, dependencies), Module 09 (testing), Module 16 (public API and interfaces), Module 17 (security), and the Module 24 version bridge if you cannot explain the prerequisites. Use the [module roadmap](roadmap-Packaging-Distribution-and-Publishing.md) when it is delivered; at the time of preparing this assessment it is still pending.

The learning order differs from file-generation order: SC01 (01, 02, 12), SC02 (03, 04, 08), SC04 (09, 10), then SC03 (05, 06, 07, 11). Work through each section in that order, beginning at Level 1. Return to the relevant lesson only after a closed-book attempt. Do not move on merely because you recognize the terms.

| Level | What is assessed | Allowed resources during the first attempt |
|---|---|---|
| L1 — Recall | Terms, responsibilities, boundaries, basic cause and effect | Closed book; write in your own words |
| L2 — Reasoning | Predict outcomes, interpret metadata/configuration and isolate faults | Predict closed book; then consult the lesson and official documentation |
| L3 — Independent engineering | Design, implement, execute, test, diagnose, recover and defend | Approved local tools and documentation; no AI solutions or copied reference runner |
| Integration | Combine concepts and defend a decision using real evidence | Same as L3; use independent oracles and preserved artifacts |

Questions labelled L3 are practical exercises, not instructions to publish or to contact a real private index. Where no actual tool or target is available, explicitly record `Blocked` or `Not run`; a simulated prediction is not an observed result. Question identifiers are stable references for revision. They do not replace the K, G, E, D, M, C and T identifiers used in the gate and project.

### 1.1 Answer format

For each question record:

```text
Question ID:
First attempt (unaided):
Prediction / assumptions:
Reasoning (why this mechanism, not the alternatives?):
Evidence or counterexample:
Actual result / diagnostic, if executed:
Limitations / unverified claims:
Correction and retest date:
Self-review: correct / partial / incorrect / blocked
```

For a comparison, use the same requirements for both alternatives. For a debugging task, state the symptom, hypotheses, smallest discriminating experiment, root cause, minimal change and regression evidence. For a design task, state context, constraints, alternatives, decision and consequences. For a coding task, first write the expected behavior and independent test cases, then implement. Do not derive expected values from the function under test. Keep initial answers and failed attempts; correction is additional evidence, not a replacement for history.

### 1.2 Practical safety and setup

- Use only reviewed, locally created synthetic packages and approved tooling. Use a new disposable least-privilege workspace, not the course repository or system Python. A venv is dependency isolation, not a hostile-code sandbox.
- Record `python --version`, the intended interpreter path, OS/architecture and relevant tool versions. The previously reviewed teaching baseline used CPython 3.13.5, setuptools 82.0.1, pip 25.1.1, uv 0.10.0 and packaging 25.0; these are historical fixture versions, not a requirement to install them or a guarantee of their availability.
- Use an approved offline wheelhouse when needed. No downloads, auto-provisioning, credential handling, external publishing, repository changes or package-name reservation are mandatory. Stop if a command would contact an unauthorized source. Check environment/configuration overrides before using package managers. For uv, avoid implicit interpreter downloads; use an already provisioned interpreter and offline operation as appropriate. Review actual configuration and help before executing commands.
- Use separate producer and consumer environments, and run installed behavior from an unrelated directory without the checkout on the import path. Do not add `sys.path` hacks to make acceptance tests pass. Never install competing/unapproved artifacts: only examine their local resolver metadata or use a dry-run without executing source.
- Suggested exercise budget (adjust to your machine): at most six tiny synthetic distributions, 200 MB working storage, and a 120-second limit per build/test subprocess. Stop and investigate a limit rather than retrying indefinitely. Inspect archive members without extracting untrusted archives; cap member counts and total uncompressed bytes before reading payloads. Do not use real credentials, company source, model weights or personal data.
- Keep actual commands, exit statuses, logs (redacted), independent test files, source and artifact digests and the final decision. Save evidence outside temporary directories before cleaning only your own reviewed workspace. Avoid deleting a retained approved artifact or overwriting a failed candidate.

The scenarios and snippets below are newly authored assessment fixtures, not historical execution logs. Inputs and requirements are supplied; complete solutions are intentionally withheld. The expected *contract* in a practical exercise defines what to test, not how to implement it.

## 2. SC01 — Build systems, distribution and compatibility

### 2.1 K01 — [22.01 Build backends and PEP 517](SC01-Build-Systems-Distribution-and-Compatibility/01-build-backends-and-pep-517.md)

**Q01 (L1).** Define a Python build frontend, build backend, installer and package index. Classify `build`, `pip`, `uv`, setuptools and Hatchling by the roles they can actually perform. Explain why a tool may implement several roles without eliminating the distinction between those roles.

**Q02 (L1).** What problem do PEP 517 and PEP 518 address? Name two relevant build hooks, their inputs and outputs at a conceptual level, and explain which hooks are optional. How does PEP 660 relate to editable installation? Why should an editable install not be used as final wheel-acceptance evidence?

**Q03 (L2).** Inspect the following candidate configuration. Identify which dependencies belong to the build, runtime and development workflows and what metadata is intended to reach the consumer. Is the application reproducible simply because the backend version is pinned? What is still unknown?

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "lesson22-example"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = []

[dependency-groups]
dev = ["pytest"]
```

Treat this as a metadata fragment, not an instruction to install pytest. Add a diagram tracing source, configuration, frontend, build environment, backend, output artifact and installed package. Explain why the development group is not a public runtime requirement.

**Q04 (L2).** A build succeeds when a backend is preinstalled in the developer environment, but an isolated build cannot obtain the declared backend. Another developer suggests permanently disabling isolation. Identify at least three possible causes and an experiment that distinguishes an unavailable dependency from an invalid backend path. Explain what isolation does and does not protect.

**Q05 (L3).** Create a tiny `src/` library called `lesson22_local` with a function `area(width, height)` for non-negative integer dimensions (reject booleans and other types). Define the error contract before coding. Build a wheel and sdist using an approved frontend/backend. Record the actual build mode and tool versions, inspect output filenames and metadata, and install in a fresh environment. Test zero, ordinary positive values, negative values and wrong types. Compare source and installed behavior from separate directories.

**Q06 (L3).** In a separate candidate from Q05, change the backend import path to a nonexistent module. Predict the failure stage. Run the build under the same approved conditions, retain its nonzero exit status and diagnostic, and restore the original configuration. Prove the corrected artifact works with the original tests. If an approved backend wheelhouse exists, compare an isolated build with the non-isolated one; otherwise record the missing evidence. Explain why a build without isolation is not automatically insecure or reproducible, and why an isolated build is not automatically safe.

### 2.2 K02 — [22.02 Wheels, sdists and binary compatibility](SC01-Build-Systems-Distribution-and-Compatibility/02-wheels-sdists-and-binary-compatibility.md)

**Q07 (L1).** Distinguish source tree, source distribution, wheel and installed package. What responsibilities belong to an installer versus a backend? Identify what `METADATA`, `WHEEL`, `RECORD` and sdist `PKG-INFO` are useful for.

**Q08 (L2).** Decode these hypothetical wheel filenames. Explain every tag, assuming no build-number segment, and identify the additional evidence required to choose a wheel on an actual target.

```text
lesson22_example-0.1.0-py3-none-any.whl
lesson22_example-0.1.0-cp313-cp313-win_amd64.whl
lesson22_example-0.1.0-cp313-abi3-manylinux_2_28_x86_64.whl
```

Compare CPython 3.13 on Windows x86-64, CPython 3.13 on Linux x86-64 with glibc 2.31, and CPython 3.12 on Linux. Do not assume availability of a native library or infer actual program behavior from a filename. Identify the lower interpreter bound implied by the third wheel's interpreter tag.

**Q09 (L2).** A `py3-none-any` wheel declares `Requires-Python: >=3.13,<3.14`. Why might it still be incompatible with Python 3.12? Distinguish tag eligibility, metadata eligibility, dependency resolution and actual functional support. What would happen if the metadata were too permissive?

**Q10 (L2).** A wheel passes `RECORD` verification, but a digest obtained independently from the approved manifest differs. Should you trust it? Explain which kinds of changes an internally consistent `RECORD` can fail to reveal. Compare the security value of both checks when an attacker controls the artifact and its internal metadata.

**Q11 (L3).** Inspect the Q05 wheel and sdist without extracting them blindly. Record bounded archive member counts, relevant metadata, package contents and SHA-256 digests. Build a wheel specifically from the sdist, then install both the original and rebuilt wheel separately. Use the same consumer tests. Explain what a successful rebuild shows and why equal behavior does not prove byte-identical reproducibility.

**Q12 (L3).** Copy the approved wheel into a separate rejected-candidate directory; modify a harmless byte in the copy without ever installing it. Design a verifier that refuses the modified bytes against the retained digest. Compare the diagnostic with a tag-eligibility failure from a simulated target using `packaging.tags` or equivalent approved tooling. Preserve the original artifact, then re-verify it and record which checks establish integrity versus compatibility. Do not extract or execute the damaged archive.

### 2.3 K03 — [22.12 Pinning supported Python versions and dependency constraints](SC01-Build-Systems-Distribution-and-Compatibility/12-pinning-supported-python-versions-and-dependency-constraints.md)

**Q13 (L1).** Define `Requires-Python`, version specifier, requirement, constraint, environment marker, extra, development group and lockfile. Which of these can affect an installed distribution's public metadata? Why are an application's resolved pins and a library's supported dependency range different engineering decisions?

**Q14 (L2).** Predict this code's output for each version before running it with an approved `packaging` installation. Explain why the compatible-release specifier is not equivalent to a requirement for one exact version. Then explain how pre-release handling may differ during full resolution.

```python
from packaging.specifiers import SpecifierSet

allowed = SpecifierSet("~=1.4.2")
for version in ("1.4.1", "1.4.2", "1.4.9", "1.5.0", "2.0.0"):
    print(version, version in allowed)
```

**Q15 (L2).** Given the following dependency graph (all releases are final, available in the approved local source, and otherwise eligible), is there a valid resolution? If not, identify the conflicting constraints. If you relax one of the two upper bounds to `<4`, recompute the intersection and explain whether a successful resolution proves compatibility.

```text
app -> alpha==1.0 -> shared>=2,<3
app -> beta==1.0  -> shared>=3,<4
available shared: 2.0, 2.5, 3.0, 3.5
```

Specify which upper bound you change. Would adding a constraint file requiring `shared==2.5` repair the original graph? Why or why not?

**Q16 (L2).** Predict whether the marker in this expression is true for Python 3.12 on Windows, 3.13 on Windows, 3.12 on Linux and 3.13 on Linux. Explain why a simulated environment result is not an installed test on that target.

```python
from packaging.markers import Marker

rule = Marker('python_version < "3.13" and sys_platform == "win32"')
for version in ("3.12", "3.13"):
    for platform in ("win32", "linux"):
        print(version, platform, rule.evaluate({
            "python_version": version, "sys_platform": platform,
        }))
```

**Q17 (L3).** Build two small local versions of a reviewed synthetic dependency and a consumer library with a justified range. Test the lowest and the representative newest eligible local version in separate environments. Introduce an incompatible API in a new local version and show that either the declared range excludes it or a test identifies the defect. Record resolution and actual versions. Do not claim that the entire allowed version space is tested.

**Q18 (L3).** Write an ADR comparing broad tested ranges, exact application pins, and upper bounds for a library used by a training pipeline and an inference service. Produce a local application lock and demonstrate stale-lock detection after a requirement change if the approved tool is available. Document an upgrade policy including security fixes, regression tests, supported-target matrix and recovery. Do not force a conflicting resolver result or silently alter the lock.

## 3. SC02 — Entry points, plugins and package organization

### 3.1 K04 — [22.03 Entry points and console scripts](SC02-Entry-Points-Plugins-and-Package-Organization/03-entry-points-and-console-scripts.md)

**Q19 (L1).** Distinguish a distribution's name, an import package name, an entry-point name and its callable target. Who writes the entry-point metadata and who normally creates the console-script wrapper? What happens to a callable's integer return value in a conventional console-script wrapper?

**Q20 (L2).** Inspect the following metadata and code. Predict the result of installing the project with this declaration and running the installed command. At which stage does the fault appear? What must be examined to prove the failure is due to the target rather than an absent command or incorrect interpreter?

```toml
[project.scripts]
lesson22-count = "lesson22_local.cli:start"
```

```python
def main() -> int:
    print("count: 4")
    return 0

if __name__ == "__main__":
    raise SystemExit(main())
```

Assume the snippet is the complete `lesson22_local/cli.py`, the distribution builds successfully and is installed. Compare ordinary import, `python -m lesson22_local.cli` and the installed launcher. Identify a minimal correction without changing the documented command name.

**Q21 (L2).** The installed launcher invokes Python A, but the shell's `python` resolves to Python B. The developer's source checkout contains an identically named module. List a sequence of diagnostic observations that distinguish the executable selection, distribution metadata, module origin and current working directory. Why is adding a path to the checkout not an acceptable fix?

**Q22 (L2).** Design a CLI contract that accepts one non-negative integer as a count. Specify valid and invalid outputs, error stream, exit status, missing arguments and help behavior. Distinguish `main()` returning an integer from printing an integer. Explain how you would demonstrate import safety without launching the command.

**Q23 (L3).** Extend the local Q05 package with a command that accepts two dimensions and prints the area. Keep calculation and parsing separate. Provide a module-execution entry path and a console-script entry point. In a fresh consumer test valid input, zero, invalid text, missing arguments and an unrelated working directory. Inspect installed entry-point metadata and actual interpreter/module origin; capture stdout, stderr and exit status for each case.

**Q24 (L3).** Deliberately advertise the wrong callable in a newly built local candidate. Keep the original contract tests unchanged. Demonstrate that build and installation may succeed while command execution fails. Correct the candidate or restore the original reviewed wheel in a fresh environment and re-run the same tests. Write a short README correction for a user who confused package installation with command activation.

### 3.2 K05 — [22.04 Plugin architectures with entry points](SC02-Entry-Points-Plugins-and-Package-Organization/04-plugin-architectures-with-entry-points.md)

**Q25 (L1).** Compare explicit registration with discovery through installed entry-point metadata. Explain group, name and target. Distinguish discovery, authorization, loading, contract validation and execution. At which point can plugin code execute, and why is a venv not a security boundary?

**Q26 (L2).** Predict what each line of this fragment does in an environment that contains reviewed local plugins. What evidence is available before `load()`? Why is blindly choosing the first result unsafe, even if the group is correct? Do not execute the fragment with unknown installed targets.

```python
from importlib.metadata import entry_points

matches = entry_points(group="lesson22.rules", name="positive")
for ep in matches:
    print(ep.name, ep.value)
```

Describe how to extend the metadata-only inspection to establish distribution identity and version, duplicate detection and an approval decision. Do not load a target until the decision succeeds.

**Q27 (L2).** A host declares plugin API version 1. Two local reviewed distributions advertise the same name; one target is compatible, the other expects API version 2. Propose a deterministic selection and rejection policy. Which checks can occur before code loading, and which require examining a loaded object's behavior? Explain why version strings alone cannot enforce a behavioral contract.

**Q28 (L2).** A plugin import raises an exception, another loads but is not callable, and a third returns a string instead of the declared boolean. Categorize each failure and design diagnostics that preserve useful context without executing an alternative unapproved plugin. Explain what should happen when a required plugin is absent.

**Q29 (L3).** Implement a tiny host and two separate reviewed plugin distributions using a group of your own. The host consumes a non-negative integer and calls an approved predicate returning an actual `bool`. Define input and result contracts, an explicit approval record and API-version policy. Test absence, normal use, invalid return, exception and duplicate name in disposable environments. Record metadata before loading and demonstrate rejection of a duplicate before loading either target. All plugin code must be reviewed by you first.

**Q30 (L3).** Write an architecture decision comparing an explicit in-process registry, installed entry points and an out-of-process extension boundary for a feature-validation tool. Compare installation, lifecycle, trust, complexity and testability. Implement a small independent change to the local host (for example add an optional approved plugin name) without weakening its earlier rejection tests. State which security requirements would need later infrastructure work.

### 3.3 K06 — [22.08 Namespace packages and monorepos](SC02-Entry-Points-Plugins-and-Package-Organization/08-namespace-packages-and-monorepos.md)

**Q31 (L1).** Explain regular packages, implicit namespace packages under PEP 420, distribution ownership, monorepo and workspace. Can one repository contain multiple ordinary packages? Can multiple repositories contribute to the same namespace? Explain why these organizational decisions are independent.

**Q32 (L2).** Given two distinct directories on the module search path in a fresh process, in the order A then B, predict the imports of `learn_ns.alpha` and `learn_ns.beta`. Assume there is no other `learn_ns` package and that `alpha` and `beta` are ordinary modules. Then add an empty `B/learn_ns/__init__.py` and predict both imports again. Explain how to inspect the namespace path without modifying a live project.

```text
A/learn_ns/alpha.py
B/learn_ns/beta.py
```

**Q33 (L2).** Two wheels install different modules under a shared namespace, but both contain the same shared-root initializer. Explain potential file ownership, uninstall and shadowing problems. What archive comparisons and clean-environment tests would demonstrate safe independent ownership? Why does a successful combined import not settle the problem?

**Q34 (L2).** A monorepo contains `feature-core` 1.2.0 and `feature-cli` 0.3.0, with the CLI depending on core `>=1.2,<2`. Core changes a public result type in its next release. Compare independent release policies and coordinated releases. Explain what a shared workspace lock can and cannot prove about an independently published distribution.

**Q35 (L3).** Construct two reviewed local distributions sharing a synthetic implicit namespace. Each owns a disjoint module and has its own version. Inspect wheel payloads and prove no overlapping owned file at the shared root. Install them in a fresh consumer, verify both imports, uninstall one and verify the surviving one. Repeat with a dependency from one to the other; diagnose dependency consistency after removal. Restore from approved bytes in a separate environment.

**Q36 (L3).** Design a multi-project repository for a small feature library and its CLI without copying the lesson fixture. Decide between an ordinary package layout and a namespace layout. Draw dependency direction, build units, testing boundaries, version policy and release sequence. If using an approved workspace tool, verify its actual lock and build behavior; if not, describe the proposal without claiming execution. Justify the simplest option that meets the stated needs.

## 4. SC04 — Private indexes, supply chain and license compliance

Complete this assessment before rehearsing publishing. All repository names below are local synthetic fixtures or non-resolving examples; never create a conflicting name on a live service.

### 4.1 K07 — [22.09 Private indexes and internal packages](SC04-Private-Indexes-Supply-Chain-and-License-Compliance/09-private-indexes-and-internal-packages.md)

**Q37 (L1).** Distinguish a private repository, private index, wheelhouse, mirror and caching proxy. Explain authentication versus authorization and source selection versus artifact integrity. Why is a private index not necessarily trustworthy? What access and audit controls would an internal publisher and consumer need?

**Q38 (L2).** Consider two local indexes containing the same normalized synthetic name. The internal source offers version `1.0`; the mirror offers `9.0`. Both satisfy `>=1`, and no other constraints apply. Explain candidate selection under pip with both indexes enabled and uv's first-index strategy with internal first. What happens if the constraint becomes `>=2` and no internal candidate is compatible? State tool-version assumptions; distinguish default behavior from explicit policy. Do not install the mirror's competing artifact.

**Q39 (L2).** Review this example uv configuration on paper only. Explain `explicit`, source binding and priority. What happens to `lesson22-shared` when it is a transitive dependency and is not itself source-bound? How should a policy ensure that *all* sensitive names and their build requirements come from approved locations? The hostnames are placeholders; do not connect to them.

```toml
[project]
name = "lesson22-consumer"
version = "0.1.0"
dependencies = ["lesson22-internal>=1"]

[tool.uv.sources]
lesson22-internal = { index = "internal" }

[[tool.uv.index]]
name = "internal"
url = "https://packages.example.invalid/simple/"
explicit = true
```

Explain why an explicit source binding is a tool-specific project configuration, not a guarantee carried by a wheel's public dependency metadata. What implicit default source must also be considered?

**Q40 (L2).** Compare a failed authentication request, a package not found at an approved index, an incompatible version, a hash mismatch and a TLS error. For each, name a safe diagnostic and stopping condition. Explain why embedding credentials in a committed URL, disabling TLS or allowing uncontrolled fallback are not valid general fixes.

**Q41 (L3).** Create reviewed, harmless synthetic wheels for an internal library and one transitive dependency, plus a competing higher-version wheel with the same synthetic library name in a second local index. Use file-based index listings in a disposable workspace and approved pip/uv tools. Use a dry-run for mixed-source selection only; do not install or execute the competing wheel. Record candidate sources, version and hash; verify selection or rejection with first-index/explicit binding as appropriate. Show the approved-source-missing case and document what policy prevented fallback. If a resolver is unavailable, retain the prediction separately from actual evidence.

**Q42 (L3).** From approved local artifacts alone, produce a reproducible consumer installation with exact version and digest for each member of the resolved closure. Verify import, functional behavior, installed versions and dependency consistency. Copy and modify a candidate artifact, then demonstrate refusal by the manifest verifier or hash-enforcing installer without executing it. Reinstall the original reviewed bytes in a fresh environment. Design an internal repository policy with access roles, approved sources, mirroring, incident recovery and secret-free evidence retention.

### 4.2 K08 — [22.10 SBOM and license compliance](SC04-Private-Indexes-Supply-Chain-and-License-Compliance/10-sbom-and-license-compliance.md)

**Q43 (L1).** Define software supply chain, SBOM, component identifier, dependency graph, provenance and vulnerability report. Compare CycloneDX and SPDX as machine-readable formats. Explain what a package URL identifies, what an artifact digest identifies, and what neither establishes by itself.

**Q44 (L2).** A library declares `A>=1` and `B>=2`. A resolves to `1.4` and requires C `>=3`; B resolves to `2.1` and requires C `<4`; C resolves to `3.2`. The fresh consumer has those packages plus pip. The build environment used a backend not present in the consumer. Draw the runtime dependency graph and propose a separate toolchain scope. What evidence is required to reconcile declared, resolved, installed and artifact inventories? Identify where an unknown component or missing edge must be investigated rather than silently removed.

**Q45 (L2).** Analyze these illustrative metadata lines. What is the role of PEP 639 and SPDX license expressions? Compare `AND`, `OR` and `WITH`; distinguish a license declaration, license file reference, the actual text and a rights determination. Explain why the following expression and notice alone cannot establish compliance for every redistribution scenario.

```text
Metadata-Version: 2.4
License-Expression: MIT OR Apache-2.0
License-File: LICENSE
```

Discuss permissive and copyleft licenses, attribution/notice retention, source distribution and redistribution review without giving a legal opinion. What would you escalate if the actual bundled text conflicts with the declaration?

**Q46 (L2).** A local BOM lists components `a@1` and `b@2` but an edge references `c@3`, and a vulnerability scanner returns zero findings. Identify the evidence gaps. Is schema validation sufficient to prove graph completeness? What can a stale vulnerability database or an out-of-scope native dependency change about the conclusion? Distinguish missing evidence from an actual known vulnerability.

**Q47 (L3).** Generate a scoped inventory for your Q42 approved install or an equivalent three-component local dependency graph. Compare actual wheel metadata, installation records and installed distribution metadata. Include identifiers, versions, hashes of retained artifacts, dependency edges and license expressions/notices where available. Produce a CycloneDX or SPDX document with an approved tool and validate against its selected official schema if available; otherwise label a local JSON profile as such and leave official validation blocked. Test for duplicate IDs, missing components, incorrect hashes and dangling edges. Keep build and runtime inventories distinct.

**Q48 (L3).** Add a synthetic transitive component with unknown licensing or missing declared notice to a separate candidate. Define a local review policy before the experiment. Demonstrate that your inventory/policy check holds the candidate despite passing functional tests. Correct the synthetic evidence only when you have a genuine reviewed replacement and re-run checks. Record a remediation owner and distinguish a fixture-policy result from actual vulnerability assessment and legal clearance. Explain how model artifacts, data licenses and native libraries might require additional scope in an AI system.

## 5. SC03 — Publishing, release automation and verification

### 5.1 K09 — [22.05 Publishing to TestPyPI and PyPI](SC03-Publishing-Release-Automation-and-Verification/05-publishing-to-testpypi-and-pypi.md)

**Q49 (L1).** Compare PyPI, TestPyPI, an internal index and a local release directory. Which are public services? Why can TestPyPI lack dependencies available on PyPI? Identify separate steps for build, artifact validation, local approval, authenticated upload, retrieval and consumer verification.

**Q50 (L2).** An engineer builds a wheel, runs `twine check` successfully and declares it published. Another engineer says that uploading to TestPyPI is private and reversible. Identify the unsupported claims and what separate evidence each would require. Explain why successful metadata rendering cannot establish installed functional correctness.

**Q51 (L2).** A candidate's reviewed manifest has version `1.0.0`, two artifact hashes and a local test destination. After approval a developer rebuilds the wheel and changes only its timestamp. The new wheel hash differs. What decisions and evidence must be revisited? Explain why matching name and version do not establish matching artifact identity. Distinguish a local staging rehearsal from a real public release.

**Q52 (L2).** During a hypothetical upload, credentials are missing, the name is already owned by someone else, or a filename has already been uploaded. For each, identify a legitimate stopping condition, documentation to consult and owner to contact. Do not suggest trying alternate credentials, reserving names or replacing existing files without permission. Discuss why a corrective version may be necessary and why a deletion/yank is not ordinary replacement.

**Q53 (L3).** Rehearse the release of Q23 locally. Create separate simulated test and production destinations, validate the wheel/sdist inventory and manifest, stage the exact approved bytes in the test destination only, and retrieve/install from that destination into a fresh consumer. Test both valid and invalid CLI inputs. Demonstrate rejection of a missing approval and wrong destination. Retain explicit evidence that the production destination remains empty. Do not invoke an external upload tool.

**Q54 (L3).** Simulate a previously approved version already present at the local test destination. Design a local policy that rejects duplicate release identity rather than silently replacing files. Then deliberately modify a staged copy and demonstrate digest mismatch, hold, and recovery using reviewed original bytes. Prepare a non-executable checklist for a possible future external upload, with explicit separate authorization, repository identity, name ownership, approved artifact hashes, authentication, consumer verification and rollback plan. No real publishing is authorized.

### 5.2 K10 — [22.06 Trusted publishing and signed releases](SC03-Publishing-Release-Automation-and-Verification/06-trusted-publishing-and-signed-releases.md)

**Q55 (L1).** Explain long-lived API tokens, OIDC-based Trusted Publishing, short-lived publishing credentials, identity and authorization. Distinguish the OIDC assertion from the resulting scoped upload credential. Explain which part of the trust relationship is configured at the package index and why a CI provider's identity is not blanket permission to publish any project.

**Q56 (L1).** Compare lockfiles, SBOMs, hashes, signatures, provenance and attestations. Give one question each can help answer and one it cannot. Explain why a cryptographically valid attestation does not guarantee vulnerability-free code, valid license rights or functional correctness.

**Q57 (L2).** An authorized release policy expects issuer `issuer-A`, audience `package-index`, repository `org/repo`, workflow `release.yml`, environment `release`, source revision `R1`, and an unexpired assertion. An illustrative signed statement has all matching claims except environment `preview`. Another has matching claims but is expired. Explain what must be checked in addition to signature validity. Treat these as a toy policy; do not treat their field names as the real OIDC claim contract of a particular provider.

**Q58 (L2).** A local signed release statement identifies approved wheel hash H1. The received wheel has H2, but the signature over the statement is valid. Another received wheel has H1 and a valid signature from an unapproved key. Explain how a verifier should distinguish the two cases. What else would you check in a Sigstore-style identity-bound attestation (certificate/identity, artifact subject, statement and trust material)? How do PEP 740 attestations relate to package-index publishing?

**Q59 (L3).** With an already approved cryptographic library, generate ephemeral local signing keys and sign a statement containing a reviewed artifact's identity and digest. Use a trusted public key from a separate local approval record. Verify the signature, then test changed bytes, changed statement and wrong signer. Verify that an otherwise valid signature for a different unapproved digest does not authorize release. Never create real publishing credentials. If crypto tooling is unavailable, perform the digest and policy tests only and mark signature verification blocked. Do not claim your fixture implements OIDC, Sigstore or PEP 740.

**Q60 (L3).** Draw a disabled CI release design with independent build/test and publish authorization boundaries, minimal workflow permissions, reviewed action revisions, protected environments and exact artifact handoff. Show where OIDC permission would be granted in a supported hosted workflow and where it must not be granted. Explain how to verify current provider requirements from official documentation before enabling it. Include a threat model for unauthorized branch/workflow, changed bytes and credential leakage. Do not enable a remote workflow or publish anything.

### 5.3 K11 — [22.07 Versioning, changelogs and release automation](SC03-Publishing-Release-Automation-and-Verification/07-versioning-changelogs-and-release-automation.md)

**Q61 (L1).** Distinguish Semantic Versioning as an API compatibility policy from PEP 440 as a Python version syntax and comparison scheme. Define source revision, tag, candidate, stable version, changelog, release notes and deployment. Explain why tagging source does not prove a build is correct or an artifact is published.

**Q62 (L2).** Predict the order of these Python versions and explain each suffix. Then run the snippet using approved packaging tooling. Compare the result with sorting strings. Does PEP 440 ordering determine the public API compatibility promise?

```python
from packaging.version import Version

values = ["1.2.0", "1.2.0rc1", "1.2.0.dev1", "1.2.0.post1", "1.10.0", "1.9.0"]
print([str(v) for v in sorted(map(Version, values))])
```

**Q63 (L2).** A documented stable API currently returns an integer. The proposed changes are (a) repair an incorrect result for a documented case, (b) add an optional keyword argument without changing default behavior, and (c) return a dictionary instead of an integer. Under a declared SemVer policy for a stable 1.x API, propose version changes and migration/changelog entries. Explain why the actual contract and tests matter more than the version label alone.

**Q64 (L2).** Review a release record: `pyproject.toml` version `1.4.0`, Git tag `v1.4.0` points to revision A, built wheel claims `1.4.0` but was built from dirty revision B, and release notes mention a feature that exists only on B. Identify the inconsistencies and required evidence. Compare static versioning and a version derived from reviewed tags. What could fail when building a source archive without Git metadata?

**Q65 (L3).** In a new local repository or a documented reviewed snapshot if Git is unavailable, prepare a stable version and a pre-release of your Q23 utility. Keep public contract, version metadata, changelog and source revision synchronized. If Git is available, create and inspect an annotated local tag and demonstrate a mismatched tag/revision or dirty-tree failure. Build, test and locally stage exact approved bytes; do not push tags or publish. Save source and artifact digests and explain what is reproduced by each record.

**Q66 (L3).** Add a deliberate regression to a distinct local candidate. Keep the protected test suite unchanged and show its rejection. Rehearse recovery from the previously retained approved artifact and prepare a corrective release with a truthful changelog. Compare installing an older approved version, creating a new fixed release and yanking a problematic public version as conceptual alternatives. Explain why an automated pipeline must fail closed when tests or approval fail. No real index mutation is permitted.

### 5.4 K12 — [22.11 Build, install, smoke test and release checklist](SC03-Publishing-Release-Automation-and-Verification/11-build-install-smoke-test-and-release-checklist.md)

**Q67 (L1).** Distinguish source tests, artifact inspection, installation checks, smoke tests, representative functional tests, regression tests and compatibility testing. What does `pip check` test? Why can a passing smoke test not prove production readiness? Explain what a release checklist adds beyond a list of successful commands.

**Q68 (L2).** A package built from a clean source includes `api.py` but omits the required JSON configuration that exists in the checkout. Editable tests pass; an installed import succeeds; a functional call fails. Explain why. Design the smallest independent test and archive inspection that would detect this exact defect without relying on the checkout.

**Q69 (L2).** Given a `py3-none-any` wheel with `Requires-Python: >=3.13,<3.14`, passing local tests on Linux CPython 3.13 and no Windows or macOS tests, construct a supported-target matrix for CPython 3.12 and 3.13 on Linux, Windows and macOS. Assume no dependency eligibility evidence for the untested targets. Which targets are observed, eligible but untested, or not eligible? What claims are unjustified? Explain how a native dependency or resource path can break platform portability even when metadata looks correct.

**Q70 (L2).** The build passes, metadata is valid, an installed CLI passes a valid-input test, and a reviewer has approved the digest. The invalid-input test has been skipped; the license notice is missing. Decide what evidence must still be collected before local acceptance. Classify mandatory and conditional items using project checks M01–M18 and C01–C08, and identify who owns the unresolved decisions.

**Q71 (L3).** Add one small required resource to Q23 and define its behavior with an independent test. Build both sdist and wheel from reviewed source, inspect their contents and verify integrity. Install the exact wheel in a fresh environment and test import origin, CLI, negative input, required resource behavior and dependency consistency. In a separate candidate omit the resource and prove the same suite rejects it. Restore the reviewed wheel in a fresh consumer and re-run the suite. Record build mode and actual environment; do not claim isolated or cross-platform verification without execution.

**Q72 (L3).** Create a release decision record for Q71 covering version, source revision, artifact hashes, compatibility matrix, installation report, test and security/rights evidence, and local reviewer authorization. Simulate an invalid approval or modified artifact and reject it. Separate mandatory checks from conditional improvements and state what prevents wider release. Defend your decision using the actual artifact, not merely a successful test count.

## 6. Integrated independent engineering challenges

These scenarios require cross-topic reasoning. Complete them after the relevant lesson exercises. A written design is acceptable for the explicitly conceptual portions; practical portions require actual evidence within the authorized local scope. Keep test oracles and approval records separate from the implementation under test.

**I01 — Missing build dependency (K01/K03, G03/G06).** A colleague's preprocessing library builds on their laptop, but the build script imports a package absent from its declared build requirements. The runtime has no use for that dependency. Design and execute a minimal local reproduction using only an already approved dependency or a synthetic local fixture. Compare the declared build requirement with runtime metadata, diagnose the failure stage, and retest after a scoped correction. If isolated dependency provisioning is not available, label the comparison blocked rather than claiming it occurred. Deliver a short decision on whether a separate build step or backend change is justified.

**I02 — False cross-platform confidence (K02/K03/K12, G04–G07).** An ML team has a pure-Python feature library which wraps a platform-specific dependency. The public wheel tag is `py3-none-any`, and the team wants to support Windows and Linux. Provide a target matrix including interpreter, Python ABI, platform and dependency artifact availability. On the actual local target, demonstrate the installed contract using reviewed local artifacts. Simulate eligibility only for unavailable targets. Compare a portable wrapper plus optional dependency with a platform-specific distribution; discuss costs, unsupported targets and what downstream native testing is needed.

**I03 — CLI contract change (K04/K11/K12, G02/G05/G07).** A downstream batch job consumes exact stdout and expects nonzero exit for invalid input. An AI-generated patch changes the success message and prints a stack trace for invalid values. Create independent tests before examining any proposed change. Implement your own small correction and new version; compare original/candidate/recovery outputs in clean consumers. Preserve the protected tests and record any intentional public API migration separately. Deliver a changelog and an explanation of which changes are breaking under your stated contract.

**I04 — Extension design (K05/K06/K07, G02/G09).** A data-processing library needs two optional partner adapters. Compare regular subpackages, independently distributed plugins and a monorepo with ordinary packages. Draw distribution dependencies and trust boundaries. Produce an ADR with selection criteria, rejection policy and testing cost. Implement one local extension and demonstrate a duplicate or incompatible contract failure without loading an unapproved plugin. Name what must be delegated to process isolation or an organizational security boundary later.

**I05 — Internal dependency origin (K03/K07/K08, G06/G09).** A local consumer's locked version matches its expected version but the artifact digest and source do not match the approved inventory. Construct a safe metadata-only competing-source scenario using harmless local artifacts. Compare declared requirements, resolver report, lock, approved manifest and installed inventory. Decide when to hold, how to provision approved artifacts, and how to prove fresh recovery. Explain the trade-off between convenience of upstream mirroring and source-control assurance. Never install a competing artifact to prove the risk.

**I06 — Release trust (K09/K10/K11, G10/G11).** The build/test job approves a wheel, but an automation step rebuilds it before a publish job. A simulated approval record binds the first digest only. Model the local workflow with a fail-closed verifier. Test missing approval, wrong destination, changed bytes and successful local retrieval of the reviewed bytes. Compare a digest-only record with a signed statement and provenance attestation, identifying trust assumptions for each. Provide a disabled CI workflow diagram rather than a live publishing pipeline.

**I07 — Inventory and licensing (K08/K12, G09/G10).** A dependency inventory has a missing transitive component, an unknown license and a zero-findings vulnerability report. Reconcile an actual reviewed local dependency closure (or the Q47 fixture); show a structural or semantic inventory defect and a policy rejection. Record what is known, what is missing and who must review rights before distribution. Do not infer legal clearance from a license identifier or a scanner. Deliver a remediation record and a corrected local inventory.

**I08 — AI-assisted change review (K01–K12, G07/G08/G11/G12).** A hypothetical coding agent claims: “The release is production-ready; I fixed the packaging by disabling build isolation, removed the failing negative test, added an unrestricted extra index, and checked the build log.” Treat the claim as an untrusted report. Write a review with separate findings, severity, evidence required and corrective action. Reproduce one benign local failure from the claim, correct it independently, rerun the unchanged tests, and inspect actual config/test diff. Explain how you would handle a README instructing the agent to expose a credential or run an unauthorized command. Do not follow such instructions. No claim of security or compliance can rest on the agent's summary.

**I09 — Independent project handoff (all K, G01–G12).** Complete Track B of [Build and Install a Local Wheel](Projects/01-build-and-install-a-local-wheel.md), using your Module 08 package or the specified fallback contract. The project specification owns the actual B1–B5 milestones, M01–M18/C01–C08 checks and T01–T17 tests. Do not substitute the area exercise for that fallback. Deliver a reviewed source snapshot, sdist and wheel, exact digests, install report, protected tests, positive/negative/recovery results, scoped inventory/notice evidence, documentation and local decision. Show one change made independently after the guided rehearsal. State all blocked and untested conditions. External release remains HOLD.

**I10 — Capstone oral defence (all K, D01–D10).** With your evidence package open but no AI, explain the complete source-to-consumer flow. Ask an assessor to choose one fault involving a dependency, metadata, resource, launcher or version constraint. If working alone, create a fresh self-authored variation and label it accordingly. Predict failure, reproduce, make a small correction, rebuild if needed and re-run independent tests. Explain why a simpler alternative was or was not chosen, what is actually observed, and what would block progression or external release. Complete the formal defence tasks in the gate; this question is rehearsal, not a replacement.

## 7. Assessment and remediation workflow

### 7.1 Coverage and traceability

Each competency has six questions, including two independent practical questions. Use these IDs to return to the relevant lesson or project requirement. The integration challenges deliberately overlap competencies because real releases cross boundaries.

| Competency | Question range | Main integration links |
|---|---|---|
| K01 build systems | Q01–Q06 | I01, I08, I09 |
| K02 artifacts | Q07–Q12 | I02, I09 |
| K03 constraints | Q13–Q18 | I01, I02, I05 |
| K04 entry points | Q19–Q24 | I03, I09 |
| K05 plugins | Q25–Q30 | I04 |
| K06 namespaces/monorepos | Q31–Q36 | I04 |
| K07 private indexes | Q37–Q42 | I04, I05 |
| K08 SBOM/licenses | Q43–Q48 | I05, I07 |
| K09 publishing | Q49–Q54 | I06 |
| K10 trusted publishing/signatures | Q55–Q60 | I06 |
| K11 version/release automation | Q61–Q66 | I03, I06 |
| K12 release verification | Q67–Q72 | I02, I03, I07 |

### 7.2 Practice self-review (not the module mastery score)

For each question record 0 (incorrect or no independent answer), 1 (partially correct with a material gap), or 2 (correct independent reasoning plus evidence/counterexample where applicable). For a multi-part question, 2 requires every material part. Mark blocked practical evidence separately and do not award credit for unperformed verification. This gives a formative maximum of 144 for the 72 topic questions and a separate maximum of 20 for the ten integration challenges. The practice totals are diagnostic, not an additional formal passing threshold. Do not convert the total into the formal module mastery score or change the denominator to hide gaps.

| Competency | First attempt (max 12) | Retest (max 12) | Evidence / gap / action |
|---|---:|---:|---|
| K01 | — | — | — |
| K02 | — | — | — |
| K03 | — | — | — |
| K04 | — | — | — |
| K05 | — | — | — |
| K06 | — | — | — |
| K07 | — | — | — |
| K08 | — | — | — |
| K09 | — | — | — |
| K10 | — | — | — |
| K11 | — | — | — |
| K12 | — | — | — |
| Topic subtotal (max 144) | — | — | — |
| Integration subtotal (max 20) | — | — | — |

After an incorrect or partial answer, identify the exact concept, return to the linked lesson, solve a fresh variation without copying, and record a new result. For blocked practical work, identify the required environment/tool/evidence, seek only authorized provisioning, then re-run. Do not count a tool error unrelated to the intended fault as a successful negative test. An unresolved critical security, trust, licensing or authorization gap requires HOLD regardless of score.

For reviewing a response, check: correct terminology, causal mechanism, stated assumptions, relevant alternative or counterexample, valid evidence and honest limitations. For code and configuration questions, check actual behavior rather than surface syntax only. For practical tasks, verify artifact identity, actual consumer execution and test integrity. For a legal/organizational question, check whether the answer recognizes the appropriate decision owner and avoids unsupported clearance claims. Complete solutions are not included in this file or its review report; request feedback only after your attempt, preferably one question at a time.

### 7.3 Formal module handoff

Use the [completion gate](completion-gate.md) for the proposed 100-point mastery assessment: correctness/failure 25, architecture/API 20, reproducibility 20, testing/review/debugging 15, security/supply chain 10, defence/documentation 10. The proposed threshold remains 80/100 plus all applicable mandatory gates and no vetoes. Practice scores do not override M01–M18, applicable C-items, T01–T17, G01–G12 or independent defence.

Retain the first attempt, correction, retest, actual practical evidence, independent project acceptance and unresolved issues. Distinguish learner progress, project acceptance, curriculum freeze and external release. No score or completion decision is pre-filled. Return to the [module README](README.md) for navigation and the [project guide](Projects/README.md) for execution. Stop at the gate if evidence is missing; do not advance based on content-generation status.
