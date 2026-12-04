# 13 — which, type, command, whereis, and PATH

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC03-Command-Resolution-Expansion-and-Quoting/`

## 1. Purpose and learning objectives

A training job runs with the wrong Python interpreter; a CI runner cannot find a utility that works in your terminal; a command prints unexpected results despite having the correct name. All three can begin with command resolution: the shell must decide what a command name means before running it.

By the end of this lesson, you should be able to:

- Distinguish shell aliases, reserved words, functions, builtins and external executables.
- Explain how Bash interprets and resolves an ordinary simple command, including its executable search cache.
- Interpret `PATH` as an ordered search list and predict the selected executable.
- Use `type`, `command`, `which` and `whereis` for their appropriate, distinct purposes.
- Diagnose conflicting names, stale cached locations, missing utilities and incorrect search directories without guessing or escalating privileges.
- Select a verified explicit pathname when appropriate and recognize why discovery alone does not prove trust or correctness.
- Document sanitized evidence and solve an unfamiliar command-resolution problem independently.

This lesson introduces command lookup, not general Bash function development or persistent environment configuration. It establishes foundations for expansion, quoting, shell startup, script execution and reliable automation.

## 2. Prerequisites and study method

| Prerequisite | Reuse here |
|---|---|
| [04 — Command syntax and exit status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Command name, arguments, immediate status |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Identify implementation and consult local manuals |
| [07 — Navigation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | Working directory and builtin `cd` |
| [08 — Path resolution](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md) | Absolute and relative pathnames |
| [09 — Workspace creation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Safe temporary directories |
| [10 — File operations](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | Exact cleanup |
| [12 — Metadata and canonical paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Inspect known executables and symlinks |

Reuse Stage 0 process and filesystem knowledge. Follow the admission and safe-command policies in `00-Stage-1-Overview/` and [lesson 02](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md). If you cannot distinguish a shell from a terminal or explain why a failed `cd` must stop dependent writes, revise the earlier lessons.

Learn by predicting the category, candidate pathname, output and status; checking the documentation; executing a bounded example; comparing evidence; and explaining the discrepancy. Simple shell assignments, `printf`, quoting, `if`, redirection, functions and shebangs appear as supervised recipes. Their formal treatment comes later; no advanced scripting is required.

## 3. What a command name can represent

Consider typing `printf '%s\n' hello`. The name `printf` is not necessarily a disk filename. Bash can interpret a name in different ways.

| Category | Meaning | Example | Execution implications |
|---|---|---|---|
| Reserved word | Part of shell grammar, recognized in the appropriate syntactic position | `if`, `then` | Not an executable lookup |
| Alias | Text replacement recognized when Bash reads an eligible command word | `alias greet='printf ...'` | Alters the command before execution |
| Function | Named group of shell commands | A custom `greet()` | Usually executes in the calling shell's context |
| Builtin | Operation implemented by Bash itself | `cd`, `type`, `help` | Does not need an external executable for the builtin operation |
| External executable | Program or executable script located in the filesystem | `/usr/bin/ls` | Normally runs in a separate execution environment |

A name can have more than one interpretation. For example, `printf` often exists both as a Bash builtin and as a GNU executable. The builtin can work without its external counterpart. A function can shadow a builtin or executable. A name's meaning can differ between shells, users, containers and sessions.

### 3.1 Why a builtin matters

`cd` must affect the working directory of the shell you are using. A separate child process cannot change its parent's directory through an ordinary directory change. Bash supplies `cd` as a builtin for that reason. A shell function can also change the current shell's state; an alias is only a textual replacement, not itself a process. A builtin used in a subshell or pipeline may operate in a separate context; do not generalize the simple interactive case to every execution context.

### 3.2 Reserved words versus ordinary commands

`if` is part of Bash's grammar, not a program to locate and launch. `type -t if` can identify it as a keyword, but this does not mean `command if` will execute an `if` statement. Syntax determines whether the parser recognizes the word. This distinction will matter when you write conditionals and loops later.

## 4. How Bash resolves commands

The following diagram is a simplified model for ordinary Bash simple commands, with default non-POSIX lookup behavior and normal builtins enabled.

```text
Typed command text
        |
        v
Parse shell grammar; expand eligible aliases while reading input
        |
        v
Expand words and establish arguments/redirections
        |
        v
