# Linux Fundamentals and Command Line — Learning Notes

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**File:** `learning-notes.md` — module root, scheduled file 60/62  
**Version:** 1.0

## 1. Purpose and how to use these notes

These notes consolidate the mental models, technical relationships, command semantics and engineering decisions from all eight subcategories. They are a revision companion, not a substitute for the 43 lessons, seven labs or three projects. Use [module README](README.md) for navigation, [command cheat sheet](command-cheat-sheet.md) for quick syntax lookup, and [command recall and troubleshooting drills](command-recall-and-troubleshooting-drills.md) for independent diagnosis.

For each revision session:

1. Close the lesson and explain its mechanism in your own words.
2. Draw or predict the command's input, arguments, output, exit status and filesystem effects.
3. Check the installed command documentation.
4. Reproduce the behavior on a fresh synthetic fixture, then change one input and repeat.
5. Record actual sanitized evidence, including failures and corrections, using section 13.
6. Revisit weak concepts before attempting [practice questions](practice-questions.md) and the [mastery assessment](mastery-assessment.md).

Suggested revision cadence: after learning, the next day, three days later, then seven days later. Adapt to observed gaps; this is a study method, not a grading requirement.

### Prerequisite bridges

Reuse the computer architecture, operating system, process, memory, filesystem, terminal, security and virtualization foundations from `01-Computer & Digital Foundation/`. Revisit the preceding Linux overview rather than repeating setup unnecessarily:

- [Learning plan](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md)
- [Lab admission](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md)
- [Stage transition](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md)
- [Command matrix](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md)
- [Documentation register](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md)
- [Safe execution policy](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md)
- [Progress and mastery gates](../00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md)

## 2. Safe revision environment and evidence conventions

Use an admitted normal-user Linux lab (Ubuntu VM, WSL 2 Linux filesystem, or approved native Linux). A container may lack a controlling terminal, manuals or utilities; it is not automatically a security boundary. Avoid host shares, Windows-mounted files such as `/mnt/c`, production systems, customer data, real credentials, privileged commands and real startup-file changes. No cloud, GPU, installation or paid service is required for this notebook.

All runnable examples below assume a trusted GNU/Linux Bash session, default shell options unless explicitly changed, a private workspace with no untrusted concurrent writers, and GNU utilities where specified. Interactive commands require a real authorized TTY. Inspect examples first; do not copy a whole section into a terminal indiscriminately. Missing tools: consult version-matched documentation and record the live exercise as pending rather than substituting an invented result.

**Fixture setup (guided recipe).** Open a dedicated lab shell. Check `id -u`; if it is 0, stop. Confirm `$HOME` is the admitted Linux home, physically within the approved lab filesystem, not a host share or symlink escape. Proceed only after authorization and resource checks.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

If the chain fails, stop. Verify the new physical directory before creating any files. Then run each line, checking success before continuing:

```bash
mkdir -- input output logs
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\n' > 'input/with space.txt'
printf 'hidden\n' > input/.hidden
printf 'dash\n' > input/-note.txt
```

Each numbered runnable example below uses a **fresh fixture**; never re-run output-producing examples over valuable files. The shell opens redirection targets before the command runs. Run status-demonstration commands in a dedicated Bash without errexit or inherited nondefault options; do not disable safeguards in existing scripts. All demonstrations modify only known new synthetic paths, if at all. For a failed setup, preserve owned partial artifacts and reconcile them; never proceed in the previous directory. At the end, record evidence, finish your own jobs, close your own sessions, inspect the fixture and remove only specifically identified synthetic files and empty directories or revert the disposable guest. No recursive deletion. Do not remove unfamiliar files or symlinks' targets.

**Evidence labels:** documented behavior; expected (prediction); illustrative (teaching example); simulated (no live execution); observed in learner lab (actual measured result); supplied artifact (not your independent work); independently reproduced (fresh, unaided test). All example results here are **expected** unless you enter your own observation. A successful run of an example is not proof of your independent competency.

## 3. SC01 — Linux architecture, environment and command basics

### Core mental model

```text
Human → terminal emulator ↔ PTY interface ↔ shell (e.g. Bash)
                                             ├─ builtin/function
                                             └─ external program
                                                     │
                                            system calls
                                                     ↓
                                            Linux kernel
                                                     ↓
                                          CPU / memory / devices
```

The terminal displays output and accepts input; the shell interprets commands. A pseudoterminal (PTY) supplies a terminal-like device interface. Programs and the shell usually execute in user space, and both may request kernel services. A noninteractive script can operate without a terminal. Ubuntu is a distribution: it bundles the Linux kernel, libraries, utilities, package system and defaults; it is not the kernel itself. A console is a system terminal interface, not necessarily a terminal emulator window.

| Lesson | Consolidated principle | Essential recall |
|---|---|---|
| 01 | Distribution versus kernel versus shell; system calls mediate privileged OS services. | `uname -s`, `printf '%s\n' "$BASH_VERSION"` |
| 02 | VM guest, WSL 2 managed Linux environment, native Linux and container have different isolation/lifecycle boundaries. | Check `id -u`, `pwd -P`, `bash --version`; admit environment before writes. |
| 03 | TTY is an interface, shell is a process; nested shells can share one terminal. | `tty`, `printf '%s\n' "$0"`; `tty` may fail for nonterminal stdin. |
| 04 | Shell forms arguments; program parses its own flags and operands. | `ls -l -- input/sample.txt`; capture `$?` immediately. |
| 05 | Documentation follows the implementation and version, not a universal command grammar. | `help cd`, `man 1 ls`, `info coreutils`, `apropos directory`, `whatis ls`, `ls --help`. |
| 06 | Identity, host, machine architecture, kernel and distro are different facts. | `whoami`, `id`, `hostname`, `uname -srm`, `cat /etc/os-release`. |

