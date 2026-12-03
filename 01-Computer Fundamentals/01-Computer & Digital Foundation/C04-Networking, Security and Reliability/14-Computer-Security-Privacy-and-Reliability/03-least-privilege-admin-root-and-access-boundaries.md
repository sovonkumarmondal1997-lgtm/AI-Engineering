# 03 — Least Privilege, Admin, Root and Access Boundaries

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**Lesson:** 03 of 12 — Theoretical foundation with safe lesson-level practice

## 1. Introduction and learning objectives

In Lesson 01, you learned why systems need confidentiality, integrity and availability (CIA), and how a threat model helps identify risks. In Lesson 02, you learned that authentication establishes confidence in an identity, while authorization determines what that identity is permitted to do. This lesson answers a related engineering question: **how much authority should a user, process or service actually receive?**

Imagine that you are developing an AI application. Your program needs to read a sample dataset and save a report. It does not need to change the operating system, edit another person's files, install system software or administer a remote database. Giving it those unnecessary permissions would increase the damage that an error or compromise could cause, without helping it perform its intended task.

That is the problem the principle of least privilege addresses. It is relevant to everyday computer use, software development, data pipelines, deployment systems and AI agents.

### 1.1 Prerequisite knowledge

You should understand the following concepts from earlier modules and lessons:

| Earlier study | Knowledge to recall |
|---|---|
| Module 08 — Operating systems and processes | A process is an executing program; an OS manages resources and mediates access. |
| Module 10 — Filesystems | Files and directories have names, ownership and permission-related metadata. |
| Module 12 — Software runtimes | Programs execute in a runtime environment with an associated process identity. |
| Lesson 01 | Asset, threat, vulnerability, control, residual risk and trust boundary. |
| Lesson 02 | Identity, account, authentication, authorization, roles and sessions. |

**Readiness diagnostic:** Explain the difference between a program stored on disk and a running process. Explain why a logged-in reader should not necessarily be allowed to edit a document. Describe one possible consequence of a program overwriting a file. If you cannot explain these without notes, revisit the relevant prerequisite before continuing.

No programming, cloud account, administrator access or Linux command execution is required for this lesson. Use paper or an existing private plain-text editor. Estimated study time: 90–150 minutes, adjusted to understanding and practice; this is a suggested study allocation, not an assessment deadline.

### 1.2 Learning objectives

By the end, you should independently be able to:

1. Distinguish a permission, privilege, role, security principal and access boundary.
2. Explain the principle of least privilege and deny-by-default authorization.
3. Explain why ordinary user accounts and administrative accounts have different responsibilities.
4. Distinguish Linux/Unix root, Windows administrator privileges, macOS administrative access and kernel execution mode.
5. Trace a simplified OS permission check from a process to a protected resource.
6. Explain ownership, group permissions, inheritance and effective access at an introductory level.
7. Design a minimum-permission matrix for human and service identities, including explicit deny cases.
8. Explain why raising OS privileges cannot legitimately replace a missing application authorization decision.
9. Explain time-limited elevation, separation of duties, privilege creep, blast radius and residual risk.
10. Classify paper simulations and read-only observations accurately, without claiming that a real security control was tested when it was not.

## 2. Permissions, privileges and access boundaries

### 2.1 What is a permission?

A permission is an authorization rule or granted right concerning an operation on a resource. For example, permission to read a report allows the corresponding read operation under the applicable policy. It does not automatically allow the report to be modified, deleted or shared.

An **operation** is an action such as reading, writing, executing, listing, deleting, deploying or changing a configuration. A **resource** is the object or service affected by that action: a file, directory, database record, device, process, model artifact or application endpoint.

A **security principal** is an entity to which an access policy can assign rights, such as a user account, a service identity or a group in an applicable system. The acting **subject** is the active entity requesting access, commonly a process or authenticated caller. Terminology varies by system; here we use principal for the identity recognized by the policy and subject for the acting entity.

A **privilege** is an authorized capability or authority. In general security discussions the word can include resource permissions; in operating-system documentation it can also refer more specifically to powerful system rights. Do not assume every product uses these terms identically.

| Term | Simple example |
|---|---|
| Identity | The recognized identity of a fictional report reader. |
| Account | A system record associated with that identity. |
| Role | `Reader`, representing a set of intended responsibilities. |
| Permission | Read `report.txt`. |
| Privilege | Authority to change a system-wide configuration, if granted. |
| Access boundary | A condition separating allowed operations from disallowed ones. |
| Policy | A set of rules that decides which requests are permitted. |

### 2.2 An access request has more than one dimension

A useful authorization question is:

> May this subject perform this action on this specific resource under these conditions?

```text
Subject       Action       Resource         Conditions
Reader   -->  Read    -->  Report A    -->  Approved workspace
                    |
                    v
              Policy evaluation
                 /       \
              Allow      Deny
```

An allow decision is not an instruction to perform the action immediately; it means that a particular authorization check permits it. Other applicable checks or operational conditions may still prevent successful completion.

For example, a user may have permission to read a file, but an unavailable storage device can prevent the read. Conversely, a device being available does not imply the user has permission to read it. Availability and authorization are related but different.

### 2.3 Access boundaries are not judgments about intent

