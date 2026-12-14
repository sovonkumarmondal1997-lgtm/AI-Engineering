# SBOM and license compliance

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `22-Packaging-Distribution-and-Publishing/`  
**Subcategory:** `SC04-Private-Indexes-Supply-Chain-and-License-Compliance/`  
**Scheduled position:** category 54/77; module 12/18.  
**Teaching baseline:** CPython 3.13; setuptools 82.0.1, pip 25.1.1, packaging 25.0 and jsonschema 4.26.0 for the local laboratory.  
**Scope:** Python distribution inventories, runtime dependency reconciliation, CycloneDX 1.6 and SPDX awareness, license evidence and release review. The exercise uses synthetic local packages only; it does not require publication, corporate credentials, paid services or a vulnerability-feed connection.

## 1. Purpose, prerequisites and learning outcomes

Suppose your team releases a feature-transformation package for a lending model. Its tests pass and its wheel has been approved for internal distribution. A month later, a security team reports an affected dependency version, and a product team asks whether the software can be included in an on-premises distribution to customers. A list of top-level imports cannot answer either question. You need to know which components and versions were actually selected, which bytes were shipped, how they depend on each other, what licenses were declared, and where authoritative evidence is missing. You must also know the boundary between engineering evidence and a legal or security conclusion.

Module 22 has taught you to build, inspect, install and verify distributions. The preceding private-index lesson added source selection and access policy. This lesson adds a **component inventory and compliance-evidence layer** to your release process. You will generate machine-readable evidence for a local product dependency closure, not invent a comprehensive enterprise compliance system. Subsequent disciplines own advanced SRE, deployment security, regulatory programs and ML infrastructure. Module 23 later builds on this evidence when reviewing code and dependencies.

| Prerequisite | Readiness check | Revision if uncertain |
|---|---|---|
| 08.05–06, 08.08, 08.13 | Distinguish declared range, resolved version, installed package, extras and dependency groups. | Draw a three-node dependency graph and inspect a fresh venv. |
| 22.01–02, 22.12 | Explain build/runtime dependencies, wheel metadata and SHA-256. | Inspect a reviewed wheel without executing it. |
| 22.05–07, 22.11 | Explain release identity, source provenance, approval and consumer smoke tests. | Trace a release manifest from candidate to installed bytes. |
| 22.09 and Module 17 security bridge | Explain why a trusted index and a venv do not guarantee safe code. | Revisit source binding, least privilege and hash-pinned installation. |
| C02 Module 14, Module 09 testing | Read JSON, handle files, run subprocesses and design failure tests. | Write a temporary-directory JSON round trip and a negative test. |

After completing this lesson, you should independently:

- Define a software supply chain, SBOM scope, direct/transitive relationships and component identity.
- Explain CycloneDX and SPDX representations without treating either as a vulnerability database or a legal decision engine.
- Trace `pyproject.toml` declarations to wheel metadata, resolver-selected files, installed distributions and a dependency graph.
- Record exact versions, purls, wheel digests, licensing declarations, notices, unknowns and evidence boundaries.
- Interpret PEP 639 metadata and basic SPDX expressions; identify missing or contradictory evidence without guessing a license.
- Build a small inventory, validate its structure, reconcile semantic content, hold a candidate for missing evidence and verify a corrected candidate.
- Explain how vulnerability findings, provenance, attribution, redistribution and authorized review integrate into a release decision.

Study order: theory → predict → run the guided laboratory → inspect the evidence independently → implement a variant → defend the result. Suggested effort: 5–7 hours for the core lesson and guided work, plus independent tasks. Time spent is not proof of mastery.

## 2. Software supply chains from first principles

### 2.1 What is a supply chain?

Software is assembled from many inputs: source code, generated code, libraries, build tools, interpreters, native libraries, configuration, container images and sometimes external models or assets. A software supply chain describes how those inputs are obtained, transformed and delivered. Even a dependency-free Python function may be built using a backend and run on an interpreter supplied by other parties. An inventory must state which of those inputs it covers.

```text
reviewed source + declared requirements + build toolchain
                         |
                         v
              build -> wheel + build evidence
                         |
            approved repository / wheelhouse
                         |
           resolve -> exact files and versions
                         |
                 install -> runtime environment
                         |
        inventory + graph + digest + notice evidence
                         |
        vulnerability / provenance / license reviews
                         |
              authorized release decision
```

A vulnerability can originate in any layer. For example, a wheel could be benign while a native library loaded by it is affected; an altered wheel may have the same name and version as a legitimate wheel; a trustworthy package may be installed in an untrusted build environment. Record these distinctions rather than treating a package name as proof of identity.

### 2.2 Terms and dependency relationships

| Term | Definition | Example |
|---|---|---|
| Component | Identifiable software unit or other in-scope item | Python distribution `c04-sbom-scalar` |
| Distribution artifact | Particular archive of a release | `c04_sbom_scalar-1.0.1-py3-none-any.whl` |
| Direct dependency | Component explicitly required by a selected parent | Feature library requires normalizer |
| Transitive dependency | Component reachable through another dependency | Normalizer requires scalar |
| Dependency closure | Root plus all reachable active requirements for a target | Feature, normalizer, scalar |
| Declared requirement | Name and constraint, optionally with extras/markers | `c04-sbom-scalar>=1,<2` |
| Resolved dependency | Exact selected package version and, if available, file/origin | `1.0.1` wheel from approved wheelhouse |
| Installed distribution | Metadata and files discoverable in the target interpreter | `importlib.metadata` record |
| Provenance | Evidence relating artifacts to origins, inputs or build process | Reviewed source revision and attested build statement |
| License evidence | Declarations, text, notices and review records | `MIT`, bundled `LICENSE`, reviewer decision |

Directness is relative to the root. Scalar is transitive for feature, but direct for normalizer. If two components require scalar, the graph may contain two edges into one node. Counting import statements is not enough: packages may have optional dependencies, import dynamic plugins, or include vendored software.

```text
feature 1.0.0
  | Requires-Dist: normalizer>=1,<2
  v
normalizer 1.0.0
  | Requires-Dist: scalar>=1,<2
  v
scalar 1.0.1
```

A real dependency graph need not be a tree or even acyclic. A traversal uses a visited set to avoid repeatedly walking shared nodes or looping on cycles. With adjacency lists and a set, traversal is O(V+E) time and O(V) auxiliary space, excluding parsing, sorting and artifact hashing. A digest over an artifact of B bytes costs O(B) time; production code should stream chunks to bound memory. Our lab intentionally limits artifact sizes before reading them.

### 2.3 Four inventories, four different questions

| Inventory | What it answers | What it can miss |
|---|---|---|
| Source/declaration | What does this project intend to require? | Exact resolved versions and hidden/vendored inputs |
| Resolved dependency set | What did the resolver select for a target? | Runtime changes after resolution, undeclared components |
| Installed runtime | What is discoverable in this environment now? | Original wheel bytes, native OS assets, inactive target variants |
| Build/toolchain | Which tools and materials produced an artifact? | Components used later during operation |

A lockfile is valuable input, but an application may never have installed its contents. A `pip freeze` snapshot records versions, not necessarily dependency edges, wheel provenance or original license text. An environment with pip, a debugger and test dependencies is not automatically the shipped runtime. Include all appropriate components in scope; if you exclude provisioning tools from a *product* BOM, document those exclusions and retain a separate environment or build inventory. Never silently filter unexpected packages simply to obtain a match.

## 3. Software Bills of Materials (SBOMs)

### 3.1 What an SBOM is and why it matters

A Software Bill of Materials is structured information about components and their relationships in a defined product, artifact, environment or lifecycle. Think of an engineering bill of materials for a machine: it tells you what parts it contains, not whether it is guaranteed safe, legal or fit for every purpose. A useful SBOM provides enough precision to match a component against advisories, identify upgrade paths, understand licensing evidence and trace what a customer or service received.

At minimum for our local product profile, collect a root identity, exact component versions, relationship graph, creation timestamp, format/version and documented scope. Include artifact hashes and licensing evidence when available; capture producer, tooling, supplier, completeness and provenance when the workflow can substantiate them. Unknown supplier must remain unknown. A field can be optional under the format but mandatory under a particular organizational policy or contract; identify the applicable policy rather than calling every desirable field a universal standard.

### 3.2 Identity: why version alone is not enough

Python import names and distribution names can differ. Normalize the distribution name using packaging rules. For a simple Python ecosystem identity use a package URL (purl) such as `pkg:pypi/c04-sbom-scalar@1.0.1`. Here `pypi` is an ecosystem type; this does not mean the synthetic package is hosted on public PyPI. Two files with the same name/version may target different platforms or contain different content. Retain the archive filename, digest and approved origin alongside purl. Use a standards-compliant purl library for general inputs (encoding, normalized versions, qualifiers and special characters); the lab constructs purls only for restricted simple fixture values.

A `bom-ref` is an identifier local to a CycloneDX document; using a purl as that reference is a convenient choice here, not a universal requirement. Multiple artifacts for one version may require different references to avoid identity collapse. The SPDX document namespace and SPDX element IDs serve different document-level identity functions. Do not join SBOM data merely on an import string.

### 3.3 Inventory versus assurance

| Evidence | Answers | Does not establish |
|---|---|---|
| SBOM | What is in declared scope? | That all components are safe or legally cleared |
| SHA-256 manifest | Do bytes match expected digest? | Who produced or approved those bytes |
| Signature/attestation | Was a statement signed by a verified identity under a policy? | That the statement is complete or code has no defects |
| Vulnerability report | What known findings match scanned components? | Absence of unknown vulnerabilities or exploitation |
| License report | What license indications and files were found? | Final legal obligations for your use and distribution |
| Release decision | Has the applicable authorized policy been satisfied? | A permanent guarantee after new advisories emerge |

A high-quality SBOM enables later review and is not a replacement for it. An accurate inventory can correctly report a dangerous component; inaccurate inventories may produce apparently clean vulnerability reports. Schema validity only confirms a structural contract. It does not guarantee that a listed component exists or that a missing edge is harmless.

## 4. CycloneDX and SPDX formats

### 4.1 CycloneDX representation

CycloneDX describes BOM metadata, components, dependencies and additional supply-chain data. Choose a specific schema version compatible with both the generator and the consuming tools; the lesson uses 1.6, not a claim that it is the newest version. JSON is convenient for Python and CI. XML and other supported encodings exist. The root product can appear under `metadata.component`; other components appear in `components`; references connect them in `dependencies`.