Ordinary command name
        |
        +-- contains slash? --> resolve specified pathname --> attempt execution
        |
        +-- no slash --> function with this name?
                           | yes --> run function
                           v no
                         enabled builtin?
                           | yes --> run builtin
                           v no
                         cached executable location usable by lookup?
                           | yes --> attempt execution at cached path
                           v no cache
                         search PATH entries in order
                           | found --> attempt execution
                           v not found --> diagnostic / command-not-found handler
```

This is not a literal syscall trace. Alias substitution happens while reading shell input, before normal command lookup. It is not simply another directory in PATH. Reserved words and compound commands are parsed as grammar. POSIX mode, special builtins, disabled builtins, shell options, command-not-found handlers and exceptional errors can change details. In particular, a stale cache entry may fail at execution rather than automatically falling back to another candidate; Bash's `checkhash` option affects checking cached paths.

After locating an external program, the shell normally arranges execution and collects its status for a foreground command. The kernel resolves the file path and checks execution conditions; an executable script may require a separate interpreter. A missing interpreter, incompatible architecture, missing permissions or a no-execution mount can cause failure even if discovery was successful. Do not run a file just because a lookup command found it.

### 4.1 Names containing a slash

`ls` requests normal command lookup; `/usr/bin/ls` names a particular pathname. `./labtool_demo` names a file in the current working directory. The latter two bypass ordinary executable PATH search. The explicit relative pathname still depends on your working directory, and an absolute path may traverse symlinks or be different inside a container. An explicit name does not authenticate the file. Verify the path, ownership, provenance and intended permissions before executing it.

## 5. PATH — ordered executable search directories

`PATH` is a shell variable conventionally exported to child processes. Bash consults it for external command search. Its value is a colon-separated list of directories, not a list of programs or flags.

Illustrative value: `/opt/team/bin:/usr/local/bin:/usr/bin:/bin`.

```text
Requested name: tool

