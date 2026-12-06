# Command Recall and Troubleshooting Drills

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**File:** `command-recall-and-troubleshooting-drills.md`  
**Purpose:** Active retrieval, safe diagnosis, evidence-driven debugging and independent problem-solving.  
**Prerequisites:** Owning lessons and relevant guided labs; Stage 0 readiness and Stage 1 admission.  
**Version:** 1.0 — learning candidate.

## 1. How to use this drill bank

The [module guide](README.md) owns the learning sequence. The [command cheat sheet](command-cheat-sheet.md) owns reference syntax; close it before attempting a drill. The [laboratory guide](Labs/README.md) owns live procedures and safety admission. This file is a practice bank, not a new laboratory, project, exam or answer key. Complete each owning lesson before attempting its drill. Use lesson 43 before lessons 30–42, exactly as in the original roadmap. The lab and project rubrics are not replaced.

By the end you should be able to choose a command from a problem description, predict its operands and side effects, isolate a suspected failure, inspect the right stream and status, compare actual evidence with an independent oracle, recover safely, and explain the mechanism without copying a solution. Do not measure proficiency by typing speed. A wrong but carefully tested hypothesis is useful evidence; an unsafe action is a stop condition, not a learning shortcut.

### The seven-step retrieval and diagnosis cycle

1. Read only the scenario and write the suspected cause and alternative explanation. Record the actual prerequisite, tool provider/version, safe scope and expected observable change. Do not look at the hints yet.
2. Predict the command or Bash construct, exact arguments, stdout, stderr, exit status and affected objects. For dynamic values such as PID or time, predict a relation rather than an invented number.
3. Inspect the installed command's documentation after your initial recall. Record owner lesson and the roadmap reference ID used for every correction. Resolve that ID in the original roadmap section 12, and consult the upstream official-references guide for source-selection policy; do not assume a source covers the actual installed version. IDs listed with each drill are the owning roadmap's existing reference identifiers, not a new bibliography.
4. Execute only the admitted synthetic example, one checked operation at a time. Compare with the predicted result before continuing. Stop on unexpected state, unknown ownership or missing mandatory tool.
5. Verify actual status, output bytes and filesystem or shell state independently. Do not confuse a diagnostic with root cause or a zero status with task correctness.
6. Explain the mechanism and why your chosen correction works, record failed attempts, and reconcile exact owned resources. A different command that happens to produce the same output is not sufficient explanation.
7. Reproduce with the transfer input in a fresh fixture without the hints. Record the result; if it fails, revisit the owning lesson and repeat.

### Suggested spaced retrieval schedule (adapt to performance)

| Attempt | Timing relative to initial attempt | Practice | Completion evidence |
|---|---|---|---|
| R0 | Day 0 | Closed-book prediction, then documentation and bounded execution | First actual result and explanation |
| R1 | Next day (day 1) | Reconstruct command and redo one changed input | Independent predicted and observed result |
| R2 | Day 3 | Interleave a previously failed drill and one from another family | Distinguish causes using discriminating tests |
| R3 | Day 7 | Fresh fixture, no hints initially | Correct result, preserved state, technical explanation |

If an attempt fails, record remediation and repeat the next day before returning to the wider interval. If environment capability is missing, do a documented-only trace and schedule a live revisit; never label the live competency passed. If accessibility requires a different editor or interaction mode, use the owning lab's admitted equivalent and record the adaptation. Do not count the time spent searching documentation as a failure. Short sessions of 20–40 minutes with 2–3 drills are a suggested study plan, not a mandated duration. Live session drills may need a separate session. Breaks and environment recovery are additional.

## 2. Safe laboratory and fixture admission

Use a local approved normal-user Linux environment (Ubuntu VM or WSL Linux filesystem, or other admitted native Linux), not a production server, Windows host share, shared dataset, privileged container or cloud instance. Read the upstream policies through the [module README](README.md) before running anything. A directory is not a security sandbox; an isolated environment does not authorize unknown code. Use the target GNU utility and Bash versions from the owning lessons. Verify trusted utilities and actual version locally. Do not install packages, alter system indexes, change shell profiles, use `sudo`, change services, start real training jobs, use network access, or purchase compute for this bank. In WSL, host-side discovery is a Windows operation, not a command to paste into Bash. No GPU or cloud resource is required.

Admission: inspect `id -u`, confirm the Linux home is physically resolved, owned, private and authorized, verify `bash`, `realpath`, `mktemp`, `mkdir`, `stat`, `sha256sum`, `cmp`, `rm`, `rmdir` and the utilities needed for the current drill. Use `command -v` and actual local help/version checks; do not run an unknown executable just to discover its provider. Use a dedicated clean Bash child, suppress real startup files and inherited `BASH_ENV`; follow Lab 04 or the cheat-sheet launcher after inspecting the invocation environment. Disable persistent history for the child. Use `LC_ALL=C` for deterministic order in this fixture. No actual logins, real startup file changes, or hidden terminal modification. The following is a supervised setup recipe, not the solution to the independent drills. Run once per fresh attempt. The `exit` guards are for this disposable lab shell only.

```bash
uid=$(id -u) || exit 1
[ -n "${HOME-}" ] || exit 1
home_real=$(realpath -e -- "$HOME") || exit 1
if [ "$uid" -eq 0 ] || [ ! -d "$HOME" ] || [ ! -O "$HOME" ] || [ -L "$HOME" ] || [ "$home_real" != "$HOME" ]; then
    printf 'STOP: admit an ordinary-user Linux home first\n' >&2
    exit 1
fi
export LC_ALL=C
umask 077
lab=$(mktemp -d -- "$HOME/linux-drills.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
[ "$(pwd -P)" = "$lab" ] || exit 1
mkdir -- input output logs || exit 1
printf 'alpha\nbeta\ngamma\n' > input/sample.txt || exit 1
printf 'one\n' > 'input/with space.txt' || exit 1
printf 'hidden\n' > input/.hidden || exit 1
printf 'dash\n' > input/-note.txt || exit 1
printf 'keep me\n' > input/sentinel.txt || exit 1
sha256sum -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt input/sentinel.txt > logs/before.bytes || exit 1
stat -c '%d:%i %a %u %g %h %s %Y %n' -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt input/sentinel.txt > logs/before.meta || exit 1
printf 'fixture ready\n'
```

The expected inventory is five regular files (17, 4, 7, 5 and 8 bytes; 41 bytes total), no links, three directories, two baseline manifests in `logs/`, and an empty `output/`. Modes 700 for directories and 600 for files are expected under the admitted Linux filesystem and umask; verify, stop on unexpected ACL/mode behavior. The manifests record bytes and selected stable metadata, not access times or ctime. Inspect actual results and protect the baseline itself. Input files are immutable during every drill. Use new targets only under `output/` or `logs/` and only after confirming physical parent, ownership, type, absence including dangling symlinks, authorized scope and exact operand list. No recursive or force removal, no wildcard deletion, no modification of originals, no hard links to originals, no untrusted code or dynamic execution. A quoted pathname can still escape your boundary; canonicalization alone is not authorization. The fixture assumes no hostile concurrent changes, hard-link substitution or untrusted writers. Stop rather than claim isolation against those threats.

### Limits, admission and recovery by operation

