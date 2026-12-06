# Project 01 — Reproducible Engineering Workspace Bootstrap

> Computer Fundamentals · Linux Fundamentals · Linux Fundamentals and Command Line  
> Project ID: P01 · Scheduled file 52/62  
> Suggested active work: 45–70 minutes planning, 90–150 minutes guided/component practice, 120–210 minutes independent implementation and verification, 30–50 minutes review. Total: 285–480 minutes (4 h 45 min–8 h). Allow extra time for prerequisite remediation and environment admission.

## 1. Project overview, problem statement and engineering context

Imagine that a teammate needs a local workspace for an AI engineering experiment. Today the teammate creates folders by hand, names them differently on each machine, forgets a log directory, or runs an initialization command over an existing experiment. Another engineer cannot tell whether setup finished successfully or whether a partially constructed directory is safe to reuse. This creates avoidable incidents before any model or dataset processing begins.

Build a small Bash CLI, `bootstrap.sh`, which creates a predictable local workspace beneath an explicitly admitted private parent directory. It must reject an invalid workspace name, refuse existing objects without modifying them, validate dependencies and environment, create the approved layout and a small deterministic manifest, report its path and exit status, and document how to recover if an operation fails. A second successful run in a different clean parent must produce an equivalent workspace. You are building the initialization contract, not a model training pipeline.

**Why this matters:** AI, ML, data and software engineering workflows all depend on consistent file locations, documented runtime capabilities, and explicit success/failure boundaries. A local bootstrap can help an engineer prepare a controlled experiment before running later file organization or job execution tasks. Its manifest is a small, human-readable record, not a package lockfile, data provenance system or full environment reproduction guarantee.

The project deliberately avoids provisioning packages, Git hosting, virtual environments, containers, cloud infrastructure, real datasets, credentials, services and production settings. These belong to later curriculum owners. A reproducible layout is different from reproducing a trained model, a complete OS or a distributed deployment.

### Learning objectives

By the end, independently demonstrate that you can:

- translate a business problem into a bounded CLI contract and directory design;
- inspect an authorized Linux environment, verify tool resolution, and constrain execution settings;
- distinguish input validation, path resolution, ownership and authorization;
- design small Bash functions with checked return statuses and fixed output formats;
- construct a deterministic directory layout and manifest without overwriting an existing resource;
- reason about repeat execution, partial failure, preservation and safe recovery;
- test actual bytes, permissions, inventory and statuses separately;
- reproduce the result in a fresh environment, explain remaining differences and document limitations;
- defend your implementation without relying on copied code, an AI coding assistant or a prepared answer key.

## 2. Prerequisite knowledge and associated curriculum

Complete the applicable owning lessons and laboratories before implementing the project. Read the [laboratory navigation guide](../Labs/README.md) and the [project navigation guide](README.md) and [common project acceptance contract](project-acceptance-criteria.md) when those scheduled project-support files are available. Do not assume a future link is already populated. The specific contract in this file is sufficient to plan the project; reconcile any additional applicable common gates before final assessment.

### Theory ownership