/opt/team/bin/tool    absent
/usr/local/bin/tool  executable candidate --> selected on fresh search
/usr/bin/tool        another candidate (not reached for selection)
/bin/tool            another possible pathname
```

Search is normally left to right; an eligible executable in an earlier directory takes precedence over later ones. A remembered executable may take precedence over a fresh search. If a candidate exists but cannot be executed, Bash may continue searching or return an execution error depending on the situation. Do not infer executable eligibility solely from filename existence.

### 5.1 Read a PATH value

- An absolute directory entry is independent of the current working directory as a spelling.
- A relative directory entry is interpreted relative to the current working directory.
- A dot entry or a zero-length entry (leading/trailing colon or adjacent colons) can make Bash search the current directory.
- `/bin` and `/usr/bin` may identify the same directory on merged-`/usr` systems. Two printed candidate names do not necessarily indicate two installations.
- Shell lookup and a child process's executable search need not match. Unexported variables, shell functions, shell options and the child implementation matter.

Never add `.` or an empty entry to PATH for convenience. Never prepend a downloads folder, shared data directory, repository checkout or otherwise untrusted directory. An earlier writable directory can allow an unintended executable to shadow a trusted command. Appending untrusted directories is also unsafe: a command missing from earlier directories could still resolve there.

### 5.2 Safe temporary changes

Use a disposable shell or a subshell, not a change to your real startup files. For a supervised test, `PATH=/usr/bin:/bin` selects conventional system directories on admitted Ubuntu/Debian Linux. Check these locations and their trust first; other environments may use different directories. A PATH assignment in Bash clears remembered command locations. Later lessons cover environment inheritance and persistent configuration in detail.

Do not replace your actual login-shell PATH with a guessed list, and do not add random directories to fix a missing command. Investigate the intended installation and supported version first.

## 6. type — inspect Bash's interpretation

`type` is a Bash builtin. It is usually the first tool for an unexpected command in the current Bash session.

| Syntax | Question answered |
|---|---|
| `type NAME` | How does this Bash identify the name? |
| `type -a NAME` | What matching categories and executable candidates are visible? |
| `type -t NAME` | What is the category of the selected interpretation? |
| `type -p NAME` | If the interpretation is an external file, what pathname is reported? |
| `type -P NAME` | What external pathname is reported even if a builtin or function shadows it? |
| `type -ap NAME` | Which external matches appear in a fresh PATH search, without consulting the hash table? |

The capital `P` and lowercase `p` are distinct. In Bash, `type -p` and `type -P` can report a remembered pathname, so `-P` alone is not a guarantee of fresh search order. Use `type -ap` when investigating all current disk candidates. `type -t` can report `alias`, `keyword`, `function`, `builtin` or `file`; for an unknown name it produces no category and returns nonzero. `type` returns success when all requested names are found, so a multi-name query can contain useful output and still fail overall.

Example reasoning: `type -a printf` may identify both builtin and disk files. `type -t printf` in a clean default Bash reports `builtin`. That is not a contradiction: the first investigates alternatives; the second classifies the selected interpretation.

Use `help type` to check installed Bash syntax. Do not assume Bash-specific flags work in another shell's `type`.

## 7. command — inspect availability or bypass a function

Bash's `command` builtin has two main roles: report information about a name or invoke a command without ordinary function lookup for the operand.

| Syntax | Purpose |
|---|---|
| `command -v NAME` | Compact description of the interpretation in the current shell |
| `command -V NAME` | More descriptive report |
| `command NAME ARG...` | Execute the operand with ordinary function lookup suppressed |
| `command -p NAME ARG...` | Use the implementation's standard-utility search path for lookup |

`command -v` is often a good availability check and is widely supported by POSIX shells. Its output is not guaranteed to be an absolute executable pathname: a builtin or function may be represented by its name, and an alias by a definition. Treat output as information, not executable code. Never feed it to `eval` or blindly invoke its output.

Check a single name at a time and capture the status immediately. A success means a lookup result, not proof of a trustworthy executable or successful execution. `command -V` output is intended for human interpretation, and format varies.

`command NAME` can bypass a same-named function but can still select a builtin. The operand is not ordinarily expanded as an alias in that position; Bash parsing rules (such as a preceding alias replacement ending in a blank) can affect alias expansion. Use a clean environment, and do not treat `command` as a security boundary. `command -p` is not a general way to find third-party software and does not guarantee provenance. For a verified external file, explicitly invoke its authorized pathname.

## 8. which and whereis — external discovery tools

### 8.1 which

On many Linux distributions, `which` is an external utility or script that searches PATH for executable file names. Some implementations offer shell integration or different options; verify the implementation before relying on it. In particular, an ordinary external `which` cannot generally inspect the calling Bash's private aliases and functions or its command hash table.

| Syntax (common implementation) | Purpose |
|---|---|
| `which ls` | Find an executable candidate for `ls` |
| `which -a ls` | List matching executable pathnames, where supported |
| `which cd` | May find nothing even though `cd` is a working builtin |

Debian's documented `which` implementation uses status 0 when all requested executables are found, 1 when any are missing or not executable and 2 for an invalid option. Other implementations can differ. Its result need not be canonicalized. `which` itself is a command name that can be shadowed or absent. Check `type -a which` first.

Do not rely on `which` to answer what a shell will actually execute when functions, aliases, builtins or caching are involved. Use `type` and `command -v` for that purpose.

### 8.2 whereis

The util-linux `whereis` searches for associated program files, manuals and source files in its configured search locations, which may include PATH, MANPATH and system directories. Its scope is not a recursive search of the entire computer. It is also not Bash's command resolution algorithm.

| Syntax (util-linux) | Purpose |
|---|---|
| `whereis ls` | Look for associated binaries, manuals and sources |
| `whereis -b ls` | Restrict to binary locations |
| `whereis -m ls` | Restrict to manual/documentation locations |
| `whereis -s ls` | Restrict to source locations |
| `whereis -l` | Report effective search locations |

An output line such as `ls: /usr/bin/ls /usr/share/man/man1/ls.1.gz` is illustrative. A minimal installation may show no manual. Source files may not be installed. A name followed only by a colon means no matching locations were reported; inspect the output, not just the exit status. A matching pathname does not establish that the file is executable, preferred by Bash or trusted. `whereis -l` can reveal local paths; keep the result private or redact it.

### 8.3 Choose the right tool

| Question | Preferred approach |
|---|---|
| Is this name a Bash function, builtin, alias or file? | `type -t NAME` |
| What alternatives exist in this Bash? | `type -a NAME` |
| Can this shell resolve this name? | `command -v NAME` and status |
| Which disk candidates are in PATH right now? | `type -ap NAME` in Bash; `which -a` if implementation supports it |
| Where are installed documentation or source artifacts? | `whereis -m NAME`, `whereis -s NAME` |
| Where does a known pathname resolve? | `realpath -e` on that approved pathname |
| Which version actually runs? | Verify a trusted candidate and use its documented version option or known functional test |

## 9. Command caching — why PATH order may not be the entire answer

Bash normally remembers successful external lookups to reduce repeated searches. The table belongs to the shell, not the whole OS. `hash` displays remembered locations; `hash -t NAME` queries a remembered location; `hash -r` clears the table. `hash -d NAME` removes one entry. `hash -p PATHNAME NAME` explicitly associates a name with a pathname; it is used only in a harmless controlled experiment below. Do not use it to redirect real commands.

Imagine an environment initially contains only version B of a tool in the second search directory. Bash caches B. Later, version A is added to the first directory without changing PATH. A subsequent invocation may still use B. Clearing the cache in the appropriate shell forces a new search on subsequent execution. Reassigning PATH also clears the table in Bash. A new shell is another way to start with fresh state, but startup files can introduce new differences. Diagnose before clearing evidence.

`hash -t` and `type -ap` answer complementary questions: what the shell remembers, and what the current ordered directories contain. Neither verifies a program's origin.

## 10. Laboratory admission and standard fixture

Use an admitted native Linux, Ubuntu guest or WSL Linux home environment under a normal user. Do not use root, `sudo`, real production directories or host-mounted data. A private directory is not a containment boundary for untrusted programs. The only new executables below are two tiny scripts you create yourself, whose complete contents are shown.

Use an approved clean Bash with trusted system directories. On the admitted Ubuntu/Debian environment, confirm `/usr/bin/env`, `/bin/bash`, `/bin/sh`, `/usr/bin` and `/bin` are the expected system locations. If different, stop and adapt using local documentation. To start a disposable shell (from the approved normal-user shell):

```bash
/usr/bin/env -i HOME="$HOME" PATH=/usr/bin:/bin TERM=dumb LC_ALL=C /bin/bash --noprofile --norc
```

This drops inherited environment variables, including `BASH_ENV` and exported functions; it does not isolate files or privileges. Keep the approved home and avoid a personal shell with secrets. Exit the disposable shell when done, not your original terminal. Verify `id -u` is nonzero and `pwd -P` is in the approved environment. The HOME must be the authorized Linux home without colon characters or untrusted symlink components.

Start a fresh fixture for **each** guided experiment. Use the following supervised setup in that shell. Stop if a command fails or the printed directory is not the fresh private directory you expected.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Before creating or executing anything else, use `command -v` separately for `labtool_demo`, `lab_greet_demo` and `labtool_demo_missing_931` in the clean shell. All three must be absent (nonzero status); if a name already resolves, stop rather than execute an unintended command. Verify your system search directories are trusted. Only after manually checking the preceding results, create the fixture:

```bash
mkdir -- input output logs first second
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\n' > 'input/with space.txt'
printf 'hidden\n' > input/.hidden
printf 'dash\n' > input/-note.txt
printf '%s\n' '#!/bin/sh' "printf '%s\\n' FIRST" > first/labtool_demo
printf '%s\n' '#!/bin/sh' "printf '%s\\n' SECOND" > second/labtool_demo
chmod u+x -- first/labtool_demo second/labtool_demo
cat -- first/labtool_demo second/labtool_demo
```

Inspect both script bodies: each must consist of the `/bin/sh` shebang and a `printf` command printing exactly `FIRST` or `SECOND`. The shebang chooses the system interpreter; `chmod u+x` adds owner execution permission only to the two known new files. These are supervised uses of script execution and permissions; detailed administration belongs to module 02 and scripting to lesson 30. Verify both are regular files, not links, with `ls -l` and `stat`; the directories must be private. Do not continue after partial setup, unexpected entries, or evidence of other writers. Only the synthetic scripts may be executed by experiments involving altered PATH. No personal executable search paths are changed.

The expected outputs below are predictions; names and installed utilities vary. Record what you actually observe. When `which` or `whereis` is unavailable, use the specified documentation fallback and keep the corresponding live gate pending rather than installing software for this exercise.

## 11. Guided experiments

### Experiment 1 — Classify names and find alternatives

Predict which names are builtins and which are syntax or external executables. Use the same approved clean shell.

```bash
type -a cd
command -v ls
type -a printf
type -t if
type -t cd
type -t ls
```

Expected in a conventional Bash/GNU environment: `cd` is a builtin; `ls` resolves to a system pathname; `printf` can appear as both builtin and external executable; `if` is a keyword; `ls` is a file. Paths and number of candidates vary. Explain why a builtin does not need an executable file of the same name. If a category differs, inspect the shell and don't assume failure of the underlying utility.

### Experiment 2 — Compare type and command output

```bash
command -v cd
command -V cd
type -t printf
type -P printf
type -ap printf
command -v printf
```

Expected: `cd` and `printf` resolve as builtins; the external search can list a disk version of `printf` where installed. If the external version is absent, that part is pending; the builtin can still work. Inspect `type -P` versus `type -ap`. Do not assume `command -v printf` is a filesystem path.

### Experiment 3 — Compare which with Bash lookup

```bash
if command -v which >/dev/null; then
  type -a which
  which ls
  printf 'which ls status=%s\n' "$?"
  which -a printf
  which cd
  printf 'which cd status=%s\n' "$?"