| Operation | Permission and scope | Risk and recovery |
|---|---|---|
| Inspect | Read only admitted fixture or minimum local metadata | Redact real identifiers. If type/owner unexpected, stop. |
| Create, redirect, copy, move, link | Own new synthetic names inside verified output/logs; original inputs read-only | Truncation/overwrite/symlink escape; inspect before and after; retain original evidence, remove only exact new objects. |
| Shell variables, PATH, startup | Dedicated child, only synthetic values; no real profiles | Lost command lookup or startup execution; use absolute trusted Bash, exit child, outer state unaffected. |
| Job control and multiplexers | Admitted TTY, only current owned bounded jobs and private socket from Lab 05 | Wrong job/session could affect unrelated work; inspect exact identity, no global termination, wait for bounded completion and close owned session. |
| Terminal editor/recovery | Controlled configuration, new synthetic note only | Unsaved changes or changed terminal modes; inspect saved bytes, use owner recovery plan, stop if unknown mode. |
| Debugging and cleanup | Known synthetic scripts, private trace and exact scratch path | Traces expose values; no credentials, no actual host failure induction; retain diagnostics and reconcile only recorded owned files. |

Keep individual input and output examples tiny (at most 1 KiB per file, at most 20 extra named objects per drill, aggregate scratch under 64 KiB). Use finite loops with no more than 20 iterations unless an owning lab specifies a different bounded policy, jobs with at most 30 seconds of requested sleep, and no more than one private session at a time. These local drill limits do not replace project-specific limits. End idle sessions and stop on unexpected resource usage. For a script with a suspected unbounded loop inspect before execution; do not deliberately run runaway code. Use an approved bounded harness where available. If a job is unexpectedly still running, use the owning Lab 05 procedure, never guess a PID or signal an unknown process. No reboot/shutdown or fault induction on a real terminal/host.

For tools absent, use installed equivalent when the owning lab allows it, otherwise a paper trace and version-matched documentation. `man`/Info indexes, pager, tmux/Screen, `cal`, Nano/Vim and ShellCheck may be absent; no live evidence without actual use. Noninteractive Bash is not interactive job control; output from redirected stdin is not a controlling-terminal test. The guide distinguishes portable shell baseline from Bash/GNU-specific syntax; actual `sh` may support additional features. Do not assume BusyBox/BSD behavior matches GNU. Do not use a missing program's name in a command before checking it.

## 3. Guided reasoning demonstrations (separate from independent drills)

These three small worked demonstrations teach the method, not solutions to the drill bank. Run them only in the freshly admitted fixture above, in order, with each expected target absent. All displayed results are **expected**; record actual outputs independently. Preserve the initial manifests. These examples deliberately avoid the independent scripts and their transfer inputs.

### G01 — Predict argument boundaries before execution

Hypothesis: a filename with whitespace can be a single argument. Prediction: a quoted synthetic label yields one record, not two. This is a read-only demonstration, not a copy operation.

```bash
label='two records'
printf '<%s>\n' "$label"
```

Expected stdout: `<two records>` plus LF. Verify one line and explain why shell word boundaries are different from displayed spaces. No file creation, no untrusted format strings. Next: design your own different input in D15.

### G02 — Reproduce truncation on a disposable copy only

Hypothesis: a shell opens a truncate redirection before the command executes, even for a command that does no useful work. This is deliberately limited to a new disposable copy, **never** a protected input. A proposed same-file read/write is a paper trace only. Check the fresh target and its parent, copy, verify bytes and distinguish object identities before truncating. Do not execute if any parent or source has been replaced. If any check fails, stop. Original input must remain identical. No actual backup is sacrificed: source remains untouched and the disposable copy can be recreated in a new fixture.

```bash
[ "$(pwd -P)" = "$lab" ] && [ ! -e output/disposable.txt ] && [ ! -L output/disposable.txt ] || exit 1
[ -d output ] && [ ! -L output ] && [ -O output ] && [ -f input/sample.txt ] && [ ! -L input/sample.txt ] || exit 1
[ "$(realpath -e -- output)" = "$lab/output" ] || exit 1
[ "$(realpath -e -- input/sample.txt)" = "$lab/input/sample.txt" ] || exit 1
cp -- input/sample.txt output/disposable.txt || exit 1
cmp -s -- input/sample.txt output/disposable.txt || exit 1
source_id=$(stat -c '%d:%i' -- input/sample.txt) || exit 1
copy_id=$(stat -c '%d:%i' -- output/disposable.txt) || exit 1
[ "$source_id" != "$copy_id" ] && [ -f output/disposable.txt ] && [ ! -L output/disposable.txt ] && [ -O output/disposable.txt ] || exit 1
before_size=$(stat -c %s -- output/disposable.txt) || exit 1
[ "$before_size" -eq 17 ] || exit 1
printf 'before=%s\n' "$before_size"
: > output/disposable.txt || exit 1
after_size=$(stat -c %s -- output/disposable.txt) || exit 1
source_size=$(stat -c %s -- input/sample.txt) || exit 1
[ "$after_size" -eq 0 ] && [ "$source_size" -eq 17 ] || exit 1
printf 'after=%s source=%s\n' "$after_size" "$source_size"
```

Expected stdout: `before=17` then `after=0 source=17`, both LF-terminated. Verify zero-byte disposable file and protected source checksum. Explain opening/truncation before the builtin's work. Do not use this recipe on another path. Retain the empty disposable copy only until the scoped cleanup below.

### G03 — Distinguish aggregate and component statuses

Hypothesis: a pipeline may appear successful although the producer failed. Use a finite synthetic producer returning 4 and a successful consumer; choose different values in D19 and D38. Each subexperiment runs in a subshell so the invoking shell option state does not change. Capture both status types in one assignment immediately.

```bash
(
    set +e
    set +o pipefail
    (printf 'bounded\n'; exit 4) | cat >/dev/null
    snapshot=("$?" "${PIPESTATUS[@]}")
    printf 'default=%s stages=%s,%s\n' "${snapshot[@]}"
    set -o pipefail
    (printf 'bounded\n'; exit 4) | cat >/dev/null
    snapshot=("$?" "${PIPESTATUS[@]}")
    printf 'pipefail=%s stages=%s,%s\n' "${snapshot[@]}"
)
```

Expected stdout: `default=0 stages=4,0` and `pipefail=4 stages=4,0`. Explain why neither status describes byte correctness. No log writes; `/dev/null` is the standard sink, not a synthetic input. For any failed real pipeline, preserve original evidence and do not simply retry until an exit 0 appears.

### Guided fixture verification and scoped cleanup

The next block applies only to the unchanged guided inventory, **not** to independent drill outputs. Compare against protected baselines using two new named manifests. Inspect all names and confirm there are only the five inputs, four log manifests and the one disposable output. Do not execute the cleanup if other objects exist or a job/session is still active. The command prompts for each named removal. If you decline or a removal fails, stop and reconcile the retained exact objects; never substitute recursive deletion.

```bash
[ "$(pwd -P)" = "$lab" ] && [ ! -L "$lab" ] && [ -O "$lab" ] || exit 1
[ ! -e logs/after.bytes ] && [ ! -L logs/after.bytes ] && [ ! -e logs/after.meta ] && [ ! -L logs/after.meta ] || exit 1
sha256sum -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt input/sentinel.txt > logs/after.bytes || exit 1
stat -c '%d:%i %a %u %g %h %s %Y %n' -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt input/sentinel.txt > logs/after.meta || exit 1
cmp -s -- logs/before.bytes logs/after.bytes || exit 1
cmp -s -- logs/before.meta logs/after.meta || exit 1
printf 'protected inputs unchanged\n'
```

After manually verifying the inventory, save only sanitized evidence in your approved notebook. The final block removes exactly the ten regular files in the guided fixture and then the empty directories. If any directory is not empty, `rmdir` must refuse; inspect rather than escalating. Run only after the preceding checks and manual inspection. It intentionally does not remove additional files from an independent task.

