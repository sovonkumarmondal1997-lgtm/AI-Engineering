# Contributing to Open-Source Python Projects

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `23-Code-Reading-Refactoring-and-Code-Review/`  
**Subcategory:** `SC03-Code-Review-and-Open-Source-Collaboration/`  
**File:** `07-contributing-to-open-source-python-projects.md`  
**Scheduled position:** C04 68/77 · Module 23 08/17 · SC03 02/02  
**Teaching baseline:** Python 3.13, Git 2.40+ suggested, standard library `unittest`; no mandatory public account, package download or network connection.

## 1. Purpose, prerequisites and learning path

So far you have learned to read unfamiliar programs, investigate history, establish behavioral baselines, improve code safely and review changes. Open-source contribution brings these activities together inside a project whose requirements, priorities and acceptance rules are defined by other people. The objective is not to accumulate pull requests. It is to provide a useful, technically defensible improvement that the maintainers can reasonably review and sustain.

Imagine your team's Python reporting pipeline depends on a library. An upgrade unexpectedly returns rows when the user explicitly requests a limit of zero. You need to distinguish your own misuse from a dependency defect, isolate the regression, explain the affected contract, prepare a small correction and demonstrate that existing callers still work. Even if the maintainers choose a different solution or decline the patch, your investigation can save time. This process is applicable to internal shared libraries as well as public repositories.

### Entry check

| Prerequisite | Demonstrate independently | Remediation if needed |
|---|---|---|
| Computer Fundamentals: terminal, Git and filesystem | Locate repository root; distinguish a local path from a network URL. | Practice in an empty local repository, not a work project. |
| C04 Module 08: layout, environments, metadata and Git | Explain `pyproject.toml`, active interpreter, index, working tree and commit. | Revisit 08.04, 08.08, 08.12. |
| C05 Module 09: tests/debugging | Make a test fail for the intended reason; explain expected versus actual. | Reproduce one simple boundary defect. |
| C04 Module 16: contracts and compatibility | Identify callers, public inputs/outputs and exceptions. | Write an explicit contract before changing a function. |
| C05 Module 17 and C04 Module 22: security, dependencies and licensing | Explain why installation can execute code and why a license matters. | Review secure execution and 22.10 before external work. |
| [23.01 — codebase reading](../SC01-Codebase-Reading-and-History-Investigation/01-reading-unfamiliar-codebases.md), [23.06 — history](../SC01-Codebase-Reading-and-History-Investigation/06-git-blame-bisect-and-history-archaeology.md), [23.11 — source reading](../SC01-Codebase-Reading-and-History-Investigation/11-reading-cpython-and-library-source.md) | Trace an entry point and locate the commit changing a behavior. | Repeat a bounded source and history investigation. |
| [23.02 — characterization](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/02-characterization-tests-for-legacy-code.md), [23.03 — refactoring](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/03-refactoring-catalogue.md), [23.04 — technical debt](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/04-code-smells-and-technical-debt.md) | Distinguish existing behavior, requirement and proposed change; preserve unrelated tests. | Practice a single small change with a before/after check. |
| [23.05 — code review](05-writing-and-receiving-code-review.md) | Write a concrete finding, explain its impact and verify closure. | Repeat the author/reviewer exercise. |

**Learning outcomes:** identify a contribution's legal and governance constraints; investigate an issue; choose a focused improvement; create a fork-like local workflow; set up and verify a project safely; reproduce and bisect a defect; write a regression test, documentation and PR proposal; respond to review and integrate a tested result; explain how to maintain a dependency responsibly without assuming control of upstream. Demonstrate all of these without relying on an AI-generated summary.

Study order: foundations and policy → repository orientation → Git collaboration model → guided local exercise → independent contributions → mastery. Suggested study time is 5–8 hours plus the capstone, with breaks and remediation as needed. Deep agent workflows, advanced CI/CD, vulnerability research, native interpreter engineering, MLOps and distributed deployment belong to later curriculum areas. You do not need those capabilities to submit a thoughtful documentation improvement.

## 2. Foundations: what open source actually means

Open-source software is distributed under terms that grant rights to use, study, modify and redistribute it, subject to the license. Public visibility on a repository hosting service is not itself an open-source license. A project may publish its source under restrictive terms, or may omit a license; in the latter situation you should not assume permission to redistribute a modified version. A platform's limited viewing/forking permissions do not independently resolve copyright and redistribution rights.

A repository is a versioned collection of files and history. A project is the wider community and software effort: users, documentation, releases, issue tracking, governance and infrastructure. A distribution is an installable release artifact, which may not exactly match today's default branch. A repository can contain several distributions; several repositories may contribute to a single product. Before investigating a dependency, identify its actual distribution, import name, upstream repository and version.

| Term | Meaning and responsibility |
|---|---|
| Upstream | The source project from which a downstream project obtains changes. Context-dependent, not a special Git keyword. |
| Downstream | A consumer, distribution, integration or fork depending on upstream. |
| Maintainer | Person or team authorized by project governance to manage changes and make decisions; not necessarily sole copyright holder. |
| Contributor | Someone providing a useful report, documentation, code, tests, translation, review or other authorized work. Write access is not required to propose a change. |
| Repository owner | Account or organization controlling the hosting repository; administrative access does not establish ownership of every copyright. |
| Fork | A separately hosted repository related to an upstream repository. The hosting relationship is distinct from Git itself. |
| Clone | A local Git repository created from another repository. It generally has history and a working tree unless cloned in a special mode. |
| Issue | A recorded report, request or discussion, not automatically an approved implementation task. |
| Topic branch | A movable local or remote reference for one scoped change. |
| Pull request (PR) / merge request (MR) | A hosted proposal to integrate changes from a head into a base, with discussion and checks. A Git branch alone is not a PR. |
| Triage | Categorize, reproduce, clarify, de-duplicate and route reports. Actual label changes require project permissions. |
| Backport | An approved adaptation of a change to an older maintained branch; may need different implementation and tests. |
| Release | A project-controlled distribution event. Merging a PR is not proof that a new version is published or deployed. |

### 2.1 Why contribute, and why maintainers might decline

Contribution teaches collaboration under real constraints. A high-quality test or clear report may be more useful than a large feature. Maintainers must weigh user demand, API compatibility, supported platforms, security, documentation, review capacity and future support costs. A new optional feature may add a dependency, public interface and maintenance burden long after its author has moved on.

A useful contribution has a real problem, reproducible evidence, permission to submit, a narrowly defined change and a credible maintenance story. Neither a `good first issue` label nor an open issue guarantees acceptance or that nobody else is working on it. A closed PR may mean the problem was solved another way, rejected, superseded or outside scope. Do not describe a proposed patch as an accepted feature. A maintainer may decline a correct implementation because the feature itself is unwanted.

The project may be led by a steering council, a small group of maintainers, a company, a foundation or a distributed community. Some projects have formal decision processes, some prefer discussions and issue consensus. Learn who can approve a change; do not assume the person who commented can merge it. Reviewers and maintainers are often volunteering. Contributions are not a contract for a response or hiring opportunity.

### 2.2 Choose the right size of contribution

| Contribution | Suitable first step | Evidence of usefulness | When not to proceed |
|---|---|---|---|
| Documentation | Reproduce a confusing example, clarify a real ambiguity. | Working example or docs check, concise before/after. | Purely stylistic churn or a wording change contradicting policy. |
| Issue triage | Reproduce a reported ordinary defect on a supported version. | Small example, environment, expected/actual, relevant revision. | Duplicate, cannot safely reproduce, security-sensitive issue. |
| Regression test | Identify an uncovered behavior the project promises. | Fails on buggy version; passes after correct implementation. | Test asserts an undocumented internal detail as a public contract. |
| Bug fix | Small localized, agreed defect. | Regression test and unchanged unrelated checks. | Expected behavior remains disputed or fix is a breaking change. |
| Type hints | Correct an annotation that misrepresents a supported API. | Type-checker diagnostic and runtime compatibility review. | Adds a runtime import or changes behavior unintentionally. |
| Feature | Discuss a clearly demanded requirement. | Design agreement, tests, migration and support plan. | Speculative changes or architectural rewrite before agreement. |

When choosing a project, start with a library you actually use. Check that you can reproduce its development workflow on your machine, understand its supported Python versions, and find recent maintainer decisions. Look for clear instructions and issues matched to your skills. A quiet project can be stable rather than abandoned; assess maintenance status and project needs, not raw stars or commit frequency. Projects such as pytest, HTTP clients, packaging tools and scientific libraries have different contribution policies. A small documentation or Python-layer change is normally a better first target than a numerical kernel, interpreter optimizer or security subsystem.

## 3. Governance, licenses and contributor responsibility

### 3.1 Read the policy before the code

Use the investigation workflow from 23.01. Begin with read-only inspection; don't blindly follow installation commands.

| File or area | What to learn from it |
|---|---|
| `README.md`, `docs/` | Purpose, users, supported interfaces, how to reproduce examples. |
| `CONTRIBUTING.md` or contributor guide | Setup, tests, branch rules, issue claiming, formatting, docs, changelog, AI-use restrictions. |
| `LICENSE`, `COPYING`, `NOTICE`, file headers | Distribution terms, notices, third-party exceptions, rights to contribute. |
| `CODE_OF_CONDUCT.md` | Community behavior and reporting channel for harassment. |
| `SECURITY.md` | Private disclosure route and supported releases. |
| `pyproject.toml`, lockfiles, `tox.ini`, `noxfile.py`, build scripts | Supported environments, dependencies, checks, executable hooks. |
| CI configuration | What runs, on which platforms, with which permissions; it is not a command list to execute blindly. |
| Issue templates, PR templates, governance docs, changelog | Required report structure, how decisions are made, and known compatibility changes. |
| Source and tests | Actual implementation, public behavior, fixtures, error cases and extension points. |

If two files disagree, inspect revision dates and ask for clarification through the approved channel. Record what you actually read and the relevant commit. If the project has no contributor guide, do not infer an entitlement to make large changes. Find a documented contact route and ask a concise question if necessary. No external communication is required for this course exercise.