An employee may be trustworthy and still make a mistake. A legitimate user's browser, notebook or script may also execute compromised code. A boundary limits what can happen through that identity, even when the identity is valid.

Think of a library: a visitor can read permitted books, a librarian can maintain records, and a facilities technician can repair a door. Trusting all three does not mean granting all three the same keys. The authority follows the responsibility, not the person's perceived importance.

## 3. The principle of least privilege

### 3.1 Definition and purpose

The principle of least privilege means providing an identity or process only the rights and resources needed to carry out its legitimate assigned responsibilities. It applies to ordinary users, privileged users, applications, background processes, automated jobs and service accounts.

It is not the same as refusing every operation. A worker unable to perform its legitimate task is underprivileged; a worker that can perform unrelated sensitive tasks is overprivileged. The objective is appropriate, sufficient and bounded access.

Suppose a report generator must read a dataset and create output files:

| Operation | Required for the task? | Least-privilege decision |
|---|---|---|
| Read the assigned dataset | Yes | Allow |
| Write to its assigned output directory | Yes | Allow |
| Modify the source dataset | No | Deny |
| Read unrelated private documents | No | Deny |
| Modify system-wide configuration | No | Deny |
| Administer a remote model service | No | Deny |

The table is a proposed policy for a fictional system, not an observation of any actual operating system.

### 3.2 The minimum depends on the job

The same resource may need different protection depending on the identity and task. A training process might read a dataset, an authorized data curator might correct its labels, and a reviewer might inspect a report without reading the underlying data. Each has a different minimum.

Scope the rights along these dimensions:

- **Who:** Which user or process identity needs access?
- **What:** Which specific resources are necessary?
- **Which action:** Read, create, modify, delete, approve, deploy or administer?
- **Where:** Which environment or workspace is permitted?
- **When:** How long is the authorization needed?
- **Under what conditions:** What approval, policy or other restriction applies?

The design is not finished merely because permissions were reduced. Check that the legitimate task still succeeds, then verify that prohibited actions are denied using an authorized test plan. Revisit permissions when responsibilities change.

### 3.3 Why least privilege reduces risk

If a program fails while it has permission to alter 100 unrelated resources, the possible consequences may be wider than if it can alter only its assigned output. This potential scope of harm is often called the **blast radius**.

```text
Broad authority                         Bounded authority
+---------------------------+           +---------------------------+
| System configuration      |           | System configuration      |
| Other users' files        |           | Other users' files        |
| Source dataset            |           | Source dataset (read)     |
| Assigned output           |           | Assigned output (write)   |
+---------------------------+           +---------------------------+
  Many permitted targets                 Only task-related rights
```

The second box does not imply the other resources disappear; they remain outside the granted write authority. Actual damage depends on the system, the event, remaining permissions and other controls. Least privilege reduces exposure but does not guarantee that a permitted resource cannot be harmed or that privilege escalation is impossible.

### 3.4 Worked numerical illustration — counting write targets

Suppose a fictional automated worker has permission to write to 20 separate resource groups, but requires only 3 of them. All groups count equally in this deliberately simplified exercise.

```text
Unnecessary writable groups = 20 - 3 = 17
Fraction removed             = 17 / 20 = 0.85
Percentage removed           = 0.85 × 100 = 85%
Remaining writable groups    = 3
```

This is an 85% reduction in the count of writable groups in the example, **not** an 85% reduction in security risk or expected financial loss. The groups can have different sensitivity, and the remaining three might be critical. Security decisions also consider the CIA impact, likelihood, dependencies and residual risk discussed in Lesson 01.

### 3.5 Deny by default

Deny by default means an operation receives no authorization unless the policy supplies an applicable permit. Unrecognized roles, new operations without rules, or missing required policy context should not become unrestricted access.

For a simple fictional application:

```text
Known user and required policy context?
  No  --> Deny
  Yes --> Is this operation permitted on this resource?
           No  --> Deny
           Yes --> Allow at this policy layer
```

Real policy systems may have more complex rules and multiple decisions. Explicit deny rules, rule ordering, inheritance and conflict resolution differ across platforms. The diagram expresses an application design principle rather than universal OS permission evaluation logic.

A blocked legitimate task should be investigated. The correct response may be a narrowly scoped, approved permission adjustment; it is not to turn all requests into allow decisions.

## 4. Standard user accounts, administrator accounts and root

### 4.1 Standard user accounts

A standard user ordinarily performs daily activities within the rights assigned by the OS and application policies. These may include editing personal documents, using approved applications, creating files in an authorized workspace and running ordinary programs. Standard users can still have powerful permissions over their own resources or remote services, and some software can be installed in user-specific locations without administration.

A standard account is not automatically harmless. A compromised process with write access to its user's files may damage them. A standard user may have cloud or database permissions unrelated to the local OS. This is why least privilege must be applied at each relevant layer.

### 4.2 Administrative accounts and elevation

An administrative identity has, or can obtain under the applicable policy, rights used to manage parts of the system. Administration may include configuring system services, installing certain system-wide software, managing users, applying authorized updates or altering protected settings.

**Elevation** is the authorized transition to an execution context with additional privileges, often for a particular administrative operation. It is not the same as logging in, authenticating with MFA, or switching to kernel mode. Elevation is subject to platform mechanisms, policies, identity and approval.

