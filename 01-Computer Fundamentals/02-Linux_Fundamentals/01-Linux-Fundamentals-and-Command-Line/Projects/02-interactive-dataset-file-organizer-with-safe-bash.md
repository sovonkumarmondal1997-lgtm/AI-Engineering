# Project 02 — Interactive Dataset File Organizer with Safe Bash

**Module:** Linux Fundamentals and Command Line · **Project:** P02 · **Level:** foundational to intermediate

**Estimated active work:** planning 45–75 minutes; guided components 90–140 minutes; independent implementation 150–240 minutes; verification and defense 45–75 minutes (330–530 minutes total). Allow extra time for remediation and missing tools. This is a project specification and guided component workbook, not a completed solution. You write `organize.sh`, its tests and documentation yourself.

## 1. Overview, problem statement and learning objectives

An engineer receives a collection of small text files for a local experiment. Some names contain spaces or begin with a hyphen. Other entries are hidden, symbolic links, directories or have the wrong extension. The engineer needs a reproducible subset of the data for a downstream task without accidentally changing the original collection. Copying every matching file without inspecting the selection can select an unintended file; moving data is even riskier because the originals disappear. A successful command status alone cannot demonstrate that the intended files were copied.

Build a small interactive Bash organizer that accepts exact selections, shows a resolved plan, refuses unsafe or ambiguous requests, requires explicit confirmation before creating output, copies only approved files, checks the bytes and records failures. Think of this as a local staging workflow, not a dataset ingestion service. There is no ML training, parsing of CSV/JSON, network request or processing of real data. You are assessing command-line proficiency, control flow, file safety and reliable automation.

By the end, you should independently be able to:

- Explain why quoting, argument boundaries, authorization, existence, file type and canonicalization are different checks.
- Convert an exact interactive choice into an array of validated filenames and maintain an ordered plan without splitting a name on whitespace.
- Implement options, functions, conditions and bounded loops, distinguish EOF from a complete input line, and reject duplicate selections.
- Demonstrate that a preview and a cancelled apply do not modify the workspace; never use a destructive operation to demonstrate a rejected request.
- Create an exclusive output root only after approval; check each copy and independent byte comparison, not merely a prompt response or return status.
- Detect and report partial work; release only a temporary manifest that this invocation acquired; recover retained outputs under supervision.
- Recreate the workflow in a fresh workspace, verify input preservation independently and defend the limits of the design.

A plan is a list of proposed operations. Approval permits those exact operations in the admitted fixture. A plan is not a lock, and confirmation is not authentication. A copy duplicates file contents in another object; a hard link is not an independent copy. This distinction matters when your next experiment modifies a staged artifact.

## 2. Prerequisites and owning curriculum

Complete Project 01 first, including its independent workspace verification. Reuse the fixed private `input/`, `output/`, `logs/` and `docs/` layout from the bootstrap project; do not change Project 01's manifest or its refuse-existing policy. If Project 01 is not yet independently complete, use the guided fixture below to practice components but keep project readiness pending. Complete the owning labs and consult their evidence, not just the reading checklist.

### Theory ownership and application