```bash
[ "$(pwd -P)" = "$lab" ] && [ -O "$lab" ] && [ ! -L "$lab" ] || exit 1
rm -i -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt input/sentinel.txt output/disposable.txt logs/before.bytes logs/before.meta logs/after.bytes logs/after.meta || exit 1
rmdir -- input output logs || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$lab" || exit 1
printf 'guided fixture removed\n'
```

For independent attempts, create a fresh fixture with §2, keep a written acquisition ledger (exact relative path, owner, type, purpose), use the owning lab's specific cleanup procedure for any additional resource, compare equivalent before/after manifests, preserve failures, then remove only reviewed exact names interactively and empty directories. If recovery is uncertain, retain the private fixture and seek approved remediation or revert the disposable VM; do not invent a bulk cleanup command. No command from the guided cleanup is an instruction to delete an arbitrary other workspace.

## 4. Independent drills — foundations, navigation and argument boundaries

Start each drill in a fresh admitted fixture unless it is read-only paper review. The scenario, competency/evidence oracle, two hints and transfer task are provided. The actual commands and full repair are intentionally not supplied. Hide hints until a real attempt. Where an oracle names an expected status, you must still obtain it and verify all required state independently. Source IDs identify the owning roadmap entries, not proof of live execution. Use the exact owner lesson and record the source ID actually consulted for your fix.


### D01 — Separate environment layers

**Owner:** [Lesson 01](SC01-Linux-Architecture-Environment-and-Command-Basics/01-linux-distributions-kernel-user-space-and-shell.md); [Lab 01](Labs/01-terminal-navigation-and-help-scavenger-hunt.md). **Roadmap reference IDs:** `K`, `B`, `M`, `O`.

**Scenario and independent task:** A teammate claims the distro release is the kernel version and Bash is the operating system. Inspect only the admitted guest and draw a terminal→shell→utility→kernel path.

**Expected competency and verification oracle:** Record kernel name/release, distro label and current Bash version separately; explain which process requests a system call. Values vary; never publish host identity.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Which layer supplies each observation?
- H2 (mechanism): Consult owner inventory mechanisms, not the host marketing name.

**Transfer attempt:** Compare a clean child Bash and the original Bash: explain what does and does not change.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D02 — Admit a safe lab

**Owner:** [Lesson 02](SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md); [Lab 01](Labs/01-terminal-navigation-and-help-scavenger-hunt.md). **Roadmap reference IDs:** `U`, `W`, `WF`, `APT`, `C`.

**Scenario and independent task:** A proposed workspace is on a Windows host share or belongs to root. Decide whether it is admissible before any write.

**Expected competency and verification oracle:** Record UID nonzero, authorized Linux home, actual environment type and recovery plan; refuse an unsuitable environment; no host changes.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Check the host/guest boundary before path permissions.
- H2 (mechanism): Use the admission checklist in Lab 01 and the module README.

**Transfer attempt:** Compare a container without a TTY and an approved VM; record which live gates are possible.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D03 — Terminal versus interpreter

**Owner:** [Lesson 03](SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md); [Lab 01](Labs/01-terminal-navigation-and-help-scavenger-hunt.md). **Roadmap reference IDs:** `TTY`, `B`, `M`, `C`.

**Scenario and independent task:** A command works in the terminal but the same command under redirected input cannot inspect terminal settings. Compare an admitted interactive shell and a child with stdin from `/dev/null`.

**Expected competency and verification oracle:** Record actual stdin-terminal status and shell flags; explain why neither proves the full controlling-terminal relationship. Non-TTY check returns 1 on GNU tty.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Inspect the input descriptor, not the window appearance.
- H2 (mechanism): Use a read-only terminal query and inspect the shell's interactive flag.

**Transfer attempt:** Compare an interactive child and a noninteractive child without changing terminal modes.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D04 — Arguments versus options

**Owner:** [Lesson 04](SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md); [Lab 01](Labs/01-terminal-navigation-and-help-scavenger-hunt.md). **Roadmap reference IDs:** `B`, `M`, `C`.

**Scenario and independent task:** A teammate treats `-note.txt` as an option rather than a filename. In `input/`, design a safe read-only command for that exact file.

**Expected competency and verification oracle:** Predict argument vector and verify `dash` plus LF; no file change. Explain option delimiter compatibility and immediate status.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Draw the command name, option and operand slots.
- H2 (mechanism): Use an explicit relative path or the documented delimiter; test via a literal formatter first.

**Transfer attempt:** Read `with space.txt` while preserving its single operand.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D05 — Find authoritative command help

**Owner:** [Lesson 05](SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md); [Lab 01](Labs/01-terminal-navigation-and-help-scavenger-hunt.md). **Roadmap reference IDs:** `B`, `M`, `MAN`, `C`, `INFO`.

**Scenario and independent task:** You need to discover a way to list hidden names without copying a tutorial. Compare builtin help, external help, manual lookup, Info and short-description search.

**Expected competency and verification oracle:** For each available tool record provider, version or section, relevant option, status and rationale; missing docs/index is pending, not missing executable. Verify hidden entry is visible; no index rebuild.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Builtin and external utility documentation differ.
- H2 (mechanism): Compare manual sections and the provider's local synopsis; route unavailable tools to Lab 01.

**Transfer attempt:** Find the documented byte-comparison status convention without consulting this drill's hints.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D06 — Sanitized environment inventory

**Owner:** [Lesson 06](SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md); [Lab 01](Labs/01-terminal-navigation-and-help-scavenger-hunt.md). **Roadmap reference IDs:** `C`, `O`, `K`.

**Scenario and independent task:** An onboarding record confuses login name, effective identity, host name, architecture and distro. Gather minimum read-only evidence.

**Expected competency and verification oracle:** Record effective UID, kernel release and architecture, distro identifier; redact username/hostname and real paths. Explain why guest hostname is not physical host proof.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Which identity does the process use for authorization?
- H2 (mechanism): Separate kernel observation from distro-provided text.

**Transfer attempt:** Compare output in a clean child shell without printing the complete environment.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D07 — Wrong directory after failed cd

**Owner:** [Lesson 07](SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md); [Lab 01](Labs/01-terminal-navigation-and-help-scavenger-hunt.md). **Roadmap reference IDs:** `B`, `M`, `C`, `PATH`.

**Scenario and independent task:** In the fixture root, a missing `input/not-there` was requested; a teammate wants to create a marker next. Run only the failed navigation probe and stop writes until location is known.

**Expected competency and verification oracle:** Nonzero status; physical cwd remains fixture root; no marker. Demonstrate safe navigation into `input` and back.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Does a failed directory change move you somewhere safe?
- H2 (mechanism): Capture status immediately and check physical cwd before composing guarded operations.

**Transfer attempt:** Repeat from `output` with a different absent directory; predict retained cwd.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D08 — Resolve logical and physical paths

**Owner:** [Lesson 08](SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md); [Lab 01](Labs/01-terminal-navigation-and-help-scavenger-hunt.md). **Roadmap reference IDs:** `B`, `C`, `PATH`.

**Scenario and independent task:** A relative link is named `output/ref.txt`; make it only in a fresh admitted fixture, pointing to `../input/sample.txt`, then inspect the link and resolved target.

**Expected competency and verification oracle:** Exact link target text, canonical path to sample, byte equality on read; preserve source and remove only link after inspection. Explain lexical versus actual resolution.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): A relative symlink target is interpreted relative to the link's directory.
- H2 (mechanism): Compare raw link metadata and existing-component canonicalization; check authorization separately.

**Transfer attempt:** Use `../input/absent.txt` for a new dangling link and show existing-target resolution fails.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D09 — Exclusive temporary resource