A good operating habit is to use ordinary privileges for routine work and obtain approved elevated authority only when a genuine administrative task requires it. This lesson does not authorize you to request or use elevated privileges.

### 4.3 Root in Unix-like systems

In traditional Unix-style systems, the superuser is associated with user ID (UID) 0, commonly called root. On Linux, privileged operations are also governed by capabilities and additional security mechanisms. Root can commonly perform many actions ordinary users cannot, but modern isolation, capability restrictions and mandatory security policies can constrain even privileged processes.

Linux distributions often provide an authorization mechanism called `sudo`, which can permit an approved command to run as another user, commonly root, according to local policy. Knowing a command's name does not grant permission to use it. The target identity, permitted action and authentication requirements depend on the configured policy. Do not invoke it for this lesson.

Do not confuse:

| Term | Meaning |
|---|---|
| `root` user | A privileged Unix-like identity, typically UID 0. |
| Root directory `/` | The top of a Unix-like filesystem hierarchy. |
| Root of a project | The top-level directory of a particular project. |
| Kernel mode | A CPU execution privilege mode used by the OS kernel, not an account name. |

A normal application running as root usually still executes its ordinary instructions in user mode. It requests kernel operations through system calls, as other processes do. The kernel evaluates the relevant privileges and security policy. User-mode versus kernel-mode execution, and ordinary-user versus root identity, are distinct concepts.

### 4.4 Platform comparison

| Aspect | Windows | Linux | macOS |
|---|---|---|---|
| Ordinary identity | Standard user | Non-root user with assigned rights | Standard user |
| Administrative authority | Administrator rights under Windows security policy | Root and other authorized privileged contexts | Admin account and authorized privileged operations |
| Elevation concept | User Account Control (UAC), subject to configuration | Authorized mechanisms such as `sudo` | Authorization mechanisms, including approved administrative requests |
| File access model | Access tokens and security descriptors, including ACLs where supported | Process credentials, ownership, mode bits, ACLs and other policy | Unix-style permissions, ACLs and additional macOS protections |
| Important qualification | Admin group membership does not mean every running process has a full admin token | UID 0 does not imply every possible restriction is bypassed | System Integrity Protection restricts certain actions even for privileged processes |

An access token here means the Windows OS representation of a process's security context, not necessarily an API bearer token from Lesson 02. Similar terms can have different technical meanings.

Under typical Windows UAC configurations, a member of the local Administrators group may run everyday applications with a restricted token and be asked for consent or credentials for an administrative operation. Exact behavior depends on policy and Windows version. A standard user may be unable to elevate, or may require authorized administrator credentials. Do not assume an elevation prompt proves that the requested action is safe, approved or needed.

On macOS, an administrator account is not identical to the root identity. Additional protections such as System Integrity Protection can restrict modifications to protected system resources regardless of the initiating process's administrative privileges. Do not disable those protections.

On Linux, a non-root process may possess specific authorized capabilities, and restricted root contexts may lack capabilities normally available on a host. Detailed capability management and sandbox configuration belong to later study.

## 5. How operating systems enforce access boundaries

### 5.1 The process is the acting entity

Recall that a program is stored instructions and a process is an executing instance of a program. An editor, terminal, web browser or AI notebook operates through processes. The OS associates security information with those processes. A process normally begins with a security context determined by its creator, service configuration and platform rules; authorized mechanisms may produce a different context.

A process does not receive unlimited hardware access simply because it has been started. For protected operations, the OS mediates the request. It uses the process's relevant credentials or token, the target resource and applicable protection rules.

```text
User or service identity
           |
           v
Process with a security context
           |
           | Request: open file for writing
           v
Operating-system enforcement
  - Resolve the requested resource
  - Evaluate process credentials/token
  - Evaluate ownership, permissions and applicable policy
           |
       +---+---+
       |       |
   Permitted  Denied
       |       |
   May open   Error returned
```

This is a conceptual trace, not the exact syscall sequence of any single OS. A permission check may occur when opening a file, obtaining a handle, resolving a path or performing another protected operation. Existing handles can carry granted rights; permission changes do not necessarily revoke all previously established access immediately. Other conditions, such as storage availability or a read-only filesystem, may cause failure even after a permission check succeeds.

### 5.2 Ownership and group membership

Ownership is resource metadata associated with an owner under the filesystem's rules. An owner commonly has certain permissions or authority to manage access; ownership is not a guarantee of unrestricted access. An administrator or other authorized principal may have rights independent of ownership.

Groups help assign rights to multiple identities. For instance, a `Reviewers` group may be assigned access to a report directory. Group membership can change effective permissions and must be controlled. A business role and an OS group are not identical concepts, though an organization may map one to the other.

An access control list (ACL) associates entries with principals and access rights. ACL support, entry types, precedence, and inheritance behavior depend on the filesystem and OS. In basic Unix-style permission bits, separate owner, group and other categories exist; they are not simply a union of all permissions shown. Advanced rules, such as ACL masks, are deferred.

### 5.3 Read, write and execute — files and directories

