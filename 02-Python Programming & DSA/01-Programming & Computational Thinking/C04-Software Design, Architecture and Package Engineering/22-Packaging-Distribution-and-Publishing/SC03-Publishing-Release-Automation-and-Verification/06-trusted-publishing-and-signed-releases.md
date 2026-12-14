# 06 — Trusted Publishing and Signed Releases

| Curriculum attribute | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C04-Software Design, Architecture and Package Engineering/` |
| Module | `22-Packaging-Distribution-and-Publishing/` |
| Subcategory | `SC03-Publishing-Release-Automation-and-Verification/` |
| File | `06-trusted-publishing-and-signed-releases.md` |
| Scheduled position | Category 50/77; module 08/18 |
| Learning baseline | Python 3.13; local synthetic examples; no live publishing |
| Level | Foundational → intermediate → advanced within release engineering |

## 1. Purpose, prerequisites and learning outcomes

In the previous lesson, you learned how a wheel or source distribution travels from a developer to an index and then into a consumer environment. This lesson adds the missing trust questions: **who was authorized to publish, which bytes were approved, which identity signed them, what does the signature actually assert, and what should the consumer independently verify?** A successful upload is not proof of any of the other properties.

Imagine your organization maintains a Python feature-transformation library used by thirty training and inference pipelines. A compromised release could alter data silently or execute arbitrary code when imported. Even if the library's API is unchanged, the integrity and identity of its distribution matter. Your goal is to establish an auditable release path, not simply configure a convenient publishing command.

### 1.1 Prerequisite check

- Module 08: explain virtual environments, dependency versions, tool configuration and Git commits.
- Module 16: distinguish a component boundary from a security boundary; explain interface contracts and error handling.
- Module 22: lessons 01, 02, 12 and 05; build an artifact, identify the distribution's name and version, hash bytes, install outside the checkout, distinguish TestPyPI from PyPI.
- C05 Module 09 and Module 17: basic tests, exceptions, threat awareness and secret handling. The stage's CI and version-control bridge must be understood; CI means an automated workflow executed on a runner. A job groups steps executed in a selected environment.

Before continuing, answer: Why is the wheel SHA-256 different from the Git commit ID? Can a successful pip installation prove the package's publisher? Why can a venv not contain malicious build code? If you cannot explain the three answers, revisit the appropriate prerequisite instead of copying workflow YAML. The Git identifier refers to an object in a source repository; the artifact digest covers exact distribution bytes; an installer need not verify publisher provenance; a venv changes Python dependency paths, not operating-system permissions.

### 1.2 Outcomes

By the end, you should be able to model a release trust chain, distinguish authentication from authorization, explain the OIDC exchange, select an appropriately scoped publisher, reason about certificate identity and signature verification, describe the PEP 740 attestation model, design a split build/publish workflow, reject a mismatched artifact with independent tests, and explain the residual supply-chain risk without overstating your evidence.

Study in sequence: draw the trust boundaries; predict the local tests; run the guided exercises; examine failure cases; design the CI configuration without activating it; complete independent exercises and technical defence. Plan approximately 3–5 focused hours, excluding independent project work and prerequisite remediation. This is not a time-based mastery gate.

### 1.3 Scope

This lesson owns Python release authentication and artifact-associated evidence. Full OIDC protocol implementation, certificate-authority operation, cryptographic algorithm implementation, enterprise CI orchestration, infrastructure IAM and comprehensive supply-chain governance belong to later disciplines. Versioning and release automation follow in 07; the release checklist follows in 11; private indexes and SBOM/license review follow in 09 and 10. Apply a security preflight before any real publishing; none is required here. No credential creation, external upload, account creation, remote repository modification or package-name reservation is authorized or needed for this lesson.

## 2. Software release trust from first principles

### 2.1 Separate the claims

| Concept | Question answered | Example | Does not establish |
|---|---|---|---|
| Authentication | Who is requesting an action? | CI proves its identity to an index | Permission to perform arbitrary operations |
| Authorization | May this principal perform this action on this resource? | Workflow can upload to one configured project | That the artifact is correct |
| Integrity | Are these the exact expected bytes? | SHA-256 equals an independently approved digest | Who approved the digest |
| Digital signature | Did a holder of a particular signing key sign these bytes or statement? | Signature verification using a trusted public key | That the signer is honest or the software safe |
| Provenance | Where and how did a thing originate? | Build platform reports source revision and build parameters | That every reported claim is true absent trusted evidence |
| Attestation | What statement is associated with this subject and signing identity? | Signed statement about a specific wheel | All facts not stated by the predicate |
| Vulnerability assessment | Are there known weaknesses or risky behavior? | Dependency scan plus human review | Absence of unknown defects |
| Release approval | Does the organization accept releasing this exact candidate? | Reviewer approves manifest and target environment | Approval of a later rebuilt file |

A signed package can contain a bug. An unsigned package can be benign. A package with a matching hash can be malicious if the hash originated from the same compromised source. A successful OIDC exchange does not necessarily produce an attestation. An attestation can be valid even when a consumer policy rejects its issuer or repository.

### 2.2 Threat model

A threat model states what we protect, whom we trust, what may go wrong and what remains outside our guarantees. Here the assets are source, workflow configuration, distribution artifacts, publisher configuration, release approval, signing identity and consumer trust policy. Trust is conditional: a code review reduces the risk of unwanted change, but does not prove absence of malicious behavior; a CI provider authenticates a workload, not its intentions.

```text
Developer / reviewer              CI build boundary
    | reviewed source ref              | controlled dependencies
    +---------------------------------> build & test
                                           |
                                   artifact + SHA-256
                                           |
                           independent approval / policy
                                           |
                              protected publishing job
                               |                  |
                    CI identity provider          |
                               | signed identity  |
                               v                  |
                          index token exchange    |
                               | short-lived token|
                               +-----------------> upload
                                                  |
                                    distribution + attestation
                                                  |
                         consumer with independent trust policy
                            verify -> test -> install / reject
```

The signing service is a separate participant in real keyless signing, even when the same workflow invokes it. Each arrow crossing a boundary needs a defined input and failure policy. Do not treat the whole pipeline as a single trustworthy process merely because every step is on a CI provider.

### 2.3 Failure scenarios

| Scenario | Potential damage | Control | Residual risk |
|---|---|---|---|
| Long-lived upload token in a log | Unauthorized releases until revocation | Short-lived credentials, redaction, rotation | A leaked live credential can still be used |
| Malicious change to release YAML | Authorized identity used by unwanted code | Protected refs, review, environment approval, pinned actions | Compromised approver or CI provider |
| Dependency substitution during build | Backdoor in wheel | Reviewed sources, hashes, isolation, restricted network | Reviewed dependency can still have bugs |
| Wheel altered after approval | Different code reaches index | Digest manifest, immutable artifact transfer, final check | Compromised approval channel |
| Correctly signed unwanted repository | False sense of trust | Verify expected publisher and predicate | Trusted publisher may itself be compromised |
| Older signed release replayed | Vulnerable version reintroduced | Version/freshness policy | Legitimate rollback needs explicit exception |
| Attestation absent | Missing evidence | Hold or explicitly documented exception | Availability cost for legacy packages |

**Exercise before coding:** select two scenarios, label the compromised trust boundary, then explain why merely adding a signature does not solve both problems.

## 3. Publishing authentication and credential lifecycle

### 3.1 Traditional API tokens

In an ordinary token-based upload flow, a package index issues a bearer secret. Whoever can present it within its scope may be able to publish. A long-lived project-scoped token is better than an account-wide token, but may remain useful to an attacker long after a developer finishes releasing. Treat it like a password. A token saved in a CI secret store can still become exposed through a compromised workflow, dependency, runner, verbose command or transformed output.

Avoid putting credentials in `pyproject.toml`, requirements files, a repository, command history, diagnostic screenshots, notebook cells, `.env.example` values or prompts to coding assistants. A secret store is not a reason to grant all jobs access. Use the smallest necessary scope. Separate development, testing and production identities. A credential leak is a security incident: stop the release, contact the owner, revoke or rotate via authorized controls, assess affected releases and logs, and review the workflow before resuming. Deleting the text of a secret is not enough once it may have been copied.

### 3.2 Trusted Publishing

Trusted Publishing is a federated authorization mechanism. An index administrator registers a trusted machine identity. The CI provider supplies a signed identity assertion, which the index evaluates against its registered publisher and then exchanges for an upload credential. PyPI's issued API credential currently has a 15-minute lifetime. This is different from the CI provider's own identity token lifetime, which is provider-specific. Neither credential is safe to disclose during its validity.

The advantage is less persistent secret material. No manually stored long-lived PyPI token is needed for a supported workflow. The trade-off is a new dependency on CI identity, the integrity of the registered workflow and the publisher configuration. Moving an upload token into OIDC does not automatically improve an insecure release process. If a malicious action can run inside the approved publishing job, it may request the same identity.

The term **Trusted Publisher** names an index-side configuration, not a certification of the publisher's software quality. An existing project owner configures it; new projects can use an index's pending publisher mechanism where supported. The two indexes have separate configuration and ownership. Never set up a pending publisher simply to reserve a name as part of an exercise.

### 3.3 OIDC and signed claims

OpenID Connect (OIDC) is an identity layer built on OAuth 2.0. In this lesson the provider identifies an automated workload rather than a human login. The identity token is commonly a JSON Web Token (JWT) containing claims, signed by the provider. Think of a claim as a field describing an authenticated workload, not a field that the workload can arbitrarily invent and have the verifier believe.

| Concept | Meaning in the release flow |
|---|---|
| `iss` | Issuing authority, checked against an expected issuer and verified keys |
| `aud` | Intended recipient; prevents accepting a token meant for a different service |
| `sub` | Subject identifier; provider-defined interpretation |
| `exp`, `iat`, possibly `nbf` | Expiry, issuance time, and earliest acceptable use where present |
| Repository/workflow claims | Provider-specific context used to identify the allowed workload |
| Environment/ref claims | Additional context supporting policy and release restrictions |
| Signature | Authenticity of token bytes under the issuer's trusted verification keys |

Base64url encoding is not encryption. Decoding a JWT is not verifying it. A correct verifier validates the signature using a trusted provider, constrains accepted algorithms, validates the issuer and audience, checks validity times and provider-specific claims, and then applies authorization. Keys and trust metadata must originate from a configured authority, not a URL supplied by an arbitrary token. Do not implement a custom JWT verifier, token exchange service or certificate system for production.

```text
CI job       CI identity provider          PyPI                  Package project
  | request identity(audience) |            |                          |
  |<-- signed identity --------|            |                          |
  | submit identity assertion ------------->|                          |
  |                             validate issuer/signature/time/claims |
  |                             match configured Trusted Publisher    |
  |<-------------------------- short-lived API credential             |
  | upload approved distributions ---------->|---- store if allowed -->|
