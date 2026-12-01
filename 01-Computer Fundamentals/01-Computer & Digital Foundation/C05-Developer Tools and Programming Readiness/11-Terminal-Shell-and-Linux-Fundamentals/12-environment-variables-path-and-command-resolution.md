# 12 — Environment Variables, PATH and Command Resolution

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](11-shell-quoting-globbing-and-escaping.md) · [Next lesson](13-users-groups-permissions-chmod-and-least-privilege.md)

> **Safety boundary:** Use only the authorized ordinary-user Bash session and private Case G workspace prepared in Lesson 03. Live activities inspect selected command identities or change only a newly introduced, non-sensitive teaching variable. No persistent settings, PATH edits, startup-file edits, software installations, privilege escalation, unknown executable invocation, secret inspection or file mutations are required. Do not print complete environments, variable lists, history or private absolute paths. PATH diagrams and hypothetical programs are paper-only. Stop if a precondition fails.

## 1. Introduction, prerequisites and learning objectives

### 1.1 The engineering problem

Imagine that the same data-processing application is used in a development environment and a production environment. Its source code may be identical, yet it needs different configuration: perhaps a different reporting mode or a different runtime version. Editing the program every time the configuration changes is inconvenient and can introduce defects.

A process can receive configuration as named values through its **environment**. A program can be written to look up a particular value rather than hard-code it. Separately, the shell must decide which implementation a command name such as `grep` refers to. More than one implementation can exist; the shell's lookup rules and executable search path influence the result.

| Question | Mechanism |
|---|---|
| What configuration is available to a process when it starts? | Process environment and inheritance |
| Does a variable defined in the shell reach an external program? | Export attribute and command-scoped assignment |
| Which implementation runs when a command name is entered? | Shell command resolution and executable search |
| Can the same command behave differently in two sessions? | Yes: environment, command identity, version, working directory and other context may differ |

Neither mechanism guarantees correctness. A configuration name has meaning only if a program actually consumes it; locating a program does not prove it is safe or appropriate.

### 1.2 Required prior knowledge

Recall Module 08 (process creation, parent and child processes, isolation and exit status); Module 10 (paths, files, links and permissions); and Module 11 Lessons 01–02 (shells, utilities and operating environments), 03–04 (safe workspace and paths), 09–10 (statuses, streams and subshell awareness), and 11 (quoting and expansion).

Before practical work, answer these questions without notes:

1. Is Bash the operating system kernel?
2. What makes a child process different from its parent?
3. What does the command `cd` normally change?
4. What happens to spaces in `"$label"` versus `$label` under Lesson 11 assumptions?
5. What is the difference between stdout and exit status?
6. Why is a correct-looking command not necessarily safe?

Expected reasoning: Bash is a user-space interpreter; a child has its own execution context and ordinarily a separate virtual address space; `cd` changes the current shell's working directory; double quotes preserve the expanded value as one argument whereas eligible unquoted expansions may split; stdout is output data whereas status is completion information; authorization, exact command identity, input and effects must also be verified. Resolve all six before proceeding.

### 1.3 Learning outcomes and depth

| Depth | Outcome |
|---|---|
| M | Explain shell variables, environment strings, assignment, expansion, export and removal. |
| M | Predict the exact four core parent/child outputs and verify them independently. |
| M | Distinguish unset, empty, non-exported, exported and temporary command environment values. |
| M | Explain why a child cannot ordinarily update its parent's environment. |
| M | Explain PATH order and explicit path invocation without modifying PATH. |
| M | Identify the type and candidate implementations of trusted commands using `command -v` and `type`. |
| M | Explain shadowing, version selection, privacy risks and session versus persistent configuration. |
| A | Recognize hash caching, Bash startup environment risks and PowerShell/Unix-like shell differences. |
| D | Defer startup-file customization, shell scripting automation, secret-management infrastructure, interpreter installation and production runtime configuration. |

M = independently master; A = awareness/explain; D = defer implementation. This lesson does not require programming, Python installation, package changes or full Linux administration.

## 2. Execution environment, fixtures and mandatory safety

### 2.1 Reference profile

The primary route is GNU Bash 5.x in an existing supported Linux environment. The module's reference profile is Debian GNU/Linux 13, Bash 5.2.37, GNU Coreutils 9.7, GNU grep 3.11, GNU Findutils 4.10.0 and procps-ng 4.0.4. These are teaching assumptions, not upgrade instructions. Use ordinary nonroot privileges, trusted commands, normal Bash mode (not POSIX or restricted mode), `LC_ALL=C`, ordinary whitespace IFS, `noclobber` on and `pipefail` off as in Lesson 03. Assume no alias or function overriding the commands used, no unexpected traps or startup behavior, and automatic export (`allexport`) off. Use the paper route if any assumption is uncertain.

Native Linux, an existing authorized WSL 2 Linux distribution on its Linux filesystem, or an approved Linux VM are acceptable. Do not use `/mnt/c`, shared folders, cloud-synced folders, production hosts or other users' directories. A private folder is not a security sandbox for unknown code. PowerShell/macOS comparisons do not substitute for the required live Bash gate.

### 2.2 Existing workspace and limits

Use the recorded physical `$ROOT` from Lesson 03. `ROOT` below is a sanitized role, not literal command text. No new input or output files are needed.

```text
ROOT/
├── data/
│   ├── .note
│   ├── labels.txt
│   ├── name with space.txt
│   ├── note.txt
│   └── numbers.txt
├── logs/events.log
├── out/                  (previous authorized outputs may exist)
├── scratch/              (previous authorized contents may exist)
└── scripts/report.sh     (read-only fixture; do not execute here)
```

The seven original inputs must remain unchanged. Module limits: at most 64 files, each at most 16 KiB; 2 MiB total logical workspace data; traversal depth at most 3; previews at most 20 lines; at least 100 MiB available before fixture creation. This lesson creates no fixtures, starts only one short-lived foreground child at a time, and imposes no stress workloads. Normal examples finish within seconds; interrupt an unexpected owned foreground observation by 10 seconds, then diagnose. Do not start background jobs or repeat failing commands automatically. Never read unknown binaries, devices or confidential logs.

### 2.3 Safety and privacy preflight (required)

All live examples inherit this context: verified ordinary-user GNU Bash, existing Case G physical root, trusted selected utilities, no elevation or network, no file writes, finite inputs, one bounded foreground action at a time. R = read-only inspection (ordinary incidental cache/access-time effects possible); S = session-local variable/state changes; P = bounded owned process action. Run one command at a time and inspect its result. For status capture, keep `rc=$?` on the same submitted line after a complete command where needed; a custom prompt hook could otherwise intervene. Reserve `rc` only if unused in your disposable shell. No prompt symbols belong in the commands.