**Owner:** [Lesson 09](SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md); [Lab 02](Labs/02-safe-file-operations-in-a-sandbox.md). **Roadmap reference IDs:** `C`, `PATH`.

**Scenario and independent task:** A script wants a predictable scratch filename. Acquire one unique private file under `output` and one empty private directory; then safely release both.

**Expected competency and verification oracle:** Owned file mode 600, directory 700 under admitted umask/filesystem; two acquisitions are distinct; exact resources removed, no guessed names.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): A name is not an acquired resource.
- H2 (mechanism): Use the installed secure temporary-object utility; verify status and ownership before use.

**Transfer attempt:** Try exclusive directory creation twice for a fresh exact name; second attempt must refuse.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D10 — Copy, move, link and remove

**Owner:** [Lesson 10](SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md); [Lab 02](Labs/02-safe-file-operations-in-a-sandbox.md). **Roadmap reference IDs:** `C`, `RM`, `LN`, `PATH`.

**Scenario and independent task:** Create a disposable copy of `input/sample.txt`, move only that copy, then make hard and symbolic links to the moved copy. Do not hard-link protected originals.

**Expected competency and verification oracle:** Compare bytes, device/inode, link count and symlink text; distinguish alias from copy. Remove only known newly acquired links and moved copy, then confirm originals unchanged.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Equal content does not imply equal object identity.
- H2 (mechanism): Inspect the parent and destination before each mutation; avoid overwrites and recursive deletion.

**Transfer attempt:** Repeat with `with space.txt`; decline a prompted overwrite on a disposable destination and compare bytes, not status alone.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D11 — Inspect bounded text

**Owner:** [Lesson 11](SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md); [Lab 02](Labs/02-safe-file-operations-in-a-sandbox.md). **Roadmap reference IDs:** `C`, `LESS`, `MORE`.

**Scenario and independent task:** An operator needs the first and last record of sample plus reversed record order, not an unbounded dump. Explore a pager only if available.

**Expected competency and verification oracle:** First `alpha`, last `gamma`, reversed `gamma`, `beta`, `alpha`; three LF-terminated records. Show pager exit on live terminal or mark pending.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Choose a viewer by output need, not familiarity.
- H2 (mechanism): Read local documentation for bounded head/tail and record reversal.

**Transfer attempt:** Repeat using the single-line space filename, then an empty disposable file.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D12 — Identify object before use

**Owner:** [Lesson 12](SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md); [Lab 02](Labs/02-safe-file-operations-in-a-sandbox.md). **Roadmap reference IDs:** `C`, `FILE`, `STAT`, `PATH`.

**Scenario and independent task:** A display name alone cannot tell you whether an object is a regular file or link. Inspect sample, input directory and a newly acquired relative symlink; use file classification if installed.

**Expected competency and verification oracle:** Record type, size 17 for sample, mode, inode and link target; compare resolved and unresolvable links; do not trust content heuristics as authorization.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Which command examines metadata rather than text?
- H2 (mechanism): Compare symlink metadata with dereferenced metadata explicitly.

**Transfer attempt:** Create an owned dangling link to an absent fixture name; predict `realpath -e` failure before inspection.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D13 — Builtin not found by which

**Owner:** [Lesson 13](SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md); [Lab 02](Labs/02-safe-file-operations-in-a-sandbox.md). **Roadmap reference IDs:** `B`, `M`, `WHERE`.

**Scenario and independent task:** A teammate says `cd` is unavailable because external `which` did not find it. Inspect shell resolution and compare optional external lookup.

**Expected competency and verification oracle:** Establish builtin via Bash-native lookup; optional which outcome is provider-dependent; `cd` changes current shell; no install needed.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Can an external path search describe shell-only commands?
- H2 (mechanism): Use the owning lesson to compare `type` and `command -v` with external path search.

**Transfer attempt:** Define a uniquely named synthetic function in a child shell and compare native lookup and external search; exit child.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D14 — Hidden and unmatched glob

**Owner:** [Lesson 14](SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md); [Lab 02](Labs/02-safe-file-operations-in-a-sandbox.md). **Roadmap reference IDs:** `B`, `M`, `C`.

**Scenario and independent task:** Preview `input/*.txt`, `input/.hidden`, and `input/no-match-*.txt` using a literal argument display. Work in a disposable child, not the parent shell.

**Expected competency and verification oracle:** Default C-locale visible txt operands: `input/-note.txt`, `input/sample.txt`, `input/sentinel.txt`, `input/with space.txt`; no-match default literal; nullglob produces zero; dotglob does not make `.hidden` match `*.txt`. No writes.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Predict expansions before any command receives them.
- H2 (mechanism): Inspect shell options; compare default and changed options only in child.

**Transfer attempt:** In a new fixture add a known `.extra.txt` in output and compare matching with dotglob; remove exact file.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D15 — Protect argument boundaries

**Owner:** [Lesson 15](SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md); [Lab 02](Labs/02-safe-file-operations-in-a-sandbox.md). **Roadmap reference IDs:** `B`, `M`, `SCQ`, `QUOTE`.

**Scenario and independent task:** A variable contains `with space.txt`; another contains a literal `*` and another is empty. Build a harmless formatter that shows how many operands arrive.

**Expected competency and verification oracle:** Preserve exactly three arguments including empty and literal star. Contrast unquoted expansion only with harmless printing; no file operations from expanded data.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Which expansion preserves one argument including an empty string?
- H2 (mechanism): Use a fixed output format and inspect boundaries, not rendered spacing.

**Transfer attempt:** Repeat with a leading hyphen and literal backslash in data; explain single versus double quotes.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


## 5. Independent drills — Streams, pipelines and status


### D16 — Separate descriptors

**Owner:** [Lesson 16](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md); [Lab 03](Labs/03-stream-redirection-and-exit-status-experiments.md). **Roadmap reference IDs:** `B`, `M`, `OPEN`, `PIPE`.

**Scenario and independent task:** A synthetic command produces `record` on stdout and `notice` on stderr. Construct a known function emitting these two lines then returning 7; route streams to new named files in output/logs.

**Expected competency and verification oracle:** Separate exact `record\n` and `notice\n` bytes; status 7; no protected input modification; do not capture an intervening command's status.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Draw descriptors 0, 1 and 2.
- H2 (mechanism): Use two distinct redirections and retain the status immediately.

**Transfer attempt:** Repeat with no diagnostic and status 0; verify empty stderr file.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D17 — Empty output after redirection

**Owner:** [Lesson 17](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md); [Lab 03](Labs/03-stream-redirection-and-exit-status-experiments.md). **Roadmap reference IDs:** `B`, `M`, `C`, `OPEN`.

**Scenario and independent task:** A teammate proposes reading a file while redirecting stdout to the same pathname. Paper-trace the dangerous proposal; reproduce truncation ONLY via the isolated guided disposable-copy exercise in §3. Design a safe alternate output.

**Expected competency and verification oracle:** Disposable copy becomes empty, source remains 17 bytes; safe alternate produces the expected first line; compare append vs truncate and descriptor ordering on fresh outputs. No real input is a write target.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): When does the shell open redirection targets relative to execution?
- H2 (mechanism): Draw two descriptor maps; compare fresh outputs with separate original input.

**Transfer attempt:** Create a new output using a quoted here-document containing literal `$HOME`, then inspect its bytes.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D18 — Build a bounded pipeline

**Owner:** [Lesson 18](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md); [Lab 03](Labs/03-stream-redirection-and-exit-status-experiments.md). **Roadmap reference IDs:** `B`, `M`, `C`, `PIPE`, `PL`.

**Scenario and independent task:** Construct a pipeline that takes the first two sample records then the last of those. Also build an explicitly named fresh tee output while showing selected records.