`whoami` reports the effective user name; `id` reports IDs/groups. `hostname` without arguments reports the configured node name; `uname` describes the running kernel and reported architecture. `/etc/os-release` describes the user-space distribution (fallback `/usr/lib/os-release` if appropriate). Redact names, IDs when sensitive, hostnames and home paths before sharing. The configured host name is not proof of physical machine identity.

Command example: `ls -l -- input/sample.txt` has a command name, a long-listing flag, an end-of-options marker and an operand. `--` is supported by many GNU utilities but not every program. Bash convention: status 0 means command-level success; nonzero meanings depend on command. Bash ordinarily uses 127 for not found and 126 for found but not executable. A false predicate is not necessarily a fault.

**Revision checkpoint:** explain why `cd` is built into the shell, why a kernel version differs from a distribution version, and how to find an unfamiliar option without executing it. If weak, revisit lessons 01–06 and Lab 01.

## 4. SC02 — Filesystem navigation and safe file operations

A path identifies a location in a filesystem namespace; it is not the file's contents. Relative paths depend on the working directory. The current directory belongs to a process; an ordinary child cannot change the parent's directory.

```text
lab/
├── input/
│   ├── sample.txt  ────────────┐
│   ├── with space.txt          │
│   ├── .hidden                 ▼
│   └── -note.txt            inode A → file data
└── output/
    ├── hard.txt ───────────────┘  (if linked to sample)
    ├── sym.txt → ../input/sample.txt  (path stored in symlink)
    └── copy.txt → inode B → separate logical file data
```

The diagram is conceptual. Hard links share an inode within one filesystem; edits through either name affect the same file. Symbolic links have their own inode and a target pathname, which may become invalid. A regular copy has separate logical file contents even if storage internally shares blocks.

| Lesson | Command/construct summary | Important behavior |
|---|---|---|
| 07 | `pwd -P`, `ls -la`, `cd -- input`, `cd ..`, `cd -` | Verify physical location; failed `cd` does not move you. Do not parse `ls` as a filename protocol. |
| 08 | `/`, `.`, `..`, `~`, `"$HOME"` | `/` starts absolute paths; `~` expands in appropriate unquoted contexts; `"~"` is literal. Relative symlink targets resolve from link's containing directory. |
| 09 | `mkdir`, `mkdir -p`, `rmdir`, `touch`, `mktemp -d` | `rmdir` only removes empty directories; `touch` changes timestamps or creates absent files, not truncates; `mktemp` actually creates a unique resource. |
| 10 | `cp -i`, `mv -i`, `ln`, `ln -s`, `rm` | Copy, move, create links, unlink names. Moving across filesystems can require copy/removal. Recursive operations amplify scope; never use recursive or forced removal in these exercises. |
| 11 | `cat`, `tac`, `less`, `more`, `head -n 1`, `tail -n 1` | View known text; use pagers or small samples; `tail -f` continues until stopped. GNU `tac` reverses records. |
| 12 | `file`, `stat`, `stat -L`, `readlink`, `realpath -e` | Type heuristic, metadata, target metadata, stored link text, existing canonical path. Timestamps do not universally reveal creation time. |

**Worked example E1 — identity versus contents (GNU tools).**

```bash
cp -i -- input/sample.txt output/copy.txt
ln -- input/sample.txt output/hard.txt
ln -s -- ../input/sample.txt output/sym.txt
stat -c '%i %h %n' -- input/sample.txt output/copy.txt output/hard.txt
readlink -- output/sym.txt
realpath -e -- output/sym.txt
```

Expected: sample and hard link share inode number and link count; copy differs (compare within the same filesystem); symlink prints the relative target then its resolved path. Check each command before the next. No overwrite should occur in a fresh fixture. Do not confuse link identity, file content and canonical path. If symlink or hard-link support is absent, record pending.

**Safety reasoning:** before a write, establish source, intended destination, current directory, symlink state, collision policy and recovery plan. A quoted path is not necessarily authorized. Canonicalization is a useful check, not a defense against hostile concurrent modification. `rm` does not promise recycle-bin recovery or secure erasure. `cp -i` and `mv -i` are prompts, not security controls. Do not use `cat` on unknown binary data; use `file` and safe metadata inspection first.

**Revision checkpoint:** sketch path resolution from two working directories. Explain why deleting a known symlink name does not delete its target and why copying is different from hard-linking. Revisit 07–12 and Lab 02 for gaps.

## 5. SC03 — Command resolution, expansion and quoting

The shell processes shell syntax before a utility interprets arguments. For typical Bash simple commands, aliases may expand at parse time; after word expansions, an ordinary command name can resolve to a function, builtin or external executable via PATH (with caching and special cases). Explicit paths containing a slash bypass normal PATH lookup.

| Lesson | Core recall | Pitfall |
|---|---|---|
| 13 | `type -a`, `command -v`, `which`, `whereis`, `hash -r` | `which` is usually external path lookup, not authoritative for aliases/functions; `whereis` searches configured locations. |
| 14 | `*`, `?`, `[abc]`, dot files; Bash `nullglob` and `failglob` | Default unmatched glob remains literal; `nullglob` removes it; `failglob` errors. Leading dot and slash have special matching rules. |
| 15 | `'literal'`, `"${variable}"`, `\ `, `"$@"` | Unquoted data may split and glob; quotes protect boundaries but not authorization or option parsing. |

```text
Simplified Bash word processing
parse shell syntax (including alias expansion where enabled)
 → brace expansion
 → tilde / parameter / arithmetic / command substitution
   (process substitution where supported)
 → word splitting where applicable
 → pathname expansion where applicable
 → quote removal → final argument vector
```

Assignments, conditional syntax and quoted contexts have specific rules; do not apply this diagram mechanically to all grammar. Shell globs match filename patterns, not regular expressions. Globs normally exclude leading dot unless explicitly matched or options change. Avoid untrusted PATH entries, including writable directories and implicit current directory from empty PATH elements.