**Step A — check workspace (R).** Use Lesson 03's preflight, including `id -u`, `pwd -P`, recorded ROOT comparison and approved directory ownership/link checks. Return to root only using the previously verified physical path. `id -u` must not return 0. Do not reveal the UID, real absolute path, hostname or account name in shared notes. If `$ROOT` was lost, do not invent it; use Lesson 03 to establish a new authorized session and fixture when appropriate. Check fixture identities locally, with no links or untrusted files.

**Step B — verify implementations (R).** `type -a bash` lists recognized candidates; `command -v bash` identifies the selected command. `type -t bash` should be `file` in the chosen profile. Use `type -t printf`, `type -t export`, `type -t unset` and `type -t cd` to check that these resolve to trusted built-ins. `type -t grep` should be `file`. Read output locally, redact actual paths in evidence, and stop if unexpected definitions, wrappers or paths appear. A reported path is not a provenance check; rely on an already trusted installation. `bash --version` and `grep --version` can be inspected only after identity is confirmed. `help type`, `help command`, `help export` and `help unset` are local Bash documentation; do not use bare `export` or `export -p` because they can disclose exported values. If help is long, inspect relevant portions locally without collecting a full transcript. Do not install missing tools.

**Step C — check child startup and teaching variable without printing any values (S/R).** `[[ -v NAME ]]` tests whether the named variable is set; `if`, `then`, `else` and `fi` delimit a conditional. The final `printf` displays a fixed message; its status is not the result of the condition. Stop on `STOP`. Treat even a set-but-empty startup variable conservatively. No variable content is shown.

```bash
if [[ -v BASH_ENV ]]; then
    printf '%s\n' 'STOP: BASH_ENV is set; use paper trace'
else
    printf '%s\n' 'BASH_ENV is not set'
fi
```

`BASH_ENV` may name startup content that noninteractive Bash reads. `--noprofile --norc` does not independently disable this mechanism. Imported shell functions, shell options and other inherited configuration can also affect execution. Use only the trusted session from Lesson 03. If uncertain, use the supplied trace, not `unset BASH_ENV` or a security bypass. Do not inspect its value or open the referenced file.

```bash
if [[ -v CLI11_SAMPLE ]]; then
    printf '%s\n' 'STOP: sample name already in use'
else
    printf '%s\n' 'Sample name is unused'
fi
```

This is a value-presence test, not proof that all possible shell attributes or function definitions are absent. Only use a fresh ordinary shell with no preexisting teaching variable declarations (including readonly or array definitions). If a declaration is suspected, skip live practice. The roadmap's initial `unset CLI11_SAMPLE` is permitted only after establishing this teaching-only boundary. The same applies to `rc` if used. Check `allexport` with `set -o` locally or `[[ $- == *a* ]]` (option flags include `a` when automatic export is enabled). If automatic export or other unexpected settings are active, use paper; do not adjust an important shell.

**Step D — predict, execute, verify.** Before each activity record intended parent/child, exact synthetic value, expected output and effect classification. After each, confirm output and status. Stop on failure or unexplained mismatch. Never substitute a real token, API key or private path for `alpha beta`.

## 3. Process environments and internal mechanisms

### 3.1 What is a variable?

A variable is a named place in a program's or interpreter's state through which a value can be accessed. For this beginner lesson, use simple scalar text values. Bash has richer features (arrays, attributes and special parameters), but those are not the ordinary representation of an environment entry.

An environment is a collection of values made available to a process. At the Unix-like process interface, these are strings conventionally represented as `NAME=value`. The following is an imaginary subset, not a command or your machine's environment:

```text
CLI11_SAMPLE=alpha beta
LC_ALL=C
```

Each line represents one entry. The space belongs to the value. Environment entries are not parsed as shell commands when passed to a normal executable. Linux environment strings are NUL-terminated; NUL (byte 00) cannot be embedded in a normal string entry. Our shell identifiers use letters, digits and underscores, with no leading digit. This is not a claim every operating system accepts only these names for arbitrary environment entries.

### 3.2 Argument vector versus environment

```text
                       shell constructs launch context
                 ┌────────────────┬───────────────────┐
command text ──► │ arguments      │ environment       │
                 │ e.g. mode      │ CLI11_SAMPLE=...  │
                 └───────┬────────┴─────────┬─────────┘
                         ▼                  ▼
                  ┌─────────────────────────────┐
file/pipe/TTY ───►│ fd 0  program execution     │───► fd 1, fd 2
                  └──────────────┬──────────────┘
                                 ▼
                              exit status
```

Simplified external-process launch model: arguments are explicit command inputs, environment entries provide separate configuration, stdin is another channel. Linux `execve` accepts a program pathname, argument vector and environment vector; it does not itself search PATH. A shell or suitable user-space library may search first. `execve` replaces a process image; it does not inherently create another process. A shell typically establishes a child execution context before launching an external command; details vary. A launcher can pass an explicitly constructed environment rather than simply inheriting it.

A program may ignore an environment entry, read it once at startup or read its own current environment later. Changing a shell variable does not reconfigure all running applications. A program may combine configuration files, command arguments and environment values using application-specific precedence. There is no universal priority rule among these sources.

### 3.3 Shell-local versus exported variables

The shell maintains variables for its own use and knows which to include in environments for subsequently executed commands. Assignment to a new variable creates a shell variable, not automatically an exported entry (assuming `allexport` is off and no inherited export attribute). If a variable was inherited or marked for export, reassignment generally retains that attribute in Bash.

```text
Parent Bash                            New external child
-------------                          ------------------
CLI11_SAMPLE = alpha beta
export attribute: off       launch ──► no CLI11_SAMPLE entry

CLI11_SAMPLE = alpha beta
export attribute: on        launch ──► CLI11_SAMPLE=alpha beta
```

`export` marks a variable for future child environments. It neither transmits the value to a child already running nor writes configuration to disk. An external child Bash imports appropriate environment entries as shell variables, retaining their export attributes. Ordinary non-exported shell variables are not normally available to newly executed external Bash. A Bash subshell written with parentheses can inherit shell-local state too, so it is not the appropriate test for absence from an external program's environment.

### 3.4 Why the child does not update the parent

```text
Parent process                     Child process
CLI11_SAMPLE=alpha beta            CLI11_SAMPLE=alpha beta
          │       launch / inherit           │
          ├──────────────────────────────────►│
          │                                  │ change own value
          │                                  ▼
          │                         CLI11_SAMPLE=child
          │                                  │ exit
          ▼                                  ▼
still alpha beta                   child context ends
```