**Expected competency and verification oracle:** Final record `beta`; tee file and displayed records agree; status checked, no source modification. Distinguish byte stream from exit status.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Break the transformation into two independently testable stages.
- H2 (mechanism): Use bounded head/tail and local tee documentation; check both stages when needed.

**Transfer attempt:** Use three input records then select the last two; predict exact LF records.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D19 — Masked failure and chaining

**Owner:** [Lesson 19](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md); [Lab 03](Labs/03-stream-redirection-and-exit-status-experiments.md). **Roadmap reference IDs:** `B`, `M`.

**Scenario and independent task:** A synthetic producer returns 7 after output; a consumer succeeds. Predict aggregate and component statuses; compare default, pipefail and AND/OR sequencing in a child.

**Expected competency and verification oracle:** Default aggregate 0; with pipefail 7; component statuses 7,0. Explain why the A-AND-B-OR-C chain is not always an if/else. No writes.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Which stage determines default status?
- H2 (mechanism): Capture aggregate and component statuses together before another command; refer to §3 method not its solution.

**Transfer attempt:** Both stages fail with 7 and 8; predict rightmost nonzero aggregate.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


## 6. Independent drills — Environment, startup and command resolution


### D20 — Child cannot see shell variable

**Owner:** [Lesson 20](SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md); [Lab 04](Labs/04-environment-path-and-shell-startup-diagnosis.md). **Roadmap reference IDs:** `B`, `M`, `C`.

**Scenario and independent task:** Set only synthetic `DRILL_VALUE=local` inside a clean child shell, then compare local, newly executed child, exported value and per-command override.

**Expected competency and verification oracle:** Before export absent in new Bash; after export `local`; per-command override does not persist in the parent for the external child. Empty vs absent status distinguished.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Shell storage is not automatically exported.
- H2 (mechanism): Inspect only the named synthetic variable with a child and printenv; avoid full environment dumps.

**Transfer attempt:** Use an empty exported value and distinguish from unset without revealing unrelated variables.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D21 — PATH, HOME, SHELL and locale

**Owner:** [Lesson 21](SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md); [Lab 04](Labs/04-environment-path-and-shell-startup-diagnosis.md). **Roadmap reference IDs:** `B`, `M`, `C`, `LOCALE`.

**Scenario and independent task:** Create a new empty directory `output/empty-path` after admission; a controlled child uses it as its only PATH entry; a trusted external utility is no longer discovered. Compare known PATH, HOME, SHELL label and C locale without touching real settings.

**Expected competency and verification oracle:** Lookup fails in empty PATH; restore only child's trusted path and lookup succeeds; record SHELL label not proof of interpreter; C-locale order predictable. Use absolute Bash launch to avoid lost lookup.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Is the problem the executable or the search path?
- H2 (mechanism): Use native lookup before executing anything; local documentation for locale; compare child only.

**Transfer attempt:** Sort the known synthetic tokens `z A 2 10` as separate lines with C locale and explain lexicographic order.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D22 — CI differs from terminal / startup

**Owner:** [Lesson 22](SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md); [Lab 04](Labs/04-environment-path-and-shell-startup-diagnosis.md). **Roadmap reference IDs:** `B`, `M`, `START`.

**Scenario and independent task:** Review a newly written synthetic `output/start.rc` containing only `DRILL_START=fixture` and `export DRILL_START`. Compare admitted child without startup variable and with explicit synthetic BASH_ENV; paper-map login/non-login and interactive modes.

**Expected competency and verification oracle:** Clean child absent, controlled noninteractive child `fixture`; no real startup files sourced or edited, outer variable unchanged. Identify Bash mode, PATH and locale; distinguish documentation-only login trace.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Noninteractive startup can still execute a selected file.
- H2 (mechanism): Use an explicit clean environment and a reviewed synthetic file, not a personal profile. Follow Lab 04 for any live rc exercise.

**Transfer attempt:** Change synthetic marker to `fixture2` in a fresh file and repeat; explain why `--norc` alone is not isolation.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D23 — Recall without history leakage

**Owner:** [Lesson 23](SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md); [Lab 04](Labs/04-environment-path-and-shell-startup-diagnosis.md). **Roadmap reference IDs:** `B`, `M`, `START`.

**Scenario and independent task:** In a dedicated interactive child with history persistence disabled, define a uniquely named synthetic alias and practice completion and reverse search using harmless commands only.

**Expected competency and verification oracle:** Alias resolution and actual expansion demonstrated in interactive Bash; no real histories, credentials or shell profile changes; child exits, parent unchanged. If no TTY, documented-only.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Alias definition and execution are separate events.
- H2 (mechanism): Check current shell mode and builtin alias help; use Lab 04's safe interactive environment.

**Transfer attempt:** Repeat with a different synthetic alias, remove only that alias and verify absence.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D24 — Capture value and status

**Owner:** [Lesson 24](SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md); [Lab 04](Labs/04-environment-path-and-shell-startup-diagnosis.md). **Roadmap reference IDs:** `B`, `M`, `ARITH`.

**Scenario and independent task:** A synthetic command prints two LF-terminated lines and returns 7. Compare command substitution and arithmetic expansion using trusted constants 4,7 and 10,3.

**Expected competency and verification oracle:** Captured multiline value without trailing LF, status 7 retained; sum 11, quotient 3; no untrusted arithmetic input.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Output text is not status.
- H2 (mechanism): Check assignment status immediately; use integer arithmetic only after validation.

**Transfer attempt:** Change to output empty and status 0; distinguish from no output caused by failure.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


## 7. Independent drills — Job control, sessions and interactive tools


### D25 — Owned foreground/background jobs

**Owner:** [Lesson 25](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md); [Lab 05](Labs/05-persistent-terminal-session-and-background-job-lab.md). **Roadmap reference IDs:** `B`, `M`, `C`, `JOB`, `TTY`.

**Scenario and independent task:** Follow Lab 05's dedicated interactive TTY admission. Start only a bounded sleep, verify job/PID, suspend a foreground owned job, resume in background, foreground and collect normal completion. Compare bounded nohup and disown-h only using Lab 05's safe procedure.

**Expected competency and verification oracle:** Same verified job identity across state transitions; normal wait/completion 0; logs and no owned running job at end. Never signal unknown IDs. No disconnect/reboot experiment.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Job number, PID and process group are not interchangeable.
- H2 (mechanism): Inspect job table and exact current process before each transition; if job completed, record that instead of signaling.

**Transfer attempt:** Run another shorter owned sleep; explain why no persistent service or checkpoint guarantee follows.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D26 — Session disappears

**Owner:** [Lesson 26](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md); [Lab 05](Labs/05-persistent-terminal-session-and-background-job-lab.md). **Roadmap reference IDs:** `TMUX`, `SCREEN`, `SCREEN2`, `JOB`.

**Scenario and independent task:** Using the private socket procedure in Lab 05, open ONE uniquely named tmux or Screen session, set a synthetic marker, detach/reattach, verify continuity and close only the owned session.

**Expected competency and verification oracle:** Actual detach/reattach evidence, marker persists, no owned server/session remaining; paper trace when unavailable is pending. Distinguish client detach from server/host shutdown.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Which process holds the pane's shell?
- H2 (mechanism): Consult installed controls and private socket/session selection, not global lists or kill-server.

**Transfer attempt:** On paper compare terminal close and host shutdown; do not perform shutdown or force failures.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D27 — Timestamp versus duration

**Owner:** [Lesson 27](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md); [Lab 05](Labs/05-persistent-terminal-session-and-background-job-lab.md). **Roadmap reference IDs:** `C`, `CAL`, `LOCALE`.