| Permission idea | Regular file (typical Unix-style interpretation) | Directory (typical Unix-style interpretation) |
|---|---|---|
| Read | Read the contents | List entry names, subject to other required access |
| Write | Modify file contents | Create, remove or rename entries, normally requiring search permission as well |
| Execute / search | Permission to execute as applicable | Traverse/search the directory to access a named entry |

This comparison is a foundational Unix-style model, not Windows ACL syntax. For example, directory traversal permission may be needed on parent directories even when a target file is readable. Deletion of a file in Unix-like systems generally depends on permissions on its containing directory and other applicable rules, not just whether the file itself is writable. Sticky-bit restrictions and other policies can matter; detailed administration is reserved for later Linux study.

**Read-only example (illustrative, not command output):**

```text
Resource: sample.txt
Owner category: read + write
Group category: read
Other category: no permissions
```

Under the simplified mode-bit model, assuming necessary parent-directory access, no additional ACL or special restrictions, and an ordinary process that matches the group rather than the owner, reading is permitted and writing is not. This does not establish whether a real computer would permit deletion, whether a privileged process could read it, or whether application access is allowed.

### 5.4 Inheritance and effective access

Inheritance can mean two different things in this lesson:

- **Process inheritance:** a newly started process often receives a security context related to its parent or launch configuration. Some authorized launch mechanisms use a different context. An elevated program can therefore start other processes with elevated authority, subject to the platform's rules.
- **Resource permission inheritance:** in systems supporting inheritable access rules, a new child file or directory may receive rules derived from its parent. Unix-like default ACLs and creation masks, and Windows ACL inheritance, follow different mechanisms. It is not safe to assume that all children always receive the same permissions as their parents.

Effective access means the permission actually available for a request after the relevant identity information, resource permissions, other rules and context have been evaluated. A displayed rule in isolation is not always sufficient to predict it.

For example, a child directory might display a read permission for a fictional group, but additional access restrictions could prevent its use. Conversely, an identity may receive access through another applicable group or a separate authorized grant. Investigate the actual governing policy rather than changing permissions blindly.

### 5.5 File, process and service boundaries

A file is not the only protected object. A process may attempt to inspect or control another process; an application may request a device; a service may expose operations to other callers. Every layer needs appropriate mediation. OS-level restrictions help limit process behavior but do not define all business-level rules.

A service identity is the identity under which a background application or worker operates. A dedicated service identity should be scoped to the job it performs. Running all services under the same broadly privileged account can increase the potential impact of a compromise and obscure attribution. A dedicated account alone does not guarantee isolation if it still has unnecessary permissions.

## 6. Application-level and operating-system authorization

Imagine a local document-review application serving two fictional customers. The server process may need to read both customers' records in order to serve authorized requests. This OS-level permission does not mean that either customer is allowed to read the other's record.

```text
Customer A (authenticated caller)
            |
            v
Application authorization: Is record A assigned to this caller?
            |
     Allow if policy permits
            |
            v
Service process (its own OS identity)
            |
            v
OS authorization: May this process read the underlying resource?
            |
     Allow if policy permits
            |
            v
Read the authorized record
```

If Customer A requests Customer B's private record, the application must enforce the applicable authorization policy even if its process can physically read that record. Simply hiding an unauthorized button in the user interface does not prevent a request from reaching the backend. The trusted server-side enforcement path must check permissions for the requested action and resource, regardless of how the request was initiated.

### 6.1 Four possible outcomes

| Application authorization | OS permission for the required operation | Outcome in this simplified sequential design |
|---|---|---|
| Allow | Allow | The operation may proceed if other conditions are satisfied. |
| Allow | Deny | The operation fails at the OS layer. |
| Deny | Allow | The application must block it; the OS grant does not override business policy. |
| Deny | Deny | The application blocks it before attempting the OS operation in this design. |

Real systems may also include database permissions, network access rules and remote API authorization. This table intentionally isolates two layers.

### 6.2 Why running as administrator is not a solution to missing application permission

Suppose a reader receives an application-level access denial when requesting deletion of a published model. The reader's role does not allow deletion. Running the local client or even the service process with administrator privileges does not legitimately change the reader's application role. If the denial is correct, it must remain enforced. If the denial is unexpected, an authorized maintainer should investigate the policy and intended task.

Making the process more powerful can instead create a larger blast radius, while the application still denies the action. A separate OS permission failure may require a narrowly scoped correction by the responsible owner. Diagnose the boundary before changing anything.

### 6.3 Trust boundaries and policy boundaries

A trust boundary marks a transition between different trust or authority assumptions, as in Lesson 01. An access policy specifies permitted behavior across a resource boundary. Authentication supplies identity context, while authorization and enforcement decide and apply permitted operations. None of these guarantees that authorized code will behave safely or that a trusted identity will never be compromised.

## 7. Designing and maintaining bounded authority

### 7.1 Role separation and separation of duties

Role separation assigns different responsibilities and rights to different identities. Separation of duties further divides sensitive workflows so that one identity cannot independently perform all critical steps when the policy requires independent approval.

Consider a fictional software release process:

```text
Builder --> produces a candidate artifact
                       |
                       v
Reviewer --> checks and approves the candidate
                       |
                       v
Deployer --> releases the approved artifact
```