The following is a **field illustration**, not a complete delivered SBOM (digest placeholder omitted). It shows how a relationship points from a dependent to the dependency:

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "version": 1,
  "metadata": {
    "component": {
      "type": "library",
      "name": "c04-sbom-feature",
      "version": "1.0.0",
      "bom-ref": "feature"
    }
  },
  "components": [
    {
      "type": "library",
      "name": "c04-sbom-normalizer",
      "version": "1.0.0",
      "bom-ref": "normalizer",
      "purl": "pkg:pypi/c04-sbom-normalizer@1.0.0",
      "licenses": [{"expression": "MIT"}]
    }
  ],
  "dependencies": [
    {"ref": "feature", "dependsOn": ["normalizer"]}
  ]
}
```

The real normalizer also needs scalar. That absence makes the illustration incomplete for our actual product. The lab emits all three nodes and an explicit empty `dependsOn` list for the leaf. In an actual BOM, absent relationship information can mean unknown; it should not automatically be interpreted as a confirmed zero dependencies. A component's hash in the lab describes the entire retained wheel archive, not a hash of its installed directory or a digest of the `RECORD` text. The BOM's own document digest is separate from these component digests. Unknown license data is omitted from the CycloneDX component and explicitly recorded as `null` and a finding in the sidecar inventory/decision; no fabricated license is used.

### 4.2 SPDX representation

SPDX is a standard for describing software and other supply-chain information, including licensing. It also maintains the SPDX License List and expression syntax. A commonly encountered SPDX 2.3-family document represents packages using `SPDXID`, `name`, `versionInfo`, `checksums`, `licenseDeclared`, `licenseConcluded`, `externalRefs`, and graph relationships. The document has its own identity, namespace and creation information. Newer SPDX 3-family specifications use a different model; do not simply change a version string on a 2.3 JSON file.

Illustrative SPDX 2.3 relationship fragment (not a full document):

```json
{
  "relationships": [
    {
      "spdxElementId": "SPDXRef-Feature",
      "relationshipType": "DEPENDS_ON",
      "relatedSpdxElement": "SPDXRef-Normalizer"
    }
  ]
}
```

`licenseDeclared` reflects the package's declared licensing information; `licenseConcluded` is the document creator's conclusion based on analysis, not automatically the same. In applicable SPDX 2.3 fields, `NOASSERTION` records that no assertion was made; `NONE` conveys a different assertion and is not a convenient replacement for missing data. Read the field-specific rules and use the appropriate value. Do not paste `NOASSERTION` into Python's `License-Expression` metadata as though it were a license identifier.

### 4.3 Selecting a format and validating a document

| Decision | CycloneDX example | SPDX example |
|---|---|---|
| Data exchange | `components`, `dependencies` | Package elements and typed relationships |
| Document version | `specVersion: 1.6` | `spdxVersion: SPDX-2.3` for the 2.3 model |
| License detail | License identifier or expression depending on representation | Declared vs concluded and extracted licensing information |
| Typical integration | Dependency inventory, security workflows | License exchange and component traceability |

Both can serve several use cases. The right choice depends on a customer requirement, existing tooling, fields needed and supported versions. Conversion can lose information; validate converted documents and compare graph and license semantics. Do not assume a format conversion is perfectly reversible.

Perform validation at three layers:

1. **Parse and official schema validation:** correct JSON, required fields, valid types, and the intended specification version. Use an approved official-schema validator or compatible generator, with its schema dependencies available offline where needed.
2. **Semantic reconciliation:** unique references, complete expected node and edge sets, exact version and digest matches, licenses and notices tied to actual files. Reject dangling edges, duplicates and scope drift even if the official schema accepts them.
3. **Policy review:** the evidence matches release requirements, unknowns are dispositioned by authorized reviewers, and separate security/redistribution decisions exist.

The required local lab validates a deliberately restricted JSON Schema profile using `jsonschema` and verifies graph semantics. It is **not** the official CycloneDX schema. The lab emits a CycloneDX 1.6-shaped candidate. Full specification validation is a separate step requiring approved tooling; do not label the candidate fully compliant until that step is evidenced. Schema validation cannot prove the validity of every external identifier or the truth of a license statement.

## 5. Software licenses from first principles

### 5.1 License, copyright, permission and obligation

Software can be protected by copyright and other rights. A license specifies terms under which rights are granted. Access to a Git repository or an artifact is not equivalent to permission to redistribute or sublicense it. A package that is free of charge can still have obligations. Open-source licensing is not the same as unrestricted public-domain use. If no license is available, do not assume a permissive grant; seek authoritative clarification before making a use or redistribution decision.

A **permissive license** generally grants broad use, modification and redistribution rights with specified conditions. A **copyleft license** can require covered modifications or combinations to be distributed under particular terms in applicable circumstances. These are families, not interchangeable legal rules. For example, MIT commonly requires preservation of its copyright and permission notice in copies or substantial portions. Apache-2.0 contains its own notice, change and patent-related provisions; whether a NOTICE file must accompany a particular distribution depends on its actual terms and contents. GPL and AGPL licenses have different triggers, including distribution/conveying and, for certain modified AGPL programs, remote network interaction. LGPL can contain special terms for combined works. Review the exact version and facts; importing a library or putting it in a container alone is not enough to determine every obligation.

| Family or example | Engineering question to investigate | Do not infer |
|---|---|---|
| MIT/BSD variants | Which copyright and license notices need to be retained? | All permissive licenses have identical terms. |
| Apache-2.0 | What license, NOTICE, change notices and patent-related terms apply? | A name-only SBOM satisfies those terms. |
| GPL-3.0-only | Are you conveying covered software or a covered combined work? | Every Python import automatically produces a particular legal result. |
| AGPL-3.0-only | Do network-use provisions apply to a modified covered program? | All SaaS using any AGPL component has exactly the same obligations. |
| Proprietary/internal/custom | Is there a contract granting your intended use? | Internal access implies a right to ship to customers. |
| Unknown | Where can an authorized reviewer obtain reliable evidence? | No metadata means no conditions. |

This is engineering education, not a legal determination. Consult an authorized licensing/compliance or legal reviewer for ambiguous terms, distribution context, combinations, exceptions and contracts. The exercise's simple MIT-only policy is a classroom decision, not a universal license acceptability list.

### 5.2 SPDX expressions: read the operators accurately

An SPDX license identifier names a license from a recognized list. An expression conveys how licenses or exceptions relate. The following examples describe syntax, not a recommendation that any actual product choose those licenses.

| Expression | Meaning |
|---|---|
| `MIT` | Single recognized identifier |
| `MIT OR Apache-2.0` | Alternative licensing options indicated by the author |
| `MIT AND BSD-3-Clause` | Both sets of terms are indicated as applicable |
| `(MIT OR Apache-2.0) AND BSD-3-Clause` | Parentheses group alternatives before the conjunction |
| `GPL-2.0-only WITH Classpath-exception-2.0` | A particular license paired with a recognized exception |
| `GPL-3.0-or-later` | License version 3 or a later version as indicated by its terms |
| `LicenseRef-CompanyInternal` | Reference to a custom license; obtain actual text and terms |

Do not reduce an `AND` to one convenient identifier. For an `OR`, document the authorized choice and the evidence supporting it; the string alone is not proof of a valid grant or a selected license path. Use canonical expression parsing instead of searching for substrings such as `MIT` (which could occur inside a complex expression). The PyPA `packaging.licenses.canonicalize_license_expression` helper normalizes and validates supported syntax and identifiers using its bundled SPDX data. A successful parse does not establish legal accuracy; its license list version can lag new identifiers. Handle invalid and unsupported expressions explicitly rather than silently replacing them.

### 5.3 License declarations versus observed content

A project can declare a license that does not cover every bundled file. A copied code snippet, font, model tokenizer or generated asset can have separate attribution or restrictions. An author may have made an inaccurate declaration. A text-scanning tool may find license-like wording in a README that is not applicable to the code, or miss text in a binary. Maintain declared, detected and reviewed/concluded information separately. For unknown evidence, record the artifact, issue, owner and action rather than inventing a conclusion.

## 6. Python licensing metadata and artifact inspection

### 6.1 PEP 639 and standardized metadata

PEP 639 introduced a more precise approach to license declarations and files in Python packaging, reflected in Core Metadata 2.4 and the maintained PyPA specifications. For supported build backends, use the SPDX expression string under `[project]` and `license-files` paths/patterns when appropriate. They are not build-system requirements or runtime dependencies.

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-sbom-scalar"
version = "1.0.1"
requires-python = ">=3.13,<3.14"
dependencies = []
license = "MIT"
license-files = ["LICENSE"]

[tool.setuptools.packages.find]
where = ["src"]
```

For the synthetic fixture, a `LICENSE` file with the MIT terms is created at the project root. The exact build backend version is a reproducible teaching input, not a universal minimum. The narrow Python bound is a deliberately restricted laboratory profile; it is not proof that a pure Python package cannot run elsewhere. A real supported-version policy follows tested compatibility.

In the built wheel, inspect the distribution's metadata directory. The relevant entries are `METADATA` and `licenses/LICENSE` under the `.dist-info` directory. With applicable metadata version and `License-File` entries, the referenced license files belong under that licenses directory with their relative paths. Typical relevant metadata fields:

```text
Metadata-Version: 2.4
Name: c04-sbom-scalar
Version: 1.0.1
Requires-Python: <3.14,>=3.13
License-Expression: MIT
License-File: LICENSE
```

A backend may emit a later metadata version and reorder constraints. Compare requirements semantically, not by raw textual order. The older `License` field, license classifiers and old table-style project license declarations are legacy/deprecated approaches; older packages can still contain these. Do not automatically infer a precise SPDX expression from vague free text or a classifier. Modern metadata is helpful, not proof that the declaration is correct. For an sdist, inspect its packaged license files and `PKG-INFO` as a separate artifact; this lab builds wheels only. The wheel's license expression describes that distribution archive, not necessarily all versions or all files in the upstream repository.

### 6.2 A practical notice review procedure

