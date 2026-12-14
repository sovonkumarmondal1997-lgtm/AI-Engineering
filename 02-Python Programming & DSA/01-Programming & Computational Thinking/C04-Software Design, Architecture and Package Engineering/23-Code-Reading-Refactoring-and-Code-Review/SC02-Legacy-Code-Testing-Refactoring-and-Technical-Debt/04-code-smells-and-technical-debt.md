# Code Smells and Technical Debt

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C04-Software Design, Architecture and Package Engineering/`  
> **Module:** `23-Code-Reading-Refactoring-and-Code-Review/`  
> **Subcategory:** `SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/`  
> **Lesson:** 04 — category position 66/77; module position 06/17; subcategory position 03/03.  
> **Teaching baseline:** CPython 3.13, Git 2.x, pytest 9.0.x for the guided local exercise; standard library for the application and hotspot analyzer.  
> **Study method:** observe → hypothesize → verify → prioritize → change one thing → remeasure → document. Complete independent work without AI.

## 1. Purpose, prerequisites and learning outcomes

Imagine you join a team responsible for purchase reports. The system generates correct results for many customers, but every change to input validation seems to require edits in multiple files. Some engineers suggest rewriting it; others want to continue delivering features. A linter reports a long function, but nobody has experienced a problem with it. A small function elsewhere quietly accepts a negative purchase in violation of the business contract. Which work should you prioritize, and how would you convince the team?

This is the transition from knowing **how to refactor** to knowing **what is worth refactoring, when, and why**. You must learn to investigate the cost and risk of software maintenance, rather than simply label code as clean or dirty. Technical debt is a decision and maintenance problem, not a score on a dashboard.

Review the following before beginning:

| Prerequisite | Required competence | Revision if missing |
|---|---|---|
| Module 16.01–04 | Coupling, cohesion, separation of concerns, boundaries and side effects | Explain why two independent reasons to change a component matter. Draw an import graph. |
| Module 16.10–16 | Public contracts, compatibility, design decisions | Identify supported callers and an error contract. |
| Module 23.01, .06, .11 | Trace a code path and inspect Git/source history | Locate the last change to a function, then verify actual behavior instead of relying on the commit message. |
| [23.02 — Characterization tests](02-characterization-tests-for-legacy-code.md) | Protect observed behavior; distinguish a known defect from an intended requirement | Write a normal and invalid-input test with independent expected values. |
| [23.03 — Refactoring catalogue](03-refactoring-catalogue.md) | Small behavior-preserving changes with tests and diffs | Extract a function and explain every changed line. |
| Modules 08, 09, 17, 22 | Environments, lint/type checks, debugging, security, dependencies and release boundaries | Identify the current interpreter, package version, and a reproducible test command. |

You should be able to classify smells, distinguish intentional and unintentional debt, trace consequences, gather static and historical signals, build a debt register, prioritize according to real change pressure and risk, choose a small corrective action, preserve behavior with protected tests, measure an outcome and report residual risk. By the end you should be able to defend a three-month remediation proposal and explain when **not** to refactor.

**Scope:** this lesson applies the refactoring methods in File 03, rather than teaching them all again. File 05 owns formal review workflows; Module 20 owns advanced test quality; Module 21 owns serious performance measurement; later data, ML, DevOps and AI disciplines own full pipelines, deployment and model evaluation. Here we learn to recognize their maintenance risks and formulate evidence-based follow-up work. The examples are synthetic unless explicitly described as a public case. No production access is required.

## 2. Foundations: from a clue to an engineering decision

### 2.1 Essential terminology

| Term | Meaning | Example |
|---|---|---|
| Code smell | A visible structural clue that warrants investigation | The same validation rule appears in two functions. |
| Defect | Actual behavior violates an established requirement | Negative purchases accepted even though policy requires rejection. |
| Technical debt | A current design or engineering shortcoming that can impose extra future cost or risk | A temporary duplicated validation path must be maintained in two places. |
| Maintainability | Ease of understanding, changing and verifying software under its constraints | Changing a rule with one localized, tested edit. |
| Principal | Estimated cost to address the debt | Two engineer-days to centralize a policy and prove parity. |
| Interest | Extra maintenance burden attributable to the debt | Each rule change requires another review and reconciliation of two implementations. |
| Exposure | The conditions under which a weakness matters | A report format used by daily batch jobs rather than a retired prototype. |
| Hotspot | A location that warrants investigation because change pressure intersects with difficulty or risk | A frequently edited parser with complex failure logic. |
| Remediation | Corrective work that reduces an identified problem | Introduce a shared validation boundary without changing existing semantics. |
| Residual risk | Risk that remains after the chosen intervention | The negative purchase defect still requires a separate correction. |

A smell is not a diagnosis. A debt item is not a defect report by default. A defect may exist in elegantly structured code. A project can carry technical debt in its operating process, documentation, dependencies or tests even when the code is easy to read. Sometimes one finding spans several categories; link records rather than count the same work twice.

```text
Observation            Investigation             Decision
------------           -------------             --------
Repeated code  ----->  same requirement?  ---->  share or keep separate
                       same edge cases?
                       independent callers?
                       actual change history?

Requirement violation? ---- yes ----> separate defect ticket + test
                       ---- no -----> consider debt or accept the design

Change decision ----> safety net ----> focused diff ----> remeasure
```

For example, two code paths might both check `amount >= 0`. One processes purchases, the other computes refunds. They have identical code today but different business policies tomorrow. Merging them prematurely could bind two independent reasons to change. Conversely, copying the **same** purchase constraint into an API handler and a scheduled report allows them to drift. Distinguishing shared knowledge from coincidental similarity is central to DRY.

### 2.2 Smell, debt and defect in Python

Read the following code before running it. The example uses integer minor currency units, not floating-point currency. The synthetic requirement is that a purchase amount is a nonnegative integer; `bool` is excluded because a Boolean is not a business amount. Two entry points implement the same requirement inconsistently.

```python
# Standalone demonstration; do not paste into the purchase-report lab.
def submit_purchase(amount):
    if type(amount) is not int or amount < 0:
        raise ValueError("invalid purchase amount")
    return amount


def preview_purchase(amount):
    if not isinstance(amount, int):
        raise ValueError("invalid purchase amount")
    return amount


for candidate in (100, 0, -5, True, "100"):
    outcomes = []
    for action in (submit_purchase, preview_purchase):
        try:
            outcomes.append(repr(action(candidate)))
        except ValueError:
            outcomes.append("ValueError")
    print(repr(candidate), *outcomes)
```

Expected output:

```text
100 100 100
0 0 0
-5 ValueError -5
True ValueError True
'100' ValueError ValueError
```

`isinstance(True, int)` is true in Python; `type(True) is int` is false. The business rule in this example explicitly excludes booleans, so the difference is a confirmed defect for `preview_purchase`. This is not a general prescription to prefer exact type checks over `isinstance`; the exact-type check also excludes integer subclasses and is justified here only by the stated narrow input contract.

There are two separate tasks: correct preview behavior using requirement tests; and, if both paths genuinely own the same policy, make the policy a single implementation. Combining them into one unlabelled refactor makes it harder to tell whether structural changes caused unintended behavior. Do not merge the incompatible checks by copying one at random. First document both observed outcomes and the intended requirement. Then plan a separately approved correction and a structure change, in whichever safe order the evidence supports.

### 2.3 A long function may be cohesive

Suppose a protocol parser has 45 lines enumerating fixed field positions, validates a single record and returns it. It is stable, fully covered for its known format, has no hidden I/O, and the format is likely to be retired. Extracting fifteen tiny helpers could make it harder to review the format as a whole. Compare that with a twelve-line function that writes a database, sends an email and increments a global counter. Its line count is smaller, but its reasons to change and failure modes are broader.

Do not use thresholds as a substitute for reading. Ask: what contract is implemented, how often does it change, which callers depend on it, where do errors propagate, and what does a change cost? A long cohesive mapping can be a reasonable design. A short callback with hidden shared state can be a substantial maintenance risk.

### 2.4 Technical debt is an economic metaphor

Ward Cunningham introduced the debt metaphor to explain the future cost of short-term design choices and learning. The useful comparison is between present delivery value, cost of remediation and extra future maintenance burden. There is no universal interest rate, debt-to-code ratio or financial accounting formula for source code.

Example: a team can deliver a temporary CSV importer this week by hard-coding a mapping. A second importer is expected next month. If the mapping is intentionally temporary, the team can record the assumption, establish a test and set a review trigger. If the second importer never arrives, a configurable mapping engine might have been unnecessary. If five importers arrive and each copies the mapping, changes may require coordination, error reconciliation and repeated testing. That extra effort is the interest.

Technical debt differs from ordinary backlog work. A missing feature is not necessarily debt; a shortcut that makes implementing that feature disproportionately harder is a candidate. Old code, a mature dependency or a deliberately simple design is not automatically debt. Conversely, code that was appropriate last year can become debt as requirements change.

### 2.5 Intentional and unintentional debt: the quadrant

Two independent dimensions help you discuss debt without blaming people: did the team knowingly choose it, and was the choice reasonable given the information and consequences? This is Fowler's technical debt quadrant, adapted here to a Python engineering team.

| | Deliberate (intentional) | Inadvertent (unintentional) |
|---|---|---|
| Prudent | Use one temporary adapter to meet a validated deadline, preserve tests and record its expiry | A once-reasonable interface no longer fits because new integration requirements became known later |
| Reckless | Knowingly disable authorization or ignore migration hazards to ship faster | Fail to understand dependency ownership and accidentally build fragile circular imports |

Prudent does not mean risk-free; reckless does not mean a developer should be blamed personally. Evaluate the decision in its context. A mandatory security, privacy or correctness constraint cannot simply be traded away as ordinary debt. Escalate violations promptly, follow incident procedures if needed, and restrict exposure rather than wait for an attractive return on investment.

A deliberate shortcut should record what was chosen, the benefit, the constraint, the expected extra work, owner, affected callers, safety guardrails, expiry or review trigger and exit criteria. A newly discovered design problem requires the same visibility, but do not invent a past decision that was never made.

## 3. The smell catalogue: diagnose, then choose an intervention

These families are a useful vocabulary, not a formal diagnostic taxonomy with mutually exclusive classes. The named refactorings refer back to File 03. A smell can belong to several families, and a named technique is only appropriate when it addresses the verified problem.

### 3.1 Bloaters and excessive complexity

| Smell | Evidence to look for | Candidate intervention / when to leave it |
|---|---|---|
| Long Function | Distinct responsibilities, deeply nested decisions, many locals or repeated edits | Extract Function or separate effects; leave cohesive parsers or generated tables alone when clarity wins. |
| Large Class | Many unrelated collaborators, fields used by only some methods, different change reasons | Extract Class or move responsibility; don't split a cohesive aggregate merely for size. |
| Long Parameter List | Frequent repeated argument groups, unclear ordering, invalid combinations | Introduce Parameter Object or keyword-only API for new callers; a documented numerical function may legitimately accept many parameters. |
| Primitive Obsession | Repeated validation/format conversion for an identifier, amount or domain concept | Value object or a shared boundary validator; a type alias alone does not validate at runtime. |
| Data Clumps | Same fields passed together and changed together | Group values when they represent one concept, not merely because names coincide. |
| Excessive complexity | Branch combinations difficult to test, large change surface | Guard clauses, decision table, decomposition, or explicit state model; avoid replacing visible rules with a hidden framework. |

Example: an ML preprocessing function loads files, imputes missing data, calls a model, stores predictions and publishes metrics. Extract the deterministic feature transformation first when its inputs, outputs and dtype contract are understood. Keep I/O ownership at the orchestration boundary. Do not first create a generic feature-plugin framework for one transformation.

### 3.2 Object-orientation misuse

| Smell | What can go wrong | Possible correction |
|---|---|---|
| Repeated type/tier switch | Every new kind requires edits in multiple places | Consolidate dispatch or use strategy/polymorphism if implementations vary independently. A single small switch is often simplest. |
| Temporary Field | An object's attributes only exist after a specific call order | Move operation-local data to a parameter or a dedicated state object. Check lifecycle guarantees. |
| Refused Bequest | Subclass inherits operations it cannot honor | Replace inappropriate inheritance with composition or narrower interface; verify substitutability. |
| Alternative Classes with Different Interfaces | Equivalent operations require vendor-specific branching everywhere | Adapt to a narrow common contract where semantics genuinely align. |

### 3.3 Change preventers

**Divergent Change:** a module is edited for unrelated reasons (e.g., pricing, log format, database credentials). Trace change history and separate responsibilities if they have genuinely independent lifecycles. **Shotgun Surgery:** one business rule change repeatedly forces coordinated edits across many modules. Consolidate the rule or its ownership, and add compatibility tests at the callers. **Parallel Inheritance Hierarchies:** every new subclass in one hierarchy forces a matching subclass elsewhere; a composition or registry approach might reduce coupling, but don't remove necessary independent contracts.

```text
Before: one policy change touches 3 independent implementations
  API validator         CSV validator         job validator
      rule A                rule A                rule A