The inherited environment is not a shared database. Processes have separate execution contexts and ordinarily distinct address spaces. A child modifies its own state, not the parent's ordinary environment. Operating systems can implement copying efficiently (recall copy-on-write from Module 09); the observable separation matters, not a guarantee of physical byte-for-byte copying at launch. Explicit IPC, files, a parent deliberately interpreting child output, or execution in the same shell can change the situation. Sourcing a script executes commands in the current shell, so it is not an independent child demonstration. Script execution is Lesson 17.

## 4. Bash assignment, expansion, export and removal

### 4.1 Syntax and effect

Reference notation, not a set of commands to run on real settings. `NAME` is a placeholder. Only exact sample commands in the activities are executable exercises.

| Form | Meaning in the selected Bash context |
|---|---|
| `NAME=value` | Assign a shell variable. No spaces around `=`. |
| `NAME='two words'` | Assign one literal text value; quote delimiters are not stored. |
| `"$NAME"` | Expand value as one argument in an ordinary quoted command word. |
| `"${NAME}"` | Explicitly delimit variable name. |
| `export NAME` | Mark for inclusion in subsequently launched command environments. |
| `export NAME=value` | Assign and mark for export. |
| `NAME=value command` | Command-scoped assignment to an external command in an ordinary simple command. |
| `unset NAME` | Remove the selected variable, subject to attributes such as readonly. |

The dollar sign introduces expansion in an eligible context; the assignment target does not have `$`. `CLI11_SAMPLE = alpha` is not a spaced-out assignment: the shell may treat the first word as a command name. Do not execute malformed variants. Single quotes preserve literal values; double quotes allow expansion while preserving argument boundaries (Lesson 11). Reassigning an exported variable updates its value for later children; export is an attribute, not a second independent variable containing an older value.

For external-command prefix assignment, the supplied value is normally visible to that command without changing the parent's value afterwards. Built-ins, shell functions, POSIX special built-ins and special assignment contexts can differ. We use only the approved external Bash child. `NAME=value` alone affects the current shell. Never use prefix assignments to alter `PATH`, security variables or loader configuration in this lesson.

### 4.2 Unset versus empty

Unset means no set value; empty means a set value of length zero. A variable can be empty and exported, so a child sees an empty string rather than a missing entry.

| State (paper trace) | `"${CLI11_SAMPLE-unset}"` | `"${CLI11_SAMPLE:-unset}"` |
|---|---|---|
| Unset | `unset` | `unset` |
| Set to empty | empty string | `unset` |
| Set to `alpha beta` | `alpha beta` | `alpha beta` |

The `-` fallback in `${NAME-word}` applies if unset; `:-` also treats an empty value as needing the fallback. The fallback here is literal text, not a command. It does not assign the fallback to the variable. The roadmap uses `${NAME-unset}` to distinguish absent from empty. An application might use a default when unset but reject an empty setting. Do not assume this for real applications; consult their contracts.

### 4.3 Temporary, session-local and persistent configuration

| Scope | Lifetime and effect | Example concept |
|---|---|---|
| Shell-only | Current shell state; ordinary non-exported scalar not passed to newly executed programs | Temporary label |
| Exported session variable | Current shell and future children receiving it | Teaching report mode |
| Command-scoped environment | Particular external command invocation and descendants that inherit it | One diagnostic run |
| Persistent configuration | Reapplied by startup mechanism, OS settings or launcher | Later workstation setup; conceptual only |

Closing a shell ends its ordinary variable state; already launched children can outlive it. Exported values may remain in descendants even after the parent unsets them. Unsetting is not secure erasure or credential revocation. Persistent settings may apply only to future processes; scope and timing depend on platform and launcher. Do not edit shell profiles, registry, system environment settings, activation scripts or configuration files here.

## 5. Common environment variables and their boundaries

Common names, not a requirement to print them. They may be absent, changed or defined differently across operating systems and launchers.

| Name | Typical meaning | Important limitation |
|---|---|---|
| `HOME` | Home-directory path supplied to process | Not current directory or necessarily approved workspace; may disclose identity |
| `USER` | Frequently login/account name | Not authoritative for effective privileges; may be unset or altered |
| `SHELL` | Frequently preferred/login shell path | Does not prove current interpreter |
| `PATH` | Ordered executable search directory list | Not a list of all installed programs; may contain untrusted entries |
| `LC_ALL` | Locale override for locale-aware programs | Does not force all applications to obey identical semantics |
| `ROOT` | Module-specific variable recording verified workspace | Not a standard OS variable; no export needed for these exercises |

`id -u` checks effective numeric user identity; a prompt or USER does not establish privileges. `pwd -P` checks physical working directory; HOME does not determine it. A user can start Bash from Zsh or another shell while SHELL still indicates a different configured shell. `bash --version` identifies the executable queried, not necessarily the shell that interpreted the command. Use trusted session context and version checks together. Names are case-sensitive in Bash and typically Unix-like environments; Windows environment-variable lookup is generally case-insensitive. Windows has names such as USERPROFILE; do not assume exact equivalence. PowerShell has automatic variables distinct from its environment provider.

## 6. Guided activity A — environment inheritance

### 6.1 Plan and safety card

Purpose: demonstrate the roadmap's exact parent/child outputs and show that modifying a child value does not modify the parent. Dependencies: trusted GNU Bash, its `printf`, `export`, `unset` built-ins, existing Case G workspace and Section 2 preflight. Input: only `alpha beta` and `child`; no file input, no stdin needed. Effects: S (new shell variable) and P (short foreground child); no files changed, no elevated privileges. Use a new unused sample name only, `allexport` off, no `BASH_ENV` or suspicious inherited startup behavior. Predict each of the four output lines before running. Each child should exit immediately; stop on any mismatch or unexpected prompt/diagnostic. Successful steps are expected to return 0 in this profile. Capture status locally with `; rc=$?` immediately after a complete command if needed, then inspect `rc` using the fixed format `printf 'status=%s\n' "$rc"`. Do not mistake the status of the subsequent `printf` for the earlier command. Only use `rc` if reserved for this exercise.

### 6.2 Define and inspect the shell-only variable

The initial `unset` resets only the already verified unused teaching name, not real configuration. If the name is in use, stop rather than running it.

```bash
unset CLI11_SAMPLE
CLI11_SAMPLE='alpha beta'
printf 'parent=%s\n' "$CLI11_SAMPLE"
```

Expected stdout (C/S):

```text
parent=alpha beta
```

`unset` removes a variable; assignment stores the literal two-word text; `%s` is a string placeholder and `\n` ends the line. Double quotes around `$CLI11_SAMPLE` preserve the space. Confirm visible value; status zero alone would not prove the correct value.

### 6.3 Start a newly executed child before export

```bash
bash --noprofile --norc -c 'printf "child=<%s>\n" "${CLI11_SAMPLE-unset}"'
```