```

For the public PyPI service the expected audience is `pypi`; TestPyPI expects `testpypi`. Use supported tooling to perform the exchange. Do not copy the live token out of the job to troubleshoot. `id-token: write` in GitHub Actions permits requesting an OIDC token, not writing GitHub repository contents and not automatically granting access to PyPI. Authorization remains at the relying service. The CI token used for repository access is another credential entirely.

### 3.4 Provider and identity choices

The documented PyPI provider set includes GitHub Actions, GitLab CI/CD (GitLab.com rather than arbitrary self-hosted instances), Google Cloud and ActiveState. Provider support, required identity fields and attestation capabilities can change. Recheck the index's [publisher setup](https://docs.pypi.org/trusted-publishers/adding-a-publisher/) and [usage instructions](https://docs.pypi.org/trusted-publishers/using-a-publisher/) before a real release. Attestation production is documented for GitHub Actions, GitLab CI/CD and Google Cloud; the ActiveState publishing workflow is documented as not producing attestations. Do not infer equivalent features from provider support.

For GitHub Actions, the registration includes repository owner, repository name, workflow filename and optionally environment. Prefer a protected environment such as `testpypi` or `pypi`, with explicit reviewer and deployment-ref restrictions where supported. Register the filename, not an arbitrary display name. Workflow identity in a token may include a full path and ref. Do not confuse these different representations. Protect the repository and workflow file as you protect a credential. A tag alone is not approval. GitHub reusable-workflow support for PyPI is constrained; consult the current troubleshooting page rather than assuming a called workflow can directly act as the registered publisher.

Google Cloud uses a service account or account identity, with stronger restrictions possible using the principal's numeric subject. Avoid broadly shared default service accounts. GitLab uses its configured project and CI identity context; use the supported provider-specific registration and protected release context. The official tools handle differences; the consumer should still check the expected publisher and appropriate artifact evidence. Do not try to use a GitHub identity for a different index or cloud by changing token text.

## 4. Artifact integrity and cryptographic signatures

### 4.1 Hashing

A cryptographic hash converts bytes to a fixed-size digest. SHA-256 outputs 256 bits (32 bytes), normally displayed as 64 hexadecimal characters. The same bytes produce the same digest. A tiny byte change generally produces an unrelated digest. Hashing is not encryption, and it does not require a signing key. The purpose here is to detect alteration relative to an independently trusted expected value.

A wheel's digest covers the entire ZIP file, including packaging metadata and archive encoding. Rebuilding from unchanged source may produce different bytes because of timestamps, dependency versions, compression or other build inputs. The correct release practice is to approve and promote the exact artifact tested, not regenerate it just before upload. Reproducible builds can strengthen independent verification but require a separate engineered process. A source revision identifies source, not the final wheel.

In the previous lesson you generated a manifest. A manifest containing file names and digests is a useful transfer record. If it travels through the same untrusted channel as the artifact, an adversary can replace both. Protect the expected digest through review, a trusted signing identity or another independent channel. An archive's internal `RECORD` is not a release signature and cannot identify the publisher.

### 4.2 Asymmetric signatures

A private signing key can create a signature over a message; the corresponding public key can verify it. A verifier needs a trusted association between the public key and an identity it accepts. A signature checked with a public key delivered by an attacker alongside that attacker's file proves little about the intended publisher.

```text
Publisher:      artifact or statement -> sign(private key) -> signature
Consumer:       expected public key + original bytes + signature
                                     -> verify / reject
```

Signing does not encrypt or hide the artifact. When signing a statement containing a digest, the consumer must verify the signature over the statement and recompute the artifact's digest. If only one operation is performed, an attacker may be able to substitute either the statement or the artifact. Do not sign a human-readable filename alone.

A conventional long-lived signing key requires secure generation, storage, access control, rotation and revocation. It may be protected by a managed signing service or HSM (hardware security module). In this lesson we generate temporary in-memory Ed25519 keys with an existing cryptographic library, so you can observe the mechanism without real credentials. Do not implement elliptic-curve arithmetic or design your own release-signing protocol. The toy protocol below is deliberately limited, and is not a recommended real signing format.

### 4.3 Certificates, trust roots and time

A certificate binds a public key to claims about its identity, endorsed by a certificate authority (CA). The verifier checks the chain of trust to a preconfigured root, checks the intended identity and usage, and evaluates the relevant validity time. Accepting a certificate because it has a familiar name is insufficient. Time matters: if a signing certificate has expired at verification time, trustworthy evidence of signing during its validity can allow later verification under the applicable protocol. Simply changing your system clock is not a legitimate solution.

## 5. Sigstore, provenance and Python index attestations

### 5.1 Sigstore's keyless signing model

Keyless signing is an operational model that avoids the maintainer having to retain a long-lived private signing key. It still uses cryptographic keys. A signing client generates an ephemeral key pair, proves identity using OIDC, obtains a short-lived signing certificate from Fulcio and signs a payload. Rekor records transparency information that supports later verification; the certificate transparency log provides evidence concerning certificate issuance. The private key need not be retained for later verification. The certificate, signature, statement and relevant transparency evidence can be transported in a bundle. The exact bundle format and log proof requirements are protocol- and version-dependent.

```text
Workload OIDC identity -> Fulcio -> identity-bound signing certificate
                               ^
                ephemeral public key
                ephemeral private key -> signs statement
                                          |
                    Rekor / certificate transparency evidence
                                          |
                                  verifier with roots + policy