1. Retrieve the reviewed artifact by exact identity and digest from an approved origin.
2. Read metadata without importing package code. Record `Name`, `Version`, `Metadata-Version`, `Requires-Dist`, `License-Expression`, `License-File`, legacy clues and unknowns as appropriate.
3. Locate each declared notice in the archive without extracting untrusted paths. Check actual contents and compare to authoritative license texts and relevant upstream sources; check bundled or vendored material separately.
4. Reconcile with installed metadata and actual license payload where applicable. Record original and observed hashes. A hash match only confirms bytes are equal to the expected evidence, not that they meet every legal requirement.
5. Determine the intended distribution context (internal use, customer delivery, hosted service, modification, redistribution of binaries/source) and send unclear cases to the authorized reviewer.
6. Preserve required attribution and source-offer or notice material according to the approved decision; verify packaging and delivery, not merely the source repository.

A project that receives a license declaration from upstream cannot simply change that declaration to satisfy a release gate. The corrected synthetic scalar version in our lab represents an author-issued new package with an actual license file, not permission to relabel third-party code yourself. If an upstream license is missing, hold, seek clarification, choose a properly licensed alternative, or obtain an appropriate grant. Preserve history and use a new immutable release version rather than overwriting approved bytes.

## 7. Compliance workflow, vulnerability awareness and laboratory preflight

### 7.1 Evidence-driven release review

```text
Scope & target -> dependency selection -> build and verify -> inventory
 -> reconcile inventory to exact artifacts/installed files
 -> license review + notice collection + vulnerability assessment
 -> authorized decision (approve / hold / reject / scoped exception)
 -> retain evidence with release -> monitor and update findings
```

A small project can perform this manually for a few dependencies. A large project benefits from automated inventory generation, schema validation, policy and advisory matching, ticket creation and artifact promotion. Automate repetitive checks and preserve human decision ownership for legal ambiguity, exceptions and risk acceptance. A security reviewer needs advisory details and applicability; a legal reviewer needs actual text, provenance and usage context; a release approver needs verifiable scope and artifacts. Do not make a boolean `compliant=true` from an automated scan alone.

| Evidence gate | Mandatory for this exercise | Additional production decision |
|---|---|---|
| Artifact origin and digest | Exact local synthetic files, hash-pinned install and retained copies | Attested provenance and approved trusted source |
| Runtime inventory | Exact three-component closure, explicit graph and scoped exclusions | Per-platform/extra runtime SBOM, native components and build/toolchain BOM |
| Structure | Local profile + semantic validation | Official schema validation and receiving-system compatibility |
| License evidence | Unknown holds; known MIT fixture notice hashes agree | Authorized review of actual texts, terms, attribution and intended redistribution |
| Vulnerability status | Explicitly `not run`; no clean claim | Approved scan and risk/exception review with fresh database |
| Release decision | Only fixture policy PASS or HOLD | Authorized external release decision, documented ownership |

### 7.2 Vulnerability-scanning awareness

A scanner matches package identifiers and versions against an advisory database. A finding may contain advisory IDs (for example, CVE or ecosystem-specific identifiers), affected version ranges, severity, fixes and links. It can identify a transitive dependency even when it is never imported directly by the root. Review whether the vulnerable functionality is present/reachable, affected platform, available fixes and mitigation. A vulnerability report is time-sensitive; record data source, retrieval timestamp, scanner version, exclusions and errors. A zero-finding report means no matching findings in that scan's scope and database, not zero risk. False negatives can result from incomplete inventories, vendored code, unknown vulnerabilities, wrong purl/versions or missing advisories. False positives and applicability differences need investigation. Scan execution failure is not a clean result.

`pip-audit` is a Python-focused tool for known vulnerabilities. It does not establish that a package is free from malicious code, and Python dependency scanning does not inventory every operating-system or GPU library. Use it only on approved targets with permission to query its advisory service. Private names and versions may be sensitive, so use approved internal services or approved offline databases when policy requires. Do not upload the lab BOM or real company BOM to a public web service for validation.

Optional commands, to run only with reviewed tools and explicitly approved data/network policy:

```bash
# Validate a candidate with the official-format tool (locally installed binary).
cyclonedx validate --input-file evidence/corrected.cdx.json --input-format json --input-version v1_6 --fail-on-errors
# Generate an environment BOM from a retained approved consumer interpreter.
cyclonedx-py environment /absolute/path/to/consumer/bin/python --spec-version 1.6 --output-format JSON --output-file generated.cdx.json
# Audit a fully pinned reviewed requirements file, avoiding dependency resolution.
pip-audit --no-deps -r reviewed-requirements.txt --format json
```

Check each installed tool's `--help` and record its version; commands above refer to documented interfaces, not a requirement to install them during the offline lab. The audited requirements file must be complete and pinned for the no-deps mode; a real scan may access its configured service even with no dependency resolution. Do not run the audit against the fabricated package names: they are local fixtures, not public ecosystem releases. The generator command requires a retained consumer environment from an independently created variant (the guided runner cleans its consumers). On Windows use the environment's `Scripts/python.exe` path instead. Tool-generated environment BOMs may include provisioning tools such as pip and lack wheel digests or authoritative license conclusions. Compare the scope, do not expect exact equality by default. Record official validator output separately; if unavailable, mark that check blocked, not passed.

### 7.3 Safe local setup

Use a disposable low-privilege environment outside any real project, with at least 100 MB of free disk space (allow more for a preprovisioned tool environment) and a few minutes. No GPU, cloud or real service is needed. Pre-provision CPython 3.13 with pip 25.1.1, setuptools 82.0.1, packaging 25.0 and jsonschema 4.26.0 plus the latter's complete dependencies from approved local files. The version checks are strict for reproducibility of this specimen. Do not blindly install unreviewed or obsolete versions on a production machine. If unavailable, record a provisioning blocker or prepare an independently reviewed equivalent version and revalidate the lab. Do not weaken the checks merely to get a success message.

For an already created venv, use its interpreter directly. Example commands (POSIX; adapt path to `Scripts/python.exe` on Windows):

```bash
.venv/bin/python --version
.venv/bin/python -m pip --version
.venv/bin/python -m pip show setuptools packaging jsonschema
.venv/bin/python -m pip check
```

An approved offline wheelhouse and reviewed hash-pinned full tool requirements file can be used for provisioning via `python -m pip install --no-index --find-links /path/to/approved-wheelhouse --only-binary=:all: --require-hashes -r approved-tool-requirements.txt`. These are placeholders for your own reviewed artifacts; the lab does not provide a tool wheelhouse or a universal requirements lock. An isolated build is preferred for many production workflows; the lab instead uses preinstalled, pinned tooling and `--no-build-isolation` to avoid fetching build dependencies. This is not evidence that a fresh isolated build succeeds. No shell interpolation or network publishing is performed. Temporary build files and consumer environments are removed automatically; an explicitly new evidence directory is retained, including synthetic wheels. Never point the lab at a real package source or grant it credentials. Venvs and offline installer flags are not operating-system security sandboxes.

## 8. Guided Practical A — Build and inventory a synthetic dependency closure

**Level:** intermediate. **Purpose:** learn declared versus resolved versus installed evidence and identify a missing transitive license. **Prerequisites:** §§1–7. **Input:** four locally generated wheels covering three distribution names and two scalar versions. **Output:** two independent installation reports, inventories, BOM candidates, policy decisions and retained artifacts. **Non-functional constraints:** bounded fixture size; no publishing; use one new output directory; exact tool versions; no external runtime dependencies. **Contract:** `score(n)` returns `2*n` for nonnegative integers and rejects other inputs with `ValueError`. Both scalar versions implement the same behavior, so functional tests alone cannot distinguish the license gap.

The source packages are generated in a temporary directory:

```text
work/
  c04-sbom-feature-1.0.0/    pyproject.toml, LICENSE, src/c04_sbom_feature/__init__.py
  c04-sbom-normalizer-1.0.0/ pyproject.toml, LICENSE, src/c04_sbom_normalizer/__init__.py
  c04-sbom-scalar-1.0.0/     pyproject.toml, src/c04_sbom_scalar/__init__.py
  c04-sbom-scalar-1.0.1/     pyproject.toml, LICENSE, src/c04_sbom_scalar/__init__.py
  wheels/
  venv-held/
  venv-corrected/
```

Before running, predict the direct dependency of feature, the transitive dependency, which version has no license evidence, and why both builds/installations can succeed. The old version has no license metadata intentionally; it is locally authored for this exercise only. No permission to redistribute an unknown third-party package is implied.