Expected stdout (C/S):

```text
child=<unset>
```

`bash` selects the trusted external interpreter; `--noprofile` and `--norc` suppress the relevant login profile and interactive rc startup mechanisms, respectively, but do not guarantee sanitized execution (Section 2). `-c` tells Bash to execute the following constant command string and exit. Outer single quotes prevent the parent from expanding the contents. The child parses that string itself; inner double quotes preserve its variable expansion. `${CLI11_SAMPLE-unset}` gives the literal fallback if the child does not have the variable. The printed angle brackets are data, not redirection because they are inside the format string. This is an inspected constant command, not a way to execute user text. Do not substitute unknown content into it. The child should have empty stderr and status 0. If it unexpectedly prints `alpha beta`, examine assumptions (automatic export, existing attributes or startup behavior) using the paper trace; do not dump the environment.

### 6.4 Mark for export and start another child

```bash
export CLI11_SAMPLE
bash --noprofile --norc -c 'printf "child=<%s>\n" "$CLI11_SAMPLE"; CLI11_SAMPLE=child'
```

Expected stdout (C/S):

```text
child=<alpha beta>
```

The parent marks the existing variable for export. The child receives the value, prints it and then changes its own variable to `child`. The semicolon separates two simple commands in the constant child code. The child's assignment produces no stdout. Its final assignment is expected to succeed; a final successful status alone does not guarantee that an earlier operation succeeded. Observed output is also required. No child file writes are requested.

### 6.5 Verify the parent and remove the teaching variable

```bash
printf 'parent=%s\n' "$CLI11_SAMPLE"
unset CLI11_SAMPLE
printf 'after cleanup=<%s>\n' "${CLI11_SAMPLE-unset}"
```

Expected stdout (C/S):

```text
parent=alpha beta
after cleanup=<unset>
```

The first line is the fourth required observation. The additional cleanup line verifies removal of the teaching variable. It does not claim that unrelated values are unchanged or secrets can be erased by `unset`. Compare this state ledger:

| Checkpoint | Parent value | Parent export attribute | Newly launched child sees |
|---|---|---|---|
| Initial verified absence | unset | not present | unset under assumptions |
| Assignment | `alpha beta` | off | unset |
| Export | `alpha beta` | on | `alpha beta` |
| Child sets its own value | `alpha beta` | on | child locally changes to `child`; later new child still sees parent value |
| Cleanup | unset | not present | unset |

Do not record actual observation labels until you have run the commands. On a restricted machine, copy reasoning into the journal as C/S, not O. End the exercise only when the sample is removed or mark cleanup unresolved and close the known disposable shell safely.

## 7. PATH — how executable search works

### 7.1 Why search paths exist

When you enter a command such as `grep`, you usually do not type its installation pathname. An executable search path allows a resolver to locate eligible external commands by name. In a typical Unix-like Bash session, `PATH` is an ordered colon-separated string of directory names. The shell may search these directories in order when it needs an external command and has no applicable earlier resolution or cached result. Windows generally uses semicolon-separated directories and has its own extension and command-resolution rules.

PATH is not an authorization system, package inventory or list of command arguments. Installing two programs of the same name in different directories can make the selected implementation depend on lookup order. A directory path in PATH does not grant permission to execute everything within it. Kernel access and executable-format checks still apply. A path that exists may still be unusable because permissions, filesystem mount policy or interpreter requirements prevent execution.

### 7.2 Ordered search: paper-only worked example

The following directories and program name are fictional. Do not create them, assign this PATH or run `runner`. Assume ordinary Bash, no applicable alias/function/builtin/hash entry, and each indicated candidate is a valid executable in an approved installation.

```text
PATH = /tools/v1:/tools/v2:/usr/bin
                    search runner
                           │
                           ▼
             ┌─────────────────────────┐
         1.  │ /tools/v1/runner exists │──► selected, stop normal search
             └─────────────────────────┘
         2.    /tools/v2/runner exists      not reached
         3.    /usr/bin                     not reached
```

If the hypothetical order is reversed to `/tools/v2:/tools/v1:/usr/bin`, the second version becomes the first eligible candidate. If `/tools/v1` lacks a usable `runner`, normal search can continue to a later eligible candidate; do not infer error behavior solely from existence because access/exec failures differ. PATH entries with an empty component can denote the current directory in Bash (for example a leading, trailing or doubled colon); relative entries also depend on current directory. The module prohibits adding either indiscriminately. A filesystem name does not indicate a version by itself; v1 and v2 are labels in this paper scenario.

### 7.3 Name versus explicit path

| Invocation form (conceptual) | Interpretation in ordinary Bash |
|---|---|
| `grep` | Eligible alias/function/builtin resolution, then external search/cache if needed |
| `/tools/v2/runner` | Explicit absolute path; no ordinary PATH search for that command name |
| `./scripts/report.sh` | Explicit relative path starting at current directory; not ordinary PATH lookup |
| `bash scripts/report.sh ...` | Resolve Bash; the interpreter is given a script pathname as an argument |

The last three are paper-only here. `...` is a placeholder, not a supplied argument. An explicit path does not guarantee authorization, trusted content, correct type or successful execution; the path may contain links or refer to replaced content. Direct script execution may require execute permission and a valid interpreter; explicitly passing a script to Bash asks Bash to read it. These are distinct mechanisms, developed in Lesson 17. Do not execute the sample script yet.

### 7.4 Why PATH is not the kernel's universal search rule

A program can call a user-space library routine that searches PATH, use its own resolver, or supply a direct path to the kernel's execution interface. Some programs implement different rules on different OSes. Thus PATH is a common convention used by particular launchers, not a guarantee that every launch consults it. Windows native process launching and PowerShell have separate rules. A successful shell lookup does not necessarily describe how a service, container or application launcher resolves the same name.

## 8. Bash command resolution: aliases, functions, built-ins and executables

### 8.1 Resolution model

Recall Lesson 01: the shell parses words and operators, performs eligible expansions, and determines how to execute a command. This simplified diagram assumes an ordinary non-POSIX Bash simple command. Reserved words are recognized by the parser in grammatical contexts, not normal external commands. Alias expansion applies at parse time in eligible contexts (commonly interactive Bash), not as a PATH entry.

```text
source text
    │ parse / recognize eligible alias expansion
    ▼
command name after applicable word processing
    │
    ├─ shell function exists? ── yes ──► execute function
    │ no
    ├─ enabled shell builtin? ── yes ──► execute builtin
    │ no
    ├─ name contains slash? ──── yes ──► use explicit pathname
    │ no
    ├─ applicable cached pathname? ────► try remembered target
    │ otherwise
    ▼
search PATH directories ──► eligible executable ──► OS launch / status
    └─ no target ─────────► command-resolution failure
```