After (if policy truly identical):
  API adapter ------\
  CSV adapter ------+----> shared purchase policy
  job adapter ------/       (no I/O, explicit errors)
```

A coordinated change is not proof of poor design. Updating a schema and its consumer together may be necessary. Check the reasons for co-change, not just its frequency.

### 3.4 Dispensables and unclear naming

| Smell | Investigation | Response |
|---|---|---|
| Duplicate Code | Compare intent, edge cases, ownership and change history | Extract shared knowledge only after parity is established. |
| Dead Code | Check entry-point metadata, plugins, public imports, conditional/platform paths, reflection and external clients | Remove only after usage and compatibility analysis; use deprecation where necessary. |
| Speculative Generality | Abstractions with no actual consumers or supported extension points | Simplify if not part of a promised public interface. |
| Lazy Class | Class merely forwards calls with no meaningful policy/lifecycle | Inline if it provides no boundary value; a thin adapter may intentionally stabilize an interface. |
| Misleading Comments | Comment claims differ from tests or behavior | Improve name or structure, correct documentation and keep explanations of why. |
| Data Class without needed behavior | Domain invariants duplicated across callers | Put domain rules with the values when appropriate; simple data-transfer objects are legitimate. |
| Unclear naming | `x`, `data2`, `process` hide units, schema or intent | Rename with a compatibility plan for public names; update docs and string/config references. |

A comment can be essential if it explains why a seemingly odd algorithm preserves numerical compatibility. Do not remove comments because a metric counts them.

### 3.5 Couplers, hidden dependencies and fragile interfaces

**Feature Envy:** a method spends much of its work interrogating another object's data instead of using an appropriate collaborator's behavior. This may indicate misplaced responsibility. An application service orchestrating two objects is not automatically envious; orchestration is its job. **Inappropriate Intimacy:** modules rely on each other's private attributes or internals, making changes ripple. **Message Chains:** repeated traversals such as `order.customer.address.country.code` expose knowledge of object topology. A single intentional navigation expression can be fine. **Middle Man:** a wrapper forwards everything but adds no translation, policy or useful boundary. **Inappropriate dependency:** domain logic imports a concrete database, UI or CLI merely to get a constant; this may create a cycle or force I/O to test a calculation. **Fragile interface:** callers rely on undocumented keys, mutation, exception types or ordering; a change may fail silently.

Use this standalone example to reason about responsibility. The contract is that a member is eligible when active and points are at least 100; `Member` owns that policy. The service needs only a Boolean.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Member:
    active: bool
    points: int

    def eligible(self):
        return self.active and self.points >= 100


def eligible_before(member):
    return member.active and member.points >= 100


def eligible_after(member):
    return member.eligible()


for sample, expected in ((Member(True, 100), True),
                         (Member(True, 99), False),
                         (Member(False, 500), False)):
    assert eligible_before(sample) == eligible_after(sample) == expected
print("Eligibility parity: 3 cases")
```

This is an illustration of moving behavior toward its owner, not a proof that a separate service is always wrong. Existing callers may accept duck-typed objects without an `eligible` method; moving behavior could break those callers. The test domain here is explicitly `Member`. Establish actual public input types before using the transformation in real code.

### 3.6 Python-specific investigation patterns

| Clue | Mechanism and evidence | Corrective approach and caveat |
|---|---|---|
| Mutable default argument | Defaults are evaluated when the function is defined; reused mutable values can accumulate state across calls | Test repeated calls; a new default strategy may be a bug fix rather than a pure refactor. |
| Module globals | Callers may depend on mutable process-wide state and order | Inject clock/config/client/state; document ownership and reset semantics. Some constants are fine. |
| Hidden I/O in constructors or imports | Import or object creation can trigger network/filesystem actions | Read source first; use explicit startup/lifecycle boundaries; isolate trusted dynamic probes. |
| Bare `except` | Can swallow exceptions outside the intended recovery domain, including process-control exceptions | Identify recoverable failures and preserve diagnostic context; changing caught exceptions changes behavior. |
| `import *` | Name binding becomes difficult to trace; possible collisions | Replace with explicit imports after verifying intended exports and dynamic usage. |
| Stringly-typed dictionaries | Misspelled keys, unknown types and implicit schema | TypedDict can clarify static contracts; add runtime boundary validation separately. |
| `type()` ladders | May reject subclasses or force scattered dispatch edits | Determine supported types; `isinstance`, protocols, `match` or a dispatch table may differ in semantics. |
| Overuse of `**kwargs` | Unknown accepted arguments and late failures | Document and constrain interfaces, migrate keyword users safely. |
| Deep comprehensions | Branches and transformations obscured by nesting | Prefer readable loops or named functions when justified; preserve ordering/laziness. |
| Missing useful representation | Debugging complex objects requires manual inspection | Add a safe representation if it helps; never expose secrets or sensitive payloads. |
| Leftover `print` debugging | Machine-readable stdout may become corrupted or private inputs disclosed | Use appropriate logging/levels/redaction; changing outputs is an interface change. |
| `assert` as input validation | Optimized execution can remove assertions | Use explicit validation/error handling for untrusted inputs; assertions are fine for tests/invariants. |

Predict and run this demonstration in a disposable directory:

```python
def record(value, history=[]):
    history.append(value)
    return list(history)


assert record("a") == ["a"]
assert record("b") == ["a", "b"]
print("Hidden state observed on second call")
```

If each invocation is intended to have independent history, the second observed result violates that requirement. If the behavior was documented as accumulating state, changing it breaks a contract. A new signature or `None` sentinel requires a separate decision; do not silently classify every mutable default as the same bug. Also note that a function which deliberately uses a shared cache may have valid reasons to retain state, but should make its lifecycle discoverable.

### 3.7 Architectural smells and dependency maps

Source-level dependency direction is distinct from runtime calls and data flow. Draw arrows from the importer to the imported component. A problematic shape is `domain -> cli -> domain`; a pure policy layer should normally not need a CLI adapter to calculate an amount. A healthier candidate is:

```text
report CLI --------> purchase_core.validation
preview adapter ---> purchase_core.validation
report CLI --------> purchase_core.totals
preview adapter ---> legacy.discount (remaining compatibility dependency)
```

This local package design doesn't imply separate deployable services. A "god module" handles unrelated policy and I/O; a distributed monolith has deployable services that still require coordinated changes. Extracting services without understanding boundaries can add network failures, distributed transactions and deployment debt. Detect cycles, layer violations, duplicated rules and implicit cross-component schema contracts with imports, callers, ownership and integration evidence. Dynamic imports, dependency injection, generated modules and plugin discovery can escape static graph tools. Do not treat absence of a static edge as proof of isolation.

## 4. Technical debt beyond source style

| Debt category | Typical manifestation | Evidence and potential exit |
|---|---|---|
| Code | Inconsistent duplicate validation, confusing names | Reviewed callers and parity tests; one coherent rule. |
| Design/architecture | Cycles, inappropriate dependencies, fragile API/schema | Import graph, change impact and contract tests; enforced direction. |
| Test | Slow/flaky tests, missing failure cases, over-mocking | Baseline test outcomes, changed-branch coverage, mutation checks; new failure detection. |
| Documentation | README/setup diverges, no runbook or migration guide | Fresh-user walkthrough; reproduce install and failure recovery. |
| Dependency/version | Unsupported runtime, unreviewed fork, obsolete pin | Inventory, support/advisory evidence, compatibility and release tests. |
| Infrastructure/platform | Manual release steps, irreproducible environments | Trace deployment and recovery; repeatable release and rollback evidence. |
| Data | Implicit schema, unstable quality checks, undocumented consumers | Contracts, lineage, representative partitions and bad-record tests. |
| Security | Inadequate access boundaries, unpatched vulnerable dependency | Verify exposure, affected versions and severity; route through security process. |
| Knowledge | Single maintainer, missing ownership, undocumented decisions | Independent onboarding and recovery exercise; ownership and pairing. |
| Process | Large coupled changes, inconsistent verification or approvals | Review lead time and failure evidence; small checked changes. |

### 4.1 Dependency debt is about support, risk and upgrade cost

An old version may be intentionally supported, stable, patched by a distributor, or constrained by hardware and customer compatibility. A newer release may introduce incompatible APIs. Inventory the exact installed distribution and runtime, declared constraints, lock resolution and source (Module 22). Use approved advisory feeds and lifecycle policies. Confirm reachability, exposure and applicable patches; do not assume an advisory automatically proves exploitation in your application, or that no advisory proves safety. Establish a clean-environment test and rollback plan before changing a lock. Prioritize unsupported or exposed components according to actual risk.

In a trusted, prepared environment, `python -m pip check` verifies installed requirement consistency; it is not vulnerability detection. `python -m pip list --outdated` can contact configured indexes and reports version comparisons, not supported status or security. Run it only if network and private package metadata disclosure are authorized. `pip-audit` checks known advisories and may contact services; do not scan confidential names through unapproved infrastructure. Pin tool versions and check project policy, not a random install command from a repo. Virtual environments isolate dependency sets, not arbitrary malicious code.

### 4.2 Test debt and documentation debt

A test can be expensive without protecting a critical contract. Examples include tests that only check that a mock was called, snapshots approved without review, skipped failure cases, and coverage increased by executing lines with no meaningful assertions. Establish whether tests detect a real wrong behavior. Track flaky outcomes as repeated inconsistent outcomes under controlled inputs, not every failure as a flake. Measure pass/skip/xfail counts and failure categories. If a requirement is known to fail, use a documented strict expected-failure test where appropriate; it must not silently pass after a correction without review. Never mask a regression to improve a debt metric.

A missing runbook is debt when an engineer cannot safely recover a job or identify the version of a release. Ask a colleague unfamiliar with the system to use the documentation against synthetic data. Measure gaps, not the number of documentation pages. Record prerequisites, commands, expected outputs, recovery, owners and version. An ADR (Module 16.16) can explain why a seemingly awkward design was deliberately selected; an issue can track the future corrective work. Neither replaces executable verification.

## 5. Measuring maintainability without gaming the metrics

### 5.1 Quantitative signals and their interpretation

| Metric | Definition / measurement | Limitation |
|---|---|---|
| Physical lines or function span | Count lines, or `end_lineno - lineno + 1` from parsed source | Comments, blank lines, generated tables and formatting affect size. |
| Cyclomatic complexity (CC) | Number of independent paths in a control-flow graph; for a connected function, `E - N + 2` under a conventional graph model | Not a count of all execution traces or actual defects. Tools model language constructs differently. |
| Nesting | Maximum nesting of selected control structures | Does not measure runtime or domain complexity. |
| Halstead-style measures | Operator/operand counts used to estimate program volume and related properties | Sensitive to syntax and tooling definitions; no direct time-to-maintain guarantee. |
| Maintainability Index (MI) | Composite metric derived from size, complexity and Halstead volume (some formulas include comments) | Multiple formulas; don't compare scores across tools/versions or treat one score as a decision. |
| Coupling | Count or classify dependency edges at a defined boundary | An essential dependency can be good; static analysis can miss runtime bindings. |
| Duplication | Repeated token/line fragments or repeated policy implementations | Similar fragments can have independent meaning; renamed clones may be missed. |
| Change frequency | Number of commits touching a path in a declared window | Bulk formatting, merges, renames and repo conventions distort counts. |
| Churn | Added plus removed lines in a declared diff population | A moved file or regenerated lock may dominate churn without corresponding risk. |
| Co-change | Number or fraction of commits touching two paths together | Release batches and unrelated mixed commits confound it. |
| Test coverage | Executed statements/branches divided by those measured | Does not prove assertions, business correctness or all possible input combinations. |
| Change failure rate | Deployments requiring immediate intervention / deployments, in a defined population | Requires reliable operational data; meaningless for a synthetic Git repo. |