**Worked example E2 — predict argument boundaries.**

```bash
name='input/with space.txt'
printf '<%s>\n' "$name"
printf '<%s>\n' $name
printf '%s\n' '$name' "$name"
( shopt -s nullglob; matches=(input/*.absent); printf '%s\n' "${#matches[@]}" )
```

Expected: first prints one bracketed value; second prints two (`input/with` and `space.txt`) in this fixture under default IFS and options; third prints literal `$name` then its value; final prints 0. The deliberately unquoted expansion is diagnostic only. Never carry that form into a file operation. A literal `*` passed within quotes is an argument, not a glob.

**Revision checkpoint:** predict an argument vector containing spaces, a leading dash, an empty string and a literal asterisk. Explain why quoting, `--` (where supported) and an allowlist address different risks.

## 6. SC04 — Streams, redirection, pipelines and command chaining

Every process can have open resources represented by integer file descriptors. Standard input (0), output (1) and error (2) are conventional interfaces, not fixed devices. Shell redirection selects destinations before command execution; a pipe connects producer and consumer through a bounded kernel buffer.

```text
       fd 0               fd 1              fd 0             fd 1
file ────────► producer ────────► pipe ───────────► consumer ───────► result
                  │                                    │
                 fd 2                                 fd 2
                  ↓                                    ↓
            diagnostics                          diagnostics
```

| Lesson | Syntax / rule | Key distinction |
|---|---|---|
| 16 | `cmd < input`, `cmd > out 2> err` | Bytes on fd 1/2 are not exit codes. |
| 17 | `>`, `>>`, `<`, `2>&1`, `<<'TAG'`, `<<<` | `>` creates/truncates, `>>` appends; descriptor duplication uses the mapping at that moment. Quoted here-doc delimiter suppresses body expansions; here-string is Bash extension. |
| 18 | `producer \| consumer`, `tee FILE`, `tee -a FILE` | By default stderr not piped; tee writes stdout and file; pipeline status normally last command. |
| 19 | `A && B`, `A \|\| B`, `A; B` | B runs on success, failure, or unconditionally respectively (ordinary sequential execution); don't mistake `A && B \|\| C` for universal if/else. |

Redirections are processed in their written order. If original stdout and stderr go to a terminal:

| Form | stdout | stderr |
|---|---|---|
| `>out 2>&1` | out | out |
| `2>&1 >out` | out | original stdout (terminal) |
| `>out 2>err` | out | err |

Never redirect a command's output onto the input file it needs to read. Truncation can occur before any useful command work. `tee` overwrites unless append selected; logging is an additional write, not free or guaranteed.

**Worked example E3 — separate result, diagnostics and failure.**

```bash
bash -c 'printf "result\n"; printf "diagnostic\n" >&2; exit 7' > output/result.txt 2> logs/error.txt
rc=$?
printf 'status=%s\n' "$rc"
cat -- output/result.txt
cat -- logs/error.txt
```

Expected status 7, `result` in the result file, `diagnostic` in the error file. A nonempty output can accompany failure; status plus independent state checks are required.

**Worked example E4 — pipeline truth.**

```bash
bash -c 'set +o pipefail; false | true; printf "default=%s\n" "$?"'
bash -c 'set -o pipefail; false | true; printf "pipefail=%s\n" "$?"'
bash -c 'false | true; printf "components=%s\n" "${PIPESTATUS[*]}"'
```

Expected 0, 1, and component statuses `1 0`. `PIPESTATUS` is Bash-specific and must be captured immediately. With pipefail the pipeline returns the rightmost nonzero status, or zero if none fail. An upstream process may receive SIGPIPE if the consumer closes early; interpret this in the context of the contract.

**Revision checkpoint:** explain both redirection orders, why a pipe may block, why `false | true` can appear successful, and what happens when A succeeds but B fails in `A && B || C`. Use Lab 03 and lesson 38 for remediation.

## 7. SC05 — Environment, configuration and productivity

```text
parent Bash: local variable X, exported variable Y
          │ launches child with exported environment
          ▼
child process: receives Y, not unexported X
          │ modifies its own environment
          └─ no ordinary backward mutation of parent environment
```

| Lesson | Core recall | Engineering implication |
|---|---|---|
| 20 | `NAME=value`, `export NAME`, `env NAME=value cmd`, `printenv NAME`, `unset NAME` | Per-process configuration; no spaces around assignment `=`. Inspect only synthetic values. |
| 21 | `PATH`, `HOME`, `SHELL`, `LANG`, `LC_ALL`, `LC_*`, `locale -a` | PATH order affects resolution; SHELL often login-shell preference, not current interpreter; locale changes formatting/collation. |
| 22 | login versus interactive; profile files, `.bashrc`, `BASH_ENV` | Startup files are executable code; explain terminal/CI differences without editing real profiles. |
| 23 | `history`, Ctrl-R, Tab, `alias`, `unalias` | Review before executing recalled commands; aliases usually interactive and not a script interface. |
| 24 | `$(cmd)`, `$((expression))` | Command substitution captures stdout minus trailing newlines; arithmetic is integer, not floating-point. |

Typical Bash invocation matrix (distribution additions, remote-shell behavior, POSIX mode and special cases exist):

| Invocation | Typical startup behavior |
|---|---|
| Login Bash | `/etc/profile`, then first readable of `~/.bash_profile`, `~/.bash_login`, `~/.profile` |
| Interactive non-login Bash | `~/.bashrc`; distribution may add system rc behavior |
| Ordinary noninteractive Bash | May read the expanded `BASH_ENV` filename |
| Bash as `sh` | Different startup rules; do not assume Bash defaults |

