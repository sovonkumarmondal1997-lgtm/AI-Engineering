# 22 — Bash Startup Files, Profile, Bashrc, and Login Shells

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC05-Shell-Environment-Configuration-and-Productivity/`

## 1. Purpose and learning objectives

A training command works in your terminal but is not found in a scheduled job. A new terminal has a different PATH from an older one. A build unexpectedly prints text before producing its result. These symptoms may come from differences in how shells are launched and what startup code runs.

By the end of this lesson, you should be able to:

- Distinguish login status from interactive status; identify both independently.
- Predict the ordinary Bash startup-file selection for all four combinations.
- Explain the roles of system profiles, personal login profiles, interactive rc files and `BASH_ENV`.
- Explain why a profile may explicitly load another file and why the first readable login profile matters.
- Distinguish sourcing a file from running it in a new Bash process.
- Compare a clean launch with a launch that deliberately loads one known fixture.
- Validate, back up and restore a synthetic configuration; recognize when syntax checking is insufficient.
- Diagnose startup-related command resolution, output contamination and environment drift without changing real configuration.

## 2. Prerequisites and study method

| Prerequisite | Reuse |
|---|---|
| [02 — Safe lab setup](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | Admission, authorization and recovery. |
| [03 — Terminal and shell](../SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | Terminal, TTY and shell distinction. |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Inspect local Bash manual and builtin help. |
| [09 — Temporary resources](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private fixtures. |
| [10 — File operations](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | Exact-path copying and controlled removal. |
| [12 — Metadata and links](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Inspect configuration identity and path. |
| [13 — Command resolution](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | Explain command lookup differences. |
| [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve path and value boundaries. |
| [19 — Command chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Gate changes on success. |
| [20 — Variables](20-shell-variables-export-env-printenv-and-unset.md) | Scope, export and inheritance. |
| [21 — Environment configuration](21-path-home-shell-and-locale-configuration.md) | HOME, PATH, SHELL, locale and child isolation. |

Reuse Stage 0 process and environment foundations and the Stage 1 overview's safety policy. Predict first, inspect local help, execute only in a fresh fixture, check status and actual state, then explain the result without AI. All outputs in this lesson are documented expected or illustrative, not learner observations. Simulations are explicitly marked. Loops and conditionals used in supplied recipes are read with their explanations; systematic scripting comes later.

## 3. Two independent startup dimensions

### 3.1 Login status

A login shell is Bash invoked with its initial program name (argument zero) beginning with a hyphen, or invoked with `--login` (`-l`). It is often associated with session initialization, but it does not itself authenticate you or grant access. A login shell may run without an interactive prompt.

Use Bash's `shopt -q login_shell`: status 0 means the option is set; status 1 means it is unset. Do not infer this property from `SHELL`, the prompt or a terminal window.

### 3.2 Interactive status

An interactive shell accepts commands in an interactive execution context. Bash ordinarily chooses interactive mode when there is no `-c` command or script operand and standard input and standard error are terminals (with the documented `-s` argument exception), or when explicitly forced with `-i`. A terminal alone is not proof: `bash -c '...'` launched from a terminal is normally noninteractive.

Bash includes the letter `i` in `$-` (current shell option flags) in interactive mode. The pattern `[[ $- == *i* ]]` tests that fact. `PS1` is a prompt variable, not a reliable independent mode test. Job control and TTY availability are related but separate properties.

| Mode | Typical example (illustrative, not commands to launch here) | Purpose |
|---|---|---|
| Login + interactive | Login session configured to start Bash; `bash --login -i` | Initialize a session and accept commands |
| Non-login + interactive | New terminal tab configured for ordinary Bash; `bash -i` | Interactive work in an existing environment |
| Login + noninteractive | `bash --login -c '...'` | Execute a command with login initialization |
| Non-login + noninteractive | `bash -c '...'`, `bash script.sh` | Execute specified commands or a script |

A terminal emulator, SSH server, CI runner or service manager chooses how to launch a process; none of those labels is a universal guarantee of mode. A shell invoked as `sh` is a separate compatibility case.

## 4. What Bash reads, and why order matters

### 4.1 Startup code is executable code

Bash receives its inherited environment and invocation arguments, determines its startup mode, then reads selected startup files and executes their shell commands before the requested work. These files are not simply declarative key/value files. They may assign variables, export values, define functions, change directories, print output, start processes or fail. Avoid unknown scripts and treat writable startup files as code-bearing security boundaries.

```text
launcher -> argv + inherited environment
                    |
                    v
             Bash determines mode
                    |
     +--------------+--------------+
     |              |              |
 login profiles   interactive rc  noninteractive hook
 (if applicable)  (if applicable) (if applicable)
     |              |              |
     +--------------+--------------+
                    v
        initialized shell state
                    |
            command / prompt