The function/builtin and explicit-path branches describe ordinary names here; shell modes, reserved words, explicit `command`/`builtin` use, disabled built-ins and special contexts can change precedence. A slash bypasses ordinary PATH search when invoking an external pathname. Bash may cache remembered executable locations in a hash table; assigning PATH in Bash clears remembered locations, but filesystem changes and settings may affect cache behavior. Do not change or clear PATH/hash settings as an exercise. If a location is unexpected, stop and investigate with the authorized environment owner.

### 8.2 Types and examples

| Type | Meaning | Example within normal Bash |
|---|---|---|
| Alias | Textual abbreviation expanded at eligible command positions | `ls` may be an alias in a configured interactive shell |
| Function | Named shell command group implemented by the shell | Hypothetical `report` function; not defined here |
| Built-in | Operation implemented internally by the shell | `cd`, `export`, `unset`, `printf` |
| External executable | Program or executable script selected by path | GNU `grep` in reference profile |
| Keyword | Shell grammar word | `if`, `then`, `fi` |

`printf` may exist as both a Bash built-in and external utility. `cd` generally must affect the current shell's working directory, so its normal Bash implementation is internal. A separate executable changing its own working directory cannot ordinarily change its parent's. Command shadowing occurs when a candidate hides another due to precedence, search order or cache. It can be intentional (an approved wrapper), accidental or malicious. The correct basename is not proof that the intended program runs.

### 8.3 Inspect command resolution safely

These command cards assume trusted implementations and physical workspace preflight. Each is R/S (local inspection; no file writes, possible shell-internal lookup state) and no escalation. Output depends on installed utilities and configuration. Paths and alias definitions may be private; inspect locally and record only sanitized type and candidate order. Stop on surprise rather than invoking an unknown candidate. `type`, `command` and `help` are Bash built-ins in the reference profile.

| Inspection | Purpose and syntax | Expected behavior / limit |
|---|---|---|
| `command -v grep` | `-v` reports how name would resolve | Trusted installed grep pathname in reference profile, not version or security proof |
| `type -t cd` | `-t` emits type token | `builtin` |
| `type -a printf` | `-a` lists recognized candidates, including external implementations | Built-in first in assumed profile; may show multiple paths |
| `type -t grep` | Classify name | `file` in reference profile |
| `type -a grep` | Inspect alternative implementations | Path list varies; redact, do not invoke other candidates |

Successful inspections normally return zero. If no name resolves, `command -v` or `type` can return nonzero; diagnostics depend on implementation. Do not retry with elevation or download a tool. `type -a` may list a shell function body or alias expansion where one exists; do not publish raw output. `which` is an external utility on many systems and may find an executable while missing an alias, function or builtin; implementations differ. It is not a substitute for shell-aware lookup. Avoid relying on `which` alone or installing it here. Use the selected shell's documentation.

## 9. Guided activity B — inspect trusted command identities

Purpose: connect PATH paper model to read-only observations. Inputs: known names only; no data files read intentionally. Dependencies and limits: Section 2, no persistent settings, no arbitrary name strings, foreground inspections only. Predict `grep` external and `cd` builtin. Enter individually. Expected status 0 when present, otherwise stop and record U/diagnosis. Use same-line `rc=$?` where required.

```bash
command -v grep
type -t cd
type -a printf
type -t grep
```

Illustrative sanitized expected display (S, not actual path listing):

```text
<approved grep executable path>
builtin
printf is a shell builtin
printf is <approved external printf path, if present>
file
```

There can be multiple path entries, no external printf, different locations or descriptive output. Do not type placeholders. Verify selected grep is the trusted one used in Lesson 07 and cd is the builtin used in Lesson 04. If resolution differs, record privately; do not force agreement by changing PATH or removing aliases/functions. Use paper reasoning until mismatch is resolved through authorization. No file cleanup needed.

### 9.1 Version selection and reproducibility

A version flag queries a program only after identity has been established. Approved GNU grep supports `grep --version`; another implementation may have different options. Bash version may differ from the version of a separate script interpreter. A reproducible engineering note records selected implementation, version, shell and relevant non-sensitive configuration assumptions. Never infer that version text alone proves package provenance or that two paths necessarily contain distinct binaries (links or duplicate entries may refer to the same file). Do not replace an installed executable to match the lesson.

## 10. Cross-platform awareness: PowerShell, Windows and macOS

Primary live route remains Bash/Linux. These comparisons are documentation-supported or paper-only unless independently demonstrated in an approved environment. Do not paste Bash syntax into PowerShell or vice versa. Windows PowerShell 5.1 is Windows-only; PowerShell 7.x is cross-platform. Empty-value behavior differs across PowerShell versions (7.5 and later can preserve empty strings in the environment; older versions may remove the entry). Use nonempty sample values and explicit removal rather than an empty-string portability claim.

| Concept | Bash/Linux | PowerShell |
|---|---|---|
| Ordinary shell variable | `CLI11_SAMPLE='alpha beta'` | `$CLI11_SAMPLE = 'alpha beta'` |
| Environment variable | `export CLI11_SAMPLE` after assignment | `$env:CLI11_SAMPLE = 'alpha beta'` |
| Access environment value | `"$CLI11_SAMPLE"` if imported or exported in current Bash | `$env:CLI11_SAMPLE` |
| Remove environment entry | `unset CLI11_SAMPLE` | `Remove-Item Env:CLI11_SAMPLE` for verified teaching entry |
| Discover command | `command -v`, `type -a` | `Get-Command -Name <name> -All` (name placeholder) |
| Path list separator | Colon on Unix-like hosts | Semicolon on Windows; colon on Unix-like PowerShell hosts |

PowerShell exposes environment values via its `Env:` provider/namespace. `$env:CLI11_SAMPLE` and `$CLI11_SAMPLE` are different variables. Changes to process-scoped entries can be inherited by children launched afterwards, but do not automatically change user/machine persistent settings or other running processes. PowerShell precedence normally considers aliases, functions, cmdlets and external commands (with qualifications such as loaded commands, module discovery and explicit paths). Windows executable extensions and search rules differ from Bash. PowerShell requires explicit current-directory invocation when a command in the current directory is not otherwise found; for Windows, the notation is `.\program.exe`. Do not run such an executable here.

**Paper-only PowerShell card:** assume trusted ordinary PowerShell 5.1/7.x, no preexisting sample variables, FileSystem/Environment providers available and approved workspace. Predict separate values. Only remove exact sample you introduced. `Get-Command -All` may reveal paths, functions or aliases; use a known name and sanitize output.