A login file may explicitly source `.bashrc`, but this is not automatic in every configuration. `--noprofile --norc` alone does not suppress `BASH_ENV`. A trusted clean child comparison may use `env -u BASH_ENV bash --noprofile --norc -c '...'` with a fixed reviewed command string. Never source unknown scripts or overwrite real profiles to test this.

**Worked example E5 — inheritance and expansion.**

```bash
(
  unset CLI_REVISION_DEMO
  CLI_REVISION_DEMO=local
  bash -c 'printf "%s\n" "${CLI_REVISION_DEMO-unset}"'
  export CLI_REVISION_DEMO
  env CLI_REVISION_DEMO=temporary bash -c 'printf "%s\n" "$CLI_REVISION_DEMO"'
  printf '%s\n' "$CLI_REVISION_DEMO"
  v=$(printf 'one\ntwo\n\n')
  printf '<%s>\n' "$v"
  printf '%s %s\n' "$((3+4*2))" "$((7/2))"
)
```

Expected `unset`, `temporary`, `local`, a two-line bracketed value (trailing newlines removed), then `11 3`. Assume clean trusted child startup, no allexport. Multiplication precedes addition; integer division truncates toward zero. Do not evaluate untrusted strings in arithmetic or command syntax. Prefer `$(...)` over backticks for readability and nesting.

**Revision checkpoint:** diagnose a command that works interactively but not in CI. Consider interpreter, startup mode, exported values, PATH, working directory and locale. Explain why `export` is not a secrets vault, and why command substitution does not capture stderr by default.

## 8. SC06 — Job control, sessions and interactive utilities

| Lesson | Core recall | Limitation |
|---|---|---|
| 25 | `&`, `$!`, `jobs -l`, `bg`, `fg`, `wait`, `nohup`, `disown` | Job ID is shell-local; PID is a process identifier; nohup does not automatically background; disown is not durable supervision. |
| 26 | `tmux new -s NAME`, `tmux ls`, `tmux attach -t NAME`; `screen -S NAME`, `screen -ls`, `screen -r NAME` | Detaching leaves the multiplexer session running only while its server/host survives. Use unique owned names; no blanket session termination. |
| 27 | `date -u '+%Y-%m-%dT%H:%M:%SZ'`, `date +%s`, `cal` | UTC is a representation of an instant; epoch seconds are useful timestamps; wall-clock differences are not guaranteed monotonic duration. |
| 28 | `printf '%s\n' "$value"`, `echo`, `IFS= read -r line` | Fixed printf format, input as data, preserve backslashes/whitespace, handle EOF. Echo flag/escape behavior varies. |
| 29 | `clear`, `reset`, `stty -a`, `stty -g`, `stty sane` | Display clearing is not credential erasure. Terminal recovery is not OS recovery; requires the appropriate TTY. |
| 43 | `nano FILE`, `vim FILE` | Buffer differs from disk; save and verify actual file. Original lesson 43 is studied here before scripting. |

```text
interactive terminal client ⇄ tmux/screen server ⇄ session/window/pane ⇄ shell/job
           detach ────X              still alive (if server and host remain)
```

Ctrl-Z typically suspends the foreground job; Ctrl-C typically interrupts the foreground process group; job-control support and settings matter. Inspect `jobs -l` before targeting any job. `wait "$pid"` collects status of an owned child; a launched background command is not proof it finished.

**Worked example E6 — bounded background job and timestamp.**

```bash
sleep 1 &
pid=$!
wait "$pid"
rc=$?
printf 'completed=%s\n' "$rc"
TZ=UTC date -d '@0' '+%Y-%m-%d %H:%M:%S %Z'
```

Expected status 0 and `1970-01-01 00:00:00 UTC` under GNU date. The workload is deliberately finite; no long-running compute is needed.

Interactive reference: tmux default Ctrl-B then D detaches; Screen default Ctrl-A then D detaches. Reattach only to the known session and exit its shell when finished. Nano usually Ctrl-O then Enter writes, Ctrl-X exits; use displayed shortcuts for search (version-dependent). Vim `i` inserts, Esc returns to Normal, `/pattern` searches, `u` undoes, `:wq` saves and exits, `:q!` discards unsaved changes only. Use a new fixture note and verify with `cat`; never edit system configuration for revision.

If terminal output stops due to software flow control, Ctrl-Q may resume it. If necessary, in the same owned TTY use `stty sane` or `reset` after diagnosing the problem; these change terminal state and are not exact restoration of prior settings. Do not deliberately corrupt terminal modes. Open a fresh terminal if uncertain. No signaling unknown jobs, killing all sessions, or rebooting for practice.

**Revision checkpoint:** distinguish process, job, terminal, multiplexer session and durable workload recovery. Independently perform Lab 05 on available tools; mark absent tool or TTY live practice pending.

## 9. SC07 — Bash scripting fundamentals and control flow

A script converts a repeatable manual process into an explicit interface: inputs → validation → bounded work → results, diagnostics and status. Write a contract before implementing.

| Lesson | Syntax / concept | Reasoning reminder |
|---|---|---|
| 30 | `#!/usr/bin/env bash`, `bash script.sh`, `./script.sh`, `. script.sh` | Explicit interpreter vs executable permission/shebang vs sourcing in current shell; source only reviewed code. |
| 31 | `$0`, `$1`, `${10}`, `$#`, `"$@"`, `"$*"`, `shift`, `${x:-default}` | Quoted `"$@"` preserves each argument; `"$*"` joins; validate count before shift/access. |
| 32 | `test`, `[ -f "$p" ]`, `[ "$n" -eq 3 ]`, `[[ $x == a* ]]`, `(( n > 0 ))` | Predicates return status, not text; bracket spaces matter; validate numbers before arithmetic. |
| 33 | `if ...; then ...; elif ...; else ...; fi`, `case ... in ... esac` | Branch on command status; case matches patterns; use allowlisted operations. |
| 34 | `for`, `while`, `until`, `break`, `continue` | Bound loops; use `"$@"` and safe arrays, not parsed `ls`; `while IFS= read -r line` needs EOF policy. |
| 35 | `f() { ...; }`, `local`, `return N` | Function output is data; return is status; direct function calls can mutate shell state. |
| 36 | `items=(a 'two words')`, `"${items[@]}"`, `${#items[@]}`, `declare -A` | Bash arrays preserve boundaries, associative arrays need Bash 4+; iteration order not sorted contract. |
| 37 | `getopts ':n:h' opt`, `OPTARG`, `OPTIND`, `shift "$((OPTIND-1))"` | Short options; leading colon handles missing/unknown explicitly; reset OPTIND for repeat parsing in same shell. |