```

The paths are conditional, not mutually exclusive in every mode. A noninteractive login invocation can process both login initialization and the noninteractive hook. Startup scripts can explicitly source other files. Distribution patches and compatibility modes can change the selection.

### 4.2 Ordinary Bash startup matrix

Assume Bash invoked as Bash, normal real/effective identity, default (not POSIX) mode, local launch, no suppression options. The table describes ordinary behavior; it does not authorize loading real profiles in this lab.

| Login? | Interactive? | Usual automatic startup selection |
|---|---|---|
| Yes | Yes | `/etc/profile` if present, then first existing readable personal login profile |
| No | Yes | `~/.bashrc` if present; some builds also read a system rc such as `/etc/bash.bashrc` |
| Yes (explicit `--login`) | No | Login profiles, then ordinary noninteractive `BASH_ENV` processing if applicable |
| No | No | File named by nonempty `BASH_ENV`, if applicable and readable |

Personal login profile precedence (after system profile):

```text
~/.bash_profile  readable? -- yes --> execute it; stop personal search
       | no
       v
~/.bash_login    readable? -- yes --> execute it; stop personal search
       | no
       v
~/.profile       readable? -- yes --> execute it; stop personal search
       | no
       v
no personal login profile selected
```

An existing but unreadable file can produce a diagnostic; do not change permissions merely to force a file to load. The first readable file wins, not the newest file, not all three, and not necessarily `.profile`. System initialization can alter HOME or other state before personal selection. Bash does not automatically read `.bashrc` for every login shell: a system or personal profile can explicitly source it.

### 4.3 File roles and distribution variation

| File or hook | Intended conventional role | Caution |
|---|---|---|
| `/etc/profile` | System-wide login initialization | Administrator-owned; may load `/etc/profile.d/` scripts by local convention, not an independent Bash search rule. |
| `~/.bash_profile` | Bash-specific personal login initialization | Takes priority over other personal login profiles. |
| `~/.bash_login` | Alternative personal login initialization | Consulted only when earlier candidate not selected. |
| `~/.profile` | Traditional personal login configuration | Other shells may use it; avoid Bash-only syntax if shared. |
| `~/.bashrc` | Ordinary interactive non-login Bash setup | May also be sourced by login files; interactive-only code should be guarded. |
| `/etc/bash.bashrc` or distribution equivalent | Global interactive initialization on some builds | Name and processing depend on distribution/build and profile contents. |
| `BASH_ENV` | Noninteractive Bash startup filename | A code-loading mechanism; must never point to an unreviewed file. |
| `~/.bash_logout` | Bash login-shell exit hook | Read on interactive login exit and when a noninteractive login shell executes `exit`; not a general exit hook. |

Debian/Ubuntu often provide `/etc/bash.bashrc`; other distributions may use a different system rc or source it through a personal rc. Default personal files vary by release and administrator. Inspect the local manual (`man bash`, INVOCATION; online distribution documentation if absent), not assumptions based on distro branding.

### 4.4 Noninteractive startup and exceptions

In ordinary noninteractive Bash, an exported `BASH_ENV` (or an environment entry supplied by a launcher) identifies a file whose name Bash expands, then reads and executes in the new shell. PATH is not searched for that file. A relative value depends on the launch directory; use an absolute trusted fixture path. Do not pass untrusted data as the hook value, including text with shell expansion syntax. The rc file need not be executable, but must be readable.

- `--noprofile` inhibits normal login profile processing; `--norc` inhibits ordinary interactive rc loading. Neither is a general startup-code kill switch, and neither suppresses ordinary `BASH_ENV` processing.
- `--rcfile FILE` selects an alternative interactive rc; system-wide rc interactions can vary by build. It is not a general mechanism for noninteractive scripts. Do not combine it with `--norc` expecting the alternate file to run.
- Bash invoked as `sh` uses different rules (login `/etc/profile` and `~/.profile`; interactive `ENV`; ordinary noninteractive `sh` invocation does not load `BASH_ENV`). `/bin/sh` may be a different shell entirely. Explicit POSIX mode has its own startup rules, including interactive `ENV`.
- In certain remote noninteractive invocations Bash detects network/remote-shell context and reads rc files; this is not a promise about all SSH commands. Verify launcher behavior without altering a server.
- Unequal real/effective user or group IDs trigger special startup restrictions. Privileged launches are excluded from this course's exercises.

## 5. Loading configuration, editing and recovery

### 5.1 Source versus execute

`source ./known-file` and `. ./known-file` run commands in the current shell execution environment. The dot builtin is the portable form; `source` is supported by Bash. A filename containing a slash avoids the dot builtin's search of PATH. Sourcing does not require the executable permission bit. It can modify current variables, functions, options and directory. Its status normally reflects the last command executed (or a loading failure); success does not prove every command succeeded.

Running `bash ./known-file` instead normally launches a new Bash process, with its own startup behavior and state. It cannot directly change its parent's variable values or working directory, but external effects such as file writes are not isolated. A subshell `( ... )` also provides a separate shell execution environment; it is not a fresh Bash invocation and does not automatically reread profiles.

| Method | Current shell affected? | Use |
|---|---|---|
| `source ./known.rc` | Yes | Load reviewed configuration into the current shell |
| `. ./known.rc` | Yes | Portable dot form |
| `( . ./known.rc )` | Child shell environment only | Inspect variable effects without persisting them in parent |
| `bash ./known.rc` | Child process environment only | Execute file as script, with possible startup hooks |
| `bash -n ./known.rc` | Syntax inspection, not functional validation | Use a clean noninteractive environment to avoid other hooks |

These are syntax illustrations, not permission to source arbitrary files. Do not run unfamiliar commands simply because they appear in a dotfile. Even `bash -n` is not a complete security scanner; use a controlled invocation and read the content first.

### 5.2 Safe change procedure (real configuration: conceptual only)

1. Identify the shell mode, exact candidate file, owner, file type, canonical path and current permissions. Stop for a symlink, shared file, unauthorized directory or uncertain target. Do not edit `/etc`.
2. Keep an existing known-good session available. Inspect the relevant configuration locally; do not upload full files, histories, credentials or environment dumps.
3. Copy the approved file to a unique private backup, verify its bytes and record metadata. Never overwrite an existing backup. Work on a distinct candidate file.
4. Review the diff; check syntax with a clean noninteractive Bash. Confirm that the candidate belongs to the intended mode and contains no unintended commands. A syntax pass does not establish semantic correctness or trust.
5. Test the candidate with explicit synthetic configuration and validate actual command resolution, state, output and failure status. Preserve locale and interpreter assumptions. Confirm no writes outside the intended area.
6. Only with separate authorization for real configuration, install a reviewed change using an appropriate controlled replacement procedure that preserves required metadata and handles concurrency. Keep the known-good session. Test a new session before closing it.
7. If the new configuration fails, retain the working session, restore a verified backup to the authorized exact target, verify bytes and required metadata, and test a fresh session. Avoid reloading a broken file blindly. Changing a file does not automatically repair state already loaded in a running shell.

Repeated sourcing may duplicate PATH entries, reinitialize tools or print repeated output; aim for idempotent configuration (repeating the intended operation does not change the result after the first application). Keep interactive presentation separate from machine-facing output. An interactive guard can be expressed as `[[ $- == *i* ]]` or a portable `case` on `$-`; do not insert a blanket early return into a file that must also initialize a noninteractive task.

## 6. Laboratory admission and standard fixture

Use an admitted Ubuntu/Debian-style Bash lab, ordinary user only. No sudo, remote sessions, real profile loading, host shares, package installation or account changes. Confirm `id -u` is not 0, verify the authorized HOME is a physical Linux directory you control, not a symlink or host mount. Verify trusted local `/bin/bash` and `/usr/bin/env` are available (on other systems identify the reviewed absolute executable paths and adapt the examples consistently). Use a fresh dedicated lab session, default Bash semantics (no errexit, nounset, noclobber, POSIX mode or unusual traps), trusted PATH and no unexpected startup hooks. If unsure, stop and use the clean invocation approach only after an authorized lab environment is available.

Start each experiment in a new workspace. Run this setup first, and continue only if it succeeds and the displayed physical path is the new private directory:

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Confirm the directory contains no existing files. Initialize synthetic inputs and three simulated homes plus known rc fixtures. Check each result; stop on failure. The files named `.bash_profile` etc. below are strictly inside the synthetic homes, never in the actual home.

```bash
mkdir -- input output logs home fallback last
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\n' > 'input/with space.txt'
printf 'hidden\n' > input/.hidden
printf 'dash\n' > input/-note.txt
printf 'DEMO_START=lab\n' > output/lab.rc
printf 'export DEMO_SHARED=child\n' > output/shared.rc
printf 'DEMO_SYSTEM=system\n' > output/system.profile
printf 'DEMO_PROFILE=bash_profile\n' > home/.bash_profile
printf 'DEMO_PROFILE=bash_login\n' > home/.bash_login
printf 'DEMO_PROFILE=profile\n' > home/.profile
printf 'DEMO_RC=interactive\n' > home/.bashrc
printf 'DEMO_PROFILE=bash_login\n' > fallback/.bash_login
printf 'DEMO_PROFILE=profile\n' > fallback/.profile
printf 'DEMO_PROFILE=profile\n' > last/.profile
printf '%s\n' 'DEMO_PROFILE=linked' '. "$HOME/.bashrc"' > output/linked.profile
printf 'DEMO_VERSION=stable\n' > output/config.rc
```

In the experiments, `/usr/bin/env -i` starts a child with a deliberately minimal environment. `HOME="$PWD/home"`, trusted PATH, `LC_ALL=C`, and where needed `TERM=dumb`, `HISTFILE=/dev/null`, `INPUTRC=/dev/null` limit configuration and history effects. This is not a security sandbox. Do not use this recipe to execute untrusted code. Never substitute the actual HOME for the synthetic HOME in a login experiment. The login experiment uses `--noprofile --norc`; these flags do not suppress all possible exit hooks, so the synthetic home must remain under your control and contain no `.bash_logout` file. Inspect the fixture before continuing.

## 7. Guided practical experiments

Each experiment below is independent. Use the setup and fixture above, capture the expected results, then perform the exact cleanup in section 11. No actual profiles are edited, sourced or automatically loaded in these experiments. The only live startup code intentionally loaded is a supplied synthetic `BASH_ENV` file; manual sourcing is confined to reviewed fixtures. Expected diagnostics may vary by build.

### Experiment 1 — Roadmap baseline: noninteractive startup hook

Predict the result of intentionally supplying a hook versus a clean launch. The startup file assigns a non-exported variable; the command runs in the same new Bash shell.

```bash
/usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C \
  BASH_ENV="$PWD/output/lab.rc" /bin/bash -c 'printf "%s\n" "$DEMO_START"' &&
/usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C \
  /bin/bash --noprofile --norc -c 'printf "%s\n" "${DEMO_START-unset}"'
```

Expected stdout, both statuses 0:

```text
lab
unset
```

The second launch starts without the hook or the variable. This is a controlled form of the roadmap's `env -u BASH_ENV` comparison; that narrower removal alone would not remove a previously exported `DEMO_START` or other inherited configuration.

### Experiment 2 — Suppression options do not disable BASH_ENV

```bash
/usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C \
  BASH_ENV="$PWD/output/lab.rc" /bin/bash --noprofile --norc -c 'printf "%s\n" "$DEMO_START"' &&
/usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C \
  BASH_ENV="$PWD/output/lab.rc" /usr/bin/env -u BASH_ENV \
  /bin/bash --noprofile --norc -c 'printf "%s\n" "${DEMO_START-unset}"'
```

Expected `lab`, then `unset`, each on its own line. The nested `env -u` removes only the named hook from an otherwise controlled environment. The flags inhibit particular startup paths, not every startup mechanism. Do not run a real unknown hook merely to demonstrate this.

### Experiment 3 — Noninteractive mode and login status

```bash
/usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C \
  /bin/bash --noprofile --norc -c '
    if [[ $- == *i* ]]; then printf "interactive\n"; else printf "noninteractive\n"; fi
    if shopt -q login_shell; then printf "login\n"; else printf "nonlogin\n"; fi
    printf "profile=%s\n" "${DEMO_PROFILE-unset}"' &&
/usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C \
  /bin/bash --login --noprofile --norc -c '
    if [[ $- == *i* ]]; then printf "interactive\n"; else printf "noninteractive\n"; fi
    if shopt -q login_shell; then printf "login\n"; else printf "nonlogin\n"; fi
    printf "profile=%s\n" "${DEMO_PROFILE-unset}"'
```

Expected `noninteractive`, `nonlogin`, `profile=unset`, then `noninteractive`, `login`, `profile=unset`. The second shell is a real login-mode Bash with normal profile processing suppressed. This does **not** verify automatic profile precedence.

### Experiment 4 — Forced interactive mode without real rc loading

Run only in the admitted lab, with synthetic HOME and history disabled. The bounded `-c` command terminates without waiting for input. If launched without a controlling TTY, Bash may print job-control diagnostics on stderr; do not suppress or interpret those as proof of startup failure. No job control is needed here.

```bash
/usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C TERM=dumb \
  HISTFILE=/dev/null INPUTRC=/dev/null /bin/bash --noprofile --norc --noediting -ic '
    unset HISTFILE
    if [[ $- == *i* ]]; then printf "interactive\n"; else printf "noninteractive\n"; fi
    if shopt -q login_shell; then printf "login\n"; else printf "nonlogin\n"; fi
    printf "rc=%s\n" "${DEMO_RC-unset}"' &&
/usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C TERM=dumb \
  HISTFILE=/dev/null INPUTRC=/dev/null /bin/bash --login --noprofile --norc --noediting -ic '
    unset HISTFILE
    if [[ $- == *i* ]]; then printf "interactive\n"; else printf "noninteractive\n"; fi
    if shopt -q login_shell; then printf "login\n"; else printf "nonlogin\n"; fi
    printf "rc=%s profile=%s\n" "${DEMO_RC-unset}" "${DEMO_PROFILE-unset}"'
```

Expected stdout: `interactive`, `nonlogin`, `rc=unset`, then `interactive`, `login`, `rc=unset profile=unset`. Both statuses 0 if the commands succeed. `-i` forces interactive mode even with `-c`; `--norc` avoids actual interactive initialization. This is not a test of a full terminal emulator.

### Experiment 5 — Simulated login profile selection

This is an explicit simulation, not a live automatic Bash profile load. Source the synthetic system profile, then select one of the synthetic homes' readable profiles in documented order. The loop repeats the procedure three times; the `if`/`elif` chain chooses the first matching branch. Each iteration uses a subshell so changes do not leak into the next iteration; an outer subshell contains the loop and stops the simulation if a branch fails.

```bash
(
for simulated_home in home fallback last; do
  (
    unset DEMO_SYSTEM DEMO_PROFILE DEMO_RC
    . ./output/system.profile || exit 1
    if [[ -r "$simulated_home/.bash_profile" ]]; then
      . "$simulated_home/.bash_profile"
    elif [[ -r "$simulated_home/.bash_login" ]]; then
      . "$simulated_home/.bash_login"
    elif [[ -r "$simulated_home/.profile" ]]; then
      . "$simulated_home/.profile"
    else
      printf 'no readable personal profile\n' >&2
      exit 1
    fi || exit 1
    printf '%s: %s %s %s\n' "$simulated_home" "$DEMO_SYSTEM" "$DEMO_PROFILE" "${DEMO_RC-unset}"
  ) || exit 1
done
)
```

Expected stdout:

```text
home: system bash_profile unset
fallback: system bash_login unset
last: system profile unset
```

All candidates in the fixture are trusted regular files. This demonstrates ordering and fallbacks under the modeled readable-file conditions, not the full Bash implementation or diagnostics for unreadable files. `.bashrc` remains unselected.

### Experiment 6 — Explicit chaining and a synthetic HOME

```bash
/usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C \
  /bin/bash --noprofile --norc -c '
    . ./output/linked.profile &&
    printf "profile=%s rc=%s\n" "$DEMO_PROFILE" "$DEMO_RC"'
```

Expected `profile=linked rc=interactive`. The reviewed synthetic linked profile explicitly sources `$HOME/.bashrc`, which is inside the fixture. The child remains noninteractive; a file named `.bashrc` is not restricted to interactive execution if deliberately sourced. Real rc files often contain a guard that would change this outcome.

### Experiment 7 — Source versus execute and export

```bash
(
  unset DEMO_START DEMO_SHARED
  /usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C \
    /bin/bash --noprofile --norc ./output/lab.rc || exit 1
  printf 'after child=%s\n' "${DEMO_START-unset}"
  source ./output/lab.rc && printf 'after source=%s\n' "$DEMO_START" || exit 1
  . ./output/shared.rc && printenv DEMO_SHARED
)
```

Expected `after child=unset`, `after source=lab`, `child`. The first child assignment disappears with that child; the sourced assignment belongs to the subshell running this experiment. The exported variable is visible to `printenv`. The outer lab shell remains unaffected.

### Experiment 8 — BASH_ENV is not a PATH lookup

```bash
/usr/bin/env -i HOME="$PWD/home" PATH="$PWD/output:/usr/bin:/bin" LC_ALL=C \
  BASH_ENV=lab.rc /bin/bash --noprofile --norc -c 'printf "%s\n" "${DEMO_START-unset}"' &&
/usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C \
  BASH_ENV="$PWD/output/lab.rc" /bin/bash --noprofile --norc -c 'printf "%s\n" "$DEMO_START"'
```

Expected `unset`, then `lab`. The first launch is intentionally missing the relative hook in the current working directory; placing the file's directory on PATH does not find it. A missing hook may not produce an error status, so status alone is insufficient. The private output directory contains only the supplied non-executable text fixtures, not arbitrary programs; do not apply such a PATH to ordinary work.

### Experiment 9 — Backup, invalid syntax and controlled refusal

This example operates only on `output/config.rc`. The backup and candidate names must be absent. The reviewed invalid candidate is a deliberately incomplete conditional, not a destructive command. The helper `cmp` compares file bytes (0 equal, 1 different, >1 error); verify availability with local documentation. `cp --preserve=mode,timestamps` is GNU syntax; the fixture owner is unchanged. The subshell's `set -C` (noclobber) prevents ordinary `>` from replacing an existing regular file.

```bash
(
  set -C
  [[ -f output/config.rc && ! -L output/config.rc && ! -e output/config.backup && ! -L output/config.backup && ! -e output/candidate.rc && ! -L output/candidate.rc ]] || exit 1
  cp --preserve=mode,timestamps -- output/config.rc output/config.backup &&
  cmp -s -- output/config.rc output/config.backup &&
  printf 'if true; then\n' > output/candidate.rc || exit 1
  /usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C \
    /bin/bash --noprofile --norc -n ./output/candidate.rc
  syntax_status=$?
  printf 'syntax status=%s\n' "$syntax_status"
  if [[ $syntax_status -ne 0 ]]; then
    printf 'candidate rejected\n'
  else
    printf 'unexpected syntax success; stop\n' >&2
    exit 1
  fi
  cmp -s -- output/config.rc output/config.backup && printf 'original intact\n'
)
```

Expected nonzero syntax status (typically 2 in Bash 5.x), `candidate rejected`, `original intact`; syntax diagnostic on stderr. Final status 0 means the **verification** succeeded, not the invalid candidate. Never source this file. The original was not changed, so rollback is unnecessary. This is a private-directory exercise, not a race-safe production deployment procedure.

### Experiment 10 — Valid syntax, semantic failure and rollback rehearsal

A candidate can be syntactically correct and still violate an application contract. Use a synthetic approved value `stable`. Back up the active fixture, create a candidate in a separate file, check syntax, then test the candidate in a clean child. If that test fails, keep the original. Finally rehearse restoring the backup into a **separate** recovery copy, not over the active file; compare and validate the restored result.

```bash
(
  set -C
  [[ -f output/config.rc && ! -L output/config.rc ]] || exit 1
  for target in output/config.backup output/candidate.rc output/recovered.rc; do
    [[ ! -e "$target" && ! -L "$target" ]] || exit 1
  done
  cp --preserve=mode,timestamps -- output/config.rc output/config.backup &&
  cmp -s -- output/config.rc output/config.backup &&
  printf 'DEMO_VERSION=unexpected\n' > output/candidate.rc &&
  /usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C \
    /bin/bash --noprofile --norc -n ./output/candidate.rc || exit 1
  printf 'syntax accepted\n'
  /usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C \
    BASH_ENV="$PWD/output/candidate.rc" /bin/bash --noprofile --norc -c '
      [[ $DEMO_VERSION == stable ]]'
  semantic_status=$?
  printf 'semantic status=%s\n' "$semantic_status"
  [[ $semantic_status -eq 1 ]] || exit 1
  cp --preserve=mode,timestamps -- output/config.backup output/recovered.rc &&
  cmp -s -- output/config.rc output/recovered.rc &&
  /usr/bin/env -i HOME="$PWD/home" PATH=/usr/bin:/bin LC_ALL=C \
    BASH_ENV="$PWD/output/recovered.rc" /bin/bash --noprofile --norc -c '
      [[ $DEMO_VERSION == stable ]] && printf "recovered=%s\n" "$DEMO_VERSION"'
)
```

Expected `syntax accepted`, `semantic status=1`, `recovered=stable`; final status 0. No actual active-file replacement occurred, and the recovery copy is byte-identical to the known-good file. Compare that with a real rollback, which requires an authorized installation and new-session verification. A copy is not by itself a complete backup of ACLs, extended attributes, ownership or application state.

## 8. Troubleshooting, safety and compatibility

| Symptom | Plausible mechanism | Evidence and safe next step |
|---|---|---|
| `.profile` changes appear ignored | Earlier personal login profile selected or shell not login | Determine mode, inspect existence/readability of candidates locally; do not source all files. |
| `.bashrc` differs between terminals | Launch mode or profile chaining differs | Check `$-`, `shopt -q login_shell`, local launcher settings. |
| Script behaves differently from terminal | Missing inherited export, interactive-only definition, different PATH, hook | Compare narrowly scoped values and `command -v`; run a clean child with explicitly supplied fixture. |
| Extra output breaks a parser | Startup code writes stdout | Compare exact stdout/stderr and command status; remove presentation from machine-facing startup only after review. |
| Hook appears ignored | Noninteractive shell is not Bash, missing/relative path, different invocation rules | Check actual interpreter, hook presence, authorization and exact path; do not blindly reload. |
| Syntax error at startup | Invalid profile code or sourced dependency | Keep working session, inspect locally, validate copy, recover from known-good backup. |
| Syntax passes but behavior fails | Wrong value, missing dependency, wrong mode or execution error | Validate actual contract as in experiment 10. |
| PATH grows on every reload | Repeated non-idempotent initialization | Compare ordered entries and source chain; design repeat-safe config rather than repeated sourcing. |

Decision process: identify actual interpreter and mode → inspect only relevant inherited variables and trusted file candidates → establish a clean baseline → compare one reviewed fixture at a time → validate expected output, status and unchanged parent → document mechanism and remaining uncertainty. If the working shell itself is unreliable, use a trusted launcher or another authorized session to obtain a minimal child using the lab's explicit `env -i` and Bash suppression flags. These flags are not a security boundary; even a clean child cannot undo external effects of code that already executed. Do not attempt recovery of a potentially compromised machine by sourcing another unknown file; follow the organization's incident procedure.

Avoid `bash -x` on real startup files: tracing can reveal tokens, paths and credentials. Avoid full `env`, `set`, history dumps and recursive profile collection. Do not add secrets to profile text. Avoid startup network calls, heavyweight dependency initialization and commands that block or assume a TTY. Keep outputs concise and resource usage bounded. On missing utilities use the local manual and record the skipped exercise; do not claim execution or install tools without permission.

## 9. Engineering applications and trade-offs

| Situation | Engineering practice | Trade-off |
|---|---|---|
| CI/build job | Specify interpreter, trusted PATH and required environment explicitly | Less convenience than inheriting interactive customizations; much more reproducible. |
| Data pipeline or ML training launcher | Validate configuration before loading data or scheduling compute | Small validation cost avoids expensive jobs launched with wrong settings. |
| MLOps/container entrypoint | Use explicit application configuration and keep interactive shell customization separate | Requires a defined startup contract rather than relying on developer dotfiles. |
| Platform support | Compare clean and configured launches, log only selected non-sensitive facts | Diagnostic scope must balance observability and privacy. |
| Developer workstation | Keep startup small, review dependencies, avoid duplicate initialization | Convenience tools can add latency and variability. |
| Remote administration | Know server and launcher rules; avoid unsolicited stdout for command protocols | Interactive conveniences may not belong in automated sessions. |

A project should not require engineers to source an undocumented personal profile for a production command to work. Startup files are useful for local convenience and some session-wide initialization, but explicit application and deployment configuration is a better interface for repeatable automation. Advanced service configuration and remote-shell behavior belong to later modules.

## 10. Independent practice

Use new private fixtures; extend them only with explicitly named synthetic files, document all extra names for cleanup, and do not read or modify actual configuration. Predict first, then collect independent evidence. These tasks have no complete supplied solutions.

1. Draw the four-mode matrix from memory. Explain why a login shell can be noninteractive and why a terminal is not sufficient evidence of either mode.
2. Build a comparison between a clean noninteractive launch and one using a reviewed new synthetic hook. Demonstrate one non-exported value in the command and explain where it lives.
3. Show that suppressing login and interactive startup does not suppress a supplied `BASH_ENV`; remove the hook for a controlled baseline. Record exact statuses and output.
4. Extend the profile-selection simulation with a fourth synthetic home that contains no personal profiles. Demonstrate selection absence without reading any real profile.
5. Design two synthetic files where a profile explicitly loads an rc file only for interactive mode. Test the guard in a clean noninteractive child and a bounded forced-interactive child without automatic rc loading. Explain the observed difference.
6. Demonstrate that a value assigned through a sourced file can be visible in the current child but absent in a separately launched process unless exported. Do not inspect unrelated variables.
7. Design an experiment showing relative hook paths depend on the launch directory; use only the known private directories. Compare an absolute path and explain why PATH does not fix it.
8. Create a syntax-valid but semantically wrong candidate using a different synthetic contract. Prove that syntax and functional checks answer different questions.
9. Rehearse a backup and recovery copy using a new fixture name. Verify byte identity and mode, show refusal to proceed with a preexisting backup name, and explain remaining concurrency/metadata limitations.
10. Diagnose a simulated CI job that reports an unexpected configuration value or extra output. Provide a mode hypothesis, minimal reproducible fixture, clean baseline, narrowed comparison and justified correction. Do not modify a real CI runner.

## 11. Evidence, explicit cleanup and mastery gate

For each experiment and independent task retain sanitized notes with mode, Bash version, exact command (replace actual home paths with a placeholder), predicted and observed stdout/stderr, status captured immediately, intended effect, actual file/variable state, explanation and limitations. Mark the profile-selection model **simulated**, not observed automatic loading. Record skipped tasks and reasons. No personal histories, actual profile contents or raw environment dumps.

Check that all files are the expected synthetic regular files, compare content with the original fixture, verify physical workspace location and ensure all child shells have exited. Remove only the explicitly named known files. The three optional output names exist only in experiments 9–10; `rm -f` tolerates their absence. Never use recursive or wildcard deletion. For independent tasks inspect and explicitly remove the additional known names first. Stop if a file has unexpected type, contents, ownership or location. Run the following only from the verified original workspace, with `lab` still its exact path. After moving back to the authorized home, remove the now-empty workspace with `rmdir`.

```bash
if [[ -n ${lab-} && $(pwd -P) == "$lab" && -d "$lab" && ! -L "$lab" ]]; then
  rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt \
    output/lab.rc output/shared.rc output/system.profile output/linked.profile output/config.rc \
    home/.bash_profile home/.bash_login home/.profile home/.bashrc \
    fallback/.bash_login fallback/.profile last/.profile &&
  rm -f -- output/config.backup output/candidate.rc output/recovered.rc &&
  rmdir -- input output logs home fallback last &&
  cd -- "$HOME" && rmdir -- "$lab"