```powershell
$CLI11_SAMPLE = 'shell only'
$env:CLI11_SAMPLE = 'alpha beta'
$CLI11_SAMPLE
$env:CLI11_SAMPLE
Get-Command -Name Get-Content -All
Remove-Item Env:CLI11_SAMPLE
Remove-Variable -Name CLI11_SAMPLE
```

Expected first two text values are `shell only` and `alpha beta`; command discovery output varies. `Remove-Item` targets the Environment provider entry, not a filesystem file when correctly specified. `Remove-Variable` clears the ordinary variable. Never adapt these removal commands to arbitrary providers or paths. Use the paper trace; no profile edits, actual Windows environment changes or execution-policy changes required. PowerShell uses `$?` as Boolean success indicator and `$LASTEXITCODE` for applicable native program/script codes (Lesson 09), not Bash numeric `$?` semantics.

On macOS, configured shell may be Zsh or Bash and versions/options differ. Unix-like environments and ordered path lists share basic ideas, but use selected shell help for export, lookup and quoting. Do not assume Bash 5.x or GNU flags on a Mac. WSL 2 provides Linux process semantics in its distribution but can expose Windows paths and interoperability; retain approved Linux workspace and avoid unknown host executables. None of these alternatives establishes live Bash mastery by itself.

## 11. Independent practice and worked verification

### 11.1 Challenge A — command-scoped value versus inherited value (live, supplementary)

Repeat Section 2 preflight. The prior sample must be cleaned up; do not use another variable name to hide a cleanup problem. Purpose: predict whether a prefix assignment changes the parent and whether an ordinary child afterwards sees it. Inputs: literal `parent value`, `temporary value`. Effects S/P, one short foreground Bash child per command, no file or network changes. Each child should return 0 with empty stderr. Predict all three lines, execute each command separately, capture output and verify cleanup.

```bash
CLI11_SAMPLE='parent value'
CLI11_SAMPLE='temporary value' bash --noprofile --norc -c 'printf "temporary child=<%s>\n" "$CLI11_SAMPLE"'
printf 'parent=<%s>\n' "$CLI11_SAMPLE"
bash --noprofile --norc -c 'printf "ordinary child=<%s>\n" "${CLI11_SAMPLE-unset}"'
unset CLI11_SAMPLE
```

Expected answer (C/S):

```text
temporary child=<temporary value>
parent=<parent value>
ordinary child=<unset>
```

The command-scoped assignment reaches the external child for that invocation. The parent remains non-exported and retains its original value; the next ordinary external child does not see it. Verify cleanup using the fallback inspection from Section 6. If the result differs, check export attributes and startup assumptions, not real environment contents.

### 11.2 Challenge B — exported empty versus absent (live, supplementary)

Same context, effects and preflight; the prior sample must be cleaned up. Assign an empty string to the fresh teaching variable and mark it for export. Predict two child lines; one child is launched before removal and one after. The constant format prints angle brackets to make an empty value visible. Each command should succeed with no diagnostic. Stop on unexpected behavior.

```bash
CLI11_SAMPLE=''
export CLI11_SAMPLE
bash --noprofile --norc -c 'printf "child=<%s>\n" "${CLI11_SAMPLE-unset}"'
unset CLI11_SAMPLE
bash --noprofile --norc -c 'printf "child=<%s>\n" "${CLI11_SAMPLE-unset}"'
```

Expected answer (C/S):

```text
child=<>
child=<unset>
```

Explain why both `printf` commands can return status zero even though child states differ. Empty is not absence; the explicit fallback is used only when unset. The teaching entry no longer remains in the parent after removal. Do not generalize empty behavior to other shells.

### 11.3 Challenge C — resolution table (paper only)

Assume ordinary Bash, fictional command `runner`, and directories A and B, each holding an eligible executable of that name unless otherwise specified. No actual PATH modification or command execution. For each independent row, predict the category or target and explain why. Ignore caching unless specified. Explicit path is assumed executable.

| Case | Scenario | Your prediction |
|---|---|---|
| C1 | PATH A:B; no earlier candidates | |
| C2 | PATH B:A; no earlier candidates | |
| C3 | PATH A:B; a shell function named runner exists | |
| C4 | No applicable alias/function/builtin; valid cached target B/runner | |
| C5 | Invoke explicit B/runner pathname containing slash | |
| C6 | PATH A:B; A has no eligible runner | |
| C7 | Neither directory has runner; no cache or earlier candidate | |

Answer card: C1 A/runner; C2 B/runner; C3 function; C4 applicable remembered target B/runner; C5 explicit B/runner, not PATH lookup; C6 B/runner; C7 resolution failure (ordinary Bash command-not-found status 127 in the usual context, with no handler; do not run a missing or unknown command). These are simplified independent cases. An alias could rewrite the command at parse time in an eligible context; actual authorization and launch success are separate.

### 11.4 Challenge D — diagnose an engineering incident (paper only)

Two hypothetical training jobs use the same command name and model configuration code. One reports runtime version A, the other B. A teammate proposes permanently adding the current directory to PATH and printing the entire environment into the team chat.

Write a short incident note: what is observed, what is only a hypothesis, what evidence is needed, and what actions must not be taken. Suggested reasoning: observed mismatch is the reported version, not proof of PATH as root cause. Potential causes include command resolution, a wrapper, a different shell, an alternate runtime or launch configuration. Inspect only intended command identity and version in each authorized environment, compare sanitized candidates and approved configuration contracts, and request help from the owner if a discrepancy remains. Never print credentials or arbitrary values, permanently edit PATH, execute a new binary, change profiles or elevate privileges to force agreement. Record the unresolved gap instead of inventing a diagnosis. A correct name and zero exit status are not sufficient evidence of equivalence.

## 12. Troubleshooting, security and common misconceptions

### 12.1 Diagnostic workflow

```text
Unexpected output / command identity
  │ STOP further execution
  ▼
Confirm trusted shell, authorized physical root and assumptions
  │ no unknown executables, no secret inspection
  ▼
Check exact teaching variable state or selected command type
  │ compare predicted vs observed value, status, stderr
  ▼
Review local version-specific help or paper model
  │ do not alter persistent settings
  ▼
Explain discrepancy or mark U and seek authorized assistance
```