The builder does not automatically need deployment rights. The reviewer does not necessarily need write access to the candidate. The deployer should have only the necessary permissions to deploy approved artifacts. The separation is meaningful only if the policy enforces it; a diagram alone cannot prevent the same identity from bypassing approval. In later DevOps studies, you will implement these boundaries with real tooling.

A small team may face operational overhead from maintaining separate identities and permissions. The right approach balances risk, usability and availability while preserving required independent checks. It does not assume every company needs exactly the same role structure.

### 7.2 Time-limited elevation

Some administrative tasks genuinely require additional rights. A bounded approach grants them through a legitimate mechanism only for the needed scope and duration, then returns to ordinary authority. Time-limited approval can reduce standing exposure but does not make actions during the approved period harmless.

Fictional sequence:

```text
Identify legitimate task
    -> obtain owner approval
    -> grant narrowly scoped temporary authority
    -> perform and record the authorized task
    -> end/revoke temporary authority
    -> confirm the expected access state
```

A real system must enforce expiry and consider sessions, child processes, active handles and cached grants. Expiry of one grant does not universally revoke every previously obtained form of access. Details differ by platform; no live elevation exercise is required here.

**Illustrative calculation:** If a mock administrative grant begins at 10:10 and is intended to expire at 10:25, its planned lifetime is 15 minutes. A new request at 10:26 falls outside the allowed interval, assuming the policy uses the half-open interval from 10:10 inclusive to 10:25 exclusive. Expected result: deny this new request. That prediction is not proof that a particular real session was invalidated.

### 7.3 Privilege creep and permission review

Privilege creep occurs when rights accumulate over time, often as people or services change responsibilities while old grants remain. For example, a reviewer temporarily assigned deployment responsibility may retain deployment rights long after returning to review work.

Maintain a record of the purpose, owner, scope and expected expiry or review date of each sensitive grant. Compare existing rights with current responsibilities and have the responsible owner review exceptions. Remove obsolete rights through approved processes, test legitimate work and verify revoked rights with authorized evidence. Do not remove permissions from a real system as part of this lesson.

### 7.4 A denied operation is useful evidence — but limited

An actual, authorized negative test can establish that a particular operation under a particular identity and context was blocked at a particular time. To interpret it, distinguish the expected policy, the observed result and the reason supported by evidence. A generic failure might instead result from a missing file, broken network, unavailable service or unrelated constraint.

A single denied request does not demonstrate that all forbidden operations, users and paths are blocked. A paper prediction does not demonstrate enforcement at all. A sound test set includes positive cases (required actions succeed) and negative cases (forbidden actions fail), with known preconditions and the relevant decision layer recorded.

## 8. Worked example — a fictional AI notebook workspace

### 8.1 Problem and assets

A team wants a notebook to process a small synthetic dataset. The following are logical resources in a fictional workspace, not instructions to create or modify system permissions:

```text
AI-DEMO (fictional logical workspace)
  input/sample.csv          Original synthetic dataset
  output/report.txt         Generated report
  review/approval-record    Approval state
  release/model-v1          Candidate deployment action
  system/configuration      Protected system-wide settings
```

The last item is a conceptual reference to protected system settings, not a real path inside a learner's workspace. The release item represents an application-controlled operation, not a local executable.

Responsibilities:

- **Reader:** inspect the generated report.
- **Editor:** read the input, produce and update the generated report.
- **Administrator:** maintain approved system configuration; no business-level report or release rights are automatically assigned.
- **Notebook worker:** read input and write the assigned output under its own identity.
- **Release approver:** review the report and record approval.
- **Deployer:** perform the approved release operation only when the application confirms the required approval.

For simplicity, the table models intended authorization at the appropriate governing layer, not the actual capabilities of a privileged OS administrator. System administration rights may permit extensive low-level operations on a real host. Separating administrative identity from business roles does not by itself protect data against a malicious or compromised administrator; other controls and trust assumptions are required.

### 8.2 Access matrix

| Operation | Reader | Editor | Administrator | Notebook worker | Release approver | Deployer |
|---|---|---|---|---|---|---|
| Read input dataset | Deny | Allow | Deny* | Allow | Deny | Deny |
| Read output report | Allow | Allow | Deny* | Allow | Allow | Deny |
| Create/update output report | Deny | Allow | Deny* | Allow | Deny | Deny |
| Modify original dataset | Deny | Deny | Deny* | Deny | Deny | Deny |
| Record release approval | Deny | Deny | Deny* | Deny | Allow | Deny |
| Deploy approved artifact | Deny | Deny | Deny* | Deny | Deny | Conditional allow |
| Change approved system configuration | Deny | Deny | Conditional allow | Deny | Deny | Deny |

`*` means no business-level permission has been assigned to the administrator role in this example. It is not a claim that the real administrator lacks all low-level access. Conditional grants require the applicable approval and resource scope. Unlisted actions are denied by default in the modeled application.

The notebook worker must not be allowed to edit the source dataset simply because its runtime can write to output. It must not be given OS administrative authority to solve a missing output-directory grant.

### 8.3 Predict and explain six actions