**Scenario and independent task:** A log needs a UTC timestamp; a colleague assumes it measures elapsed work. Inspect actual UTC and format the fixed epoch in a GNU date environment; optional calendar lookup.

**Expected competency and verification oracle:** Fixed epoch `1970-01-01 00:00:00 UTC` in specified format; actual timestamps vary; no clock changes. Mark calendar unavailable if needed.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Timezone display is not clock configuration.
- H2 (mechanism): Use explicit UTC formatting and documented GNU date input; calendar only read-only.

**Transfer attempt:** Format fixed epoch one second later; explain why wall-clock may jump.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D28 — Literal terminal input

**Owner:** [Lesson 28](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md); [Lab 05](Labs/05-persistent-terminal-session-and-background-job-lab.md). **Roadmap reference IDs:** `B`, `M`, `C`.

**Scenario and independent task:** Collect ` two words ` and a literal backslash from bounded synthetic lines. Compare complete and unterminated last line; write a fixed printf format, not a variable format.

**Expected competency and verification oracle:** Preserve leading/trailing space and backslash; complete read 0, partial final line nonzero with data retained; explain echo portability. No secret input.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Default read field splitting and escapes matter.
- H2 (mechanism): Check IFS, raw-read mode and read status; test exact bytes.

**Transfer attempt:** Repeat with an empty complete line versus empty EOF.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D29 — Terminal recovery diagnosis

**Owner:** [Lesson 29](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md); [Lab 05](Labs/05-persistent-terminal-session-and-background-job-lab.md). **Roadmap reference IDs:** `C`, `TTY`, `RESET`.

**Scenario and independent task:** A simulated report says a terminal looks frozen. In an admitted TTY inspect modes without deliberately corrupting them, compare before/after a harmless print; paper-map clear/reset/flow control.

**Expected competency and verification oracle:** Same-TTY mode snapshot unchanged; explain display clearing versus terminal reset versus process state. No forced recovery or unrelated signal. Missing TTY pending.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Is it a running foreground job, display problem or line discipline?
- H2 (mechanism): Use Lab 05's read-only inspection and documented recovery path; stop if real state uncertain.

**Transfer attempt:** Compare non-TTY `stty` diagnostic and status; do not attempt mode changes there.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D43 — Edit a synthetic note safely

**Owner:** [Lesson 43](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md); [Lab 05](Labs/05-persistent-terminal-session-and-background-job-lab.md). **Roadmap reference IDs:** `NANO`, `VIM`.

**Scenario and independent task:** Create a new note only in output, use admitted Nano or Vim with controlled configuration to write `ready` and LF, save and quit. Follow Lab 05 for editor admission.

**Expected competency and verification oracle:** Exact 6 bytes and mode 600 in private fixture, no swap/backup or unexpected files left; live editor proof; missing editor pending.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Editor buffer is not necessarily the saved file.
- H2 (mechanism): Check actual file after save and distinguish modes/quit behavior.

**Transfer attempt:** Independently save `checked` plus LF (8 bytes) to a new target.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


## 8. Independent drills — Bash scripting and control flow


### D30 — Interpreter and invocation

**Owner:** [Lesson 30](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md); [Lab 06](Labs/06-bash-arguments-conditions-loops-and-functions-lab.md). **Roadmap reference IDs:** `B`, `M`, `EXEC`, `C`.

**Scenario and independent task:** Author a small script in output with a Bash shebang, one argument and status 0. Compare explicit Bash invocation and direct execution only after setting permissions on this owned new script.

**Expected competency and verification oracle:** Exact one-line output from both; direct invocation requires executable permission and interpreter; test missing executable permission on disposable script, status 126 under Bash if applicable.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): A filename suffix does not choose interpreter.
- H2 (mechanism): Inspect shebang and mode; never chmod external files.

**Transfer attempt:** Use a portable version under sh; record actual target interpreter.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D31 — Positional parameters and shift

**Owner:** [Lesson 31](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md); [Lab 06](Labs/06-bash-arguments-conditions-loops-and-functions-lab.md). **Roadmap reference IDs:** `B`, `M`, `SCQ`, `QUOTE`.

**Scenario and independent task:** Design a script receiving `two words`, `*`, and empty argument, showing count and consuming one at a time without changing their contents.

**Expected competency and verification oracle:** Initial count 3, then 2,1,0; preserve literal data. Missing shift rejected safely, bounded loop.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Difference between quoted all-arguments and joined string?
- H2 (mechanism): Check count before shifting and retain one argument per iteration.

**Transfer attempt:** Repeat with zero args and an argument beginning with `-`; define usage policy.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D32 — File and numeric tests

**Owner:** [Lesson 32](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md); [Lab 06](Labs/06-bash-arguments-conditions-loops-and-functions-lab.md). **Roadmap reference IDs:** `B`, `M`, `COND`.

**Scenario and independent task:** A validator must accept an existing authorized regular file and integer count 1–3. Use synthetic allowed filename and trusted digit grammar before numeric evaluation.

**Expected competency and verification oracle:** Accept sample/count 1 or 3; reject directory, missing or link and 0,4, nonnumeric. Distinguish false status 1 from invalid expression; no file writes.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): A file test is not a path authorization check.
- H2 (mechanism): Validate grammar before arithmetic, then compare within bounds; check literal versus pattern test.

**Transfer attempt:** Repeat with an empty file and zero-padded text; state whether grammar permits it before testing.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D33 — Conditional modes

**Owner:** [Lesson 33](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md); [Lab 06](Labs/06-bash-arguments-conditions-loops-and-functions-lab.md). **Roadmap reference IDs:** `B`, `M`, `COND`.

**Scenario and independent task:** Design a script accepting exactly one mode `preview` or `check`, rejecting everything else before any write. Each valid mode prints its exact name and returns 0.

**Expected competency and verification oracle:** Two positive cases, missing/extra/unsupported return 2 and diagnostic; no fall-through or dynamic execution.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Describe the decision tree before coding.
- H2 (mechanism): Use an explicit default branch and quoted input; check count first.

**Transfer attempt:** Add a documented `help` mode and rerun old cases independently.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D34 — Bounded iteration

**Owner:** [Lesson 34](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md); [Lab 06](Labs/06-bash-arguments-conditions-loops-and-functions-lab.md). **Roadmap reference IDs:** `B`, `M`, `COND`, `SCQ`.

**Scenario and independent task:** Given three literal names, design a loop that emits each once except a specified skip name; stop safely at exhaustion. Then design a bounded while/until counter on trusted constants.

**Expected competency and verification oracle:** Exact original order minus skip; two emitted, no infinite loop; show break/continue and termination condition in reasoning.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): A loop's exit condition is part of the contract.
- H2 (mechanism): Use a count bounded by array length or fixed maximum, not untrusted arithmetic.

**Transfer attempt:** Repeat with empty list and with all names skipped; verify no spurious record.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D35 — Function output versus return

**Owner:** [Lesson 35](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md); [Lab 06](Labs/06-bash-arguments-conditions-loops-and-functions-lab.md). **Roadmap reference IDs:** `B`, `M`, `C`.

**Scenario and independent task:** Write a small function that prints one known record, returns 7, and uses a local variable with same name as a caller's synthetic variable.

**Expected competency and verification oracle:** Record text exactly, capture status 7, caller's variable unchanged; demonstrate failure masking by a declaration with assignment only as a harmless comparison.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): The output stream and function return value are independent.
- H2 (mechanism): Check status of assignment before any intervening operation; separate declaration and assignment.

**Transfer attempt:** Repeat returning 0 with empty output, explain how to distinguish outcomes.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D36 — Array boundaries and order

