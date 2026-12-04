# 10 — sudo, su, least privilege and safe visudo concepts

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC02-Users-Groups-Permissions-and-Privilege-Management/`  
**Original lesson:** 10 · **Scheduled file:** 12/70  
**Suggested study time:** 3–4 active hours, excluding VM setup and remediation (proposed).  
**Scope:** foundational Linux privilege delegation, policy interpretation and safe validation; not enterprise privileged-access-management architecture or penetration testing.

## 1. Purpose and learning outcomes

You have learned how users, groups, inode ownership, ordinary permissions, special bits and ACLs influence access. This lesson answers the next question: when a task genuinely requires another identity, how can it be performed with the smallest necessary authority, without making the operator an unrestricted administrator?

Consider a shared ML workspace. A developer needs to read a synthetic dataset owned by a worker account. A permissions or group adjustment may be enough. A different task, such as registering a package through the approved OS package manager, changes system state and requires an authorized administrator. Giving both developers permanent root access would unnecessarily increase the possible impact of mistakes, compromised accounts and unreliable automation.

By the end you should independently be able to:

- Separate current process credentials, authentication, authorization and administrative privilege.
- Explain how `sudo` delegates a command to a target identity and how `su` starts a shell or command under a different identity.
- Predict the relevant execution context and distinguish an account lookup from an actual process observation.
- Interpret a small sudoers rule: subject, host, target user/group and command/arguments.
- Explain why unrestricted commands, broad arguments, writable executables and uncontrolled environments violate least privilege.
- Use local help, approved policy inspection and check-only candidate validation appropriately.
- Distinguish parsing success, authorization, authentication, command success and functional verification.
- Plan positive and negative access tests, configuration review, lockout prevention, rollback and evidence collection.

**Completion is not permission to administer a real host.** Reading a lesson or having access to a utility does not establish authorization. The actual permission owner and administrator determine approved work.

## 2. Prerequisites, progression and safe admission

Reuse, rather than repeat, the following material:

| Prerequisite | What to retrieve before beginning |
|---|---|
| [Lesson 04](04-users-groups-uids-gids-and-id-groups-getent.md) | Real/effective UID, primary and supplementary GIDs, NSS and keyed lookups. |
| [Lesson 05](05-passwd-useradd-usermod-userdel-and-group-management.md) | Account lifecycle, locked passwords, preservation of user-owned files. |
| [Lesson 06](06-ownership-chown-chgrp-and-permissions-chmod.md) | Ownership, path traversal and permission-class selection. |
| [Lesson 07](07-symbolic-and-octal-permissions-and-umask.md) | Numeric modes, process creation mask. |
| [Lesson 08](08-setuid-setgid-sticky-bit-and-security-implications.md) | Special permission bits and restricted execution. |
| [Lesson 09](09-access-control-lists-getfacl-and-setfacl.md) | Effective ACL rights, mask and inheritance. |

Stage 0: retrieve OS processes, system security, virtualization and recovery principles. Stage 1 overview: retrieve safe-command execution and admission records. Module 01: reuse quoting, shell expansion, exit status, command lookup and safe script execution. If those materials are not yet available, treat their content-level requirements as pending; use the focused diagnostic below rather than guessing their contents.

**Dependency bridge:** The original sequence places this full lesson after account management, but the roadmap requires its safety briefing before Lesson 05. Before attempting *any* earlier privileged exercise, return to §§2, 3, 7 and 8 of this lesson. Until the supervised admission gate and recovery preparation pass, do not execute any of those mutations. The lesson order and filenames remain unchanged.

Entry diagnostic: explain `id -u` versus `id -ur`; interpret `0640`; explain why an account's groups can differ from a running process; identify which parts of a command the shell interprets; distinguish nonzero status from a specific error. If you cannot explain all five, revisit the relevant preceding lessons.

### 2.1 Risk classes

| Class | Examples here | Boundary |
|---|---|---|
| R — observation | `id`, `command -v`, utility help/manual, approved keyed inspection | Non-root; no real credentials or unrestricted policy output shared. |
| F — private fixture | Create two synthetic candidate text files; hash, parse-check and remove them | Fresh Linux-native private directory; check-only parser; no includes, no installation; learner validation in supervised disposable VM as required by roadmap. |
| V — guest administration | Approved sudo authorization listing; narrowly delegated identity check; controlled policy deployment by instructor | Explicit authorization, isolated guest, separate tested recovery console, snapshot plus backup as applicable. |
| H — high impact | Changing real administrative group membership, active sudoers or authentication configuration | Not a general learner exercise. No primary-host changes; only designated administrator in an admitted disposable guest under reviewed recovery plan. |

Stop if identity or target is ambiguous; policy is unexpected; a password prompt was not anticipated; paths are not trusted; a recovery console is unavailable; an operation would exceed authorization; or a tool/version is unsupported. Do not retry with higher privilege to make an error disappear. No root shell, no unrestricted sudo grants, no broad passwordless grants, no direct edits to active policy, no deliberate lockout. Do not copy examples into `/etc/sudoers` or `/etc/sudoers.d` on your workstation.

Evidence convention: **D** documented behavior; **I** illustrative example/calculation; **S** synthetic model; **E** actual observed execution in an identified environment; **P** pending. Your own evidence is required for mastery. This lesson's sample output is illustrative unless explicitly identified otherwise.

## 3. Administrative privilege and the Linux access decision

### 3.1 Four different concepts

| Concept | Question | Example |
|---|---|---|
| Identification | Who is requesting this? | An account name resolves to UID 2101. |
| Authentication | Has the caller proved the asserted identity as required? | Approved password or another PAM-backed method. |
| Authorization | Is this caller permitted to perform this action? | A policy grants one command as a worker user. |
| Execution credentials | Which identity and privileges will the process actually have? | Target UID/GIDs, capabilities and other restrictions. |

Authentication is not authorization. A correct password does not give the caller permission to run arbitrary commands. Authorization is not execution success. The requested command can still fail because of missing files, a read-only mount, a service failure or mandatory access control.

A process has real, effective, saved and filesystem identities; most ordinary processes have matching IDs. Linux filesystem authorization uses filesystem credentials (normally corresponding to effective IDs), plus relevant group membership and policy. Root conventionally means UID 0. Linux divides privileged operations into capabilities; a UID-0 process is not necessarily unconstrained, especially in a container or user namespace. A non-root process can also have particular capabilities. Do not equate a prompt character, account name, `USER` environment variable or container root with complete host authority.

```text
Request by an ordinary process
       |
       +--> Does existing DAC/ACL access satisfy the task?
       |           | yes -> use current identity; verify result
       |           | no
       v