| Lesson | How it is applied in this project |
|---|---|
| [07 — navigation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | Prove current and physical parent location |
| [08 — paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md) | Restrict target construction and reject traversal |
| [09 — creation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private fixture and exclusive root creation |
| [10 — safe file operations](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | Collision protection, link checks and exact removal |
| [11 — file reading](../SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md) | Inspect finite synthetic manifests |
| [12 — metadata and paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Independent inode, mode and physical path checks |
| [13 — resolution](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | Trusted dependencies, not just a command-name match |
| [14 — expansion](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) | Complete inventory and hidden entries |
| [15 — quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve arguments and use literal formats |
| [20 — variables](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md) | Explicit parent configuration |
| [21 — PATH and locale](../SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md) | Trusted search path and deterministic character classes |
| [22 — startup files](../SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md) | Clean child-shell invocation |
| [23 — productivity](../SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md) | Inspect resolved commands; do not export history |
| [24 — substitution](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Capture and check canonical path and metadata |
| [30 — scripts](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md) | Write and execute the intended Bash script |
| [31 — parameters](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md) | Enforce exact argument count |
| [32 — tests](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md) | Distinguish missing, existing and linked objects |
| [33 — branches](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md) | Implement ordered validation and failure paths |
| [34 — loops](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md) | Iterate over fixed dependency and directory sets |
| [35 — functions](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md) | Separate validation, creation and verification |
| [36 — arrays](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md) | Optional ordered resource ledger |
| [37 — CLI help](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md) | Define help, usage and unsupported options |
| [38 — failure handling](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) | Explicit checks and unmasked statuses |
| [39 — cleanup](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md) | Ownership, partial-state records and recovery |
| [40 — debugging](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md) | Syntax, trace and functional regression |
| [41 — security](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md) | Exact name grammar, authorization and no eval |
| [42 — portability](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md) | Document Bash/GNU assumptions and when to use another language |

Supporting references: [16 — streams](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), [17 — redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md), [19 — chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md), [43 — editor](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md). These support implementation, not new standalone lesson requirements.

### Required laboratory evidence

| Lab | Reuse and reverify |
|---|---|
| [L01 — Navigation and help](../Labs/01-terminal-navigation-and-help-scavenger-hunt.md) | Environment inventory, command documentation and physical path trace |
| [L02 — Safe file operations](../Labs/02-safe-file-operations-in-a-sandbox.md) | Unique creation, collision refusal, links, manifests and exact cleanup |
| [L03 — Streams and statuses](../Labs/03-stream-redirection-and-exit-status-experiments.md) | Independent stdout/stderr/status checks; no writes after invalid prerequisites |
| [L04 — Environment and PATH](../Labs/04-environment-path-and-shell-startup-diagnosis.md) | Clean invocation, dependency resolution, locale and parent-state preservation |
| [L06 — Bash implementation](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) | Fixed interface, local functions, validated operands and regression tests |
| [L07 — Debugging and cleanup](../Labs/07-shellcheck-debugging-and-cleanup-lab.md) | Parser/trace/analyzer distinction, primary status and resource lifecycle |

Before advancing, explain: Why can a dangling symbolic link exist when `test -e` is false? Why is `mkdir -p` inappropriate for acquiring a new exclusive root? Why does a correct manifest not prove that the script exited successfully? Why can a quoted pathname still be unauthorized? If you cannot answer, revisit the owning lesson and its lab. Record unavailable prerequisite capabilities rather than claiming they passed.

## 3. Required environment, admission and resource constraints

Use a normal user on an approved Linux environment, preferably an Ubuntu LTS guest VM or WSL 2 in its Linux filesystem. Native Linux or an approved disposable container is acceptable. Do not use a Windows-mounted directory, host-shared directory, network filesystem, system directory or customer workspace. The exercises assume a stable single-user native Linux filesystem, no hostile concurrent writers, no unusual default ACLs, and trusted Bash 5.x/GNU utilities. Verify rather than assume support. If permissions or identity checks differ, stop and document the limitation instead of weakening the contract.

The script runs as a new Bash process, not by sourcing it. It must not change the parent shell's environment or working directory. Approve a clean PATH of `/usr/bin:/bin` for the selected environment, with those locations and the actual Bash interpreter inspected beforehand. Set `LC_ALL=C` for validation and deterministic textual comparison; this also makes the name grammar predictable. Set `umask 077` inside the child before creating anything. Do not alter real shell startup files or add directories to the actual PATH.

| Component | Use |
|---|---|
| Bash 5.x | Script, argument checks, functions, conditions and explicit status handling |
| GNU `mkdir`, `mktemp`, `rmdir`, `rm` | Owned creation and supervised recovery |
| GNU `realpath`, `stat`, `pwd`, `id` | Physical paths, permissions, identity and admission |
| Bash `command -v`, `type`, `printf`, `test` | Dependencies, fixed formats, checks |
| GNU `ls`, `cat`, `readlink`, `sha256sum`, `chmod`, `ln` | Test fixture, exact inventory, negative cases and preservation |
| GNU Diffutils `cmp` | Byte-level comparison |
| GNU `env` and an approved editor | Clean launch and code review |
| ShellCheck (optional for this project) | Actual static-analysis evidence when installed; otherwise explicitly pending |

Review local `help test`, `help printf`, `help command`, `mkdir --help`, `mktemp --help`, `realpath --help`, `stat --help` and the owning lessons. Capture only relevant tool versions, not a full environment or history dump. A missing required command blocks the affected activity. No installation, root privileges, network access, GPU, paid services or host reconfiguration is required. The synthetic fixtures and scripts should fit comfortably within 1 MiB. Each bootstrap invocation must do bounded local work (one root, four child directories, one small manifest); investigate unexpected waits rather than repeatedly launching it. This is an engineering target, not a universal performance SLA.

A private directory is an authorization convention, **not** a security sandbox. Do not run unknown scripts inside it. A malicious process with the same privileges could modify checked paths after validation; the design does not defend against hostile concurrent substitution, bind mounts, hard-link attacks on existing unknown files or compromised tools. Do not attempt to test those against real files. A production provisioner needs a stronger trust boundary and race-resistant APIs.

### Admission before any write

1. Verify the real `HOME` is the authorized private Linux home, absolute, writable, not `/`, not a symlink or host share; compare its physical canonical spelling. For this project exclude control characters, including newline, in HOME and parent paths. A space in the authorized home path is acceptable if all quoting is correct.
2. Verify non-root UID, trusted `/usr/bin/env`, `/bin/bash` and approved PATH. If the paths differ, use an equivalent explicitly verified launcher and record the change; do not silently switch providers.
3. Use the dedicated clean-shell procedure from L04. For example, after admission, launch a separate non-login shell from your trusted terminal (do not run this on a production host): `/usr/bin/env -i HOME="$HOME" PATH=/usr/bin:/bin LC_ALL=C TERM="${TERM-dumb}" HISTFILE=/dev/null /bin/bash --noprofile --norc -i`. `env -i` controls inherited variables, not filesystem privileges. Do not source the project script.
4. In the dedicated shell, inspect the tool inventory and version output. Do not continue after an unexpected status or path. All guided blocks in §6 are sequential, executed in this one dedicated shell. Use a fresh shell and workspace on every new attempt. For expected negative tests, explicitly capture status rather than relying on `errexit`.

## 4. Functional and non-functional requirements

### 4.1 CLI input and output specification

Use the following exact public interface for version 1. The script lives in a separate control directory, outside the admitted workspace parent. It is invoked with Bash from the physical parent directory, with `BOOTSTRAP_PARENT` explicitly configured in the child environment. No arbitrary destination path is accepted as an argument.

```text
bash /authorized/control/bootstrap.sh --help
bash /authorized/control/bootstrap.sh WORKSPACE_NAME
```

`/authorized/control/` is a placeholder in the interface description, not a path to create. Use the actual synthetic control directory created in §6. `--help` is the sole help spelling for this version. A lone `-h` is not supported (you may propose it in a later version with tests). Help is standalone: no other operands permitted. Missing, empty or extra operands are usage errors. No option terminator or other flags are required because names may not begin with a hyphen. Do not parse arbitrary environment values as shell code.

Name grammar: 1–32 ASCII characters; first character is `[A-Za-z0-9_]`; remaining characters are `[A-Za-z0-9_-]`. Use the C locale. Valid examples: `trial_01`, `_work`, `A`, `ml-run-2`. Invalid: empty argument, `-name`, `.`, `..`, `a/b`, `../other`, `/absolute`, `two words`, non-ASCII letters, wildcard characters, control characters and 33-character names. Reject rather than normalize. This is stricter than the set of valid Linux filenames; strictness is an intentional CLI design choice, not a claim about Linux naming rules.

| Interface case | Stdout | Stderr | Exit status | Filesystem contract |
|---|---|---|---:|---|
| Standalone `--help` | Usage, name rules, parent configuration, output and statuses | Empty | 0 | No writes; does not require parent configuration |
| Invalid argument count or name | Empty | Meaningful usage diagnostic | 2 | No writes |
| Valid name, valid fresh parent, successful creation and verification | Exactly one absolute physical workspace path plus LF | Empty | 0 | Exactly specified layout and manifest |
| Parent admission/dependency/permission failure | Empty | Operational diagnostic | 1 | No new workspace |
| Existing root (any type, including dangling link) | Empty | Collision diagnostic | 1 | Existing objects unchanged |
| Partial failure after root acquisition | Empty | Stage and known owned-resource diagnostic | 1 | No writes outside new root; retained partial artifacts documented |
| Failure to write the final stdout path | May be partial if output sink fails | Best effort diagnostic | 1 | Complete owned workspace may remain; report and inspect before retry |

Usage/help must be handled before any filesystem write or dependency that is unnecessary for help. Set deterministic validation settings before checking names, but apply them only inside the child. Do not print `mkdir -v` messages, debug traces, versions, or progress on normal stdout. Do not assume diagnostics can always be written to a failed stderr sink. Normal output is a local path, potentially identifying the home directory; redact it before sharing evidence.

### 4.2 Parent admission and target policy

A fresh, private directory, itself created inside the admitted laboratory, is the only approved parent. The operator supplies its canonical absolute path through `BOOTSTRAP_PARENT`, and the process's physical working directory must equal it. Reject absent or empty configuration, relative path, noncanonical spelling, `/`, link path, non-directory, wrong owner, mode other than 700, or missing write/search access. Check the exact physical path with `realpath -e` and `pwd -P`, and owner/mode using `stat`. Require non-root UID. Manually authorize the parent before invocation: a user-owned mode-700 directory elsewhere is not automatically authorized. The script checks a narrow contract; it cannot prove operator authorization from a string alone.

Before obtaining the root, verify trusted command availability and construct `target` from the verified parent and validated name. Check both existence and link status: a link can be present even if its target is missing. Refuse any existing path, not just existing directories. Then use plain `mkdir` (no `-p`) as the decisive exclusive acquisition step. Check its actual status even after a successful precheck. Record ownership of the root only after successful creation. `mkdir` is atomic for creation of that final directory name, but the complete multi-step workspace is not atomic. Earlier checks are not protection against hostile races in parent path components.

### 4.3 Exact workspace and manifest contract

For a request named `trial_01`, create the following structure; no other entries in the new root, including hidden files, are permitted.

```text
<admitted-parent>/trial_01/   [directory, mode 700]
├── input/                   [empty directory, mode 700]
├── output/                  [empty directory, mode 700]
├── logs/                    [empty directory, mode 700]
└── docs/                    [directory, mode 700]
    └── manifest.txt         [regular file, mode 600]
```

The documentation directory contains the manifest, which is the workspace's self-description. The implementation README, source script and acceptance evidence remain in the control directory, not in the new workspace. Later projects will add their own files to separate workspaces under their own contracts; do not populate this one with actual datasets or logs during bootstrap.

The manifest is fixed UTF-8-compatible ASCII text with LF line endings, in this exact order and with a final newline. It contains no real account name, host, absolute path, timestamp, private environment values or actual tool-version text. The capability fields describe required commands whose availability has already been verified. They are not a substitute for the separate evidence version manifest.

```text
schema=1
fixture=bootstrap-demo-v1
layout=input,output,logs,docs
bash=available
mkdir=available
realpath=available
stat=available
```

Seven lines, 130 bytes (including final LF). The workspace name is deliberately absent, so different valid names produce identical manifest bytes. A capability value is true only if its dependency check succeeded. If a check fails, do not create a success manifest. In the separate evidence package record exact observed Bash/GNU versions, fixture ID and admission assumptions. Distinguish reproducibility of the layout/schema from identity of every filesystem attribute: inode, device, timestamps and absolute parent path will differ across runs; do not demand identical inode values across independent workspaces.

### 4.4 Functional requirements and non-functional constraints

| ID | Requirement | Observable acceptance evidence |
|---|---|---|
| F01 | Provide standalone help and exact argument validation | Help/invalid cases match status and stream contract; no state changes |
| F02 | Inspect and validate environment and dependencies | Tool resolution/version inventory and clean launch; missing configuration refused |
| F03 | Admit only the selected parent and valid name | Canonical path, owner, mode, access and link checks; invalid cases create nothing |
| F04 | Refuse existing directory, regular file or symlink | Nonzero status and independent preservation comparison |
| F05 | Acquire new root and create exact four-child layout | Successful checked operations; exact inventory and types |
| F06 | Produce deterministic manifest with fixed format | Exact independent byte comparison and expected mode |
| F07 | Verify complete workspace before reporting success | Path and artifact verification; no successful output on incomplete work |
| F08 | Report meaningful errors and explicit statuses | Negative cases distinguish usage from operational failure |
| F09 | Maintain safe recovery record and preserve primary failure | Partial-state exercise and exact supervised cleanup |
| F10 | Reproduce on a clean independent parent | Equivalent relative tree, modes and manifest bytes; versions/differences recorded |
| N01 | Least privilege, no arbitrary execution or host changes | Non-root environment, reviewed code and scoped paths |
| N02 | Bounded, predictable work | No unbounded discovery, recursive cleanup, retries or input-dependent commands |
| N03 | Readability and maintainability | Small functions, names, comments and documented interface |
| N04 | Privacy and portability honesty | Synthetic metadata only; Bash/GNU constraints and actual local capabilities recorded |
| N05 | Data preservation and verification | Original sentinels, existing paths and modes/identities checked independently |

## 5. Architecture and component responsibilities

Think in states rather than a sequence of commands that blindly continues after errors. A bootstrap has a clear acquisition point, followed by owned resource creation and verification. An output path is a completion acknowledgement, not a recovery log.

```text
Request -> Parse/help -> Validate name -> Admit parent and dependencies
                |             |                      |
                +-> help      +-> usage error        +-> operational error
                                                      |
                      check collision -> acquire root (mkdir)
                                |                 |
                                +-> refuse        +-> record owned root
                                                    |
                                    create four fixed child directories
                                                    |
                                             write manifest
                                                    |
                                     verify exact workspace
                                                    |
                                           publish path -> 0

After any post-acquisition failure: stop work -> diagnose stage and
known owned state -> return 1 -> supervised inspection/recovery.
No automatic adoption, overwrite, or recursive rollback.
```

The ordered phases are important. For example, validating dependencies after creating the root creates needless partial state; checking manifest existence before checking successful root acquisition risks reading an existing workspace; printing the success path before the manifest write hides later failure from the caller.

| Suggested component | Inputs | Output/status responsibility |
|---|---|---|
| `usage` | No arguments | Print documented help; check printing result |
| `validate_name` | One candidate string | Pure predicate/status; no writes, no path interpolation before validation |
| `admit_parent` | Explicit configuration, physical CWD and environment | Verified canonical parent or nonzero with diagnostic |
| `check_dependencies` | Fixed trusted tool list | Availability result, no installations, no arbitrary resolution |
| `acquire_root` | Verified parent and name | Exclusive `mkdir`; record ownership only on success |
| `create_layout` | Owned root | Fixed ordered directory creation; track successful additions |
| `write_manifest` | Owned documentation directory, verified capabilities | Exact fixed-format bytes; refuse unexpected preexisting file |
| `verify_workspace` | Owned root, contract | Exact inventory, modes, types, expected content and successful status |
| `report_failure` | Stage, original command status, known owned items | Stderr diagnostic, no unrelated deletion |
| `main` | CLI arguments | Orchestrate the phases; publish path only after all checks |

These function names are suggestions. You may choose equivalent decomposition with clear responsibilities and testability. `local` variables have dynamic scope in Bash; pass data explicitly where practical and do not inadvertently rely on a caller's locals. Keep declarations separate from checked command substitutions. In particular, a function's printed path and return status are two separate results. You may use an array of the four fixed names and a separate ledger of successful acquisitions; record each individually, not merely an assumed list after a multi-operand command.

### Repeat behavior: fail on existing, do not merge

In this project, a repeat request for the same existing target must fail without changing it. This is a state-preserving repeat policy, not a claim that the CLI's status is identical on repeated calls. The first call returns 0 and creates the workspace; the next returns 1 and leaves state unchanged. This is intentionally not a convergence-oriented provisioner. Existing directories may contain user work or remnants of an interrupted run, so neither `mkdir -p` nor unconditional manifest replacement is acceptable for root acquisition. If a complete workspace already exists, the caller may use it after a separate authorized verification, not through silent bootstrap adoption.

## 6. Guided component experiments (not the final solution)

The following demonstrates the underlying operations with fixed manual names. Build the script yourself in §7. All expected outputs and statuses below are documented expectations for the admitted GNU/Bash environment; your actual observations must be recorded. Do not copy output examples as commands. Each block is sequential in the same clean dedicated shell. For each unexpected result, stop and inspect; do not reset over a failed fixture.

### 6.1 Create the private project fixture and record a baseline

After §3 admission, check that Bash and the trusted utilities are present. The physical path comparison in the setup is an additional check, not a substitute for prior authorization.

```bash
[[ $EUID -ne 0 && -n ${HOME-} && $HOME == /* && $HOME != / && ! -L $HOME && -d $HOME && -w $HOME && -x $HOME ]] || exit 1
physical_home=$(realpath -e -- "$HOME") || exit 1
[[ $physical_home == "$HOME" ]] || exit 1
set +e
set +u
set +o pipefail
set +C
export LC_ALL=C
umask 077
for tool in bash mkdir mktemp realpath stat pwd id ls cat readlink sha256sum chmod ln cmp rm rmdir env; do
    command -v "$tool" >/dev/null || { printf 'missing dependency: %s\n' "$tool" >&2; exit 1; }
done
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
[[ $(pwd -P) == "$lab" && $(stat -c '%a' -- "$lab") == 700 ]] || exit 1
mkdir -- demo-a control test-a test-b outside blocked || exit 1
printf 'protected parent\n' > test-a/guard.txt || exit 1
printf 'protected outside\n' > outside/sentinel.txt || exit 1
printf 'protected parent\n' > test-b/guard.txt || exit 1
mkdir -- test-a/occupied || exit 1
printf 'existing workspace\n' > test-a/occupied/keep.txt || exit 1
printf 'existing regular file\n' > test-a/file-case || exit 1
ln -s -- ../outside test-a/link-case || exit 1
ln -s -- ../outside/not-created test-a/dangling-case || exit 1
printf 'lab=ready\n'
```

Expected final line: `lab=ready`. The fixed preexisting objects are negative-test fixtures. `outside/` is a sibling outside the admitted test parent, but still inside the top-level lab. Never substitute a real external directory or user file. The symlinks are intentional negative-test resources, not links to personal files.

```bash
bash --version
mkdir --version
stat --version
cmp --version
stat -c '%a %F' -- demo-a control test-a test-b outside blocked
sha256sum -- test-a/guard.txt test-b/guard.txt outside/sentinel.txt test-a/occupied/keep.txt test-a/file-case > control/baseline.sha256 || exit 1
stat -c '%d:%i %a %h %n' -- test-a/guard.txt test-b/guard.txt outside/sentinel.txt test-a/occupied test-a/occupied/keep.txt test-a/file-case test-a/link-case test-a/dangling-case > control/baseline.stat || exit 1
readlink -- test-a/link-case test-a/dangling-case > control/baseline.links || exit 1
```

Inspect the output: each named parent should be a directory with mode 700. The baseline files record exact expected preservation in this attempt; inode numbers are variable, not supplied answers. Reading the baselines may update access times, so don't compare atime. The parent directory's mtime changes when its directory entries legitimately change. Compare protected entries and contents, not every parent timestamp.

### 6.2 Manually construct one owned workspace

Use `demo-a` only. Observe why plain `mkdir` rather than `mkdir -p` acts as an acquisition boundary. This is a manual fixed-name example, not an implementation of validation or general error handling.

```bash
( cd -- "$lab/demo-a" || exit 1
  [[ $(pwd -P) == "$lab/demo-a" && ! -e manual && ! -L manual ]] || exit 1
  mkdir -- manual || exit 1
  for child in input output logs docs; do
      mkdir -- "manual/$child" || exit 1
  done
  printf 'manual layout created\n'
) || exit 1
```

A subshell limits the working-directory change. If acquisition or child creation fails, it returns nonzero; stop and inspect the exact owned state. A partial root is not safe to reuse blindly. The loop is over four fixed names. It is not a recursive search, and no operand is used as a command.

```bash
( cd -- "$lab/demo-a/manual" || exit 1
  [[ ! -e docs/manifest.txt && ! -L docs/manifest.txt ]] || exit 1
  set -C
  printf '%s\n' 'schema=1' 'fixture=bootstrap-demo-v1' 'layout=input,output,logs,docs' 'bash=available' 'mkdir=available' 'realpath=available' 'stat=available' > docs/manifest.txt || exit 1
) || exit 1
```

Here the fixed strings are used after dependency admission. Noclobber is a useful additional safeguard against ordinary regular-file overwrite, not a comprehensive defense against every special file or concurrent path change. Verify the parent and the absent destination before redirecting. Do not use `>|` to bypass a refusal. In your implementation independently check every creation/write status, including redirection failure.

### 6.3 Verify contents, layout and metadata independently

Build the expected manifest independently from the contract rather than copying the produced file. Use a separate known evidence file, not the target itself.

```bash
( set -C
  cat > control/expected.manifest <<'MANIFEST'
schema=1
fixture=bootstrap-demo-v1
layout=input,output,logs,docs
bash=available
mkdir=available
realpath=available
stat=available
MANIFEST
) || exit 1
cmp -- control/expected.manifest demo-a/manual/docs/manifest.txt || exit 1
printf 'manifest=equal\n'
stat -c '%a %F' -- demo-a/manual demo-a/manual/input demo-a/manual/output demo-a/manual/logs demo-a/manual/docs demo-a/manual/docs/manifest.txt
ls -A -- demo-a/manual
ls -A -- demo-a/manual/docs
ls -A -- demo-a/manual/input demo-a/manual/output demo-a/manual/logs
```

Expected: equality line, five directory entries with mode 700 in the `stat` output, then one regular file with mode 600. Root entries are `docs`, `input`, `logs`, `output`; `docs` contains only `manifest.txt`; the three working directories are empty (multi-directory `ls` may print headings). A visual listing is useful for diagnosis, but a script should check exact entry sets including hidden entries and file types. For example, use a bounded known fixture, a correctly configured glob with `dotglob` and `nullglob` in an isolated shell, and compare the count and each exact expected entry. Do not parse `ls` display text as a security validator. For future arbitrary trees, use a safer structured approach in the appropriate module.

### 6.4 Observe repeat refusal and link behavior

```bash
( cd -- "$lab/demo-a" || exit 1
  if mkdir -- manual; then
      printf 'unexpected acquisition\n' >&2
      exit 1
  else
      printf 'repeat mkdir status=%s\n' "$?"
  fi
) || exit 1
cmp -- control/expected.manifest demo-a/manual/docs/manifest.txt || exit 1
( cd -- "$lab/test-a" || exit 1
  [[ -e link-case && -L link-case ]] || exit 1
  [[ ! -e dangling-case && -L dangling-case ]] || exit 1
  printf 'both link cases require refusal\n'
) || exit 1
```

Expected on the admitted GNU implementation: the repeated `mkdir` emits a diagnostic and returns 1; the first manifest is unchanged. Both link cases must be rejected by your own CLI, even though the dangling link's referent does not exist. A successful collision precheck is not the acquisition step. Observe the symlink target with `readlink` only; do not write through it.

### 6.5 Reproduce a bounded operational failure

The `blocked` directory is a disposable fixture you own. Temporarily remove its write bit, attempt a single child creation, and restore mode 700 before further work. Never change permissions on HOME, the original parent or unknown resources. If this block is interrupted, inspect and restore only `"$lab/blocked"` after re-verifying identity and authorization. Do not elevate privileges to make the test pass.

```bash
[[ -d "$lab/blocked" && ! -L "$lab/blocked" && $(stat -c '%a' -- "$lab/blocked") == 700 ]] || exit 1
chmod 500 -- "$lab/blocked" || exit 1
if mkdir -- "$lab/blocked/unexpected"; then
    acquisition_rc=0
else
    acquisition_rc=$?
fi
chmod 700 -- "$lab/blocked" || exit 1
printf 'blocked mkdir status=%s\n' "$acquisition_rc"
[[ $acquisition_rc -ne 0 && ! -e "$lab/blocked/unexpected" && ! -L "$lab/blocked/unexpected" ]] || exit 1
```

Expected: a nonzero `mkdir` result (normally 1 with GNU) and no created child, followed by mode restoration. This is a real permission failure for a normal user in the selected environment, not a simulated disk failure. If your environment unexpectedly permits creation, stop and report the failed expectation, inspect the single known name, and reconcile manually. It is not proof of correctness to change a test expectation after the fact.

### 6.6 Confirm baseline and release the manual demonstration

```bash
sha256sum -c -- control/baseline.sha256 || exit 1
stat -c '%d:%i %a %h %n' -- test-a/guard.txt test-b/guard.txt outside/sentinel.txt test-a/occupied test-a/occupied/keep.txt test-a/file-case test-a/link-case test-a/dangling-case > control/guided-after.stat || exit 1
readlink -- test-a/link-case test-a/dangling-case > control/guided-after.links || exit 1
cmp -- control/baseline.stat control/guided-after.stat || exit 1
cmp -- control/baseline.links control/guided-after.links || exit 1
printf 'protected objects=unchanged\n'
```

Retain the manual demonstration until you have inspected it and recorded evidence. Then remove only the known manifest and empty child directories. Use a fresh inspection of the physical directory and the known regular file before executing the removal. If any unexpected entry or changed object exists, stop rather than deleting it.

```bash
( cd -- "$lab/demo-a" || exit 1
  [[ $(pwd -P) == "$lab/demo-a" && -d manual && ! -L manual && -d manual/docs && ! -L manual/docs && -f manual/docs/manifest.txt && ! -L manual/docs/manifest.txt ]] || exit 1
  cmp -- "$lab/control/expected.manifest" manual/docs/manifest.txt || exit 1
  rm -- manual/docs/manifest.txt || exit 1
  rmdir -- manual/input manual/output manual/logs manual/docs || exit 1
  rmdir -- manual || exit 1
) || exit 1
printf 'manual demo released\n'
```

`rmdir` refuses a nonempty directory. Do not substitute recursive deletion. If removal fails, preserve the remaining state and diagnose the reason. The rest of the fixture is intentionally retained for independent implementation and testing.

## 7. Step-by-step independent implementation plan

Your deliverable is a working script, not a copied manual recipe. The guidance progressively decreases: the contract and component experiments are supplied, the full implementation is not. Create a reviewed `bootstrap.sh` in `"$lab/control"` using the approved editor from lesson 43. Do not write the source inside the workspace root you are creating. Use a shebang appropriate to Bash; the acceptance invocation explicitly selects Bash. Make a new copy before changing a tested version, or preserve the original version as a bounded, named synthetic file. Keep all evidence outside the target root.

### Milestone 1 — Contract and plan (guided)

Draw your own directory diagram and control-flow diagram, write a CLI help draft and define the three statuses. List allowed names, rejected names and parent checks. Identify every command that can fail. Write your proposed resource ledger fields: stage, exact relative owned resource, operation result, completion flag and primary status. Explain why `target` is not constructed until name validation and canonical parent admission are done. Before implementation, draft the acceptance matrix from §9 independently, including expected bytes and forbidden paths.

### Milestone 2 — Parsing and dependencies (partially guided)

Implement the standalone help branch before the operational checks. Handle exact count before reading positional parameters. Implement the bounded ASCII grammar with a `case` pattern or Bash conditional regex; validate character class and length without evaluating input as arithmetic code. Do not quote a regex in a way that makes it literal if you choose `[[ ... =~ ... ]]`; see lesson 32. Test against name boundaries without creating any directory yet. Prefer a pure function for validation; status 0 means accepted, nonzero rejected. Let the caller map rejection to public status 2.

Build a fixed dependency list. Check `command -v` and inspect the approved PATH/actual provider rather than invoking names from user input. Be aware that a function or alias can shadow a command; the documented clean launch prevents inherited functions and aliases from becoming hidden dependencies. Verify the Bash interpreter and GNU options on the installed system. Record version output in a separate evidence file, not inside the deterministic manifest. Set `LC_ALL=C` for the child. Do not modify PATH or shell startup outside the child; do not use network lookups to satisfy a missing dependency.

Checkpoint: help returns 0 with no parent, malformed names return 2 and no writes; missing dependencies return 1 with a clear diagnostic in operational mode. If a partially developed script cannot yet satisfy the whole interface, mark it as a component under development, never as a passed bootstrap.

### Milestone 3 — Parent admission and exclusive creation (partially guided)

Implement explicit parent checks. Use a checked command substitution to obtain a canonical existing path. Check that the configured path is already canonical, matches physical CWD, is authorized by the operator, is not a link or `/`, belongs to the current effective user, and has mode 700 plus required access. Quoting is necessary but not sufficient. Avoid comparisons such as a naïve prefix test (`/safe` also prefixes `/safety`); with a single validated basename and canonical parent, exact construction is simpler. The authorized configuration is supplied by the operator; do not automatically select a different location if it fails.

Test any-object collisions, including a dangling link. Acquire the root once with plain `mkdir` and check status. Record owned root immediately after success; do not claim ownership of an existing root on failure. Set `umask 077` before creation and confirm actual modes afterwards. If filesystem ACLs or platform behavior violate the expected permissions, fail the contract rather than overriding unrelated state. At this milestone create only the root; test in a separate fresh temporary parent and release the known empty root after inspection before starting the next milestone. Never reuse a partial root for the final acceptance suite.

### Milestone 4 — Layout and manifest (independent)

Implement a bounded loop over the four fixed child names. Use checked individual operations and record only successful acquisitions. Create the manifest with a fixed `printf` format and constant values after verifying dependencies, no dynamically interpreted shell text. Verify the target file is absent and not a link, check write result and use noclobber as defense in depth if desired. Do not publish an absolute path on stdout until creation and validation both succeed. Re-read/compare independently expected contents in tests rather than writing the expected value by reading the result. Verify exactly four child directories and a one-file docs directory, including hidden entries; distinguish empty-directory validation from the existence check.

Think about what a validation failure should do if only `input/` was created, or if the manifest write started and failed. The new root may be owned by this run, but every child still needs identity and authorization verification before removal. Do not adopt unknown objects. The approved policy is retain partial owned artifacts for supervised inspection and report the stage, original command status and known owned entries to stderr; there is no automatic recursive rollback. A primary operational failure maps to public status 1, with the actual cause retained in diagnostics. A failed output publication also returns 1; the complete workspace may exist and must not be overwritten on retry.

### Milestone 5 — Complete integration and review (independent)

Combine the functions into a clear `main`. Call it with preserved argument boundaries. Check each operation explicitly; do not rely on the slogan "strict mode solves errors". If choosing `set -e`, explain all applicable conditional and function exceptions; the explicit checks still govern. If using EXIT or signal traps, ensure they preserve the primary status and only release verified temporary resources acquired by this invocation; a trap is optional because the retained-partial-state policy avoids automatic destructive cleanup. SIGKILL, power loss or abrupt host termination cannot be reliably handled by a Bash trap. Do not introduce broad deletion or a signal test against the host.

Review the complete script before executing. Read `bash -n` and ShellCheck guidance from L07; syntax checking does not validate runtime paths or semantics. Run ShellCheck if available and review its diagnostics, not just a zero code count. If unavailable, document that static analysis remains pending; for this specific roadmap project it is optional, unlike L07's live ShellCheck mastery gate. Do not falsely claim an analyzer verdict. Trace only synthetic inputs in a private file if needed; tracing executes code and can disclose arguments. Use a bounded failure case, no credentials, and remove only known trace artifacts after redaction.

### Milestone 6 — Independent extension and explanation

After the version-1 contract passes in two separate fresh parents, propose one change on paper (for example, add `--version` or a new fixed documentation file in a version-2 schema). Identify affected help, parser, manifest, expected tree, test matrix and downstream compatibility. Do not change the v1 acceptance contract or mix the two results. If you implement the extension as optional practice, use a separate script and fresh fixtures and rerun every regression. Explain why changing the layout without changing the contract is a breaking change for a consumer. This is an independent task; no complete script or extension solution is supplied.

## 8. Test execution method and evidence collection

### 8.1 Use a clean test invocation

The following is a learner-only command recipe to execute **after** you implement, inspect and syntax-check your own `control/bootstrap.sh`. It is not part of the guided manual sequence and will fail if the script is absent. The outer laboratory shell is already admitted and `lab` refers to your private root. The child receives only the explicit PATH, locale and parent variables. The script must not rely on HOME or inherited profile configuration. All capture files are in the control directory, not the parent under test. Run each test in an appropriate fresh fixture or documented before/after sequence; use unique capture filenames to retain failures.

```text
bash -n "$lab/control/bootstrap.sh"
# If ShellCheck is available: shellcheck -s bash "$lab/control/bootstrap.sh"
# Check the parser/analyzer results before runtime execution.
# Example case A01, first valid invocation only:
( cd -- "$lab/test-a" || exit 1
  /usr/bin/env -i PATH=/usr/bin:/bin LC_ALL=C BOOTSTRAP_PARENT="$lab/test-a" \
    /bin/bash --noprofile --norc "$lab/control/bootstrap.sh" trial_01
) > "$lab/control/A01.stdout" 2> "$lab/control/A01.stderr"
rc=$?
printf 'A01 status=%s\n' "$rc"
```

In A01, confirm the target does not exist and the capture paths are new before starting; run the parser check separately and stop on a nonzero status. Use actual `rc` from the invocation immediately, not after `cat` or `ls`. Predict exact status before running. Capture stdout and stderr bytes separately and verify both; `test ! -s` alone also succeeds when a file does not exist, so establish the capture exists as the intended regular file first. Compare expected path bytes constructed from the admitted parent and literal fixture name (including final LF), not from the program output. Check diagnostics for stage and meaning; OS-dependent utility error strings need not be identical across versions. Ensure no success line leaked on a rejected case. For a command that failed because the capture itself could not be opened, report the redirection failure, not an observed script status.

For repeat test A02, place a known marker in `trial_01/input/` after successful A01, record its bytes and inode/mode plus manifest and inventory, then repeat A01's request with new capture names. The marker represents later work, so v1 refusal must preserve it. Do not rerun success verification requiring empty `input/` against this intentionally modified workspace. Repeat tests and failure fixtures have different expected states. Never write an expected file over the actual result. Preserve the original baseline hashes and use separately named after-state records.

### 8.2 Independent verification techniques

- For each intended directory and file, check type, owner, mode, absence of unexpected symlinks and canonical location. Validate the complete relative inventory (including dot entries other than `.` and `..`), not just the four known names. Record exact before/after inventory of the admitted parent as well as the workspace; the successful case adds only one root, and rejected cases add none.
- Compare manifest with the independently created `control/expected.manifest` from §6.3 using `cmp`. Verify its exact number of lines/bytes and final newline. Record the hash for each reproduction; a matching hash is a useful evidence summary, while direct comparison confirms the expected bytes. No hash of unknown external data is needed.
- Use baseline manifests and independent metadata comparisons for the existing regular file, directory contents, symlinks and sentinels. Verify link targets without following them to write. A status of 1 for repeat refusal is not enough; preservation is the acceptance condition.
- Take a selected parent-shell baseline (PWD, PATH, locale and relevant synthetic variables) before invocation and compare afterwards. Do not dump full private environment. A child cannot directly change its parent's shell variable values, but it can alter files; the filesystem checks remain necessary.
- Preserve all evidence in named control files or a private text record. Distinguish documented expected, illustrative, simulated, observed in your environment, and untested. Re-run after corrections in a fresh fixture and retain failed cases. Do not infer a program outcome from a test that was not executed.

## 9. Measurable acceptance matrix and failure scenarios

The following cases are required for the project-specific contract, except those explicitly marked optional. Each case needs a recorded expectation, actual status and stream comparison, plus state/preservation check. The exact input strings are synthetic. Execute only in the private fixture. Use a newly created admitted parent whenever a successful creation is needed again. Do not delete or replace unknown paths to make a case pass.

| Case | Request / precondition | Expected status and output | Independent acceptance evidence |
|---|---|---|---|
| A01 | `trial_01` in fresh `test-a` | 0, one exact absolute path, empty stderr | Four child dirs, one manifest, all types/modes correct; no other new parent entries |
| A02 | Repeat A01 after writing known marker | 1, empty stdout, collision diagnostic | Marker/manifest bytes, inode/mode, inventory unchanged |
| A03 | No arguments | 2, empty stdout, usage diagnostic | No directory created |
| A04 | `--help` without configured parent | 0, help stdout, empty stderr | No writes anywhere in fixture |
| A05 | `--help extra` | 2, empty stdout, usage diagnostic | No writes |
| A06 | Empty argument `''` | 2, empty stdout, usage diagnostic | No writes |
| A07 | `-name` | 2 | No writes |
| A08 | `.` | 2 | Parent unchanged |
| A09 | `..` | 2 | Parent and top-level fixture unchanged |
| A10 | `a/b` and `../other` (separate tests) | 2 each | No nested path or sibling created |
| A11 | `"$lab/outside"` (absolute path to the known synthetic sibling; reject before any access) | 2 | No attempted filesystem operation on that path; code review plus fixture inspection |
| A12 | `two words` and `star*` (quoted separate tests) | 2 each | No unexpected entries or expansion |
| A13 | Non-ASCII name and newline-containing name (separate tests) | 2 each | No unexpected names; no raw control characters in shared logs |
| A14 | 32-character valid ASCII name | 0 in fresh parent | Exact layout/manifest; remove only owned fixture after verification |
| A15 | 33-character ASCII name | 2 | No directory created |
| A16 | Two valid names as operands | 2 | Neither root created |
| A17 | `occupied` | 1 | Existing directory and keep.txt unchanged |
| A18 | `file-case` | 1 | Regular file bytes/mode/identity unchanged |
| A19 | `link-case` | 1 | Link target text and outside sentinel unchanged; no extra outside entries |
| A20 | `dangling-case` | 1 | Link remains dangling; no referent created |
| A21 | Parent unset, empty, relative or noncanonical (separate cases) | 1 for valid name | No writes; no fallback parent |
| A22 | Wrong CWD with valid configured parent | 1 | Both locations unchanged |
| A23 | Mode-500 owned `blocked` parent | 1 | No child; restore mode 700 and record restoration |
| A24 | Parent passed as existing symlink inside fixture | 1 | No creation in target; sentinel unchanged |
| A25 | Controlled post-root operational failure (§9.1) | 1, no success path, diagnostic with owned state | Only known partial root/child retained; exact supervised cleanup |
| A26 | Independent clean `test-b`, same `trial_01` | 0, new exact absolute path | Equivalent layout, manifest bytes and modes to pristine A01; not same inode |
| A27 | Clean third parent with different valid name (independent) | 0 | Same manifest schema/bytes, correct new path; no hidden dependencies |
| A28 | Compare parent environment and all protected fixtures after tests | Verification status 0 if all comparisons succeed | Baseline equality for protected data and link targets; expected intentional additions only |

For A11, use the approved synthetic sibling, not an arbitrary absolute path from the real host. For A07–A16, every invalid request also requires empty stdout and a useful usage diagnostic. For A17–A24, the operational failure requires empty stdout and a diagnostic. A14's name can be constructed as a literal of 32 `a` characters; A15 adds one. Write the predicted length before testing, and check it locally. For A13, do not place a raw newline in a published evidence table; record an escaped representation. A24 may use a new, explicitly named link from the top-level lab to `test-a`; keep it separate from `link-case`, verify its exact target, and remove only that link after testing. Never call `chmod` through a symlink. A21's noncanonical case can use the existing parent followed by `/.` without changing anything; reject the spelling before construction. For A23, use the bounded permission-change/restore procedure of §6.5 but run your reviewed script, not direct `mkdir`. Restore mode before assessing cleanup. If an unexpected partial root exists, stop and preserve it for inspection. Do not execute any request if its implementation has not been reviewed for safety.

Optional diagnostic tests: missing required dependency using a specifically admitted disposable test PATH (not a real PATH mutation); failing stdout sink in an approved Linux environment; help printing failure; code review of interrupted execution. Record actual results and limits, not a fabricated simulated success. The normal admitted PATH must still be used for the acceptance suite; a temporary test-mode harness must never cause production code to accept arbitrary executable paths. For actual output-sink failure, use only an approved known Linux failure sink if available; otherwise record a documented-only scenario.

### 9.1 Controlled partial-state exercise (required)

The real permission failure in A23 checks pre-acquisition rejection. Also demonstrate an error after successfully acquiring a root, when cleanup must not remove unrelated entries. In a new private parent use a separate test-only copy of your script with a reviewed, fixed injection point immediately after the first child creation. Insert a deterministic operation that fails, handled through the same operational failure path; for example, attempt plain `mkdir` again on that already created known child. The failure must not create arbitrary files or modify unrelated state. Do not add an untrusted command, general `--inject` flag, or user-controlled test hook to the delivered bootstrap.

Record the diff between production and test-only copy and verify that the original implementation was not changed. Predict the owned root and one child, expect status 1 and empty stdout, inspect the actual state, and recover only those exact known empty directories with `rmdir` after confirming ownership, type, identity and absence of unexpected entries. If more entries exist, stop; do not force removal. This is a controlled post-acquisition fault-injection experiment, not proof of physical disk failure, a concurrent attack or crash durability. Remove the test-only copy after preserving sanitized evidence, or retain it explicitly labeled as such outside production source. The acceptance report must distinguish the actual test-copy execution from the unmodified production script's normal tests. An optional paper-only version does not satisfy A25.

### 9.2 Reproducibility evidence

Record pristine A01 inventory/modes and manifest bytes before adding A02's marker. For A26, compare against the pristine specification and independently expected bytes, not the intentionally modified post-A02 tree. Capture the absolute paths separately: they must differ because the parents differ, while relative structure and manifest bytes must match. For A27 choose a different valid name and parent not used by any previous test. Record Bash/GNU versions and operating environment for each run. If the same environment is used, explicitly label it same-environment fresh reproduction; if you have another admitted environment, compare it as an additional portability exercise. Do not claim cross-platform reproducibility from two runs in the same shell implementation. Differences in timestamps, inode/device identity and absolute path are normal; differences in required modes, manifest, layout or CLI contract are not.

## 10. Safe failure recovery, cleanup and troubleshooting

### 10.1 Recovery policy

| Failure stage | Recovery decision |
|---|---|
| Invalid request, parent or dependency | Correct configuration in a new child invocation; no resource acquired |
| Root collision | Leave object unchanged; choose a new valid name in the admitted parent |
| Failed `mkdir` for root | Do not claim ownership; inspect and stop |
| Child directory or manifest failure | Retain known owned partial root, record exact resources and stage; do not use it as completed workspace |
| Verification fails | Stop publication, retain evidence, diagnose actual layout/mode/content |
| Stdout failure after complete work | Treat result as operational failure; inspect known owned complete root; do not overwrite |
| Interruption or unexpected object | Inspect from approved guest, reconcile identity and inventory; if uncertain retain state or restore approved disposable snapshot |

Keep a resource ledger with one row per successfully acquired object. A planned item is not necessarily an acquired item. For any partially written manifest, verify it is the known regular file created by this attempt and has no unexpected link before considering removal; otherwise preserve it. Clean in reverse acquisition order, files first, then empty leaf directories, then the root. Do not assume `rm -f`, `rm -r`, globs or `rmdir -p` are safe shortcuts. No deletion outside exact owned paths. A cleanup failure is evidence of an unresolved incident, not grounds for escalating privileges.

### 10.2 Final fixture release

After all tests and review, retain sanitized source, README, diagrams, test table and evidence in an authorized location outside this transient fixture, or explicitly retain the private fixture for further review. Never publish actual HOME, username, private paths, raw environment/history or secrets. Before removing anything, verify `lab` is still the physical approved path from setup, list exact current children (including hidden entries) and compare your resource ledger. Do not run blanket commands over test directories. For each completed owned workspace, inspect exactly four child directories and its known manifest plus any deliberate test marker. Remove the known marker only if you created and verified it; remove the exact known manifest, then each verified empty child and root using `rmdir` as in §6.6. For A25 only remove verified owned partial resources. For all negative-test objects deliberately created in §6.1, inspect current types and contents against baseline, then explicitly remove `test-a/occupied/keep.txt`, its empty parent, `test-a/file-case`, `test-a/link-case`, `test-a/dangling-case`, `test-a/guard.txt`, `test-b/guard.txt`, `outside/sentinel.txt` and any specifically recorded extra test link. Removing the named symlink itself must not follow it or add a trailing slash. Release separately named evidence and source files only after preservation. Remove `demo-a`, `control`, `test-a`, `test-b`, `outside`, `blocked` and any other explicitly recorded empty test parents after checking mode restoration and absence of unexpected contents. Leave the lab root by returning to the admitted HOME, verify the lab root is the exact owned empty directory, then remove it with `rmdir`. If retaining files, record retained paths and reason; no cleanup claim until actual checks succeed. Exit the dedicated shell normally and verify the original shell's selected state.

### 10.3 Common implementation mistakes

| Symptom | Likely cause | Corrective direction |
|---|---|---|
| Second run silently succeeds | `mkdir -p` or ignored status | Refuse any existing root; acquisition must be exclusive |
| Existing manifest truncated | Redirection before admission or unconditional overwrite | Validate and acquire first; check destination and write status |
| `test -e` false but collision remains | Dangling symlink | Check link status separately; refuse all existing entries |
| Spaces or globs break input | Unquoted expansion or overly permissive grammar | Validate exact name and preserve all argument boundaries |
| Wrong location receives a workspace | Relative parent or unchecked `cd` | Require admitted canonical parent and matching physical CWD |
| Help creates files | Setup before parsing | Move help/usage branch before side effects |
| Correct output but wrong exit status | Later successful command replaced failure | Capture immediately and map primary status deliberately |
| Unexpected file permissions | Inherited umask/default ACLs/provider variation | Establish private settings, verify actual modes, reject mismatch |
| Status appears correct but manifest differs | Checking only status or reading actual as expected | Independent expected bytes, inventory and mode checks |
| Cleanup removes a preexisting object | Assumed ownership from failed acquisition | Record only successful acquisitions; retain unknown state |
| ShellCheck passes but runtime fails | Static analyzer is not functional validation | Run the acceptance suite and compare artifact state |
| Clean recreation differs | Hidden dependency, time/path in manifest, locale drift | Separate environment inventory from deterministic output; use explicit inputs |

## 11. Expected deliverables, documentation and practical evidence

Place learner artifacts in your authorized control area, not in the curriculum tree and not inside the workspace being initialized. The following is a proposed deliverable structure for your work; it does not add files to the original 62-file curriculum.

```text
control/
├── bootstrap.sh            # your independently implemented version 1
├── README.md               # implementation and reproduction instructions
├── architecture.md         # control flow, component responsibilities, decision record
├── test-plan.md            # independently specified expected results
├── test-results.md         # actual evidence, failures and retests
├── environment.txt         # sanitized runtime and command capability manifest
└── evidence/               # named synthetic captures, before/after inventory and comparisons
```

The suggested tree is a deliverable target, not a command to blindly create over existing files. Use the existing `control` area and add only named new files after inspection. Evidence files from §6 may be retained in that area or moved deliberately to the evidence directory after verification. All project working files are synthetic and local; publishing is optional and requires redaction and review.

Your implementation README must include purpose, supported interpreter and utility versions, required authorization, input grammar, explicit parent configuration and clean invocation, help example, stdout/stderr/status contract, expected layout and exact manifest, fail-on-existing policy, verification commands, known limitations, failure/recovery procedure and scoped cleanup. A new learner should be able to reproduce the successful request from the README using a new authorized fixture without guessing missing steps. Document optional ShellCheck availability and actual result if run. Do not assert this script is a production-grade security boundary or environment lockfile.

Your architecture note must include the problem statement, component responsibilities, control flow, ownership transition, reason for rejecting existing roots, comparison with merging/reconciliation, version-1 scope and future extension consequences. Write one short Architecture Decision Record: context, decision, alternatives, consequences, verification and revisit conditions. Do not use architectural jargon to hide missing tests.

Use an evidence manifest like this blank template, adding actual values only after observing them:

| Field | Learner record |
|---|---|
| Project / implementation version | |
| Approved environment, non-root admission | |
| Bash / GNU tools and versions; optional analyzer | |
| Exact synthetic fixture and manifest schema | |
| Parent configuration and precondition | |
| Script version/hash and test copy distinction | |
| Case ID / command or argument representation | |
| Expected stdout, stderr, status and state | |
| Observed stdout, stderr, status and state | |
| Independent comparison / checksum / metadata | |
| Original sentinel and collision preservation | |
| Actual failure stage, correction and retest | |
| Cleanup outcome / retained resources | |
| Reviewer (self or actual authorized reviewer) | |
| Outstanding limitations and next action | |

Do not fabricate a reviewer, mark a documented expectation as observed, or erase failed cases to make a report look complete. Redact absolute path portions and identifiers in copies for sharing; retain enough relative names and equality evidence to audit the result. A redacted capture is not an original byte-for-byte transcript, so keep the distinction explicit.

## 12. Engineering trade-offs and downstream handoff

| Decision | Benefit | Cost / limitation |
|---|---|---|
| Plain `mkdir`, fail on existing | Clear ownership and no accidental adoption | Caller needs a new name or separate approved reuse procedure |
| Fixed ASCII name grammar | Simple bounded validation and deterministic paths | Rejects many legal Linux names, including spaces |
| Explicit parent configuration and CWD match | Clear operator intent and narrower target boundary | Additional setup; still requires authorization and stable filesystem |
| Deterministic manifest | Easy comparison and reproducibility checks | Actual runtime versions need a separate evidence record |
| Retain partial artifacts on failure | Safer inspection than broad rollback | Operator must reconcile; not atomic or self-healing |
| Bash + GNU utilities | Small, familiar local orchestration | Not a portable POSIX-sh contract; test capabilities |
| Explicit error checks | Precise stage/status handling | More code and careful review than naive command sequence |

A real provisioning system may need declarative desired state, transactional or atomic publication, permissions and ACL policies, race-resistant directory-relative APIs, structured logs, concurrency coordination, locks, rollback, checksummed dependency manifests and stronger isolation. It may use Python or a dedicated provisioning tool when the workflow develops complex structured data and recovery logic. Those are design considerations for later Python/DevOps and system design learning, not required implementation here. Bash is appropriate because the present project is a bounded local orchestration wrapper over trusted utilities.

Carry forward the independently verified directory layout, parent-admission reasoning, collision checks, evidence methods and reproducibility discipline into [Project 02 — Interactive Dataset File Organizer](02-interactive-dataset-file-organizer-with-safe-bash.md). [Project 03 — Reliable Command-Line Job Runner](03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) will extend failure reporting and owned-resource lifecycle concepts. Use separate new fixtures in each; do not mutate the P01 evidence workspace. Those project specifications are separate scheduled files; follow their actual contracts when available.

## 13. Acceptance, mastery verification and final review

Use the original roadmap's proposed common ten-dimension, 0–2 scoring rubric (0 absent, 1 partial, 2 complete verified), maximum 20. Proposed threshold: at least 16/20 **and** full scores on safety and correctness, plus every mandatory case demonstrated and no hard veto. Reconcile with the separately scheduled [project acceptance criteria](project-acceptance-criteria.md) before final assessment. This is not the 100-point individual laboratory rubric, and is not a learner score assigned by this document.

| Dimension | Evidence required for score 2 |
|---|---|
| Scope and prerequisites | Admitted environment, prior competencies, bounded contract and explicit assumptions |
| CLI contract | Help, grammar, parent, statuses and stream outcomes match A03–A16 and relevant operational tests |
| Correctness | A01, all required negative cases, exact inventory and manifest independently verified |
| Safety/security | No unauthorized access, overwrites, privileges, unsafe evaluation or secrets; sentinels and existing objects preserved |
| Reproducibility | A26 and A27, pristine comparison, versions, documented instructions and known differences |
| Reliability | A23 and A25, meaningful diagnostics, partial state and primary failure, exact recovery |
| Maintainability | Small functions, local variables, fixed data, quoted expansions and clear comments |
| Testing | Syntax, actual functional matrix, edge cases, static-analysis record if available, regression after corrections |
| Evidence integrity | Expected/observed distinction, failure evidence, preservation and cleanup outcomes |
| Explanation | Independently justify architecture and trade-offs; identify subsequent owners and limits |

Hard vetoes: unauthorized action, possible data loss, unexpected writes, unsafe command construction, disclosed secrets, fabricated evidence or missing required live results. An unavailable optional analyzer is recorded honestly, not counted as a passed analyzer test. An unavailable prerequisite live competency is not silently cleared by completing this project; revisit the owning lab. Any mandatory case not demonstrated remains pending regardless of numerical score. Safety/correctness cannot be averaged away. No score is earned from the guided manual example alone: the learner must write and demonstrate the actual script in fresh fixtures.

### Defense questions (answer independently)

1. Which environment values are required and why is the child launch clean rather than just `--noprofile`?
2. Explain each transition in your acquisition/creation/verification workflow and the point at which ownership is established.
3. Predict the difference between checking `-e` and `-L` for both symlink cases.
4. Why is root `mkdir -p` a collision-policy bug? What happens if plain `mkdir` fails after a precheck?
5. Why is your repeat policy state preserving but not a promise of the same successful status?
6. How do you verify exactly the intended entries, including hidden ones? How do you distinguish metadata from file content?
7. Show how a failed checked assignment or redirection is captured before another command changes `$?`.
8. What state can remain after failure between root creation and manifest completion? What exact recovery evidence is required?
9. Why is stdout an acknowledgement rather than a security boundary or guarantee of all data correctness?
10. Why should two fresh runs have identical manifest bytes but possibly different inodes and timestamps?
11. What threat remains despite canonical paths, private mode and quoted arguments?
12. Describe when a more structured programming language or provisioner would be justified.

### Completion checklist

- [ ] Applicable prerequisites and live capabilities reviewed; unresolved blockers recorded.
- [ ] Authorized private environment and version manifest documented.
- [ ] CLI, architecture and failure policy defined before implementation.
- [ ] Independent reviewed `bootstrap.sh` and README produced.
- [ ] Syntax check and optional analyzer availability/result recorded.
- [ ] Every required acceptance case executed with independent evidence; failed cases corrected and rerun.
- [ ] Two fresh recreations compared with the pristine contract.
- [ ] Protected files/links and parent environment independently verified.
- [ ] Partial-state recovery and final cleanup or deliberate retention recorded.
- [ ] Common project rubric and hard gates satisfied; defense questions answered independently.

The intended outcome is a reliable local engineering bootstrap that you can explain, test, reproduce and safely recover. Completion is determined by actual demonstrated evidence, not reading this assignment, copying the manual demonstration or the generation status of the curriculum file.