| Case | Subject and action | Expected result | Reason |
|---|---|---|---|
| 1 | Reader reads report | Allow | Required assigned permission. |
| 2 | Reader modifies report | Deny | Reading does not grant writing. |
| 3 | Notebook worker reads sample dataset | Allow | Required input access. |
| 4 | Notebook worker modifies original dataset | Deny | Not required; protects input integrity. |
| 5 | Deployer deploys candidate before required approval | Deny | Conditional grant is not satisfied. |
| 6 | Administrator changes approved system setting within authorized scope | Conditional allow | Appropriate administrative responsibility, subject to actual OS policy and separate approval. |

All six are **expected results in a paper model**. No application, operating system or remote service has executed the requests. In particular, the last action is a hypothetical decision, not a practical instruction to change settings.

### 8.4 Explain the remaining risks

The worker can still corrupt its permitted output. A reviewer may approve a flawed report. An administrator's broad OS authority may be abused. An incorrectly implemented application might ignore the approval state. Least privilege narrows the reachable actions under the intended policy but does not remove all risk. Complementary controls include input validation, code review, protected backups, independent approvals and appropriate audit evidence. Later lessons will deepen these topics.

## 9. Guided practical activity — design a permission matrix

**Purpose:** practice authorization reasoning and recognize the distinction between intended access and evidence of actual access. This is a lesson-level activity, not the module's later guided lab or final project.

### 9.1 Safety and resources

Use paper or an existing private text editor. All identities, files and policy rules below are fictional. No account creation, permission edits, command execution, network test, credential entry, installation, real deployment or elevation is required. If using notes, save only synthetic values in your authorized private learning workspace. Never share screenshots of account settings or raw permission inventories.

### 9.2 Guided procedure

1. Define a reader, editor and administrator in a fictional report workspace. Write each responsibility in one sentence.
2. Choose three protected resource types: original input, generated report and system settings.
3. List operations: read input, read report, write report, modify input, change approved system settings and share report externally.
4. Mark each operation as allow, deny or conditional allow for each role. Use deny by default for unspecified requests. Assign administrative rights only to the administrative responsibility; distinguish application grants from host-level capabilities.
5. For each allow, explain why it is required. For each deny, identify the protected resource and the possible CIA impact if the grant were unnecessary.
6. Trace one allowed and one denied request through the subject → action → resource → policy → result model.
7. Consider an accidental bug in the editor. Describe what it could still damage under your policy, then suggest one complementary control without implementing it.
8. Review whether the policy supports the legitimate tasks. Record changes to the fictional matrix only, with a reason. Do not change your real computer.

### 9.3 Optional read-only observation — current account type only

If and only if you own the device or have explicit authorization to view the setting and local policy permits it, you may look at the existing account type of your own signed-in identity through an approved graphical settings interface. Do not view other users' records, export an inventory or inspect sensitive account information. If a screen requires authentication, elevation, a change, or access beyond your scope, stop and record `Restricted / not observed`.

| Platform | Indicative location, only if already accessible | What to record |
|---|---|---|
| Windows | Existing account-information view in Settings → Accounts, if it displays the type of your own account | Standard, administrator or unknown |
| macOS | System Settings → Users & Groups, only the current account's displayed type | Standard, administrator or unknown |
| Linux | Existing desktop account settings, if present and accessible without elevation | Standard, administrator or unknown |

These locations are illustrative and may differ by release, desktop environment or organizational policy. Linux desktop terminology is distribution-specific and may not map precisely to root authority. Do not run commands to compensate for unavailable UI. A role label is evidence only of the displayed account classification, not the effective privileges of every process, ability to elevate, or correctness of a real access policy.

If you cannot safely observe the setting, skip the observation and complete the paper activity. No learner needs access to all three platforms.

### 9.4 Evidence template

| ID | Scope | Expected result | Actual result / evidence | Status |
|---|---|---|---|---|
| P01 | Fictional reader reads report | Allow | Fill after reasoning; paper simulation | Pending |
| P02 | Fictional reader modifies report | Deny | Fill after reasoning; paper simulation | Pending |
| P03 | Fictional editor writes report | Allow | Fill after reasoning; paper simulation | Pending |
| P04 | Fictional editor alters system settings | Deny | Fill after reasoning; paper simulation | Pending |
| P05 | Fictional conditional administrative task | Depends on approval and scope | Fill after reasoning; paper simulation | Pending |
| O01 | Own account type, optional | Displayed role if safely available | Fill after observation, or restricted/unknown | Pending |

Record `simulated` for a paper decision, `observed` for a directly viewed label and `restricted/not observed` when you could not see it. Never write an observed pass for a hypothetical action. A successful paper simulation is evidence of conceptual understanding, not real enforcement.

## 10. Independent practice

Complete the exercises before reading the suggested reasoning. Use only synthetic data and paper policies.

### Exercise A — minimum task authority

A fictional data-cleaning worker must read `raw.csv` and write `clean.csv` to its own output location. It currently has rights to edit `raw.csv`, write `clean.csv`, change the host firewall, read unrelated notes and read `raw.csv`. Design the minimum grants. Explain which rights you would remove in the fictional design and why. Identify one residual risk.

### Exercise B — distinguish boundaries

An authenticated report reader requests deletion of the report. The application policy forbids deletion, but the backend process is technically capable of deleting files in its working directory. Predict the correct response and explain why launching the backend as root is not a legitimate remedy.

### Exercise C — release separation and time

