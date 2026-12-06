# Lab 04 — Environment, PATH and Shell Startup Diagnosis

> Discipline: Computer Fundamentals · Stage: Linux Fundamentals · Module: Linux Fundamentals and Command Line  
> Lab ID: L04 · Guided experiments → controlled failures → independent diagnosis → evidence review  
> Suggested active time: 90–135 minutes guided, 45–75 minutes independent, 20–30 minutes review. These are teaching estimates, not deadlines.

## 1. Mission and measurable learning objectives

Imagine a data preprocessing job that prints the correct result when launched from a developer's terminal but fails when invoked by an automated build runner. The command name looks identical. An environment variable seems to exist in the terminal. A colleague proposes adding a directory to PATH and editing `.bashrc` until the job starts working. That would be a poor first response: it changes several variables at once, may expose credentials and may break future shells without establishing the actual cause.

Your task is to reproduce small versions of these failures, isolate one environmental difference at a time and restore a known-good execution context. This laboratory applies the theory from the owning lessons rather than repeating the entire shell configuration curriculum. No real configuration file needs to be edited, sourced or copied.

By the end, you should be able to:

- distinguish a shell variable, an exported environment variable and a one-command environment override;
- predict inheritance into a separately invoked Bash process, compare it with a Bash subshell and explain why a child cannot change ordinary parent-shell variables;
- use `type`, `command -v`, `type -P` and controlled PATH ordering to diagnose command-resolution conflicts;
- identify the difference between `HOME`, `SHELL`, the running interpreter and the current directory;
- classify Bash startup behavior using two independent axes: login and interactive;
- execute a known synthetic startup file using `BASH_ENV` and demonstrate why `--noprofile --norc` alone is insufficient to suppress it;
- compare a synthetic interactive rc configuration with an explicitly clean invocation, and explain the limitations of a login-file simulation;
- inspect installed locales, reproduce deterministic C-locale sorting, detect a missing locale and recover without changing host configuration;
- safely capture command output and command status, distinguish trailing newlines from internal whitespace and compute a small trusted integer expression;
- diagnose a failure independently on new fixtures and verify that parent state and original configuration fixtures remain unchanged.

These capabilities transfer directly to CI build runners, scheduled data jobs, machine-learning experiment launchers, reproducible engineering workspaces and remote development sessions. They do not establish full environment isolation or security against malicious programs. The learning cycle is **predict → isolate → observe → explain → verify recovery**.

## 2. Prerequisites and owning lessons

Complete the Stage 1 overview admission and safety requirements. Demonstrate Lab 01 navigation and Lab 02 safe file operations; reuse Lab 03 immediate status capture and separated diagnostic streams. Use the source IDs below in your evidence record.