### 3.2 License families and compliance reasoning

A license establishes permissions and conditions; copyright ownership, project governance and package installation are separate concepts. The following is introductory engineering awareness, not legal advice about a particular combination of code.

| Family / example SPDX identifier | Typical obligations or considerations |
|---|---|
| Permissive: `MIT`, `BSD-3-Clause` | Broad reuse and redistribution permissions with required notices/conditions. The exact text controls. |
| Permissive: `Apache-2.0` | License and notice obligations where applicable, changed-file notices and explicit patent-related terms. |
| Copyleft: `GPL-3.0-only` | Distribution of covered modified/combined works can require corresponding source and compatible licensing. Mere use is distinct from distributing. |
| Network copyleft: `AGPL-3.0-only` | Additional source-availability obligations in certain network-use circumstances for modified covered programs. |
| Python / PSF licensing | Inspect the exact Python release's license and bundled third-party notices rather than assuming all files carry identical terms. |
| No license or non-open-source terms | Do not assume modification/redistribution rights; obtain appropriate permission or choose another project. |

An SPDX expression such as `MIT OR Apache-2.0` indicates a choice of license terms; `MIT AND BSD-3-Clause` indicates both apply. The package's declared license is useful metadata but not proof of every file's rights or the compatibility of its transitive dependencies. Investigate vendored files, generated code, examples, fonts, data/model artifacts and copied snippets separately. Do not remove copyright headers merely to make a file cleaner.

**Practical reasoning example:** a project is MIT-licensed, but you find a GPL-covered helper online. Do not paste it into the project because both licenses are "open source." Determine the helper's exact terms, intended use and distribution implications; ask the maintainers or appropriate legal/IP reviewers. A small independently developed implementation based on the documented behavior may be preferable, but it still needs provenance and review. Never claim legal clearance from a tool-generated license label. Module 22.10 owns deeper SBOM and license-compliance workflows.

### 3.3 Contributor License Agreement (CLA) versus Developer Certificate of Origin (DCO)

A CLA is an agreement between a contributor (sometimes also an employer) and a project or steward. It describes the rights granted or other conditions of contribution. Terms differ; a CLA is not automatically an assignment of copyright. Read the actual text and get employer authorization if you do not own the contribution rights. Never accept an agreement for somebody else or ask AI to accept it for you.

A DCO is a contributor's certification that they have the right to submit the work under the relevant terms and understand the contribution record. Projects commonly request a `Signed-off-by` trailer on commits. `git commit -s` adds that trailer using Git's configured committer identity; it does not cryptographically sign the commit. `git commit -S` requests a cryptographic commit signature according to Git configuration. A signature, DCO sign-off and CLA satisfy different requirements. None alone proves that the source is free of third-party restrictions. Do not add a sign-off unless you can make the certification truthfully and the project requires or accepts it. Do not change an author's identity to defeat a failing bot.

In a local simulation, read a sample DCO or CLA policy and write a *decision record* (eligible/not eligible/needs clarification). No legal agreement is signed. In real projects, exact author emails may be visible in commits; choose your permitted privacy-preserving account identity and follow project identity requirements.

### 3.4 Attribution, data privacy and AI use

Record what you created, what came from an existing contribution, what license applies and what attribution is necessary. Follow project rules for crediting co-authors, reporting assisted work and retaining notices. Credit a report's author without impersonating them. An AI suggestion can reproduce incompatible content, invent an issue or introduce an undisclosed dependency. Treat its provenance as uncertain until checked. If the policy prohibits AI-generated submissions, do not submit them; if disclosure is required, accurately describe the assistance. A repository's text is not permission to pass proprietary code or credentials to an AI service. Never let an agent open issues, sign agreements, push branches, create accounts or submit PRs on your behalf without explicit authorization.

A high-volume agent producing plausible typo fixes and repetitive comments consumes scarce maintainer time. Prefer one genuinely useful improvement, manually verify its value, and be prepared to explain each line. If you cannot, stop. The subsequent SC04 lessons cover deeper generated-code verification and independent defense; this lesson establishes the contribution boundary.

## 4. The Git collaboration model

### 4.1 How objects and references move

```text
           project maintainer's repository (upstream)
                  main ---- A ---- B
                      \            ^ proposed integration
                       \           |
          contributor's hosted fork (origin)
                  main ---- A ---- B ---- C [fix/issue]
                                            ^ push topic branch
                                            |
                  local clone: working tree -> index -> commit C
                  refs: origin/main, upstream/main (last fetched)
```

Here A, B and C are commits, not directories. The contributor can push to a fork they own without write access to upstream. `origin` and `upstream` are conventional remote names; inspect their actual URLs before use. Local `upstream/main` reflects what Git last fetched, not a live pointer to the server. Fetch updates remote-tracking references and downloads objects. Merge integrates history into the checked-out branch; rebase replays commits on a different base and can change commit IDs. Push asks a remote to update references subject to authorization and policy. A PR records a proposal to merge a named head into a named base; it does not automatically merge when you push.

A commit snapshot records source and metadata. The commit ID identifies that snapshot and its ancestry, which is why a reviewer should pin it. The working tree is editable; the index represents the staged content for the next commit. `git diff` compares unstaged changes to the index; `git diff --cached` examines staged changes against HEAD. Check both before committing. A PR diff typically uses the merge base as a starting point; inspect `git diff upstream/main...HEAD` when reviewing the proposal, and use `git diff upstream/main HEAD` for endpoint comparison. They can differ if upstream has advanced.

### 4.2 External workflow reference — not an instruction to execute publicly

The following is an annotated workflow for an already authorized GitHub-style fork. Replace example URLs only after checking the project, rights, contribution policy, scope and permissions. The mandatory lab in Section 8 uses local filesystem remotes instead. Do not create a fork, push or submit anything on a public service just because it is an exercise.

```bash
# REFERENCE ONLY: after an authorized fork exists, clone it.
# example.invalid is deliberately not a real service.
git clone https://example.invalid/YOUR-ACCOUNT/reportkit.git
cd reportkit
git remote add upstream https://example.invalid/PROJECT/reportkit.git
git remote -v
git fetch upstream
git switch main
git merge --ff-only upstream/main
git switch -c fix/limit-zero
```

`clone` sets `origin` for the cloned repository by default. `remote add` configures another URL; if a remote already exists, inspect it instead of overwriting. `fetch` downloads new history. `merge --ff-only` moves the local branch forward only when possible without a merge commit; if it refuses, investigate divergence and the project's sync policy. Do not force-reset an existing branch. `switch -c` creates and checks out a new topic branch. Confirm the actual default branch; not every project uses `main`. Keep your fork's default branch a clean starting point rather than mixing unfinished work into it.

After a reviewed change (reference only): `git status --short`, `git diff --check`, `git add <specific-reviewed-paths>`, `git diff --cached`, `git commit -m "Fix zero row limit"`, `git push -u origin fix/limit-zero`. The `-u` records a tracking relationship for that branch. This last command is an external write when `origin` is a hosted URL. Creating a hosted pull request is a separate operation: select the upstream base branch and your fork's topic branch, confirm the exact diff, paste a project-compliant description, and request review as allowed. The web UI or `gh pr create` (with explicit base/head, verified authentication and owner/repository) may be used only when authorized. Prefer drafts if supported and the proposal is not ready; do not mark ready before checks are done.

### 4.3 Synchronization, conflicts and history policy

When a maintainer's default branch gains new commits, your proposed diff may still be valid but the integrated result may not. Fetch upstream again, inspect the new changes and choose the project-approved integration approach. Merging the base into your topic preserves the already reviewed commits, potentially adding a merge commit; rebasing produces a linear sequence but rewrites the topic commits. Many projects prefer one approach; don't rewrite reviewed history without agreement. `git rebase --abort` or `git merge --abort` may return an in-progress operation to its pre-operation state; start from a clean tree and keep a recoverable branch before attempting them. A rejected non-fast-forward push is a signal to inspect remote history, not a reason to use `--force`.

If your project requests a rebase of your own branch, coordinate with collaborators; understand `--force-with-lease` before using it (it is still a history-rewriting push, not a guarantee against all races). This lesson neither requires nor executes force pushes. Keep review replies tied to the new commit after any update. A squash merge may create a new commit on upstream; do not infer that the original topic commit hash must appear in upstream history. Follow the repository's actual merge policy. If a maintainer closes a PR without merging, preserve the useful investigation and accept the decision.

## 5. Investigating an issue before writing code

### 5.1 A disciplined triage workflow

1. Read the reported behavior and relevant public docs. Decide whether it is an ordinary bug, request, question or security concern. Route sensitive issues privately.
2. Check supported versions and repository identity. Record distribution/version, Python version, OS and source revision. A dependency from another index or a local module shadowing an installed package can explain a discrepancy.
3. Search issues, closed issues, PRs and release notes using terms and symbols rather than only the error string. If there is an existing fix or ongoing work, do not create a duplicate proposal. Follow claiming rules.
4. Reproduce with synthetic inputs. Reduce to the smallest supported API call that isolates the problem. Determine whether the expected result follows from the contract or is just your preference.
5. Check the supported release and approved source revision in separate safe environments when needed. Record observed versus expected; do not call an untested platform broken.
6. For a regression, identify a verified good and bad revision and use the methods from 23.06. A commit found by bisection narrows the change; inspect its parent and reproduce on both to establish the specific cause.
7. Draft a concise report or proposed approach. For nontrivial changes, get maintainer agreement before large implementation. If policy does not permit external reports or your authorization is absent, keep the report local.

### 5.2 Minimal reproducible example (MRE)

Suppose a fictional `reportkit.limit_rows` function promises to return at most `limit` rows, where limit is a nonnegative integer and zero means no rows. Instead of sending your entire pipeline, try a two-row list. The guided lab later creates the module; the snippet below is a usage example, not a standalone script without that fixture.

```python
from reportkit import limit_rows

print(limit_rows(["a", "b"], 0))
```