Define separate builder, reviewer and deployer identities. A fictional temporary deployment grant is active from 14:00 inclusive until 14:20 exclusive, and deployment also requires review approval. Determine the expected decision for: (a) approved release at 14:10, (b) unapproved release at 14:10, (c) approved release at 14:20, (d) reviewer attempts deployment at 14:10 with no deployment role. State the planned grant duration and what the time calculation does not prove.

### Exercise D — investigate without changing the system

A fictional notebook cannot write an output file. List at least four plausible explanations, including both permission-related and non-permission-related causes. Design a safe investigation plan using supplied synthetic evidence. Explain why starting with elevation or a broad permission change is not an evidence-based diagnosis.

### Suggested reasoning — compare after attempting

**A:** Allow reading the assigned input and writing the assigned output; any additional operation, such as reading output for validation, should be justified separately by the task. Deny modifying input, unrelated notes access and firewall administration. Residual risk: the worker may still write incorrect output.

**B:** Deny at the application layer. The backend's OS ability is not the reader's business permission. More OS privilege does not change the correct business authorization decision and may increase harm.

**C:** (a) allow at the modeled deployment layer, assuming other requirements are met; (b) deny because approval is missing; (c) deny because the interval has ended; (d) deny because the reviewer has no deployment role. The planned duration is 20 minutes. The result is a paper prediction, not proof of enforcement, real token expiry or session termination.

**D:** Possible causes include missing directory write/search permission, a wrong destination path, a read-only filesystem, insufficient free space or application policy denial. First confirm the expected task and scope. Examine supplied sanitized error evidence, identify the likely boundary, compare with the intended policy, and record unknowns. Ask the authorized owner to investigate actual configuration if needed. Do not treat every failure as a permission failure.

## 11. Common misconceptions, trade-offs and industry applications

| Misconception | Correct understanding |
|---|---|
| A successful login allows all actions. | Authentication is distinct from resource authorization. |
| Standard users cannot harm a system. | They can affect resources and remote services they are authorized to use. |
| Administrator and root always mean unlimited access. | The exact authority depends on the platform, effective context and additional controls. |
| Root means kernel mode. | Account privilege and CPU execution mode are different concepts. |
| Least privilege means denying everything. | Legitimate tasks must have sufficient, appropriately scoped access. |
| A file's read permission proves it can be opened. | Path traversal, other policies and operational conditions may matter. |
| An ACL or account label alone proves effective access. | Actual access depends on applicable context and enforcement. |
| One denied request proves the whole system is secure. | It establishes at most the particular result under the tested conditions. |
| Running everything as administrator is easier and therefore preferable. | Convenience may come at the expense of broader potential damage and weaker separation. |
| A temporary grant makes every action safe. | It limits time; scope, approval, auditing and actual enforcement still matter. |
| An invisible UI button enforces authorization. | A trusted enforcement layer must still check the request. |

### 11.1 Engineering trade-offs

| Design choice | Benefit | Cost or limitation |
|---|---|---|
| Narrow resource and action grants | Reduce unnecessary authority | Requires accurate understanding of legitimate tasks and maintenance when they change |
| Separate service identities | Limit shared access and improve attribution | Adds identity lifecycle management and configuration complexity |
| Deny by default | Prevent accidental grants for unspecified requests | Missing rules may block necessary work; design and tests must cover intended actions |
| Temporary privileged authority | Reduces standing administrative access | Requires an approved elevation and expiry mechanism, with recovery planning |
| Independent approval | Reduces unilateral sensitive actions | May add delay and operational coordination |
| Periodic permission review | Detects obsolete or excessive grants | Requires ownership, evidence and ongoing attention |

The goal is not maximum friction. Good engineering combines narrowly granted permissions with well-designed, reliable workflows. If an authorized job regularly fails due to an overly restrictive policy, the owner should review the legitimate requirement and adjust only the necessary grant through the approved process.

### 11.2 Applications across the curriculum

| Area | Foundational application |
|---|---|
| Software engineering | Separate ordinary development activities from system administration. Enforce resource-level application authorization. |
| Data engineering | Give ingestion and transformation jobs only required source and destination access. |
| DevOps / DevSecOps | Separate build, review and release authority; constrain CI/CD credentials to their intended tasks. |
| SRE / platform engineering | Provide approved temporary access to operational tasks instead of unnecessary standing privilege. |
| Cloud engineering | Scope cloud service roles independently of local operating-system accounts. |
| ML / MLOps | Permit training workers to read necessary datasets and write approved artifacts; restrict production deployment. |
| Backend / full-stack AI engineering | Enforce resource and action authorization in the backend rather than relying on the frontend. |
| AI agents | Bound tool permissions to the assigned task; do not equate a natural-language instruction with authorization. |

These are conceptual handoffs. Configuring cloud IAM, production CI/CD, Linux permission commands, container capabilities and agent authorization systems belongs to later curriculum stages. No new prerequisites are introduced here.

## 12. Knowledge assessment and mastery verification

Answer without notes first. Explain the reasoning, not just the vocabulary.

### 12.1 Assessment questions