| Lesson | Application |
|---|---|
| [07 — pwd ls cd and directory navigation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | Verify physical workspace |
| [08 — absolute relative paths dot dot and home](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md) | Reject traversal and absolute operands |
| [09 — mkdir rmdir touch and mktemp](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private directories and owned temporary manifest |
| [10 — cp mv ln and safe rm](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | Safe copy, links and collision policy |
| [11 — cat tac less more head and tail](../SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md) | Inspect bounded fixtures |
| [12 — file stat readlink and realpath](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Metadata, canonical path and object identity |
| [13 — which type command whereis and path](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | Trusted command resolution |
| [14 — shell expansion globbing and hidden files](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) | Controlled inventory including hidden names |
| [15 — single double quotes escaping and whitespace](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Exact argument boundaries |
| [16 — stdin stdout stderr and file descriptors](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) | Separate streams |
| [17 — redirection append here documents and here strings](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | Finite input and evidence captures |
| [18 — pipes tee and command composition](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md) | Pipeline awareness in test harness |
| [19 — exit status and command chaining and or semicolon](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Immediate status and conditional checks |
| [28 — printf echo read and terminal input](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md) | Literal interactive input and EOF |
| [30 — bash scripts shebang execution and arguments](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md) | Script invocation |
| [31 — bash parameters positional arguments and shift](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md) | Positional parameters and shift |
| [32 — bash test brackets comparisons and exit codes](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md) | Type and size predicates |
| [33 — bash if elif else and case](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md) | Branch and case selection |
| [34 — bash for while until and loop control](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md) | Bounded iteration |
| [35 — bash functions local variables and return status](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md) | Function contracts and local scope |
| [36 — bash indexed and associative arrays](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md) | Ordered arrays and duplicates |
| [37 — bash getopts and script help](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md) | Mode parsing and help |
| [38 — bash set options pipefail and error handling](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) | Explicit failure detection |
| [39 — bash trap cleanup and temporary files](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md) | Owned manifest and primary status |
| [40 — bash debugging bash n bash x and shellcheck](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md) | Syntax, trace, analyzer and regression |
| [41 — safe shell scripting quoting untrusted input and no eval](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md) | Exact allowlist and no eval |
| [42 — portable posix shell vs bash and when to use python](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md) | Bash/GNU scope and alternatives |

### Required prior practical evidence

| Prior work | What you reuse and reverify |
|---|---|
| [L02 — safe file operations in a sandbox](../Labs/02-safe-file-operations-in-a-sandbox.md) | Protected files, link and collision tests, exact release |
| [L03 — stream redirection and exit status experiments](../Labs/03-stream-redirection-and-exit-status-experiments.md) | Separate streams, status and guarded writes |
| [L06 — bash arguments conditions loops and functions lab](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) | Exact argument handling, arrays, bounded loops, test matrix |
| [L07 — shellcheck debugging and cleanup lab](../Labs/07-shellcheck-debugging-and-cleanup-lab.md) | Syntax, static analysis, pipeline/status, cleanup and failure recovery |

Read the [laboratory guide](../Labs/README.md) for admission and evidence practice. Consult the [project guide](README.md) and [common acceptance criteria](project-acceptance-criteria.md) when available; these are scheduled supporting files, not assumed existing documents. Use the [workspace bootstrap project](01-reproducible-engineering-workspace-bootstrap.md) for the parent layout and recovery policy. Do not copy its name validator blindly: this project's permitted source names intentionally include spaces and a leading hyphen.

Entry check: explain the difference between `"$@"` and `$*`; how a dangling link can be present despite `test -e` being false; how `IFS= read -r` preserves spaces and backslashes; why `cp -i` is not proof of a completed copy; how `cmp` distinguishes different data from an operational error; why an EXIT trap must preserve the original status. If any answer is uncertain, revisit the relevant lesson and lab before implementing. If a required live skill is unavailable, keep it pending rather than treating documentation as execution.

## 3. Environment, safety boundary and resource budget

Use a normal-user Ubuntu LTS guest VM, WSL 2 Linux-native filesystem, or approved native Linux/disposable Linux container. Avoid shared mounts, Windows drives, network filesystems, production or customer data, host configuration directories and any path outside the admitted synthetic fixture. All files, including the outside sentinel, are synthetic. The sentinel is outside the workspace being organized but **inside** the privately created top-level laboratory. No administrator privileges, package installations, external services, paid infrastructure or GPU are required.

The supported target is Bash 5.x with GNU utilities and GNU Diffutils on a stable, single-user Linux filesystem, conventional permissions and no unusual default ACLs. Confirm the actual versions; do not claim compatibility solely because another platform provides a command with the same name. Use trusted, inspected `/usr/bin:/bin` as PATH for the clean child; use `LC_ALL=C`, `umask 077`, fixed formats, and no inherited startup files or environment secrets. `env -i` isolates environment variables, not filesystem access. It does not protect you from untrusted code. Use an approved editor to create your script in the separate `control/` directory; never source the script into the parent shell. No `eval`, no dynamically constructed shell code, no executable name from user input, no glob built from a user-supplied pattern, no sourcing user data, no recursive copying or deletion, no real credentials, no unreviewed commands.

| Tool or capability | Responsibility |
|---|---|
| Bash `read`, `printf`, `getopts`, `test`, `case`, arrays and functions | Parse choices, display plan, validate and dispatch |
| GNU `cp`, `mkdir`, `mktemp`, `rm`, `rmdir` | Copy to a newly acquired root, temporary manifest, supervised recovery |
| GNU `stat`, `realpath`, `pwd`, `id`, `readlink`, `ls` | Admission and metadata verification |
| GNU `sha256sum`, GNU Diffutils `cmp` | Independent before/after and destination byte checks |
| GNU `env`, `cat`, `chmod`, `ln`, `head` | Clean launch and bounded synthetic fixture preparation/testing |
| Bash `command -v`, `type`, `help` | Trusted command identification and documentation |
| ShellCheck (when available) | Static analysis; never substitute for actual functional tests |

Inspect `help read`, `help getopts`, `help test`, `help trap`, `cp --help`, `stat --help`, `realpath --help`, `cmp --help`, `mktemp --help`; record the relevant local versions in evidence. Use `type -a` to verify actual executable locations. Missing required tools block dependent operations. If ShellCheck is missing, record the analyzer activity pending, with no invented analyzer result.

**Budget:** at most 20 selections, 1,048,576 bytes per source (1 MiB = 2^20 bytes), up to 20 MiB of copied content, plus a small temporary manifest and evidence. The ordinary fixture is much smaller. An output filesystem may require extra blocks and metadata beyond the payload; this limit is not a free-space guarantee. The boundary tests use at most two small controlled files near 1 MiB and small numbered shards. Never use a real dataset to test limits. Use a finite number of prompts; no retry loop that continues indefinitely on bad input. Require at most 20 accepted names plus one terminating line, and one confirmation line in apply mode. An over-limit or invalid choice fails immediately. An interactive wait for the next line is intentional; tests should feed finite input. For automated tests, use a bounded harness and investigate timeouts. Ordinary Bash `read` is not a hostile binary-input parser: the supported interface is short ASCII text lines with LF terminators. Bash variables cannot hold NUL; `read` can skip NUL bytes. Do not claim arbitrary binary or malicious streaming input is safely supported; do not feed such input. A hardened byte-oriented parser and hostile directory handling belong to later engineering work.

## 4. Functional and non-functional requirements

### 4.1 CLI contract

Your deliverable is `control/organize.sh`. The script is invoked from the physical root of one admitted workspace. The environment variable `ORGANIZER_WORKSPACE` must contain that same absolute canonical path; it is supplied by the trusted caller, never by a selection. No default to HOME or current directory if it is absent. No creation outside this exact workspace. Use `getopts` for short flags, not an external parser. Exactly one of `-p` (preview) or `-a` (apply) is required, with no positional operands; `-h` alone prints usage without workspace admission or modification. `--` after a mode is accepted as end of options only if no operands follow. Reject combined modes, repeated modes, unknown options, help combined with operations and trailing operands with status 2. This restrictive CLI is intentional.

```text
bash organize.sh -h
bash organize.sh -p [--]
bash organize.sh -a [--]
```

The program prints a fixed menu of allowable names (no contents), then reads one exact name per line using `IFS= read -r`. Do not trim or split user input. The exact line `done` ends selection; `cancel` cancels at any selection prompt. Empty selections followed by `done`, blank lines and unknown selections are errors (2). EOF before `done` cancels (3), even if `read` returns a partial final line. A duplicate is an error, not silently skipped. On `-p`, produce the plan after validating all choices and exit 3 (documented intentional no-apply status, not an operational failure). On `-a`, produce the same plan, then ask for confirmation on stderr. Only the complete line `yes` authorizes the plan. Any other answer (including blank, `YES`, `yes `, `no`, `cancel` or EOF) cancels with 3. No output-root creation, temporary file, persistent log or other write before that point. Do not create the temporary manifest during preview. The program never reads or executes arbitrary command text. The test harness may write evidence outside the workspace in `control/`, but that is not a write by the organizer.

| Status | Meaning | Required evidence |
|---:|---|---|
| 0 | Help or completed apply | Help alone, or exactly verified copies and no temporary manifest |
| 1 | Operational failure or destination collision | Stage and original failing status if available; retained owned artifacts reported; no complete-success summary |
| 2 | Invalid CLI usage or invalid selection | Diagnostic, no output writes; rejected value not blindly echoed |
| 3 | Valid preview, cancel or EOF | No output writes, no temporary manifest, no complete-success summary |

Use stderr for prompts, menu, diagnostics and progress (`verified=N`, bounded exact fixture names). Use stdout for deterministic plan records and a final completion record only after every verification and successful manifest cleanup. On help, stdout contains human-readable usage; stderr empty. Example plan, in selection order:

```text
PLAN input/with space.txt -> output/selected/with space.txt
PLAN input/-note.txt -> output/selected/-note.txt
TOTAL 2
```

Use `printf 'PLAN %s -> %s\n' "$src" "$dst"` with the fixed relative paths; never use the input as a format string. The arrow delimiter is unambiguous within this closed allowed-name set. The successful apply appends `COMPLETE 2` and a newline after verification and cleanup. Preview/cancel after plan has only plan records, no `COMPLETE`. Cancel before plan has no stdout. An invalid selection or resource discovered in preflight has no stdout. A failure after the plan can retain plan records and diagnostics, but must never append `COMPLETE`. A final stdout write can itself fail or be partial; check its status, retain the artifact report, and return 1. This is not transactional communication across streams. Capture each stream separately; their merged ordering is not part of the interface.

### 4.2 Exact source and destination model

The admitted workspace has `input/` (only synthetic fixtures), `output/` (initially empty), `logs/` and `docs/`. `control/` and `outside/` are siblings of workspace, not destinations. The only allowed destination root is `output/selected/`, created using checked plain `mkdir` (never `mkdir -p` to acquire an exclusive root). Refuse if that root already exists as **any** object, including a dangling link. Also refuse unexpected preexisting entries in `output/` according to the initial-empty contract; do not delete them. For preview and apply, check the output preconditions before displaying a validated plan. Recheck after confirmation, before acquiring the root, and before each copy; an observed collision is status 1. Check both `-e` and `-L` for presence. `test -e` alone misses a dangling link.

Allowed names (exact, case-sensitive ASCII): `sample.txt`, `with space.txt`, `-note.txt`, `empty.txt` and `part-01.txt` through `part-17.txt`. Only the first four exist in the ordinary fixture. The numbered files are reserved for count-boundary tests. This gives 21 allowed distinct names, so a test can genuinely exceed the 20-file cap without relying on duplicates. An absent allowed name, directory, symlink (including dangling), unreadable source, over-size source or source whose physical pathname differs from the expected path is invalid selection (2) if discovered before approval. If a previously validated source changes or a recheck fails after approval, report operational failure (1). Reject hidden names, invalid extensions, absolute paths, traversal, control characters, wildcard text and any unknown string before constructing a path. A space and leading hyphen are explicitly permitted only in the two named cases. No arbitrary path components, no automatic selection from `ls` output, no recursive discovery. `part-1.txt`, `part-18.txt`, `Sample.txt` and `./sample.txt` are not aliases. A case pattern such as `*.txt` alone is insufficient authorization.

| Ordinary input entry | Bytes / type | Allowed? |
|---|---|---|
| `sample.txt` | `alpha\nbeta\ngamma\n` (17 bytes) | Yes |
| `with space.txt` | `space one\n` (10 bytes) | Yes |
| `-note.txt` | `dash\n` (5 bytes) | Yes |
| `empty.txt` | 0 bytes | Yes |
| `.hidden` | `hidden\n` (7 bytes) | No |
| `bad.csv` | `x,y\n` (4 bytes) | No |
| `linked.txt` | Symlink to `sample.txt` | No |
| `dangling.txt` | Symlink to `not-created.txt` | No |
| `folder.txt/` | Empty directory | No |
| `outside/sentinel.txt` (sibling of workspace) | `outside protected\n` (18 bytes) | Never selected |

Source regular payload = 43 bytes, plus 18-byte sentinel outside the workspace. The ordinary successful selection of the first three names copies 32 bytes. Copy the whole file, not just its first line from Lab 06; empty file copies are legitimate. Byte counts do not mean allocated disk blocks. Names that contain a slash, newline or control character are deliberately outside the supported grammar. A line break is a record separator at the interactive interface; it cannot be part of a single allowed name. Do not accept a multiline string as one operand, and never reconstruct it with command substitution or eval.

### 4.3 Admission, validation and security

Require normal user, approved HOME and trusted commands, a private canonical workspace physically inside the admitted top-level lab (document the caller's explicit authorization), actual CWD equal to `ORGANIZER_WORKSPACE`, owner UID equal to EUID and mode 700 for workspace/input/output. Resolve these paths with checked `realpath -e`; compare exact expected paths, reject links in the admitted components and reject missing or non-directory paths. Check that `input/` is readable/searchable and `output/` writable/searchable. Check source type `-f`, absence of `-L`, readable permission, owner and ordinary mode 600, link count 1 for this fixture, and size from checked `stat -c '%s'` within inclusive limit. Reject special files before reading them. Do not infer safety from extension or permission alone. For each approved source, retain a checked SHA-256 digest and metadata in memory before showing the plan, and compare after confirmation and after copying. Use the independent test harness to verify the complete protected fixture, including nonselected inputs, links and the outside sentinel. Do not create an on-disk baseline during preview. Check canonical source path exactly equals `workspace/input/$name`; do not use a naive prefix match that accepts a sibling such as `input-other`. These checks assume stable authorized storage and no adversarial concurrent process; repeated stat/realpath checks are not atomic authorization. A malicious process could replace an object after validation. Do not claim TOCTOU-safe handling, complete hard-link defense under races, hardened sandboxing or production readiness.

### 4.4 Work and cleanup lifecycle

Create the root only after confirmation and the recheck. Record whether this invocation acquired it. Use exact one-source/one-destination copies with `cp -T -- "$src" "$dst"` in the newly acquired root, refusing any destination existence just before copy. `-T` makes the destination a file operand rather than an implicit directory target on GNU cp; `--` terminates options. Plain `cp` can overwrite an existing target, so the exclusive root and explicit collision checks are essential. Do not rely on `cp -i` or `cp -n` success alone: a skipped copy may be reported differently across versions. Verify actual bytes and type independently, check destination mode 600 and distinct device/inode identity, and count only verified copies. No `cp -l`, no `mv`, no writes to input, no chmod on originals, no follow-link copying, no permission escalation. Confirm final inventory, including hidden entries, using a controlled Bash glob with `nullglob` and `dotglob` in a local scope or explicit checks plus independently enumerated entries. Do not parse `ls` or assume output lines correspond to file count in general.

Use `mktemp` after root acquisition for a small `.plan.XXXXXXXX` file inside the newly acquired root; this is a temporary, owned manifest of exact relative plan records. Register an EXIT cleanup function before acquiring the manifest; initialize ownership state, check acquisition and every write, and release only that exact verified owned path. No broad glob deletion, no guessed path from user input. Check cleanup explicitly before publishing COMPLETE; the EXIT trap is a fallback for controlled exits, not the only verification. If cleanup fails, retain and report the manifest and return 1; avoid retrying endlessly. Preserve the original work-stage diagnostic/status separately from cleanup failure (public operational status 1). Do not delete verified or partially written destination copies automatically; retain for supervised inspection. A copy may have written some bytes even if it returns nonzero. Record the attempted name and distinguish verified copies from merely existing files. Trap cleanup is not guaranteed after SIGKILL, host shutdown or acquisition/registration races. A fresh root is required for retry; no automatic resume or merging.

## 5. Architecture, state transitions and responsibilities

```text
CLI options / help
    -> environment admission (read only)
    -> bounded exact selection collection
    -> validate ALL names and source objects + empty output
    -> build ordered in-memory plan, display
    -> preview/cancel/EOF: no writes, status 3
    -> apply and literal yes: revalidate
    -> acquire exclusive selected/ root
    -> acquire owned temporary manifest, checked writes
    -> copy each planned file, verify bytes and state
    -> verify full inventory and source preservation
    -> release manifest, verify absence
    -> COMPLETE count, status 0

Any invalid request before acquisition -> 2, no writes
Any operational failure -> 1, diagnostics and owned-state ledger
Any acquired manifest -> checked EXIT cleanup fallback
Retained output -> supervised recovery, no recursive delete
```

| Suggested function | Interface and responsibility |
|---|---|
| `usage` | Help and documented statuses; no filesystem mutation |
| `parse_options` | Exactly one valid mode; no operands; return explicit usage status |
| `admit_workspace` | Validate trusted environment and physical path/owner/mode checks |
| `collect_choices` | Bounded `read` loop; exact membership and duplicate rejection; array of names |
| `validate_source` | One name; returns validation result, checked size/path metadata |
| `build_plan` | Ordered validated names and fixed relative destinations; no writes |
| `show_plan` | Emit fixed-format PLAN/TOTAL; check output status |
| `confirm_plan` | One line; accepts only literal yes |
| `acquire_output` | Recheck state, exclusive root acquisition, owned ledger |
| `copy_one` | One approved pair, destination absence, checked copy and independent verification |
| `verify_output` | Exact membership/count, bytes and metadata; exclude only known owned manifest until removal |
| `cleanup_manifest` | Exact owned temporary file; idempotent release and failure diagnostic |
| `report` and `main` | Preserve counts, work/cleanup statuses; coordinate all phases |

Use local variables for temporary values and explicit parameters rather than accidental dynamic scope. The selection array may be main-owned state passed as `"${choices[@]}"`; document mutation boundaries. An array of names maintains exact word boundaries; an associative set or a bounded nested loop can check duplicates (maximum 20). Never use arithmetic evaluation on raw input. Use counters derived from your own array lengths. An associative key is only safe after validation, not a general sanitizer. Design functions around status and output rather than using `return` for arbitrary data. If you capture output through command substitution, remember trailing newlines disappear; do not use it for comparing arbitrary file content. Use `cmp` instead. Separate `local value` from checked assignment so declaration status cannot hide failure.

Invariants: prior to approval, there are no owned output resources. At each successful copy checkpoint, the verified count increases by one and that destination is byte-equal to the original. Failure stops the loop; unverified output is not counted. At success, the output inventory equals the planned set and the scratch manifest is absent. Input files and external sentinel are unchanged. Source atime may change from legitimate reads; compare bytes, mode, owner, link count and identity, not atime or directory mtime that necessarily changes on creation. These invariants are measurable, not just comments.

## 6. Guided component experiments — not the integrated solution

Work in a dedicated, clean Bash session (`env -i HOME="$HOME" PATH=/usr/bin:/bin LC_ALL=C TERM="${TERM:-dumb}" bash --noprofile --norc` from an approved shell, after reviewing the trusted launcher). Do not paste into an administrative shell. Use the following blocks sequentially in that session after admission; stop on any unexpected result. They create a small disposable fixture, demonstrate individual operations, and release only the manual demonstration. They are not a candidate `organize.sh`. Expected outputs below are predictions to compare with actual observations, not execution evidence for your run.

### 6.1 Fixture and baseline

```bash
[[ $EUID -ne 0 && -n ${HOME-} && $HOME == /* && $HOME != / && ! -L $HOME && -d $HOME && -w $HOME && -x $HOME ]] || exit 1
[[ $(realpath -e -- "$HOME") == "$HOME" ]] || exit 1
set +e
set +u
set +o pipefail
set +C
export LC_ALL=C
umask 077
for tool in bash mkdir mktemp cp realpath stat pwd id ls cat readlink sha256sum chmod ln cmp rm rmdir env head; do
    command -v "$tool" >/dev/null || { printf 'missing: %s\n' "$tool" >&2; exit 1; }
done
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
[[ $(pwd -P) == "$lab" && $(stat -c '%a' -- "$lab") == 700 ]] || exit 1
mkdir -- workspace control outside || exit 1
mkdir -- workspace/input workspace/output workspace/logs workspace/docs || exit 1
printf 'alpha\nbeta\ngamma\n' > workspace/input/sample.txt || exit 1
printf 'space one\n' > 'workspace/input/with space.txt' || exit 1
printf 'dash\n' > workspace/input/-note.txt || exit 1
: > workspace/input/empty.txt || exit 1
printf 'hidden\n' > workspace/input/.hidden || exit 1
printf 'x,y\n' > workspace/input/bad.csv || exit 1
printf 'outside protected\n' > outside/sentinel.txt || exit 1
ln -s -- sample.txt workspace/input/linked.txt || exit 1
ln -s -- not-created.txt workspace/input/dangling.txt || exit 1
mkdir -- workspace/input/folder.txt || exit 1
printf 'fixture=ready\n'
```

The workspace begins with a clean output; `docs/` is empty here because this is the manual standalone component fixture rather than an actual P01 result. For your independent project use the verified P01 layout and preserve its manifest. The protected external sentinel resides one level outside workspace, never outside the top-level lab. No data is downloaded.

```bash
sources=(workspace/input/sample.txt 'workspace/input/with space.txt' workspace/input/-note.txt workspace/input/empty.txt workspace/input/.hidden workspace/input/bad.csv outside/sentinel.txt)
objects=("${sources[@]}" workspace/input/linked.txt workspace/input/dangling.txt workspace/input/folder.txt)
sha256sum -- "${sources[@]}" > control/before.sha256 || exit 1
stat -c '%d:%i %a %u %h %n' -- "${objects[@]}" > control/before.stat || exit 1
readlink -- workspace/input/linked.txt workspace/input/dangling.txt > control/before.links || exit 1
ls -la -- workspace/input workspace/output || exit 1
printf 'protected regular files=%s\n' "${#sources[@]}"
```

Expected: seven protected regular files (six in input, one sentinel), ten objects including two symlinks and one empty directory. Record sizes and permissions; inode values differ across runs. These manifest paths are fixed and relative to the top-level lab. Do not put evidence inside the organizer's output root. The source set is a known fixture, not a generic discovery mechanism. For independent tests, enumerate all protected objects before and after, including hidden names.

### 6.2 Literal input, argument boundaries and EOF

```bash
(
    IFS= read -r chosen <<< 'with space.txt' || exit 1
    [[ $chosen == 'with space.txt' ]] || exit 1
    printf 'choice=<%s>\n' "$chosen"
    IFS= read -r chosen <<< '-note.txt' || exit 1
    [[ $chosen == '-note.txt' ]] || exit 1
    printf 'choice=<%s>\n' "$chosen"
    if IFS= read -r chosen < /dev/null; then exit 1; else rc=$?; fi
    [[ $rc -ne 0 ]] || exit 1
    printf 'EOF status=%s\n' "$rc"
    selected=('with space.txt' '-note.txt')
    printf 'count=%s\n' "${#selected[@]}"
    printf 'operand=<%s>\n' "${selected[@]}"
) || exit 1
```

Expected: two intact choices, nonzero EOF status (normally 1 in this experiment), count 2 and two intact operands. A here-string appends a newline, so it demonstrates a complete line. Try a separately supplied finite stream with no final newline in your independent tests; a failed `read` must not authorize even if it assigns partial bytes. The subshell keeps the temporary choices isolated. No filesystem writes here.

### 6.3 Preflight a fixed manual pair

```bash
(
    for name in 'with space.txt' '-note.txt'; do
        src="$lab/workspace/input/$name"
        [[ -f $src && ! -L $src && -r $src ]] || exit 1
        [[ $(realpath -e -- "$src") == "$src" ]] || exit 1
        size=$(stat -c '%s' -- "$src") || exit 1
        printf 'planned %s (%s bytes)\n' "$name" "$size"
    done
    [[ -L workspace/input/linked.txt && -e workspace/input/linked.txt ]] || exit 1
    [[ -L workspace/input/dangling.txt && ! -e workspace/input/dangling.txt ]] || exit 1
    [[ -d workspace/input/folder.txt ]] || exit 1
    [[ ! -e workspace/output/selected && ! -L workspace/output/selected ]] || exit 1
    printf 'preflight=read-only\n'
) || exit 1
```

Expected plan sizes 10 and 5; final line `preflight=read-only`. These are predetermined manual names; build the full rejection policy yourself. Inspect `workspace/output` to verify it is empty. The absence of a symlink's referent does not authorize replacement of the link itself. If the directory or a source was unexpectedly modified, stop rather than rewriting the fixture.

### 6.4 Manually approve and copy two files into a new root

The following is a **manual component** using two predetermined operands, not an implementation of the interactive CLI. Before running it, inspect the two resolved pairs from §6.3 and explicitly decide whether to proceed. If you do not approve, skip this block and the dependent §6.5–6.7; use the recovery instructions for the remaining fixture. In the controlled lab only, the following here-string supplies a known synthetic affirmative answer; in the real project use a live `read` from stdin, not a built-in affirmative answer. Check the expected root absence immediately before execution.

```bash
(
    IFS= read -r approval <<< yes || exit 1
    [[ $approval == yes ]] || exit 1
    root="$lab/workspace/output/selected"
    [[ ! -e $root && ! -L $root ]] || exit 1
    mkdir -- "$root" || exit 1
    [[ $(stat -c '%a' -- "$root") == 700 ]] || exit 1
    src="$lab/workspace/input/with space.txt"
    dst="$root/with space.txt"
    [[ ! -e $dst && ! -L $dst ]] || exit 1
    cp -T -- "$src" "$dst" || exit 1
    cmp -s -- "$src" "$dst" || exit 1
    src="$lab/workspace/input/-note.txt"
    dst="$root/-note.txt"
    [[ ! -e $dst && ! -L $dst ]] || exit 1
    cp -T -- "$src" "$dst" || exit 1
    cmp -s -- "$src" "$dst" || exit 1
    printf 'manual copies verified=2\n'
) || exit 1
```

Expected final line `manual copies verified=2`. This demonstrates only the fixed, pre-inspected pairs and stable filesystem assumption. The full CLI must collect and display all approved names, revalidate and check all paths, and handle failure explicitly. Do not generalize this block into an unguarded arbitrary copy function. If copying stops early, retain and inspect the exact acquired root; never rerun over it.

### 6.5 Verify object independence and repeat refusal

```bash
(
    root="$lab/workspace/output/selected"
    shopt -s nullglob dotglob
    entries=("$root"/*)
    [[ ${#entries[@]} -eq 2 ]] || exit 1
    for name in 'with space.txt' '-note.txt'; do
        src="$lab/workspace/input/$name"
        dst="$root/$name"
        [[ -f $dst && ! -L $dst && $(stat -c '%a' -- "$dst") == 600 ]] || exit 1
        cmp -s -- "$src" "$dst" || exit 1
        srcid=$(stat -c '%d:%i' -- "$src") || exit 1
        dstid=$(stat -c '%d:%i' -- "$dst") || exit 1
        [[ $srcid != "$dstid" ]] || exit 1
    done
    if mkdir -- "$root"; then exit 1; else rc=$?; fi
    [[ $rc -ne 0 ]] || exit 1
    printf 'repeat mkdir status=%s\n' "$rc"
    cmp -s -- "$lab/workspace/input/-note.txt" "$root/-note.txt" || exit 1
    printf 'exact inventory=2; independent objects=yes\n'
) || exit 1
```

The existing-directory diagnostic is expected; GNU mkdir normally returns 1. The two output objects must remain intact. Count is not enough: require each expected name and exact content, because a wrong file could produce the same count. The glob is used only on the known root, with `dotglob` to include unexpected hidden entries, `nullglob` to avoid a literal unmatched pattern, and a subshell to avoid changing caller options. It does not parse `ls` or use a user-provided pattern.

### 6.6 Observe a controlled failure and clean an owned scratch file

This is a standalone demonstration inside the acquired root; it does not implement the candidate cleanup function. Simulate one post-acquisition copy failure by using a known nonexistent source. The output destination was absent; check that it remains absent. Acquire and release a unique scratch file with an exact name, record bytes before release, and verify absence. If any assertion fails, retain the root for supervised inspection; do not substitute a force option.

```bash
(
    root="$lab/workspace/output/selected"
    [[ -d $root && ! -L $root ]] || exit 1
    scratch=$(mktemp -- "$root/.plan.XXXXXXXX") || exit 1
    [[ -f $scratch && ! -L $scratch && $(stat -c '%a' -- "$scratch") == 600 ]] || exit 1
    printf 'manual plan\n' > "$scratch" || exit 1
    [[ ! -e $root/never.txt && ! -L $root/never.txt ]] || exit 1
    if cp -T -- "$lab/workspace/input/not-created.txt" "$root/never.txt"; then
        exit 1
    else
        work_rc=$?
    fi
    [[ $work_rc -ne 0 && ! -e $root/never.txt && ! -L $root/never.txt ]] || exit 1
    printf 'missing-source status=%s\n' "$work_rc"
    [[ $(cat -- "$scratch") == 'manual plan' ]] || exit 1
    rm -- "$scratch" || exit 1
    [[ ! -e $scratch && ! -L $scratch ]] || exit 1
    printf 'owned manifest released\n'
) || exit 1
```

Expected nonzero work status (normally 1), then `owned manifest released`. This missing-source test is a component experiment, not the exact learner CLI's post-validation failure case. The main project must implement an EXIT fallback for the owned manifest and explicitly check cleanup before reporting completion. A real copy failure may leave partial data; this particular missing-source experiment does not. In a controlled failure test, record any attempted destination and independently verify its state rather than assume absence.

### 6.7 Compare protected inputs and release manual outputs

```bash
sha256sum -- "${sources[@]}" > control/after.sha256 || exit 1
stat -c '%d:%i %a %u %h %n' -- "${objects[@]}" > control/after.stat || exit 1
readlink -- workspace/input/linked.txt workspace/input/dangling.txt > control/after.links || exit 1
cmp -s -- control/before.sha256 control/after.sha256 || exit 1
cmp -s -- control/before.stat control/after.stat || exit 1
cmp -s -- control/before.links control/after.links || exit 1
[[ ! -e workspace/input/not-created.txt && ! -L workspace/input/not-created.txt ]] || exit 1
printf 'protected objects=unchanged\n'
[[ $(pwd -P) == "$lab" ]] || exit 1
ls -la -- workspace/output/selected || exit 1
```

Expected equality of all three before/after records. Independently check the known exact fixture values and no unexpected entries; hashes are evidence of byte preservation, not authorization. Source access time may legitimately change. Review the listing, confirm the selected root contains precisely the two named copies and no scratch, and only then run the following explicit cleanup of the manual output. Retain the remaining synthetic inputs for component practice or clean them later using §10. Do not execute on a root created by another invocation.

```bash
[[ $(pwd -P) == "$lab" && -d workspace/output/selected && ! -L workspace/output/selected ]] || exit 1
cmp -s -- 'workspace/input/with space.txt' 'workspace/output/selected/with space.txt' || exit 1
cmp -s -- workspace/input/-note.txt workspace/output/selected/-note.txt || exit 1
rm -- 'workspace/output/selected/with space.txt' workspace/output/selected/-note.txt || exit 1
rmdir -- workspace/output/selected || exit 1
[[ ! -e workspace/output/selected && ! -L workspace/output/selected ]] || exit 1
printf 'manual output released\n'
```

Expected `manual output released`; output is empty. `rmdir` refuses unexpected contents. If your earlier experiments differ, do not remove unexpected files to force the expected result. Inspect and record the discrepancy first. No source data was intentionally removed in this demonstration.

## 7. Implementation milestones — progressively independent

**Milestone 1: Requirements and plan (guided).** Write your CLI grammar, status table, exact allowlist and expected PLAN/TOTAL/COMPLETE strings before writing code. Draw the state diagram, identify pre-approval vs post-approval failure paths, and decide what counts as an owned object. Prepare an independent expected-output file for selection `with space.txt`, `-note.txt` from the contract, not by running your script. Define the exact plan order. Explain why a second run on an existing output root must fail, not be silently considered idempotent. Record the original fixture manifest and authorized location. Demonstrate the manual experiments first.

**Milestone 2: Option parsing and input collection (partially guided).** Implement `-h`, `-p`, `-a` with `getopts`, parser state and trailing operand checks. Make help standalone. Use one `IFS= read -r` per prompt; on nonzero status, treat it as cancel rather than process partial input. Store accepted names in an array, reject duplicates, and limit to 20. Exact names with spaces are single lines; do not accept menu strings as shell code. Use fixed formats and a generic diagnostic for rejected arbitrary data (do not print raw control bytes). Add no-write tests first. Test empty list, unknown option, duplicate, blank, EOF, cancel and 21 valid distinct names. You may practice parser functions in a separate synthetic scratch script, then remove the scratch by exact name. Do not create the output root in this milestone.

**Milestone 3: Admission, resource validation and planning (partially guided).** Implement the physical workspace contract, trusted tool checks and exact `input/` and `output/` checks. Validate the entire selection before the first copy; a valid first file followed by an invalid second must not yield a partial run. Choose a fixed list or a tightly constrained exact comparison against the list of numbered fixture names. Keep source name, resolved path and destination mapping separate. Check type, ownership, link count, permissions and size using fixed metadata formats. Make plan display independent of acquisition. Confirm that preview and every cancel path leave the workspace unchanged. At this milestone your CLI must not copy even when the plan is valid unless you deliberately implement the next phase.

**Milestone 4: Acquisition, copy and verification (independent).** Implement confirmation, revalidation and exclusive root creation. Design a manifest lifecycle with checked acquisition, ownership flags and an EXIT fallback. Implement the copy function with explicit destination collision checks, checked `cp`, byte comparison and object identity. Maintain an ordered verified ledger. Choose and document an explicit failure policy; this contract retains partial data rather than deleting it. Inject a controlled post-validation failure only inside a disposable fixture as described in §9. Verify no later copy occurs, no COMPLETE appears and the scratch is released or reported. Check final exact inventory and source baseline, including hidden entries; count only verified copies. Use `umask 077` and independently check resulting modes. Do not add recursion, network or file conversion.

**Milestone 5: Full regression and recovery (independent).** Run `bash -n` on the candidate, ShellCheck when available, then all mandatory acceptance cases. Save raw actual status, stdout, stderr and state before any fix. Isolate tracing with synthetic-only data and do not capture secrets. Make a minimal correction, record why it fixes the root cause, and rerun the complete suite on new fixtures, not by overwriting evidence. Compare actual outcomes against the contract and independent expected bytes. Test a second independent recreation using P01 twice. Exercise a controlled cleanup-only failure and combined work/cleanup failure; ensure no complete success record. Document version/platform limitations and missing live capabilities.

**Milestone 6: Independent extension and technical defense.** In a fresh fixture, replace the three demonstration names with a different small closed allowlist, including one space and one leading hyphen, plus one empty file. Keep the same option/status protocol and bounded safety guarantees. Update the fixture, allowlist, expected mapping, tests and README together. Explain which rules remain unchanged and which are versioned. Re-run all equivalent positive and negative cases. Do not increase the file count or size limits or add arbitrary patterns to make the test pass. Demonstrate the program without using AI or copying a complete solution. Defend your design choices using the questions in §13.

## 8. Test execution and evidence methodology

Create separate fresh P01-derived workspaces inside a private lab for tests. The control directory holds your script and test artifacts. No test should write to an actual customer or personal dataset. Use a known trusted executable and a clean environment. All test input, output and error captures are separate named files in the control directory. The following is a learner-only invocation template, **not** a supplied implementation and not a guided executable block; substitute your actual admitted paths, create unique evidence paths first, and do not run until the candidate exists. The redirections belong to the test harness and are intentionally outside workspace. Do not overwrite prior evidence.

```text
cd -- "$workspace" || exit 1
if env -i HOME="$approved_home" PATH=/usr/bin:/bin LC_ALL=C \
    ORGANIZER_WORKSPACE="$workspace" bash --noprofile --norc \
    "$control/organize.sh" -p < "$control/case01.in" \
    > "$control/case01.stdout" 2> "$control/case01.stderr"; then
    rc=0
else
    rc=$?
fi
printf '%s\n' "$rc" > "$control/case01.status"
```

The invocation redirects finite test stdin; the actual live interactive demonstration uses the same CLI on a terminal without an input file. A scripted transcript is not a substitute for live terminal competency. Record predictions before execution. For each case, capture status immediately (not after `printf`, `cat`, or `cmp`), compare stdout and relevant stderr structure and independently inspect the actual workspace. `cmp -s` status 0 means equal; 1 means different; 2 means operational trouble on GNU cmp. Do not collapse both nonzero cases into “different.” A diagnostic may contain version-specific wording; compare a stable script-owned prefix/stage and expected error category rather than exact system-generated prose. For the accepted plan, compare exact bytes and final LF. For invalid or cancelled paths, compare all protected object inventories and bytes and ensure no output root, temporary file or unexpected log. For successful apply, check complete name membership, mode, type, per-file byte equality and count; compare baseline and actual source manifest. Check the sentinel separately even if the expected plan is correct. Record time and versions for evidence, not in deterministic stdout. A zero final status without the correct files is a failure; a nonzero status with correct-looking copied bytes is not complete success.

| Evidence field | Record |
|---|---|
| Case ID and fixture ID | Unique per attempt; describe modifications for negative cases |
| Exact invocation and input | Mode, literal lines and whether final LF exists; sanitized paths |
| Expected | Status, stdout, diagnostic category and state transitions |
| Observed | Actual status, stdout/stderr artifacts and file inventory |
| Independent checks | cmp or checksum, modes, device/inode, link targets, sentinel |
| Outcome | Pass / fail / blocked / not applicable with reason |
| Recovery | Owned resources, release result, retained paths and retry fixture |
| Reviewer | Self-review or actual authorized reviewer; never invent external review |

Use `bash -n` before running. If installed, execute `shellcheck -s bash -- "$control/organize.sh"`; inspect every relevant warning, record corrections or justified exceptions, and rerun. Static analysis does not prove runtime correctness. Use `bash -x` only on synthetic data, separate trace descriptor and logs when debugging; tracing executes commands and can reveal expanded input. Never trace unknown scripts or real data. Do not suppress warnings merely to satisfy a score.

## 9. Mandatory acceptance matrix and controlled failure scenarios

All tests below are for your independent implementation; the guided component examples do not establish these outcomes. Create a fresh admitted fixture for each destructive-to-fixture variation, record the modified baseline and preserve it during the organizer attempt. Use the fixed small ordinary fixtures from §4 unless a case states otherwise. `No writes` means no organizer-created workspace objects or changes to protected content/metadata (excluding read-related atime); test harness evidence in `control/` is excluded. Preflight errors occur before plan publication unless the specified failure is after approval. For status 3, no COMPLETE is permitted.

| ID | Input / scenario | Expected status and measurable result |
|---|---|---|
| A01 | `-h` alone, workspace variable unset | 0; help stdout, no writes, empty stderr |
| A02 | No mode; unknown option; repeated `-p`; both modes; mixed help; operand after `--` | 2 each; diagnostic, no writes |
| A03 | `-p`, two valid names then `done` | 3; exact two PLAN records and TOTAL, no root or scratch |
| A04 | `-a`, two valid names, `done`, `no` | 3; same plan, no writes |
| A05 | `-a`, same plan, blank / `YES` / `yes ` / `cancel` | 3 each; no writes |
| A06 | EOF before `done`, including a partial final line | 3; no plan or writes |
| A07 | EOF at confirmation, including `yes` without LF | 3; plan only; no writes |
| A08 | Literal `cancel` during selection | 3; no plan or writes |
| A09 | `done` with zero selections; blank selection | 2 each; no writes |
| A10 | `-a --`, `with space.txt`, `-note.txt`, `sample.txt`, `done`, `yes` | 0; exact ordered plan and COMPLETE 3; three files, 32 bytes total; unchanged inputs |
| A11 | Only `empty.txt`, confirmed | 0; one verified zero-byte regular file, mode 600 |
| A12 | Same valid name twice | 2; no writes, even if first is valid |
| A13 | `.hidden`, `bad.csv`, unknown name, wrong case, wildcard | 2 each; no writes |
| A14 | Absolute path to synthetic sibling, `../outside/sentinel.txt`, `./sample.txt` | 2 each; no writes; sentinel preserved |
| A15 | Leading/trailing space on a valid name, tab or carriage return in choice | 2 each; no writes; diagnostic must not blindly echo raw controls |
| A16 | `linked.txt`, `dangling.txt`, `folder.txt` | 2 each; no writes |
| A17 | In separate fixtures substitute an allowed name with symlink, dangling link or directory | 2 each; resource predicate actually exercised, preserve substituted object and referent |
| A18 | Allowed name absent, or mode 000 on disposable source | 2; no writes; restore permission after inspection, not within organizer |
| A19 | Exactly 1 MiB source | 0 when confirmed; byte-equal and exact size |
| A20 | 1 MiB + 1 byte source | 2; no writes |
| A21 | 20 distinct allowable names in numbered fixture | 0; 20 verified copies, ordered plan, exact inventory |
| A22 | 21 distinct allowable names in numbered fixture | 2; no writes; count test not duplicate test |
| A23 | Existing selected directory with sentinel; repeat after success | 1; unchanged prior output, no adoption |
| A24 | Existing selected regular file, valid symlink, dangling symlink; unexpected output sibling | 1 each; preserve exact objects/targets, no overwrite |
| A25 | Missing workspace variable, noncanonical/wrong CWD, linked input or output directory | 1 each; no writes outside authorized workspace |
| A26 | Unwritable output directory (private disposable fixture) | 1; no root; restore original mode under supervision |
| A27 | Controlled manifest acquisition or write failure after root acquisition | 1; no COMPLETE; no later copy; exact acquired state reported |
| A28 | Controlled failure during second copy; earlier copy succeeds | 1; verified count 1, attempted artifact recorded, no later copies; no COMPLETE; manifest released if possible |
| A29 | Controlled byte-verification failure after a copy | 1; affected copy not counted; no further copies; exact retained state |
| A30 | Controlled manifest cleanup-only failure; then combined work/cleanup failure | 1 both; no COMPLETE, diagnostics distinguish both statuses, exact manifest retained and recovered |
| A31 | Recreate two fresh workspaces from P01; same approved selection and inputs | 0 both; relative inventory, exact stdout, contents and modes equivalent; compare independent manifests |
| A32 | Live interactive preview, live cancellation, live successful confirmation on fresh root | 3, 3, 0 respectively; preserve inputs and demonstrate terminal interaction; record actual observed choices |

### 9.1 Boundary fixture construction (independent test preparation)

The ordinary fixture has only four allowed names present. For count cases add `part-01.txt` through `part-17.txt`, each with a tiny distinct synthetic line, in a fresh copy of the fixture. Generate names from the fixed integer sequence in a bounded loop, not from user text; independently check expected 21 allowed names before testing 20 and 21 selections. For size tests create exactly 1,048,576 bytes and 1,048,577 bytes in two fresh fixtures by replacing **only** the synthetic `sample.txt` before recording baseline, using a bounded local utility (for example `head -c N /dev/zero` with the two literal counts). This produces NUL bytes inside a file, which `cp` and `cmp` can handle; it does not feed binary data into the interactive selection parser. Check with `stat` independently. Do not run these setup operations over an existing baseline or real file. The organizer must not alter the inputs. Record every setup modification explicitly. The independent acceptance outcomes are not authoring test results.

### 9.2 Controlled failure injection and recovery (required)

A successful copy on this tiny fixture may be too reliable to naturally fail after the root is acquired. Do not sabotage the host, fill disk, race another user, change system permissions, or kill unrelated processes. Use a separately reviewed test-only copy of your candidate with a deterministic failure branch in the relevant component; normal implementation must not accept arbitrary executable overrides, untrusted PATH or user-supplied failure commands. For A27 use a simulated nonzero acquisition/write return at the checked operation boundary; record whether a manifest was actually acquired. For A28 allow first copy normally, then return a chosen nonzero status on the second operation; optionally create an explicitly owned synthetic partial destination in that test-only branch, record its exact bytes, stop. For A29 use a controlled mismatch in the copied artifact in the test-only branch, compare it independently, and do not count it. For A30 cause the release operation to report nonzero without actually removing the exact scratch; keep it for inspection and remove it manually after verifying ownership. In each experiment record which branch was simulated, original work/cleanup statuses, verified count, root ownership, attempted path and actual remaining inventory. Re-run the normal candidate after removing the test-only injection; do not deploy a fault-enabled variant. If an actual non-root permission error is used for A26, change only a fresh synthetic output directory's mode and restore it once the failure is observed. Neither a simulation nor ordinary tests establish behavior under hardware failure or adversarial races.

### 9.3 Reproducibility definition

Two fresh successful runs need identical relative plans, file names, bytes, counts and required modes. They do not need identical absolute paths, inode numbers or timestamps. Prior results stay untouched. Compare output inventories including hidden entries, exact stdout and per-file byte comparisons against independently expected fixture values. Document actual Bash and utility versions, platform, locale, permission assumptions and how to reproduce. Compare source and sibling sentinel manifest in each run. If any item differs unexpectedly, stop, diagnose and rerun fresh rather than removing inconvenient evidence.

## 10. Recovery, cleanup and common mistakes

Operational failure is not an invitation to rerun automatically. First read diagnostics and record status, root ownership and verified count. If no root was acquired, do not remove an existing root; it may belong to a prior run or be a deliberately protected object. If acquired, inspect exact physical root, entries, file types and ownership and compare to the approved plan and attempted-name ledger. If the manifest is retained, check it is the exact owned path, not a symlink, and that it is inside the root. Remove only that file by explicit quoted name after recording evidence. Retain partial copies until you know what happened; if you choose to release them, remove each explicitly named, positively identified owned file (including any failed partial) after review; use `rmdir` on the known empty root. If there are unexpected entries, stop; do not escalate to recursive removal, wildcards or permission changes. Input files, P01 manifest and sentinel stay unchanged. A retry starts in a new fixture, not in an existing root. A human can preserve failed artifacts for investigation instead of cleaning immediately; mark retained state and approval in evidence.

At final laboratory release, export only sanitized evidence to your approved storage first. Identify the original top-level lab via its recorded physical path; inspect each exact input and symlink name before removal. Explicitly remove the known synthetic regular files and link objects only when the whole exercise is finished, then empty `folder.txt`, `input/`, `output/`, `logs/`, `docs/`, `workspace/`, `outside/`, `control/` and finally the empty top-level lab in child-before-parent order. Review evidence and learner-created files in control separately; do not discard your implementation. Use `rm --` for explicitly identified files and `rmdir --` for empty directories. The manual guide intentionally retains its baseline and fixture for continued learning. Do not run a generic cleanup script or remove directories containing unexpected artifacts. Restore any test-only permission changes before final release. Leave the dedicated shell after owned resources are accounted for. Do not touch real shell startup files or global settings.

| Mistake | Symptom | Diagnosis and correction |
|---|---|---|
| `for name in $(ls ...)` | Spaces split into multiple names | Use exact `read` records and quoted arrays; inventory is separate from selection |
| Unquoted expansion | Globs expand and arguments split | Preserve each value with double quotes; validate independently |
| Treating `*.txt` as an allowlist | Unauthorized name passes | Exact membership; suffix alone cannot authorize |
| `read` without `-r` or `IFS=` | Backslash or surrounding spaces altered | Use literal input; do not normalize silently |
| Accepting a partial final line | EOF accidentally approves | Check `read` status before using its assigned value |
| `mkdir -p` for output root | Existing root adopted | Checked plain mkdir, refusal and ownership flag |
| Only testing `-e` | Dangling link overlooked | Check `-L` as well, and type/canonical path |
| Bare `cp` into existing root | Data overwrite | Exclusive new root, exact absent destination, `-T`, `--`, check and compare |
| Counting success from `cp -i` alone | Skipped copy counted | Avoid prompt-based copy assurance; verify bytes and actual state |
| Copying before confirmation | Cancel still creates files | In-memory plan; no manifest, logs or directories until literal yes |
| Copying before full validation | Valid first input copied before invalid second | Validate whole set, then recheck after approval |
| `local result=$(...)` | Failure masked by declaration | Separate declaration and checked assignment |
| Treating `set -e` as comprehensive | Unexpected continuation in conditional contexts | Explicit checks and immediate status capture |
| Cleanup changes primary status | Work failure appears successful | Preserve work status and report cleanup failure distinctly |
| Auto-deleting partial output | Evidence loss / wrong deletion | Retain owned state; supervised exact recovery |
| Checking only count | Wrong names may pass | Exact membership, bytes, metadata, no extra hidden entries |
| Using `cmp` output as data | Silent compare misread | Check status and distinguish trouble from unequal bytes |
| Logging raw rejected input or full environment | Controls or secrets in evidence | Fixed messages, known fixture names only, sanitize evidence |

## 11. Deliverables, documentation and practical evidence

The following is the learner's **separate project submission**, not a modification of the original curriculum project tree. The only curriculum file being authored here is this Markdown assignment. Organize your work in a private control area and retain sanitized artifacts, not real source data or secret environment values.

```text
control/
  organize.sh
  README.md
  architecture.md
  test-plan.md
  test-results.md
  environment.txt
  evidence/
    fixture-specification.txt
    expected-and-actual-inventory.txt
    case-specific-inputs-and-streams/
    source-and-destination-verification/
    recovery-records/
```

The README explains supported shell/version, approved private environment, exact command syntax and options, interactive line protocol, example plan, all four statuses, allowlisted filenames, size/count limits, no-write policy, repeat refusal, cleanup policy, how to reproduce all tests and known limitations. Explain that preview status 3 is expected and wrappers must interpret the contract instead of assuming all nonzero means operational failure. Include manual terminal instructions and finite test input examples with complete LF records. The architecture document describes input→validate→plan→confirm→acquire→copy→verify→cleanup, function responsibilities, ownership invariants and alternative designs rejected. Include an ADR explaining copy vs move and exclusive root vs merging. The test-plan file must precede execution; test-results preserve failed evidence and corrected retest. Record exact fixture content or generation recipes, expected bytes and independent verification, link targets, owner/mode/identity checks, counts, version inventory, source baseline, sentinel checks, work and cleanup statuses, actual live-tool evidence, missing prerequisites, recovery and reviewer identity. Evidence must distinguish expected, observed by you, documented-only and simulated. Store no full environment, history, private paths without sanitization, credentials, customer data or fabricated results. Keep the source script readable and independently explain it. No complete solution or finished test suite is supplied by this document.

## 12. Engineering trade-offs and downstream integration

| Decision | Benefit | Cost / limit |
|---|---|---|
| Copy, not move | Originals retained; easier verification and recovery | Additional storage and I/O; not an atomic snapshot |
| Exact small allowlist | Simple authorization and deterministic tests | Cannot organize arbitrary datasets; requires controlled extension |
| Ordered array | Preserves names and plan order | Bounded memory and simple duplicate checks; not a database |
| Interactive explicit approval | Reduces accidental writes | Human confirmation is not authentication or security isolation; automation needs an explicit policy |
| Preview before acquisition | No output writes before consent | Preview may become stale; recheck after approval |
| Exclusive output root | Stronger state-preserving repeat policy in stable lab | Refuses repeated runs; no automatic merge/resume |
| `cmp` and manifests | Detect byte mismatches and input modification | Extra reads; no guarantee of hostile concurrent integrity |
| Retain partial outputs | Preserves failure evidence | Requires supervised recovery and storage accounting |
| EXIT cleanup for manifest | Releases owned scratch on controlled exits | Cannot guarantee cleanup after abrupt termination |

At a maximum of 20 files of 1 MiB, copying can add 20 MiB of payload and comparing may read source and destination again; exact I/O cost depends on cache, filesystem and implementation. Do not infer performance from a single tiny fixture. Bash is well suited to bounded command orchestration; for arbitrary filenames, complex structured records, concurrent writers, transactional publication, access-control enforcement and robust data validation, use appropriate later systems and programming tools. Python and downstream data-processing modules own CSV/JSON parsing and more general application logic. No advanced data engineering or ML knowledge is required here. Reuse Project 01's admitted reproducible workspace and Project 02's plan/verification and failure-ledger patterns in [Project 03 — reliable command-line job runner](03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) where appropriate; the next project owns durable log records and job exit status. Do not prematurely implement a production scheduler, remote worker or service.

## 13. Mastery assessment, independent defense and completion

Use the proposed common roadmap rubric; reconcile with the separately scheduled common acceptance file when available. Score 0 absent, 1 partial, 2 complete and independently verified. The proposed pass is at least 16/20, with correctness and safety at 2, every mandatory case completed and no hard veto. Missing required live evidence remains pending regardless of score. The score does not replace actual verification. A self-assessment is not external certification.

| Dimension | Evidence required for 2 | Max |
|---|---|---:|
| Scope and prerequisites | Admitted environment, prior project and lab evidence, bounded fixture | 2 |
| CLI contract | Exact options, line protocol, all statuses, plan and completion output | 2 |
| Correctness | All mandatory success, cancellation and failure cases independently verified | 2 |
| Safety/security | No unauthorized writes, overwrite, data loss or arbitrary execution; sentinel unchanged | 2 |
| Reproducibility | Fresh equivalent runs, documented versions and fixture | 2 |
| Reliability | Failure stages, count, primary status and cleanup/recovery evidence | 2 |
| Maintainability | Small functions, quoted arrays, clear contracts and no unnecessary complexity | 2 |
| Testing | Syntax, live functional and negative cases, analyzer evidence when available | 2 |
| Evidence integrity | Expected/observed/simulated clearly distinguished; all failures retained | 2 |
| Explanation | Independently defend architecture and limits without supplied solution | 2 |
| **Total** | | **20** |

Hard veto: unauthorized action, potential data loss, unexpected writes, unsafe command construction, undisclosed secrets, fabricated evidence or missing required live evidence. Remediate failures in fresh fixtures; do not average them away. Complete every mandatory case or explicitly mark it pending. Do not proceed to a claimed mastery result while any mandatory case remains blocked.

**Defense questions — answer independently:**

1. Why is `IFS= read -r` appropriate for `with space.txt`? What does a nonzero read mean if the variable contains partial input?
2. Why is quoting necessary but not sufficient to authorize a filename?
3. Why must all sources be validated before any copy, and rechecked after confirmation?
4. Explain the difference between `-e`, `-L`, `-f` and canonicalization for each negative fixture.
5. Why are `--` and an exact destination operand important even when a source name begins with a hyphen?
6. Why is a new root acquired with plain `mkdir` rather than `mkdir -p`? What happens on repeat?
7. How does your count test distinguish 21 distinct names from a duplicate-selection test?
8. Why does `cp` status 0 not prove the output inventory and contents are correct? How do you distinguish cmp difference from trouble?
9. How are partial copies counted and reported? Why is automatic recursive rollback inappropriate?
10. How does your cleanup function preserve primary failure evidence, and what can happen under SIGKILL?
11. Why is no scratch file allowed during preview or cancellation? How do you prove that rather than merely inspect stdout?
12. Which design assumptions prevent a claim of hostile-concurrency safety? When would you choose Python or another tool instead?
13. Explain the distinction between a live terminal test, a finite stdin test, a simulated fault and an actual permission failure.
14. What does the second fresh recreation prove, and which metadata may legitimately differ?

**Completion checklist:**

- [ ] Prerequisites reviewed and actual prior skills demonstrated; missing tools disclosed.
- [ ] All specified options and selection/confirmation states independently implemented.
- [ ] Guided component observations captured and compared; no source modifications.
- [ ] Actual live interactive apply, preview and cancellation demonstrated.
- [ ] All 32 acceptance groups and required subcases executed; results and failures retained.
- [ ] Syntax and available static analysis reviewed; no fabricated tool verdict.
- [ ] Source/sentinel byte and metadata preservation, exact destination inventory and verified counts demonstrated.
- [ ] Owned temporary manifest release, retained-resource recovery and fresh retry verified.
- [ ] Two fresh equivalent recreations and independent extension completed.
- [ ] README, architecture, test plan/results and evidence package complete and sanitized.
- [ ] Rubric threshold and all hard gates satisfied; technical defense completed independently.

If a gate fails, record the defect, return to the owning prerequisite, correct it, and rerun the complete applicable acceptance suite. Do not substitute a generated project description for a working implementation. Proceed to Project 03 only when the curriculum's prerequisites and your applicable readiness checks permit it.