Is task authorized, and is an identity change actually necessary?
       | no -> stop / request owner or administrator
       | yes
       v
Approved delegation mechanism + policy + authentication as required
       |
       v
Target process credentials + environment + kernel/security controls
       |
       v
Actual operation -> exit status -> independent functional verification
```

An example: reading a file owned by a data steward requires file read and ancestor search permissions. If an approved reader group or ACL can meet that need, prefer that narrowly scoped data access over delegating the whole steward identity. If an OS-level operation is required, involve the administrator rather than changing the file mode arbitrarily. Choose the least powerful action that actually satisfies the authorized requirement.

### 3.2 Least privilege in practice

Limit **subject** (who), **resource** (which data/service), **action** (read versus change), **target identity**, **host**, **duration**, **environment**, **arguments** and **side effects**. A permission to run a program may confer its entire functionality, including what it can load or invoke, not merely the single intent written in a ticket. A root-owned script alone is not enough: parent directories, interpreters, libraries, configuration, input files and any other dependency involved in execution must be trustworthy.

Separate operator and reviewer when feasible; keep named individual accounts, scoped service accounts, approved maintenance windows and auditable records. Avoid asking AI-generated automation to decide its own elevation privileges. If an automation encounters an unexpected permission error, stop and present the reason to a human authorized to decide.

## 4. `sudo` — delegated command execution

`sudo` is a command dispatcher that uses a configured security policy to decide whether the invoking user may execute a command under another identity. On classic sudo, the real UID identifies the caller for the policy lookup. The common policy plugin is sudoers; policies may be local or centrally managed. Authentication may use the invoking user's credential, with exceptions configured by policy. PAM (Pluggable Authentication Modules) can provide authentication, account and session processing. You do not need to configure PAM in this lesson.

```text
Caller shell (caller UID)
    | expands/quotes arguments and prepares redirections
    v
sudo front end
    | identifies caller and request
    +--> security policy: subject / host / target / command
    +--> authentication if required; account/session policy
    +--> audit and optional I/O logging
    v
Permitted target command (target UID, groups, environment)
    | kernel DAC / ACL / capabilities / LSM / mount restrictions
    v