else
  printf '%s\n' 'which unavailable: documented-only comparison'
fi
command -v cd
```

Expected for a Debian-style external `which`: it finds executable `ls` and possibly external `printf`, but generally no standalone `cd`. A nonzero `which cd` alongside a successful `command -v cd` demonstrates different lookup semantics. A particular platform may have an external `cd`; report the actual result and explain the implementation. If `which -a` is not supported, skip that option and read local help/man documentation. Avoid treating missing output as proof that Bash cannot execute the name.

### Experiment 4 — Discover associated files with whereis

```bash
command -v whereis
if command -v whereis >/dev/null; then
  whereis ls
  whereis -b ls
  whereis -m ls
  whereis -s ls
  whereis labtool_demo_missing_931
  printf 'whereis query status=%s\n' "$?"
fi
```

Expected: the utility may report binaries and documentation for `ls`, depending on installation. The intentionally unknown name generally has only a label and colon in its result; the status can still be zero. This differs from `command -v` failure. If absent, document the util-linux manual behavior and defer live evidence. Avoid reporting actual search paths or package inventories publicly.

### Experiment 5 — Predict fresh PATH order

```bash
(
  PATH="$lab/first:$lab/second:/usr/bin:/bin"
  type -ap labtool_demo
  command -v labtool_demo
  labtool_demo
  PATH="$lab/second:$lab/first:/usr/bin:/bin"
  type -ap labtool_demo
  labtool_demo
)
command -v labtool_demo
printf 'outside subshell status=%s\n' "$?"
```

Expected: first search lists `first` before `second` and prints FIRST; after reassignment the order reverses and output is SECOND. In the clean parent shell neither directory is in PATH, so the final lookup should fail unless a coincidental real command has that name. If a real command conflicts, stop and choose a fresh synthetic name throughout. Parent PATH is unchanged because parentheses create a subshell environment. Never perform this experiment with real command names or unknown executable directories.

### Experiment 6 — Explicit path versus ordinary lookup

```bash
(
  PATH="$lab/first:/usr/bin:/bin"
  labtool_demo
  "$lab/second/labtool_demo"
  ./second/labtool_demo
)
```

Expected: FIRST, SECOND, SECOND. The explicit absolute and relative paths bypass PATH selection. Verify that your working directory is still the fixture before the relative invocation. This does not prove that explicit paths are secure in general; you have reviewed these exact script bytes and ownership beforehand.

### Experiment 7 — A function shadows an external executable

```bash
(
  PATH="$lab/first:/usr/bin:/bin"
  labtool_demo() { printf '%s\n' FUNCTION; }
  type -a labtool_demo
  command -v labtool_demo
  labtool_demo
  command labtool_demo
  unset -f labtool_demo
  labtool_demo
)
```

Expected: `type` shows a function and an external file; the compact lookup can print just the function name. Normal invocation prints FUNCTION. The `command` builtin suppresses function lookup and prints FIRST; after removing only the synthetic function, normal invocation also prints FIRST. The parent shell's definitions remain unchanged. This syntax is a preview of lesson 35, not a requirement to write advanced functions.

### Experiment 8 — Alias substitution occurs while parsing

Use a disposable shell, not a subshell grouping of the following lines. Enter the lines separately; in noninteractive Bash, the explicitly enabled alias-expansion option is needed. Do not paste inside an `if`, function or other compound construct.

```bash
shopt -s expand_aliases
alias lab_greet_demo='printf "%s\n" ALIAS'
type -t lab_greet_demo
command -v lab_greet_demo
lab_greet_demo
unalias lab_greet_demo
command -v lab_greet_demo
printf 'after removal status=%s\n' "$?"
shopt -u expand_aliases
```

Expected: category `alias`, an alias description, then ALIAS. After removal, lookup returns nonzero in the clean shell. Bash reads a complete command before executing it; defining an alias on the same command line as its first use may not work as expected. `shopt -u` disables alias expansion in this disposable test shell; exit it afterward. Alias productivity and interactive configuration are covered in lesson 23.

### Experiment 9 — Inspect and clear a remembered command

```bash
(
  PATH="$lab/first:$lab/second:/usr/bin:/bin"
  hash -r
  labtool_demo
  hash -t labtool_demo
  hash -p "$lab/second/labtool_demo" labtool_demo
  hash -t labtool_demo
  type -P labtool_demo
  type -ap labtool_demo
  labtool_demo
  hash -r
  labtool_demo
  hash -t labtool_demo
)
```

Expected: first normal execution prints FIRST and caches the first pathname. The deliberate cache association points to second; `type -P` can report the second path while `type -ap` lists first before second. Execution prints SECOND; clearing the cache restores ordinary search and execution prints FIRST. This uses explicitly set cache state rather than simulating a software installation. Inspect paths before the deliberate override. The change is local to the subshell and the only possible candidates are your own fixed harmless scripts. Do not apply `hash -p` to installed commands.

### Experiment 10 — Missing name versus found but unusable

```bash
(
  PATH="$lab/first:/usr/bin:/bin"
  command -v labtool_demo_missing_931
  printf 'lookup status=%s\n' "$?"
  labtool_demo_missing_931
  printf 'execution status=%s\n' "$?"
  ./input/sample.txt
  printf 'non-executable status=%s\n' "$?"
  command -v labtool_demo
  labtool_demo
)
```

Expected in clean default Bash: missing-name lookup nonzero, attempted missing-name execution 127, explicit invocation of the known non-executable fixture 126, then FIRST. Before running, verify `input/sample.txt` has no execute bits and contains only the standard text fixture. Never test this with an unknown or executable file. A command-not-found handler or different shell can alter the observed status. Do not try `sudo` or make the data file executable to silence the diagnostic. The exercise is about diagnosing the cause.

## 12. Troubleshooting and safety decision process

When an automation job invokes the wrong utility, stop dependent writes before investigation.

```text
Confirm environment and intended tool/version
        |