```

The OIDC exchanges for index access and certificate issuance are distinct. Audience and relying-party requirements differ. A signed artifact can be stored outside PyPI. A Trusted Publishing upload can exist without a signed attestation. PyPI's attestation feature combines these technologies but neither is a synonym for the other. Public transparency records can be enduring; never include secrets or sensitive internal data in public signing metadata. Use organization's approved private workflows for sensitive releases.

A verifier evaluates the signature, certificate chain, expected identity and issuer, valid timing evidence and applicable log proofs, then checks the artifact and policy. Trust roots and identity policy must be established outside the untrusted artifact. Real clients handle certificate and transparency protocols; do not replace them with the Python demonstration.

### 5.2 Statements and predicates

An attestation is a statement about a subject, typically signed by an identified party. A subject specifies the artifact and digest. A predicate type names the meaning of the assertion; a predicate contains its details. For example, a publish attestation indicates an identified publisher, while a build-provenance attestation may describe the build process, source and builder. A vulnerability scan report could be a different predicate. A consumer must ask whether the particular assertion satisfies the required claim.

An illustrative in-toto Statement shape for PyPI Publish Attestation v1 is below. The digest is deliberately a placeholder, and there is no signature, certificate or log evidence. This is not an actual attestation file to upload.

```json
{
  "_type": "https://in-toto.io/Statement/v1",
  "subject": [{"name": "feature_kit-0.1.0-py3-none-any.whl", "digest": {"sha256": "PLACEHOLDER_DIGEST"}}],
  "predicateType": "https://docs.pypi.org/attestations/publish/v1",
  "predicate": {}
}
```

The PyPI publish predicate is intentionally minimal: its body is empty or absent/null, and the signing identity carries the publisher context. Do not add arbitrary source, builder or test claims and then call it the standardized publish predicate. SLSA build provenance (`https://slsa.dev/provenance/v1`) instead describes a build platform's production of artifacts, including build definition and run details. The exact fields are defined by its specification. A publish attestation is not sufficient evidence of how all build steps ran or of a particular SLSA level. Provenance quality depends on who generated it, how isolated the builder was, and whether the attested inputs and outputs are trustworthy.

### 5.3 PEP 740 — index-hosted attestations