**Owner:** [Lesson 36](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md); [Lab 06](Labs/06-bash-arguments-conditions-loops-and-functions-lab.md). **Roadmap reference IDs:** `B`, `M`, `SCQ`, `QUOTE`.

**Scenario and independent task:** Design an indexed array from the three literal arguments in D31, then an associative map of two trusted keys to labels. Print indexed order and look up each known key explicitly.

**Expected competency and verification oracle:** Three elements preserved including empty and `*`; indexed order matches input; no assumption about associative iteration order; absent key handled.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Arrays are not a single whitespace-delimited string.
- H2 (mechanism): Use quoted array expansion and exact fixed keys; confirm Bash version.

**Transfer attempt:** Repeat with an empty indexed array and a duplicate key; define duplicate policy before use.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D37 — Option parser errors

**Owner:** [Lesson 37](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md); [Lab 06](Labs/06-bash-arguments-conditions-loops-and-functions-lab.md). **Roadmap reference IDs:** `B`, `M`.

**Scenario and independent task:** Design a mini CLI with standalone `-h`, optional `-n LABEL` and one literal operand after options. Accept only `demo` or `trial` labels and `sample.txt` or `-note.txt` operands.

**Expected competency and verification oracle:** Valid status 0, invalid/missing option value or count 2; help no writes; `-- -note.txt` preserved; explicitly test attached option value and parse index.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Distinguish missing option argument from missing operand.
- H2 (mechanism): Use getopts parser state then shift parsed options; check label and operand allowlists.

**Transfer attempt:** Test `-ntrial -- -note.txt`, invalid label and `-h` with extra operand under your documented standalone-help contract.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


For this mini CLI the default label is `demo`; help must be standalone, and reject duplicate `-n` options. This drill does not replace Lab 06 or Project 02 contracts.


## 9. Independent drills — Reliable, secure and portable scripting


### D38 — Error handling and status masking

**Owner:** [Lesson 38](SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md); [Lab 07](Labs/07-shellcheck-debugging-and-cleanup-lab.md). **Roadmap reference IDs:** `B`, `M`, `SET`, `PL`.

**Scenario and independent task:** A syntax-valid script returns apparent success after producer failure. Design a bounded comparison of default and pipefail, explicit status checks, nounset default and errexit exception in a child.

**Expected competency and verification oracle:** Compare 7,0 stages and aggregate 0 vs 7; demonstrate a tested conditional false does not always trigger errexit; no blind set-e claim.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Which contexts suppress automatic exit?
- H2 (mechanism): Use explicit conditional checks and immediate status capture, not a later echo.

**Transfer attempt:** Repeat with both stages nonzero and with missing optional variable; explain rightmost status.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D39 — Cleanup fails

**Owner:** [Lesson 39](SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md); [Lab 07](Labs/07-shellcheck-debugging-and-cleanup-lab.md). **Roadmap reference IDs:** `B`, `M`, `C`, `SET`.

**Scenario and independent task:** Acquire one exact scratch resource in output; design an EXIT cleanup preserving work status 7. Simulate release failure by explicitly skipping removal in a disposable child, not by changing system permissions or deleting unrelated objects.

**Expected competency and verification oracle:** Successful cleanup leaves none and retains 7; simulated failure retains exact known object, reports diagnostic and keeps primary 7; cleanup-only nonzero per stated local policy. Reconcile known file manually. No wildcard removal.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): What if cleanup changes the last command status?
- H2 (mechanism): Save primary status at trap entry; check acquisition and release separately.

**Transfer attempt:** Repeat with work status 0 and simulated cleanup failure; choose/document a nonzero cleanup-only code.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D40 — Syntax passes, output wrong

**Owner:** [Lesson 40](SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md); [Lab 07](Labs/07-shellcheck-debugging-and-cleanup-lab.md). **Roadmap reference IDs:** `B`, `M`, `SC`, `SCQ`.

**Scenario and independent task:** A supplied defective fragment below uses an unquoted synthetic name in a harmless formatter. Build a script, compare parser success with actual incorrect records, use bounded trace and ShellCheck where available; repair independently.

**Expected competency and verification oracle:** Parser 0 yet two records for one space-containing value; corrected result one exact record. Trace restricted to synthetic data, actual analyzer evidence or pending. Preserve original defective script before correction.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Syntax checks grammar, not semantics.
- H2 (mechanism): Compare actual argument vector with expected one; consult analyzer warning explanations.

**Transfer attempt:** Repeat with literal wildcard and empty input in a fresh script, regression test both.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


Defective specimen (synthetic, not a solution): `name='with space.txt'; printf '<%s>\n' $name`. Treat it as an intentionally incorrect fragment and never extend the defect to file mutation. The observed wrong result is your evidence, not the final repair.


### D41 — Untrusted string contains shell syntax

**Owner:** [Lesson 41](SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md); [Lab 07](Labs/07-shellcheck-debugging-and-cleanup-lab.md). **Roadmap reference IDs:** `B`, `M`, `SCQ`, `PATH`.

**Scenario and independent task:** Use inert text `$(printf SHOULD_NOT_RUN)` as a data value, never evaluate it. Build a validator accepting only fixed modes and known file names; compare safe literal printing with rejection of this input.

**Expected competency and verification oracle:** Literal text appears exactly once, no command runs from it; invalid mode/absolute path/traversal rejected before writes. No eval/source/untrusted shell commands.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): A valid quoted string may still be unauthorized as a path.
- H2 (mechanism): Separate allowlist from quoting; fixed format and argument vector; inspect destination before mutation.

**Transfer attempt:** Test a leading-hyphen allowed filename and a metacharacter-containing rejected name; verify sentinel.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


### D42 — Portability and language selection

**Owner:** [Lesson 42](SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md); [Lab 07](Labs/07-shellcheck-debugging-and-cleanup-lab.md). **Roadmap reference IDs:** `B`, `M`, `POSIX`, `SH`, `SC`.

**Scenario and independent task:** Design a portable script emitting each literal argument with a fixed format; run under admitted Bash and actual sh. Compare a Bash-only array fragment via parser check only under sh.

**Expected competency and verification oracle:** Portable outputs byte-identical for space/star/empty; parser result for Bash-specific array recorded per installed sh (dash normally rejects); no claim all sh equal. Explain when richer Python processing is preferable later.

**First hypothesis prompt:** What specific cause would explain the symptom, and what alternative cause would produce similar output? Write an observation that distinguishes them before running a command.

**Graduated hints — reveal only after attempting:**

- H1 (reasoning): Interpreter choice is a requirement, not a filename extension.
- H2 (mechanism): Use owner POSIX baseline and actual provider/version checks; distinguish GNU flags from shell syntax.

**Transfer attempt:** Try a different input order and compare outputs/statuses independently; paper-plan a complex structured-data task without implementing Python.

**Evidence and exit condition:** Record expected versus actual status, output/observation and protected-state checks; explain the causal mechanism, retain the failed attempt and record any live-tool blocker. Reconcile exact new resources before a fresh variant. Do not claim this drill passed from the expected result alone.


## 10. Interleaved engineering diagnosis rounds

These rounds reuse the same skills across scenarios rather than supply new project implementations. Start fresh; choose a minimal discriminating experiment, not a long sequence of guesses. Every round must include a hypothesis, alternate cause, predicted commands, oracle, real evidence, explanation, recovery and a changed input. Use the linked owning project only after attempting your diagnosis; never copy a complete project solution.