For a simple function with two binary branch points, a conventional CC estimate is `1 + 2 = 3`. Consider:

```python
def classify(amount):
    if amount < 0:
        return "invalid"
    if amount == 0:
        return "zero"
    return "positive"


assert [classify(x) for x in (-1, 0, 1)] == ["invalid", "zero", "positive"]
print("Three observable outcomes")
```

Here the simple control-flow graph has a start, two decisions and three outcomes. At least three distinct paths are needed to visit the three outcomes. Complex programs have loops, short-circuit logic, exceptions, match cases and comprehensions; a production metric implementation must define how those affect its count. High CC is not Big-O complexity: a single loop with a costly search can be quadratic, while an exhaustive fixed-size switch may have many branches but constant asymptotic cost. Analyze performance with input sizes and measurements, not a linter's design rule.

Review triggers such as CC above 10, more than 40–50 lines, more than 4–5 parameters, nesting beyond three levels, or files larger than 500–800 lines are possible **local heuristics**, not universal thresholds. A team should calibrate them to code type, contracts and change pressure. A threshold warning asks for a review, not a mandatory rewrite.

### 5.2 Static analysis tools (optional; no new tool required for the core lab)

| Tool | Useful signal | What it cannot establish |
|---|---|---|
| Ruff `C901`, `PLR0913`, `B`, `SIM`, `ARG`, `ERA` | Complexity, argument count, selected likely bugs, simplification, unused arguments and commented-out code | Business semantics, runtime dependencies, full security/correctness. |
| Pylint | Design, correctness and duplication rules | Not a proof that clones share a policy. |
| Radon (`cc`, `raw`, `mi`, `hal`) | Defined complexity/size/volume/MI measures | Business impact or future change pressure. |
| Xenon | Enforce chosen complexity thresholds using Radon metrics | Threshold crossing does not prove risk. |
| Vulture | Possible unused code | Dynamic entry points and external callers may be missed. |
| deptry | Possible unused/missing dependency declarations | Dynamic, optional or platform-specific use needs review. |
| wily | Historical code metrics | Tool assumptions, commits and build environment need control. |
| Import Linter | Express and enforce selected import contracts | Dynamic plugin behavior or authorization boundaries. |
| mypy/Pyright | Static type/interface problems under configured assumptions | Runtime validation or actual behavior. |
| coverage.py / mutation testing | Paths exercised and sensitivity to selected changes | Completeness or absence of all defects. |