A shebang with `/usr/bin/env bash` finds Bash using PATH; a direct `#!/bin/bash` relies on that location. Explicit `bash file` reads the script regardless of shebang. Direct execution also requires suitable permissions, executable filesystem and interpreter. LF line endings matter on Linux. Sourcing is not equivalent to child execution. Avoid unreviewed or downloaded scripts.

Truth table: for normal test predicates, true means status 0 and false generally status 1. Invalid test syntax may return another nonzero status. `[[ ... ]]` is Bash syntax and its unquoted RHS of `==` is a pattern; quoted RHS makes it literal. `(( expression ))` returns 0 when the arithmetic result is nonzero, 1 when zero (for valid expressions). This is why `((0))` does not mean successful truth.

**Worked example E7 — a small read-only CLI pattern (not a project solution).** Save as `output/preview.sh` only in a new fixture. The here-document is quoted so script variables are not expanded when writing. Run the script explicitly with Bash after syntax review.

```bash
cat > output/preview.sh <<'SCRIPT'
#!/usr/bin/env bash
usage() { printf 'usage: preview.sh [-h] LABEL\n'; }
main() {
  local opt label
  OPTIND=1
  while getopts ':h' opt; do
    case "$opt" in
      h) usage; return 0 ;;
      *) printf 'invalid option\n' >&2; return 2 ;;
    esac
  done
  shift "$((OPTIND-1))"
  if [ "$#" -ne 1 ] || [ -z "${1-}" ]; then
    printf 'one nonempty label required\n' >&2
    return 2
  fi
  label=$1
  local -a names=('alpha' 'two words' '*')
  local name
  for name in "${names[@]}"; do
    printf '%s: <%s>\n' "$label" "$name"
  done
}
main "$@"
SCRIPT
bash -n output/preview.sh && bash output/preview.sh 'demo label'
bash output/preview.sh -h
bash output/preview.sh -z
printf 'invalid status=%s\n' "$?"
```

Expected valid output: three lines prefixed `demo label:` with `<alpha>`, `<two words>`, `<*>`; help returns 0, invalid option returns 2 and diagnostic on stderr. No file writes occur inside the script; creating the script itself is a fixture write. This compact example uses a local array, bounded loop, fixed format, argument count validation and status. It does not implement the assessed workspace, organizer or job runner.

**Revision checkpoint:** draw its control flow and explain how quotes preserve the asterisk. Independently change the test label and verify the exact outputs. Use Lab 06 for additional implementation practice rather than copying this example as your assessment submission.

## 10. SC08 — Reliable, secure and portable scripting

| Lesson | Key mechanism | Reliability consequence |
|---|---|---|
| 38 | `set -e`, `set -u`, `set -o pipefail`, explicit `if` and status capture | errexit has contextual exceptions; nounset is not validation; pipefail does not check semantic correctness. |
| 39 | `mktemp`, `trap cleanup EXIT`, INT/TERM handlers | Release owned temporary resources and retain primary status; SIGKILL/power failure cannot be trapped. |
| 40 | `bash -n`, `bash -x`, `shellcheck` | Parsing, tracing and static analysis are different from functional tests. Trace synthetic data only. |
| 41 | Quote data, fixed command, arrays, option delimiter, allowlist and path policy | No `eval` or shell program constructed from untrusted input; validation and authorization remain essential. |
| 42 | `sh` portable subset, Bash extensions, Python selection | Match interpreter and actual utility implementations; do not claim portability based on shebang alone. |

### Failure model

```text
validate → acquire resources → execute → verify results → report status
                │                 │           │
                └──── failure ────┴───────────┘
                                    ↓
                        cleanup owned resources
                         preserve primary status
                         document unresolved state
```

`set -e` does not exit for every false status: tests in `if`/`while`/`until`, parts of AND/OR lists and pipelines, negation and some function/subshell contexts affect behavior. Explicit checks are important where a failure changes correctness. Capture status using `rc=$?` immediately, or `if cmd; then ...; else rc=$?; ...; fi`; `if ! cmd` inverts the status and is not the way to capture the original failure inside its branch.

**Worked example E8 — controlled failure with cleanup.** Run only in a fresh fixture, in a child script; the scratch path is created within the owned directory. No recursive deletion, no untrusted paths. A missing scratch during cleanup is treated as an operational cleanup issue by this simple example; the script preserves a primary failure.

```bash
cat > output/cleanup-demo.sh <<'SCRIPT'
#!/usr/bin/env bash
umask 077
tmp=$(mktemp -- output/revision.XXXXXXXX) || exit 1
cleanup() {
  local rc=$?
  trap - EXIT
  if ! rm -- "$tmp"; then
    printf 'scratch cleanup failed\n' >&2
    if [ "$rc" -eq 0 ]; then rc=1; fi
  fi
  exit "$rc"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
printf 'synthetic scratch\n' > "$tmp" || exit 1
case "${1-}" in
  ok) exit 0 ;;
  fail) exit 7 ;;
  *) exit 2 ;;
esac
SCRIPT
bash -n output/cleanup-demo.sh
bash output/cleanup-demo.sh ok
printf 'ok=%s\n' "$?"
bash output/cleanup-demo.sh fail
printf 'fail=%s\n' "$?"
ls -a -- output
```