| Round | Problem and scope | Expected proof | H1 → H2 | Transfer and owner |
|---|---|---|---|---|
| X01 — Wrong working directory and collision | A synthetic bootstrap reports success after an absent directory change; a destination may be a dangling link. Paper-trace the unsafe proposed write; use only read-only probes and a new exact target. | Cwd and status demonstrate why the write must not run; a dangling link is rejected without changing target/sentinel. | Determine location first → verify object type and exclusive creation. | Change the collision to a regular file; [P01](Projects/01-reproducible-engineering-workspace-bootstrap.md), D07/D08/D09/D12; IDs B,C,PATH. |
| X02 — Argument boundaries and selection | A copy-only organizer's preview splits a space-containing name, and a literal star is mistaken for a selection. Use an inert argument display, no actual copy until validation. | Exact selected arguments, closed allowlist rejection, unchanged input/output on cancellation; no integrated implementation required. | Compare bytes before and after expansion → check exact input grammar and confirmation. | Add an allowed leading-hyphen name and an EOF case; [P02](Projects/02-interactive-dataset-file-organizer-with-safe-bash.md), D04/D14/D15/D28/D41; IDs B,SCQ,QUOTE,PATH. |
| X03 — Output correct but status wrong | A bounded synthetic job returns 7 even though its stdout contains a valid record. A pipeline consumer succeeds. | Separate streams, actual job status and pipeline components, primary outcome distinct from runner failure; no false completion record. | Is data correctness sufficient? → capture status before another command and compare artifact state. | Compare a successful job with simulated cleanup-only failure; [P03](Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md), D16/D19/D38/D39; IDs B,PL,SET. |
| X04 — Local terminal versus CI | A script relies on an alias, exported marker and Bash-specific syntax; clean noninteractive sh behaves differently. Use only a reviewed synthetic file and harmless literal output. | Identify at least two independent causes (interpreter, mode, environment, startup), demonstrate one correction at a time and compare outputs. | Establish actual interpreter first → compare only named synthetic variables and startup modes. | Swap Bash child for installed sh on a portable fragment; D13/D20/D21/D22/D23/D42; IDs B,START,POSIX,SH. |

## 11. Diagnose by evidence rather than guesses

| Observable symptom | Discriminating question | Evidence to collect before mutation | Owner |
|---|---|---|---|
| Missing cwd target | Did navigation succeed? | Immediate status and physical cwd | D07 |
| Space or dash in filename | How many operands actually reached utility? | Literal argument vector, provider synopsis | D04/D15 |
| Hidden or absent matches | What does the shell expand before execution? | Option state and previewed operand count | D14 |
| `which cd` disagreement | What kind of command is being resolved? | Native shell lookup vs optional external lookup | D13 |
| Empty output | Was a target opened before execution? | Fresh disposable file size and descriptor order | D17 |
| Pipeline reports 0 | Which stage returned nonzero? | Immediate aggregate and component statuses | D19/D38 |
| Child lacks marker | Was it exported and inherited? | Named synthetic variable and child status | D20 |
| CI differs | Interpreter, shell mode, startup or environment? | Actual version/mode, trusted PATH, named marker and locale | D21/D22/D42 |
| Job/session vanishes | Client, job, server or host state? | Exact owned job/session identity; no guessed signal | D25/D26 |
| Parser passes but output wrong | Is grammar valid but semantics incorrect? | Independent expected bytes and synthetic trace | D40 |
| Cleanup fails | Which exact resource was acquired? | Primary status, cleanup diagnostic, retained inventory | D39 |
| Input resembles code | Is it data, a valid operation or a path? | Literal argument display, exact allowlist and authorization | D41 |

The matrix is a navigation aid, not an answer key. When symptoms overlap, use one discriminating observation at a time. If a proposed operation is not authorized or its target is unknown, stop even if you think you know the cause. Never diagnose by repeatedly running mutating commands.

## 12. Evidence notebook and remediation register

Copy the blank record for every drill and changed-input attempt. The [learning notes](learning-notes.md) will own conceptual revision; keep failed attempts rather than overwriting them. Sanitize actual paths, usernames, hostnames, complete environment dumps, histories, tokens, keys, process arguments and unrelated session content before saving. A hash proves equality only relative to the known baseline; it does not prove authorization or absence of every side effect.

| Field | Learner record |
|---|---|
| Drill ID, attempt R0/R1/R2/R3, date | |
| Owner lesson/file, roadmap source ID actually consulted | |
| Prerequisites and tool provider/version | |
| Environment, authorization, workspace boundary | |
| Hypothesis and competing explanation | |
| Predicted command and argument boundaries | |
| Expected stdout, stderr, status and state (before execution) | |
| Actual command and sanitized observed outputs/status | |
| Independent byte, metadata or state comparison | |
| Cause, correction and alternative explanation rejected | |
| New exact owned resources, recovery and cleanup | |
| Hint level used, documentation consulted, assistance | |
| Transfer input and regression evidence | |
| Remaining limitations and next review date | |
| Attempt outcome and evidence category | |

For a missing tool use `documented-only/pending live` with the exact reason. For paper cases write `paper trace` rather than a fabricated status. For the given expected values write `expected`; for your actual run write `observed (learner lab)` and retain the evidence. The authoring verification of guided examples is separate and never a learner observation. For deliberately simulated faults identify simulation and actual observed state; distinguish a real permission failure. Do not infer a job status when the workload never ran.

Suggested retrieval rubric (not the module mastery rubric): for each completed drill mark the following dimensions independently as `demonstrated`, `partial`, or `not demonstrated`: accurate initial prediction or documented corrected reasoning, correct command/construct selection, evidence-based diagnosis, independent verification and explanation, safe recovery and fresh transfer. No aggregate score can cancel a safety/evidence failure. Use this routing table.

| Attempt state | Next action |
|---|---|
| Not started | Complete owning lesson and admission. |
| Admission blocked | Resolve environment safely or do documented-only trace. |
| Hint-assisted | Redo closed-book on a changed input. |
| Incorrect diagnosis | Record both hypotheses; use a discriminating observation and owning lab. |
| Incorrect implementation | Preserve failing evidence; repair one cause, run negative/positive regression. |
| Live capability pending | Schedule admitted live revisit; no practical credit from paper trace. |
| Safety or evidence issue | Stop and reconcile state; restore approved environment; re-admit before retry. |
| Independently demonstrated | Repeat at next spaced interval and integrate with project/assessment. |

## 13. Completion and downstream handoff

Track all 43 single-topic drills and four interleaved rounds. A drill is independently demonstrated only if you can explain its cause, select and execute an authorized command or implementation, obtain the correct evidence, reconcile owned state and repeat on changed inputs without hints. Paper cases assess conceptual reasoning only; mandatory live gates remain with the owning lab. This is not an extra 47-item formal mastery exam, and it does not change the lab or project rubric. Do not record a passed module from this bank alone.

- Revisit [Lab 01–07 navigation](Labs/README.md) for practical gaps and the exact live procedure.
- Reuse the [project guide](Projects/README.md) for independent implementation; [project acceptance criteria](Projects/project-acceptance-criteria.md) own the 94 mandatory acceptance groups.
- Consult [command cheat sheet](command-cheat-sheet.md) only after retrieval; consolidate your own findings in [learning notes](learning-notes.md).
- Use [practice questions](practice-questions.md) and the [mastery assessment](mastery-assessment.md) for module-level evaluation when those files are available. Follow the original three-part knowledge, independent practical and project gates.

These techniques prepare you for filesystem administration, text/data processing, remote server management, performance troubleshooting and the integrated Linux capstone. Later data engineering and AI workloads need the same habits: verify command inputs, preserve datasets, distinguish workload failure from runner failure, and record reproducible evidence. Advanced administration, distributed orchestration, networking, performance tooling and model training are outside this file's scope. Do not advance with unresolved mandatory live or safety gates.