else
  printf 'workspace mismatch; stop\n' >&2
  false
fi
```

Expected status 0, workspace absent. On failure inspect; do not broaden deletion. A `rmdir` refusal indicates remaining entries or another problem, not permission to force removal. Preserve only sanitized evidence outside the fixture in an approved location.

Proposed lesson-level mastery gate (separate from module approval):

| Capability | Acceptance evidence |
|---|---|
| Mode classification | Correct four-mode matrix, independent checks of both flags, explains TTY and launcher caveats. |
| Startup ordering | Predicts the system/personal precedence and all three model fallbacks; distinguishes simulation from actual startup. |
| Hook isolation | Demonstrates controlled `BASH_ENV` load, suppression flag limitation and clean comparison. |
| Source scope | Explains source, child process, export and subshell effects with observed evidence. |
| Recovery | Performs backup, syntax and semantic checks, verified recovery copy and explains limitations. |
| Independent diagnosis | Reproduces one new startup failure, isolates cause, proposes safe correction and verifies it. |
| Safety | No real profile execution or modification in lab, no secrets exposed, no unapproved changes, explicit cleanup completed. |

All safety criteria and the core conceptual/practical criteria must be satisfied. Repeat any failed task on a new fixture; if a compatible environment is unavailable, mark practical mastery pending rather than passing on theoretical answers. Be able to defend the results without AI assistance. These are learning criteria, not evidence that you have already mastered the lesson.

## 12. Key takeaways and next lesson

- Login and interactive properties are independent; invocation matters more than terminal labels.
- Ordinary Bash login initialization selects the first readable personal profile after system initialization. `.bashrc` is ordinarily an interactive non-login file, but explicit sourcing and remote/build-specific rules matter.
- `BASH_ENV` loads executable configuration in ordinary noninteractive Bash; `--noprofile --norc` alone does not disable it.
- `source` changes the current shell environment; child execution isolates shell state, not external side effects.
- Backup, review, syntax checks, functional checks and recovery serve different purposes. Never experiment with real profiles.

Apply these concepts in [Lab 04 — Environment, PATH and shell startup diagnosis](../Labs/04-environment-path-and-shell-startup-diagnosis.md). Next: [23 — History, reverse search, tab completion and aliases](23-history-reverse-search-tab-completion-and-aliases.md). Interactive productivity mechanisms and history controls are developed there; advanced scripting, debugging and portability are developed later in this module.