Expected statuses 0 and 7; no owned `revision.*` scratch remains. This is a single-user demonstration, not race-safe hostile-directory cleanup. Trap setup itself has a small interruption window; abrupt termination can leave scratch, so reconcile only identified owned resources after restart. For a cleanup that may run more than once, design an explicit already-removed policy and ensure no reused name is removed. Do not simulate destructive signals or tamper with cleanup permissions for this revision.

**Worked example E9 — data is not executable syntax.**

```bash
arg='$(printf INJECTED); *'
printf 'literal=<%s>\n' "$arg"
paths=('input/with space.txt' 'input/-note.txt')
for path in "${paths[@]}"; do
  head -n 1 -- "$path"
done
```

Expected literal metacharacters, then `one` and `dash`. The variable's contents are not re-parsed as shell syntax in this normal quoted expansion. Never test an unsafe eval counterpart. For user-selected operations validate against a fixed allowlist. For paths enforce authorized root, file type, symlink/collision policy and single-user assumptions; `--` does not stop traversal. Fixed format `printf '%s\n' "$value"` avoids interpreting untrusted format strings.

### Portability decision

| Need | Choose | Trade-off |
|---|---|---|
| Small wrapper using broadly supported shell syntax and target utilities | `sh` | Fewer language features; still test each target utility. |
| Local GNU/Linux automation requiring arrays or Bash conditionals | Bash | Clear argument handling; requires compatible Bash version. |
| Complex structured data, many states, robust path APIs, extensive tests or concurrency | Python (later discipline) | Additional runtime/dependencies; often more maintainable for complex logic. |

Portable baseline: `[ ]`, `case`, `for`, `while`, `$(...)`, quoted `"$@"`, `printf`; avoid Bash arrays, `[[ ]]`, `<<<`, `source` and Bash-specific variables in a broadly portable `sh` script. Do not assume pipefail exists in deployed `sh`; verify the target. POSIX compatibility of shell grammar does not guarantee GNU flags elsewhere. No universal portability certification follows from two local shell runs.

**Worked example E10 — portable subset.**

```bash
cat > output/portable.sh <<'SCRIPT'
#!/bin/sh
for arg in "$@"; do
  printf '<%s>\n' "$arg"
done
SCRIPT
sh -n output/portable.sh
sh output/portable.sh 'two words' '*'
bash output/portable.sh 'two words' '*'
```

Expected two literal lines in both shells. Verify target implementations, not just syntax. 

**Revision checkpoint:** explain why strict mode, static analysis and exit status alone cannot guarantee correctness. Design a failure test for an unset input, upstream failure, invalid path and cleanup failure, without using real system files.

## 11. Cross-topic troubleshooting and engineering judgment

Use this diagnostic order rather than trying random commands.

```text
unexpected behavior
 → stop unsafe writes; record expected result and observed result
 → check account / authorized environment / cwd
 → identify interpreter, version, command resolution and arguments
 → inspect path, file type, link, destination and permissions
 → separate stdout / stderr / immediate status; inspect pipeline stages
 → reproduce on minimal synthetic data
 → change one cause, retest success AND failure
 → verify state and cleanup; document or escalate
```

| Symptom | Likely layer to investigate | Verify before concluding |
|---|---|---|
| Wrong directory | SC02 / SC04 | `pwd -P`, failed cd status, dependent writes prevented |
| Command not found | SC01 / SC03 / SC05 | `type`, `command -v`, PATH and correct implementation |
| Filename breaks at space | SC03 / SC07 | Compare predicted argument boundaries, fixed format output |
| Empty output or missing error | SC04 | Redirection order, file truncation, stdout/stderr separately |
| Pipeline reports success after upstream failure | SC04 / SC08 | Component statuses, pipefail, expected content |
| Script works in terminal only | SC05 / SC07 | Login/interactive mode, interpreter, exported vars, cwd |
| Background work disappears | SC06 | Owned job/session and host lifecycle; no durability claim |
| Syntax check passes but results wrong | SC07 / SC08 | Independent expected output/state and negative cases |
| Unexpected temporary file remains | SC08 | Owned manifest, primary status, cleanup result; no wildcard cleanup |
| Permission or resource issue persists | Scope boundary | Stop and use module 02 or 05, not sudo or random repair. |

For example, a successful ML job-launch wrapper is not proof of successful training; a data-organizer reporting 0 does not prove every input is preserved; a deployment command completing does not prove the service is healthy. These are applications of the same mechanism: separate **process result, artifact correctness and business outcome**. This module teaches the first two on synthetic fixtures.

| Engineering choice | Benefit | Cost / limit |
|---|---|---|
| Pipes vs intermediate files | Less disk I/O and composable streaming | Harder inspection, error propagation, backpressure; retained intermediate file can aid diagnosis. |
| Interactive prompts vs explicit batch contract | Human oversight | Prompts can hang unattended jobs; predictable flags and failure policy suit automation. |
| Temporary workspace vs persistent evidence | Clean isolation convention | Must preserve sanitized evidence and reconcile stale resources. |
| Quoting vs semantic validation | Argument integrity | Neither alone proves ownership, path safety or allowed operation. |
| Explicit status checks vs blanket errexit | Clear domain-specific failure policy | More code; strict mode can supplement, not replace it. |
| VM vs WSL/native/container | Different isolation, convenience and fidelity | Check host exposure, available TTY, utilities and resource budget. |

## 12. Integration, lab/project revision and downstream boundaries

Use the [lab guide](Labs/README.md) and [project guide](Projects/README.md); the applicable project acceptance criteria, not this notebook, determine project passes.