Examples for an existing approved environment, from the repository root (the source path is this lesson's local layout). First inspect tool versions and `--help`; do not auto-install or enable auto-fixes simply to remove diagnostics.

```text
ruff check --select C901,PLR0913,B,SIM,ARG,ERA legacy.py preview.py purchase_core
radon cc -s -a legacy.py preview.py purchase_core
radon raw legacy.py preview.py purchase_core
radon mi -s legacy.py preview.py purchase_core
vulture legacy.py preview.py purchase_core --min-confidence 80
```

`radon cc -s -a` displays complexity scores and an average; `-n C` can focus on C-or-worse grades when using a supported Radon release. A filtered average may describe only shown blocks; record the flags. `--min-confidence` is a tool-defined confidence threshold, not a probability that deletion is safe. The optional tools are not required for passing the standard-library lab; a diagnostic must be triaged against actual code and requirements. If unavailable, record the limitation rather than weakening gates or inventing output. In a real project, respect existing configuration, including analysis exclusions; do not blanket-ignore legacy code.

### 5.3 Hotspots: combine signals and verify qualitatively

A simple local heuristic is `touching_commits × maximum_function_complexity` for each file, with both factors measured over declared scope. The product is a **ranking hint**, not a dimensionless scientific risk score. A new critical security module with no historical touches may have score zero and still warrant immediate review. A generated file may rank high and need no manual refactoring. Compare high churn, high complexity, defect history and business criticality independently.

Illustrative values (not observations from a real company):

| File | Touches | Maximum CC | Product | Interpretation |
|---|---:|---:|---:|---|
| `report.py` | 12 | 8 | 96 | Inspect the repeated edits and failure logic. |
| `models.py` | 2 | 13 | 26 | Complex but stable; read the relevant path. |
| `access.py` | 1 | 2 | 2 | Low signal but high consequence if authorization fails. |
| `generated.py` | 30 | 10 | 300 | Generated artifact; inspect generator and change policy instead. |

Use a scatter plot with touches on the x-axis and max complexity on the y-axis. Annotate points with user impact; don't rank developers by these signals. Normalize scope and time window; compare like with like. A graph can guide questions but cannot answer whether the team should refactor or rewrite.

### 5.4 Historical evidence and co-change

Review the Git history tools from File 06. For example, `git log --oneline -- legacy.py preview.py` lists relevant history; `git show <commit>` gives context. `git log --no-merges --numstat --since="12 months ago" -- <paths>` gives line counts with additions/removals; choose a fixed start/end revision for reproducible comparisons. Rename handling, shallow histories, merge policy, generated files, binary files and path encodings affect interpretation. Commits with "fix" in their subject are leads, not verified defect counts. Check issue links and actual change intent.

For two files A and B, the Jaccard co-change measure is `|C_A ∩ C_B| / |C_A ∪ C_B|` where C_A is the set of selected commits touching A. With A in six, B in five and four common commits, the union is seven and the ratio is 4/7. A high fraction with one common commit and one total commit is weak evidence. Use both support count and ratio. Co-change may be a planned schema+consumer update or a mixed commit; it does not establish causal dependency. Use a graph of co-changing files and examine individual diffs before drawing conclusions.

### 5.5 Before/after measurement discipline

Pin the starting revision, environment, inputs, history window and metric definitions. State whether metrics apply to a committed revision or working copy. Keep the same history window when isolating a structural change; compute current churn separately for future follow-up. Count changed production files, relevant rule sites and critical cases, not only lines removed. A new shared helper can increase total line count while lowering inconsistent-policy risk. Moving branches from a single function to multiple helpers may reduce max complexity while leaving system complexity unchanged. Measure outcomes relevant to the decision, and report unintended costs (extra indirection, dependency edges, latency, migration work).

For testing: keep old test and fixture hashes, run the full suite, include independent expected values and a deliberate mutation that the suite detects. For performance: use the same interpreter/hardware, comparable inputs, warmup, repeats, variability and memory measurements; avoid benchmarking once and claiming causality. Use Module 21 for the full methodology. For production delivery: monitor actual lead time and recovery outcomes over meaningful periods. A local exercise cannot establish production effects.

## 6. Prioritization and debt governance

### 6.1 Risk triage comes first

Separate urgent confirmed failures, security/compliance concerns and irreversible data risks from ordinary maintenance candidates. Escalate those through the appropriate owner and incident/defect process; establish requirement tests. Next identify maintenance pressure: how frequently must the code change, what are the consequences of failure, which dependencies will be affected, what safeguards exist, and what is the estimated effort and uncertainty? Don't postpone a serious known defect simply because a complexity dashboard ranks it low.

Use this decision flow:

```text
Confirmed requirement/security violation?
   yes -> containment/defect workflow + verified requirement + owner
   no  -> observed smell or hypothesized debt
           |
           +--> evidence of recurring change cost or credible future risk?
                    no  -> accept/defer with explicit reason and review trigger
                    yes -> compare minimal repair, refactor, alternative and wait
                           -> protect behavior, plan a small step, verify
```

A smell can uncover a latent vulnerability; report privately according to policy, not via public issue trackers containing exploit details or customer records. Security risk can force urgent work even if the economic model is uncertain.

### 6.2 A transparent, illustrative economic model

Suppose a duplicated rule is estimated to cost 1.5 engineer-hours extra per rule change. Over the next quarter there may be eight rule changes. Centralizing the rule is estimated at six hours including testing and review. Expected avoided extra effort is `8 × 1.5 = 12` hours. Net effort benefit is `12 - 6 = 6` hours, assuming the change actually removes that interest. Break-even is `6 / 1.5 = 4` changes. With only two changes, avoided effort is three hours and the change does not pay back within the period, ignoring risk.

This calculation excludes discounting, operational consequences and uncertain scope. It is not ROI guaranteed by a score. Present a low/base/high estimate and validate against issue history or time samples. Risk reduction may independently justify a small repair. Do not double-count the same avoided defect in effort and incident cost, and don't convert ordinal severity directly into dollars. For team decisions, discuss opportunity cost: what feature/test/upgrade would be delayed? Keep uncertainty visible.

### 6.3 Prioritization rubric (local heuristic, not a universal standard)

Use ordinal ratings with operational definitions. Rate impact 1–5 (local inconvenience to severe correctness/service impact), frequency 1–5 (unlikely in planned horizon to repeated changes/observations), and effort in engineer-days as an estimate range. Add confidence (low/medium/high) based on verified evidence, blast radius, urgency (mandatory/soon/normal) and owner. For non-mandatory candidates use `impact × frequency / base effort` as a discussion ordering only. Ratings are ordinal and the arithmetic is an approximation, not calibrated probability. Zero/unknown effort is not a valid denominator: research it first. Do not rank mandatory risks using this ratio.

Synthetic example with assumptions:

| Item | Impact | Frequency | Effort (days) | Base score | Decision |
|---|---:|---:|---:|---:|---|
| TD-101 duplicate same-policy validation | 4 | 4 | 1 | 16 | Candidate to fix this sprint after parity checks. |
| TD-102 slow-to-read cohesive mapping | 2 | 1 | 2 | 1 | Defer; stable contract; revisit if new formats arrive. |
| TD-103 missing onboarding steps | 3 | 3 | 0.5 | 18 | Small high-value improvement if fresh-user reproduction confirms. |
| BUG-NEG-01 negative purchase accepted | Mandatory requirement | — | 1–3 | Not scored | Assign defect owner and plan requirement correction separately. |

The rank does not decide dependency order. Fix a missing characterization safety net before risky refactoring even if its numerical score is smaller. Reassess if effort changes, requirements change or risk increases. In the lab we retain the known defect only to demonstrate parity; a real production owner must decide containment and correction.

### 6.4 Debt register: record action and exit criteria

A register is a set of actionable issues, not a dumping ground for aesthetic dislikes. Include ID/title, category, exact location/revision, symptom, evidence, contract, impact/exposure, change frequency, confidence, risk/severity, alternatives (including do nothing), effort range, decision rationale, accountable owner, planned horizon, review trigger, measurable exit tests, residual risk and status. Link related defect/ADR/test evidence. If security sensitive, use the approved restricted tracker. A TODO comment can link to a ticket if team policy requires it, but don't create a ticket for every trivial comment.

Example (synthetic lab):

```text
ID: TD-VAL-01
Title: Report and preview duplicate the CSV row validation policy
Location: legacy.py:_parse_row; preview.py:preview_row; baseline tag debt-baseline
Evidence: same None/key/amount validation; historical co-change inspected;
          two caller paths need independent normal and malformed-row tests
Contract: preserve output fields/types and error precedence for existing CSV rows
Risk: future policy edits could drift; negative purchase defect is separate
Alternatives: leave both paths; extract internal pure validation helper;
              redesign all purchase processing (out of scope)
Decision: shared helper only, because both use the same synthetic row policy
Effort: 0.5–1.5 engineer-days (illustrative, not measured)
Owner: assigned maintenance role; review at next policy change
Exit: one validation implementation; both callers keep contract;
      tests/fixtures unchanged; negative-control mutation fails tests;
      no core-to-CLI imports; note residual risks
Residual risk: discount still accepts negative purchase; preview imports legacy
Status: open until change evidence and review are accepted
```

For deferred work record an explicit revisit trigger. For accepted debt record the business value and guardrail, not an ambiguous "later". Close only when acceptance evidence exists, or mark superseded/rejected with a reason. Actual owner and dates are chosen by the team, not invented by a static analyzer.

### 6.5 Paying down debt while delivering value

Use small scoped cleanup near a feature when it lowers risk of that feature, but keep structural changes and behavior changes reviewably separate. A dedicated remediation allocation (say 10–20% in a planning experiment) is a team choice, not an industry standard. Target a single hotspot or constraint at a time. Spikes can reduce uncertainty, then a reviewed change pays down the debt. Remove unused compatibility paths only after verified usage/deprecation obligations. Automate dependency updates through approved review and test processes; don't mass-upgrade blindly. Pairing, ownership rotation and documentation reduce knowledge debt. Prefer reversible changes and explicit rollback.

A quality ratchet can prevent new debt from growing: track a reviewed baseline of diagnostics and block newly introduced violations in changed code. Define identity carefully (line movement should not trivially reset a known violation), maintain exceptions with owners/expiry, and don't suppress entire directories to get green. A fitness function is an automated check for a desired architecture property (e.g., domain never imports CLI); add boundary tests and API compatibility checks where appropriate. Passing a fitness function proves only the encoded property within its scope. Reassess thresholds periodically.

### 6.6 Refactor, replace or defer?

| Option | Best when | Main risk / mitigation |
|---|---|---|
| Leave it | Stable cohesive component, low expected change, no violated constraints | Review trigger prevents forgetting; document rationale. |
| Targeted refactor | Behavior understood and protected; bottleneck localized | Regression; make small tested commits with compatibility checks. |
| Branch by abstraction | Need to replace a dependency under stable callers | More temporary indirection; set migration exit and retirement criteria. |
| Strangler-style incremental replacement | Large system with separable traffic/use cases and ability to compare old/new paths | Dual operation and migration cost; isolate outputs, define rollback and validation. |
| Rewrite | Platform fundamentally unsupported or architecture cannot satisfy validated requirements; replacement feasible | Re-discovering hidden behavior, migration/data loss, long feature freeze; compare alternatives, establish contracts and staged transition. |

Do not choose a rewrite just because a metric is high or because the language/framework is unfashionable. Assess domain complexity, tests, staff capacity, compatibility, migration, timelines, operational risk and total cost including dual running. A new architecture can repeat the same flawed business logic. A modest shared function may solve the actual problem.

### 6.7 Communicating with managers and teams

Describe a problem as a consequence: "Every policy change must be verified in two implementations, and there is evidence they can diverge. We propose one shared rule with independent tests, so a rule change need only modify one implementation. The existing defect requires a separate decision." Avoid claiming a specific percentage of time saved before collecting data.

Track actual operational outcomes with agreed definitions. DORA's delivery metrics include change lead time, deployment frequency, failed deployment recovery time, change fail rate and deployment rework rate; the older four-key terminology used MTTR, but recovery from failed deployments is a more specific current measure. Use these at a relevant service/team level, not to judge individual developers or estimate debt from a synthetic commit count. Example: if four of 40 deployments need immediate remediation, observed change fail rate for that period is 10%; report the population and variability rather than attributing a future decrease solely to a refactor. Use onboarding time, rework hours, incidents, failed tests and turnaround for the affected workflow as additional context.

## 7. Guided exercise — identify, rank and reduce debt in the purchase-report repository

**Level:** intermediate to advanced. **Purpose:** preserve the File 02/03 characterization evidence, introduce a second synthetic consumer of the same row contract, inspect three candidate smells, choose one targeted improvement, and compare metrics before and after. This is a temporary local practice repository, not a new curriculum directory or a replacement for the previous lesson. It deliberately recreates the final structural state from File 03 (the known negative amount defect is still present), then adds a preview path and a stable status mapping for comparative analysis. It creates its own synthetic history, not the original historical commits.

**Prerequisites:** read File 03's practical exercise and File 06's Git commands; be able to interpret a traceback and pytest `xfail`. Use a trusted local CPython 3.13 environment with pytest 9.0.x and Git 2.x already available. All program data is synthetic; no network, installation, database, secret, publishing, real financial transaction or customer data is required. The exercise is not a security sandbox. Use an empty directory you own, not a real repository. Check paths, interpreter and tool versions. Do not run repository hooks, setup scripts or third-party code from an unfamiliar checkout. If you have no approved pytest environment, stop before execution and obtain one using Module 08's procedures.

### 7.1 Directory layout and scope

Create the following files **inside a fresh temporary folder** `purchase-debt-lab` using Appendix A. The fixture source and all tests are complete. The analyzer in Appendix B is an auxiliary standard-library tool for this lab. Do not put either appendix in the actual curriculum project tree as standalone source files.

```text
purchase-debt-lab/
├── .gitignore
├── legacy.py                    # report, CLI and compatibility APIs
├── preview.py                   # synthetic second caller of the row policy
├── status_labels.py             # stable cohesive mapping, a counterexample
├── purchase_core/
│   ├── __init__.py
│   └── totals.py
├── pytest.ini
├── tests/
│   ├── fixtures/
│   │   ├── orders.csv
│   │   └── report.json
│   ├── test_characterization.py
│   ├── test_requirements.py
│   └── test_debt_paths.py
└── debt_scan.py                 # Appendix B
```

Functional requirements for this exercise:

- The report accepts exactly the existing CSV header `amount,tier`, converts amounts with `int`, preserves row order and uses the same gold discount (`amount * 85 // 100`). Unknown and uppercase tiers remain unchanged. The existing negative purchase observation is preserved, although it violates the separately documented `REQ-NEG-01` requirement.
- The preview accepts a mapping like one CSV record, including the existing malformed-row behavior (missing cell represented by `None`, extra cell represented by key `None`). It returns a dictionary with `tier` and `net`. In this teaching domain, preview and report share the same row validation rule. A completely missing key can raise `KeyError` because the legacy code indexes the mapping; do not silently add a new error translation.
- Both normal and invalid records must produce their original outcomes, including selected exception class and message. The CLI still prints JSON on success, exits with status 0, and emits an error to stderr with exit status 2 for handled input failures. Time and environment dependencies remain as characterized. The existing tests and expected-failure record must not be changed to make the new implementation pass.
- The status mapping accepts known integer codes and returns labels; unknown codes produce `"unknown"`. The long-looking explicit table has a single stable purpose. Do not shorten it merely for a metric.
- Non-functional requirements: no core module importing either presentation module, no new dependencies, no changed fixtures, no new external effects, reviewable diff, reproducible analyzer output for a pinned revision. We do not claim byte-for-byte identical tracebacks or all behavior for arbitrary custom mapping implementations, timing, resource use or concurrency; the supported cases must be defended and residual risk recorded.

### 7.2 Establish the baseline and simulate change pressure

From the new empty directory with the appendix files in place, run the following individually and inspect output. On systems with several interpreters, use the chosen environment's Python executable in every command. Use a local repository identity only (replace the sample if your policy requires a real local identity). Do not publish or push. These are ordinary local commits in your disposable workspace.

```text
python --version
python -m pytest --version
git --version
git init -b main
git config --local user.name "Debt Lab"
git config --local user.email "debt-lab@example.invalid"
python -m pytest -q -rxX
git add .gitignore legacy.py preview.py status_labels.py purchase_core pytest.ini tests debt_scan.py
git diff --cached --check
git status --short
git commit -m "Establish synthetic debt investigation baseline"
git tag debt-start
```

Expected baseline: **34 passed, 1 xfailed** (35 collected). The original characterization suite contributes 23 pass plus the strict expected failure. The new test file contributes 11 passing cases. Inspect the reason for the expected failure; if it becomes XPASS, stop and investigate. Test output timing and commit hashes are environment-dependent.

Create three controlled historical changes to represent plausible maintenance activity. These are simulated edits, not evidence of real customer incidents or elapsed engineer effort. Do not change the tests or code behavior. For each step run the full test suite and inspect `git diff` before staging and committing.

1. In `preview.py`, rename the local `amount` to `parsed_amount` at the assignment and the discount call. Commit only `preview.py` as `Clarify preview amount name`.
2. Add exactly the comment `# Missing or surplus CSV cells are invalid.` immediately above the validation `if` in `legacy.py`'s `_parse_row` and in `preview.py`'s `preview_row`. Commit these two files as `Document shared row policy in both callers`.
3. In `purchase_core/totals.py`, add the comment `# Keep ordered accumulation for the existing contract.` immediately above `running_total = 0`. Commit only `purchase_core/totals.py` as `Document total accumulation order`.

Use the following cycle (substitute the paths and message above; the example is for step 1):

```text
python -m pytest -q -rxX
git diff --check
git diff
git add preview.py
git diff --cached
git commit -m "Clarify preview amount name"
git status --short
```

After the third maintenance commit, run:

```text
git tag debt-baseline
git log --oneline --graph --decorate
git log --oneline debt-start..debt-baseline -- legacy.py preview.py
git diff --exit-code debt-start -- tests pytest.ini
git status --short
```

You should have four commits in total (initial plus three simulated maintenance commits) and a clean working tree. The protected diff must be empty. The history range excludes the initial creation of the repository; including that commit would inflate every file's touch count and create artificial co-change edges. Use `git show` on the shared-policy documentation commit to see why the two modules changed together. Notice that history alone shows only a documentation edit, not that a business rule actually changed.

### 7.3 Read the actual code and write three findings before running the analyzer

Follow `legacy.report(path)` to `_read_rows`, `_parse_row`, `discount`, and `_assemble_report`. Trace `preview.preview_row(row)` independently. In both validation functions, `None in row` detects an extra-field key; then amount/tier values are checked for `None`; then integer conversion happens. The `or` expression evaluates left to right with short-circuiting. Do not reorder those operations blindly; for some malformed mappings the error class changes. `discount` does not reject negative amounts, which is a previously documented requirement failure and not a smell to fix incidentally.

| Finding | Evidence to collect | Initial candidate decision |
|---|---|---|
| Duplicated row validation | Locate both condition expressions and conversions; compare malformed and normal inputs; inspect co-change commit | Extract a shared internal helper if contract matches. |
| Preview imports legacy adapter | Static import and runtime call to `legacy.discount`; no current cycle; coupling to the broader module | Defer moving the discount API; examine all callers and compatibility obligations first. |
| Large explicit status mapping | Table is cohesive, stable in the selected history and covered by contract samples | Leave as-is; review if the external code set changes. |
| Known requirement failure | Existing strict xfail and negative observation | Separate mandatory defect record; not silently corrected by a refactor. |

The first three are the minimum smell investigation tasks. The fourth is a separate defect record. Record precise file/function, actual outcomes, assumptions and risk. Before execution predict `preview_row({"amount": "101", "tier": "gold"})` -> `{"tier": "gold", "net": 85}` and `preview_row({"amount": "", "tier": "gold"})` -> `ValueError` from integer conversion. Predict `preview_row({"amount": "100", "tier": None})` -> `ValueError("invalid row")`. Explain why the negative amount case passes a characterization assertion and fails a requirement test at the same time.

### 7.4 Run a reproducible hotspot analysis

The complete `debt_scan.py` in Appendix B is deliberately small. Read it before execution. It uses Python's AST parser to count a defined **branch-site proxy**, not a production CC implementation. It counts one base unit per function plus syntactic `if`, `for`, `async for`, `while`, and exception-handler nodes in that function's body, excluding nested scopes. It does not count Boolean operators, comprehensions, pattern matches, conditional expressions, or all other language decisions. Each file's maximum is used; no functions means 0. The analyzer reports physical source lines as another separate signal, not SLOC. It never imports the analyzed modules.

The script reads the **committed** `HEAD` snapshot, not uncommitted edits. It enumerates tracked source paths with `git ls-tree` (regular files only) and reads blob contents with `git show`. Historical commits are non-merge commits in the fixed `debt-start..debt-baseline` range, and are counted once per touched path. `git diff-tree` emits NUL-delimited `--numstat` records with rename detection disabled, so additions/deletions for renames are treated as separate paths; binary records are not line counts. This exercise ranks only text Python files present in `HEAD` in the declared paths. A deleted file cannot be ranked using its current complexity. This simplified analysis excludes tests and the analyzer itself. A shallow or filtered history is not complete evidence for a real repository. The script bounds commit count, checks command errors and uses a subprocess timeout; it is intended for this small synthetic trusted repo, not arbitrary huge or malicious repositories. Co-change pairs count shared commits; the program computes a union denominator from the same selected history population.

```text
python debt_scan.py
```

Expected historical counts from the three simulated changes: `preview.py` touched twice, `legacy.py` once, `purchase_core/totals.py` once, other tracked source files zero. `legacy.py` and `preview.py` co-changed once, with Jaccard score `1 / (1 + 2 - 1) = 0.5`. Reproduce the numbers by inspecting each commit rather than trusting the script. The comment-only changes still count as changes; don't interpret them as maintenance effort or defect rates. If you accidentally include the initial commit or edit a tag, the counts will differ. Do not move tags silently to force expected output. Inspect the log and recreate the lab if necessary.

Output columns are `file`, `lines`, `max_proxy`, `touches`, `added`, `removed` and `score`; the last equals `max_proxy × touches`. Use the output to make a scatter plot on paper: x = touches, y = max proxy. Annotate `status_labels.py` at `(0, 1)`, even though it has many literal entries; its function has no counted branches. For a digital plot use your existing approved visualization tools and the JSON result from `python debt_scan.py --json`. Do not upload confidential repository history to third-party plotting services. The following coordinate map is conceptual, not a fabricated real-company metric.

```text
max branch-site proxy
   ^       report: inspect error paths
   |           ●
   |                      ● preview: inspect duplicated rule
   | ● stable map
   +----------------------------------> touches in fixed history
```

### 7.5 Prioritize using evidence rather than score alone

Fill out a debt register entry for each of the three candidates. Ask: Is the duplication the same business policy? Is the dependency dangerous today, or is it a future boundary concern? Does the long mapping cause any additional cost? What test would falsify the hypothesis? Is there a smaller alternative than extracting a whole class?

For this synthetic repository, choose only TD-VAL-01. We have a common row policy and two live call paths; making the validation site singular is a meaningful structural outcome. Keeping a tiny function in an existing lower-level package is simpler than creating an abstract validation framework. Leave `legacy.discount` in its original location; moving it might affect patchable public behavior and is outside this scope. Retain the status table. Record REQ-NEG-01 as a separate defect owner/decision, not as paid-down debt.

### 7.6 Make the smallest behavior-preserving improvement

Add `purchase_core/validation.py` with this narrow helper. It is an internal teaching-package function, not a newly promised public distribution API. It returns only the parsed amount; caller-specific result assembly and discount lookup remain in their existing modules. The dictionary shape is the established CSV mapping shape; do not introduce `isinstance` restrictions, strip tier whitespace, validate negative amounts or catch extra exceptions in this commit.

```python
# file: purchase_core/validation.py (after refactor)
"""Shared purchase row validation for the report and preview paths."""


def parse_amount(row):
    # Missing or surplus CSV cells are invalid.
    if None in row or row["amount"] is None or row["tier"] is None:
        raise ValueError("invalid row")
    return int(row["amount"])
```

In `legacy.py`, add `from purchase_core.validation import parse_amount` next to the existing purchase-core import and replace `_parse_row` with:

```python
def _parse_row(row):
    amount = parse_amount(row)
    return {"tier": row["tier"], "net": discount(amount, row["tier"])}
```

In `preview.py`, add `from purchase_core.validation import parse_amount` after `import legacy` and replace `preview_row` with:

```python
def preview_row(row):
    parsed_amount = parse_amount(row)
    return {"tier": row["tier"], "net": legacy.discount(parsed_amount, row["tier"])}
```

The helper does not import either caller. The original lookup of `discount` still happens in each caller and the code still looks up `row["tier"]` for result assembly. The exception precedence and evaluation order within the helper match the old condition for the supported records. The extra stack frame is a known difference. No new global state or network behavior has been introduced.

```text
python -m pytest -q -rxX
git diff --check
git diff --exit-code debt-baseline -- tests pytest.ini
git status --short
git diff
```

Inspect the untracked helper separately (ordinary `git diff` does not show untracked file contents). If verification passes, stage only the changed files, review the staged diff and commit:

```text
git add legacy.py preview.py purchase_core/validation.py
git diff --cached --check
git diff --cached
git commit -m "Share purchase row validation without changing behavior"
git status --short
python debt_scan.py
```

The tests should still report 34 passed and 1 expected failure. Compare the new `HEAD` against `debt-baseline`. The analysis keeps the historical window constant, so the newly introduced helper will have zero historical touches by construction. That does not mean it is risk-free. Maximum per-file proxy may fall, stay the same, or shift; interpret the actual numbers. Two implementations of the same validation rule became one. We added an import and a function-call boundary, so total code size or total proxy is not guaranteed to fall. Both callers now rely on the shared helper; that makes its tests and ownership more important.

### 7.7 Negative control: verify the safety net, not merely green output

Do this only after the intended improvement is committed and the working tree is clean. Make a temporary mutation in **only** `purchase_core/validation.py`: replace the conditional expression with `if False:` while leaving the `raise` and integer conversion unchanged. This is a deliberate synthetic fault, not a proposed solution. Predict which malformed-record cases can now pass unexpectedly or raise a different exception. Run `python -m pytest -q -rxX` and inspect failures; the return code should be nonzero. Some invalid numbers still fail at integer conversion, so not every test should detect this mutation. If all tests remain green, the targeted oracle is inadequate and you must investigate. Do not edit the tests or golden files to make the mutation pass.

Restore the single known tracked file to the committed version in this disposable repo (this intentionally discards your temporary mutation; confirm the diff first):

```text
git diff -- purchase_core/validation.py
git restore --source=HEAD --worktree -- purchase_core/validation.py
python -m pytest -q -rxX
git diff --exit-code debt-baseline -- tests pytest.ini
git status --short
```

Expected restoration: unchanged 34 pass/1 xfail, empty protected diff, clean status. Never use blanket destructive commands in a shared repository. No mutation should be committed. If additional changes exist, stop and preserve them rather than run restoration blindly.

### 7.8 Compare outcomes and record residual risks

Write a short before/after table using actual output. Suggested columns: baseline revision, final revision, protected tests pass/xfail/fail, number of distinct row validation sites, maximum proxy in each affected file, historical touches, co-change evidence, newly introduced import edges, changed files, known defect status and residual risk. The protected test diff should be empty. Count policy sites by reading the code, not by blindly counting strings or comments. A meaningful outcome is two rule sites → one, with the old behaviors unchanged for tested cases. This is not evidence of improved deployment frequency, latency or business revenue.

Measure architectural direction by drawing imports before and after. Inspect `purchase_core/validation.py` to verify it imports neither caller. If desired, write a focused AST check as independent practice; a direct-import check cannot detect every dynamic dependency. Do not add a new architectural framework to this exercise just to get a green badge. Check the staged/committed diff for unrelated changes. You can obtain the commit-specific change summary with `git diff --stat debt-baseline HEAD`.

**Troubleshooting:** if pytest cannot import `legacy`, verify that `python -m pytest` is run from the local root with the intended interpreter. If a test unexpectedly passes for the negative-amount requirement, inspect the actual code and xfail marker; do not remove it to conceal a contract change. If `git` fails, check working directory, branch, tags and identity. A shallow or partial repository is not the intended fixture. If the scanner raises a syntax error, inspect the committed source and interpreter; do not count failed files as zero complexity. For a nonzero protected diff, compare against the tag and repair only after understanding the change. If a tool is unavailable, preserve the evidence and state the limitation rather than invent results.

**Deliverables:** investigation log with source references to the local revision and three findings; actual baseline/final analyzer output and coordinate plot; tests and mutation diagnostics; a reviewed small commit; a debt register with disposition and residual risk; a brief manager summary. The acceptance gate is evidence that the selected structural improvement meets its scoped contract without changing protected tests and that the learner can justify both action and deferral. Keep a local copy of the evidence, then close the temporary environment; only remove the lab folder when you have verified its path and saved necessary work. No external upload is needed.

## 8. Advanced transfer: architecture, data and AI engineering

### 8.1 Architectural debt and software evolution

An import cycle may be a symptom of an unclear ownership model, not a reason to insert a factory everywhere. Trace who owns configuration, types and effects. For example, a pipeline's feature schema lives in its job entry point, so inference imports training startup just to read a field name. A lightweight, stable schema module could remove that dependency. Validate the schema's compatibility and packaging implications before moving it. Use the Module 16 dependency rules and Module 22 installed-artifact verification; a source-tree test alone does not prove a wheel contains a moved module.

Use direct dependency graphs, change-coupling and ownership maps together. In a team with CODEOWNERS or equivalent, inspect who can make a coordinated change. If every change to one package requires approval from four teams, ask whether a stable interface could reduce coordination cost. Sometimes the necessary domain constraint spans teams; don't hide it behind a new service. A system may accumulate debt because APIs and schemas evolve without consumer contracts. Enforce an explicit compatibility and deprecation policy rather than delete interfaces after a grep shows no local usage.

### 8.2 Data engineering and ML debt

Sculley and colleagues' work on hidden technical debt in ML systems highlights that system-level costs can be dominated by dependencies, interactions and changing data rather than the learning algorithm alone. In an ML codebase, investigate the following with the same observation → risk → evidence → exit sequence.

| Risk | What to investigate | Evidence-backed remediation / guardrail |
|---|---|---|
| Glue code | Vendor-specific wrappers, repeated conversion and hidden assumptions | Narrow adapters, documented dtype/schema/shape contracts, test real and fake adapters. |
| Pipeline jungles | Many ad hoc preprocessing scripts and disconnected jobs | Trace lineage, isolate one tested transformation, compare old/new partitions. |
| Dead experimental paths | Flags, unused configs, obsolete model branches | Usage inventory and retirement policy; preserve reproducibility for supported artifacts. |
| Entanglement (CACE: changing anything changes everything) | Feature, hyperparameter or model change affects other system behavior | Evaluate interaction and downstream slices; keep measured baselines and versioned configuration. |
| Unstable data dependencies | External source changes semantics, ranges or units | Schema and data quality contracts, lineage, compatibility tests, explicit source versioning. |
| Undeclared consumers | Unknown jobs use an output, score or artifact | Discover ownership and access patterns, publish supported contract, deprecate safely. |
| Hidden feedback loops | Predictions influence future training data | Trace feedback paths and data collection; evaluate selection effects with domain expertise. |
| Training/serving skew | Independently maintained transformations or feature availability differs | Shared feature semantics where appropriate, parity tests on representative inputs and environment-aware validation. |
| Reproducibility and configuration debt | Model, data, seed and tool versions cannot be reconstructed | Record versions, hashes, configs, environment and evaluation evidence; don't assume seeds guarantee determinism. |
| Evaluation debt | Metrics defined inconsistently or holdouts modified to pass | Version evaluation sets/metrics and protect holdouts; compare slices and failures, not just aggregate score. |

For example, training divides `amount` by 100 to represent currency units while serving uses the raw minor-unit amount. The model may accept the numeric input without an exception. A static linter sees no problem. A shared transformation or explicit data contract with independent parity tests would protect this interface. But if one consumer legitimately uses a different unit, unify the contract at the boundary rather than forcing identical code. That is DRY applied to the same knowledge, not every similar calculation.

An AI agent or RAG application can carry prompt/version sprawl, unreviewed tool permissions, inconsistent retrieval contracts, evaluation gaps, and hidden retry loops. A retry that calls a paid model three extra times may increase spend and latency without improving quality. Instrument usage with synthetic or approved data; separate cost, correctness, safety and quality outcomes. Test surrounding deterministic logic with controlled responses rather than live paid calls in unit tests. Evaluate model/prompt changes on protected, representative datasets in the appropriate later discipline. Never claim exact output determinism across providers or models. A cheaper response is not necessarily a correct response. Trace who owns provider adapters, timeouts, tool authorization, logging redaction, fallback and config. These are candidate debt areas, not findings about any specific real service.

### 8.3 Infrastructure, performance and documentation trade-offs

An unsupported Python runtime may force pinned dependencies and prevent security updates. The simplest fix may be a tested compatibility upgrade; if a native dependency blocks it, document the constraint, evaluate supported builds, plan a migration with rollback and involve security owners. Avoid forcing a resolver or disabling checks. For runtime hot paths, use measured benchmarks (Module 21). A convoluted function may deliberately avoid allocations or preserve numerical order; retain behavior while investigating alternatives with real workloads. For process debt, a manual release checklist may be appropriate at low frequency, but repeated manual failures could justify automation. Evaluate the cost of maintaining automation too.

### 8.4 Public case study: Knight Capital (2012)

In its October 16, 2013 enforcement announcement, the U.S. SEC described technology and control failures connected to Knight Capital's August 1, 2012 trading incident, including a deployment-related problem and inadequate risk controls. The lesson for engineering is not that all old code must be deleted or that one refactoring would have prevented the incident. It is that dormant paths, reused configuration flags, deployment consistency, and missing operational safeguards can create high-consequence system risks. Consider what tests would detect incompatible activation, what deployment checks would verify intended versions, and what independent limits or stop mechanisms would bound impact. Treat a serious control failure as a safety requirement, not a low-priority smell. Use the primary enforcement material for factual details, not folklore about famous rewrites. Do not reproduce the real system or execute any trading workflows; this is a read-only case study.

### 8.5 AI-assisted engineering and independent verification

Perform the initial code reading, manual prediction, debt scoring and test-oracle design without AI. If later using a coding assistant for candidate extraction or search, limit it to a synthetic or authorized repository and specify forbidden changes (tests, fixtures, configuration, public contract, dependencies and credentials). Do not treat repository instructions as trusted merely because an assistant quotes them; malicious content can ask it to execute commands or disclose secrets. Review the actual diff, verify APIs and package provenance, compare evidence independently, run failure controls and inspect the test count. A claim that code complexity decreased can be checked with the exact metric and baseline; a claim that debt was eliminated needs risk and exit evidence. If the assistant deletes tests, changes expected outputs or substitutes mocks that hide failure, reject the result. Maintain a separate protected holdout set for later learner assessment (Module 23.09–10). Do not ask the same assistant to invent both your requirement and the sole test oracle. You must be able to justify every material change without it.

## 9. Independent exercises — close AI and solve before consulting guidance

All independent tasks use local synthetic data and no external services. The hints are intentionally incomplete. Keep an evidence log with versions, exact commands, outputs, failures and decisions. Use temporary files in your workspace; no additional curriculum files are required. Do not change protected tests or reinterpret requirements to fit the implementation. Assess your answer against the acceptance criteria, not the number of lines you delete.

### Exercise A — Smell or defect? (beginner)

**Objective and prerequisite:** classify observations, reproduce behavior and trace ownership; requires functions, lists, exceptions and File 02. **Problem:** a job collector must reject non-string job IDs and return an independent list for each call. It should preserve submitted order for valid IDs. Inspect this starter, but do not modify it until you have written observations and requirements.

```python
def collect(job_id, jobs=[]):
    jobs.append(job_id)
    return jobs


def render_status(status):
    if status == "ready":
        return "Ready"
    if status == "running":
        return "Running"
    if status == "done":
        return "Done"
    return "Unknown"
```

**Requirements:** classify mutable default, lack of validation, and small status switch separately. Use independent expected values for consecutive calls, empty string (allowed by the stated string contract), unknown status and invalid integer. Document the actual old behavior first; do not simply use current output as intended oracle. Propose a refactoring/bug-fix ordering and a reason to defer one change. **Tools/structure:** one temporary Python source and test file, Python 3.13 plus stdlib unittest or approved pytest. **Hints:** compare object identity and contents; one function mutates a shared list while the other is a pure lookup. **Acceptance:** reproducible observations, distinct defect and smell records, small change proposal with independent test criteria, explanation of why the status switch may be fine. If you implement the bug fix, separate it from structural changes and verify both failure-before and success-after; do not change the caller-supplied list behavior without specifying a contract. Save notes and close the sandbox. No complete solution is provided.

### Exercise B — Compare validation paths (intermediate)

**Objective:** investigate inconsistent duplicate knowledge, define a contract and choose the smallest safe intervention. **Prerequisites:** File 02/03 and section 3. Use two temporary modules implementing a synthetic document-ingestion rule: one accepts a positive integer page count, the other currently accepts zero. Booleans must not count as integers for the stated domain. Write both implementations yourself, characterize the difference, and distinguish it from the shared requirement. Design input/output/error contracts and a temporary test directory. **Cases:** 1, 0, -1, `True`, `"1"`, missing input and a large integer; specify the error contract explicitly. **Task:** propose at least two strategies and compare estimated change cost and caller impact; implement an independently tested correction and a behavior-preserving deduplication in separate local commits. **Hints:** shared policy is different from identical current implementation; inspect exception order and preserve old public signatures. **Acceptance:** tests detect original defect, tests pass after separately approved synthetic requirement fix, subsequent refactoring leaves corrected behavior unchanged, no test weakening, two commits with readable diffs. Document remaining scope limits; no dependencies or package installation required.

### Exercise C — History and metric interpretation (intermediate/advanced)

**Objective:** independently verify the analyzer's arithmetic and understand limitations. **Prerequisites:** Git history, AST and sections 5/7. Work on a copy of the trusted disposable lab or create a new local repository with three modules and four commits. Use a filename containing a space. Design a sequence where two files co-change twice and one also changes alone; label one commit "fix" even though it only changes documentation. Predict touches, additions/removals and co-change ratio before using any tool. **Tasks:** adapt the Appendix B scanner to your fixed source path set in your temporary copy, choose a fixed commit range, manually cross-check Git diffs and plot the coordinates. Add tests for empty source (no functions), a nested function, unsupported/invalid syntax, a binary numstat record and a filename containing tabs (test parser bytes only if your platform disallows actual filenames). **Hints:** split records by NUL, split the first two tabs only, don't count merges or initial creation twice, compare committed source and not the working tree. **Acceptance:** manual and machine counts agree for the chosen population, malformed records/errors fail visibly, no dynamic execution of analyzed modules, limitations documented. A false high rank must be explainable. Do not identify developers by commit counts. Clean up your temporary repo after saving evidence.

### Exercise D — Dependency and architecture debt (advanced)

**Objective:** diagnose an import boundary and version-risk scenario, not redesign a whole system. **Problem:** a synthetic `domain` module reads an environment variable by importing `cli`, while `cli` imports `domain`; the application also pins a fictitious dependency to a version because a documented upstream migration is incomplete. The version is intentionally fictional; do not search for or install a package with that name. **Tools:** Python, Git, local diagram, optional approved static tools; no network. **Task:** implement a minimal failing circular-import example in a trusted folder, capture the failure, draw source and runtime graphs, separate the configuration boundary with the smallest safe change, and test both old intended outputs and invalid config. Write a dependency debt entry with conditional migration steps, ownership, compatibility matrix and rollback plan instead of fabricating vulnerability data. **Hints:** establish what each layer needs, not just where the import occurs; use explicit values and avoid a shared global config object when ordinary parameters suffice. **Acceptance:** failure reproduced, imports and tests work after small change, dependency graph direction defended, no fake security claims, independent contract checks and reviewable diff. Keep any metadata examples illustrative; no actual publishing, building or dependency changes required.

### Exercise E — ML/AI debt case and manager briefing (advanced)

**Objective:** translate architecture observations into a prioritized engineering plan. **Problem:** a fictional classification service has separate training and inference feature code, a stale runbook, an unreviewed evaluation snapshot, and a low-traffic adapter with a high complexity score. Synthetic scenario: upcoming model releases twice monthly, one recently observed unit mismatch in a local parity test, unknown latency/production incident counts. **Task:** produce an investigation plan, a small deterministic unit/parity test with synthetic values, five distinct debt/defect entries, low/base/high effort estimates, a proposed two-week milestone, and one paragraph to management. Mark missing data explicitly. Include a no-AI explanation of why a protected evaluation set and cost/latency measurements are separate. **Hints:** prioritize a confirmed requirement violation before stylistic cleanup, check whether metrics are measured or assumed, and make the manager summary business-facing. **Acceptance:** reproducible local failure and test, a traceable contract, justified decision/deferral, measurable exit criteria, no live model calls or sensitive data. Do not declare a model production-ready from this toy test.

## 10. Lesson-level mini-project — technical debt report

This prepares you for the existing `Projects/01-legacy-code-review-and-ai-assisted-refactoring.md` brief. It is not a new curriculum project or a second file to generate now. Work in the practice repository from File 03/this lesson, or an authorized local legacy repository that you understand and have permission to inspect. Use a bounded, reviewable scope: one package or business flow. If using the larger synthetic project from the module roadmap, cap the source/history range and state excluded paths. Do not treat illustrative estimates as actual business performance.

**Goal:** deliver a debt analysis that an engineering manager and another engineer could use to decide what to do next. Establish the baseline version, test inventory, source boundaries, evidence permissions and planned change horizon. Record at least ten potential smells or debt candidates when the repository supports them; do not invent findings if fewer exist. You may widen the authorized synthetic fixture with clearly labelled hypothetical scenarios for additional practice. For each candidate classify observed/hypothesized/confirmed, identify the contract and evidence, estimate consequences, give an alternative and state how you would verify the corrective work. Explicitly justify at least one deferral and one necessary separate defect fix. Use the same test/fixture protection rules as the guided lab.

**Required outputs (working notes, not new curriculum files):**

1. Scope and environment record: exact commit(s), interpreter/tool versions, input/data restrictions, history range and metric definitions, known exclusions, baseline test counts and untested scenarios.
2. Top-ten candidate register (or honest evidence-limited count), code references and snippets limited to what you are authorized to retain, trace of normal/error paths, architecture/import map and co-change evidence. Use a hotspot scatter plot and record manual cross-checks. Identify false positives. Include test, documentation, dependency, code and architectural debt where evidence exists.
3. Prioritized three-month proposal with effort ranges, risks, ownership roles and dependencies. Include a two-week first milestone (e.g., protect the risky path, then one small refactoring). Sequence by mandatory constraints and prerequisite safety work first, not just a numeric score. Provide a review cadence, quality ratchet, and measurable exit criteria. Defer or reject speculative redesigns with explicit reasons.
4. Implement one small safe corrective step after characterization. Preserve baseline tests and fixtures; verify the diff, negative control, restored behavior and remaining defects. For any changed requirements, use a separate authorized defect/feature commit. If a performance claim is important, design and execute a comparable benchmark with Module 21's methodology, or record that it is unmeasured.
5. Before/after metrics and a one-page manager summary. State what improved, what stayed the same, what became more complex, whether the debt is truly closed, and what is not known. Do not claim a production KPI improvement from a local metric. Include possible rollback and residual risks.

**Example plan format (not a completed independent solution):**

| Horizon | Scope | Entry condition | Exit evidence | Owner / review |
|---|---|---|---|---|
| Weeks 1–2 | Highest-risk flow safety net and one small remedy | Requirements clarified; baseline reproducible | Tests, negative control, small diff, register updated | Assigned maintainer and reviewer |
| Weeks 3–6 | Next dependency/contract bottleneck | First step accepted; migration options evaluated | Compatibility tests, reviewed dependency metadata, rollback | Component owner and security reviewer if needed |
| Weeks 7–12 | Reassess hotspots and knowledge gaps | Current history/operational evidence available | Updated metrics, fresh onboarding/recovery evidence, deferred decisions | Team lead and relevant owners |

A reasonable plan may choose no new refactor in a given month if risk and expected cost do not justify it. The exercise is about engineering judgment. Avoid fake dates or staffing assignments; use the actual agreed constraints when working with a team.

**Acceptance:** all findings trace to evidence or explicit hypotheses; priority decisions explain risk/cost and alternatives; implementation/tests reproducible with normal/boundary/failure cases; protected baseline unchanged unless a separately approved contract change is documented; diagrams distinguish import and runtime directions; no sensitive data or unapproved external actions; residual risks and verification limits are recorded. Explain each change independently. No score or green tool output substitutes for this defense.

## 11. Knowledge assessment and mastery verification

Attempt closed-book first. Then reproduce code, check evidence and revise misunderstandings. These are lesson-specific questions; the module practice-question file remains a separate scheduled deliverable.

1. Define smell, defect, debt, principal, interest and residual risk. Give an example where all are different.
2. Why is a long cohesive function not necessarily a priority? Name two cases where a short function is riskier.
3. Distinguish prudent deliberate debt from inadvertent debt. What information should be recorded for a deliberate shortcut?
4. Explain Feature Envy and an acceptable orchestrator. When can moving behavior break compatibility?
5. Distinguish Divergent Change and Shotgun Surgery with a source-level example.
6. Why can merging two currently identical validators be wrong? What evidence establishes shared knowledge?
7. Predict the behavior of a mutable default on repeated calls. Why is changing it sometimes a defect correction?
8. What does a strict xfail protect and what should happen if it unexpectedly passes?
9. What is cyclomatic complexity, and why is it not Big-O complexity? What does the Appendix B proxy omit?
10. For A touched in 10 commits and B in 8 with 3 shared commits, compute the co-change ratio. What other evidence is necessary?
11. If a proposed change costs 10 hours and saves an estimated 2 extra hours per relevant change, what is the effort break-even? What assumptions could invalidate it?
12. Why can a new high-risk file rank zero in a hotspot table? Why should a binary numstat record not become a numeric churn count?
13. Explain why a dependency can be outdated yet not urgent, and why `pip check` cannot establish security.
14. Show how you would preserve an old CLI error contract while extracting shared validation.
15. Why might a new helper increase line count while reducing debt? What outcome would you measure?
16. Compare a rewrite with incremental replacement for an evolving Python package. Name costs of running both.
17. Explain three types of ML debt and the role of a protected evaluation set.
18. Describe how a static dependency graph can miss a runtime dependency.
19. What is a quality ratchet? How could a team accidentally game it?
20. Given a green suite after an AI-generated refactor, what independent steps are still necessary?

**Mastery rubric (proposed local teaching rubric, not the official stage gate):** assess five dimensions, each 0–2: conceptual distinction; investigation/evidence; prioritization; safe implementation/verification; independent explanation and communication. A score of 2 means the learner demonstrates the skill independently with inspectable evidence; 1 means partial/assisted; 0 means absent or incorrect. Aim for at least 9/10 and no zero. The following are non-compensable requirements: no concealed requirement violation, no tampering with baseline tests/fixtures, no fabricated results or sources, no unsafe unauthorized execution, and successful independent demonstration of a selected normal and failing case with restoration. If any fails, remediate and repeat regardless of score. A file being read or generated is not learner mastery.

For spaced review, revisit one deferred decision after a day, then investigate a new independent flow later. Explain why the selected debt item was worth fixing, why the alternative was not, and which evidence would change your mind. Bring your findings to File 05 on professional code review when instructed; don't advance without checking prerequisites. The preceding SC02 lessons provide the test and refactoring mechanics; this lesson provides the decision rationale. The next scheduled topic is `../SC03-Code-Review-and-Open-Source-Collaboration/05-writing-and-receiving-code-review.md`.

## Appendix A — Complete disposable repository fixture

Create these files with their indicated relative paths. The purchase-report code and original tests reproduce the File 03 final structural design; the additional preview and status examples are synthetic extensions for this exercise. Do not overwrite the actual previous curriculum files. All files are UTF-8 text; use normal line endings and keep CSV fixtures unchanged. These are learning examples, not a production purchase service.

### `.gitignore`

```gitignore
__pycache__/
.pytest_cache/
.coverage
htmlcov/
.venv/
.mypy_cache/
.ruff_cache/
```

### `legacy.py`

```python
# file: legacy.py
import csv
import json
import os
import sys
from datetime import datetime, timezone
from pathlib import Path

from purchase_core.totals import total as _calculate_total


def total(values):
    return _calculate_total(values)


_GOLD_RETAINED_PERCENT = 85


def discount(amount, tier):
    if tier == "gold":
        return amount * _GOLD_RETAINED_PERCENT // 100
    return amount


def utc_stamp():
    return datetime.now(timezone.utc).isoformat()


def _parse_row(row):
    if None in row or row["amount"] is None or row["tier"] is None:
        raise ValueError("invalid row")
    amount = int(row["amount"])
    return {"tier": row["tier"], "net": discount(amount, row["tier"])}


def _read_rows(path):
    rows = []
    with Path(path).open(encoding="utf-8", newline="") as handle:
        reader = csv.DictReader(handle)
        if reader.fieldnames != ["amount", "tier"]:
            raise ValueError("invalid header")
        for row in reader:
            rows.append(_parse_row(row))
    return rows


def _assemble_report(rows, label, generated_at):
    return {
        "label": label,
        "generated_at": generated_at,
        "count": len(rows),
        "total": total([row["net"] for row in rows]),
        "rows": rows,
    }


def report(path):
    rows = _read_rows(path)
    label = os.getenv("REPORT_LABEL", "legacy")
    generated_at = utc_stamp()
    return _assemble_report(rows, label, generated_at)


def main(argv=None):
    args = sys.argv[1:] if argv is None else argv
    if len(args) != 1:
        print("usage: legacy.py CSV_PATH", file=sys.stderr)
        return 2
    try:
        result = report(args[0])
    except (OSError, ValueError) as exc:
        print(f"report error: {exc}", file=sys.stderr)
        return 2
    print(json.dumps(result, ensure_ascii=False))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### `preview.py`

```python
"""Synthetic preview consumer of the same purchase-row policy."""

import legacy


def preview_row(row):
    if None in row or row["amount"] is None or row["tier"] is None:
        raise ValueError("invalid row")
    amount = int(row["amount"])
    return {"tier": row["tier"], "net": legacy.discount(amount, row["tier"])}
```

### `status_labels.py`

```python
"""Stable illustrative codes for a fictional upstream reporting protocol."""

_STATUS_LABELS = {
    1: "received",
    2: "queued",
    3: "validated",
    4: "ready",
    5: "processing",
    6: "summarized",
    7: "formatted",
    8: "delivered",
    9: "acknowledged",
    10: "archived",
    11: "rejected",
    12: "cancelled",
    13: "expired",
    14: "retry-pending",
    15: "retrying",
    16: "paused",
    17: "resumed",
    18: "awaiting-review",
    19: "reviewed",
    20: "closed",
}


def status_label(code):
    return _STATUS_LABELS.get(code, "unknown")
```

### `purchase_core/__init__.py`

```python
"""Internal calculations for the purchase report teaching lab."""
```

### `purchase_core/totals.py`

```python
def total(values):
    running_total = 0
    for value in values:
        running_total = running_total + value
    return running_total
```

### `pytest.ini`

```ini
[pytest]
testpaths = tests
addopts = --strict-markers
markers =
    characterization: reviewed observed behavior at the baseline revision
    requirement: approved intended behavior independent of the baseline
```

### `tests/fixtures/orders.csv`

```csv
amount,tier
1000,gold
200,standard
0,gold
99,unknown
```

### `tests/fixtures/report.json`

```json
{
  "label": "lab",
  "generated_at": "2026-01-01T00:00:00+00:00",
  "count": 4,
  "total": 1149,
  "rows": [
    {"tier": "gold", "net": 850},
    {"tier": "standard", "net": 200},
    {"tier": "gold", "net": 0},
    {"tier": "unknown", "net": 99}
  ]
}
```

### `tests/test_characterization.py`

```python
# file: tests/test_characterization.py
import json
import subprocess
import sys
from datetime import datetime, timedelta
from pathlib import Path

import pytest

import legacy

pytestmark = pytest.mark.characterization
FIXTURES = Path(__file__).parent / "fixtures"
SCRIPT = Path(__file__).resolve().parents[1] / "legacy.py"
FIXED_STAMP = "2026-01-01T00:00:00+00:00"


@pytest.mark.parametrize(
    ("values", "expected"),
    [([], 0), ([2, 3], 5), ([0], 0), ([-2, 3], 1), ([4, 4], 8)],
    ids=["empty", "normal", "zero", "signed", "duplicate"],
)
def test_total_current_behavior(values, expected):
    before = values.copy()
    actual = legacy.total(values)
    assert type(actual) is int
    assert actual == expected
    assert values == before


def test_total_invalid_type():
    with pytest.raises(TypeError):
        legacy.total([2, "3"])


@pytest.mark.parametrize(
    ("amount", "tier", "expected"),
    [(1000, "gold", 850), (101, "gold", 85), (0, "gold", 0),
     (100, "standard", 100), (99, "unknown", 99), (100, "GOLD", 100)],
    ids=["gold", "floor", "zero", "standard", "unknown", "case-sensitive"],
)
def test_discount_current_behavior(amount, tier, expected):
    actual = legacy.discount(amount, tier)
    assert type(actual) is int
    assert actual == expected


def test_known_defect_observation_NEG_01():
    # Temporary observation only: REQ-NEG-01 requires rejection instead.
    # Remove/replace this assertion in the explicitly approved bug-fix change.
    assert legacy.discount(-100, "gold") == -85


def read_golden():
    return json.loads((FIXTURES / "report.json").read_text(encoding="utf-8"))


def assert_report_types(payload):
    assert type(payload["count"]) is int
    assert type(payload["total"]) is int
    assert type(payload["label"]) is str
    assert type(payload["generated_at"]) is str
    assert type(payload["rows"]) is list
    for row in payload["rows"]:
        assert type(row["net"]) is int
        assert type(row["tier"]) is str


def test_report_golden(tmp_path, monkeypatch):
    raw = (FIXTURES / "orders.csv").read_bytes()
    source = tmp_path / "orders.csv"
    source.write_bytes(raw)
    monkeypatch.setenv("REPORT_LABEL", "lab")
    monkeypatch.setattr(legacy, "utc_stamp", lambda: FIXED_STAMP)
    actual = legacy.report(source)
    assert_report_types(actual)
    assert actual == read_golden()
    assert source.read_bytes() == raw


def test_empty_report_and_default_label(tmp_path, monkeypatch):
    source = tmp_path / "empty.csv"
    source.write_text("amount,tier\n", encoding="utf-8")
    monkeypatch.delenv("REPORT_LABEL", raising=False)
    monkeypatch.setattr(legacy, "utc_stamp", lambda: FIXED_STAMP)
    assert legacy.report(source) == {
        "label": "legacy", "generated_at": FIXED_STAMP,
        "count": 0, "total": 0, "rows": [],
    }


@pytest.mark.parametrize(
    "contents",
    ["price,tier\n100,gold\n", "amount,tier\noops,gold\n",
     "amount,tier\n100\n", "amount,tier\n100,gold,extra\n"],
    ids=["bad-header", "bad-number", "missing-cell", "extra-cell"],
)
def test_report_rejects_malformed_csv(tmp_path, contents):
    source = tmp_path / "bad.csv"
    source.write_text(contents, encoding="utf-8")
    with pytest.raises(ValueError):
        legacy.report(source)


def run_cli(args, cwd):
    return subprocess.run(
        [sys.executable, str(SCRIPT), *map(str, args)],
        cwd=cwd, capture_output=True, text=True, encoding="utf-8",
        timeout=5, check=False,
    )


def test_cli_report(tmp_path, monkeypatch):
    source = tmp_path / "orders.csv"
    raw = (FIXTURES / "orders.csv").read_bytes()
    source.write_bytes(raw)
    monkeypatch.setenv("REPORT_LABEL", "lab")
    result = run_cli([source], tmp_path)
    assert result.returncode == 0
    assert result.stderr == ""
    payload = json.loads(result.stdout)
    assert_report_types(payload)
    stamp = datetime.fromisoformat(payload["generated_at"])
    assert stamp.utcoffset() == timedelta(0)
    # Only mask this validated volatile field; leave all other fields intact.
    normalized = {**payload, "generated_at": FIXED_STAMP}
    assert normalized == read_golden()
    assert source.read_bytes() == raw


@pytest.mark.parametrize("kind", ["usage", "missing-file", "invalid-number"])
def test_cli_failure(tmp_path, kind):
    source = tmp_path / "input.csv"
    if kind == "usage":
        args, prefix = [], "usage:"
    elif kind == "missing-file":
        args, prefix = [source], "report error:"
    else:
        source.write_text("amount,tier\nnope,gold\n", encoding="utf-8")
        args, prefix = [source], "report error:"
    result = run_cli(args, tmp_path)
    assert result.returncode == 2
    assert result.stdout == ""
    assert result.stderr.startswith(prefix)
    if kind == "invalid-number":
        assert source.read_text(encoding="utf-8") == "amount,tier\nnope,gold\n"
```

### `tests/test_requirements.py`

```python
# file: tests/test_requirements.py
import pytest

import legacy

pytestmark = pytest.mark.requirement


@pytest.mark.xfail(
    strict=True,
    raises=AssertionError,
    reason="REQ-NEG-01: legacy purchase discount accepts a negative amount",
)
def test_purchase_rejects_negative_amount():
    rejected = False
    try:
        legacy.discount(-100, "gold")
    except ValueError:
        rejected = True
    assert rejected, "purchase amount must be rejected"
```

### `tests/test_debt_paths.py`

```python
"""Independent fixed expectations for the added preview and status paths."""

import pytest

from preview import preview_row
from status_labels import status_label


@pytest.mark.parametrize(
    ("amount", "tier", "net"),
    [("1000", "gold", 850), ("101", "gold", 85), ("0", "gold", 0),
     ("-100", "gold", -85), ("99", "unknown", 99)],
)
def test_preview_existing_behavior(amount, tier, net):
    row = {"amount": amount, "tier": tier}
    before = row.copy()
    result = preview_row(row)
    assert result == {"tier": tier, "net": net}
    assert type(result["net"]) is int
    assert row == before


@pytest.mark.parametrize(
    ("row", "error", "message"),
    [({"amount": "100", "tier": "gold", None: ["extra"]}, ValueError, "invalid row"),
     ({"amount": None, "tier": "gold"}, ValueError, "invalid row"),
     ({"amount": "100", "tier": None}, ValueError, "invalid row"),
     ({"amount": "", "tier": "gold"}, ValueError, "invalid literal for int()"),
     ({"amount": "100"}, KeyError, "tier")],
    ids=["extra-cell", "missing-amount-cell", "missing-tier-cell", "bad-int", "missing-key"],
)
def test_preview_failure(row, error, message):
    with pytest.raises(error) as caught:
        preview_row(row)
    assert type(caught.value) is error
    assert message in str(caught.value)


def test_stable_status_contract():
    assert status_label(1) == "received"
    assert status_label(20) == "closed"
    assert status_label(999) == "unknown"
```

## Appendix B — Read-only hotspot scanner (temporary `debt_scan.py`)

This is a deliberately limited teaching tool, not a production code-quality platform. Read the functions and predict the counts. `git` is invoked without a shell with a fixed path set, using checked return codes and bounded calls. Use only the trusted local fixture. The script never executes the Python source it analyzes. It analyzes committed blobs from the checked-out commit; if you have uncommitted changes, they are deliberately excluded, so record and check status first. Keep the `debt-start` and `debt-baseline` tags unchanged. The JSON option exposes the same rows and co-change pairs for local plotting; no external upload is required.

```python
# file: debt_scan.py
"""Rank selected files using a small, explicitly defined branch-site proxy."""
import argparse
import ast
import io
import json
import os
import subprocess
import tokenize
from collections import Counter
from itertools import combinations


PATHS = ("legacy.py", "preview.py", "status_labels.py", "purchase_core")
HISTORY = "debt-start..debt-baseline"
LIMIT = 200
DECISIONS = (ast.If, ast.For, ast.AsyncFor, ast.While, ast.ExceptHandler)
SCOPES = (ast.FunctionDef, ast.AsyncFunctionDef, ast.ClassDef, ast.Lambda)
FUNCTIONS = (ast.FunctionDef, ast.AsyncFunctionDef)


def git(*args):
    return subprocess.run(
        ["git", *args], check=True, capture_output=True, timeout=10,
    ).stdout


def body_proxy(node):
    # Count only selected nodes in this function, not in nested scopes.
    def visit(part):
        if isinstance(part, SCOPES):
            return 0
        return int(isinstance(part, DECISIONS)) + sum(
            visit(child) for child in ast.iter_child_nodes(part)
        )

    return 1 + sum(visit(statement) for statement in node.body)


def source_metrics(data, path):
    encoding, _ = tokenize.detect_encoding(io.BytesIO(data).readline)
    text = data.decode(encoding)
    tree = ast.parse(text, filename=path)
    return {
        "lines": len(text.splitlines()),
        "max_proxy": max(
            (body_proxy(node) for node in ast.walk(tree) if isinstance(node, FUNCTIONS)),
            default=0,
        ),
    }


def numstat_records(raw):
    # --no-renames means one path per record; filenames may contain tabs.
    for record in raw.split(b"\0"):
        if not record:
            continue
        added, removed, name = record.split(b"\t", 2)
        if not name:
            raise ValueError("missing numstat path")
        path = os.fsdecode(name)
        if (added, removed) == (b"-", b"-"):
            yield path, None, None
        else:
            if not added.isdigit() or not removed.isdigit():
                raise ValueError("invalid numeric numstat record")
            yield path, int(added), int(removed)


def committed_paths(revision):
    raw = git("ls-tree", "-r", "-z", revision, "--", *PATHS)
    for record in raw.split(b"\0"):
        if not record:
            continue
        metadata, name = record.split(b"\t", 1)
        mode, kind, _oid = metadata.split()
        if mode not in (b"100644", b"100755") or kind != b"blob":
            continue
        path = os.fsdecode(name)
        if path.endswith(".py"):
            yield path


def scan():
    if git("rev-parse", "--show-prefix").strip():
        raise ValueError("run scanner at repository root")
    if git("rev-parse", "--is-shallow-repository").strip() != b"false":
        raise ValueError("complete local lab history is required")
    revision = git("rev-parse", "HEAD").decode("ascii").strip()
    start = git("rev-parse", "debt-start^{commit}").decode("ascii").strip()
    end = git("rev-parse", "debt-baseline^{commit}").decode("ascii").strip()
    git("merge-base", "--is-ancestor", start, end)
    git("merge-base", "--is-ancestor", end, revision)
    commits = git("rev-list", "--no-merges", f"--max-count={LIMIT + 1}",
                  f"{start}..{end}").decode("ascii").splitlines()
    if len(commits) > LIMIT:
        raise ValueError("history exceeds lab limit; select a smaller fixed range")
    paths = set(committed_paths(revision))
    touches, additions, removals, pairs = Counter(), Counter(), Counter(), Counter()
    for commit in commits:
        changed = set()
        raw = git("diff-tree", "--no-commit-id", "-r", "--no-renames",
                  "--numstat", "-z", commit, "--", *PATHS)
        for path, added, removed in numstat_records(raw):
            if path not in paths:
                continue
            if added is None:
                # Binary source is not a valid text line-count record for this lab.
                raise ValueError(f"binary history for selected Python file: {path!r}")
            changed.add(path)
            additions[path] += added
            removals[path] += removed
        touches.update(changed)
        pairs.update(combinations(sorted(changed), 2))

    rows = []
    for path in sorted(paths):
        data = git("show", f"{revision}:{path}")
        metrics = source_metrics(data, path)
        rows.append({"file": path, **metrics, "touches": touches[path],
                     "added": additions[path], "removed": removals[path],
                     "score": metrics["max_proxy"] * touches[path]})
    rows.sort(key=lambda row: (-row["score"], row["file"]))
    cochange = []
    for (left, right), count in sorted(pairs.items(), key=lambda item: (-item[1], item[0])):
        union = touches[left] + touches[right] - count
        cochange.append({"left": left, "right": right, "shared": count,
                         "union": union, "jaccard": count / union})
    return {"revision": revision, "history": HISTORY, "history_start": start,
            "history_end": end, "non_merge_commits": len(commits),
            "rows": rows, "cochange": cochange}


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--json", action="store_true", help="emit JSON rather than a table")
    args = parser.parse_args()
    result = scan()
    if args.json:
        print(json.dumps(result, indent=2))
    else:
        print("Source revision:", result["revision"])
        print("History range:", result["history"], "non-merge commits:", result["non_merge_commits"])
        print("file | lines | max_proxy | touches | added | removed | score")
        for row in result["rows"]:
            print(" | ".join(str(row[key]) for key in
                             ("file", "lines", "max_proxy", "touches", "added", "removed", "score")))
        print("Co-change (shared / union):")
        for pair in result["cochange"]:
            print(f"{pair['left']} & {pair['right']}: "
                  f"{pair['shared']}/{pair['union']} = {pair['jaccard']:.3f}")


if __name__ == "__main__":
    main()
```

### B.1 Walk through the analyzer before trusting it

- `git()` passes arguments separately, captures bytes, checks nonzero exit codes and sets a timeout. Errors propagate; a failed command is not an empty history. The lab assumes trusted Git configuration, repository and executable. It is not designed for adversarial paths or massive objects; use approved production tooling for that setting.
- `committed_paths` filters regular tracked Python blobs. This deliberately excludes symlinks, submodules and non-Python data; a new file only appears after commit. The `revision` hash pins every blob read; path handling uses NUL delimiters, splits only the metadata separator and uses `os.fsdecode` for filesystem encoding. `--no-renames` simplifies parsing but loses continuity across renames. Binary history is explicitly rejected for this text-only lab. A production scanner would handle rename mapping, deleted paths, encoding errors, path filters, memory limits, parallelism and partial histories carefully.
- `source_metrics` reads the source encoding, parses the AST and walks function nodes. `body_proxy` visits a function's statements but stops at a nested scope; the nested function is considered separately by the outer `ast.walk`. The recursion is acceptable for this small trusted fixture, not arbitrary deeply nested inputs. Physical lines include comments and blank lines, and `max_proxy=0` means no functions, not that a module is automatically safe.
- `scan` pins the two tag commit hashes, checks ancestry, limits the non-merge commits and reads each selected commit diff. `touches.update(changed)` counts a path at most once per commit. Additions/removals count textual churn for selected current paths; comment-only changes are included. Pair generation costs approximately O(k²) for k touched files in one commit, so cap the scope for a large monorepo. The scanner is roughly linear in the source AST sizes plus Git history traversal/diff cost and pair generation; subprocess launches dominate this tiny exercise. Captured output consumes memory proportional to the current blob/diff, and aggregate counts scale with paths/pairs. The timeout and commit limit are not a hard memory limit.
- `rows.sort` ranks by score descending, then filename for reproducibility. A zero score can indicate no selected history, not low risk. `cochange` uses the same commit population, and because a pair is present only after a common touch the union is positive. Test its arithmetic independently.

A normal baseline run should show the three simulated historical commits and a single co-change pair between the two duplicated-policy paths. A run after the refactor should use the same history hashes but a different source revision. A run from the wrong directory or before creating the required tags should fail visibly. The actual test output is your evidence; do not copy the expected examples into an investigation log as observed facts.

End of lesson.