Check name category: type -t / type -a / command -v
        |
Alias/function/builtin? --> inspect definition or choose a verified explicit path
        |
External? --> compare type -ap with hash -t (if remembered)
        |
Check expected trusted directories, pathname, mode, interpreter and version
        |
Missing? --> consult official package/tool instructions; no guessed installation
        |
Use clean disposable shell; make smallest authorized correction
        |
Verify both the selected executable and its actual functional result
```

| Symptom | Investigation | Safe response |
|---|---|---|
| `which cd` finds nothing | `type -t cd`, `command -v cd` | Recognize a builtin, not a missing package |
| Wrong interpreter selected | `type -a` and `type -ap` for the intended interpreter name | Compare approved environment and verified paths; do not assume `python` and `python3` are interchangeable |
| A function or alias hides the intended file | `type -a NAME` | Inspect definition privately; use a clean shell or approved explicit pathname |
| A new executable is not selected | `hash -t NAME`, `type -ap NAME` | Record the discrepancy before clearing cache in the affected disposable shell |
| Terminal works, CI fails | Compare shell type, PATH and initialization context | Correct the declared environment rather than copying personal startup files |
| Command found but fails to execute | Check known file mode, interpreter, architecture, mount restrictions and exact diagnostic | Escalate only through authorized owner; do not blindly add permissions |
| `whereis` prints only a label | Check whether files/manuals are installed and use `command -v` | Do not infer shell unavailability from associated-file search |
| Unexpected executable in a shared directory | Stop before execution, inspect trust and permissions | Remove untrusted search entry through approved configuration process; investigate possible compromise |

Avoid copying an entire PATH or function definition into shared evidence: it may disclose home paths, internal tools, credentials embedded in definitions, or private infrastructure. Do not execute lookup results as code, use `eval`, run unknown installers, or change system symlinks. PATH is not a sandbox. An executable can read or change any resource allowed by its process permissions. Canonicalizing a path does not eliminate races or prove authenticity. In hostile or multi-user environments, ask the responsible security/platform team for approved execution mechanisms.

### Compatibility and trade-offs

Bash's `type` flags, alias behavior and cache details are implementation-specific; `command -v` is more portable, but its output still depends on the shell. `which` implementations differ, and `whereis` is commonly supplied by util-linux rather than the shell. BusyBox, BSD/macOS, restricted containers and WSL can expose different utilities, locations and search paths. On WSL, imported Windows paths or interop can complicate lookup; stay within the approved Linux lab. Never execute a Windows program merely to investigate a name. A minimal image may omit `which`, `whereis` or manuals; use local help and approved official documentation, not unreviewed installation scripts.

Use local `help type`, `help command`, `help hash`, and installed `man 1 which` or `man 1 whereis` when available. If the manual or utility is missing, record that fact and consult the documentation for the actual implementation. Useful functional references are the GNU Bash manual, Debian's utility manuals and the util-linux manual. Do not assume that a newer manual describes your installed version exactly.

Explicit interpreter paths increase predictability in a fixed deployment but can reduce portability across hosts. A controlled PATH gives flexibility to select environments, but must be declared and protected. Shell functions and aliases improve interactive convenience yet can cause hidden dependencies if relied on in automation. A cache speeds lookup but can obscure changes. Select the mechanism according to the execution contract, not convenience alone.

## 13. Engineering applications

| Discipline | Typical issue | Application of this lesson |
|---|---|---|
| Software engineering | Test runner or interpreter version mismatch | Verify name resolution in the same environment as the failing job |
| Data engineering | Scheduled pipeline finds a different CLI | Declare the approved executable environment and verify input/output contracts |
| DevOps and SRE | Interactive terminal differs from CI or service | Compare lookup, startup context and tool availability before changing configuration |
| ML and MLOps | Wrong Python environment or model tool | Verify the intended interpreter and actual version before launching expensive work |
| GenAI and AI infrastructure | Different model-serving CLI inside host/container | Verify execution context and executable provenance; avoid unnecessary GPU jobs for diagnosis |
| Backend/distributed systems | Tool name collision during deployment | Use declared trusted paths and reproducible environment metadata |

For example, suppose a pipeline expected a particular Python runtime but logged a different version. Do not install another Python immediately. First identify the process environment, then compare `type -a python`, `command -v python` and available disk candidates. Consult the project's documented interpreter contract, inspect the approved candidate and its version, then run a small deterministic test. This is a diagnosis workflow, not instructions to execute an unknown interpreter. The actual Python environments and dependency management are taught later.

## 14. Independent exercises

Use a fresh authorized fixture. Predict the result before consulting help; record actual output and status afterward. The expected competencies are provided, but full solutions are intentionally withheld.

1. Classify `cd`, `printf`, `if`, `ls` and a missing synthetic name. Explain why grammar differs from executable discovery.
2. Discover all alternatives for `pwd` in your Bash. Compare the category and disk candidates. Explain any duplicate paths using earlier path-resolution knowledge.
3. Construct a three-directory search-order example on paper, including two matching names. Predict selection for a fresh search and for a cached later candidate.
4. In the private fixture, make the second harmless executable take precedence in a subshell without changing the parent PATH. Demonstrate the parent state remains unchanged.
5. Create a new harmless function with a synthetic name that also exists as an executable in your fixture. Compare `type`, `command -v`, normal invocation and function bypass. Remove the function safely.
6. Compare `which` with shell lookup for a builtin. If absent, use documentation and mark the live part pending. Explain why an executable result can differ from the shell's selected interpretation.
7. Use `whereis` to distinguish binary and manual results for a known utility; explain how missing documentation differs from a missing executable. Mark unavailable tooling pending.
8. Reproduce and diagnose a cached later candidate in a clean fixture. Capture the cached path and current candidate order before correcting the cache. Prove the corrected output.
9. On paper, identify security problems in the illustrative PATH `/trusted/bin::./tools:/shared/bin`. Explain how to remediate without running any program from those locations.
10. Write a diagnosis plan for a hypothetical CI job with a wrong interpreter. Identify evidence to collect, privacy redactions, a minimal controlled test and a stop/escalation condition.

Do not consult complete solutions until you have attempted the tasks. You may use official manuals and the previous lessons. If you cannot independently explain why the selected executable differs from the first result printed by a discovery tool, revisit sections 3–9.

## 15. Evidence, cleanup and mastery gate

### 15.1 Evidence worksheet

| Field | Record |
|---|---|
| Environment | Approved lab type, Bash version, utility implementation and availability |
| Question and prediction | Expected category, ordered candidates, selected path and status |
| Command and observed result | Exact synthetic command, sanitized output and immediate status |
| Interpretation | Alias/function/builtin/file; fresh lookup or cached path; why result occurred |
| Functional verification | FIRST/SECOND/FUNCTION/ALIAS as applicable, actual result, no unexpected modifications |
| Safety and recovery | Approved fixture, no privilege changes, parent state unchanged, cleanup evidence |
| Remaining limitation | Missing utility/manual, compatibility differences, pending live tasks |

Label expected, documented-only and actually observed results distinctly. Replace actual lab root and private system paths with `<LAB>` or `<REDACTED>` in evidence after inspection; do not type these placeholder strings into commands. An unavailable tool is not a successful practical test. A status of zero alone is not a verified engineering outcome.

### 15.2 Explicit cleanup

Return to the disposable shell whose `lab` variable still identifies this experiment. Verify the physical directory with `pwd -P`, compare it to your recorded new private directory, inspect all entries including hidden files, and confirm they are exactly the synthetic fixture. Stop if any unexpected file, symlink or location is present. Save only sanitized evidence outside the fixture in an approved place. Remove the individually named files and then empty directories; these are the only removals authorized by this lesson.

```bash
rm -- first/labtool_demo second/labtool_demo input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt
rmdir -- first second input output logs
cd -- "$HOME" && rmdir -- "$lab"
```

Execute each line only after the preceding succeeds. If `rmdir` refuses, inspect and record the reason rather than escalating to recursive deletion. Verify the recorded lab directory is absent and the approved parent remains intact. Exit the disposable shell. If you created additional independent practice files, inspect and explicitly remove only those known files first, or use the approved disposable VM recovery procedure.

### 15.3 Progression gate

Proceed only when you can independently:

- Explain the ordinary Bash lookup order, parsing-time alias substitution and the role of the cache, with relevant limitations.
- Use `type -a`, `type -t`, `command -v` and a fresh disk search to diagnose a collision.
- Explain and demonstrate `which` and `whereis` on available tools, with missing live exercises recorded pending.
- Predict and verify two different PATH orders and demonstrate an explicit path that bypasses ordinary search.
- Explain why finding a pathname and obtaining exit 0 do not prove that the intended tool ran correctly.
- Correct a synthetic cache conflict and verify the output without changing the parent environment.
- Identify untrusted search directories and refuse unsafe execution, preserve fixture data and complete cleanup.

All applicable safety and independent demonstration gates must pass; if any required live activity is unavailable, keep that gate pending and arrange an authorized compatible lab. Do not mark mastery based on reading the lesson or copying a guided solution. Use the Stage 1 overview progress register for remediation and reassessment.

## 16. Key takeaways and next lesson

Bash resolves ordinary names through functions, builtins and external lookup after parsing, including alias processing. `type` and `command -v` inspect shell interpretation; `which` usually finds executable pathnames; `whereis` finds associated files. Ordered PATH entries and cached locations can both affect external selection. Trust and functional verification are separate from discovery.

Next: [14 — Shell expansion, globbing and hidden files](14-shell-expansion-globbing-and-hidden-files.md). Later, [15 — Quoting](15-single-double-quotes-escaping-and-whitespace.md), [20 — Environment variables](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md), [21 — PATH and locale](../SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md), [22 — Startup files](../SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md), [23 — Aliases](../SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md) and [35 — Functions](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md) deepen these mechanisms. Reuse the evidence in [Lab 04 — Environment diagnosis](../Labs/04-environment-path-and-shell-startup-diagnosis.md).