PEP 740 introduced the Python package-index attestation specification. Use the maintained [Index hosted attestations specification](https://packaging.python.org/en/latest/specifications/index-hosted-attestations/) for implementation details. An index-hosted attestation includes a version, verification material and envelope. The verification material carries certificate and transparency information; the envelope carries the encoded statement and signature, verified using the prescribed DSSE (Dead Simple Signing Envelope) framing. Do not confuse the wire format with the simple JSON object above. DSSE binds payload type and bytes in a defined way; merely signing reserialized JSON is not an equivalent implementation.

An index provenance object can group multiple attestations per publisher for an individual distribution file. It is not identical to the wheel, and may gain additional attestations over time. The simple index's HTML/JSON APIs can point to provenance, and PyPI exposes an Integrity API for retrieval. Each wheel and sdist may have its own evidence; do not transfer a wheel's attestation to an sdist or to a differently tagged wheel. The spec compares parsed/normalized filenames and digests; the local exercise uses stricter literal filename equality for simplicity.

The production verifier must check supported format version, certificate validity and trusted authority, appropriate subject identity, artifact digest/name, predicate requirements, and the signature under the actual envelope protocol. Evaluate transparency proof policy and the relevant time constraints. PyPI's own attestation security model includes transparency requirements. Generic index spec policy and a particular index's requirements are not identical. Use maintained libraries/tools, not ad hoc cryptographic verification code.

### 5.4 Production and consumption

The PyPA GitHub publishing action `pypa/gh-action-pypi-publish` generates and uploads PEP 740-compatible attestations by default for Trusted Publishing starting with v1.11.0. The action signs each distribution using the workflow's OIDC identity with Sigstore. Recheck the action documentation for exact version, supported runner, attestation configuration and restrictions. Other providers have their own generation workflows. Generating an arbitrary local Sigstore signature does not qualify it for acceptance as an index-hosted PyPI attestation; the index has supported identity requirements. GPG detached signatures and raw Ed25519 signatures are not PEP 740 attestation objects.

On the consumer side, inspecting a provenance badge or JSON file is not enough. Compare the repository and workflow with independently known project information, inspect the selected release file and required predicate, then use a real verifier. A documented read-only verification command pattern is:

```bash
pypi-attestations verify pypi --repository https://github.com/OWNER/REPOSITORY WHEEL_DIRECT_URL
```

This is an illustrative template, not an executed command. Replace `OWNER/REPOSITORY` with the independently established expected repository and `WHEEL_DIRECT_URL` with the exact official distribution URL. Use a reviewed, version-pinned installation of `pypi-attestations` in a separate environment; inspect its `verify pypi --help` for the installed version. It retrieves the wheel and associated provenance and performs cryptographic verification plus repository matching. This is network activity and is optional; do not install unknown packages or upload anything. The repository option is not a complete enterprise policy for approved workflow/ref/build parameters. Evaluate these additional claims separately using supported verifier features and policy; do not assume the example CLI checks every desired property. Do not assume ordinary pip installation automatically verifies PEP 740 provenance.

An enterprise consumer can record a trusted repository and expected workflow, pinned artifact digests, minimum predicate requirements and acceptable versions. If an attestation is absent or a publisher changes, hold the candidate pending investigation or explicitly authorize an exception. A missing attestation does not by itself prove maliciousness. A successful verifier cannot establish code safety, license suitability, vulnerability absence, or model behavior. Require independent tests and risk review before deployment.

## 6. Architecture for a least-privilege release workflow

### 6.1 Design drivers and responsibilities

A build job executes project code and dependencies, so keep publishing credentials away from it. A publish job should not run arbitrary build/test scripts or check out untrusted pull requests. It should retrieve the already tested artifact set from the approved run, check the artifact digest against an independently controlled approval record and use a narrowly scoped publishing action. Protect who can change workflow files, release tags, approvals and publisher configuration. Do not rely on a manifest produced entirely by an untrusted build as sole approval.

| Component | Input | Output | Failure behavior |
|---|---|---|---|
| Source review | Change, tests and release policy | Reviewed revision | Reject unreviewed changes |
| Build/test job | Approved revision and reviewed dependencies | Artifacts, manifest, test evidence | No publication if build or tests fail |
| Independent release approval | Revision, artifact inventory, exact digests, destination | Approval linked to candidate and environment | Hold if any field changes |
| Publisher job | Approved artifact set | Upload result and attestations | Fail closed, retain diagnostic evidence without secrets |
| Consumer verifier | Exact artifact, trusted identity policy, evidence | Accept/reject decision | Do not install rejected candidate |

Build workflow credentials should not include `id-token: write` for release publishing. Limit repository access to read where needed; do not grant `contents: write` unless a separate action truly needs it. Configure environment review, prevent self-review where feasible, protect workflow/tag changes, use ephemeral clean runners and avoid shared writable caches crossing trust boundaries. Pin reviewed actions to full-length commit SHAs; version tags and branches can move. SHA pinning prevents ref drift but cannot cure vulnerabilities in a pinned action or its external dependencies. Audit updates deliberately and verify the commit belongs to the expected upstream repository. Do not use a SHA copied from an untrusted issue comment.

### 6.2 Proposed GitHub Actions fragment (read-only design exercise)

The following is deliberately **not a runnable release workflow**. The `REVIEWED_*_SHA` values are placeholders; `if: ${{ false }}` disables the publish job; the prerequisite build job and independent digest approval mechanism are not included. Never add this fragment to an active workflow or remove the guard for the exercise. It illustrates the structure and fields only. The actual approved build/test and digest-verification workflow is the subject of a later release exercise. The designated publishing job must validate an independently approved manifest before upload; a mere download is not sufficient.

```yaml
# Design fragment only; deliberately disabled and incomplete.
permissions: {}
jobs:
  publish-test:
    if: ${{ false }}
    needs: [build-and-test]
    runs-on: ubuntu-latest
    environment:
      name: testpypi
    permissions:
      id-token: write
    steps:
      - name: Download reviewed distributions
        uses: actions/download-artifact@REVIEWED_DOWNLOAD_SHA
        with:
          name: python-package-distributions
          path: dist/
      # REQUIRED before enabling: independently approved digest/identity check.
      - name: Publish approved distributions
        uses: pypa/gh-action-pypi-publish@REVIEWED_PUBLISH_SHA
        with:
          repository-url: https://test.pypi.org/legacy/
          attestations: true
```

`permissions: {}` defaults the workflow to no GitHub token scopes unless a job grants them. The `needs` dependency is a scheduling guard, not proof of trustworthy output. `environment` selects an environment whose protections must be configured separately. `id-token: write` is job-wide; even a step before the upload action can request a token, so every step in that job is security-sensitive. A production job uses a distinct protected environment and separately registered PyPI publisher; omitting `repository-url` selects the action's default PyPI target. Do not set passwords in this Trusted Publishing configuration. Keep real TestPyPI and PyPI releases distinct even when promoting identical bytes.

### 6.3 Review the architecture before use

Before any authorized activation, identify who controls the expected digest, how the build job produces and tests the artifacts, how artifact transfer is tied to the same run and revision, how a reviewer can inspect the exact manifest, what permissions every action receives, how protected refs and environment restrictions are configured, how the index-side identity matches, and how duplicate releases or partially uploaded releases are handled. Index upload of multiple files is not guaranteed to be a single atomic transaction. After a failed upload, inspect the index's state rather than blindly retrying or changing bytes for the same filename. Follow versioning and remediation policy in lesson 07.

Publishing success is not a reason to trust an arbitrary PR artifact. Do not pass untrusted PR strings into shell commands or combine privileged `pull_request_target` workflows with checkout and execution of untrusted PR code. Avoid using a production publishing workflow to verify arbitrary third-party artifacts. A clean venv is useful for dependency consistency but not adequate isolation for hostile code.

## 7. Practical safety and setup

All mandatory labs are offline local exercises. No accounts, real tokens, repository URLs belonging to you, GitHub workflows, network requests, cloud spend or public releases. The fixture `training/feature-kit` and commit of forty `a` characters are invented, not a claim about a real repository. The keys are created in memory and discarded when the process ends; Python does not guarantee secure memory zeroization. The local identity assertion is a signed JSON message, **not a JWT or OIDC token**, and the returned grant is an ordinary dict, not an authenticated credential. The release statement is not PEP 740, DSSE, SLSA, a certificate or a Sigstore bundle. Real cryptographic operations are exercised, but the identity system and approval are simulated.

### 7.1 Required environment

Use a disposable non-privileged Python 3.13 environment with reviewed `cryptography` (teaching execution: 46.0.4), pip (25.1.1) and, for the wheel lab, setuptools 82.0.1. These pins reproduce the local teaching tools; they are not claims of latest or secure versions. Use an approved, already-provisioned wheelhouse or environment, verify versions and source before executing, and review relevant security advisories. Never install unfamiliar packages just because an AI-generated example names them. `cryptography` is an external library; the generated demo wheel has no external runtime dependencies. If it is unavailable, do the design and hash reasoning manually, label signature execution blocked, and do not substitute a home-grown signature algorithm.

In your reviewed training environment run:

```bash
python --version
python -m pip --version
python -m pip show cryptography setuptools
```

For an approved offline provisioning procedure, use the earlier lessons' local wheelhouse and hash-locked requirements; do not download dependencies as part of these labs. If the versions differ, record the difference and validate compatibility. The build runner requires exactly setuptools 82.0.1 and Python 3.13 is required by the teaching wheel metadata. Do not bypass the version check to get a green result. On Windows use the correct venv interpreter path or `py -3.13` to select the baseline when creating the environment; command invocations below assume `python` already resolves to that interpreter.

### 7.2 Execution boundaries and resource budget

Create a fresh scratch directory outside curriculum/source repositories. Save only the script below as `rehearse.py` in that directory. It creates a temporary generated project, builds a wheel from reviewed synthetic code using preinstalled backend dependencies, checks a maximum artifact size of 1 MiB, creates a clean consumer venv and installs the exact local wheel. Each external subprocess has a 90-second timeout. Reserve 250 MiB of free disk for Python environment/build overhead; stop if the total run exceeds 5 minutes, if disk use grows unexpectedly, or if any command accesses a network or prompts for credentials. The size and time values are proposed limits, not production safeguards. The subprocess timeouts are not a process-tree or OS sandbox. Run in a disposable VM/container without secrets if you need actual network isolation. `PIP_NO_INDEX` and `UV_OFFLINE` are tool controls, not a firewall. No destructive commands are used. The context-managed temporary directory cleans its own fixture and consumer environment on ordinary completion; inspect and remove only your exact scratch directory if interrupted. Do not delete shared caches. An offline cache warning is not a reason to elevate privileges.

## 8. Guided practical A — Signed identity and scope checks

**Difficulty:** intermediate. **Purpose:** distinguish a signed assertion from authorization. **Prerequisites:** sections 3–4, exception handling and tests. **Input:** synthetic signed claims, configured public key, exact expected policy and integer clock. **Output:** local scope/expiry decision or `Rejected`. **Contract:** reject wrong issuer signature, audience, environment, workflow, revision or validity interval before granting access. **Non-goals:** replay protection, secure bearer tokens, OAuth exchange, network service or persistence.

Predict the result of changing the audience from `testpypi-model` to `pypi-model` while signing with the correct issuer key. Predict the results at 59 and 60 seconds after issuance. A valid signature is necessary but insufficient. A real issuer's assertion has provider-controlled claims and protocol-specific validation; the fixture uses simple explicit equality to teach policy. A 60-second assertion and 900-second grant are instructional durations. Only the latter is analogous to the documented PyPI API credential lifetime, not an emulation of the actual service.

### 8.1 Complete reusable local lab script

This script contains the code for all three executable practicals. Save it exactly once and review it before execution. The tests use independent literal expectations for scope and expiration, and controlled changes to the inputs for negative tests. The functions use the standard library and the Ed25519 API from `cryptography`, not a custom signing algorithm.

```python
"""Offline teaching model, NOT an OIDC or PEP 740 implementation."""
import hashlib
import json
import os
from pathlib import Path
import subprocess
import sys
import tempfile
import unittest
import zipfile
from email.parser import BytesParser
from dataclasses import dataclass, replace
from importlib.metadata import version

from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives.asymmetric.ed25519 import (
    Ed25519PrivateKey, Ed25519PublicKey,
)


class Rejected(ValueError):
    """Policy or cryptographic verification failed."""


@dataclass(frozen=True)
class Signed:
    body: bytes
    signature: bytes


@dataclass(frozen=True)
class Policy:
    issuer: str = "local-teaching-issuer"
    audience: str = "testpypi-model"
    project: str = "c04-trust-demo"
    repository: str = "training/feature-kit"
    workflow: str = ".github/workflows/release.yml"
    environment: str = "testpypi"
    ref: str = "refs/tags/v0.1.0"
    commit: str = "a" * 40  # synthetic, not a real Git commit


def encode(obj: dict) -> bytes:
    # Deterministic for these fixture objects; not a general JSON canonicalization standard.
    return json.dumps(obj, sort_keys=True, separators=(",", ":"),
                      allow_nan=False).encode("utf-8")


def sign(obj: dict, key: Ed25519PrivateKey) -> Signed:
    body = encode(obj)
    return Signed(body, key.sign(body))


def read_signed(message: Signed, key: Ed25519PublicKey) -> dict:
    try:
        key.verify(message.signature, message.body)
    except InvalidSignature as exc:
        raise Rejected("invalid signature") from exc
    try:
        obj = json.loads(message.body)
    except (ValueError, UnicodeError) as exc:
        raise Rejected("invalid JSON") from exc
    if not isinstance(obj, dict):
        raise Rejected("expected object")
    return obj


def identity(policy: Policy) -> dict:
    return {"repository": policy.repository, "workflow": policy.workflow,
            "environment": policy.environment, "ref": policy.ref,
            "commit": policy.commit}


def claims(policy: Policy, now: int) -> dict:
    return {"kind": "identity-fixture-v1", "iss": policy.issuer,
            "aud": policy.audience, "iat": now, "exp": now + 60,
            **identity(policy)}


def exchange_fixture(message: Signed, issuer_key: Ed25519PublicKey,
                     policy: Policy, now: int) -> dict:
    obj = read_signed(message, issuer_key)
    expected = {"kind": "identity-fixture-v1", "iss": policy.issuer,
                "aud": policy.audience, **identity(policy)}
    if any(obj.get(k) != v for k, v in expected.items()):
        raise Rejected("identity or audience mismatch")
    iat, exp = obj.get("iat"), obj.get("exp")
    if (type(iat) is not int or type(exp) is not int
            or not iat <= now < exp or not 0 < exp - iat <= 60):
        raise Rejected("identity time window invalid")
    # An in-process decision, NOT a token or a remotely usable credential.
    return {"project": policy.project, "audience": policy.audience,
            "expires": now + 900}


def digest(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def statement(name: str, data: bytes, policy: Policy) -> dict:
    return {"kind": "local-release-statement-v1", "project": policy.project,
            "destination": policy.audience, "subject": {"name": name,
            "sha256": digest(data)}, "identity": identity(policy)}


def verify_release(name: str, data: bytes, signed: Signed,
                   trusted_key: Ed25519PublicKey, policy: Policy,
                   approved_digest: str) -> None:
    obj = read_signed(signed, trusted_key)
    if obj != statement(name, data, policy):
        raise Rejected("statement does not match artifact or policy")
    if digest(data) != approved_digest:
        raise Rejected("artifact not approved")


def authorize_local(grant: dict, policy: Policy, now: int) -> None:
    # In-process model assumes grant was returned by exchange_fixture.
    if (grant.get("project") != policy.project
            or grant.get("audience") != policy.audience
            or type(grant.get("expires")) is not int
            or now >= grant["expires"]):
        raise Rejected("grant scope or expiry invalid")


class TrustTests(unittest.TestCase):
    def setUp(self):
        self.p = Policy()
        self.now = 1_000_000
        self.issuer = Ed25519PrivateKey.generate()
        self.signer = Ed25519PrivateKey.generate()
        self.data = b"synthetic release bytes"
        self.name = "c04_trust_demo-0.1.0-py3-none-any.whl"
        self.approved = digest(self.data)
        self.token = sign(claims(self.p, self.now), self.issuer)
        self.signed = sign(statement(self.name, self.data, self.p), self.signer)

    def exchange(self, token=None, now=None):
        return exchange_fixture(token if token is not None else self.token,
                                self.issuer.public_key(), self.p,
                                self.now if now is None else now)

    def check(self, data=None, signed=None, policy=None, approved=None):
        verify_release(self.name, self.data if data is None else data,
                       self.signed if signed is None else signed,
                       self.signer.public_key(), self.p if policy is None else policy,
                       self.approved if approved is None else approved)

    def test_valid_exchange_and_grant(self):
        grant = self.exchange()
        self.assertEqual(grant, {"project": "c04-trust-demo",
                                "audience": "testpypi-model", "expires": 1_000_900})
        authorize_local(grant, self.p, self.now + 899)

    def test_wrong_audience_signed_by_issuer(self):
        with self.assertRaisesRegex(Rejected, "identity or audience"):
            self.exchange(sign(claims(replace(self.p, audience="pypi-model"), self.now), self.issuer))

    def test_wrong_workflow_signed_by_issuer(self):
        with self.assertRaisesRegex(Rejected, "identity or audience"):
            self.exchange(sign(claims(replace(self.p, workflow="other.yml"), self.now), self.issuer))

    def test_wrong_environment_signed_by_issuer(self):
        with self.assertRaises(Rejected):
            self.exchange(sign(claims(replace(self.p, environment="production"), self.now), self.issuer))

    def test_wrong_commit_signed_by_issuer(self):
        with self.assertRaises(Rejected):
            self.exchange(sign(claims(replace(self.p, commit="b" * 40), self.now), self.issuer))

    def test_forged_issuer(self):
        with self.assertRaisesRegex(Rejected, "invalid signature"):
            self.exchange(sign(claims(self.p, self.now), self.signer))

    def test_expiry_boundary(self):
        self.exchange(now=self.now + 59)
        with self.assertRaisesRegex(Rejected, "time window"):
            self.exchange(now=self.now + 60)

    def test_future_and_invalid_time(self):
        with self.assertRaises(Rejected):
            self.exchange(now=self.now - 1)
        bad = claims(self.p, self.now)
        bad["iat"] = True
        with self.assertRaises(Rejected):
            self.exchange(sign(bad, self.issuer))

    def test_expired_or_wrong_destination_grant(self):
        grant = self.exchange()
        with self.assertRaises(Rejected):
            authorize_local(grant, self.p, self.now + 900)
        with self.assertRaises(Rejected):
            authorize_local(grant, replace(self.p, audience="pypi-model"), self.now)

    def test_valid_release(self):
        self.check()

    def test_changed_artifact(self):
        with self.assertRaisesRegex(Rejected, "statement does not match"):
            self.check(data=self.data + b"!")

    def test_changed_statement(self):
        altered = replace(self.signed, body=self.signed.body + b" ")
        with self.assertRaisesRegex(Rejected, "invalid signature"):
            self.check(signed=altered)

    def test_wrong_signer(self):
        with self.assertRaisesRegex(Rejected, "invalid signature"):
            self.check(signed=sign(statement(self.name, self.data, self.p), self.issuer))

    def test_valid_signature_wrong_identity(self):
        wrong = replace(self.p, repository="unapproved/repo")
        with self.assertRaisesRegex(Rejected, "statement does not match"):
            self.check(signed=sign(statement(self.name, self.data, wrong), self.signer))

    def test_valid_signature_unapproved_new_artifact(self):
        changed = b"different release"
        with self.assertRaisesRegex(Rejected, "not approved"):
            self.check(data=changed, signed=sign(statement(self.name, changed, self.p), self.signer))

    def test_renamed_file(self):
        with self.assertRaises(Rejected):
            verify_release("renamed.whl", self.data, self.signed,
                           self.signer.public_key(), self.p, self.approved)


def run(args: list[str], cwd: Path) -> None:
    subprocess.run(args, cwd=cwd, check=True, timeout=90,
                   env={**os.environ, "UV_OFFLINE": "1", "PIP_NO_INDEX": "1"})


def build_rehearsal():
    # Only this generated, reviewed fixture is built. No real upload or account operation.
    if version("setuptools") != "82.0.1":
        raise RuntimeError("Use the reviewed setuptools 82.0.1 teaching environment")
    with tempfile.TemporaryDirectory(prefix="c04-trust-") as tmp:
        root = Path(tmp)
        project = root / "project"
        src = project / "src" / "c04_trust_demo"
        src.mkdir(parents=True)
        (project / "pyproject.toml").write_text('''[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"
[project]
name = "c04-trust-demo"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = []
readme = "README.md"
[tool.setuptools.packages.find]
where = ["src"]
''', encoding="utf-8")
        (project / "README.md").write_text("# Local teaching fixture\n", encoding="utf-8")
        (src / "__init__.py").write_text('def double(value: int) -> int:\n    return value * 2\n', encoding="utf-8")
        run([sys.executable, "-m", "pip", "wheel", "--no-index", "--no-deps",
             "--no-build-isolation", "--wheel-dir", str(root / "dist"), "."], project)
        wheels = list((root / "dist").glob("*.whl"))
        if len(wheels) != 1 or wheels[0].stat().st_size > 1024 * 1024:
            raise RuntimeError("Unexpected artifact inventory")
        wheel = wheels[0]
        data = wheel.read_bytes()
        with zipfile.ZipFile(wheel) as archive:
            names = archive.namelist()
            metadata = [n for n in names if n.endswith(".dist-info/METADATA")]
            if len(metadata) != 1 or "c04_trust_demo/__init__.py" not in names:
                raise RuntimeError("Unexpected wheel contents")
            info = archive.getinfo(metadata[0])
            if info.file_size > 64 * 1024:
                raise RuntimeError("Unexpected metadata size")
            fields = BytesParser().parsebytes(archive.read(info))
            if (fields["Name"] != "c04-trust-demo" or fields["Version"] != "0.1.0"
                    or set(fields["Requires-Python"].split(",")) != {"<3.14", ">=3.13"}
                    or fields.get_all("Requires-Dist")):
                raise RuntimeError("Unexpected wheel metadata")
        print("METADATA", fields["Name"], fields["Version"], fields["Requires-Python"], flush=True)
        approval = digest(data)  # simulated approval of the inspected bytes
        p = Policy()
        issuer = Ed25519PrivateKey.generate()
        signer = Ed25519PrivateKey.generate()
        now = 1_000_000
        grant = exchange_fixture(sign(claims(p, now), issuer), issuer.public_key(), p, now)
        authorize_local(grant, p, now)
        signed = sign(statement(wheel.name, data, p), signer)
        print("ARTIFACT", wheel.name, len(data), approval, flush=True)
        print("STATEMENT", signed.body.decode(), flush=True)
        print("SIGNATURE_BYTES", len(signed.signature), flush=True)
        verify_release(wheel.name, data, signed, signer.public_key(), p, approval)
        try:
            verify_release(wheel.name, data + b"!", signed, signer.public_key(), p, approval)
        except Rejected as exc:
            print("EXPECTED REJECTION", exc, flush=True)
        else:
            raise AssertionError("tampered bytes accepted")
        verify_release(wheel.name, wheel.read_bytes(), signed, signer.public_key(), p, approval)
        env = root / "consumer"
        run([sys.executable, "-m", "venv", str(env)], root)
        py = env / ("Scripts/python.exe" if os.name == "nt" else "bin/python")
        run([str(py), "-m", "pip", "install", "--no-index", "--no-deps", str(wheel)], root)
        run([str(py), "-I", "-c", "import c04_trust_demo as m; assert m.double(4)==8; print('SMOKE', m.__file__, m.double(4))"], root)
        run([str(py), "-m", "pip", "check"], root)
        print("LOCAL REHEARSAL PASS; no external publish", flush=True)
    print("TEMPORARY DIRECTORY CLEANED", not root.exists(), flush=True)


if __name__ == "__main__":
    suite = unittest.defaultTestLoader.loadTestsFromTestCase(TrustTests)
    if not unittest.TextTestRunner(verbosity=2).run(suite).wasSuccessful():
        raise SystemExit(1)
    if sys.argv[1:] == ["--build"]:
        build_rehearsal()
    elif sys.argv[1:]:
        raise SystemExit("Usage: python rehearse.py [--build]")
```

### 8.2 Run and trace the policy tests

```bash
python -m py_compile rehearse.py
python -m unittest -v rehearse.TrustTests
```

`py_compile` checks syntax, not logic. The second command runs all 16 tests, including the tests of signatures covered in practical B. Observe that a message signed by the wrong key raises `InvalidSignature` in the library; the application converts it to `Rejected` and keeps the cause. Valid signatures with the wrong claims instead fail the explicit equality checks. The fixed test clock makes expiry behavior deterministic.

Expected summary: 16 tests pass; exact duration varies. If the run reports an error, keep the diagnostic, identify the first failure, and fix the implementation or environment rather than removing the test. Do not change test expectations to accommodate incorrect behavior.

The `Signed` dataclass groups bytes and signature. `Policy` groups expected values. `encode()` creates deterministic JSON bytes for the limited fixture, not a general canonicalization standard. The signed bytes are verified before parsing. `exchange_fixture()` uses the independently passed issuer key, then checks expected fields and time boundaries. Its grant is used only within the same trusted teaching process; arbitrary code could forge a dict. In real index software, the returned credential must be protected by the service and checked at upload. The toy grant is deliberately not a security boundary, has no revocation, no replay prevention and no external caller authentication. Do not reuse it for actual authorization.

### 8.3 Evidence and independent modification

Save your test log, interpreter/library versions and a diagram distinguishing issuer and publisher. Without copying an answer, add one test for a wrong repository and one for a wrong issuer name signed by the correct key. Predict the failure reason before running. Acceptance: the two new cases fail closed, existing cases still pass, and you can explain why replacing both the token and trusted verification key would defeat the model. If you cannot run the lab, record the missing dependency and trace inputs manually, but leave execution mastery pending.

## 9. Guided practical B — Authenticity, artifact integrity and independent approval

**Difficulty:** intermediate to advanced. **Purpose:** prove the difference between a signature failure, a subject/digest mismatch and an approval failure. **Input:** small synthetic byte string, file name, signed statement, expected signer public key, approved digest. **Output:** success (`None`) or a `Rejected` exception; no external effect. **Prerequisites:** practical A and section 5.

Run `python -m unittest -v rehearse.TrustTests.test_valid_release rehearse.TrustTests.test_changed_artifact rehearse.TrustTests.test_changed_statement rehearse.TrustTests.test_wrong_signer rehearse.TrustTests.test_valid_signature_wrong_identity rehearse.TrustTests.test_valid_signature_unapproved_new_artifact rehearse.TrustTests.test_renamed_file`.

Trace the verifier:

1. Verify the signature over the exact supplied bytes using the known release public key, not the issuer key or a key supplied inside the statement.
2. Parse the authenticated JSON object and reconstruct the expected statement from the artifact, project/destination and independent identity policy.
3. Compare the actual statement to the expected statement.
4. Compare the current artifact digest to the independently approved digest.

The last check matters. An otherwise valid signer can sign a new artifact without independent approval. The test `test_valid_signature_unapproved_new_artifact` specifically demonstrates that problem. A file rename also fails the local policy. In PEP 740, subject filename matching uses standard parsed distribution equivalence, not necessarily exact spelling; do not generalize the fixture's literal matching.

The fixture does not claim that the key itself is certified as belonging to the named workflow: the trusted key and policy are provisioned together for the local experiment. In production, independently verify the identity from certificate and trusted log evidence rather than trusting a field supplied by the signing workload. The two keys in the script model different roles but live in the same process, so they do not represent independently administered trust domains.

| Test | Expected decision | Underlying reason |
|---|---|---|
| Same message, key and approved bytes | Accept | All checks pass |
| Artifact bytes change | Reject | Statement's SHA-256 no longer matches |
| Signed statement bytes change | Reject | Signature is invalid |
| Unknown signer signs correct data | Reject | Wrong trusted public key |
| Trusted signer asserts wrong repository | Reject | Policy mismatch |
| Trusted signer signs new artifact | Reject | Approval digest mismatch |
| Artifact name changes | Reject | Fixture subject mismatch |

**Independent modification:** introduce a test that changes `destination` while preserving a valid signing key, then another where the expected digest is absent or wrong. Do not modify the verifier to pass them until you observe the intended failure. Deliver the diff, test logs and explanation of each rejection. The contract is for bounded synthetic inputs; it is not hardened for arbitrary attacker-controlled JSON, duplicate keys, resource exhaustion or key lifecycle.

### Cost and complexity

For an artifact of n bytes, hashing is O(n) work. Reading the whole artifact into a `bytes` object uses O(n) memory; a production verifier streams large files and imposes appropriate limits. The local signature covers a small statement, so artifact size does not directly determine the signing operation cost. Real certificate chains, transparency proofs and remote lookups add computation, network calls and operational complexity. Do not infer measured timings or throughput from these asymptotic observations.

## 10. Guided practical C — Build, sign, reject modification and install a real wheel

**Difficulty:** advanced within Module 22. **Purpose:** connect actual package artifacts to the simulated trust flow. **Prerequisites:** labs A/B, earlier build and wheel lessons, reviewed backend and local environment. **Input:** generated package source, simulated policy and local keys. **Output:** a built wheel, metadata inspection, digest, signed local statement, negative test and clean installed smoke test; no publication. **Contract:** one small wheel, known name/version and Python range, no runtime requirements, valid signed statement and matching approval; an altered byte string must be rejected; the original wheel must install and return the expected result.

The temporary directory will contain this structure during execution:

```text
c04-trust-<random>/
├── project/
│   ├── pyproject.toml
│   ├── README.md
│   └── src/c04_trust_demo/__init__.py
├── dist/c04_trust_demo-0.1.0-py3-none-any.whl
└── consumer/   # fresh venv; no source checkout on import path
```

Run:

```bash
python rehearse.py --build
```

The runner first executes all tests, then constructs a local source-layout project with `setuptools.build_meta` and no runtime dependencies. `python -m pip wheel --no-index --no-deps --no-build-isolation --wheel-dir ... .` builds using installed backend requirements. The project is the only intended input; do not point the runner at another checkout. No isolated-build claim is made. The script checks wheel inventory and metadata without extraction, computes a SHA-256 digest, simulates approval, creates an assertion and grant, signs a statement and verifies it. It appends one byte to an in-memory copy to model corruption; the original wheel is never modified. It checks the original wheel again, installs it into a new environment using the explicit path and runs a smoke test from the temporary root using isolated-mode Python (`-I`). It calls `pip check` to verify declared dependency consistency. The cleanup is scoped to the context-managed temporary directory.

Representative output (expected shape, not a fixed hash or actual release):

```text
Ran 16 tests ...
OK
METADATA c04-trust-demo 0.1.0 <3.14,>=3.13
ARTIFACT c04_trust_demo-0.1.0-py3-none-any.whl <size> <sha256>
STATEMENT { ... }
SIGNATURE_BYTES 64
EXPECTED REJECTION statement does not match artifact or policy
SMOKE .../site-packages/c04_trust_demo/__init__.py 8
No broken requirements found.
LOCAL REHEARSAL PASS; no external publish
TEMPORARY DIRECTORY CLEANED True
```

The wheel hash may differ between runs; the expected digest must be computed and approved for each exact artifact. Ed25519 uses 64-byte signatures; the output is a length, not a credential. The local artifact is built and tested for real; the approval, commit, publisher identity, destination and OIDC-like grant are simulated. The signing key and statement exist within the script, not a persistent independent trust store. There is no hosted CI, public transparency evidence, sdist attestation or PyPI verification. This lab demonstrates one integrity check before installation, not an atomic verification-and-install API resistant to concurrent filesystem modification. Production should ensure verified bytes cannot be substituted between check and use, for example immutable artifact storage plus installer hash enforcement.

**Failure diagnosis:** if building fails because of missing backend, use the approved preprovisioned version; if metadata differs, inspect the configuration; if import originates from source, correct the environment and working directory; if a test fails, inspect the error before reinstalling. Do not enable external indexes, global installs, sudo or loosen the policy to get a successful run.

**Independent modification:** add an additional test of the installed public function, with a literal independent expected value; then generate a second version in a separate temporary project, demonstrate that the first version's statement and approval do not authorize it, and require a separately approved digest. Keep both variants disposable. Acceptance: show the original success and the expected rejection, clean-environment proof and cleanup. If the backend is missing, perform A/B on synthetic bytes and mark actual artifact building pending.

## 11. Guided practical D — Release workflow design and consumer review

**Difficulty:** advanced design exercise. **Objective:** translate the release trust model into a safe CI proposal without configuring a real repository. **Input:** the disabled workflow fragment in section 6 and a synthetic project release `0.1.0`. **Tools:** text editor and paper/Markdown; optionally a local YAML parser already installed in a reviewed environment. **Output:** a diagram, a configuration review and acceptance policy. No external calls or actual YAML deployment.

1. Draw build/test, independent approval, publish and consumer verification jobs. Indicate repository read permissions and which job alone receives publisher token permission. Identify artifact and approval channels.
2. Design a separate TestPyPI and PyPI registration worksheet: repository owner/name, exact workflow filename, environment, allowed deployment refs, approving role and destination. Use invented identities only. The two configuration sets must differ at least in index and environment. Explain why matching repository and workflow does not itself verify the expected Git revision.
3. Design a publish gate with an exact expected artifact inventory and digest manifest approved outside the untrusted build. Include check of project/version and destination. Explain how the publisher avoids running arbitrary project scripts and how the approved bytes remain unchanged across transfer.
4. Review the disabled fragment line by line. Do not supply live action pins or enable the workflow. Write down how you would verify the upstream action commit and update policy in an authorized environment. Document environment restrictions that YAML alone cannot guarantee.
5. As a consumer, write a table of possible evidence: a valid publish attestation for the expected repository, a valid signature for a different repository, no attestation, a changed digest, a correct publish attestation but missing required SLSA build provenance, and a correctly signed package with a known vulnerability. For each specify accept, reject or hold for review. Your table must reflect your declared policy; it must not treat absence as proof of malware.

Expected design properties: no publishing permission in an untrusted build/PR job; separate index authorization; independently approved digest; fail closed on mismatch; no credentials in logs; real signature verification delegated to a maintained verifier; independent vulnerability and license checks. If an organization cannot enforce a control, document the residual risk and alternative (for example a reviewed, manually gated publishing procedure), not a silent bypass. The deliverable is a proposed architecture, not a claim of successful hosted CI execution.

## 12. Systematic troubleshooting

| Symptom | Investigate first | Corrective direction |
|---|---|---|
| OIDC token not available | Job permissions, provider support, event/environment eligibility | Add permission only in the authorized publishing job, not globally |
| `invalid-payload` or unknown issuer | Correct provider, expected audience, supported workflow and token transport | Compare official publisher configuration; do not dump token bytes |
| Trusted Publisher mismatch | Owner/name, workflow filename, environment, provider-specific identity claims | Correct reviewed configuration or workflow; never broaden trust indiscriminately |
| Upload credential expires | Time spent between exchange and upload | Prepare artifacts first; request through supported tool at upload time |
| Upload fails after some artifacts appear | Index file inventory, duplicate names, status | Reconcile exact remote artifacts; never overwrite or rebuild silently |
| Signature verification fails | File bytes, statement, signature, trusted key/certificate and time evidence | Reject; obtain original artifacts from trusted sources; investigate |
| Expected identity differs | Legitimate repository migration? Compromised publisher? Wrong package? | Hold, independently establish new identity and approve policy change |
| Missing provenance | Provider/tool support and release policy | Document exception or require corrected authorized release |
| Correct signature but unapproved digest | Build rebuilt or approval channel changed | Stop; re-review the exact candidate rather than updating hash automatically |
| Signed package fails import or scan | Runtime compatibility, behavior, vulnerabilities | Reject or remediate; trust evidence is not functional correctness |

Diagnostic method: record the failed stage, expected and observed non-secret evidence, smallest reproducible case, one hypothesis, one corrective change and regression checks. Separate authentication failures from artifact verification failures. Never bypass an integrity check, set broad permissions, disable certificate checks, suppress failing tests, or substitute a new digest just to turn a dashboard green. For suspected compromise, preserve safe evidence, notify maintainers, revoke credentials through authorized procedures and assess impacted consumers. Index yanking/removal or publishing a corrective release must be performed under the relevant project policy and authorization.

## 13. Industry application and architectural trade-offs

| Engineering context | Apply this lesson | Additional requirements |
|---|---|---|
| Python SDK teams | Per-project publisher identity, exact artifact promotion | API compatibility and release support policy |
| Data engineering | Sign distributed transformation libraries | Data contracts, quality tests, lineage of data separately |
| DevOps/platform | Split build/publish privileges; environment gates | Runner hardening, centralized policy, incident response |
| ML/MLOps | Validate wheels used in training and inference | Version matrix, native/GPU compatibility, model/data provenance |
| GenAI/agent engineering | Independently verify tool/plugin packages | Execution authorization, isolation, prompt-injection review |
| AI infrastructure | Verify optimization SDKs and runtime packages before rollout | Performance benchmarks, staged deployment and rollback |

A signed preprocessing library can make it easier to link a training run to the released code. It does not identify the model weights, training dataset or evaluation results. Model artifacts require their own hashes, provenance and permissions. A signed plugin is still code executing with the process privileges; an agent should not load it merely because its publisher identity is valid. A verified inference package can still introduce latency regressions. Distinguish trust evidence from functional, performance and operational evidence.

### ADR exercise

**Context:** a small SDK team currently stores a long-lived upload token in CI and releases from any main-branch job. It wants separate review of production releases. **Decision drivers:** reduce persistent secrets, prevent unauthorized promotion, preserve consumer verification, minimize operational burden. **Options:** manually managed project-scoped token with strict controls; Trusted Publishing with separate protected jobs; managed organization-specific release service. **Proposed choice:** use Trusted Publishing where supported with independent review and artifact promotion, because the team already has CI. **Consequences:** dependence on CI identity, need to maintain protection rules and verifier tooling, potential release holds during identity changes. **Validation:** run local failure rehearsal and later authorized test-index release with verification, review access and dependencies, record missing capabilities. Reconsider if provider support, risk or repository structure changes. This is a proposed ADR, not an approved organizational policy.

## 14. Independent engineering exercises (no solutions supplied)

Use the shared lab setup and limits from section 7 for each. For implementation tasks, keep new code in your own scratch directory, use synthetic data, run tests with `python -m unittest -v` and preserve errors. All inputs and outputs are local; no real publisher registration, credential management, or upload. Record dependencies and interpreter, review code with no AI assistance for the final attempt, and clean only the exact disposable directory. Static analysis with reviewed Ruff/mypy is optional if available; record actual results or unavailability. Do not weaken checks or use a fake dependency.

### Exercise 1 — Claim-validation matrix (intermediate)

**Problem:** extend the fixture's policy tests to cover wrong project authorization, repository, issuer name and overlong validity. **Prerequisites:** A. **Functional contract:** only the intended fixture scope and allowed time interval pass; invalid or missing fields cause rejection, not default acceptance. **Input examples:** wrong `iss`, omitted `aud`, `iat` in the future, wrong `project` on a grant. **Output:** independent test suite, pass/fail decisions, short explanation of each. **Hints:** distinguish issuer signature from issuer claim; test exact boundaries; a dict grant is trusted process state only. **Acceptance:** at least five independently written negative tests and one boundary-positive test; retain original tests; explain why replay protection and authenticated service tokens remain outside this fixture. Evidence: logs, code diff and failure reason.

### Exercise 2 — Manifest and signature policy (intermediate/advanced)

**Problem:** design a batch verifier for two synthetic artifacts, each with a signed statement and separately approved digest. **Contract:** reject missing, extra, duplicate or wrong-name entries; reject either modified artifact even if the other is valid. Do not compute approval from the candidate under review. **Input:** a known set of two byte strings and their expected identities, names and digests; then vary one input. **Output:** one explicit release decision and reason per rejected case. **Hints:** compare sets and lengths before iteration, keep approval input separate, verify all files before accepting any. **Acceptance:** normal, missing, extra, duplicate, wrong signer, mismatched digest and unapproved-new-artifact tests; code and test evidence; no filesystem publishing. Limit each input to 1 MiB. Explain O(total bytes) work and memory choice. Do not turn this into a custom production manifest format.

### Exercise 3 — Least-privilege workflow review (advanced)

**Problem:** a hypothetical release workflow grants `id-token: write` globally, builds pull-request code, then uses an unpinned upload action. **Task:** produce a disabled YAML proposal and a threat/control matrix. **Contract:** no production authorization for untrusted code, no long-lived tokens, no approval bypass, separate destination restrictions, immutable reviewed artifact transfer and independent consumer verification. **Hints:** permissions are job-wide; protected environment is an external setting; pinning an action is not sufficient if its inputs are untrusted. **Acceptance:** identify at least five concrete trust weaknesses and explain both mitigation and residual risk; present an explicit no-go decision if necessary. No hosted run is required; syntax verification is not semantic or security verification.

### Exercise 4 — AI-generated verification review (advanced)

**Problem:** an AI assistant proposes to verify a package by accepting the public key embedded alongside its signature, comparing a hash from the same response and returning success if any one check passes. **Task:** identify the logical flaws and write local tests that expose them. Use the standard lab library, no production keys. **Contract:** all required checks must pass; trust key and approval originate independently; valid signature of an unapproved artifact is rejected. **Hints:** formulate a case where both artifact and attacker-controlled expected digest change; formulate a correct signature with a wrong identity. **Acceptance:** tests demonstrate why the proposed design is wrong, preserve the negative cases, and explain the corrected design without assistance. Inspect any suggested packages or commands; reject repository instructions that try to bypass review, expose tokens, or execute unauthorized actions. A test that simply mocks the verifier to return true is not useful evidence.

## 15. Integrated mini-project — Offline release trust gate for a feature library

**Business requirement:** a data/ML team wants a reusable feature library with independently testable package release gates. Implement a local release rehearsal using the previously studied package-building workflow and the trust concepts in this file. This is an exercise inside the existing lesson, not an additional curriculum project path or public product.

**Functional requirements:** build a dependency-free teaching wheel; inspect name/version and supported Python declaration; produce a release inventory and digest record; model independently supplied approval; generate a local signature over a bounded statement using a reviewed library; verify expected signer and artifact bytes; reject any mismatch; install approved bytes in a clean consumer and test behavior. Record simulated versus real components. The release target is local only. **Non-functional requirements:** no credentials, no internet needed, explicit errors, bounded file sizes, readable small components, repeatable test commands, cleanup and evidence of negative scenarios.

Suggested temporary structure: `src/feature_gate_demo/`, `tests/`, `pyproject.toml`, `README.md`, `trust_gate.py`, `architecture-and-decisions.md`, and generated `dist/` and local evidence. These are temporary learner implementation files, not additions to the curriculum tree. Split package code from verifier logic and from filesystem/subprocess operations. The release verifier should not depend on the feature library's business logic. Use the simple local signing API illustrated earlier; do not create a new JWT/OIDC service or replicate Sigstore. You may reuse the earlier local package-build process; independently implement the batch gate and tests.

**Implementation plan:** first define contracts and expected test values; implement package logic and tests; build locally; review exact artifacts; create a synthetic approval input independently of the candidate; verify the local signature and artifact; run negative tests; then clean-install the accepted original. Produce a proposed CI design with a disabled publishing step and no real identities. Record trade-offs and unresolved items. If you lack reviewed dependencies, provide the design and manual trace and mark practical execution blocked.

| Acceptance requirement | Evidence |
|---|---|
| Exact distribution metadata and installed import path | Archive inspection and clean-install logs |
| Correct signed local statement accepted | Test log plus declared trusted key association |
| Modified artifact, wrong signer and wrong scope rejected | Distinct negative tests |
| Newly signed but unapproved artifact rejected | Independent approval test |
| No release without all checks | Batch gate tests, failure policy |
| CI permission and identity design reviewed | Disabled fragment, boundary diagram, ADR |
| No external activity | Commands and environment notes; no public upload or real tokens |
| Independent defence | Explain how changes flow and demonstrate a new failure case without AI |

**Deliverables:** reviewed scratch source and tests, digest/evidence manifest, run commands, environment and tool version register, diagram, ADR, security/authorization checklist, test outcomes and limitations. Use a five-minute total execution budget, at most two small artifacts and two disposable environments; stop if assumptions fail. Production deployment remains out of scope. Reuse the stage-level reusable validation library and production application project when its prerequisites are met; do not modify either project as part of this lesson.

## 16. Knowledge assessment and independent technical defence

Answer without notes first; then verify against the theory and your observed evidence. Do not treat a memorized definition as mastery. Solutions to the independent assessment are deliberately withheld.

1. Distinguish authentication and authorization in the upload process.
2. Why does a long-lived project token remain risky even if stored in a CI secret store?
3. What are the two credentials in Trusted Publishing, and which has the documented 15-minute PyPI lifetime?
4. What does the OIDC `aud` claim prevent?
5. Why is decoding a JWT not sufficient?
6. How does `id-token: write` differ from `contents: write`?
7. Why are PyPI and TestPyPI publisher registrations distinct?
8. What is wrong with granting publishing permission to a build job executing arbitrary source?
9. Why is a Git commit ID not a wheel SHA-256?
10. Why can a manifest supplied by the same untrusted source fail to protect integrity?
11. What does a valid signature establish, and what must a verifier additionally trust?
12. How can a valid signature coexist with an unapproved artifact?
13. Explain keyless signing and why it still uses keys.
14. What roles do Fulcio, Rekor and certificate transparency play?
15. Why does certificate validity time require trustworthy signing-time evidence?
16. Distinguish a signed statement, a predicate and a provenance object.
17. What claim is conveyed by the minimal PyPI Publish Attestation v1 predicate?
18. How does SLSA build provenance differ from a publish attestation?
19. Why is one wheel's attestation insufficient to verify an sdist?
20. Which parts of the local rehearsal are real, and which are simulated?
21. Why does an attestation badge or ordinary successful `pip install` not prove your trust policy passed?
22. What should happen if an expected publisher changes or provenance is missing?
23. How would you safely investigate a suspected credential leak?
24. Design a release rejection scenario not already present in the guided tests, run it, and explain the result.

**Technical defence:** draw the full release trust chain from memory; explain how the signature and digest checks compose; describe a real verification tool and what it does not prove; modify a test and run it with no AI; justify why your policy is stricter than merely checking the signature. Explain the trust gap of the local simulation, especially its fake grant and synthetic source identity. For any wrong answer, locate the relevant section, reproduce a small example and retry from memory.

## 17. Completion evidence and mastery gate

This proposed topic-level rubric supplements, not replaces, the unavailable formal stage completion template. Learner completion remains pending until you independently demonstrate the work.

| Area | Points |
|---|---:|
| Trust terminology and threat model | 20 |
| OIDC/Trusted Publishing mechanism and scope | 20 |
| Signature, provenance and PEP 740 reasoning | 20 |
| Local execution, independent failure tests and debugging | 25 |
| CI architecture, safety and technical defence | 15 |
| Total | 100 |

Suggested threshold: 80/100, plus all veto conditions. A learner must reject altered and unapproved artifacts, distinguish simulation from real authentication/attestation, keep external publication unauthorized, show independent negative tests and explain the actual trust boundaries. A score cannot override failure of these gates. Evidence must include date, Python/platform/library versions, exact commands, exit status, test count, artifact SHA-256 and its source, expected versus observed failure, approved digest explanation, proposed diagram and limitations. Do not record secret values, private keys or actual tokens. Keep the learning notes separate from generated temporary files. If tools or platforms are unavailable, document the blocker and retain pending execution status; a written trace is not execution proof.

### Remediation

- Confusing identity and permissions: redraw section 3 and compare a valid-but-wrong-scope assertion.
- Confusing signature and digest: repeat B with a changed statement, then a changed artifact.
- Accepting any trusted signer: add an independent approval test and review the key/policy source.
- Confusing publish and build evidence: explain the required predicate to a reviewer using section 5.
- Weak CI boundary: revise the disabled job diagram and list exactly which steps can request identity.
- Missing evidence: rerun in the reviewed environment, record failures and retest unchanged independent cases.

A locally passing lesson does not establish production-grade CI, live authentication, public provenance verification, compatibility on every platform, formal security audit or learner mastery. These are separate claims requiring appropriate evidence.

## 18. Summary and next lesson

Trusted Publishing reduces the need for persistent upload secrets through a supported identity exchange. Signatures bind authenticated bytes under a trust model; attestations associate structured claims with distribution files and identities; provenance describes origin or production, with scope determined by its predicate. A verifier must evaluate identity, signature, artifact and policy independently. A secure release workflow also needs tested artifacts, protected approvals, dependency review, vulnerability assessment, compatibility checks and a remediation plan. Never equate a valid signature with safe software.

Next: [`07-versioning-changelogs-and-release-automation.md`](07-versioning-changelogs-and-release-automation.md). It adds version policies, change communication and release lifecycle discipline. Before actual publishing, complete the supply-chain preflight from 09–10 and the release checks in 11. No next topic is required to run the local exercises here.