| Symptom | Possible explanation | Safe response |
|---|---|---|
| Child prints unset despite assignment | Parent variable not exported | Verify intended sample stage; do not export real settings |
| Child sees unexpected value before export | Existing export attribute, automatic export or startup behavior | Stop; review preflight, use paper trace |
| Child prints empty value | Variable is set empty, or code did not use fallback | Compare unset/empty semantics on paper |
| Parent seems changed after child | Wrong shell/context, sourcing, or another assignment | Reconstruct parent/child launch sequence; do not infer shared environment |
| `type -t cd` differs from builtin | Function/alias or different shell | Stop and consult owner |
| Multiple grep paths | Multiple candidates or equivalent paths | Record sanitized order/type; check known version, do not run alternatives |
| `command -v` returns nonzero | Name absent or unexpected shell context | Use local documentation or U; no installs |
| Child hangs or prints unfamiliar diagnostics | Unexpected startup/configuration | Interrupt only owned foreground operation within limit; stop live work |
| `unset` fails | Readonly attribute or unexpected context | Do not override attributes; close known disposable shell safely or seek help |

### 12.2 Why environment variables may expose sensitive information

An application can store access tokens, API keys, database passwords, credentials or internal paths in its environment. Environment variables are useful configuration channels, not automatically a secure secret store. Values may be inherited by unintended children, appear in diagnostic dumps, be visible through platform-specific process inspection to authorized or sufficiently privileged actors, or enter logs/crash reports. Shell history may record literal secrets typed into assignment commands. Command-line arguments can also leak. Exposure depends on OS policy, process permissions and tooling; do not assume all users can see every environment or that no one can see it.

This lesson prohibits complete environment dumps (`env` with no command, `printenv` without a name, bare `export`, `export -p`, full variable or history listings and equivalent PowerShell provider listings). These are explanatory names, not commands to run. Do not read process environment files or other users' process data. Never type a genuine credential into a sample command, notebook or shared log. Redact paths, identifiers and internal locations. If a real credential is accidentally exposed, stop sharing it and follow the organization's authorized incident/credential-rotation procedure; unsetting is not revocation. Advanced secret management and deployment configuration are downstream topics.

### 12.3 PATH shadowing and trust

Imagine an untrusted writable directory occurs before a trusted application directory in an executable search path. A program with the same name could be selected unintentionally. A current-directory entry is especially context-dependent: working directory changes during development. Quoting a name does not determine executable provenance. Explicit paths reduce lookup ambiguity but do not establish authorization or integrity. Avoid adding relative/untrusted directories to PATH, launching unknown executable files, or downloading a replacement because a command is missing. Here PATH inspection is limited to command-resolution outputs; full real PATH is not collected. Trusted artifact distribution, isolated runtimes and least-privilege execution are later topics; do not implement them by altering a live host here.

### 12.4 Common misconceptions

| Incorrect claim | Correct reasoning |
|---|---|
| Assignment always exports | A fresh ordinary scalar stays shell-local unless exported or an option/attribute changes that |
| Export changes OS globally | It affects future child environment construction, not every running process |
| Child export changes parent | Ordinary external child state is separate |
| Empty and unset are identical | Empty value can be present; fallback rules distinguish it |
| SHELL proves current interpreter | It can describe preferred/login shell instead |
| PATH always decides every command | Aliases, functions, builtins, explicit paths and caches may affect resolution |
| `command -v` proves integrity | It reports resolution, not provenance or authorization |
| `--noprofile --norc` makes arbitrary Bash invocation safe | Other startup/configuration mechanisms remain possible |
| Environment variables are encrypted secrets | They are process configuration values, not inherently encrypted storage |
| Successful status proves intended runtime | A different implementation may also succeed; verify identity and behavior |

## 13. Real-world engineering relevance and trade-offs

| Discipline | Why foundation matters | Deferred engineering depth |
|---|---|---|
| Software / backend engineering | Separate runtime configuration from code; consistent command/interpreter identity | Configuration precedence, application frameworks, release management |
| Data engineering | Reproduce execution context for ingestion and transforms | Orchestrator-managed environment, validated configuration and data contracts |
| DevOps / SRE / platform engineering | Diagnose discrepancies between interactive shells, CI jobs and services | Immutable images, deployment configuration, controlled secrets injection and auditing |
| Machine learning / deep learning | Understand runtime-version and non-sensitive parameter differences | Environment isolation, dependency pinning, experiment tracking |
| MLOps / ML platform | Explain launcher-provided model-serving settings and command identity | Reproducible model delivery and runtime policies |
| Generative AI / agentic AI | Prevent unintended command selection by tool calls; never log tokens | Safe tool execution, permission boundaries and secret-management design |
| AI infrastructure | Distinguish tools and launch context across host/guest | GPU runtime compatibility, fleet and workload management |
| Full-stack AI / solution architecture | Document verified configuration contracts for reproducible demos | Environment-specific deployment architecture, governance and production acceptance |

Trade-offs: environment configuration makes one program reusable across contexts, but invisible inherited state can harm reproducibility. Session-local changes are reversible in scope but still influence descendants. Search paths are convenient for version selection, but ordering and shadowing introduce ambiguity. Explicit paths reduce one source of ambiguity yet can be host-specific and still refer to untrusted content. Narrowly scoped observation reduces exposure, though it may not reveal all causes of an incident. Prefer documented launch contracts, verified tool identity and sanitized evidence over broad dumps.

## 14. Evidence, knowledge assessment and mastery

### 14.1 Evidence ledger

Use [learning-notes.md](learning-notes.md). Record one independent explanation, one parent/child diagram, one verified command-type result, one corrected misconception and one safety check. The module labels are O (actual learner observation), D (documentation-supported), C (calculated/manual expectation), S (supplied synthetic input/trace), V (author reference test, not learner observation), I (inference/hypothesis), U (unavailable). Never label supplied examples as your observation. No private paths or full environments. Record status immediately and note if result was paper-only.

| Task | Expected result (C/S) | Your observation (O/U), status and reasoning |
|---|---|---|
| Parent assignment | `parent=alpha beta` | |
| Child before export | `child=<unset>` | |
| Child after export | `child=<alpha beta>` | |
| Parent after child change | `parent=alpha beta` | |
| Cleanup | `after cleanup=<unset>` | |
| `type -t cd` | `builtin` | |
| `type -t grep` | `file` in profile | |
| `command -v grep` | trusted path; redact locally | |
| `type -a printf` | builtin first, candidates vary | |
| Paper PATH cases C1–C7 | independent predictions | |

No live command should modify the seven original fixtures. If checking integrity, use the following exact paths after the same preflight (R, trusted GNU sha256sum, verified Case G physical root, known regular nonlink inputs, bounded output). Expected exit 0, seven digest/name lines, no file writes. Record relative fixture names and pass/fail only; read-only inspection can affect metadata such as access time. This does not certify all system state.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