| Owning lesson | Practical application |
|---|---|
| [13 — command discovery and PATH](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | Identify selected builtin, function, alias or executable |
| [20 — variables, export, env, printenv, unset](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md) | Compare local and inherited state |
| [21 — PATH, HOME, SHELL and locale](../SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md) | Establish a known execution environment |
| [22 — Bash startup files](../SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md) | Trace login and interactive modes and recover cleanly |
| [23 — history, completion and aliases](../SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md) | Recognize alias conflicts and protect command history |
| [24 — command substitution and arithmetic expansion](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Capture bounded values and verify statuses |

Supporting practice: [Lab 01](01-terminal-navigation-and-help-scavenger-hunt.md), [Lab 02](02-safe-file-operations-in-a-sandbox.md), [Lab 03](03-stream-redirection-and-exit-status-experiments.md) and lesson 15 quoting. Supplied fixture scripts, conditionals and verification recipes are controlled examples, not an independent scripting requirement before lessons 30–37. Later reliable scripting and portability lessons 38–42 deepen the failure and compatibility model. Project 01 will reuse the verified environment contract. Do not introduce package installation, global profile management, virtual environments, CI configuration systems or secret-management platforms here.

Before execution, predict: does an unexported variable appear in `printenv`? Does a login shell have to be interactive? Does `SHELL=/bin/sh` change the current Bash interpreter? Which command will be selected if two directories contain the same executable? Record your initial reasoning; revise it using observed evidence.

## 3. Admission, tools, authorization and execution boundaries

Use an authorized Ubuntu LTS VM, WSL 2 Linux home, native Linux or approved nonprivileged Linux container. Use a normal user and a private, stable local Linux filesystem. WSL learners must not use Windows-mounted drives for these exercises; avoid host shares and real datasets. The lab uses a few kilobytes of synthetic files, short child processes, no network, no accelerator, no package installation and no cloud resources. Allow approximately 1 MiB of free workspace storage; installed tools are assumed. Do not use `sudo`, alter `/etc`, install locales, edit the real home configuration or inspect real history.

| Tool | Role | Requirement |
|---|---|---|
| Bash, `type`, `command`, `hash`, `export`, `unset`, `shopt`, `alias`, `printf`, `source` | Shell state and mode diagnosis | Required |
| GNU `env`, `printenv`, `id`, `mktemp`, `mkdir`, `chmod`, `cat`, `sort`, `ls`, `sha256sum`, `rm`, `rmdir`; `grep` | Isolated environment and fixtures | Required |
| GNU `cmp` (Diffutils), `stat` | Byte and mode verification | Required for recipes |
| `locale` (typically provided by libc utilities) | Locale availability and diagnosis | Required for live locale exercise |
| Approved terminal with controlling TTY | Interactive startup and optional alias practice | Required for live terminal competency |
| Installed help or approved manuals | Confirm options and implementations | Required |

The recipe assumes the approved Linux paths `/usr/bin/env` and `/bin/bash` exist and point to trusted system programs. Verify them using the earlier admission procedure; if different, obtain an approved mapping rather than blindly executing a program of the same name. Verify that `/usr/bin:/bin` is a trusted executable search path in this environment. On platforms without these paths, stop and adapt with the instructor; do not improvise with unknown executables. The controlled `env -i` command below strips inherited environment values, including `BASH_ENV`, `ENV`, `SHELLOPTS` and exported functions. It is not a sandbox: filesystem permissions, current directory, process privileges and open descriptors are not reset by it. A trusted launch context is required before invoking it.

From the approved terminal, start a dedicated shell (do not paste the prompt symbol). Check that HOME is your approved, private Linux home, not a symlink or a host share. For this specific lab, require a canonical absolute home path containing only ASCII letters, digits, underscore, period, hyphen and slash; this avoids a colon changing PATH components or shell-expansion characters being interpreted in BASH_ENV. If the actual home path falls outside this deliberately narrow lab contract, use another approved disposable environment; never rename the real home. Preserve the parent session by not making any assignments in it. The invocation passes only the explicitly listed variables to the new process. Do not capture the real parent's environment wholesale.

```bash
/usr/bin/env -i HOME="$HOME" PATH=/usr/bin:/bin LC_ALL=C TERM=dumb HISTFILE=/dev/null /bin/bash --noprofile --norc -i
```

This block launches the dedicated interactive shell; execute subsequent guided blocks inside it, one block at a time. `TERM=dumb` deliberately avoids dependence on terminal color features. `HISTFILE=/dev/null` prevents ordinary history-file persistence for this session; it does not prevent terminal scrollback or external logging. Do not type credentials or use personal history. The launching environment must itself be trusted; the command does not neutralize malicious loader configuration before `env` starts. No ordinary login or interactive startup file is requested. Never use an unknown rc file.

<!-- guided -->
```bash
id -u
printf 'Bash=%s\n' "$BASH_VERSION"
type env printenv bash locale sort grep sha256sum cmp stat id mktemp mkdir chmod cat ls rm rmdir
printf 'lab shell flags=%s\n' "$-"
```

Confirm nonzero UID, Bash and trusted resolutions. The flags include `i` in your dedicated interactive shell. If the environment is not interactive, noninteractive experiments can still be attempted but terminal activities remain pending. Do not share the user ID, home path, hostname or complete shell environment. Check `help type`, `help command`, `help export`, `help hash`, `help shopt`, `env --help`, `printenv --help`, `sort --help` and `locale --help` in the trusted environment. Do not execute unknown commands merely to find out what they do.

<!-- guided -->
```bash
unset BASH_ENV ENV CDPATH LAB04_VALUE LAB04_START LAB04_RC LAB04_PROFILE
unset HISTFILE
set +e
set +u
set +C
set +o pipefail
set +o history
umask 077
```

These changes are limited to the dedicated shell. Intentional failures must be inspectable, not immediately terminate it. Noclobber is disabled here only for new, explicitly named lab targets. Do not turn it off in a real working session. If any command or identity differs from the expected admission, stop. Only the supplied known scripts and synthetic configuration text may be executed. Do not use `eval`, copy unknown dotfiles, download scripts, export arbitrary credentials, add `.` or empty PATH components, or change the parent shell's environment. Do not run ordinary login Bash to see what happens: system profiles are executable code and may reset even a synthetic HOME.

## 4. Workspace and protected baseline

The variable `lab` will identify a freshly created directory under the approved HOME. First inspect `pwd -P` and confirm that HOME is authorized, exists and is not a symbolic link. If permission or ownership is uncertain, stop. The following is a supplied setup recipe. `mktemp -d` atomically creates a unique directory; `umask 077` prevents group/other access to newly created normal fixture files. The `&&` chain prevents dependent commands from running if a prior step fails. Verify the printed path privately before continuing. If creation fails, do not run subsequent blocks.

<!-- guided -->
```bash
[[ "$HOME" =~ ^/[A-Za-z0-9_./-]+$ && -d "$HOME" && ! -L "$HOME" && -O "$HOME" ]] &&
[[ $(cd -- "$HOME" && pwd -P) == "$HOME" ]] &&
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") &&
cd -- "$lab" && pwd -P &&
mkdir -- input output logs fake-home bin-a bin-b empty
```

The initial directory tree is as follows. The fake home is never the user's real home; it contains only the known files constructed below.

```text
linux-cli.<unique>/
  input/       immutable synthetic input data
  output/      captured results and diagnostics
  logs/        baseline checks and local evidence
  fake-home/   synthetic startup files only
  bin-a/       first version of a harmless executable
  bin-b/       second version of the same executable
  empty/       deliberately empty PATH directory
```

Inspect ownership and mode with `stat -c '%a %F' -- "$lab"`. Expect mode 700 and directory. No subsequent operation should refer to the original HOME configuration files. All fixture creation below must occur in this new directory, with every destination absent. The quoted here-document delimiter keeps the source text literal. Both scripts print a fixed label and do not read arguments, perform writes, or access external resources. Make only those two known files executable (owner execute); no permission changes outside the workspace.

<!-- guided -->
```bash
printf 'z\na\nZ\nA\n10\n2\n' > input/words.txt &&
printf 'keep me\n' > input/sentinel.txt &&
cat > bin-a/lab04-probe <<'END' &&
#!/bin/bash
printf 'implementation=A\n'
END
cat > bin-b/lab04-probe <<'END' &&
#!/bin/bash
printf 'implementation=B\n'
END
chmod u+x -- bin-a/lab04-probe bin-b/lab04-probe
```

If any write failed, do not continue. Inspect the two scripts with `cat` and verify their syntax with `/bin/bash -n` before they can be selected through PATH. These commands are authored fixture recipes and only execute after successful admission. Create the startup files next. The names resemble conventional Bash files solely to demonstrate selection; never replace the user's corresponding files. The fake `.bash_profile` intentionally does **not** source `.bashrc`.

<!-- guided -->
```bash
cat > fake-home/.bashrc <<'END' &&
LAB04_RC=interactive-fixture
alias lab04_alias='printf "alias-fixture\n"'
END
printf 'LAB04_PROFILE=bash-profile-fixture\n' > fake-home/.bash_profile &&
printf 'LAB04_PROFILE=bash-login-fixture\n' > fake-home/.bash_login &&
printf 'LAB04_PROFILE=profile-fixture\n' > fake-home/.profile &&
cat > fake-home/noninteractive.rc <<'END'
LAB04_START=noninteractive-fixture
export LAB04_START
END
```

Verify the exact known fixture contents privately; syntax checks are not a proof of trustworthy behavior for unfamiliar files. In the dedicated shell record selected baseline variables in memory. Keep real path values out of shared evidence. `declare -p` would expose variable values; here it is restricted to five synthetic or non-secret variables and redirected to a private comparison file. The snapshot includes declaration attributes such as export state, not just values. `SHELL` is set to a synthetic label for demonstration later, not taken as evidence about the running shell.

<!-- guided -->
```bash
export SHELL=/bin/bash
LAB04_VALUE=parent-baseline
export -n LAB04_VALUE
baseline_path=$PATH
baseline_home=$HOME
baseline_pwd=$(pwd -P)
declare -p PATH HOME SHELL LC_ALL LAB04_VALUE > logs/environment.before
sha256sum -- input/words.txt input/sentinel.txt bin-a/lab04-probe bin-b/lab04-probe \
  fake-home/.bashrc fake-home/.bash_profile fake-home/.bash_login fake-home/.profile \
  fake-home/noninteractive.rc > logs/fixtures.before
stat -c '%a %d:%i %h %n' -- input/words.txt input/sentinel.txt bin-a/lab04-probe bin-b/lab04-probe \
  fake-home/.bashrc fake-home/.bash_profile fake-home/.bash_login fake-home/.profile \
  fake-home/noninteractive.rc > logs/metadata.before
```

All nine protected regular files should exist; the two executable fixtures should have mode 700 and the others mode 600. Confirm these modes using the private manifest. Only the disposable `output/` and `logs/` receive later writes. SHA-256 equality is a strong content check, not a record of owner, mode, inode or link count, which is why the metadata manifest is separate. A full time-metadata comparison is not appropriate: reading may change access time. These checks assume no hostile concurrent filesystem modifications. Never follow an unexpected link, and never treat a lexical path check as atomic authorization.

## 5. Guided A — Shell variables and environment inheritance

### A1. Compare a shell-local variable with an exported variable

Predict the result before running. A shell's own variable table is not identical to the environment passed to an external process. A parenthesized subshell begins with a copy of shell state, including unexported variables; a separately executed Bash program receives the environment instead. The following block runs in a subshell so its assignments and export changes cannot alter the baseline.

<!-- guided -->
```bash
(
  LAB04_VALUE=local-only
  export -n LAB04_VALUE
  printf 'parent=%s\n' "$LAB04_VALUE"
  ( printf 'subshell=%s\n' "$LAB04_VALUE" )
  /bin/bash --noprofile --norc -c 'printf "new-bash=%s\n" "${LAB04_VALUE-unset}"'
  printenv LAB04_VALUE
  printf 'printenv-status=%s\n' "$?"
  export LAB04_VALUE
  printenv LAB04_VALUE
  /bin/bash --noprofile --norc -c 'printf "exported-child=%s\n" "$LAB04_VALUE"'
  env LAB04_VALUE=one-command /bin/bash --noprofile --norc -c 'printf "override=%s\n" "$LAB04_VALUE"'
  printf 'after-override=%s\n' "$LAB04_VALUE"
  /bin/bash --noprofile --norc -c 'LAB04_VALUE=changed-in-child; printf "child=%s\n" "$LAB04_VALUE"'
  printf 'after-child=%s\n' "$LAB04_VALUE"
  unset LAB04_VALUE
  printf 'after-unset=%s\n' "${LAB04_VALUE-unset}"
)
printf 'baseline=%s\n' "$LAB04_VALUE"
```

Expected stdout (not learner observations):

```text
parent=local-only
subshell=local-only
new-bash=unset
printenv-status=1
local-only
exported-child=local-only
override=one-command
after-override=local-only
child=changed-in-child
after-child=local-only
after-unset=unset
baseline=parent-baseline
```

`printenv` returning 1 for an absent selected name is an expected negative test on the admitted GNU utility. It does not mean the shell variable is absent. Export marks a variable for environment inheritance; it does not send updates backward from the child. A temporary `env NAME=value` affects only the launched command and its descendants. The child changes its own copy. If a variable was previously exported, assigning a new value does not normally remove its export attribute; `export -n` explicitly removes it in Bash. `unset` removes the variable entirely. Record the attribute, value, observation and status separately.

### A2. Distinguish absent and empty values

<!-- guided -->
```bash
(
  unset LAB04_VALUE
  printf 'absent=<%s>\n' "${LAB04_VALUE-unset}"
  export LAB04_VALUE=
  printf 'empty=<%s>\n' "${LAB04_VALUE-unset}"
  printenv LAB04_VALUE
  printf 'empty-printenv-status=%s\n' "$?"
)
```

Expected: `absent=<unset>`, `empty=<>`, one blank line from `printenv`, `empty-printenv-status=0`. Explain why a missing value and a present but empty value may be treated differently by an experiment launcher. Do not apply this test to secrets. Avoid `env` or `printenv` with no operand in a real environment: they may dump sensitive values.

Evidence E01: complete this table using actual synthetic values and immediate statuses; include the difference between `( ... )` and `/bin/bash -c`.

| Scenario | Predicted child value | Actual value | Status / interpretation |
|---|---|---|---|
| Shell-local, new Bash | | | |
| Shell-local, subshell | | | |
| Exported | | | |
| Command-local override | | | |
| Empty exported | | | |
| Recovery to baseline | | | |

## 6. Guided B — PATH resolution and command conflicts

### B1. Reorder two trusted fixture directories

An executable search path is a colon-separated directory list. For ordinary external command names, Bash searches applicable PATH directories, subject to its command hash cache. Aliases are expanded while parsing commands, and shell functions or builtins can take priority over PATH. Absolute or explicit relative executable paths bypass the ordinary name search. PATH is not an authorization mechanism. Only use directories you own for this exercise; they contain a single reviewed executable each. The system portion of PATH is the admitted `/usr/bin:/bin`. Do not add an untrusted directory or a current-directory entry.

<!-- guided -->
```bash
(
  PATH="$lab/bin-a:$lab/bin-b:/usr/bin:/bin"
  hash -r
  type lab04-probe
  [[ $(command -v lab04-probe) == "$lab/bin-a/lab04-probe" ]] && printf 'resolution=A\n'
  lab04-probe
  PATH="$lab/bin-b:$lab/bin-a:/usr/bin:/bin"
  hash -r
  [[ $(command -v lab04-probe) == "$lab/bin-b/lab04-probe" ]] && printf 'resolution=B\n'
  lab04-probe
  "$lab/bin-a/lab04-probe"
)
[[ "$PATH" == "$baseline_path" ]] && printf 'parent-path=unchanged\n'
```

`type` prints a local path, which varies and should be redacted. The stable output after it is:

```text
resolution=A
implementation=A
resolution=B
implementation=B
implementation=A
parent-path=unchanged
```

Assigning PATH in Bash clears remembered command locations; `hash -r` explicitly clears them as an additional diagnostic action confined to the subshell. Do not conclude a cache problem merely from a different executable version; inspect actual resolution and PATH first. After any proposed resolution, check both identity and behavior. A file at the expected path is not automatically safe; the scripts here were constructed and reviewed beforehand.

### B2. A function can shadow an external command

<!-- guided -->
```bash
(
  PATH="$lab/bin-a:/usr/bin:/bin"
  lab04-probe() { printf 'implementation=function\n'; }
  type -t lab04-probe
  lab04-probe
  command lab04-probe
  [[ $(type -P lab04-probe) == "$lab/bin-a/lab04-probe" ]] && printf 'external=A\n'
  unset -f lab04-probe
  lab04-probe
)
```

Expected:

```text
function
implementation=function
implementation=A
external=A
implementation=A
```

`type -t` returns a classification; `type -P` requests executable-path lookup; `command` suppresses shell function lookup for this invocation. It does not generally guarantee an external command (a builtin may still match), and aliases are a parsing concern. The supplied function is a small recipe, not a function-design lesson. Never redefine real tools in your normal shell. Aliases are explored below using a synthetic rc file, not an actual history or startup file.

### B3. Reproduce a missing executable and recover

The `empty/` directory must still be empty. Restrict only a subshell's PATH. Use an absolute Bash executable in a clean environment so an installed command-not-found handler does not influence the negative test. The name `lab04-probe` exists in the two fixture directories but not in `empty/`. Preserve the diagnostic locally, capture the immediate status and check the diagnostic is nonempty. The child can fail without making `rm`, `sort` or other recovery commands unavailable in your dedicated shell.

<!-- guided -->
```bash
/usr/bin/env -i PATH="$lab/empty" LC_ALL=C /bin/bash --noprofile --norc -c '
  command -v lab04-probe
  printf "lookup-status=%s\n" "$?"
  lab04-probe
' 2> logs/missing-command.err
missing_status=$?
printf 'execution-status=%s\n' "$missing_status"
[[ -s logs/missing-command.err ]] && printf 'diagnostic=present\n'
/usr/bin/env -i PATH="$lab/bin-b:/usr/bin:/bin" LC_ALL=C /bin/bash --noprofile --norc -c 'lab04-probe'
[[ "$PATH" == "$baseline_path" ]] && printf 'parent-path=unchanged\n'
```

Expected:

```text
lookup-status=1
execution-status=127
diagnostic=present
implementation=B
parent-path=unchanged
```

The exact stderr wording varies. Exit 127 here means name resolution failed; status 126 often means a command was found but could not execute. Neither should be assumed to describe every possible program failure. Inspect `command -v` and the selected executable before changing PATH. Do not repair your real profiles. Use explicit paths or an isolated invocation with known dependencies. Record E02: two executable orders, function shadowing, missing lookup and recovery, with sanitized path labels A, B and EMPTY.

## 7. Guided C — Bash startup mode and configuration diagnosis

### C1. Construct a two-axis startup table

A login shell is one started with a login-style name or `--login`; an interactive shell accepts interactive input or is forced interactive with `-i`. They are independent properties. An ordinary Bash login shell loads the system profile and then selects the first readable personal login file. It does not automatically read all three personal login files. An interactive non-login Bash normally reads `.bashrc`, with possible distribution-wide rc additions. A noninteractive Bash normally consults `BASH_ENV` if provided in its environment. Invocation as `sh`, remote-shell detection, POSIX mode, privilege differences and distribution builds can change the rules. The matrix below concerns normal, nonprivileged Bash invoked as Bash.

| Login? | Interactive? | Ordinary documented behavior (not the lab's suppressed modes) |
|---|---|---|
| Yes | Yes | System profile, then first readable `.bash_profile`, `.bash_login`, `.profile`; `.bashrc` only if another mechanism reads it |
| No | Yes | Personal `.bashrc`, plus possible distribution-specific system rc |
| Yes | No | Login-file processing because of `--login`; noninteractive `BASH_ENV` may also run |
| No | No | Noninteractive `BASH_ENV` when set; not ordinary personal rc processing |

`--noprofile` suppresses login profile reading; `--norc` suppresses ordinary interactive rc processing; neither necessarily clears `BASH_ENV`. `--rcfile FILE` specifies an alternative personal rc for interactive non-login Bash; a distribution's global rc may still execute. `HOME` is not an isolation boundary. An ordinary login system profile can change PATH, HOME or perform other actions. For this reason no live unsuppressed login shell is launched in this lab. Login-file precedence is a documented and manually simulated exercise, not an observed automatic-login-file selection test.

### C2. Live mode classification with startup suppressed

The following fixed shell program is a supplied, reviewed diagnostic string, not user data. `case $-` checks whether the flag string contains `i`; `shopt -q login_shell` tests the separate login attribute. We pass it to a trusted Bash executable with explicit flags. Do not insert user input into the program string. The `env -i` invocation contains only synthetic home and trusted settings. All profile/rc processing is suppressed here and `BASH_ENV` is absent. On a terminal the two `-i` commands are interactive but execute a finite `-c` program and then exit. Without a controlling TTY, Bash may emit job-control warnings; record those and mark live terminal interaction pending. Never confuse mode flags with TTY availability.

<!-- guided -->
```bash
mode_probe='case $- in *i*) interactive=yes;; *) interactive=no;; esac
if shopt -q login_shell; then login=yes; else login=no; fi
printf "login=%s interactive=%s\n" "$login" "$interactive"'
/usr/bin/env -i HOME="$lab/fake-home" PATH=/usr/bin:/bin LC_ALL=C HISTFILE=/dev/null TERM=dumb /bin/bash --noprofile --norc -c "$mode_probe"
/usr/bin/env -i HOME="$lab/fake-home" PATH=/usr/bin:/bin LC_ALL=C HISTFILE=/dev/null TERM=dumb /bin/bash --noprofile --norc --login -c "$mode_probe"
/usr/bin/env -i HOME="$lab/fake-home" PATH=/usr/bin:/bin LC_ALL=C HISTFILE=/dev/null TERM=dumb /bin/bash --noprofile --norc -i -c "$mode_probe"
/usr/bin/env -i HOME="$lab/fake-home" PATH=/usr/bin:/bin LC_ALL=C HISTFILE=/dev/null TERM=dumb /bin/bash --noprofile --norc --login -i -c "$mode_probe"
```

Expected stdout:

```text
login=no interactive=no
login=yes interactive=no
login=no interactive=yes
login=yes interactive=yes
```

For E03, record both flags for each live invocation and the intentionally suppressed startup rules. The `--login` invocation is not evidence that a profile actually executed. The flags can be inspected independently of the user's actual terminal and configuration. `--noprofile` is essential even with synthetic HOME. If a supposedly clean invocation prints unexpected diagnostics, stop and check admission, flags and the effective executable. Do not expand your inspection to real user files.

### C3. Observe `BASH_ENV` in an isolated noninteractive child

`BASH_ENV` identifies a startup file for noninteractive Bash. Its value can undergo shell expansions and the referenced file executes code before the requested commands. Supply an exact known absolute fixture path. Never use an arbitrary string as a startup file name. Bash does not search PATH for that file. The fixture exports a synthetic marker, which we can observe with a child process.

<!-- guided -->
```bash
/usr/bin/env -i HOME="$lab/fake-home" PATH=/usr/bin:/bin LC_ALL=C \
  BASH_ENV="$lab/fake-home/noninteractive.rc" /bin/bash --noprofile --norc -c '
  printf "startup=%s\n" "${LAB04_START-unset}"
  printenv LAB04_START
'
/usr/bin/env -i HOME="$lab/fake-home" PATH=/usr/bin:/bin LC_ALL=C \
  /bin/bash --noprofile --norc -c 'printf "clean=%s\n" "${LAB04_START-unset}"'
printf 'parent=%s\n' "${LAB04_START-unset}"
```

Expected:

```text
startup=noninteractive-fixture
noninteractive-fixture
clean=unset
parent=unset
```

This is the representative unexpected-startup failure: a child called with `--noprofile --norc` still received the marker because the command-local `BASH_ENV` was present. Removing it from the next child's environment recovered clean behavior. `BASH_ENV` is a trust boundary: its contents can be executable, so do not source a file found through a diagnostic search. The isolated invocation did not modify personal `.bashrc` or profile files. E04: record the exact fixture label, mode flags, startup marker and clean result. Demonstrate why a terminal and an automation runner might disagree without assuming the same system-level cause.

### C4. Interactive rc and alias conflict: explicit fixture source

First use a fully suppressed interactive child, then explicitly source the synthetic rc file within another suppressed interactive child. This is a controlled rc-body experiment, not automatic startup-file selection. The path is passed as `$1` with `lab04` as the synthetic `$0`, not embedded in shell code. Alias expansion occurs at parse time. The commands that query and invoke the alias occupy separate input lines after sourcing; do not put the alias definition and use on a single parsed line. No real history is inspected.

<!-- guided -->
```bash
/usr/bin/env -i HOME="$lab/fake-home" PATH=/usr/bin:/bin LC_ALL=C HISTFILE=/dev/null TERM=dumb \
  /bin/bash --noprofile --norc -i -c 'printf "clean-rc=%s\n" "${LAB04_RC-unset}"'
/usr/bin/env -i HOME="$lab/fake-home" PATH=/usr/bin:/bin LC_ALL=C HISTFILE=/dev/null TERM=dumb \
  /bin/bash --noprofile --norc -i -c '
  source "$1" || exit 1
  printf "manual-rc=%s\n" "$LAB04_RC"
  type -t lab04_alias
  lab04_alias
' lab04 "$lab/fake-home/.bashrc"
printf 'parent-rc=%s\n' "${LAB04_RC-unset}"
```

Expected:

```text
clean-rc=unset
manual-rc=interactive-fixture
alias
alias-fixture
parent-rc=unset
```

For comparison only, a noninteractive child with the same fixture sourced can identify the alias definition with the `alias` builtin while not expanding aliases by default. `type -t` may not report a defined alias when expansion is disabled; ask `alias` directly to distinguish definition from recognition in command resolution. Merely finding an alias does not show it expands in the current parsing mode. The following experiment queries the option rather than attempting an unknown command.

<!-- guided -->
```bash
/usr/bin/env -i HOME="$lab/fake-home" PATH=/usr/bin:/bin LC_ALL=C \
  /bin/bash --noprofile --norc -c '
  source "$1" || exit 1
  alias lab04_alias >/dev/null && printf "alias-definition=present\n"
  if shopt -q expand_aliases; then printf "expand-aliases=yes\n"; else printf "expand-aliases=no\n"; fi
' lab04 "$lab/fake-home/.bashrc"
```

Expected `alias-definition=present` and `expand-aliases=no`. Use functions or reviewed executable scripts for script interfaces, not interactive aliases. E05: record the interactive clean and sourced states, alias classification and expansion option; explain why the same alias may appear unavailable in a script.

**Optional automatic-rc verification gate.** If an instructor or administrator has confirmed the system-wide Bash rc code is safe in this disposable environment, and the synthetic HOME remains isolated, run the following optional block with the exact supplied file. Do not run it on a personal host with unreviewed global startup behavior. Do not modify global rc files or try to suppress them by changing permissions. If authorization is absent, record automatic-rc execution pending and use C4's explicit-source demonstration as partial practice. The optional block intentionally does not use `--norc`, which would suppress rc reading.

<!-- optional -->
```bash
/usr/bin/env -i HOME="$lab/fake-home" PATH=/usr/bin:/bin LC_ALL=C HISTFILE=/dev/null TERM=dumb \
  /bin/bash --noprofile --rcfile "$lab/fake-home/.bashrc" -i -c '
  printf "automatic-rc=%s\n" "${LAB04_RC-unset}"
  type -t lab04_alias
  lab04_alias
'
```

Expected on a compatible admitted environment: `automatic-rc=interactive-fixture`, `alias`, `alias-fixture`. System-wide rc code may add other output or alter shell options; that is an environment-dependent diagnostic, not reason to edit host settings. The real startup files are never written by this procedure. If other effects appear, exit the child, stop and review the approved environment. Record optional evidence only if actually observed.

### C5. Simulate personal login precedence without ordinary login startup

In the documented Bash order, the first readable personal login file is selected. The following supplied simulation tests only three exact files in the synthetic directory. It does not model `/etc/profile`, remote Bash or all Bash startup conditions. It is explicitly manual logic and cannot count as live automatic login-profile testing.

<!-- guided -->
```bash
(
  unset LAB04_PROFILE
  for name in .bash_profile .bash_login .profile; do
    candidate="$lab/fake-home/$name"
    if [[ -f "$candidate" && ! -L "$candidate" && -r "$candidate" ]]; then
      source "$candidate" || exit 1
      printf 'simulated-selected=%s\n' "$name"
      printf 'simulated-marker=%s\n' "$LAB04_PROFILE"
      break
    fi
  done
)
printf 'parent-profile=%s\n' "${LAB04_PROFILE-unset}"
```

Expected `simulated-selected=.bash_profile`, `simulated-marker=bash-profile-fixture`, `parent-profile=unset`. If `.bash_profile` were absent and `.bash_login` readable, the model would choose `.bash_login`; if neither existed and `.profile` were readable, `.profile` would be chosen. Do not rename baseline files for this guided example; the independent exercise provides a new fixture for a changed precedence scenario. Record the matrix in E06 as **documented**, **simulated**, or **observed**, with each classification accurate. A login shell may indirectly load `.bashrc` if a selected profile explicitly sources it. Do not infer this relationship from the file names alone.

## 8. Guided D — HOME, SHELL, locale and deterministic outputs

### D1. Separate environment labels from runtime identity

<!-- guided -->
```bash
/usr/bin/env -i HOME="$lab/fake-home" SHELL=/bin/sh PATH=/usr/bin:/bin LC_ALL=C \
  /bin/bash --noprofile --norc -c '
  printf "SHELL-label=%s\n" "$SHELL"
  if [[ -n ${BASH_VERSION-} ]]; then printf "actual-interpreter=Bash\n"; fi
  [[ $HOME == "$1" ]] && printf "home=synthetic\n"
  [[ $(pwd -P) == "$2" ]] && printf "cwd=workspace\n"
' lab04 "$lab/fake-home" "$baseline_pwd"
```

Expected `SHELL-label=/bin/sh`, `actual-interpreter=Bash`, `home=synthetic`, `cwd=workspace`. The variable SHELL often records a login-shell preference; it is not an interpreter switch. HOME supplies a convention used by programs for locating home resources and startup files; it does not move the process into that directory. `pwd -P` observes the physical current directory. Setting HOME is not a chroot or access-control operation. E07: record three separate labels and the command that proved each.

### D2. Inspect locale availability and compare deterministic sorting

Locale affects collation, character interpretation, formatting and diagnostic language. `LC_ALL` takes precedence over individual `LC_*` values, which override `LANG` for their categories when set. The C locale provides a predictable ordering for these ASCII examples; the POSIX locale is equivalent for the comparison. Other installed locales may produce the same or different results. Do not invent locale availability or force C for multilingual text without evaluating requirements. Use `locale -a` to inventory locally installed locales (not user secrets). Do not generate missing locales, edit `/etc/locale*` or assume a UTF-8 locale name on every platform.

<!-- guided -->
```bash
locale -a
LC_ALL=C locale charmap
LC_ALL=C sort -- input/words.txt > output/sorted-c.txt &&
LC_ALL=POSIX sort -- input/words.txt > output/sorted-posix.txt &&
printf '10\n2\nA\nZ\na\nz\n' > output/expected-sort.txt &&
cmp -s -- output/expected-sort.txt output/sorted-c.txt &&
cmp -s -- output/sorted-c.txt output/sorted-posix.txt &&
cat -- output/sorted-c.txt
```

The locale inventory and charmap name vary. The last six lines must be exactly:

```text
10
2
A
Z
a
z
```

This is lexicographic order, not numeric order (`10` before `2`). Expected file length is 13 bytes: two digits plus newline, followed by five one-character records and their newlines. Confirm the expected file was created independently with fixed bytes, not by rerunning the sort under test. If the command chain stops, inspect the status and compare the two files without treating partial output as success. Optional extension: select an actual installed non-C locale from `locale -a` and compare the same finite input, using a one-command LC_ALL override and a fresh output file; do not require a difference. Avoid adding extra files to the main workspace unless you record them for exact cleanup; use the independent workspace for this extension.

### D3. Missing locale: detect the configuration problem, not just a status

Use an intentionally nonexistent synthetic locale name. First confirm it is not in the installed list; if it happens to exist, stop this activity and choose another instructor-approved synthetic name. `locale` behavior when its requested locale is unavailable depends on the implementation. It may emit a warning yet return success and fall back. Do not rely on exit status alone. This command-local test affects only the invoked process and redirects its diagnostic to a private lab file. Never export the nonexistent locale globally.

<!-- guided -->
```bash
if ! installed_locales=$(locale -a); then
  printf 'stop: locale inventory failed\n' >&2
elif grep -Fxq 'lab04_missing_LOCALE' <<< "$installed_locales"; then
  printf 'stop: choose another synthetic locale\n' >&2
else
  LC_ALL=lab04_missing_LOCALE locale charmap > output/missing-locale.txt 2> logs/missing-locale.err
  locale_status=$?
  printf 'missing-locale-status=%s\n' "$locale_status"
  if [[ -s logs/missing-locale.err ]]; then printf 'locale-diagnostic=present\n'; else printf 'locale-diagnostic=absent\n'; fi
  LC_ALL=C locale charmap
fi
```

The extra `grep -Fxq` performs only literal membership matching on a tiny inventory; verify the admitted utility with `type grep` before using it. Full text filtering belongs to the next Linux text-processing module. If `locale -a` itself fails, stop rather than treat an incomplete inventory as proof of absence. Observe status and diagnostic independently: there is no mandatory exact status for the invalid locale. Recovery uses C only for this example and must succeed. If no locale utility is available, use the paper reasoning and C-sort comparison where supported, mark locale inventory and failure diagnosis pending. E08: record installed availability, predicted and actual order, exact byte comparison, invalid-name status and whether diagnostics appeared. Do not claim a warning was observed if it was absent.

## 9. Guided E — Command substitution, arithmetic and parent-state recovery

### E1. Capture data and status separately

Command substitution runs commands in a subshell environment and substitutes captured stdout, removing trailing newline characters. Internal whitespace remains when the expansion is quoted. Stderr is separate unless explicitly redirected. An assignment containing a command substitution but no command name returns the status of the last substitution. Capture it immediately. Use only bounded synthetic text, fixed formats and trusted arithmetic expressions; never interpret captured output as shell code.

<!-- guided -->
```bash
value=$(printf 'one\ntwo\n\n')
value_status=$?
printf 'captured=<%s>\n' "$value"
printf 'capture-status=%s\n' "$value_status"
failed_value=$(printf 'partial\n'; exit 7)
failed_status=$?
printf 'failed-value=<%s> status=%s\n' "$failed_value" "$failed_status"
if [[ $failed_status -ne 0 ]]; then printf 'result=reject\n'; fi
printf 'total=%s\n' "$((3 + 4 * 2))"
printf 'division=%s\n' "$((7 / 2))"
```

Expected:

```text
captured=<one
two>
capture-status=0
failed-value=<partial> status=7
result=reject
total=11
division=3
```

The literal `exit 7` affects only the substitution's child. It supplies a controlled failure, not an actual runtime outage. The result is rejected even though some stdout was captured. Bash arithmetic evaluates integer expressions with fixed-width arithmetic; integer division truncates toward zero in this example. Avoid feeding unvalidated text into arithmetic expressions or treating numeric-looking strings as code. Detailed validation and failure propagation belong to lessons 32 and 38. E09: record data (including internal newline), status and the decision whether the value may be used. Explain why `printf '%s\n' "$(...)"` could hide the substitution status behind `printf`'s own status.

### E2. Prove parent baseline and protected fixture preservation

All changes to PATH, variable export attributes and startup markers in the experiments should be child-local. The baseline is the dedicated lab shell's selected state, not a dump of the real parent terminal environment. Compare declaration records and exact file bytes through independently recorded manifests. Avoid introducing secrets into this record. These files include local paths; compare privately and report only equality and synthetic labels.

<!-- guided -->
```bash
declare -p PATH HOME SHELL LC_ALL LAB04_VALUE > logs/environment.after
sha256sum -- input/words.txt input/sentinel.txt bin-a/lab04-probe bin-b/lab04-probe \
  fake-home/.bashrc fake-home/.bash_profile fake-home/.bash_login fake-home/.profile \
  fake-home/noninteractive.rc > logs/fixtures.after
stat -c '%a %d:%i %h %n' -- input/words.txt input/sentinel.txt bin-a/lab04-probe bin-b/lab04-probe \
  fake-home/.bashrc fake-home/.bash_profile fake-home/.bash_login fake-home/.profile \
  fake-home/noninteractive.rc > logs/metadata.after
cmp -s -- logs/environment.before logs/environment.after && printf 'environment=unchanged\n'
cmp -s -- logs/fixtures.before logs/fixtures.after && printf 'fixture-bytes=unchanged\n'
cmp -s -- logs/metadata.before logs/metadata.after && printf 'fixture-metadata=unchanged\n'
[[ "$PATH" == "$baseline_path" && "$HOME" == "$baseline_home" && $(pwd -P) == "$baseline_pwd" ]] && printf 'path-home-cwd=unchanged\n'
[[ ! -v LAB04_START && ! -v LAB04_RC && ! -v LAB04_PROFILE && ! -v BASH_ENV && ! -v ENV ]] && printf 'startup-markers=absent\n'
```

All five success labels must appear. These checks cover selected state and nine protected files; they do not prove every process attribute or all files on the host remained unchanged. No operation was intended to access real startup files. Do not read, hash or copy the real profiles to produce evidence. Instead confirm the invocation and path boundaries and the unchanged designated parent shell state. A mismatch means stop and diagnose; do not overwrite the baseline to make it match. Retain the diagnostic privately. The temporary lab contains synthetic data only, but local paths and modes can still reveal system details. Share a sanitized equality record, not the raw manifests.

## 10. Troubleshooting and technical reasoning

When a command works in a terminal but fails in CI, changing a startup file should not be the first intervention. Establish the actual interpreter and its mode, verify the exact command resolution, inspect only the named configuration variables required by the application, and reproduce the problem in a known clean context. Compare one difference at a time. Once the cause is demonstrated, prefer an explicit invocation contract for automation. Global configuration changes require a separate authorized review and backup procedure and are outside this lab.

| Symptom | First safe diagnostic | Reasoning and recovery |
|---|---|---|
| Variable appears in `printf` but not `printenv NAME` | Compare its declaration attribute and selected child value | Shell-local value may not be exported; export only the required synthetic variable in a child or pass a command-local assignment. |
| Child prints an unexpected value | Compare the explicit environment assignments and startup marker | A command-local override or trusted startup fixture may replace inherited values. Re-run with the known explicit environment. |
| Command not found | Save status; use `command -v` and `type` in that context | Search directories or executable permissions may differ. Use the known absolute path or the approved child-only PATH. |
| Wrong implementation selected | Compare `type`, `type -P`, expected path and fixed output label | Check function, alias, executable search order and cache; do not delete competing files. |
| Expected alias unavailable | Check `alias NAME`, `type -t`, interactive flag and `shopt -q expand_aliases` | The alias may not be defined or expansion may be disabled. Do not force interactive startup into unattended jobs merely to reuse an alias. |
| Child runs a startup marker unexpectedly | Compare with `env -i` and the supplied BASH_ENV path | `--noprofile --norc` does not disable BASH_ENV. Never execute unknown configuration to inspect its effect. |
| Login mode true but no fixture marker | Check the mode flags and startup suppression | Login classification does not prove a profile ran. The lab intentionally suppresses ordinary login startup. |
| Synthetic HOME changed but cwd did not | Inspect HOME and `pwd -P` separately | HOME is a value, not a filesystem namespace or a directory change. |
| Locale warning despite status 0 | Check installed locale names and stderr | Implementation may fall back rather than fail; choose a supported locale for the workload. |
| Sorting differs between machines | Compare the declared locale, utility version and exact input bytes | Collation can differ; if bytewise ordering is required, explicitly specify C for the operation. |
| Captured output appears valid after failure | Capture the assignment's status immediately | Partial stdout is possible; reject it and diagnose the actual command before using it. |
| Baseline differs at end | Compare selected declarations and fixture manifests privately | Stop; do not rewrite evidence. Identify the exact changed state; leave unexpected objects for review. |

Reasoning exercises (write your own explanations before looking back at the guided blocks):

1. Why can an unexported variable be available to `( printf ... )` but not to an external Bash process? Draw the two variable tables and direction of inheritance.
2. If the PATH order is reversed but a function with the same command name exists, which resolution mechanisms need inspection? Is `type -P` evidence of what a bare command will execute?
3. How can a child with both `--noprofile` and `--norc` still read configuration? Explain why replacing HOME alone does not eliminate startup risks.
4. Describe a legitimate noninteractive login invocation. Why are the two startup axes not synonyms? What portion of the login-file behavior did this lab actually observe?
5. Why could the user of an internationalized application reasonably reject a global change to `LC_ALL=C` even if it fixes one sorting test?
6. If a child outputs a result and returns 7, what should the consumer do? How would the answer change if the output were partial but the result's status had been accidentally overwritten?
7. What does equality of selected declarations and fixture checksums demonstrate? Which environment or filesystem properties remain unmeasured?
8. Propose a minimal environment contract for a reproducible model evaluation launcher. Specify executable, mode, required named variables, cwd, locale, expected status and output verification, without using any actual credentials or cloud resources.

If the lab shell itself becomes confusing, stop running new commands. Verify you are in the dedicated lab shell, not your ordinary terminal. Exit that lab shell to recover the launching session; use the original clean-launch recipe in Section 3 for a new attempt. A new shell does not remove old files. Recover only known artifacts after checking the physical path and the old workspace inventory. Never search your entire HOME for matching names and delete the results. If uncertain, retain the private workspace and ask an authorized instructor to review it. A completed guided run and an interrupted run are distinct evidence records.

## 11. Guided evidence review and explicit cleanup

Before removing anything, preserve sanitized notes outside the temporary experiment in your approved learning record. Do not copy raw environment snapshots or traces into a shared repository. Use placeholders such as `LAB_ROOT`, `FIXTURE_A`, `FIXTURE_B` and `EMPTY_PATH`. The following evidence template records what you actually did; the expected results are supplied to guide prediction but must not be copied into the actual column. If an activity was not run, write `pending` or `documented only`, as appropriate.

| ID | Required evidence | Predicted | Actual / status | Verified independently? |
|---|---|---|---|---|
| E00 | Environment category, approved user, Bash/utility versions, TTY availability and workspace permissions | | | |
| E01 | Shell-local, exported, empty, absent, override and child mutation table | | | |
| E02 | Resolution A/B, function/executable conflict, missing executable and recovery | | | |
| E03 | Four startup-mode flag pairs with suppression noted | | | |
| E04 | BASH_ENV marker, clean result, no parent marker | | | |
| E05 | Interactive explicit rc and alias behavior; optional automatic rc status | | | |
| E06 | Documented login precedence and manual simulated marker; no automatic claim | | | |
| E07 | HOME, SHELL, actual Bash and cwd observations | | | |
| E08 | C and POSIX byte equality; locale availability, failure and recovery | | | |
| E09 | Substitution output and status, arithmetic result and reject decision | | | |
| E10 | Selected environment declarations and fixture bytes/metadata equality | | | |
| E11 | Cleanup inventory and final absence check | | | |

Evidence sources must distinguish observed learner output, expected output, documented behavior and simulation. Attach no real environment dump, history, usernames, hostnames or actual paths. Do not claim success merely because commands return zero. Include the negative-case diagnosis and a short explanation of the recovery procedure. Keep the source lesson IDs from Section 2 in the record.

Verify the current directory is the exact `lab` directory, then inspect all seven subdirectories and the root. Use `ls -la` including the hidden entries of the synthetic fake home. Expect the four output files and eight log files listed in the cleanup command, two input files, two executable fixtures, five fake-home startup files and an empty `empty/` directory. If you did an optional extension and created another file, identify it separately and account for its exact path. Do not blindly apply the cleanup to an incomplete or changed run. Inspect any unexpected symlink, hard link, owner or file type without following it; stop before deleting if uncertain. Review and confirm every target; the commands below deliberately contain neither wildcard targets nor recursive removal. They remove only the private known fixtures after the evidence has been saved and the comparisons have passed.

<!-- guided -->
```bash
[[ -n ${lab-} && "$lab" == "$baseline_pwd" && $(pwd -P) == "$lab" && -O "$lab" && ! -L "$lab" ]] &&
ls -la -- . input output logs fake-home bin-a bin-b empty
```

Check the exact inventory manually. This listing includes seven subdirectories (input, output, logs, fake-home, bin-a, bin-b, empty); the root is the eighth directory. Do not continue if the prior preservation checks failed. Confirm that the user is authorized to remove all listed files and that no other process is using them. The following cleanup is noninteractive but requires that prior explicit human confirmation. If `rm` reports an error, stop, inspect the remaining names and do not run subsequent dependent commands. No forced removal is used. The root is removed only after all its known child directories are empty.

<!-- guided -->
```bash
[[ -n ${lab-} && "$lab" == "$baseline_pwd" && $(pwd -P) == "$lab" && -O "$lab" && ! -L "$lab" ]] &&
rm -- input/words.txt input/sentinel.txt bin-a/lab04-probe bin-b/lab04-probe \
  fake-home/.bashrc fake-home/.bash_profile fake-home/.bash_login fake-home/.profile fake-home/noninteractive.rc \
  output/sorted-c.txt output/sorted-posix.txt output/expected-sort.txt output/missing-locale.txt \
  logs/environment.before logs/environment.after logs/fixtures.before logs/fixtures.after \
  logs/metadata.before logs/metadata.after logs/missing-command.err logs/missing-locale.err &&
rmdir -- input output logs fake-home bin-a bin-b empty &&
cd -- "$baseline_home" && rmdir -- "$lab" &&
[[ ! -e "$lab" && ! -L "$lab" ]] && printf 'guided-workspace=removed\n'
```

Expected final label: `guided-workspace=removed`. If the locale activity was pending, the two missing-locale files may not exist; inspect the actual inventory and construct an exact list of the files you really created, then remove known empty directories. Do not add `-f` to hide a mismatch. If `rmdir` fails, an unexpected object or another issue may remain; preserve it for review. The guided cleanup does not restore the dedicated shell's entire prior state; it removes the owned resources. Exit the dedicated shell after recording the cleanup result. The launching shell's PATH, startup files and environment were not assigned to or sourced by the lab. A child process normally cannot alter its parent's ordinary variables, but it can write shared files or affect other resources if authorized; that is why the filesystem boundaries matter. Do not treat a child shell as a security sandbox.

## 12. Independent practical assessment — configuration drift incident

Do not use the guided workspace again. Re-enter a dedicated clean shell with the exact admission and safety procedure from Section 3. The following fresh fixture creates a separate scenario with different command names, values and directory names. The setup is a supplied recipe, not the solution. Do not read personal configuration or use real project names. All required independent diagnosis, recovery and cleanup commands are for you to design, using the earlier lessons and evidence templates. Do not inspect the authoring review report for solutions; it contains only author verification of the supplied materials, not learner results.

<!-- independent-setup -->
```bash
unset BASH_ENV ENV CDPATH HISTFILE
set +e
set +u
set +C
set +o history
umask 077
[[ "$HOME" =~ ^/[A-Za-z0-9_./-]+$ && -d "$HOME" && ! -L "$HOME" && -O "$HOME" ]] &&
[[ $(cd -- "$HOME" && pwd -P) == "$HOME" ]] &&
case_dir=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") &&
cd -- "$case_dir" && pwd -P &&
mkdir -- data results diagnostics preferred legacy vacant config-home
```

After verifying the exact physical path, create only these new files and make the two reviewed fixture scripts executable. Stop on unexpected failures. The startup file contains a deliberately different configuration value, not dangerous code. There are only two personal login candidates in this synthetic home. This tests reasoning about precedence without actual automatic login startup.

<!-- independent-setup -->
```bash
printf 'b\nB\n3\n11\na\n' > data/items.txt &&
printf 'independent-sentinel\n' > data/keep.txt &&
cat > preferred/lab04-worker <<'END' &&
#!/bin/bash
printf 'worker=preferred\n'
END
cat > legacy/lab04-worker <<'END' &&
#!/bin/bash
printf 'worker=legacy\n'
END
chmod u+x -- preferred/lab04-worker legacy/lab04-worker &&
printf 'L04_MODE=unexpected\nexport L04_MODE\n' > config-home/task.rc &&
printf 'L04_LOGIN=second-candidate\n' > config-home/.bash_login &&
printf 'L04_LOGIN=third-candidate\n' > config-home/.profile
```

Confirm there are seven protected files, both executable fixtures have mode 700, the other five mode 600, and `results/`, `diagnostics/` and `vacant/` are empty. Construct before-state content and metadata manifests and selected parent-state snapshots privately before further experiments. Do not modify the seven original files. Record the exact names of any new files you create for evidence and recovery. Do not run unknown or dynamically constructed shell code. Use finite known inputs, explicit trusted executable paths and scoped child environment changes. Do not enable any unreviewed system startup code. For missing optional capabilities, document the relevant part as pending instead of substituting a paper trace for a live pass.

### Independent tasks (no supplied command solutions)

| Task | Incident and required result | Required evidence |
|---|---|---|
| I1 | A named value exists in your dedicated shell but is missing in a new Bash process. Demonstrate absent, empty, unexported, exported and one-command override cases with a fresh synthetic variable name. Recover to original parent value and attributes. | Inheritance table, immediate statuses, comparison before and after. |
| I2 | A job selects the legacy worker instead of the preferred worker. Demonstrate both directory orders and an absolute-path execution. Diagnose one command-resolution conflict without changing real PATH. | Redacted resolution paths, fixed output labels, explanation of alias/function/builtin/cache precedence as relevant. |
| I3 | A job cannot resolve the worker when only `vacant/` is searched. Demonstrate lookup failure and attempted execution in a clean child; capture diagnostic and recover with a trusted child-only PATH. | Predicted and actual lookup/exec statuses; absence of parent PATH changes. |
| I4 | An automated child unexpectedly receives `L04_MODE=unexpected`. Reproduce this via the supplied startup fixture, prove that ordinary profile/rc suppression is insufficient, then recover with the startup source absent from the child's environment. | Source label, child mode flags, observed marker and clean marker; parent marker absent. |
| I5 | Classify the four startup-mode combinations using separate login and interactive checks. Use documented precedence and a safe manual simulation to explain which of the two login candidates would win. Do not perform unsuppressed login startup. | Four actual suppressed-mode pairs, documented/simulated labels, explanation of the missing first candidate. |
| I6 | The job needs deterministic bytewise order for `data/items.txt`. Inventory locale support, predict C order, independently construct the expected bytes and compare actual output. Demonstrate diagnosis of a missing synthetic locale and recovery. | Availability evidence, separate expected file, byte comparison, status and diagnostics. |
| I7 | Capture a bounded multi-line command result with trailing newlines, and independently test a command that emits partial stdout and returns a different nonzero status from the guided example. Reject the failed result. Use a trusted arithmetic expression to compute a small expected count. | Quoted capture and status, independent expected value and rejection decision. |
| I8 | Prove all seven protected files and the selected parent-state baseline remain unchanged after the experiment. Create a minimal incident report explaining the reproduced failure and recovery. Save sanitized evidence, remove only owned exact names and prove the workspace absent. | Before/after comparison, explicit cleanup inventory and final absence check. |

Hints, not solutions: look up `help export`, `help type`, `help shopt` and the admitted `env`, `printenv`, `locale`, `sort` and `cmp` help. A separately executed program receives only exported variables unless a specific environment override is supplied. A login-mode flag does not imply the system startup files were actually read. Compare expected bytes independently of the program under test. Use separate child invocations for failures; the clean parent must remain usable for recovery. Use the guided cleanup principles, not its filenames. No answer key is supplied before your attempt.

## 13. Acceptance criteria, mastery and downstream handoff

The lab is complete only when you can independently explain why each result occurred and reproduce the required behaviors without the guided command sequence. The following suggested rubric scores evidence, not familiarity with the command names. Allocate partial credit only for actually demonstrated portions. Mark unavailable live activities pending. The assessor should retain the difference between a documented conclusion, a simulation and a practical observation.

| Assessment area | Points | Full-credit evidence |
|---|---:|---|
| Admission, authorization and evidence privacy | 10 | Correct normal-user scope, verified environment, no personal config/history inspection |
| Variable inheritance and command-local overrides | 15 | Local, exported, absent and empty cases; child isolation and recovery |
| Executable discovery and conflict diagnosis | 20 | Exact search identity, A/B ordering, function or alias conflict, missing command and safe recovery |
| Startup classification and safe fixture behavior | 20 | Four flags, BASH_ENV contrast, interactive rc and alias experiment; documented versus simulated login precedence |
| Locale and command substitution | 15 | Supported-locale inventory, exact deterministic sort, missing-locale diagnosis, quoted capture and status/rejection reasoning |
| Independent incident reproduction | 15 | Fresh fixture tasks completed without solution, explain one root cause and repeatable recovery |
| Preservation and cleanup | 5 | Selected parent state and protected fixture comparisons, sanitized evidence, exact scoped cleanup |
| Total | 100 | |

Suggested mastery threshold: 85/100, **plus all mandatory gates**. The numerical score cannot compensate for a failed gate. Gates: authorized non-root execution; no real profile, PATH, locale or history modification; correct distinction of shell-local versus exported data; actual resolution and status evidence; four live suppressed-mode flag observations and BASH_ENV recovery; actual interactive rc-body practice in a suitable terminal (automatic rc comparison only when its extra authorization gate is met); deterministic sorting and locale diagnosis; independent fresh-fixture completion; verified parent and fixture preservation; safe cleanup. The documented login-file rules and simulation are intentional, not an invitation to execute ordinary login profiles. Where automatic rc is blocked, record it separately as pending rather than claim completion of that optional experiment. Where a mandatory live activity is unavailable, the lab's mastery status remains pending until an approved environment is available.

Final self-check: Can you explain why the selected executable differed? Can you identify a startup marker without dumping the environment? Can you reproduce the failure, change only the necessary child setting, and show the parent remained unchanged? Can you choose an explicit locale and verify exact output rather than assume correctness? If not, return to the associated lesson IDs, repeat the narrow experiment with new inputs and collect actual evidence.

After demonstrating this lab's outcomes, use the evidence in the module's later workspace bootstrap project and integration assessment. The next practical lab is [Lab 05 — Persistent terminal session and background job lab](05-persistent-terminal-session-and-background-job-lab.md). Proceed only after the necessary prerequisites and this lab's required competencies are demonstrated. File-generation status is not learning progress.