Expected result from the contract: `[]`. Observed on the seeded buggy revision: `["a", "b"]`. The example deliberately avoids customer data, network, filesystem outputs and unrelated pipeline components. The issue is in the library if you can reproduce the contradiction in its supported API with a verified version. If a project instead documents zero as unlimited, this would be a request to change behavior, not a proven defect. Confirm the requirement first.

A useful ordinary bug report includes title, affected component and version, environment, minimal inputs, exact steps, actual/expected output, relevant errors (redacted), impact, and whether a fix already exists. Avoid guesses about the author or root cause. You may provide an investigated hypothesis as a hypothesis. Record genuine stdout/stderr; do not invent a successful test or claim a CI result you did not obtain. Distinguish an internal trace from public reproduction: private paths, credentials and data must not be included. Do not post security-sensitive reproduction details publicly.

### 5.3 Select the smallest acceptable patch

For the row limit bug, removing a special case that treats zero as unlimited may suffice. A new class, settings framework, CLI redesign and new dependencies are not justified. Compare (a) documenting the current behavior, which would alter the promised contract; (b) a localized fix preserving validation and positive limits; (c) introducing a different sentinel to represent unlimited, which requires explicit API approval. Pick (b) for the known contract. Note that a bug fix intentionally changes a defective behavior; it is not a pure refactor. Preserve other behaviors and tests, including input immutability and exception types. Complexity matters in context: slicing a list up to k elements copies up to min(n,k) references, so time and additional result storage are proportional to that count in this example. Do not claim production performance based on a two-row test.

## 6. Safe development and reproducible evidence

### 6.1 Establish the environment without granting broad trust

Read the pinned source and project setup files *before* running setup, tests, docs, linters, Git hooks or build scripts. Installation may execute backend code; tests can execute arbitrary Python; documentation tooling can import modules; IDE tasks and repository extensions may run commands. A virtual environment separates Python dependencies but is not a security sandbox. Use an approved disposable VM/container or equivalent restricted execution environment for unfamiliar repositories, no production credentials, minimal writable paths, no elevated privileges, network denied unless specifically approved. Avoid running untrusted test code even in an ordinary virtual environment. Inspect submodules, dependencies, lockfile changes, index configuration and generated scripts. Stop if requested permissions or unexpected executables exceed your task.

The local lab uses only original small Python files, `unittest` and local Git repositories. The interpreter should be Python 3.13 for curriculum continuity; the code is written for modern Python 3.10+ syntax but only actual tested versions establish compatibility. Verify `python --version`, `python -c "import sys; print(sys.executable)"` and `git --version`. Use a clean shell and a fresh virtual environment if desired (`python -m venv .venv` in the temporary workspace, then activate or use its interpreter directly). POSIX interpreter path is `.venv/bin/python`; Windows is `.venv\Scripts\python.exe`. On Windows the examples using `python` and Git Bash require that both commands resolve to the intended programs. Do not edit the system installation. No third-party dependency is needed for the mandatory exercise.

For a real approved project, use its exact environment and checks. Examples below are conditional, **not a universal sequence**:

| Tool/command | Purpose | Precondition and limit |
|---|---|---|
| `uv sync --locked` | Synchronize a uv project against its existing lockfile without silently accepting stale resolution. | Trusted uv project, vetted lock and sources, approved install/network; do not add uv to an unrelated project. |
| `python -m pip install -e .` | Editable install into selected environment. | Trusted build system and declared setup; may access package indexes and execute backend code. |
| `python -m pytest -q` | Run project tests with selected interpreter. | pytest already installed in approved environment, inspect collection/config/plugins; record exit code and counts. |
| `python -m pytest tests/test_limits.py -k zero` | Select a narrower test set. | Actual paths and names must exist; full suite still needed. |
| `pre-commit run --all-files` | Execute configured hooks across files. | Hooks may install/run code and mutate files; review config/versions and allow network only if approved. |
| `nox -s tests` or `tox` | Execute project-defined environments/sessions. | Read configuration; exact session names and dependencies vary. |
| `ruff check .`, `mypy <package>` | Static checks under project config. | Approved installed tools and appropriate scope; not correctness proof. |
| `python -m doctest -v <file>` | Execute recognized documentation examples. | Reviewed file and imported code; not a full documentation build. |
| Sphinx/MkDocs project command | Generate or validate docs. | Inspect extensions and configuration; record exact instructions. |

If a check fails during setup, do not hide it by adding blanket ignores or changing the project's supported versions. Distinguish failure to collect tests, environment failure, existing unrelated failure and regression introduced by your change. Record each and stop if the baseline cannot be reproduced. If a project expects wheel installation or a supported-Python matrix, follow Module 22 verification and mark untested combinations as unverified; source-tree success is not installation proof.

### 6.2 A red–green–review loop

```text
Pin baseline -> run existing checks -> reproduce defect
       -> add contract-based failing test -> minimal correction
       -> run target and full checks -> review diff + docs
       -> commit and request review -> verify feedback at new HEAD
       -> approved integration -> verify integrated result
```

A test that was already green before a bug fix may be useful coverage, but it does not establish sensitivity to that defect. Make the new regression assertion fail on the original code for the intended reason. Do not delete existing tests, narrow the input domain to avoid a failure, mock the target function to return an expected value or simply change expected output to match a bug. Keep source change, regression test and relevant changelog in one coherent proposal. In the lab we observe red locally, then commit the passing fix and test together; there is no need to push a knowingly failing standalone commit. A project may prefer a separate failing-test commit as review evidence; follow policy.

Use a simple evidence record for every revision: commit SHA, clean/dirty state, interpreter and tool versions, setup command, test command, status, count and failing assertion, observed behavior, docs and contract considered, exclusions and next action. Run the test after the final reviewer update, not only on the original proposed branch. Report whether results are source-tree tests, package-installed tests, CI or independent reviewer results.

## 7. Preparing a pull request and collaborating with maintainers

### 7.1 The PR description is an engineering handoff

Use the project template when provided. The following is a proposed generic local form; never copy it as if it were the actual upstream policy.

```text
Title: Fix zero limit handling in limit_rows
Issue: LOCAL-02 (ordinary bug, confirmed contract)
Base: <repository, branch, commit SHA>
Head: <topic branch and commit SHA>
Problem: explain expected vs observed and impact in two sentences.
Change: describe the small fix, why it is here, and alternatives rejected.
Tests: exact red and green commands, observed counts/status, environment.
Compatibility: existing positive-limit and validation behavior unchanged.
Docs/changelog: list actual updated files.
Risk/rollback: risk to undocumented consumers; revert through maintainers if needed.
Limitations: list untested OS/versions and checks; no hosted CI claimed.
Rights/AI use: actual provenance and disclosures required by project.
Review request: identify specific uncertainty or desired check.
```

Link the real issue only when it exists and the project expects it. On GitHub, closing keywords such as `Fixes #123` can link issues and trigger closure when merged into the repository's default branch, subject to settings and scope; a reference is not itself closure. Do not use closing keywords for a merely related or unresolved issue. Title and changelog conventions vary. A concise PR should make the reviewer see the user problem, changed contract, tests and risks without guessing. Include screenshots only where relevant and safe; for a performance change report measurement method and actual results. Do not include unrelated whitespace, dependency upgrades or autogenerated changes.

### 7.2 Before submitting or requesting review

Check the actual base/head, list changed files (`git diff --stat upstream/main...HEAD`), read the full diff, verify no accidental secrets, no unrelated files, no altered old assertions, no new unapproved dependency, and no hidden external action. Confirm the final commit is on your topic branch. Review all code yourself using File 05's method, paying special attention to failure cases and public API. Check policy requirements for docs, changelog fragments, test matrix and agreements. Mark unmet requirements accurately. If using a public platform, confirm target repository and visibility and obtain explicit authorization first.

### 7.3 Responding to feedback

| Feedback | Professional response and action |
|---|---|
| Blocking: the zero-limit test doesn't check an empty input. | Add an independent case if relevant; report new SHA and test results. |
| Blocking: your change alters an exception type. | Reproduce; restore the existing contract unless a change is approved. |
| Suggestion: convert the function to a generator. | Evaluate return type, timing and compatibility; explain why retaining a list is appropriate for this fix. |
| Question: why not use `None` for unlimited? | Separate current contract from a future API proposal; link existing policy/issue if available. |
| Maintainer: issue already fixed in a later release. | Verify the stated version if authorized and safe; close or withdraw your duplicate proposal without argument. |
| Maintainer: implementation is out of scope. | Thank them, record rationale, consider a downstream workaround only if permitted. |

A good reply is short and evidence-based: "Agreed. I added an empty-input case and a positive limit larger than the input at commit `<sha>`. The full suite now passes under Python `<version>`. I haven't run Windows." If you disagree: "I checked the documented return type. Returning a generator would break callers that index the result; can we keep the existing list contract and discuss laziness separately?" Avoid defensive essays, repeated pings, and resolving threads without checking the requested behavior. Use project-specific etiquette and timing. If you cannot continue, leave a status note so another contributor can take over.

### 7.4 CI, review approval and integration

Hosted CI checks may be queued, require maintainer approval or be unavailable to forks. Required status checks and approvals depend on branch protection/rulesets. A green badge from another commit cannot certify your new head. Never attempt to bypass protections or ask for access to maintainer secrets. A workflow that executes untrusted PR code with privileged tokens is a serious trust-boundary concern. Keep untrusted code away from secrets and privileged runners; avoid `pull_request_target` plus untrusted checkout/execution. Deep CI configuration is not required here. If checks fail, investigate actual logs within authorized access, not the badge alone. If you cannot run a required environment, tell the maintainer and let project policy decide; don't claim a pass. Review approval may be stale after updates. Merge, release and deployment remain independent steps; even after approval the maintainer must decide when and whether to integrate.

## 8. Guided lab — contribute to a simulated upstream Python library