The complete runner below is shared by Practical A–D. Save the entire block as `sbom_lab.py` in a disposable learning directory. Read the functions before running them. The MIT license string is the notice for the synthetic fixture source; preserve it with copies of those licensed fixtures. It is not an assertion that all files in your curriculum or third-party libraries are licensed under MIT. Functional reference for the text: [SPDX MIT License](https://spdx.org/licenses/MIT.html).

```python
"""Offline, synthetic C04 SBOM laboratory; not a production scanner."""
from __future__ import annotations

import copy
from datetime import datetime, timezone
from email import policy
from email.parser import BytesParser
import hashlib
import json
import os
from pathlib import Path, PurePosixPath
import subprocess
import shutil
import tomllib
import sys
import tempfile
import unittest
import uuid
import venv
from zipfile import ZipFile

from jsonschema import Draft7Validator, ValidationError
from packaging.licenses import canonicalize_license_expression, InvalidLicenseExpression
from packaging.requirements import Requirement
from packaging.specifiers import SpecifierSet
from packaging.utils import canonicalize_name
from packaging.version import Version

ROOT = 'c04-sbom-feature'
MID = 'c04-sbom-normalizer'
LEAF = 'c04-sbom-scalar'
MIT = '''MIT License

Copyright (c) 2026 Curriculum Example Authors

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
# A deliberately restricted schema for this lesson, NOT the CycloneDX schema.
COMPONENT_SCHEMA = {
    'type': 'object', 'additionalProperties': False,
    'required': ['type', 'name', 'version', 'bom-ref', 'purl', 'hashes'],
    'properties': {
        'type': {'const': 'library'},
        'name': {'type': 'string', 'minLength': 1},
        'version': {'type': 'string', 'minLength': 1},
        'bom-ref': {'type': 'string', 'minLength': 1},
        'purl': {'type': 'string', 'pattern': '^pkg:pypi/'},
        'hashes': {'type': 'array', 'minItems': 1, 'maxItems': 1, 'items': {
            'type': 'object', 'additionalProperties': False,
            'required': ['alg', 'content'], 'properties': {
                'alg': {'const': 'SHA-256'},
                'content': {'type': 'string', 'pattern': '^[0-9a-f]{64}$'}}}},
        'licenses': {'type': 'array', 'minItems': 1, 'maxItems': 1, 'items': {
            'type': 'object', 'additionalProperties': False,
            'required': ['expression'], 'properties': {
                'expression': {'type': 'string', 'minLength': 1}}}},
    },
}
PROFILE = {
    '$schema': 'http://json-schema.org/draft-07/schema#',
    'type': 'object', 'additionalProperties': False,
    'required': ['bomFormat', 'specVersion', 'serialNumber', 'version',
                 'metadata', 'components', 'dependencies'],
    'properties': {
        'bomFormat': {'const': 'CycloneDX'}, 'specVersion': {'const': '1.6'},
        'serialNumber': {'type': 'string', 'pattern': '^urn:uuid:[0-9a-f-]{36}$'},
        'version': {'type': 'integer', 'minimum': 1},
        'metadata': {'type': 'object', 'additionalProperties': False,
                     'required': ['timestamp', 'component'], 'properties': {
                         'timestamp': {'type': 'string'}, 'component': COMPONENT_SCHEMA}},
        'components': {'type': 'array', 'items': COMPONENT_SCHEMA},
        'dependencies': {'type': 'array', 'items': {
            'type': 'object', 'additionalProperties': False,
            'required': ['ref', 'dependsOn'], 'properties': {
                'ref': {'type': 'string'}, 'dependsOn': {'type': 'array',
                  'uniqueItems': True, 'items': {'type': 'string'}}}}},
    },
}


def require(condition: bool, message: str) -> None:
    if not condition:
        raise ValueError(message)


def sha(path: Path) -> str:
    require(path.stat().st_size <= 2_000_000, 'artifact too large for lab')
    return hashlib.sha256(path.read_bytes()).hexdigest()


def write_json(path: Path, value: object) -> None:
    path.write_text(json.dumps(value, indent=2, sort_keys=True) + '\n', encoding='utf-8')


def run(args: list[str], cwd: Path, env: dict[str, str]) -> str:
    result = subprocess.run(args, cwd=cwd, env=env, text=True,
                            capture_output=True, timeout=90, check=False)
    if result.returncode:
        raise RuntimeError(f'{args[0]} {args[1:3]}: {result.returncode}\n{result.stderr}\n{result.stdout}')
    return result.stdout


def local_env(work: Path) -> dict[str, str]:
    # Avoid inherited installer settings and Python import overrides.
    env = {k: v for k, v in os.environ.items()
           if not k.startswith(('PIP_', 'PYTHON', 'UV_'))}
    env.update(PIP_CONFIG_FILE=os.devnull, PIP_NO_INDEX='1',
               PIP_DISABLE_PIP_VERSION_CHECK='1', PIP_NO_CACHE_DIR='1',
               PYTHONNOUSERSITE='1', HOME=str(work), USERPROFILE=str(work))
    return env


def build(work: Path, wheelhouse: Path, env: dict[str, str], name: str,
          version: str, deps: list[str], source: str, licensed: bool) -> Path:
    project = work / f'{name}-{version}'
    module = name.replace('-', '_')
    package = project / 'src' / module
    package.mkdir(parents=True)
    (package / '__init__.py').write_text(source, encoding='utf-8')
    metadata = ('license = "MIT"\nlicense-files = ["LICENSE"]\n' if licensed else '')
    if licensed:
        (project / 'LICENSE').write_text(MIT, encoding='utf-8')
    (project / 'pyproject.toml').write_text(
        '[build-system]\nrequires = ["setuptools==82.0.1"]\n'
        'build-backend = "setuptools.build_meta"\n\n[project]\n'
        f'name = "{name}"\nversion = "{version}"\n'
        'requires-python = ">=3.13,<3.14"\n'
        f'dependencies = {json.dumps(deps)}\n{metadata}\n'
        '[tool.setuptools.packages.find]\nwhere = ["src"]\n', encoding='utf-8')
    run([sys.executable, '-m', 'pip', 'wheel', '--no-index', '--no-deps',
         '--no-build-isolation', '--wheel-dir', str(wheelhouse), str(project)], work, env)
    wheel = wheelhouse / f'{module}-{version}-py3-none-any.whl'
    require(wheel.is_file(), 'expected wheel missing')
    return wheel


def inspect_wheel(path: Path) -> dict:
    digest = sha(path)
    with ZipFile(path) as z:
        names = z.namelist()
        require(len(names) <= 100 and len(names) == len(set(names)), 'archive inventory invalid')
        require(sum(i.file_size for i in z.infolist()) <= 2_000_000, 'archive too large')
        meta = [n for n in names if n.endswith('.dist-info/METADATA')]
        require(len(meta) == 1, 'expected one METADATA')
        message = BytesParser(policy=policy.compat32).parsebytes(z.read(meta[0]))
        prefix = meta[0].removesuffix('METADATA')
        expression = message.get('License-Expression')
        expression = canonicalize_license_expression(expression) if expression else None
        notices = {}
        for item in message.get_all('License-File', []):
            p = PurePosixPath(item)
            require(not p.is_absolute() and '..' not in p.parts and '\\' not in item,
                    'unsafe notice path')
            payload = z.read(prefix + 'licenses/' + item)
            require(bool(payload.strip()), 'empty notice')
            notices[item] = hashlib.sha256(payload).hexdigest()
        return {'name': canonicalize_name(message['Name']), 'version': message['Version'],
                'requires': message.get_all('Requires-Dist', []),
                'requires_python': message['Requires-Python'],
                'metadata_version': message['Metadata-Version'],
                'license': expression, 'notices': notices,
                'wheel': path.name, 'sha256': digest}


def graph(records: dict[str, dict]) -> dict[str, list[str]]:
    result = {}
    for name, record in records.items():
        edges = set()
        for raw in record['requires']:
            req = Requirement(raw)
            # Fail closed outside this small unconditional fixture.
            require(not req.extras and req.marker is None and req.url is None,
                    'conditional/extras/direct URLs outside lab profile')
            target = canonicalize_name(req.name)
            require(target in records, f'missing dependency {target}')
            require(req.specifier.contains(Version(records[target]['version'])),
                    f'incompatible version of {target}')
            edges.add(target)
        result[name] = sorted(edges)
    # Verify every included runtime component is reachable from root.
    seen, stack = set(), [ROOT]
    while stack:
        name = stack.pop()
        if name not in seen:
            seen.add(name)
            stack.extend(result[name])
    require(seen == set(records), 'unexpected or unreachable runtime component')
    return result


def ref(record: dict) -> str:
    # Names and versions are restricted to the simple fixture values.
    return f"pkg:pypi/{record['name']}@{record['version']}"


def component(record: dict) -> dict:
    item = {'type': 'library', 'name': record['name'], 'version': record['version'],
            'bom-ref': ref(record), 'purl': ref(record),
            'hashes': [{'alg': 'SHA-256', 'content': record['sha256']}]}
    if record['license'] is not None:
        item['licenses'] = [{'expression': record['license']}]
    return item


def make_bom(records: dict[str, dict]) -> dict:
    edges = graph(records)
    return {'bomFormat': 'CycloneDX', 'specVersion': '1.6',
            'serialNumber': uuid.uuid4().urn, 'version': 1,
            'metadata': {'timestamp': datetime.now(timezone.utc).isoformat(),
                         'component': component(records[ROOT])},
            'components': [component(records[n]) for n in sorted(records) if n != ROOT],
            'dependencies': [{'ref': ref(records[n]),
                              'dependsOn': [ref(records[d]) for d in edges[n]]}
                             for n in sorted(records)]}


def validate_bom(bom: dict, records: dict[str, dict]) -> None:
    Draft7Validator(PROFILE).validate(bom)
    items = [bom['metadata']['component'], *bom['components']]
    refs = {i['bom-ref']: i for i in items}
    require(len(refs) == len(items), 'duplicate component ref')
    require(bom['metadata']['component'] == component(records[ROOT]), 'wrong root')
    require(refs == {ref(r): component(r) for r in records.values()}, 'component evidence mismatch')
    deps = {d['ref']: set(d['dependsOn']) for d in bom['dependencies']}
    require(len(deps) == len(bom['dependencies']), 'duplicate graph ref')
    require(set(deps) == set(refs), 'incomplete graph')
    require(all(targets <= refs.keys() for targets in deps.values()), 'dangling graph edge')
    expected = {ref(records[n]): {ref(records[d]) for d in children}
                for n, children in graph(records).items()}
    require(deps == expected, 'dependency evidence mismatch')


def policy_findings(records: dict[str, dict]) -> list[str]:
    findings = []
    for name, record in sorted(records.items()):
        if record['license'] != 'MIT':
            findings.append(f'{name}: unknown or unapproved license; review required')
        if record['license'] == 'MIT' and record['notices'] != {
                'LICENSE': hashlib.sha256(MIT.encode()).hexdigest()}:
            findings.append(f'{name}: expected fixture notice missing or changed')
    return findings


# Code executed inside the consumer, with stdlib only, outside checkout.
PROBE = '''import hashlib, json
from importlib.metadata import distributions
from c04_sbom_feature import score
if score(4) != 8 or score(0) != 0:
    raise RuntimeError("functional contract failed")
try:
    score(-1)
except ValueError:
    pass
else:
    raise RuntimeError("invalid input accepted")
rows = []
for d in distributions():
    m = d.metadata
    notices = {}
    for item in m.get_all("License-File", []):
        matches = [p for p in (d.files or []) if str(p).endswith(".dist-info/licenses/" + item)]
        if len(matches) != 1:
            raise RuntimeError("installed notice missing or ambiguous")
        notices[item] = hashlib.sha256(matches[0].locate().read_bytes()).hexdigest()
    rows.append({"name": m["Name"], "version": m["Version"],
                 "requires": m.get_all("Requires-Dist", []),
                 "license": m.get("License-Expression"), "notices": notices})
print(json.dumps(rows))
'''


def reconcile(report: dict, probe: list[dict], records: dict[str, dict]) -> None:
    # The pip bootstrap package is separately recorded, not part of product closure.
    rows = [r for r in probe if canonicalize_name(r['name']) != 'pip']
    installed = {canonicalize_name(r['name']): r for r in rows}
    require(len(installed) == len(rows) and set(installed) == set(records),
            'installed component set mismatch')
    for name, record in records.items():
        observed = installed[name]
        require(observed['version'] == record['version'], 'installed version mismatch')
        require({Requirement(x) for x in observed['requires']} ==
                {Requirement(x) for x in record['requires']}, 'installed requirement mismatch')
        require(observed['license'] == record['license'], 'installed license mismatch')
        require(observed['notices'] == record['notices'], 'installed notice mismatch')
    installs = report['install']
    selected = {canonicalize_name(i['metadata']['name']): i for i in installs}
    require(len(selected) == len(installs) and set(selected) == set(records), 'install report set mismatch')
    for name, record in records.items():
        item = selected[name]
        require(item['metadata']['version'] == record['version'], 'report version mismatch')
        require(item['download_info']['archive_info']['hashes']['sha256'] == record['sha256'],
                'installation artifact digest mismatch')
        require(item['download_info']['url'].startswith('file:'), 'nonlocal artifact')


def install_phase(work: Path, out: Path, env: dict[str, str],
                  wheelhouse: Path, paths: list[Path], phase: str) -> tuple[dict, dict, list]:
    records = {}
    for path in paths:
        row = inspect_wheel(path)
        require(row['name'] not in records, 'duplicate selected name')
        records[row['name']] = row
    graph(records)
    target = work / f'venv-{phase}'
    venv.EnvBuilder(with_pip=True).create(target)
    python = target / ('Scripts/python.exe' if os.name == 'nt' else 'bin/python')
    requirements = out / f'{phase}-requirements.txt'
    requirements.write_text(''.join(f"{n}=={r['version']} --hash=sha256:{r['sha256']}\n"
                                    for n, r in sorted(records.items())), encoding='utf-8')
    reportfile = out / f'{phase}-install.json'
    run([str(python), '-m', 'pip', 'install', '--no-index', '--find-links', str(wheelhouse),
         '--only-binary=:all:', '--require-hashes', '--report', str(reportfile),
         '-r', str(requirements)], work, env)
    check = run([str(python), '-m', 'pip', 'check'], work, env)
    inspection = json.loads(run([str(python), '-m', 'pip', 'inspect', '--local'], work, env))
    report = json.loads(reportfile.read_text(encoding='utf-8'))
    probe = json.loads(run([str(python), '-I', '-c', PROBE], work, env))
    reconcile(report, probe, records)
    actual = {canonicalize_name(i['metadata']['name']): i['metadata']['version']
              for i in inspection['installed']}
    require(actual == {canonicalize_name(r['name']): r['version'] for r in probe},
            'pip inspect and stdlib inventory disagree')
    bom = make_bom(records)
    validate_bom(bom, records)
    findings = policy_findings(records)
    write_json(out / f'{phase}-inventory.json', records)
    write_json(out / f'{phase}-inspect.json', inspection)
    write_json(out / f'{phase}-probe.json', probe)
    write_json(out / f'{phase}.cdx.json', bom)
    write_json(out / f'{phase}-decision.json', {'scope': 'synthetic runtime closure',
               'findings': findings, 'decision': 'HOLD' if findings else 'FIXTURE_POLICY_PASS',
               'legal_clearance': 'not evaluated', 'vulnerability_scan': 'not run',
               'official_schema_validation': 'not run', 'pip_check': check.strip(),
               'bom_sha256': sha(out / f'{phase}.cdx.json')})
    print(f'{phase}: {len(records)} runtime components, {len(findings)} findings; {check.strip()}', flush=True)
    return records, bom, probe


def run_tests(records: dict, bom: dict, held: dict, probe: list, report: dict) -> None:
    class EvidenceTests(unittest.TestCase):
        def test_baseline(self):
            validate_bom(bom, records)
            self.assertEqual(policy_findings(records), [])
        def test_unknown_license(self):
            self.assertIsNone(held[LEAF]['license'])
            self.assertTrue(any(LEAF in f for f in policy_findings(held)))
        def test_missing_notice(self):
            bad = copy.deepcopy(records)
            bad[LEAF]['notices'] = {}
            self.assertTrue(any('notice' in f for f in policy_findings(bad)))
        def test_bad_digest_shape(self):
            bad = copy.deepcopy(bom)
            bad['components'][0]['hashes'][0]['content'] = 'bad'
            with self.assertRaises(ValidationError):
                validate_bom(bad, records)
        def test_bad_digest_valid_shape(self):
            bad = copy.deepcopy(bom)
            bad['components'][0]['hashes'][0]['content'] = '0' * 64
            with self.assertRaisesRegex(ValueError, 'component evidence mismatch'):
                validate_bom(bad, records)
        def test_missing_component(self):
            bad = copy.deepcopy(bom)
            bad['components'].pop()
            with self.assertRaisesRegex(ValueError, 'component evidence mismatch'):
                validate_bom(bad, records)
        def test_duplicate_ref(self):
            bad = copy.deepcopy(bom)
            bad['components'].append(bad['components'][0])
            with self.assertRaisesRegex(ValueError, 'duplicate component ref'):
                validate_bom(bad, records)
        def test_dangling_edge(self):
            bad = copy.deepcopy(bom)
            bad['dependencies'][0]['dependsOn'].append('not-a-component')
            with self.assertRaisesRegex(ValueError, 'dangling graph edge'):
                validate_bom(bad, records)
        def test_missing_edge(self):
            bad = copy.deepcopy(bom)
            row = next(d for d in bad['dependencies'] if d['dependsOn'])
            row['dependsOn'] = []
            with self.assertRaisesRegex(ValueError, 'dependency evidence mismatch'):
                validate_bom(bad, records)
        def test_installed_drift(self):
            bad = copy.deepcopy(probe)
            next(r for r in bad if r['name'] == LEAF)['version'] = '9.9.9'
            with self.assertRaisesRegex(ValueError, 'installed version mismatch'):
                reconcile(report, bad, records)
        def test_report_digest(self):
            bad = copy.deepcopy(report)
            bad['install'][0]['download_info']['archive_info']['hashes']['sha256'] = '0' * 64
            with self.assertRaisesRegex(ValueError, 'installation artifact digest mismatch'):
                reconcile(bad, probe, records)
        def test_invalid_expression(self):
            with self.assertRaises(InvalidLicenseExpression):
                canonicalize_license_expression('MIT AND')
        def test_valid_but_unapproved_expression(self):
            bad = copy.deepcopy(records)
            bad[LEAF]['license'] = canonicalize_license_expression('MIT OR Apache-2.0')
            self.assertTrue(policy_findings(bad))
        def test_missing_dependency(self):
            bad = copy.deepcopy(records)
            del bad[LEAF]
            with self.assertRaisesRegex(ValueError, 'missing dependency'):
                graph(bad)
        def test_incompatible_dependency(self):
            bad = copy.deepcopy(records)
            bad[LEAF]['version'] = '2.0'
            with self.assertRaisesRegex(ValueError, 'incompatible version'):
                graph(bad)
    result = unittest.TextTestRunner(verbosity=2).run(unittest.defaultTestLoader.loadTestsFromTestCase(EvidenceTests))
    if not result.wasSuccessful():
        raise RuntimeError('evidence tests failed')


def main() -> None:
    require(len(sys.argv) == 2, 'usage: python sbom_lab.py NEW_EVIDENCE_DIRECTORY')
    require(sys.version_info[:2] == (3, 13), 'use Python 3.13 teaching baseline')
    from importlib.metadata import version
    for tool, expected in {'setuptools': '82.0.1', 'pip': '25.1.1',
                           'packaging': '25.0', 'jsonschema': '4.26.0'}.items():
        require(version(tool) == expected, f'use reviewed {tool}=={expected} for this lab')
    out = Path(sys.argv[1]).resolve()
    out.mkdir()  # refuse existing output; never overwrite an earlier evidence run
    Draft7Validator.check_schema(PROFILE)
    write_json(out / 'lab-profile.schema.json', PROFILE)
    write_json(out / 'environment.json', {'python': sys.version, 'platform': sys.platform,
               'tools': {n: version(n) for n in ('setuptools', 'pip', 'packaging', 'jsonschema')}})
    with tempfile.TemporaryDirectory(prefix='c04-sbom-') as tmp:
        work = Path(tmp)
        env = local_env(work)
        wheelhouse = work / 'wheels'
        wheelhouse.mkdir()
        leaf_source = 'def double(n: int) -> int:\n    return n * 2\n'
        leaf_old = build(work, wheelhouse, env, LEAF, '1.0.0', [], leaf_source, False)
        leaf_new = build(work, wheelhouse, env, LEAF, '1.0.1', [], leaf_source, True)
        mid = build(work, wheelhouse, env, MID, '1.0.0', [LEAF + '>=1,<2'],
                    'from c04_sbom_scalar import double\n\ndef normalize(n: int) -> int:\n    return double(n)\n', True)
        root = build(work, wheelhouse, env, ROOT, '1.0.0', [MID + '>=1,<2'],
                     'from c04_sbom_normalizer import normalize\n\ndef score(n: int) -> int:\n    if type(n) is not int or n < 0:\n        raise ValueError("expected nonnegative integer")\n    return normalize(n)\n', True)
        declarations = []
        retained = out / 'wheels'
        retained.mkdir()
        for path in (root, mid, leaf_old, leaf_new):
            row = inspect_wheel(path)
            config = tomllib.loads((work / f"{row['name']}-{row['version']}" /
                                    'pyproject.toml').read_text(encoding='utf-8'))
            project = config['project']
            require(project['name'] == row['name'] and project['version'] == row['version'],
                    'source and artifact identity mismatch')
            require({Requirement(r) for r in project['dependencies']} ==
                    {Requirement(r) for r in row['requires']}, 'declared dependency mismatch')
            require(SpecifierSet(project['requires-python']) == SpecifierSet(row['requires_python']),
                    'Python support metadata mismatch')
            require(project.get('license') == row['license'], 'declared license mismatch')
            require(set(project.get('license-files', [])) == set(row['notices']), 'notice inventory mismatch')
            if row['license']:
                require(Version(row['metadata_version']) >= Version('2.4'), 'legacy metadata')
            declarations.append(config)
            shutil.copyfile(path, retained / path.name)
            require(sha(retained / path.name) == row['sha256'], 'retained artifact mismatch')
            print(f'WHEEL {path.name} {sha(path)}', flush=True)
        write_json(out / 'source-declarations.json', declarations)
        held, _, _ = install_phase(work, out, env, wheelhouse, [root, mid, leaf_old], 'held')
        records, bom, probe = install_phase(work, out, env, wheelhouse, [root, mid, leaf_new], 'corrected')
        require(len(policy_findings(held)) == 1 and not policy_findings(records), 'unexpected decisions')
        report = json.loads((out / 'corrected-install.json').read_text(encoding='utf-8'))
        run_tests(records, bom, held, probe, report)
    print('Temporary source, build wheels and consumers removed. Evidence and wheel copies retained:', out)


if __name__ == '__main__':
    main()
```

### 8.1 Run and trace

From your disposable directory with the approved interpreter:

```bash
python -m py_compile sbom_lab.py
python sbom_lab.py evidence
```

The directory `evidence` must not already exist. The runner refuses to overwrite it. `build` creates the source tree, writes TOML and calls `pip wheel` with no index, no dependency resolution, no isolated provisioning and an explicit wheel directory. The four wheel builds use trusted local teaching source and the already installed backend. `inspect_wheel` computes the archive hash and reads metadata from the ZIP without extracting files. It checks bounds, rejects duplicate archive names and reads declared license payloads. The source declaration comparison verifies requirements with `Requirement` objects and Python bounds with `SpecifierSet`, so raw string reordering does not cause false failures.

The runner retains four wheel copies and a JSON record of the original project declarations. You should inspect `source-declarations.json` and `held-inventory.json` side by side. The lab's graph function only supports unconditional, non-extra requirements with simple names. It intentionally rejects conditional requirements, extras and direct URLs because correct general resolution would require richer target and activation context. The `seen` set ensures all included product nodes are reachable; pip itself performs the actual installation resolution. The graph builder does not replace pip or solve arbitrary dependency constraints.

Expected output shape (your wheel digests and timings vary):

```text
WHEEL c04_sbom_feature-1.0.0-py3-none-any.whl <64 hex digits>
WHEEL c04_sbom_normalizer-1.0.0-py3-none-any.whl <64 hex digits>
WHEEL c04_sbom_scalar-1.0.0-py3-none-any.whl <64 hex digits>
WHEEL c04_sbom_scalar-1.0.1-py3-none-any.whl <64 hex digits>
held: 3 runtime components, 1 findings; No broken requirements found.
corrected: 3 runtime components, 0 findings; No broken requirements found.
...
Ran 15 tests ...
OK
Temporary source, build wheels and consumers removed. Evidence and wheel copies retained: ...
```

The report messages are expected outcomes, not a substitute for your own logs. If a subprocess fails, the runner raises an error with diagnostic output. Do not proceed to a pass decision on partial output. The local schema is part of the exercise and not the official validator. Inspect the wheel entries with `python -m zipfile -l evidence/wheels/c04_sbom_scalar-1.0.1-py3-none-any.whl`. This command lists entries, does not extract them. Compare to the old scalar wheel. A license text file in the repository is useful only if the chosen distribution contains appropriate evidence too.

### 8.2 What to verify and deliver

Create an independent table from the generated files (not from these expected values): root, each dependency, exact artifact filename, version, digest, declared requirements, license expression, notice names and hashes. Match the retained wheel SHA-256 to the inventory with an independent tool such as `sha256sum` on Linux or `Get-FileHash -Algorithm SHA256` in PowerShell. Verify that build requirements are listed in `source-declarations.json`, not inserted as product runtime components. The record of teaching tools is intentionally not a complete build BOM. Acceptance: four distinct artifacts, two scalar versions, three runtime nodes per phase, unknown metadata preserved, source and artifact constraints equivalent, and no network or public action. If a digest or metadata disagrees, stop and inspect the selected file instead of editing expected values.

## 9. Guided Practical B — Resolve, install and reconcile actual dependencies

**Level:** intermediate to advanced. **Purpose:** show why a lock, installation report and observed environment complement each other. **Input:** approved synthetic local wheelhouse plus exact pins and hashes. **Output:** two independent product closures with actual selected file hashes, installed metadata, license file digests, and functional smoke evidence. **Acceptance:** both closures match the wheel metadata and expected dependency graph; old and corrected phases use separate consumers.

The runner creates one clean venv per phase with pip bootstrapped by the interpreter. It writes `held-requirements.txt` or `corrected-requirements.txt` with every selected distribution pinned and hashed. This is a local pinned requirements set, not a general lockfile format or an automated resolution of all possible targets. `pip install --no-index --find-links ... --only-binary=:all: --require-hashes --report ...` performs the actual selection and installation. All candidates are created by us; use only reviewed files. `pip check` checks consistency of installed declared requirements. It cannot detect missing license terms, malicious behavior, resource file omissions or all native dependencies.

The expected runtime closure is:

| Component | Held version | Corrected version | Dependency in this graph |
|---|---|---|---|
| c04-sbom-feature | 1.0.0 | 1.0.0 | normalizer |
| c04-sbom-normalizer | 1.0.0 | 1.0.0 | scalar |
| c04-sbom-scalar | 1.0.0 | 1.0.1 | none |

The consumer runs an isolated-mode interpreter (`-I`) outside the checkout. The `PROBE` script exercises a normal case, zero boundary and negative value. It then uses the standard-library `importlib.metadata` to enumerate distribution names, versions, declared dependencies and installed notice files. It does not import all installed packages. Separately, `pip inspect --local` provides the installed inventory. The runner compares both observed identity sets, then reconciles the installed product against actual wheel metadata and the installation report's archive hashes. `pip --report` captures selected artifact information, not a trusted signature or a lockfile accepted as install input. The report's local temporary URLs are not durable download locations after cleanup; wheel copies and digests allow later byte comparison.

Notice pip itself appears in the environment inventory, but not in the product BOM. That is an explicit product-scope decision: it is a provisioning tool in this fixture. If pip is shipped as part of a product image, it belongs in the appropriate deployed-environment scope. The lab does not perform a complete native or interpreter inventory. A `direct_url.json` file can contain origin information for certain direct installs; ordinary index installation need not record origin there. That is why the runner retains installation reports and wheel bytes rather than claiming installed metadata reconstructs all provenance.

Open the reports as JSON with `python -m json.tool evidence/held-install.json` and `python -m json.tool evidence/held-inspect.json`. Trace a requirement from source TOML through METADATA and identify the exact leaf version in both phases. Without modifying the supplied driver, explain which part performs resolution (pip), which reads metadata (the wheel and consumer probes), and which checks a policy (the Python verification code). Compare the `requested` flags in the installation report: because all pins were supplied as install requirements, do not infer direct versus transitive application relationships from those flags. The graph comes from package requirements and root reachability.

Failure scenario: if the actual installed leaf has version `9.9.9` but the selected wheel requires the `1.x` series, reconciliation rejects the mismatch. The included unit test mutates a copied observed record to model this drift; it does not perform a real untrusted upgrade. An actual `pip check` may detect incompatible metadata constraints but cannot validate a selected artifact against an independent approved digest. Record both checks separately. Deliver a three-way reconciliation table of declarations, selected artifacts and installed records, plus actual smoke test evidence from your run. A pass requires matching closure and behavior, not simply a zero exit code from pip.

## 10. Guided Practical C — Generate and validate the BOM

**Level:** advanced. **Purpose:** turn reconciled component records into a machine-readable CycloneDX-shaped document, distinguish structural and semantic validation, and prove failure detection. **Input:** `*-inventory.json`, dependency relationships, local schema and wheel digests. **Output:** `held.cdx.json`, `corrected.cdx.json`, `lab-profile.schema.json`, graph checks and validation diagnostics. **Acceptance:** complete graph, unique references, verified hashes and explicit scope; every tampered copy is rejected by the intended layer. Official schema check is a separate documented blocker if the approved validator is unavailable.

`make_bom` maps the root to `metadata.component` and the other nodes to `components`; it records a UUID serial number, timestamp, BOM revision, purls, artifact hashes and expressions where known. The dependency entries use the same reference values as the components. A new independently generated BOM receives a new serial; editing an existing document may instead require version progression according to the chosen format. Do not expect two otherwise equivalent generated JSON files to have equal digests because timestamps and identifiers can change. Compare normalized components, edges and evidence, and record the digest of each actual output.

`Draft7Validator(PROFILE).validate(bom)` checks the shape and constraints of a teaching schema. The schema allows only the profile's fields, not every legitimate CycloneDX extension or component type. It is stricter in some respects and incomplete in others. `validate_bom` then reconciles exact component evidence and edges, checks duplicate references and rejects dangling edges. Passing the profile is neither necessary for all legitimate CycloneDX documents nor sufficient to certify official conformance.

Read `corrected.cdx.json` and find the root, both component records and all three dependency rows. Confirm the leaf has `dependsOn: []`. Compare `held.cdx.json` to the corrected version: the leaf version, purl, hash, license and references change; the unchanged root and normalizer wheel copies are reused. The old BOM has no `licenses` for scalar; the sidecar decision identifies the missing evidence. Do not add a fabricated expression simply to satisfy a schema. Validate both with an approved CycloneDX validator if available (§7.2), record its version and actual results, and investigate any diagnostics. Treat any unperformed official-schema step as unverified. If validating by JSON Schema directly, obtain the versioned official schema and all its referenced schemas from an approved source, verify their provenance, configure local reference resolution and prevent unintended network access.

### 10.1 Controlled negative verification

The runner's unit tests exercise copied evidence rather than altering the retained originals. Predict which validation layer rejects each:

| Mutation | Expected rejecting check |
|---|---|
| Non-hex three-character hash | Local profile structural validation |
| Wrong but 64-character hex digest | Component reconciliation |
| Missing or duplicate component | Component-set/unique-reference check |
| Dependency points to nonexistent reference | Dangling-edge check |
| Remove required edge with all references still valid | Expected graph comparison |
| Installed version changed in a copied probe | Installed version reconciliation |
| Installation report digest changed in a copy | Selected artifact reconciliation |
| Missing dependency or incompatible version in inventory | Requirement/closure check |

A JSON Schema may accept a syntactically correct hash that is false. This is why the digest must be independently compared with the actual retained file, and why a valid-looking graph must be reconciled against requirements. An additional independent experiment: copy a wheel to a new scratch file, append one harmless byte without importing or installing it, compute both digests, and explain why an unchanged manifest must reject the copy. Leave originals untouched. Restore the original evidence by discarding the scratch copy, not by altering the expected hash.

## 11. Guided Practical D — License findings, remediation and release decision

**Level:** advanced. **Purpose:** separate functional success from compliance evidence, demonstrate controlled remediation, and record residual risks. **Input:** both reconciled inventories and actual license notices. **Output:** held/corrected decisions and evidence of failure/recovery. **Contract:** the toy policy accepts only the exact `MIT` declaration with a matching complete synthetic notice; unknown or unapproved expressions hold. This policy is deliberately narrow and has no legal authority outside the exercise.

`policy_findings` iterates each component, not only the root. Unknown is `None`, not a guessed permissive license. A syntactically valid `MIT OR Apache-2.0` is still outside the fixture policy: an authorized review is needed rather than rewriting the expression or treating the `MIT` substring as permission. A missing or changed notice also generates a finding. In the corrected candidate, scalar 1.0.1 is locally authored and includes the MIT expression and actual notice, and a fresh consumer installs the exact new bytes. The root and middle artifacts remain the same. Both phases satisfy the functional contract and `pip check`; only the second meets the toy license-evidence rule.

Inspect `held-decision.json` and `corrected-decision.json`. The expected decisions are `HOLD` and `FIXTURE_POLICY_PASS` respectively. Both explicitly say `legal_clearance: not evaluated`, `vulnerability_scan: not run`, `official_schema_validation: not run`. These facts prevent a local positive result from being mistaken for a release-ready judgment. The decision file contains a digest of the candidate BOM, not a digital signature. The test runner checks malformed SPDX syntax, valid-but-unapproved expression, missing notice and unknown license. Do not change `policy_findings` to hide these cases. In a real workflow, the missing license owner may be the upstream maintainer; an internal engineer should not author a new license claim for software they do not own.

Create a short decision record for each phase:

```text
Candidate identity and wheel digest set:
Scope and target interpreter:
Inventory and graph validation:
License declaration and notice findings:
Vulnerability scan status and date:
Origin / provenance evidence:
Open issues, owners, remediation and verification:
Decision, approver role, timestamp and policy version:
```

For this exercise, your role is a learner recording a fixture decision, not an authorized corporate approver. Re-run with a different new evidence directory if needed, compare unchanged artifact bytes within each run and compare semantic content across runs. Rebuilds can produce different hashes even with pinned tools, so do not compare different builds as if the approved artifact were automatically the same. Keep previous evidence. Review actual logs, and clean only your own scratch output after saving the needed evidence.

## 12. Systematic troubleshooting and misconceptions

| Observation | Likely cause | Evidence-first action |
|---|---|---|
| Dependency absent from source import list | Transitive or optional dependency | Trace active `Requires-Dist` and resolution, not imports alone. |
| Package present in lock but absent from runtime | Marker/extra/platform difference, stale or incomplete install | Record target, activation and install report; reconcile scope. |
| Unexpected package in environment | Dev tool, manual install or drift | Identify origin and scope; don't hide it with a filter. |
| Wheel metadata has only old license classifier | Older backend or ambiguous declaration | Inspect license files/upstream evidence; hold if ambiguous. |
| License file exists but is absent from wheel | Packaging configuration omission | Check `license-files`, artifact listing and actual contents; fix and rebuild. |
| `License-Expression` parse fails | Invalid syntax or unsupported identifier/list version | Preserve raw input, review authoritative terms and tool version. |
| BOM schema fails | Wrong version, malformed field, unresolved referenced schema | Inspect validator version, schema and exact path to error. |
| BOM schema passes but graph missing nodes | Incomplete source or incorrect traversal | Compare full resolved/installed closure and active edges. |
| Digest mismatches | Wrong file, rebuild, corruption or substitution | Stop; investigate independently approved source; never change expected digest blindly. |
| Scanner returns no findings | No database matches, incomplete scope, or unknown findings | Record scan success, date, coverage and limitations. |
| Scanner unavailable or errors | Tool provisioning, feed, permission or network problem | Mark unverified; do not turn error into pass. |
| License policy flags `MIT OR Apache-2.0` | Simple lab policy recognizes only MIT | Request review; do not alter upstream metadata. |
| Lab tool version error | Tooling differs from pinned specimen | Use approved tooling or independently document and reverify variant. |
| Temporary consumer is gone | Designed cleanup | Inspect retained JSON and wheels; create a new variant for live inspection. |

Debug from the earliest failed boundary: declaration → wheel → resolution → installation → inventory → schema → semantic checks → policy. Record actual error, hypothesis, smallest safe corrective change, rerun and regression evidence. A generic `except Exception: return []` around scanning or metadata reading could transform errors into misleading clean reports. Fail closed when evidence is missing and expose the relevant diagnostic without logging sensitive URLs or credentials.

## 13. Industry applications and engineering trade-offs

| Discipline | Application of this lesson |
|---|---|
| Software/backend engineering | Generate a BOM tied to the SDK wheel or service image; investigate affected transitive packages. |
| Data engineering | Track connector, serialization and native dependencies for reproducible pipeline releases. |
| DevOps/platform engineering | Automate inventory, validation and evidence retention alongside artifact promotion. |
| ML engineering/MLOps | Compare the runtime dependency closure of training and inference stacks; track numerical, tokenizer and model-serving packages. |
| Generative AI and agent engineering | Track LLM SDKs, tool/plugin distributions and runtime adapters; independently review tool and model terms. |
| AI infrastructure | Add base image, OS libraries, accelerator drivers, compiled kernels and native shared libraries to appropriate deployed scopes. |

A Python wheel SBOM alone cannot enumerate GPU drivers, CUDA-linked libraries, model weights, datasets, service dependencies or all dynamically installed plugins. For an AI product, maintain distinct model/data inventories and license/usage terms; link them to the release and deployment. Do not assume a permissive Python wrapper grants rights to the underlying model weights or training data. Do not assume a remotely accessed proprietary model is a locally shipped component; document service dependency and contract separately.

Consider three approaches. A manual inventory is easy to understand for a tiny library but error-prone at scale. A generator using installed metadata is useful after installation but can omit native/vendored components or provenance. A multi-stage build and runtime inventory program can address those gaps but costs compute, storage, integration work, access control and ongoing maintenance. Choose the minimum adequate toolset for the stated release scope and contractual needs. Track scan latency and false-positive workload, not just count of SBOMs. Store BOMs with access controls because internal package names, versions and architecture are sensitive. Keep immutable release snapshots; update vulnerability assessments when advisory data changes rather than rewriting what shipped.

Example architectural decision: a team chooses CycloneDX 1.6 JSON for a consumer that supports that schema and requires hash-linked Python components. Alternatives include SPDX 2.3 exchange or an environment-only list. The driver is interoperability plus graph validation, not preference for a brand. Consequences: maintain official schema validator, separate source/build/runtime scope, document conversion limits, review unknowns and re-evaluate format when the consuming system changes. Validate the decision with representative artifacts and evidence reconciliation. This is a small ADR example, not a mandate to create an ADR for every metadata field.

## 14. Independent engineering exercises

Use the shared constraints from §7: synthetic fixtures, disposable environment, reviewed tools, no publication or actual credentials, bounded files and commands. For every exercise, produce source/configuration, input fixtures, independently specified expected outcomes, actual commands, test results, tool versions, a brief decision and cleanup evidence. Use versioned filenames and separate scratch copies. If Ruff or a type checker is available, run the project's reviewed configuration and retain diagnostics; no blanket suppression. Do not use AI to solve the independent tasks before attempting them. Graduated hints follow each task; use only as needed.

### Exercise 1 — License-expression and notice matrix (foundation to intermediate)

**Purpose:** §5–6; distinguish parsing from policy. **Input:** a JSON array of synthetic component names, expressions and notice filenames; include `MIT`, `MIT AND BSD-3-Clause`, `MIT OR Apache-2.0`, an empty field, an invalid `MIT AND`, a custom `LicenseRef-Example`, and a duplicate name/version. **Output:** `license-review.json` with raw expression, parse status, normalized expression when valid, notice evidence and policy status (`PASS_FIXTURE`, `HOLD`, `INVALID`). Build a function that takes records and a small explicit policy; use packaging's parser and no network. Requirements: reject invalid shape and duplicate identity; preserve unknown values; distinguish parser result from allowed-policy decision; verify notice file presence and hash in a controlled directory. Never choose an OR branch automatically. Test normal MIT, boundary empty string, malformed syntax, valid but unapproved expression, missing/modified notice and duplicate record. Expected: only the exact approved expression with correct synthetic notice passes. Hint 1: parse each expression once. Hint 2: separate `parse_expression` from `evaluate_policy`. Hint 3: use a `set` of identity tuples to reject duplicates. Deliver tests and a table explaining why each case is accepted or held. Acceptance: independently explain the decision and correct a failed test without changing the oracle.

### Exercise 2 — Target-dependent graph (intermediate)

**Purpose:** §§2, 4, 9; distinguish declared versus active dependencies. Add a synthetic optional extra and an environment marker to a copy of the source-generation logic. Example requirement `c04-example-extra>=1; python_version >= '3.13'` (create a local package; do not fetch public names) and an optional feature activated only by an explicitly selected extra. Implement an inventory for a chosen target; use `packaging.requirements.Requirement` and explicit marker/extra context; verify selected packages using actual local installs where supported. Output two graph files and a delta report for profiles with and without extra. For an unavailable target, perform marked simulation only and label actual target execution unverified. Include a shared transitive dependency reached via two parents, a missing active dependency, an inactive one and a version mismatch. Hint 1: marker evaluation uses a target environment, not your arbitrary workstation assumptions. Hint 2: track activated extras per package; extras can expand as more edges are explored. Hint 3: compare the expected active closure against the resolver rather than trying to implement a full resolver. Acceptance: no inactive edges presented as active; shared nodes deduplicated; evidence for each actual target and explicitly stated simulation limits. Trade-off: maintain separate BOMs per target rather than merging incompatible variants carelessly.

### Exercise 3 — Semantic BOM validator (advanced)

**Purpose:** §10; build independent validation, not a copy of the guided function. Use a small hand-authored three-node expected graph and two fake hashes independently specified by the exercise fixture; create one valid BOM-shaped fixture and copies containing duplicate IDs, dangling edges, missing leaf, missing license evidence, and valid-shape wrong digest. Use JSON Schema for structural checks and a separate semantic validator; reject extra unexpected product nodes; preserve unknown license as a policy finding rather than an invented string. If you obtain the official CycloneDX validator, validate the appropriate full-format candidate separately and record exact version. Output machine-readable diagnostics with failure categories; tests must check correct failure reason, not merely nonzero exit status. Hint 1: dictionary of refs; hint 2: set of edge pairs; hint 3: compare independently authored oracle to actual BOM. Acceptance: all deliberate mutations detected, original preserved, no evidence hidden. Explain complexity and when a schema is insufficient.

### Exercise 4 — Dependency review and release handoff (advanced)

**Purpose:** §§6–7, 11–13; practice evidence ownership. Extend the guided fixture with one independently owned package whose license is deliberately unknown and one mock advisory record referring to a known synthetic component/version. The advisory is fictional and clearly labeled, not a real CVE. Produce a product BOM candidate, separate advisory findings with timestamp/source `synthetic fixture`, notice bundle and decision record. Verify that a stale/failed mock scanner cannot become an empty clean report. Reconcile artifact digests after a corrected release with new version and fresh tests. Simulate a replacement package or author-issued corrected license, never relabel third-party material. Include test cases: matching advisory, nonmatching version, unknown license, missing notice, tampered artifact, expired exception. Hint 1: separate inventory, advisory matching and decision. Hint 2: authorized approval record identifies artifact digest and policy version. Hint 3: only accept expiry-bound exceptions when explicitly authorized; an unresolved issue must remain visible. Acceptance: correct hold/recovery, no public upload, evidence of independent reasoning and explicit simulated status.

## 15. Integrated mini-project — Release inventory and compliance evidence for a feature library

This mini-project integrates the lesson before the scheduled Module 22 project brief `../Projects/01-build-and-install-a-local-wheel.md`. It is a separate practice assignment, not a replacement for that later project or a request to generate its curriculum file early.

**Scenario:** an internal feature library with a core transformation and one optional rule pack must be handed off to a consumer team. The release owner requires a dependency closure, local artifact hashes, license notices, and documented vulnerability-review status. A deliberately incomplete dependency must block release. Use a new synthetic ecosystem, not the same names and behavior as the guided lab.

**Functional requirements:** build at least three distributions with one direct and one transitive runtime dependency; optionally use an extra for an independently verified target profile. The root API takes a numeric integer input and applies a documented deterministic transformation; specify expected values and failures before implementation. Install in a clean consumer using reviewed, exact artifacts. Record source declarations, selected versions/files, installed metadata and dependency edges; emit a CycloneDX 1.6 candidate or an explicitly supported SPDX format; validate structure and semantics. Capture actual license declarations and notices, collect a human-readable notice inventory, handle missing evidence as HOLD, and model a corrected new release. Demonstrate an independent functional test outside the checkout and an evidence failure that does not alter application behavior. Use a separately scoped, synthetic advisory report or approved local scanner, never label it a complete security assessment.

**Non-functional requirements:** use standard library and approved tooling, no public accounts or secrets, max ten small artifacts, bounded inputs, local-only execution, deterministic business rules, reviewable diffs, no destructive commands outside disposable directories. Keep scope, limitations and decision ownership explicit. If actual official format validation is blocked by tool availability, mark the document a candidate and record the blocker; do not present it as compliant. Preserve source/license attribution and evidence even if generated by AI.

Suggested implementation tree (learner workspace, not the curriculum tree):

```text
compliance-lab/
  README.md
  packages/
    feature/pyproject.toml, src/..., LICENSE
    rules/pyproject.toml, src/..., LICENSE
    scalar/pyproject.toml, src/..., LICENSE (corrected version)
  tools/
    inventory.py
    validate.py
    decide.py
  tests/
    test_contract.py
    test_inventory.py
    test_policy.py
  evidence/
    wheel-manifest.json
    source-declarations.json
    installation-report.json
    installed-inventory.json
    product.cdx.json
    notices.json
    advisory-review.json
    release-decision.md
  architecture-and-decisions.md
```

Use local Git if desired; keep each metadata, implementation and test change small and reviewable. Do not commit venvs, credentials or unnecessary build outputs. Document where retained artifacts live. Design the interface between inventory collection and policy evaluation; input dictionaries or dataclasses are sufficient. Prefer pure functions for graph and policy decisions, keeping file I/O and subprocesses at the boundary. Write your own expected graph and result values before execution. A design choice (e.g., separate runtime and build inventories) should have context, alternatives, consequences and verification, not just a diagram.

| Acceptance test | Required evidence |
|---|---|
| Correct build and install | Exact wheel identity and hash, local install report, `pip check`, functional test from outside checkout |
| Inventory completeness | All expected active components, direct and transitive edges, no duplicate references, documented excluded tooling |
| Structural and semantic validation | Actual validator/version/status, missing edge and wrong hash negative tests; official validation blocked if unavailable |
| License notice verification | Per-component expression/unknown, actual bundled text evidence and findings; no unsupported legal claim |
| Release hold | Functional tests may pass while an unknown license or mismatched digest holds candidate |
| Recovery | New authorized synthetic version, fresh install, renewed tests and BOM; previous evidence retained |
| Advisory scope | Separate findings with source/time and limitations; failed scan not treated as clean |
| Independent defence | Explain the artifact identity, graph, license rule, failure and remediation without AI assistance |

Implementation order: define contracts and expected graph, create packages, build and retain approved bytes, resolve/install, collect inventory, validate, design policy, test negative evidence, fix the synthetic source and repeat. No production release is authorized. Deliver the workspace, commands, actual outputs, test logs, evidence manifests, decision record and a short note on what is still unverified. Use the Module 22 project and completion gate later to integrate the remaining packaging requirements.

## 16. Knowledge assessment and independent technical defence

Attempt closed-book before rereading. Give a reason and a counterexample where possible. The prompts do not provide the independent implementation solutions.

1. Why is a direct dependency list not a complete product inventory?
2. In feature → normalizer → scalar, which dependency is transitive relative to feature?
3. What is the difference between declared, resolved, installed and build inventories?
4. Can a lockfile prove all its selected artifacts were installed? Why?
5. Why do two wheels with equal name/version need separate artifact identity evidence?
6. What does a purl encode, and what does it not prove about origin?
7. How does a `bom-ref` relate to a CycloneDX dependency edge?
8. Why can a schema-valid document be inaccurate?
9. What is the difference between `licenseDeclared` and `licenseConcluded` in the SPDX 2.3 model?
10. Why is `NOASSERTION` not a permissive license?
11. Interpret `MIT AND BSD-3-Clause` versus `MIT OR Apache-2.0`.
12. What is the purpose of `WITH` in an SPDX expression?
13. Why is checking `"MIT" in expression` unsafe?
14. Which `pyproject.toml` fields produce modern license metadata?
15. Where do applicable `License-File` paths appear in a wheel?
16. Does successful parsing of `License-Expression` establish legal correctness?
17. Why are permissive and copyleft license families not sufficient for deciding redistribution rights?
18. Why does `pip check` pass for the held phase?
19. Which evidence in the lab ties installed versions to selected wheel bytes?
20. What does a zero-finding vulnerability scan establish, and what does it not establish?
21. Why should the build backend not automatically be inserted into the product runtime closure?
22. How can private SBOM disclosure itself introduce security risks?
23. Explain how to hold a candidate with unknown license information and verify an authorized correction.
24. Design separate inventories for a deployed ML inference container and its Python library; explain what the wheel BOM misses.

Technical defence: independently draw the dependency graph, locate the leaf's notice in its corrected wheel, derive the expected policy result, explain why a hash of the wheel cannot be inferred solely from installed metadata, and reproduce a missing-edge negative test. Explain why the lab's schema is not the CycloneDX official schema. State which external verification steps are outstanding. You may use the documentation for final fact checking but first demonstrate reasoning unaided.

## 17. Completion evidence, mastery gate and remediation

A completed lesson file is not the same as completed learner work. Collect your own evidence in a private workspace. Suggested completion record:

```text
Learner / date / source revision:
Python, OS, architecture, tool versions:
Scope and explicit exclusions:
Source declarations and approved artifact hashes:
Resolution and installed inventory evidence:
BOM format/version and schema validation status:
Semantic graph checks and failure evidence:
License expressions, actual notice evidence and unknowns:
Advisory data source/date/status (or unverified reason):
Independent implementation and test evidence:
AI use, verification, corrections and independent defence:
Open issues, remediation and decision:
```

Proposed scoring rubric (instructional, not an official shared template): fundamentals and scope 20; actual dependency/artifact reconciliation 25; BOM structure/semantic checks 20; licensing and decision reasoning 20; independent implementation, documentation and defence 15. Suggested threshold 80/100 with mandatory vetoes: no unsupported license conclusions; no concealed unknowns; no invalid graph accepted; no unverified artifact represented as verified; no unauthorized external action; no weakened tests; and successful independent explanation. A missing official-schema validation is a blocker for a claim of official-format conformance, not permission to call the lab policy a production release gate. Record missing tooling and remediate before a full completion claim.

If you cannot explain graph direction, redraw it and trace a shared dependency. If your BOM differs from installed evidence, reproduce selection and inspect the exact artifact. If license information is missing, preserve it as unknown and research the authoritative source or request review. If a scanner fails, retain the error and mark unverified. If an AI assistant suggests a fix, inspect the diff, independently verify package names, dependencies and license claims, preserve tests, run a fresh verification, and explain every material change. Do not use AI-generated tests as the only oracle. Keep output files private; never pass real internal inventories to an unapproved service. Clean only known scratch directories after retaining required evidence. No destructive cleanup command is needed.

## 18. Summary and next scheduled lesson

An SBOM is scoped inventory evidence. Its quality depends on exact component identity, declared/resolved/installed reconciliation, dependency relationships, format validity and transparent unknowns. SPDX expressions describe licensing assertions; notice preservation and actual obligations require review of authoritative terms and intended use. Artifact hashes, signatures, provenance, vulnerability scans and license reviews answer different questions. A green build, `pip check`, passing functional tests or structurally valid JSON does not establish comprehensive security, compliance or production readiness. Release decisions must tie evidence to specific immutable artifacts and authorized policies.

The twelve numbered lessons of Module 22 have now been introduced in their scheduled curriculum sequence. The next scheduled **file-design** target is `Projects/01-build-and-install-a-local-wheel.md` (category 55/77, module 13/18). The practical project integrates build, installation, artifact inspection, metadata/digest evidence and a local release decision. Study and demonstrate the current lesson's prerequisites and mastery before advancing as a learner. Formal curriculum freeze and project execution require their own evidence; this lesson does not establish that they are complete.