| Fixture | Bytes | Expected SHA-256 |
|---|---:|---|
| `logs/events.log` | 185 | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |
| `data/numbers.txt` | 9 | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | 21 | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `f0715328188f839fbc1c1435e327e1ce4e7d629d11ca5a03f76bba1016c0eddd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

`--` ends options for GNU sha256sum; the quoted space-containing path is one operand; all listed files are authorized fixtures. The sum of logical bytes is 662, not allocated disk usage. If digest differs, stop and investigate with Lesson 03, not overwrite an input to hide mismatch. If utility unavailable, record U and use supplied bytes; no installation. No cleanup of other lesson output is needed. Remove only introduced sample and optional teaching-only status variable (`unset rc` only if introduced); avoid changing unrelated state. Retain authorized files for future lessons.

### 14.2 Closed-notes formative assessment

Solve independently, then use the answer key. Questions 1–3 reproduce module-required Lesson 12 reasoning; the remaining questions supplement it without replacing module-wide scoring.

1. Distinguish a shell-local variable from an exported environment variable.
2. Why does modifying a child's environment not ordinarily change the parent's?
3. Why should you not add the current directory to PATH indiscriminately or print the entire environment?
4. Explain difference between an argument, environment entry and stdin.
5. Predict all four core parent/child outputs in Section 6.
6. Why is a separate external Bash necessary for the pre-export test rather than just a parenthesized subshell?
7. What is the difference between `${CLI11_SAMPLE-unset}` and `${CLI11_SAMPLE:-unset}` for an empty value?
8. What happens when an exported variable is reassigned in its parent? Does this modify already running children?
9. Explain command-scoped assignment to a normal external command using Challenge A.
10. Why is SHELL not proof of current interpreter and USER not proof of privileges?
11. Predict fictional PATH order and explain earlier shell candidates and caching.
12. Explain `command -v grep`, `type -t cd`, and `type -a printf`; why is `which` alone insufficient?
13. Compare command-name invocation, explicit pathname invocation and passing script path to an interpreter.
14. Why do `--noprofile --norc` not prove that child Bash starts without inherited startup content?
15. Explain difference between `$env:CLI11_SAMPLE` and `$CLI11_SAMPLE` in PowerShell.
16. A colleague reports expected grep path and status zero. Does this prove trusted executable or correct task? What else is needed?
17. Why does unsetting an environment variable not revoke a credential exposed to a child?
18. State three stop conditions and required safe response.

### 14.3 Answer key and reasoning

1. Shell-local state is available to the shell; export marks a variable for future command environments. An exported variable retains its attribute on normal reassignment.
2. Parent and external child have separate execution contexts and environment state; inheritance is not a two-way shared map.
3. Search order may select shadowing programs from untrusted/current directories; dumps can disclose credentials and internal paths. Observe only selected safe command identities and sample values.
4. Arguments specify explicit command inputs/options, environment entries are separate configuration, stdin is an input stream/descriptor. Programs may use or ignore each.
5. `parent=alpha beta`, `child=<unset>`, `child=<alpha beta>`, `parent=alpha beta` in order; cleanup later prints `after cleanup=<unset>`.
6. A Bash subshell can inherit non-exported shell variables; newly executing an external interpreter tests the exported environment instead.
7. `-` fallback only on unset; `:-` fallback on unset or empty.
8. Later child environments normally contain revised value; already running children are not automatically updated.
9. `CLI11_SAMPLE='temporary value' bash ...` supplies that value for this child without permanently replacing the parent variable. Special constructs can differ.
10. SHELL may describe preferred/login shell; USER can be altered or reflect login identity. Verify context and effective UID with approved methods.
11. v1 before v2 selects v1 under paper assumptions; reversed selects v2. Applicable alias expansion, function, builtin or cached executable can change resolution.
12. First reports resolution, second classifies cd as builtin in ordinary Bash, third lists candidates. External which varies and may omit shell-specific candidates.
13. Name may use lookup; explicit slash path bypasses ordinary external PATH search; interpreter invocation resolves interpreter first, which receives script pathname. None independently proves safety.
14. Noninteractive Bash may read content named by BASH_ENV; imported functions/options can affect behavior. Check preconditions without printing values; use paper trace if uncertain.
15. Env: accesses process environment; ordinary form is a PowerShell variable. Scope/lifetime differ.
16. No. Verify authorization, intended implementation/version, input identity, output invariant, relevant status and diagnostics. Resolution is not provenance.
17. Other processes or logs may retain copies; credential revocation/rotation is an authorized external security action, not a variable operation.
18. Unexpected path/type, existing sample variable, BASH_ENV set, elevated shell, unexpected output/hang are examples. Stop, preserve sanitized evidence, diagnose read-only or seek authorized help; never elevate or change persistent settings.

### 14.4 Completion gate

Supplementary formative bank: one point per correctly reasoned question. Target at least 15/18 **and** correct answers to 1–3, 5, 9, 11–14, 16–18. This is a lesson-specific practice target, not a change to module thresholds. Revisit any missing reasoning. All safety requirements mandatory regardless of score.

Score core practical skills on module's 0–2 scale: 0 = cannot explain/perform; 1 = needs guidance; 2 = independent explanation, correct prediction, verified observation and safe reasoning. To mark Lesson 12 mastered:

- Independently explain and reproduce four required environment outputs, including parent/child separation, then verify cleanup.
- Distinguish command-scoped, session-local and persistent configuration and unset versus empty.
- Predict PATH example and all seven paper-resolution scenarios; identify assumptions.
- Inspect and classify trusted builtin and external command; explain why multiple candidates do not guarantee distinct executables.
- Explain at least three stop conditions and demonstrate non-disclosing preflight and evidence capture; do not modify real settings, PATH, profiles, privileges or source files.
- Complete journal entry with score 2 for core skills and document deferred/unknown platform behavior. If no suitable Linux environment, conceptual work may be complete, but mark required live practice U until demonstrated; do not certify Bash readiness from paper results alone.

## 15. Summary and downstream handoff

A process environment provides named startup configuration, separate from command arguments and standard streams. A shell-local variable normally stays in the shell unless marked for export; external children inherit exported values or command-specific assignments. Children can change their own state but cannot ordinarily change a parent's. The shell resolves command syntax and selects candidates before external executable search; PATH is ordered and can interact with cached lookups. Explicit paths reduce ambiguity but do not establish security. Verify configuration assumptions and command identity without exposing secrets or changing unauthorized state.

Lesson 13 uses established concepts of identity, trusted command selection and safe workspace to introduce users, groups, permission bits, `chmod` and least privilege. No permission changes are introduced here. Module 12 of Stage 0 later expands program execution and runtimes; Module 18 covers developer workstation and interpreter selection. The separate `02-Linux_Fundamentals/` stage develops persistent configuration and administration in sequence. Do not advance until requirements are met and explicit instruction is given.

[Previous lesson](11-shell-quoting-globbing-and-escaping.md) · [Next lesson](13-users-groups-permissions-chmod-and-least-privilege.md)