Output + status returned to caller; caller shell remains caller
```

This is a conceptual sequence, not a guarantee about internal order of every plugin. A denial or failed authentication can prevent launch. The exact execution process and logging depend on implementation and configuration.

### 4.1 Syntax and options

The following are documentation forms, not an invitation to execute them on a host. Replace no placeholders by guessing. Commands requiring policy/authentication are VM-only and supervisor-approved.

| Form | Purpose | Important condition |
|---|---|---|
| `sudo COMMAND ARG...` | Run as policy's default target (commonly root) | Authorized command, not general privilege. |
| `sudo -u USER -- COMMAND ARG...` | Request a named target user | Target must be authorized; `--` ends sudo option parsing. |
| `sudo -g GROUP ...` | Request a particular target group | Policy and group restrictions apply. |
| `sudo -l` | List permitted/forbidden requests for caller on host | May authenticate and create audit/cache state; not a public inventory. |
| `sudo -l -u USER -- COMMAND ARG...` | Query authorization for a specific request | Does not execute target command; may authenticate. |
| `sudo -n ...` | Suppress interactive input to sudo | Fails if needed authentication unavailable; target program can still be interactive. |
| `sudo -v` | Validate/refresh cached authentication where supported | Can prompt; not proof any desired command is permitted. |
| `sudo -k` | Invalidate current cached authentication when used alone | Does not revoke privileges or stop running privileged processes. |
| `sudo -K` | Remove cached credentials where supported | Session/cache effect; do not use on unrelated systems. |
| `sudo -V`, `sudo -h` | Version and help | Privileged version output can reveal configuration; use local authorized non-root inspection or package metadata. |

`sudo -i` requests a target login-style shell, and `sudo -s` requests shell execution; both broaden the execution context and are **not** used in this lesson. `sudoedit` is the policy-controlled file editing mechanism, conceptually distinct from launching a general privileged editor: edits are made using a temporary copy with caller permissions and copied back through the authorized mechanism. It has version-dependent safeguards and is not a blanket permission to edit arbitrary files; configuration editing is not part of this practical task.

`sudo` typically returns the target program's exit status when the target runs; sudo-level failures also return nonzero (commonly 1). Inspect the diagnostic and outcome rather than inferring permission denial from status 1. For example, `sudo -n` can fail simply because authentication is needed, while policy might otherwise allow the request. Likewise, `sudo -l` listing success is not proof a requested command will function. Do not attempt prohibited operations to discover what works.

### 4.2 Credential caching and audit

Classic sudoers commonly caches authentication for a configurable period, often per terminal. The installed policy controls scope and timeout; there is no universal cache duration. An absence of a prompt does not mean that a command required no authentication or was unauthorized. Do not treat a successful prompt as a new permanent root session. Cache invalidation is different from disabling an account, changing policy or terminating already launched processes.

Audit may record the invoking identity, target, command, result and possibly input/output. Log configuration, retention and access vary. Never enter real API keys, passwords or secrets as command-line arguments, environment dumps or captured transcripts. Do not request passwords through a pipeline, a script, chat or shared clipboard. Follow the organization's approved authentication and recovery process. No password-setting or repeated authentication attempts in this lesson.

## 5. `su` — switching execution context

`su` (substitute user) is a separate utility, typically from util-linux on Linux. It can start a shell or a specified shell command as another user. Without an explicit user it commonly targets root. Authentication typically concerns the target account, but PAM rules, invoking identity and local policy determine actual behavior. The account must be suitable for the requested session; locked, expired or non-login accounts may behave differently according to policy.

| Form (reference only) | Meaning |
|---|---|
| `su USER` | Start a shell as target, with implementation-dependent environment handling. |
| `su - USER` or `su --login USER` | Request login-like initialization, normally target home and shell. |
| `su -c 'COMMAND' USER` | Pass a command string to the target shell. Shell parsing still matters. |
| `su --preserve-environment USER` | Request environment preservation; policy and PAM may alter it. Not recommended for routine administration. |
| `su --version` | Inspect util-linux version; no target session. |

With util-linux, `su --login` normally clears most inherited variables, initializes identity-related variables and PATH, and changes to the target home; PAM can subsequently modify the environment. It is not automatically a complete desktop/systemd login session. A plain `su` does not necessarily change working directory. `su -c` uses a shell string, not a direct argv array. Never interpolate untrusted values into such a command. No actual `su` login is required in the non-mutating practical portion.

| Mechanism | Authentication (typical, not universal) | Execution scope | Operational concern |
|---|---|---|---|
| Ordinary current shell | Existing session | Current user's commands | Prefer when sufficient. |
| Command-scoped sudo | Calling user under configured policy | Specific delegated action | Good granularity only if policy and executable are safe. |
| su to another identity | Target account subject to PAM | Target shell or shell command | Often broader context; shared passwords reduce accountability. |
| Direct root session | Root login controls | Broad root-context operations | Large blast radius; no learner root-shell exercise. |

`su` normally returns the child command status; util-linux uses 1 for a generic pre-execution error, 126 when a requested command could not execute and 127 when it could not be found. Signal termination can return 128 plus signal number. Do not infer the target's effective identity from `whoami` before or after a completed child; observe the child within its approved execution.

## 6. Sudoers: reading a narrow authorization rule

### 6.1 Configuration roles

Classic sudo commonly reads `/etc/sudoers` plus configured includes such as `/etc/sudoers.d/`. Inclusion is controlled by the actual policy; presence of a directory is not proof it is used. `/etc/sudo.conf` selects/configures plugins. PAM files affect authentication and session handling. NSS resolves users and groups. Central policy sources can change effective authorization. Do not enumerate or copy live configuration as a learner; use synthetic examples below.

Sudoers is not a Bash script. A simplified user specification is:

```text
subject   host = (run-as-user[:run-as-group]) command [arguments]
```

Aliases group subjects, hosts, targets or commands. Defaults affect behavior (such as environment, logging and authentication). `%group` refers to a group, not a user literally named `%group`. Group resolution, alias expansion and include order matter. Multiple matching rules are evaluated in order; the applicable last match can override an earlier one, and a seemingly narrow rule does not cancel all broader grants elsewhere. Do not infer a complete policy from one fragment.

### 6.2 Worked synthetic rule (I; not installed)

```sudoers
lab_operator lab-vm = (lab_worker) /usr/bin/id -u
```

Read it left to right:

1. `lab_operator` is the invoking account.
2. `lab-vm` is the intended host, not an IP or invented magic token. The actual host must match policy.
3. `(lab_worker)` fixes the target account, deliberately non-root in this example. Its default group behavior is determined by policy.
4. `/usr/bin/id` identifies a specific executable path. Confirm the real path and trusted ownership in the guest.
5. `-u` restricts arguments for this one command; the resulting output should be the target's effective UID.

An alternative group-based policy fragment for the **same** narrow request (paper comparison, not an additional grant):

```sudoers
%lab_operators lab-vm = (lab_worker) /usr/bin/id -u
```

All authorized group members could match this subject; group membership and fresh session credentials must be controlled. A named account and a group rule should not both be added without a requirement. The examples intentionally do not grant root, passwordless execution, shell access or arbitrary service management. No actual accounts or host names are presumed to exist.

A separate no-argument example is illustrative only:

```sudoers
lab_operator lab-vm = (lab_worker) /usr/bin/true ""
```

In classic sudoers, the explicit empty argument string requires no command-line arguments. Omitting an argument constraint entirely allows arbitrary arguments to that executable, which can be a serious design error. The `true` example has no functional purpose beyond teaching syntax; a zero status only means the program reports success. Do not combine these examples into an active policy.

### 6.3 Analyze a request — worked logical example

Assume only the first exact rule above exists, both accounts are valid, the host matches, executable identity is trusted, and all other security/authentication conditions are satisfied. In this simplified model define `A = subject match`, `H = host match`, `T = target match`, `C = command and argument match`. The candidate passes this rule exactly when `A AND H AND T AND C` is true.

| Request | A | H | T | C | Rule match |
|---|---:|---:|---:|---:|---:|
| operator, lab-vm, worker, id -u | 1 | 1 | 1 | 1 | 1 |
| another caller, same remaining fields | 0 | 1 | 1 | 1 | 0 |
| operator, other host, same target and command | 1 | 0 | 1 | 1 | 0 |
| operator, lab-vm, different target | 1 | 1 | 0 | 1 | 0 |
| operator, lab-vm, worker, different argument | 1 | 1 | 1 | 0 | 0 |

For four Boolean conditions, there are `2 × 2 × 2 × 2 = 16` possible truth assignments and exactly one all-true assignment. This is a *learning model* of one rule; it is not the complete sudoers grammar, command-matching algorithm, PAM flow or privilege evaluator. The actual implementation can match executable identity/path aliases and concatenated arguments, and other rules can apply.

### 6.4 Review dangerous designs without deploying them

| Proposed design | Why reject it or require security review |
|---|---|
| All commands as root | Allows far more authority than one task requires; no such grant for practice. |
| Passwordless unrestricted delegation | Removes a defense and enables large impact from account compromise. |
| Broad wildcard matching command arguments | May match spaces, options and paths outside the intended scope. |
| General shell, interpreter, editor, package manager or other extensible tool | Its ability to execute additional actions or load code can exceed the advertised task. |
| A permitted script writable by the operator | Operator can change the action that runs under the target identity. |
| A trusted file in a user-writable parent directory | The path may be replaced or redirected. |
| Arbitrary environment preservation | Can expose credentials or change program behavior through configuration/search paths. |
| Deny-list attached to a broad grant | Does not establish that every unintended route is excluded. |

No exploitable commands or unrestricted rules need to be executed to understand these risks. Use a small reviewed executable and fixed arguments, consider dependencies and side effects, and verify the *whole* effective policy. If a program's functionality is too broad for safe delegation, redesign the workflow or involve an authorized administrator. A narrow sudo rule is not a sandbox.

## 7. Shell, environment and least-privilege engineering

The caller shell processes quoting, expansions, pipelines and redirections before launching external commands. Delegating one program does not delegate the rest of the shell pipeline or make the caller's redirections privileged. For example, in the abstract pipeline `sudo APPROVED_COMMAND | FILTER`, `FILTER` runs in the original shell context unless separately authorized. Never work around a denied redirection by starting an unrestricted privileged shell. Instead request an authorized workflow that writes the intended output safely.

`PATH`, `HOME`, locale, configuration variables, working directory, umask, resource limits and inherited file descriptors can change program behavior. A privileged program should not rely on caller-controlled script lookup or load unreviewed code from a writable workspace. `env_reset`, `secure_path`, `env_keep` and `env_check` are classic sudoers controls; the installed policy determines which variables survive. `sudo -E` requests environment preservation but can be rejected. Do not assume it preserves everything or use it to transport secrets. `su --login` is a login-like environment request, not a security sandbox. Avoid `sudo -i`, `sudo -s` and direct root sessions for exercises.

Think about a data pipeline: an operator may need to see a worker's identity for diagnosis, but should not receive its complete credentials, private model artifacts, mutable configuration or the power to launch arbitrary programs. A restricted dataset group may suffice; for host maintenance use reviewed operational roles. Privileged AI agents, scripts and services should not use broad delegation as an error-recovery mechanism. Separate application execution from deployment/maintenance authority. Use a named human reviewer and auditable change record.

## 8. `visudo` — safe policy validation and lockout prevention

`visudo` is the administrator's policy editing and validation utility for classic sudoers. Its editing mode coordinates changes using a lock and checks policy syntax before normal acceptance. Check-only mode (`-c`) does not install the candidate or start an editor. Do not delegate editor access casually; editing the policy itself is a highly privileged capability.

| Form | Meaning | Admission |
|---|---|---|
| `visudo -V` / `visudo -h` | Version/help | Read-only tool observation. |
| `visudo -c -f CANDIDATE` | Check alternate file and any includes | Approved isolated candidate only. No active-policy modification. |
| `visudo -c -s -f CANDIDATE` | Strict alias checking, where supported | Same; review warnings/errors. |
| `visudo -c` | Check default full policy, including included files and default metadata checks | Designated administrator only. |
| `visudo -c -O -P -f CANDIDATE` | Also enforce configured default ownership/mode on alternate file | Administrator, deployment-context check; not required for a user-owned paper candidate. |
| `visudo` / `visudo -f FILE` | Editing mode for default/alternate policy | Designated administrator only, not an exercise to run. |

The `-c` status is 0 for a successful check and 1 for an encountered error in classic visudo. Preserve the actual diagnostic; a read error is not a syntax error. When an alternate file is specified, default owner and mode checking is not automatically the same as for the default policy. The `-O` and `-P` options can explicitly request these checks in supported versions. A private learner-owned candidate should remain private; do not change it to root ownership to make such a check pass. Check the full effective policy, not only a drop-in, because aliases and order depend on the whole configuration.

**Validation layers:**

```text
Review requirement and minimal action
 -> verify subject, target, host and exact arguments
 -> inspect executable/dependency trust and data flow
 -> check standalone candidate syntax
 -> administrator checks complete intended policy + required metadata
 -> controlled deployment only if authorized and recoverable
 -> observe intended authorization and denied requests
 -> verify actual functional output, audit and unchanged unrelated access
 -> rollback or approve; retain sanitized evidence