| Lab | Recall and evidence to retrieve |
|---|---|
| 01 — Terminal navigation and help scavenger hunt | Cwd trace, documented flags, correct command selection and failed-cd case. |
| 02 — Safe file operations in a sandbox | Before/after manifest, link identity, source preservation, collision rejection. |
| 03 — Streams and exit status | Separate output/error files, descriptor prediction and pipeline status matrix. |
| 04 — Environment and startup | Parent/child values, command resolution and isolated startup test. |
| 05 — Sessions and jobs | Owned session detach/reattach, completion status, edit verification and cleanup. |
| 06 — Arguments, loops and functions | CLI contract, valid and invalid argument tests, independent modification. |
| 07 — ShellCheck, debugging and cleanup | Syntax and static reports if available, reproducer/fix, failure and cleanup evidence. |

| Project | Consolidated engineering reasoning | Evidence to retrieve |
|---|---|---|
| 01 — Reproducible engineering workspace bootstrap | Preflight, restricted name, fresh root, documented refusal on collision. | Manifest, repeat/invalid/help tests, no writes outside admitted root. |
| 02 — Interactive dataset file organizer with safe Bash | Preview, input validation, collision refusal, preserve original dataset. | Source/destination manifest and content comparison, invalid-path and no-mutation tests. |
| 03 — Reliable command-line job runner with logs and exit codes | Fixed operation/args, separated streams, UTC log timestamps, failure propagation, owned scratch lifecycle. | Success and failure statuses, log verification, cleanup and reproducibility. |

Retrieve the evidence links in [project acceptance criteria](Projects/project-acceptance-criteria.md). Keep independent work separate from guided examples. A missing tool, unexecuted test or failed prerequisite remains pending; don't award a pass based on a predicted result.

Downstream reuse (not new lessons):

| Subsequent module | Reuse from this module | Deferred depth |
|---|---|---|
| `02-Linux-Filesystem-and-System-Administration/` | Paths, files, links, safe status gates | Permissions, mounts, system services, packages and recovery |
| `03-Linux-Text-and-Data-Processing/` | Streams, quoting, loops and data boundaries | Regex, grep/sed/awk, structured data and larger pipelines |
| `04-Linux-Networking-and-Remote-Server-Management/` | Terminal sessions, environment and safe command habits | SSH, networking, remote administration and TLS |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Jobs, status/log reasoning, reproducible diagnosis | Resource metrics, traces, benchmarking and GPU analysis |
| `06-Integrated-Capstone-and-Linux-Readiness/` | Verified artifacts and remediation evidence | Integrated Linux assessment |

Later software engineering uses reproducible toolchains and CLI contracts; data engineering uses safe dataset paths and streams; DevOps/SRE uses explicit failures, release gates and operational logs; ML/MLOps/GenAI uses experiment wrappers and artifact checks; backend/full-stack/cloud/AI infrastructure uses consistent environments and safe diagnostic evidence. Solution delivery, business strategy, agentic workflow integration and portfolio work benefit from honest claims and controlled evidence. These relationships do not establish production competence by themselves.

## 13. Personal learning notebook and revision tracker

Fill in one record per lesson, lab, project or troubleshooting incident. Do not paste complete environment dumps, actual history, personal paths, secrets or private logs. Retain failed attempts as new entries; do not overwrite them with the corrected result.

### 13.1 Reusable record

```text
Record ID:
Date (UTC or explicitly labeled timezone):
Lesson / exact relative curriculum path:
Activity type: concept / guided / independent / project / remediation
Environment (VM/WSL/native/container; sanitized):
Authorization / fixture boundary / time and resource budget:
Command provider and installed version:
Functional documentation checked (manual section/help):
One-sentence explanation in my own words:
Diagram / mechanism / prediction:
Synthetic input and pre-state:
Command or script (sanitized):
Expected stdout:
Expected stderr:
Expected status:
Expected filesystem/process state:
Actual stdout (redacted):
Actual stderr (redacted):
Actual immediate status:
Actual state and independent verification:
Evidence class and evidence location:
Difference / failure symptom:
Hypothesis and root cause (or unresolved):
Corrected attempt (new record or link):
Success and negative retest:
Cleanup / recovery verification:
Trade-off and security limitation:
Downstream reuse:
Confidence: can explain / can reproduce / needs remediation
Next revision date:
Status: not started / guided / pending / blocked / independent evidence available
```

### 13.2 Illustrative completed record (not learner evidence)

| Field | Example |
|---|---|
| ID / date | SAMPLE-E4 / illustrative, no execution date |
| Lesson | 18 and 38 |
| Explanation | Pipeline status can hide earlier command failures. |
| Predicted command | `false \| true` (pipefail off) |
| Expected stdout/stderr | Both empty |
| Expected status / components | 0 / `1 0` |
| Actual | Not recorded; learner must execute in clean Bash |
| Root cause hypothesis | Final pipeline stage succeeds even though first fails. |
| Corrected attempt | Compare with pipefail enabled in separate child; predict status 1. |
| Independent verification | Pending; verify component statuses immediately and repeat with a different bounded producer. |
| Trade-off / downstream | Explicit checks distinguish expected short reads from genuine failures in CI. |
| Status | Illustrative only; no mastery credit. |

### 13.3 Revision tracker

| Block | Explanation | Guided evidence | Independent evidence | Gap / next revisit |
|---|---|---|---|---|
| SC01 (01–06) | Pending | Pending | Pending | |
| SC02 (07–12) | Pending | Pending | Pending | |
| SC03 (13–15) | Pending | Pending | Pending | |
| SC04 (16–19) | Pending | Pending | Pending | |
| SC05 (20–24) | Pending | Pending | Pending | |
| SC06 (25–29, 43) | Pending | Pending | Pending | |
| SC07 (30–37) | Pending | Pending | Pending | |
| SC08 (38–42) | Pending | Pending | Pending | |
| Labs 01–07 | Pending | Pending | Pending | |
| Projects 01–03 | Pending | Pending | Pending | |