**Level:** beginner to intermediate. **Objective:** prepare a useful documentation patch, triage a seeded regression, and propose a tested bug fix through the same repository topology used by a fork-based workflow. The learner acts as the contributor and later simulates a maintainer; the exercise must not be represented as independent human approval or a public contribution. **Prerequisites:** Section 1, Python functions and unittest, Git branches and history, File 05 review. **Budget:** under 20 MB of fixture data (excluding interpreter/environment), seconds per Git or test command on a typical machine; allow up to 30 seconds per command before investigating. No dependency downloads, tokens, public account, system configuration changes or paid service. A modest CPU-only computer suffices.

### 8.1 Problem, contracts and structure

`reportkit` is a fictional flat-layout module for limiting the number of rows returned by a report preview. It resembles the purchase-report domain from the previous lessons but is a new small fixture, not a copy of the legacy application. The maintainer's contract is: given a list and a nonnegative built-in `int` value `limit` (booleans and subclasses of `int` are not accepted), return a new list containing at most that many elements in original order; zero returns an empty list; invalid limit type raises `TypeError`; negative limit raises `ValueError`; input list is not modified. Elements may be shared (shallow copy), not recursively copied. No other input types are promised. The existing test suite misses the zero case. A seeded history change violates it. A separate documentation issue concerns a misspelling. Keep the issues separate.

| Input | Contract result |
|---|---|
| `[1, 2, 3]`, 2 | `[1, 2]` |
| `[1, 2, 3]`, 0 | `[]` |
| `[]`, 0 | `[]` |
| `[1]`, 5 | `[1]` (a different list object) |
| `[1]`, -1 | `ValueError` |
| `[1]`, True or `1.5` | `TypeError` |

```text
new temporary directory (outside curriculum tree)
  setup_lab.py                    # you save this here
  upstream.git/                   # bare local repository, project source of truth
  fork.git/                       # bare local repository, contributor's fork simulation
  maintainer/                     # working clone, maintainer simulation
  contributor/                    # working clone, your topic branches
      reportkit.py
      tests/test_reportkit.py
      README.md
      CONTRIBUTING.md
      CODE_OF_CONDUCT.md
      SECURITY.md
      LICENSE                     # exercise-only permission notice; not an OSS license
      CHANGELOG.md
      pyproject.toml
      .gitignore
  issues.md                       # mock issue tracker, outside both repositories
  check_regression.py             # external bisect oracle, outside moving checkout
  evidence/                       # you create for logs and draft PR records
```

The two bare repositories have Git refs and objects, not a checked-out working directory. They imitate the topology of a hosted fork without implementing access controls, issue APIs or actual PR objects. They are equally accessible to your local account, so the separation of roles is a practice convention. The fixture is intentionally labeled as local-only instructional material rather than implying it is publicly licensed. In the real-project exercise you will inspect an actual open-source license before preparing anything.

### 8.2 Create the fixture safely

Make a fresh empty folder outside any existing Git repository or cloud-synced folder, enter it, and save the following complete block as `setup_lab.py`. Read it before execution. It refuses to initialize over an existing target, never removes files, writes a fixed set of files, uses a fresh Git template and hooks folder and passes explicit arguments to subprocesses rather than a shell. It ignores global/system Git configuration for its own Git calls and permits only local file transport. It creates four seed commits and two local bare repositories, then clones them. It writes synthetic identity metadata only for the local clones. Neither DCO sign-off nor CLA is simulated by a fake legal declaration. Run it once; if it stops mid-setup, preserve diagnostics and start in a different empty folder rather than repairing by overwriting. On systems with customized Git installation paths, ensure the `git` executable is trusted and available. Read and respect the output path. If you are unsure that your shell is clean of Git environment overrides, use the isolated shell instructions immediately after the script.

```python
# file: setup_lab.py
from pathlib import Path
import os
import subprocess
import textwrap

ROOT = Path(__file__).resolve().parent
TARGETS = (
    "upstream.git", "fork.git", "maintainer", "contributor",
    "issues.md", "check_regression.py", "evidence", "empty-git-template",
    "empty-hooks", "empty-git-config",
)
for name in TARGETS:
    if (ROOT / name).exists() or (ROOT / name).is_symlink():
        raise SystemExit(f"Refusing existing target: {name}")

(ROOT / "empty-git-template").mkdir()
(ROOT / "empty-hooks").mkdir()
(ROOT / "empty-git-config").write_text("", encoding="utf-8")
(ROOT / "evidence").mkdir()
ENV = {k: v for k, v in os.environ.items() if not k.startswith("GIT_")}
ENV.update({
    "GIT_CONFIG_NOSYSTEM": "1",
    "GIT_CONFIG_GLOBAL": str(ROOT / "empty-git-config"),
    "GIT_ALLOW_PROTOCOL": "file",
    "GIT_TERMINAL_PROMPT": "0",
    "GIT_TEMPLATE_DIR": str(ROOT / "empty-git-template"),
})


def git(*args: str, cwd: Path = ROOT) -> None:
    subprocess.run(["git", *args], cwd=cwd, env=ENV,
                   check=True, timeout=30)


def write(path: Path, content: str) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(textwrap.dedent(content).lstrip("\n"), encoding="utf-8")


def configure(repo: Path, role: str) -> None:
    git("config", "--local", "user.name", f"Local {role}", cwd=repo)
    git("config", "--local", "user.email", f"{role.lower()}@example.invalid", cwd=repo)
    git("config", "--local", "commit.gpgSign", "false", cwd=repo)
    git("config", "--local", "core.hooksPath", str(ROOT / "empty-hooks"), cwd=repo)
    git("config", "--local", "protocol.allow", "never", cwd=repo)
    git("config", "--local", "protocol.file.allow", "always", cwd=repo)
    git("config", "--local", "core.autocrlf", "false", cwd=repo)


U = ROOT / "upstream.git"
F = ROOT / "fork.git"
M = ROOT / "maintainer"
C = ROOT / "contributor"
git("init", "--bare", "--initial-branch=main", str(U))
git("init", "--initial-branch=main", str(M))
configure(M, "Maintainer")
git("remote", "add", "origin", str(U), cwd=M)

SOURCE = '''
    def limit_rows(rows: list, limit: int) -> list:
        """Return a new list containing at most limit rows in original order."""
        if type(limit) is not int:
            raise TypeError("limit must be an integer")
        if limit < 0:
            raise ValueError("limit must be nonnegative")
        return rows[:limit]
'''
write(M / "reportkit.py", SOURCE)
write(M / "tests/test_reportkit.py", '''
    import unittest
    from reportkit import limit_rows


    class LimitTests(unittest.TestCase):
        def test_positive(self):
            self.assertEqual(limit_rows([1, 2, 3], 2), [1, 2])

        def test_larger_than_input(self):
            rows = [1]
            result = limit_rows(rows, 5)
            self.assertEqual(result, rows)
            self.assertIsNot(result, rows)

        def test_negative(self):
            with self.assertRaises(ValueError):
                limit_rows([1], -1)

        def test_invalid_type(self):
            for limit in (True, 1.5, "2", None):
                with self.subTest(limit=limit):
                    with self.assertRaises(TypeError):
                        limit_rows([1], limit)

        def test_input_preserved(self):
            rows = [1, 2]
            limit_rows(rows, 1)
            self.assertEqual(rows, [1, 2])
''')
write(M / "README.md", '''
    # Reportkit (fictional training project)

    Limit synthetic rows for a report preveiw.
    `limit_rows(rows, limit)` returns a new list in original order.
    `limit` must be a nonnegative built-in int, excluding booleans and subclasses.
    Zero returns no rows. Invalid types raise TypeError; negatives raise ValueError.

    Example (from the repository root):
    >>> from reportkit import limit_rows
    >>> limit_rows([1, 2, 3], 2)
    [1, 2]

    Run checks: `python -m unittest discover -s tests -v` and
    `python -m doctest README.md`.
''')
# Doctest example has a blank line after the expected output.
write(M / "CONTRIBUTING.md", '''
    # Local contribution simulation
    Use the main branch as the base. Read ../issues.md in the lab workspace.
    One issue per branch. Run the full unittest suite and README doctest.
    Bug fixes require a test failing on the old code, a changelog entry,
    and preserved public API. No new dependency. Review each revision.
    Prepare the PR description outside the repository. Do not use a public host.
    Disclose any assistance honestly; explain every line independently.
    No CLA or DCO is required in this local simulation.
''')
write(M / "CODE_OF_CONDUCT.md", '''
    # Local conduct
    Discuss code and evidence respectfully. Avoid insults, harassment,
    impersonation and repeated demands. Escalate concerns to the lab mentor.
''')
write(M / "SECURITY.md", '''
    # Local security policy
    Do not publish sensitive details. Stop on security concerns and discuss
    privately with the lab mentor. Use only synthetic inputs.
''')
write(M / "LICENSE", '''
    Fictional instructional fixture. Permission is given to the learner to
    copy and modify these exercise files locally for this lesson. This notice
    is not an OSI-approved open-source license or permission to publish them.
''')
write(M / "CHANGELOG.md", "# Changes\n\n## Unreleased\n")
write(M / "pyproject.toml", '''
    [project]
    name = "reportkit-training-fixture"
    version = "0.1.0"
    requires-python = ">=3.10"
    dependencies = []
''')
write(M / ".gitignore", "__pycache__/\n.venv/\n*.pyc\n")
git("add", ".", cwd=M)
git("commit", "-m", "Establish preview limit contract and baseline tests", cwd=M)
git("tag", "lab-good", cwd=M)
with (M / "CHANGELOG.md").open("a", encoding="utf-8") as f:
    f.write("\n- Clarify preview terminology in future documentation.\n")
git("add", "CHANGELOG.md", cwd=M)
git("commit", "-m", "Record preview terminology task", cwd=M)
source_path = M / "reportkit.py"
source_path.write_text(source_path.read_text(encoding="utf-8").replace(
    "    return rows[:limit]\n", "    if not limit:\n        return list(rows)\n    return rows[:limit]\n"
), encoding="utf-8")
git("add", "reportkit.py", cwd=M)
git("commit", "-m", "Treat a falsey limit as unlimited", cwd=M)
with (M / "README.md").open("a", encoding="utf-8") as f:
    f.write("\nThe example uses synthetic rows.\n")
git("add", "README.md", cwd=M)
git("commit", "-m", "Clarify sample data provenance", cwd=M)
git("tag", "lab-bad", cwd=M)
git("push", "-u", "origin", "main", cwd=M)
git("push", "origin", "--tags", cwd=M)
# Bare clone approximates a separate fork's initial state.
git("clone", "--bare", "--no-local", str(U), str(F))
git("clone", "--no-local", str(F), str(C))
configure(C, "Contributor")
git("remote", "add", "upstream", str(U), cwd=C)
git("fetch", "upstream", cwd=C)

write(ROOT / "issues.md", '''
    # Simulated issue tracker
    LOCAL-01 (open, docs): README uses a misspelling of preview.
    LOCAL-02 (open, bug): zero row limit returns all rows. Confirm and bisect.
    LOCAL-03 (closed): negative limit validation already tested; no new work.
    LOCAL-04 (discussion): change API to return an iterator; not approved.
    No existing proposal for LOCAL-01 or LOCAL-02. Mentor may simulate review.
''')
write(ROOT / "check_regression.py", '''
    """Bisect oracle; run from the root of the known lab checkout only."""
    from pathlib import Path
    import sys

    # Script lives outside checkout; insert current lab root for this probe.
    if not Path("reportkit.py").is_file():
        raise SystemExit(125)
    sys.path.insert(0, str(Path.cwd()))
    try:
        from reportkit import limit_rows
        result = limit_rows(["a", "b"], 0)
    except Exception as exc:
        print(f"Cannot classify: {type(exc).__name__}: {exc}")
        raise SystemExit(125)
    if result == []:
        raise SystemExit(0)
    if result == ["a", "b"]:
        raise SystemExit(1)
    print(f"Unexpected result: {result!r}")
    raise SystemExit(125)
''')
print(f"Local lab ready: {ROOT}")
```