1. What is the principle of least privilege? Why is it different from denying every operation?
2. A user has permission to read a report. Must they also have permission to delete it? Explain.
3. What is a security principal? How does it relate to the process or caller performing an operation?
4. Why can a standard user still cause serious damage?
5. Distinguish root user, root directory and kernel mode.
6. Why does being a Windows administrator not necessarily mean every application runs with full administrative authority?
7. Give an example where a Unix-style directory permission matters even when a file itself appears readable.
8. Distinguish process security-context inheritance from resource permission inheritance.
9. An application denies a reader's deletion request, but the service process can delete files. Should raising the process's OS privilege solve this? Why?
10. What does deny by default mean when a new application operation has no matching permit rule?
11. In a fictional policy, a worker's writable resource groups are reduced from 20 to 3. Compute the percentage decrease in the group count and explain why it is not a measured reduction in risk.
12. A fictional grant is active from 09:00 inclusive until 09:12 exclusive. Is a new request at 09:12 permitted solely by this grant? What is the planned lifetime?
13. Why separate build, review and deployment roles? What makes that separation meaningful?
14. An actual file-write request fails. Is that sufficient evidence that the permission policy denied it? What else could explain failure?
15. What can you conclude from a safely observed standard-user account label? What can you not conclude?

### 12.2 Answer explanations

1. Grant only the resources and authorizations required for the legitimate task. Denying all actions may prevent the required work and is not the objective.
2. No. Read and delete are separate operations, and deletion may involve directory or application rules that differ from file-reading rules.
3. A principal is an identity recognized by an access policy; the active subject requests an operation using a relevant security context or caller identity.
4. The user or their processes can still modify permitted resources, disclose accessible data or use granted remote credentials.
5. Root user is a privileged Unix-like identity, root directory is the top of a filesystem hierarchy, and kernel mode is a CPU execution privilege mode.
6. Under typical UAC configurations, ordinary programs may run with a restricted token even for an administrator. Elevation behavior depends on policy and execution context.
7. A process may need search/traversal permission on an enclosing directory to reach the named file. Other applicable restrictions may also matter.
8. Process inheritance concerns the context received when a process starts. Resource inheritance concerns access rules or defaults for child objects; exact behavior varies.
9. No. A missing business permission must be resolved at the correct application policy layer if the operation is legitimately required. Elevated OS authority does not authorize the caller and creates additional risk.
10. Deny the unpermitted operation; explicitly define and validate a grant only if required and approved.
11. `(20 - 3) / 20 × 100 = 85%`. It measures fewer writable groups, not the probability, severity or financial impact of compromise.
12. No; 09:12 is outside the defined interval. The planned duration is 12 minutes. Actual expiry enforcement requires evidence.
13. It limits unilateral authority over a sensitive workflow. The applicable policies and independent approval mechanisms must actually enforce the separation.
14. No. A wrong path, unavailable storage, read-only filesystem or other condition can also cause failure. Identify the decision layer and relevant evidence.
15. You observed the displayed account classification at a particular time. You have not measured all effective privileges, process contexts, remote permissions, or the security of the workstation.

### 12.3 Mastery checkpoints

- [ ] I can explain least privilege with an example of both overprivilege and insufficient privilege.
- [ ] I can distinguish ordinary accounts, administrator roles, root identity and kernel mode.
- [ ] I can trace a resource request from a process through a simplified OS authorization check.
- [ ] I can explain ownership, groups, file/directory permission differences and inheritance without claiming identical behavior across platforms.
- [ ] I can design and defend a minimum-permission matrix for reader, editor, administrator and a worker identity.
- [ ] I can predict the six worked-example decisions and explain each, including conditional access and a correctly denied operation.
- [ ] I can distinguish OS and application authorization, explain time-bounded authority and identify residual risk.
- [ ] I can produce safe paper evidence and mark inaccessible observations as restricted instead of trying to elevate or bypass a control.

Suggested self-assessment target: explain at least 13 of 15 questions correctly, complete the matrix and all six worked-example predictions, and correctly answer questions 1, 5, 9, 10, 14 and 15. This lesson-level target is a learning aid; the module-level project and mastery review have their own assessment requirements. If a critical explanation is incorrect, review the corresponding section, construct a new example and reassess. Do not count unanswered or unexecuted activities as completed.

### 12.4 Learning notes

In `learning-notes.md`, record your fictional matrix, a corrected misconception, one engineering trade-off, one residual risk and a distinction between an expected decision and directly observed evidence. Keep any optional account observation limited to its role label, without a username or screenshot. Record pending questions and revisit prerequisites when necessary.

## 13. Summary and next lesson

Least privilege grants sufficient but bounded authority for a legitimate task. Standard user accounts, administrative identities, root and service identities have different responsibilities and effective rights. Operating systems mediate protected operations using the acting process's security context, resource permissions and other policy. Applications must independently enforce their business authorization rules. Deny-by-default design, role separation, narrowly scoped temporary authority and permission review can reduce unnecessary exposure, but no single control guarantees complete protection.

The most important engineering habit is to understand the intended task and diagnose the relevant access boundary before asking for additional permissions. A denied operation may be correct and valuable; an unknown result must remain unknown. Evidence of a paper prediction is not evidence of actual security enforcement.

**Next lesson:** `04-password-managers-and-safe-credential-handling.md` — learn how credentials should be protected so that the identities and permissions discussed here are not easily misused. Proceed only when ready and explicitly authorized to start the next file.