```

A syntactically correct rule might still be insecure, match the wrong host, refer to absent users, allow an unsafe program, conflict with another rule, or fail to run. A syntax check does not authenticate users, authorize commands, validate functional dependencies or prove recoverability.

### 8.1 Change and rollback contract (administrator-led only)

Before any guest policy installation, obtain explicit scope and supervisor approval. Use a supported disposable Linux VM with a hypervisor console, no host shares or physical disk passthrough, and only synthetic data. Have an independently authenticated administrative recovery path that does not depend on the proposed grant. Test that recovery path before changing anything; do not create or use a root shell as a learner. Record target guest identity, existing authorized roles, policy locations/includes, local versions, ownership/modes, and a protected verified backup of the complete policy and any affected account/configuration state. Snapshot the isolated guest; external data requires its own recovery method. Verify backup readability and a recovery plan. Keep backups out of include directories; do not expose policy or passwords.

A designated administrator reviews the entire candidate, including dependency ownership and safe permissions. They use `visudo` with the appropriate version-specific mechanism to make the approved change, verify the complete active policy and metadata, preserve the independent admin recovery route, and only then allow the limited operator test. Do not directly append to or replace live sudoers with a shell command. Do not accept parser errors or override validation. For a learner exercise, using a pre-provisioned test grant is preferred to modifying any active policy.

After change, test the intended action and specifically excluded requests from an ordinary test account; confirm existing authorized recovery access from a separate session; verify output independently; record audit evidence if authorized. Any unexpected permission, failed syntax check, missing recovery access, incorrect identity or unexpected state means stop immediately. Administrator restores the verified pre-change policy/configuration through the already-tested recovery mechanism or restores the guest snapshot and independent data as applicable, validates the entire policy and confirms account access and service health. Do not attempt improvised bypasses, repeated password guesses, or permission changes to make `sudo` work. If there is no authorized recovery path, escalate to the VM owner; do not perform the change.

## 9. Guided practical investigation — non-mutating discovery and synthetic candidates

Study A–B on an approved non-root Linux environment; C–E in a supervised disposable VM (or supplied parser evidence if unavailable). No sudo/su identity transition in A–E. The parser test uses only a fresh private candidate, contains no includes and never installs policy. The author may independently run equivalent non-root parser checks in an isolated test sandbox; this does not qualify as learner VM admission or live authorization proof. Use a dedicated Bash session, approved Linux-native home, no host share, no secrets, no other writers to fixture. Keep one shell for C–E. Stop on a failed assertion; a trap cleans only the explicitly created files. Do not paste placeholders or run commands as root.

### A — Observe current identity and tool availability (R)

Predict UID, then compare `id` with Bash's identity variables. Check command resolution without executing privilege changes.

```bash
(
  set -eu
  test "$(id -u)" -ne 0
  test "$(id -u)" = "$EUID"
  test "$(id -ur)" = "$UID"
  for utility in sudo su visudo; do
    if command -v "$utility" >/dev/null 2>&1; then
      printf '%s: available\n' "$utility"
    else
      printf '%s: unavailable (check official package documentation)\n' "$utility"
    fi
  done
  printf 'A: ordinary process identity confirmed\n'
)
```

An administrative utility may be installed but not authorized. Do not use a `sudo` invocation to test installation. If a command is missing, check `man` or distribution package information; actual installation is covered in Lesson 24/25 and requires a separate approved guest. `visudo` might be outside a non-root PATH; a trusted installed absolute path can be verified by an instructor. Inspect `man sudo`, `man sudoers`, `man su`, `man visudo` locally, where installed. Redact identities and paths from shared evidence.

### B — Execute a synthetic decision model (S)

This is ordinary Bash logic, not a policy implementation. Check all 16 Boolean combinations. Expected: one match; 15 nonmatches. No actual command is delegated.

```bash
(
  set -eu
  allowed=0; denied=0
  for a in 0 1; do
    for h in 0 1; do
      for t in 0 1; do
        for c in 0 1; do
          if (( a && h && t && c )); then
            allowed=$((allowed + 1))
          else
            denied=$((denied + 1))
          fi
        done
      done
    done
  done
  test "$allowed" -eq 1
  test "$denied" -eq 15
  printf 'B: synthetic matches=%s nonmatches=%s\n' "$allowed" "$denied"
)
```

Explain why a policy match is only one condition in the full execution pipeline. Think through one request differing by a single argument. Do not use this model to make real authorization decisions.

### C — Create a private candidate fixture (F)

Only after supervised admission and confirmation that `$HOME` is an approved Linux-native private path, start this **dedicated Bash shell** section. `visudo` must resolve to the reviewed classic implementation, not an alias or script from an untrusted directory. If not available, skip C–E and mark parser competency pending; do not install packages simply for this lesson. The two candidate files contain only fictional identities, no includes, no actual policy. The malformed candidate has a missing equals sign.

```bash
set -eu
export LC_ALL=C
for tool in id stat mktemp chmod sha256sum grep rm rmdir awk; do
  command -v "$tool" >/dev/null || exit 1