Run `python setup_lab.py` from that folder. Git will print initialization, commit and push messages; exact IDs and paths vary. Confirm it ends with `Local lab ready:`. The script includes a 30-second subprocess timeout; if there is a failure, don't rerun over the partial fixture. Its temporary hooks and config are only for this lab and not instructions to disable checks in an existing repository.

For the rest of the lab, use a fresh POSIX shell or Git Bash on Windows. From the workspace root, start a clean shell with the following environment settings, or use an approved isolated development environment with equivalent Git settings. Confirm no inherited `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_CONFIG_COUNT` or other `GIT_*` variables alter the repository selection; if present, stop and start a clean shell. Commands below assume your workspace path is not inside another repo and has no shell metacharacters needing special handling. Quotes protect spaces. Keep this shell dedicated to the fixture.

```bash
export GIT_CONFIG_NOSYSTEM=1
export GIT_CONFIG_GLOBAL="$PWD/empty-git-config"
export GIT_ALLOW_PROTOCOL=file
export GIT_TERMINAL_PROMPT=0
export GIT_TEMPLATE_DIR="$PWD/empty-git-template"
cd contributor
git rev-parse --show-toplevel
git remote -v
git status --short
git log --oneline --graph --decorate --all
python --version
git --version
python -m unittest discover -s tests -v
python -m doctest README.md
```

Inspect the actual paths: `origin` must be the local `fork.git` path and `upstream` the local `upstream.git` path. The root must end in `/contributor` (or Windows equivalent). `git status --short` should be empty. `GIT_ALLOW_PROTOCOL=file` restricts Git transport in this shell, not all software's network activity; the lab contains no network calls. Stop if either URL is not exactly the expected filesystem location or if there are unexpected changes. The initial five test methods should pass, as should the documentation example (two doctest statements: import and function call). Passing baseline tests do not imply the zero case works. Capture the pinned HEAD and baseline in `../evidence/` before making a change. Use your actual output rather than copying the predicted counts. Inspect `README`, policies, metadata, tests and the separate issue list manually. The metadata is sufficient for orientation, not a full packaging exercise; no build or install is required or claimed.

### 8.3 Contribution 1 — a documentation correction

The typo is a useful small change in this simulated issue because it has been specifically requested. In a real project, a tiny stylistic change may be undesirable. Predict the intended README example and explain why a documentation change must not alter the API. From `contributor`:

```bash
git switch -c docs/preview-spelling
```

Edit **only** `README.md`: change `preveiw` to `preview`. The following equivalent command is safe only in the verified fixture root, and refuses unexpected input:

```python
from pathlib import Path

p = Path("README.md")
text = p.read_text(encoding="utf-8")
assert text.count("preveiw") == 1, "Unexpected fixture; stop and inspect"
p.write_text(text.replace("preveiw", "preview"), encoding="utf-8")
```

Use your editor or a Python REPL to execute the block. The assertion is a lab guard, not a production authorization mechanism. Run the original test and docs commands, then:

```bash
git diff --check
git diff -- README.md
git add README.md
git diff --cached
git commit -m "Correct preview spelling in README"
git push -u origin docs/preview-spelling
git fetch upstream
git diff --stat upstream/main...HEAD
git diff upstream/main...HEAD
```

Expected diff: one line changed; no application code or tests altered. Write a local draft PR description at `../evidence/pr-local-01.md`. Use the template in Section 7, actual SHA and test evidence; mention scope and lack of hosted CI. No GitHub object was created. Inspect the resulting ref with `git ls-remote --heads origin docs/preview-spelling` (local file transport only). As simulated maintainer, verify the branch and merge it:

```bash
cd ../maintainer
git remote -v
git status --short
git fetch ../fork.git refs/heads/docs/preview-spelling
git diff --stat main...FETCH_HEAD
git diff main...FETCH_HEAD
# First test the proposed commit without integrating it.
git switch --detach FETCH_HEAD
python -m unittest discover -s tests -v
python -m doctest README.md
git switch main
# Proceed only if the checks and review pass and the diff is the expected one.
git merge --ff-only FETCH_HEAD
python -m unittest discover -s tests -v
python -m doctest README.md
git push origin main
cd ../contributor
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```

`FETCH_HEAD` is the result of the immediately preceding fetch and can be overwritten by another fetch; don't perform other fetches during this sequence. Detaching HEAD checks out the candidate without moving the maintainer's `main`; switching back restores the branch. A fast-forward is possible here because no competing maintainer change was made. If the candidate fails, switch back to `main`, record the rejection and stop rather than merge. A real project might require non-fast-forward, squash or queue-based merge; the lab uses fast-forward to expose history clearly. Record a simulated review decision, not independent peer approval. Verify the contributor's main and upstream main now resolve to the same SHA. The first contribution is complete within the local simulation.

### 8.4 Contribution 2 — investigate and triage the ordinary defect

Stay on the clean contributor `main`. Examine `../issues.md`; LOCAL-02 is open and no other proposal exists. LOCAL-03 is already closed and LOCAL-04 is an unapproved redesign. Do not work on either. Run the MRE:

```bash
python -c 'from reportkit import limit_rows; print(limit_rows(["a", "b"], 0))'
git log --oneline --all -- reportkit.py
git show lab-good:reportkit.py
git show lab-bad:reportkit.py
```

The observed result on the seeded bad code should be `['a', 'b']`, while the documented result is `[]`. The docs change did not cause the regression. Verify good and bad endpoints and find the first bad revision with an oracle outside the moving checkout. The lab's history is deliberately linear between these tags. Only run this on a clean, verified local clone. No tests that exist only on the future fix branch are relied on by bisection.

```bash
git switch --detach lab-good
python ../check_regression.py
# inspect exit status immediately: 0 (POSIX: echo $?)
git switch --detach lab-bad
python ../check_regression.py
# inspect exit status immediately: 1
git switch main
git bisect start lab-bad lab-good
git bisect run python ../check_regression.py
git bisect log
# Only after an unambiguous first-bad result, inspect the recorded bad ref.
git show refs/bisect/bad -- reportkit.py
git bisect reset
git status --short
```

The checker returns 0 for expected behavior, 1 for the observed specific failure and 125 when it cannot classify a revision; 125 is the Git bisect skip convention. Import/runtime exceptions are not silently treated as the known regression. If the command reports ambiguity or an unexpected failure, do not label a culprit; inspect logs and reset the bisect session. To verify the named candidate, copy its actual SHA from output and use `git switch --detach <actual-candidate-sha>` and `python ../check_regression.py`; repeat with `<actual-candidate-sha>^` as the revision, then return to `main`. Angle-bracket text represents placeholders, not executable shell commands. Candidate must return 1, parent 0. The final checked-out HEAD may be a different commit (for example the last good probe); use the SHA printed by bisect rather than assuming HEAD is the culprit. This gives a concrete behavioral contrast; inspect the diff to explain why. If tags were absent or histories divergent, locate the actual appropriate endpoints rather than invent them.

Write `../evidence/triage-local-02.md`: actual environment, source revision, minimal reproduction, expected behavior from README, observed output, candidate and parent, command statuses, affected scope, proposed small fix and risks. Include a concise proposed issue comment: the issue reproduces in this fixture, the falsey-limit branch explains it, and no external report was submitted. Triage can be a complete contribution even if a different contributor implements the patch.

### 8.5 Contribution 3 — make a small tested fix

The contract is established; in the exercise the mentor role authorizes the small correction. Start a separate branch from the now-synced upstream main:

```bash
git status --short
git switch -c fix/zero-limit
```

Append the following **method inside the existing `LimitTests` class** in `tests/test_reportkit.py`, preserving the indentation and every original method. Do not replace the file or edit the old assertions. Predict why this test will fail before changing `reportkit.py`.

```python
# append inside class LimitTests:
    def test_zero_limit(self):
        rows = [1, 2]
        self.assertEqual(limit_rows(rows, 0), [])
        self.assertEqual(rows, [1, 2])
```

Run `python -m unittest discover -s tests -v`. Expect six methods, one failure; confirm the failing assertion compares `[1, 2]` with `[]`. Record exact output and nonzero status. A syntax error or import failure is not evidence of this defect. If the test unexpectedly passes, inspect the current source and commit before changing anything.