Use the stage progress tracker for formal gates. The empty tracker records no claim about work you have already done; populate from your own evidence.

## 14. Essential glossary

| Term | Definition |
|---|---|
| Kernel | Privileged core providing OS resource management and system call interfaces. |
| Distribution | Packaged operating environment including kernel and user-space software. |
| Shell | Command interpreter and scripting language implementation. |
| Terminal / TTY / PTY | User interface; terminal device interface; virtual paired terminal interface respectively. |
| Process | Running execution context with its own state and resources. |
| CWD | Current working directory of a process. |
| Inode | Filesystem metadata object identified within a filesystem; directory entries associate names with objects. |
| Symlink | Filesystem object storing a target pathname. |
| Hard link | Additional directory entry referencing the same filesystem object. |
| PATH | Ordered directory search list for executable resolution. |
| Argument vector | Sequence of separate command arguments after shell processing. |
| Glob | Shell pathname matching pattern. |
| File descriptor | Small integer index referring to an open resource in a process. |
| Pipe | Byte-stream communication channel with read and write ends. |
| Exit status | Numeric execution outcome used by shell control flow. |
| Environment | Exported name/value strings supplied to a process at execution. |
| Job | Shell-managed command/pipeline group used in job control. |
| Session | In this module, distinguish OS terminal/process session from multiplexer-managed workspace. |
| Shebang | Initial `#!` interpreter directive used for direct script execution on Linux. |
| Trap | Shell handler for specified signals/events, including Bash EXIT. |
| Idempotency | Repeating an operation has the same intended state effect; documented refusal on repetition can be a safe separate policy. |
| Reproducibility | Ability to reproduce defined results from recorded inputs, environment and procedures. |
| Least privilege | Operate with only necessary authorized permissions. |

## 15. Exact lesson navigation

The links below follow the original project tree; lesson 43 remains in SC06. Use the full lesson whenever a recall summary is insufficient.

### `SC01-Linux-Architecture-Environment-and-Command-Basics/`

- [01-linux-distributions-kernel-user-space-and-shell.md](SC01-Linux-Architecture-Environment-and-Command-Basics/01-linux-distributions-kernel-user-space-and-shell.md)
- [02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md](SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md)
- [03-terminal-shell-console-and-tty.md](SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md)
- [04-command-syntax-options-arguments-and-exit-status.md](SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md)
- [05-help-man-info-apropos-whatis-and-command-help.md](SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md)
- [06-whoami-id-hostname-uname-and-os-release.md](SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md)

### `SC02-Filesystem-Navigation-and-Safe-File-Operations/`

- [07-pwd-ls-cd-and-directory-navigation.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md)
- [08-absolute-relative-paths-dot-dot-and-home.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md)
- [09-mkdir-rmdir-touch-and-mktemp.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md)
- [10-cp-mv-ln-and-safe-rm.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md)
- [11-cat-tac-less-more-head-and-tail.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md)
- [12-file-stat-readlink-and-realpath.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md)

### `SC03-Command-Resolution-Expansion-and-Quoting/`

- [13-which-type-command-whereis-and-path.md](SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md)
- [14-shell-expansion-globbing-and-hidden-files.md](SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md)
- [15-single-double-quotes-escaping-and-whitespace.md](SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md)

### `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/`

- [16-stdin-stdout-stderr-and-file-descriptors.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md)
- [17-redirection-append-here-documents-and-here-strings.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md)
- [18-pipes-tee-and-command-composition.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md)
- [19-exit-status-and-command-chaining-and-or-semicolon.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md)

### `SC05-Shell-Environment-Configuration-and-Productivity/`

- [20-shell-variables-export-env-printenv-and-unset.md](SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md)
- [21-path-home-shell-and-locale-configuration.md](SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md)
- [22-bash-startup-files-profile-bashrc-and-login-shells.md](SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md)
- [23-history-reverse-search-tab-completion-and-aliases.md](SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md)
- [24-command-substitution-and-arithmetic-expansion.md](SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md)

### `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/`

- [25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md)
- [26-screen-and-tmux-session-management.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md)
- [27-date-cal-timezones-and-timestamps.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md)
- [28-printf-echo-read-and-terminal-input.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md)
- [29-clear-reset-stty-and-terminal-recovery.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md)
- [43-terminal-text-editing-with-nano-and-vim.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md)

### `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/`

- [30-bash-scripts-shebang-execution-and-arguments.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md)
- [31-bash-parameters-positional-arguments-and-shift.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md)
- [32-bash-test-brackets-comparisons-and-exit-codes.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md)
- [33-bash-if-elif-else-and-case.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md)
- [34-bash-for-while-until-and-loop-control.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md)
- [35-bash-functions-local-variables-and-return-status.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md)
- [36-bash-indexed-and-associative-arrays.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md)
- [37-bash-getopts-and-script-help.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md)

### `SC08-Reliable-Secure-and-Portable-Shell-Scripting/`

- [38-bash-set-options-pipefail-and-error-handling.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md)
- [39-bash-trap-cleanup-and-temporary-files.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md)
- [40-bash-debugging-bash-n-bash-x-and-shellcheck.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md)
- [41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md)
- [42-portable-posix-shell-vs-bash-and-when-to-use-python.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md)


## 16. Readiness for the next learning activity

Before opening the mastery assessment, explain the eight subcategories without relying on a memorized command list; predict and then verify safe commands; build and diagnose bounded Bash scripts independently; retrieve the seven lab and three project evidence records; and identify unresolved safety, compatibility or skill gaps. Review weak areas first. Reading these notes does not pass the module, and the actual assessment determines progression.

Next supporting file: [mastery-assessment.md](mastery-assessment.md). [practice-questions.md](practice-questions.md) provides further independent practice. Follow the prescribed file-design sequence separately from the learner's revision schedule.