done
test "$(id -u)" -ne 0 || exit 1
# Require an ordinary shell without permitted/effective capabilities.
awk '/^Cap(Prm|Eff):/ { n++; if ($2 !~ /^0+$/) bad=1 }
     END { exit !(n==2 && !bad) }' "/proc/$$/status" || exit 1
VISUDO=$(type -P visudo) || exit 1
case "$VISUDO" in /*) ;; *) exit 1 ;; esac
test -x "$VISUDO" && test -f "$VISUDO" || exit 1
# Instructor verifies provenance and all parent paths before proceeding.
cd -- "$HOME" || exit 1
pwd -P
# Confirm this is the admitted private Linux-native location before running.
umask 077
LAB=$(mktemp -d -- "$HOME/sudo-candidate-lab.XXXXXXXX") || exit 1
LAB_ID=$(stat -c '%d:%i:%u' -- "$LAB") || exit 1
cleanup() {
  if test -d "$LAB" && test ! -L "$LAB" &&
     test "$(stat -c '%d:%i:%u' -- "$LAB")" = "$LAB_ID"; then
    for f in valid.policy invalid.policy valid.out invalid.out; do
      if test -f "$LAB/$f" && test ! -L "$LAB/$f" &&
         test "$(stat -c '%u' -- "$LAB/$f")" = "$(id -u)"; then
        rm -- "$LAB/$f" || return 1
      elif test -e "$LAB/$f" || test -L "$LAB/$f"; then
        return 1
      fi
    done
    rmdir -- "$LAB" || return 1
  else
    return 1
  fi
}
trap 'cleanup || printf "Cleanup requires instructor review\\n" >&2' EXIT
chmod u=rwx,go=,g-s -- "$LAB"
test "$(stat -c '%a' -- "$LAB")" = 700
printf '%s\n' 'lab_operator lab-vm = (lab_worker) /usr/bin/id -u' > "$LAB/valid.policy"
printf '%s\n' 'lab_operator lab-vm (lab_worker) /usr/bin/id -u' > "$LAB/invalid.policy"
for f in valid.policy invalid.policy; do
  test "$(stat -c '%a' -- "$LAB/$f")" = 600
done
before=$(sha256sum -- "$LAB/valid.policy" "$LAB/invalid.policy")
printf 'C: two private synthetic candidates prepared\n'
```

Use only these self-contained files. Never take an unknown or untrusted sudoers file and parse it blindly: include directives may cause other files to be read. Do not run the editor, use active-policy paths, or alter actual owner/mode requirements. The private directory must not have concurrent writers. These identity checks do not provide a race-proof security boundary against a process with the same UID. The trap is a fixture cleanup convenience, not a general rollback mechanism; if it reports a problem, preserve the isolated fixture for the instructor rather than deleting recursively.

### D — Check syntax and verify the negative case (F)

Run the following in the same dedicated shell. Expected positive status 0, negative status 1 with a syntax-error diagnostic on the tested classic implementation. Different messages or unsupported options require a version-specific review, not editing the policy until a test passes.

```bash
if "$VISUDO" -c -s -f "$LAB/valid.policy" > "$LAB/valid.out" 2>&1; then
  valid_status=0
else
  valid_status=$?
fi
if "$VISUDO" -c -s -f "$LAB/invalid.policy" > "$LAB/invalid.out" 2>&1; then
  invalid_status=0
else
  invalid_status=$?
fi
test "$valid_status" -eq 0
test "$invalid_status" -eq 1
grep -qi 'syntax error' "$LAB/invalid.out"
after=$(sha256sum -- "$LAB/valid.policy" "$LAB/invalid.policy")
test "$before" = "$after"
printf 'D: valid status=%s; invalid status=%s; candidates unchanged\n' \
  "$valid_status" "$invalid_status"
```

The exact diagnostic and success wording are version-dependent. For your private files, inspect the diagnostic locally; do not share the full private path. If strict checking is unsupported, consult local documentation and record a revised test and its limitations. The checksum test confirms both candidate file payloads are unchanged during checking. It does not establish that an active policy has been tested, nor that the named accounts/command really exist or are authorized. No `sudo -l` or target command has executed here.

### E — Restore fixture boundary and clean up (F)

```bash
cleanup
trap - EXIT
test ! -e "$LAB" && test ! -L "$LAB"
printf 'E: private candidate fixture removed and absence verified\n'
```

Record path identity, source version, valid and invalid statuses, diagnostic category, checksum comparison and cleanup. Label B as S even though Bash actually ran; D may be E for parser behavior only. Do not turn successful syntax checks into a learner assertion of deployed policy correctness.

## 10. Supervised guest authorization and execution extension (P until demonstrated)

The roadmap calls for an authorized benign permitted command and a denied unapproved action. This extension is a separate V/H gate, not an automatic continuation of §9. If an admitted VM or supervisor is unavailable, stop at the synthetic evidence and record this gate pending. No paid cloud, no production system and no physical disk changes are needed. One small disposable VM and bounded commands suffice.

### 10.1 Instructor provisioning contract

Use independent test accounts `lab_operator` and `lab_worker` (or recorded approved equivalent), neither an administrator; ensure the operator has no overlapping broad grant. The instructor resolves local names and target UID/GIDs, exact host and executable path, verifies executable and dependencies, reviews the complete policy and prepares recovery per §8.1. The designated administrator may provision the narrow rule of §6.2 only after those checks, using the supported policy-management procedure. The learner must not install it. The instructor verifies permitted target and denied requests are safe to exercise; if any excluded action could be dangerous even if accidentally authorized, use a harmless command or policy query instead. No commands involving actual system mutations or root identity are tested.

### 10.2 Controlled verification matrix

All commands below are reference forms for the pre-provisioned guest only. Replace the fictional names by the instructor-approved actual names, and verify exact executable paths. Do not use these on the host. Run under the ordinary operator account, not root. Authentication may prompt; use only an expected authorized prompt, and stop on unexpected authentication failures. Never copy credential material into evidence.

| Test | Approved activity | Expected observation (I/P) | Independent oracle |
|---|---|---|---|
| T1 | `id -u`; keyed `getent passwd lab_worker` locally | Caller and worker distinct; worker UID known | Compare numeric fields locally, redact names/IDs. |
| T2 | `sudo -l` | Effective grants reviewed with supervisor; no broad grant | Full policy/recovery review; output not published. |
| T3 | `sudo -l -u lab_worker -- /usr/bin/id -u` | Exact request permitted | Confirm identity and exact argument. |
| T4 | `sudo -l -u lab_worker -- /usr/bin/id -g` | Different argument not permitted | Verify actual policy diagnostic, not just nonzero. |
| T5 | `sudo -l -u lab_worker -- /usr/bin/true` | Different harmless program not permitted | Compare whole policy; stop if unexpectedly permitted. |
| T6 | `sudo -u lab_worker -- /usr/bin/id -u` | Benign permitted action returns worker UID | Compare with keyed lookup from T1; verify caller UID unchanged after command. |
| T7 | `sudo -u lab_worker -- /usr/bin/id -g` | Denied unapproved benign action, only after supervisor confirms T4 | Confirm denial diagnostic, not authentication/cache failure; if actually allowed, stop and remediate. |
| T8 | Instructor reviews authorized audit record and independently verifies recovery path; removes temporary grant using approved procedure | No residual test grant; original access unaffected | Revalidate full policy and check both permitted baseline and revoked test request. |

Only use T7's harmless identity query; never test a denial by attempting a destructive command. The operator must not be able to edit policy, change target program/configuration or acquire a root shell. If one test fails, do not proceed until the owner reviews policy and recovery. A non-interactive query can help distinguish prompt behavior only when policy and version are understood; a missing credential cache is not a denied authorization. No actual `su` target login is needed; instructor may supply redacted observations from a separately approved non-root test session to compare login-style environment, never passwords or unrestricted root access. If that observation is missing, mark live `su` demonstration pending.

### 10.3 Evidence and rollback

Record the scenario, time/guest, tool versions, safety approval, expected and observed identity, exit code and sanitized diagnostic category. Record whether authentication occurred, without credentials or raw logs. Capture independent expected worker UID and functional equality. Record policy validation separately from runtime tests. Verify no unrelated grant, configuration or account changed. Instructor restores the temporary policy and checks the complete active policy and existing administrative recovery access; if restoration fails, follow the documented guest recovery plan. Do not run another privilege command to rescue an unexpected failure.

## 11. Troubleshooting, portability and engineering applications

| Symptom | Hypotheses to evaluate | Safe next action |
|---|---|---|
| `sudo` not found | Package absent, PATH differs, alternative implementation | Check `command -v`, approved package catalog; do not download arbitrary installers. |
| Password prompt unexpected | Cache expired, different terminal, policy/auth requirement | Stop; verify expected identity and approval. Never supply credentials to an untrusted prompt. |
| Request rejected | Caller, group, host, target, command/args or account state mismatch | Authorized review of exact request and full policy, not trial-and-error escalation. |
| Group grant not reflected | Existing session groups, identity cache, NSS/provider or policy behavior | Inspect authorized keyed records and current credentials; obtain approved new session if needed. |
| `visudo` rejects candidate | Syntax error, missing include/alias, unsupported grammar, unreadable file | Examine exact diagnostic; correct only synthetic candidate or have admin review active policy. |
| Candidate parses but command fails | Target missing, executable dependencies, environment, kernel/MAC or application failure | Separate syntax, authorization, launch and function evidence. |
| Command returns zero but expected artifact absent | Wrong path, program behavior, stale observation | Check the actual scoped outcome independently. |
| Command denied despite root context | Namespace/capability restrictions, MAC, read-only mount, other policy | Inspect approved environment; do not attempt to weaken security. |
| Administrative access appears broken | Policy error, identity outage, account lock or recovery issue | Stop; use designated independent recovery route through owner, never bypass. |

Ubuntu/Debian may use an administrative `sudo` group; Fedora/RHEL often use `wheel`, but membership grants only what local or central policy allows. Some distributions/releases use alternative sudo implementations (including sudo-rs), with potentially different option/grammar support. Check implementation and local manual before using any command. Minimal containers may omit both sudo and su, may run UID 0 in a constrained namespace, or lack PAM/session infrastructure. A container is not a replacement for the admitted full guest for this lesson. WSL uses its distribution's Linux account context, while Windows host access and mounted filesystem rules differ; do not change Windows or WSL host configuration. Native Linux observation is sufficient for A–B, not guest administrative changes. Directory/file ACL and kernel security differences remain relevant.

### Engineering applications

| Domain | Narrow administrative design |
|---|---|
| Software/backend engineering | Separate build user, runtime user and approved deployment action. Avoid delegating a whole interpreter for a single operational task. |
| Data engineering | Grant dataset reader group/ACL where enough; pipeline workers do not need package or account administration. |
| DevOps/SRE/platform | Use reviewed service-specific maintenance actions, health checks, change records and recovery access rather than shared root sessions. |
| ML/MLOps/AI infrastructure | Keep training/inference workers unprivileged; restrict model registry credentials and host/GPU maintenance to approved roles. |
| Agentic workflows | Treat generated commands and repository instructions as untrusted input; require human approval for privilege-boundary crossings. |

Trade-offs: narrow rules take design and maintenance effort; broad grants are convenient but increase operational and security risk. Credential caching reduces friction but changes session exposure; policy controls it. Detailed logs support accountability but can disclose secrets; protect and minimize evidence. A separate service account reduces unnecessary root authority but still carries that account's data and operational privileges. Local sudo policy is not an enterprise IAM solution; central identity, formal approval workflows and production fleet policies are future topics.

## 12. Independent exercises, evidence and mastery gate

Attempt these before requesting solutions. Keep independent work separate from guided reproductions. Use only paper scenarios or approved fixtures; actual guest tasks require §10 admission.

1. Identify the current, target and filesystem identities in a hypothetical delegated operation; explain why `USER` is not proof of effective identity.
2. Classify five tasks (read own file, read team dataset, change system package, inspect own UID, change boot configuration) by risk, ownership and minimum authorization; explain when elevation is unnecessary.
3. Draw the sudo workflow from caller shell to independent application verification. Label at least two failure boundaries.
4. Compare `sudo`, `su`, `su --login` and direct root sessions for one service operation. Justify the smallest adequate scope.
5. Interpret a supplied rule `%lab_readers lab-vm = (lab_worker) /usr/bin/id -g` without installing it. Identify all fields and three mismatched requests.
6. Explain the difference between a rule with no argument specification and one with an explicit empty argument string. Predict consequences for an extensible tool.
7. Construct a truth table for a different three-condition paper rule. Identify why it cannot replace actual sudo authorization logic.
8. Review a proposed privileged helper in a caller-writable directory. Describe dependency and trust checks without demonstrating exploitation.
9. Compare ordinary shell redirection with delegated program execution. Propose a safe, authorized output workflow.
10. Explain the difference between a noninteractive authentication failure and a policy rejection in `sudo -n`; describe how to distinguish them without guessing passwords.
11. Prepare a new harmless synthetic candidate and a malformed variant (no includes, no real identities); predict parser results, verify candidate integrity and cleanup in the admitted environment. Do not install it.
12. Write a short change/rollback plan including separate administrative recovery, protected backup, full-policy validation, a positive and negative test, and stop conditions.
13. Given a worker identity query that returns the caller's UID despite a successful syntax check, design an evidence-led investigation. Explain the distinction between a policy parsing check and functional authorization verification.

### Evidence record (copy per activity)

| Field | Learner entry |
|---|---|
| Lesson/checkpoint, date, environment/version | |
| Risk class and authorization evidence | |
| Expected command/behavior and scope | |
| Actual command status and redacted observation | |
| Independent oracle and discrepancy | |
| Evidence class (D/I/S/E/P) | |
| Cleanup, rollback or escalation | |
| Independent explanation and reviewer decision | |

### Mastery gate (proposed measurable mechanism)

Pass all applicable mandatory criteria; no score can compensate for an unsafe operation. Explain without notes the distinctions between authentication, authorization, identities, cache state and command result; correctly interpret narrow rules and all provided mismatches; identify all unsafe designs; produce accurate 16-case Boolean reasoning; distinguish check-only syntax and full effective policy; complete the guarded positive/negative parser exercise and independent variation with actual evidence; justify least privilege and a recoverable change plan. Demonstrate the supervised guest tests and cleanup with actual evidence when admitted. If no suitable VM/tool exists, knowledge and synthetic gates may pass but live authorization, `su` comparison if assigned, deployment and recovery gates remain P. Do not call a simulation practical mastery. Failure on safety or incorrect authorization interpretation requires remediation and a new independent test. No supplied solutions to independent exercises until attempted.

### Handoff

This lesson completes the authored SC02 theoretical sequence and provides the missing privilege-safety briefing for earlier account/ACL labs. Return to [Lab 02](../Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) and [Project 01](../Projects/01-secure-shared-data-and-model-workspace.md) when scheduled and admitted; their paths are planned in the original tree, not assumed to exist yet. Next: [Lesson 13 — filesystem capacity and inode usage](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md). Read-only capacity diagnosis should start without elevation. Later mount, package, service, kernel and recovery lessons reuse this authorization and rollback contract; enterprise fleet, IAM and orchestration remain downstream. Do not skip practical mastery gates because this file has been authored.