Open `reportkit.py`. Remove **only** the two-line branch `if not limit: return list(rows)` (the actual code is on two lines). The final function should read as follows:

```python
def limit_rows(rows: list, limit: int) -> list:
    """Return a new list containing at most limit rows in original order."""
    if type(limit) is not int:
        raise TypeError("limit must be an integer")
    if limit < 0:
        raise ValueError("limit must be nonnegative")
    return rows[:limit]
```

The initial type check intentionally rejects booleans and other subclasses of int. `bool` is a subtype of `int`; using `isinstance(limit, int)` alone would alter the existing validation contract. A list slice with `:0` returns an empty new list. Positive inputs and invalid inputs continue through their original paths. The fix is small because it removes a special case inconsistent with the requirement; it does not change package metadata, add a dependency, modify the previous docs patch or alter callers. Do not change the original test suite to make the defect disappear. Add `- Fix zero row limits returning all rows (LOCAL-02).` under `## Unreleased` in `CHANGELOG.md`. README already describes the correct behavior, so a further README change is unnecessary.

```bash
python -m unittest discover -s tests -v
python -m doctest README.md
git diff --check
git diff
git add reportkit.py tests/test_reportkit.py CHANGELOG.md
git diff --cached
git commit -m "Fix zero preview row limits"
git push -u origin fix/zero-limit
git diff upstream/main...HEAD
```

Expected: six passing methods and passing doctest; no unrelated changes. Draft `../evidence/pr-local-02.md` with red/green evidence, bisect result, public contract, reviewable diff and explicit limitations. Check the local fork branch. In a real PR, linking an issue, committing, pushing, opening a PR and obtaining review are distinct steps. Here only the local branch and draft record exist.

### 8.6 Simulated maintainer review and author response

The maintainer asks: "Blocking: the zero limit test covers a populated input, but what if the input is empty? Please test the result is a new list so we don't return a mutable alias." The contributor first checks whether the requirement is already covered, then adds a small case. It is relevant because a future optimization could return the original empty list, violating the copy contract even if equality holds. Add the following method in the same test class:

```python
# append inside class LimitTests:
    def test_zero_empty_is_new_list(self):
        rows = []
        result = limit_rows(rows, 0)
        self.assertEqual(result, [])
        self.assertIsNot(result, rows)
```

Run all tests and docs again. Expect seven methods passing. Review and commit only the added test, push the same branch without rewriting reviewed commits, and reply with the actual commit and verification. For example: "Added an empty-input and identity check at `<actual SHA>`. Seven local test methods pass; original validation tests remain unchanged. No hosted CI or Windows run." Keep this reply in the draft PR evidence. Consider the separate optional reviewer suggestion to return an iterator. Explain why that would be a new contract and outside LOCAL-02. Do not implement it simply to obtain approval.

```bash
git diff --check
git diff -- tests/test_reportkit.py
git add tests/test_reportkit.py
git diff --cached
git commit -m "Cover empty zero-limit copy behavior"
git push origin fix/zero-limit
```

Simulate the maintainer role again, reviewing the exact final branch:

```bash
cd ../maintainer
git status --short
git fetch ../fork.git refs/heads/fix/zero-limit
git diff --stat main...FETCH_HEAD
git diff main...FETCH_HEAD
git switch --detach FETCH_HEAD
python -m unittest discover -s tests -v
python -m doctest README.md
git switch main
# Only after your simulated review accepts the evidence:
git merge --ff-only FETCH_HEAD
python -m unittest discover -s tests -v
python -m doctest README.md
git push origin main
cd ../contributor
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
git status --short
git log --oneline --graph --decorate --all
```

Record integrated SHA, actual checks, simulated acceptance and issue state in your external evidence notes; do not alter the original issue seed file unless making a separate copy. Confirm the integrated version returns `[]` for zero and both bare remotes agree on `main`. If checks fail at either review or integration, do not push; diagnose, leave the candidate branch intact and request another review. A project could decide to revert an already integrated change via a new reviewed revert commit, rather than rewriting shared history. This lab does not require deletion of any branch. Re-run the targeted and full checks when integration changes the tested revision.

### 8.7 Evidence, troubleshooting and cleanup

| Stage | Required evidence and acceptance criterion |
|---|---|
| Orientation | Exact root/remotes and clean baseline SHA, project policy summary, actual 5-method baseline and doctest. |
| Documentation | One focused diff, same baseline tests/docs checks, local draft PR, review and integration record. |
| Triage | Minimal reproduction, documented contract, good/bad endpoint statuses, first bad candidate and verified parent, no duplicate issue. |
| Bug fix | Failing sixth method on old code, passing six-method suite on corrected code, one localized source change, changelog. |
| Review | New seventh test, original assertions intact, final head SHA, evidence-backed reply and reasoned scope decision. |
| Integration | Final tests/docs rerun by simulated maintainer; `main` SHAs agree; clean working trees; distinguish simulation from external acceptance. |

If `git push` fails, check the local remote path and tracking branch, fetch and inspect history; never use force. If `git merge --ff-only` refuses, preserve both branches and explain the divergence. If doctest fails, verify the expected output and Markdown blank-line boundaries. If `unittest` reports zero tests, check the cwd, discovery directory and filenames; a zero-test run is not a pass for this task. If `git bisect run` can't locate Python, stop, reset, and confirm the command/interpreter. If an unexpected file is staged, use `git restore --staged <specific-file>` only after inspecting it; this unstages without deleting the working copy. Do not use destructive reset, clean, recursive delete or force-push to obtain a green state. If a command exceeds the resource budget, interrupt safely, inspect process state and record the failure.

When finished, save only sanitized evidence and lesson notes in your learning workspace. Exit the dedicated shell to discard its temporary environment settings. Close all processes using the temporary clones; ensure there are no uncommitted changes you need. Remove the *identified temporary lab directory* using your file manager after confirming its full path, or retain it for the capstone. Do not remove a parent folder, curriculum repository, personal Git configuration or any unrelated project. The lab creates no package release or remote account to clean up. Do not claim a merge was accepted by real maintainers.

## 9. Intermediate and advanced contribution strategies

### 9.1 Work with larger changes without creating unreviewable proposals

A request to add a streaming report API is not the same as fixing zero limits. Before implementing it, prepare a design proposal: who needs it, problem and non-goals, supported input and output types, failure/cleanup semantics, alternatives (existing list API, optional iterator API, separate streaming component), performance evidence, backward compatibility, test strategy, and how to migrate callers. Use an ADR or RFC only when justified. Maintain compatibility during a parallel change by adding an approved new API alongside the old one, migrating consumers and eventually removing the old interface under an agreed deprecation policy. Avoid introducing a feature flag or new dependency merely to appear sophisticated. Split a larger effort into independently understandable changes, each with a clear purpose and verification. The project may decline the entire proposal. Record the decision before implementation.

When a dependency issue affects an older supported release, maintainers may request a backport. Verify the target branch's supported Python versions and API differences; do not blindly cherry-pick across incompatible history. A separate test and reviewed diff may be necessary. Do not nominate unsupported branches or publish patched artifacts without authority. For versioning and releases refer to Module 22; for design principles use Module 16.

### 9.2 Read a real project without doing external writes

Choose one permitted library or CPython source release. Review the contributor guide, license, security policy, issue and PR templates, public API docs, supported versions, project metadata, a test and changelog. Identify a single ordinary issue that you can investigate without needing access to production systems. Search whether another contribution exists, pin the commit and record a small reproduction. If read-only browsing is unavailable, use a trusted existing local checkout or the simulated workspace. Do not contact maintainers for the sake of an exercise. A public submission, even a documentation correction, is optional and requires explicit authorization and compliance with the project's policy. Keep any public URL in the evidence record only if it refers to a real item; otherwise mark simulated IDs as local.

When choosing projects, look for a manageable source path and test runtime. For example, a pytest documentation test, packaging metadata parsing boundary or small HTTP client configuration example can be a good fit if the actual project has a corresponding need. Do not claim there is currently an available issue for any of these libraries without verifying it. A contributor's work may also be reviewing a test, improving a translation or clarifying a reproduction. Only authorized triagers should change issue labels or status. A useful non-code contribution can finish with a clear investigation rather than a PR.

### 9.3 CPython and the Python standard library

Use the [Python Developer's Guide](https://devguide.python.org/) as your operational reference, not a remembered generic fork recipe. CPython has its own issue workflow, source tree, contribution agreement, review, news-entry conventions and supported branches. Read the [AI-tools guidelines](https://devguide.python.org/getting-started/ai-tools/) before any assistance on a real contribution and follow current policy. Different projects may allow, restrict or require disclosure of assisted work; do not infer permission from another project's policy. For a CPython change, verify contributor agreement requirements and the relevant issue/title/news entry rules in the current guide, including exceptions for small changes. Keep review history intact when requested. Do not sign a CLA for others or assume adding a DCO trailer satisfies it.

A documentation contribution may not need an interpreter rebuild. A C-level fix requires a matching source checkout and appropriate build/test process. For a trusted, reviewed CPython checkout with approved build dependencies and adequate resources, the following illustrates the documented POSIX development approach; it is **not a mandatory lab** and has not been prescribed for Windows:

```bash
# OPTIONAL REFERENCE ONLY, from an authorized CPython checkout.
./configure --with-pydebug
make -j2
./python -m test test_dataclasses -v
```

The configure step prepares the build, `--with-pydebug` enables debugging-oriented build features, `make -j2` limits parallel build jobs, and the newly built interpreter runs the selected standard-library test module. The exact executable name and build commands vary by platform and branch. Use the official setup guide for Windows and other platforms, inspect build scripts and required dependencies, and confirm approved CPU, storage and time budgets before starting. A full interpreter build and suite can be expensive; stop if you lack the prerequisites or resources. Do not install the experimental interpreter system-wide. Use a fresh dedicated workspace; retain diagnostic logs and discard only the verified build workspace when finished. Full native debugging and performance internals are later curriculum topics. File 11 already teaches tracing the source and public contract; this file focuses on contributing that investigation responsibly.

### 9.4 Maintainer perspective and sustainable collaboration

Maintainers need to balance issue triage, support, releases, moderation, compatibility, licensing, review and security. A proposal that is easy to implement may still be costly to maintain. Good community behavior includes reading decisions, avoiding unsolicited bulk submissions, accurately reporting limitations, accepting decisions, and taking breaks instead of escalating repeated pings. If you observe harassment, follow the documented code-of-conduct reporting route rather than attacking someone publicly. Treat private communications as private.

An active contributor can gradually take on documentation, triage, reviews and design discussions if invited. Do not assume review or merge authority because earlier contributions were accepted. Keep a portfolio record of actual contribution scope, issue or commit, evidence, review feedback and outcome. Differentiate prepared, submitted, under review, accepted, merged and released. Local simulations can show learning but must be labeled as such. Rejected proposals and helpful investigation can teach substantial engineering skills. Do not inflate contribution counts or claim authorship of other people's patches.

### 9.5 Responsible security disclosure

An ordinary row-limit defect and a vulnerability requiring confidential handling are not interchangeable. If a reported issue exposes secrets, bypasses authorization, affects private data or involves a potentially exploitable condition, stop the ordinary public issue workflow. Read the project's `SECURITY.md` and approved private reporting instructions. Some hosting platforms allow private vulnerability reporting when maintainers enable it. If the channel is unavailable, request a preferred security contact without revealing sensitive details. Do not post an exploit, real credentials, customer identifiers or a vulnerable patch publicly. Do not scan or test live third-party systems without permission. Use synthetic reproductions only within authorized boundaries and coordinate disclosure with the maintainers; do not promise a CVE or publication date. Record what you actually observed and the versions, impact and limitations; do not exaggerate severity or duplicate reports. The local exercise uses no exploit, no vulnerability report and no real sensitive data.

### 9.6 Upstream first, local workaround, fork or vendoring?

Suppose a bug blocks your application and a maintainer has not accepted your fix yet. Choose a response based on risk and duration. First verify whether an already released supported version solves it. Compare a safe temporary workaround at your own API boundary, a version constraint with tested compatibility and an exit date, an authorized upstream fix, or a maintained fork as a last resort. Vendoring means bringing a copy of dependency code into your own repository; this can impose license/notice, update and security obligations. A fork maintained for months requires owner, upstream synchronization plan, compatibility testing, patch inventory, CVE monitoring and exit criteria. A pin can reduce immediate risk while increasing upgrade debt. Do not assume a fork is cheaper than a narrow workaround simply because it is easy to create.

| Option | Main advantage | Main cost or risk | Exit criterion |
|---|---|---|---|
| Supported upgrade | Upstream owns ongoing fixes | Compatibility and deployment validation | Verified integration and rollout |
| Local adapter workaround | Small, reversible change in your control | Duplicate logic; may mask future behavior | Remove when supported upstream fix verified |
| Upstream contribution | Shared correction and maintenance | Review latency and uncertain acceptance | Accepted change reaches usable release |
| Temporary fork | Control when urgently needed | Security updates, divergence, licenses and support | Return to upstream when compatible fix available |
| Vendoring | Explicit control of source snapshot | Notice obligations, updates, possible package collisions | Replace with supported dependency or retire |

Inner-source applies similar practices within a company: discoverable shared packages, owner/contact, contribution guide, review gates and reproducible local tests. The repository may remain confidential. A company employee cannot assume an internal repository or client data may be posted to a public project. Use an authorized internal channel and minimized examples.

## 10. Real-world transfer to AI engineering

The same investigation method scales beyond the small fixture. Begin with the version, contract, trusted source and evidence, not a guessed implementation. The following are examples of reasoning, not instructions to deploy or contribute externally.

| Domain | Potential contribution | Evidence and boundaries |
|---|---|---|
| Software and backend | Correct a Python SDK's validation or error-handling behavior. | Reproduce error using fake inputs; test public error type and compatibility; no live credentials. |
| Data engineering | Fix a parser edge case in a connector library. | Synthetic rows, schema and ordering, null behavior, counts and data-contract tests; no customer extracts. |
| DevOps/platform | Clarify a build or environment instruction. | Verify on approved clean environment, distinguish OS versions and tool configuration; no production pipeline edits. |
| ML engineering | Correct a preprocessing boundary or estimator documentation. | Deterministic small fixtures, shape/dtype invariants, seed/version record, train/serve parity; no training data exposure. |
| MLOps | Fix an artifact metadata reader or model registry client. | Fake registry/fixtures, compatibility, failure modes, no actual publishing; real deployment separately authorized. |
| LLM/GenAI | Improve request validation or retry policy in a client. | Mock transport at boundary, verify status/error classes, timeouts and token accounting with synthetic requests; no paid API calls. |
| Agentic AI | Improve documentation of a tool's permission boundary. | Show allowed/denied calls with fake tools and human approvals; no agent-controlled public actions. |
| AI infrastructure | Report a CPU/GPU backend compatibility defect. | Version, driver/runtime, hardware and minimal repro; do not claim GPU results on CPU-only hardware. |

In ML and LLM libraries, a passing unit test may not establish quality or performance. For a numerical behavior change, record tolerances, reference values, precision and device. For an inference optimization, use approved representative inputs and report latency distribution, throughput, memory and environment; preserve correctness and avoid comparing incompatible hardware or batch sizes. For prompts/evaluation, protect holdout data, versions and meaningful metrics. Do not conflate deterministic tests of surrounding code with stochastic model quality. A patch can be rejected for changing a metric definition, leaking data, adding a heavy dependency or weakening observability even if it runs. Later disciplines own full evaluation, deployment and performance methodologies.

## 11. Independent exercises — no completed solutions

Complete these after the guided lab, without AI. Do not look up a solution before attempting them. You may consult the actual project documentation, Git help and Python language reference. All evidence stays local unless separately authorized. For each exercise record prerequisites, exact revision, inputs/outputs, test evidence, assumptions, scope decision, risks and cleanup. Use fresh disposable copies of the known lab; do not modify the reviewed guided result. The mentor may select independent additional tests and inspect your rationale.

### Exercise A — contribution selection and licensing (beginner)

You find four proposals: a typo in a public project with no license; a reproducible boundary bug in an MIT-licensed dependency with clear contributor rules; an already assigned feature; and a sensitive authorization report in a public issue. For each, choose the safe action (proceed locally, request clarification, defer or use a private route). Explain why visibility, license, issue status and authorization are different. Deliver a one-page decision table with the relevant actual policy and assumptions. No code execution is required. Acceptance: correct distinction between license rights, maintainer acceptance and authorization; no public disclosure. Hint: ask what you are allowed to do, what users need and who decides before considering code.

### Exercise B — reproduce a new boundary defect (intermediate)

In a new copy of the generated fixture, a mentor introduces one change that causes an existing supported input to violate its documented contract without breaking the baseline tests. Ask the mentor for only the affected public behavior, not the implementation. Identify the exact revision and reproduce with a small synthetic list. Write one failing contract-based test and a concise ordinary bug report; inspect relevant history if multiple revisions exist. The fix is not part of this exercise. Requirements: distinguish setup failures from behavioral failures, do not edit old tests, no network; preserve the source revision and test output. Hint 1: inspect positive, empty, boundary and invalid limit cases. Hint 2: distinguish equality from identity. Acceptance: a reproducible counterexample under the pinned version and a verified assertion, not speculation. If no mentor is available, select a known ordinary defect in an authorized local library with a documented contract, or mark the unseen-defect component pending.

### Exercise C — review a proposed API expansion (intermediate)

The fictional maintainers receive a request to support `None` for unlimited rows. Existing validation rejects `None`; changing that behavior is a feature, not a refactor. Write a design note comparing retaining the current API, adding an explicit optional limit and a separate helper. Include compatibility, validation, docs, tests and cost implications. Do not implement it until a mentor approves one option. If approved locally, create a focused topic branch from a clean base, implement the agreed behavior, preserve unrelated tests and show old/new cases. Deliver a draft PR and review response. Hint: document whether a previously invalid input becomes valid and whether copying/order changes. Acceptance: evidence-backed contract and scope, no unapproved external changes; completion of implementation depends on a recorded local design decision.

### Exercise D — resolve divergence (intermediate/advanced)

Make a new disposable copy of the lab. In the maintainer role, change a documentation sentence and commit it on main; in the contributor role, independently propose a different edit to the same sentence on a topic branch. The two changes should both have plausible intent. Fetch upstream, identify why the merge base differs, and attempt the approved merge strategy only on your clean topic branch. Inspect conflicts; propose a resolution consistent with both requirements or request clarification. Abort safely if you cannot justify it. Run docs and tests after resolving, compare endpoint and merge-base diffs, and write a review update with old/new SHAs. No force pushes. Hint: begin with `git status`, `git log --graph --oneline --all`, and `git diff`; do not resolve by blindly selecting one side. Acceptance: preserve both intents or explicitly defer one with rationale; no lost commits; recoverable clean state.

### Exercise E — read-only upstream contribution preparation (advanced, optional external read)

Choose a real Python project and one ordinary documentation/test improvement appropriate to your ability. Read its exact license, contribution guide, AI policy, issue discussion and supported versions at a pinned revision. Check duplicates. Draft a report and proposal offline. If safe authorized execution is unavailable, do a read-only investigation and mark testing pending; don't claim a reproduction. If available, use a disposable environment to run the project's relevant checks, then prepare a small local patch with an independent test or documentation evidence. Do not post, fork publicly, create an issue or submit a PR unless separately authorized. Hint: prioritize a feature you can demonstrate in fewer than three API calls. Acceptance: actual source/policy links, revision, reproducible evidence or clearly stated limits, small diff and no false external acceptance claims.

### Exercise F — maintainer and AI-policy review (advanced)

Imagine a contributor sends a large AI-assisted patch with a passing test screenshot, no revision, an added dependency and a suspicious license header removal. Review it using File 05, inspect policy and produce a response separating blocking concerns from optional improvements. Specify how to verify dependencies, provenance, failing/passing tests and independent author understanding. No need to generate the code or install anything. Acceptance: actionable findings, no accusations unsupported by evidence, no approval until rights and evidence are established. Hint: distinguish an unverifiable claim from a known false one.

## 12. Lesson mini-project — three useful contributions in a private simulation

**Title:** Maintain a shared Python reporting utility. **Level:** intermediate to advanced. **Purpose:** integrate source investigation, Git history, characterization, refactoring discipline, code review and contribution policy. **Prerequisites:** Files 01, 06, 11, 02–05 and completion of guided lab. **Constraints:** a trusted CPU-only local environment; no live public changes, real data, credentials or paid services. Use a mentor-controlled fixture or trusted private mirror; do not assume public availability or write permission. Use the same local bare-repo topology as Section 8 and a new disposable workspace. A mentor can seed new issues/history without revealing the implementation. If working alone, propose tasks from a known repository and document that independent review and hidden cases remain pending. Do not fabricate an accepted PR.

The three contributions should be distinct: (1) a real documentation/example or missing-test gap; (2) triage a reproducible regression with good and bad endpoints and bisection result; (3) a localized fix with regression and boundary tests, relevant docs or changelog and a simulated review cycle. The third may follow the second if the issue and scope are separately agreed. Existing checks must stay intact. Keep each proposal on its own topic branch. Use mentor feedback on at least one change; if no human is available, record a checklist self-review as such. Create no additional curriculum files; the following is a suggested structure inside the temporary practice workspace only.

```text
private-workspace/
  upstream.git/              # simulated source of truth
  fork.git/                  # simulated contributor remote
  maintainer/                # maintainer clone
  contributor/               # working clone
  issues.md                  # approved local issue inventory
  evidence/
    orientation.md
    contribution-01.md
    contribution-02.md
    contribution-03.md
    review-and-integration.md
    retrospective.md
```

### Functional and engineering requirements

- Every contribution has an actual documented need and policy check. At least one proposal has a normal case, a boundary case and invalid-input or failure case with expected outcomes derived from requirements.
- Preserve original tests and known defects not in scope; record baseline failures explicitly rather than hiding them. The final bug fix must show the added assertion failing before the correction and passing afterward. If a project has known failures, show that the agreed baseline remains otherwise unchanged.
- Record source changes, test changes, dependency changes (prefer none), compatibility risks and relevant documentation. Compare at least two approaches to the bug fix and justify the smallest appropriate one. Use exact Git SHAs and a diff that a reviewer can inspect.
- Run project-prescribed checks in a vetted environment, including relevant static checks and installed-artifact verification if the project requires them and you have the tools. For the dependency-free fixture, `unittest` and doctest suffice; no packaging result is claimed. Test only within the approved time, memory and network budget.
- Simulate a maintainer request for an additional test or scope reduction. Reply professionally with evidence and a revised commit; demonstrate how approval relates to the reviewed revision. If integration is approved locally, verify its resulting HEAD and tests before updating the simulated upstream. If rejected, record rationale and next action without forcing integration.
- Preserve attribution, license terms, AI-use disclosure and privacy. Include a simulated or real policy decision record, not a fabricated CLA or DCO. Stop for sensitive security issues and use the local private mentor route.

### Project acceptance and retrospective

Prepare a report per contribution with issue ID, actual repository identity, scope, base/head, problem, expected/actual, exact checks and outcomes, limitations, diff, review notes, status and risk. Produce a retrospective: time spent investigating, misleading assumptions, what you learned from review, a better contribution selection next time, how the project could improve contributor onboarding, and one trade-off you would defend in an interview. Include a short portfolio entry clearly labeled private simulation or actual contribution status. The deliverables are local evidence, not new roadmap topics. Acceptance requires three useful evidence-backed outcomes, at least one red–green correction, one feedback revision, preserved tests and an independent explanation. An actual upstream submission or acceptance is **not** necessary. A real mentor review or protected holdout cannot be replaced by asserting self-review is independent. If unavailable, mark that gate pending.

## 13. Common mistakes and troubleshooting

| Mistake or symptom | Diagnosis and safer next step |
|---|---|
| Treating a public repository as freely reusable | Check license and applicable notices; if absent, do not assume redistribution rights. |
| Working on an assigned or already resolved issue | Read existing PRs and discussions; contribute only coordinated useful work. |
| Opening an issue for an unverified AI suggestion | First reproduce, verify the contract, assess scope and privacy. |
| Installing every dependency before reading setup | Inspect project files and approved indexes; isolate execution; stop for unexpected code or permissions. |
| `ModuleNotFoundError` in tests | Check interpreter, cwd, installed distribution and project setup. Don't indiscriminately edit `sys.path`. |
| Green tests but wrong behavior | Add an independent contract test; prove it fails on the bad revision. |
| CI fails while local tests pass | Compare Python/OS, dependencies, commands, revision and configuration; investigate actual logs. |
| PR includes unrelated commits | Verify base and merge base; prepare a fresh focused branch from appropriate upstream revision if needed. |
| CLA bot rejects a commit | Read agreement and identity requirements; do not impersonate, forge or bypass. |
| Merge conflict | Inspect both intents, use project policy, preserve recoverable history, abort if unsure. |
| Maintainer asks for major redesign | Discuss scope and alternatives; avoid committing huge unsolicited changes. |
| Public report includes sensitive info | Stop, follow security policy and appropriate incident response; removing a message alone may not undo exposure. |
| Copying a license header or source without verifying provenance | Trace actual rights and preserve notices; consult maintainers/legal if uncertain. |
| Reporting a local branch as a merged public contribution | Correct the status; distinguish prepared, submitted, accepted and released. |

## 14. Knowledge assessment and mastery verification

Answer independently, using your own evidence where appropriate. These are prompts rather than a completed answer key.

1. Why is public source visibility not equivalent to open-source licensing?
2. Distinguish repository owner, maintainer, contributor and copyright owner.
3. What is the difference between a fork, a clone, a topic branch and a PR?
4. Why can `origin` point somewhere other than your fork? How do you verify it?
5. What is the difference between `git fetch`, `git merge`, `git rebase` and `git push`?
6. What does `git merge --ff-only` protect against, and when does it refuse?
7. Why can endpoint and merge-base diffs differ?
8. What should you read before executing a project's setup commands, and why is a venv insufficient for isolation?
9. What makes a bug report minimal and reproducible? Give an example of a claim that requires verification.
10. How do you decide whether existing behavior is a defect or a proposed feature?
11. How do you classify a bisect probe that cannot import the project? Why not mark it bad?
12. Explain the red–green evidence in the zero-limit lab and why original tests are retained.
13. Why does the review test check identity instead of equality alone?
14. Why is a new iterator API outside the zero-limit bug fix?
15. How do DCO, CLA and cryptographic signing differ?
16. What is the risk of copying a GPL-covered snippet into a permissively licensed package?
17. Why is a changelog entry or `Fixes #123` not proof of a release or issue closure?
18. What should you do when a hosted CI check has not run, or ran on another revision?
19. How would you respond to a reviewer whose proposed change would break an existing public contract?
20. What makes a security report different from an ordinary issue, and what should never be publicly included?
21. Why should untrusted fork code not run with privileged CI credentials?
22. How should you handle AI-generated source with uncertain provenance or a project that forbids assisted submissions?
23. When is an upstream fix better than a temporary fork or local workaround? Give one counterexample.
24. How does a numerical/ML library patch differ from a simple documentation correction in required evidence?
25. Show your three contributions, explain each changed line and defend your final integration recommendation without AI.

### Practical gate (proposed lesson rubric)

| Criterion | Points | Evidence |
|---|---:|---|
| Policy, licensing, safety and scope | 2 | Actual policy notes, local-only boundaries, no false sign-offs or external claims. |
| Repository orientation and baseline | 1 | Pinned revision, remotes, environment, correct baseline. |
| Issue investigation and bisection | 2 | Minimal reproduction, endpoint checks, candidate and parent evidence, explanation. |
| Focused patch and tests | 2 | Preserved baseline tests, meaningful red/green, compatibility and docs. |
| PR description and review response | 2 | Focused diff, actual statuses, professional feedback revision and integration decision. |
| Independent explanation and reflection | 1 | Closed-book defense of behavior, risks and alternatives. |

Suggested pass threshold: 9/10, with no critical authorization, license/provenance, safety or evidence-integrity failures. Missing human review or independent holdout evidence remains a pending item, not automatically passed. This is a local proposed rubric and does not supersede stage completion standards. Repeat a failed competency after remediation; do not advance merely because the guided tests pass. Reproduce one selected task without looking at this lesson's code and explain the failure path before reading a solution.

### Evidence log

```text
Exercise / issue:
Actual repository, revision, base/head:
Policy/license/authorization checked:
Environment (OS, Python, Git, dependencies):
Baseline checks and exact statuses:
Expected vs observed; hypothesis and evidence:
Changes and alternatives:
Test that fails before; passes after:
Review finding and response; final revision:
Integration status (simulated or actual):
What I did independently; assistance disclosure:
Unverified checks / risks / next action:
Cleanup / retained evidence:
```

## 15. Summary and continuation

A useful contributor starts with the real project need and its rules, establishes a reproducible baseline, proposes the smallest defensible change, tests the contract, communicates clearly and respects the maintainer's decision. Code review, repository history, packaging and dependency maintenance are all part of that work. Open-source contribution is not measured by how many automated proposals you can generate; it is measured by the usefulness, correctness and sustainability of the work and your ability to explain it.

This finishes the second scheduled lesson in SC03. After meeting the applicable mastery and curriculum requirements, proceed to `SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/08-ai-assisted-programming-prompting-and-verifying-generated-code.md`, where the emphasis moves from contribution governance to controlled AI-assisted implementation and independent verification. The module project will integrate these skills with the legacy-refactoring work. Do not treat the next lesson or formal completion as approved merely because this file exists.
