# 20 — Shell Variables, export, env, printenv, and unset

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC05-Shell-Environment-Configuration-and-Productivity/`

## 1. Purpose and learning objectives

Suppose a data-processing program reads its input location and experiment label from environment variables. You set the label in your terminal, start the program, and discover that the program cannot see it. You export the label, run a second experiment with a temporary override, and then discover that the first label is still present in your shell. These results are not random: they follow the shell's rules for assignment, export and process inheritance.

After this lesson you should be able to:

- Create, assign, expand and remove ordinary scalar shell variables without breaking argument boundaries.
- Explain the difference between a shell variable, an exported variable and the environment supplied to an executable.
- Use `export`, `printenv`, `env` and `unset` according to their different responsibilities.
- Predict the visibility of a variable in a parent shell, a subshell and a separately invoked child shell.
- Distinguish an unset variable from an empty value; interpret `printenv` output together with its exit status.
- Apply a one-command environment override without changing the parent shell.
- Diagnose configuration failures with minimal, privacy-preserving evidence and explain why an environment is not a secret vault.

Advanced means understanding process boundaries and reliable local configuration within this module. Persistent shell setup, detailed `PATH` and locale management, function-local variables and advanced parameter expansion belong to later lessons. No application deployment, cloud account or real credentials are required.

## 2. Prerequisites and learning method

| Earlier file | Reuse |
|---|---|
| [04 — Command syntax and exit status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Capture status immediately. |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Verify local command behavior. |
| [09 — Temporary resources](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Create a private workspace. |
| [13 — Command resolution](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | Distinguish builtins and external utilities. |
| [14 — Shell expansion](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) | Predict splitting and globbing. |
| [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve a value as one argument. |
| [16 — Standard streams](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) | Separate result bytes and diagnostics. |
| [17 — Redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | Capture output in fresh files. |
| [18 — Pipes](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md) | Recall that commands may execute in separate contexts. |
| [19 — Command chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Gate dependent actions and preserve failure status. |

Reuse Stage 0 process, memory and runtime concepts and the Stage 1 overview's admission and safety policies. If you cannot explain why a child shell cannot change its parent's working directory, revisit lesson 07 before continuing. Use the same reasoning for variables, while distinguishing variable state from shared filesystem changes.

For each experiment, predict the parent value, export attribute, child value and exit status; inspect relevant help; execute on a fresh fixture; compare actual bytes and state; explain any mismatch; repeat independently. Treat shown outputs as expected examples, not claims about your computer.

## 3. Shell variables and the process environment

### 3.1 A variable is a named piece of shell state

A scalar shell variable associates a name with a string value. Bash also supports attributes and other variable types; this lesson uses ordinary scalar variables only. A shell may keep a variable for its own expansions without making it visible to an external executable.

An environment is a collection of string entries passed to a program when it starts. Conventionally each entry consists of a name, an equals sign and a value. Names are case-sensitive; values can include spaces, equals signs and newlines, but cannot contain an embedded NUL byte. Environment entries are strings, not typed Python objects, file descriptors or structured data. Applications decide what a value means, including whether a string such as `4` is interpreted as an integer.

A useful analogy is a notebook (the shell's full variable state) and a set of configuration slips selected for a departing worker (the child's initial environment). Marking an entry for export selects it for future departures. It does not make the notebook shared memory.

```text
Parent Bash process
  shell variables                 export attribute
  DEMO=local                      absent
  DEMO_LABEL=trial A               present
           |
           | constructs environment for external program
           v
Child program at startup
  DEMO_LABEL=trial A               available
  DEMO                             not supplied
```

The diagram omits other inherited settings. It is a conceptual model, not a process trace.

| State in a clean parent Bash | Shell expansion | New ordinary external command sees |
|---|---|---|
| `DEMO` unset | `${DEMO-unset}` gives `unset` | No entry named `DEMO` |
| `DEMO=local` (not exported) | `local` | No entry named `DEMO` |
| `export DEMO=local` | `local` | `DEMO=local` |
| `export DEMO=` | Empty string | `DEMO=` |
| `export -n DEMO` after exporting a value | Same value | No entry named `DEMO` |
| `unset -v DEMO` | Unset | No entry named `DEMO` |

These rows assume no intervening command-local override and an ordinary, writable variable. An export attribute on a name without a value is not the same as a supplied empty entry.

### 3.2 How inheritance works internally

On Linux, a program can be started with `execve`, receiving an argument vector and a separate environment vector. Each vector is terminated by a null pointer; each string is NUL-terminated. Normally Bash arranges for an external foreground command to execute in a separate process and waits for the outcome. A process created by `fork` begins with a logically separate copy of the parent's address space (typically optimized using copy-on-write). An `execve` call replaces the calling process's program image rather than creating another process. The new image receives the specified environment. Shell builtins can run without starting an external process.

```text
Bash: shell variables + export attributes
                    |
           select exported values
           apply command-local changes
                    |
                    v
          argument vector    environment vector
              argv                 envp
                    \             /
                     execve(program, argv, envp)
                               |
                         new program image
                               |
                 reads or changes its own values
```

A separately invoked child Bash imports suitable environment entries as exported shell variables. A Bash subshell written `( commands )`, by contrast, starts with a copy of the existing shell execution environment, including ordinary unexported variables. Both contexts can modify their own variables, but ordinary changes do not propagate back into the parent shell. A child can still change shared files or communicate through pipes: process isolation of variables is not isolation of all effects.

The environment is an initialization and configuration mechanism, not a live subscription. Changing a value in the parent later does not update an already-running child's private environment. A program may deliberately reload configuration from another channel, but that is application behavior, not automatic environment inheritance.

## 4. Creating, assigning and expanding variables

### 4.1 Assignment syntax

The ordinary Bash assignment form is `NAME=value`, with no spaces around `=`. Choose descriptive names using ASCII letters, digits and underscores, starting with a letter or underscore. `DEMO_LABEL` and `DEMO_INPUT` are examples. Uppercase is customary for exported configuration, not an export requirement; lowercase names are valid too. Avoid reserved or special variables and collisions with existing configuration.

| Form (illustrative syntax) | Meaning |
|---|---|
| `DEMO=local` | Set a scalar value in the current shell. |
| `DEMO='trial A'` | Store text containing a space. |
| `DEMO=` | Set the value to the empty string. |
| `DEMO_COPY="$DEMO"` | Store the current value of DEMO in another variable. |
| `"$DEMO"` | Expand the value as one argument in an ordinary command. |
| `"${DEMO}_run"` | Clearly delimit the variable name before a suffix. |
| `"${DEMO-unset}"` | Substitute `unset` only if DEMO is unset. |
| `"${DEMO:-default}"` | Substitute `default` if DEMO is unset or empty. |

`DEMO = local` is not assignment syntax: Bash treats `DEMO` as a command name with arguments. `DEMO =local` and `DEMO= local` are also different constructs; the latter assigns an empty value for a command named `local`. Do not run these mistaken forms. Assign without a leading `$`; use `$` when expanding a value.

In an ordinary scalar assignment, Bash does not perform word splitting or pathname expansion on the right-hand value. Nevertheless, quote literal text and use clear quoted expansions for readability and for later reuse as command arguments. An existing exported name stays exported when assigned a new value. A previously imported name can already be exported; never assume that a plain assignment makes an existing name private.

### 4.2 Expansion is not lookup by the receiving program

When Bash evaluates `printf '%s\n' "$DEMO"`, Bash substitutes the value before invoking `printf`. The receiving command does not need `DEMO` in its environment. When Bash evaluates `printenv DEMO`, however, the external utility receives the name `DEMO` as an argument and looks up that name in its own environment. The difference explains why a shell variable can print successfully through `printf` but be absent from `printenv`.

Avoid `printenv "$DEMO"` unless you intentionally want to look up a variable whose **name** is stored in DEMO. Use a fixed format string: `printf '%s\n' "$DEMO"`. Unquoted expansion can produce several arguments or expand wildcards; a string containing literal quotes is not re-parsed into safe syntax. Never evaluate a value as shell code.

### 4.3 Empty, unset and defaulted are different

An empty string is a legitimate value with length zero. An unset variable has no assigned value. Under normal Bash settings, expanding either using `$DEMO` appears empty, but a child program may distinguish absence from an explicitly empty entry.

The forms `${DEMO-unset}` and `${DEMO:-default}` are limited previews of parameter expansion; the former tests only absence and the latter also tests emptiness. Neither changes DEMO. Detailed parameter expansion follows in lesson 31. Under `set -u`, direct expansion of an unset ordinary variable can fail; this is addressed in lesson 38.

## 5. export and unset — change the current shell

`export` and `unset` are Bash builtins. They act on the shell where they run, not on a machine-wide configuration database. For ordinary names in Bash:

| Syntax | Effect | Safety note |
|---|---|---|
| `export DEMO` | Mark DEMO for export. | Check the existing value first, using synthetic data only. |
| `export DEMO=local` | Assign and mark for export. | Only use an approved name and value. |
| `export -n DEMO` | Remove the export attribute; keep its value. | Bash-specific option, not a portable sh assumption. |
| `unset DEMO` | Remove the variable; if no variable exists, Bash may remove a same-named function. | Prefer `unset -v DEMO` for explicit variable removal. |
| `unset -v DEMO` | Remove the variable and its export state. | Cannot remove a readonly variable. |
| `unset -f NAME` | Remove the named function. | Documentation only; function design belongs to lesson 35. |

Successful operations normally return 0; invalid names/options or prohibited modifications can produce nonzero status. Unsetting an absent ordinary variable is normally successful; it is not a test for existence. Consult `help export` and `help unset` in the admitted shell. Avoid `export` or `export -p` without specific names in a real session: those forms may display a broad list of values. Bash can also export functions; do not use that feature in this module's examples.

`export -n` and `unset` affect future launches. They do not retract a value already delivered to a child, erase history or logs, clear copies from process memory, or revoke a credential. Exiting a shell discards its ordinary variable state; a startup file or supervisor can supply the same values again in a subsequent session.

## 6. env and printenv — inspect or modify an execution environment

`env` and `printenv` are external GNU Coreutils utilities in the baseline environment. Confirm the implementation with `type` or `command -v` and local documentation. Their responsibilities differ from the shell builtins.

| GNU syntax (examples only) | Purpose |
|---|---|
| `printenv DEMO` | Print the value of a named environment entry. |
| `printenv DEMO DEMO_LABEL` | Print named values, in requested order when found. |
| `env DEMO=temporary bash -c 'printf "%s\n" "$DEMO"'` | Supply a modified environment to one command. |
| `env -u DEMO printenv DEMO` | Remove DEMO from the launched command's environment. |
| `env -i DEMO=isolated /usr/bin/printenv DEMO` | Start with an empty environment and add only DEMO for this executable. |

GNU `printenv` returns 0 if all requested names were found, 1 if any were missing and 2 for other errors. It can print found values while returning nonzero for a missing name. A found empty value produces only a newline under normal output mode; a missing name produces no value output. The optional GNU `-0` changes the record terminator to NUL; do not display NUL-delimited output directly to the terminal. Values may themselves contain newlines, so plain lines are not a general structured serialization format.

GNU `env` returns the invoked program's status if it runs, or 125 for an error in `env` itself, 126 when a command is found but cannot be invoked and 127 when not found. The same numeric value can also be returned by a launched program. Use diagnostics and actual outcomes, not the number alone.

Without a command, `env` displays its resulting environment. Without named operands, `printenv` displays the entire environment. Do not use either bare form on real workloads. They may reveal tokens, account data, infrastructure paths and other private values. Read local documentation with `env --help` and `printenv --help`, not with an indiscriminate environment dump.

`env -i` starts a program with no inherited environment, plus supplied entries. It can break legitimate programs that expect `PATH`, `HOME`, locale or other configuration. A child program can also create additional variables itself. Use an explicitly verified absolute executable path for the minimal environment example; this is a reproducibility tool, not a security sandbox or complete process isolation mechanism.

## 7. Temporary assignments and process boundaries

Bash supports a prefix assignment before an ordinary external command: `DEMO=temporary printenv DEMO`. This supplies the new value for that invocation without changing the parent variable. `env DEMO=temporary printenv DEMO` gives a similar result by constructing the modified environment in the utility before launching the target.

Do not generalize prefix assignment behavior to every builtin, function, special builtin or POSIX-mode shell. Some contexts have different persistence rules. For this lesson use ordinary external commands; explicit parent assignments and temporary overrides should be separate and easy to audit.

An important timing distinction: argument expansion in the calling shell normally happens before the temporary assignment becomes the invoked program's environment. Thus the environment may contain a temporary value while an argument expanded by the parent still contains the old one. A single-quoted `bash -c` script delays expansion until the child interprets it. Use only fixed trusted script text; never construct that script from untrusted variable data.

```text
Parent DEMO=local
  |
  | DEMO=temporary bash -c '... "$DEMO" ... "$1" ...' _ "$DEMO"
  |                                                        |
  |                                          parent expands argument: local
  v
Child Bash
  DEMO=temporary
  $1=local
  |
  exits; parent DEMO remains local
```

A temporary variable assignment is not a temporary file or a rollback mechanism. The invoked command can still make persistent filesystem changes or launch descendants that inherit its environment.

## 8. Laboratory admission and standard fixture

Use an admitted normal-user Linux Bash environment from lesson 02. The approved Linux home must be private, owned by the learner, not a host share, and free of untrusted concurrent writers. Do not modify actual startup files, install packages, use sudo, or put real secrets into any example. No network, GPU or paid resources are needed.

Before starting, confirm `id -u` is nonzero, check the approved physical home, and verify `bash`, `env`, `printenv`, `mkdir`, `mktemp`, `cat`, `head`, `ls`, `rm` and `rmdir` using `command -v`. Verify `/bin/bash` and `/usr/bin/printenv` are trusted executables on your baseline system (use a verified equivalent absolute path if needed). Check available storage. If any prerequisite fails, stop and use documentation until the lab is admitted.

In the dedicated lab terminal, after confirming the trusted executable paths, start a fresh Bash without ordinary profile or rc files and with a small explicitly selected environment. The following is a supervised setup recipe; detailed startup behavior is taught in lesson 22. It avoids inherited `BASH_ENV` and ordinary environment surprises. Use this only in the admitted lab, not to launch an arbitrary workload. Enter no real credentials.

```bash
/usr/bin/env -i PATH=/usr/bin:/bin HOME="$HOME" LC_ALL=C HISTFILE=/dev/null /bin/bash --noprofile --norc
```

Check again that the session is non-root. Run this fixture recipe in that clean session, independently for every guided experiment. Use a new shell and new fixture for independent exercises. The `&&` chain stops subsequent commands if an earlier command fails. Only continue if the command succeeds and the final printed path is the newly allocated directory in the approved home. Otherwise stop and inspect the exact partially created resources; never delete unknown paths.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") &&
  cd -- "$lab" &&
  mkdir -- input output logs &&
  printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
  printf 'one\n' > 'input/with space.txt' &&
  printf 'hidden\n' > input/.hidden &&
  printf 'dash\n' > input/-note.txt &&
  pwd -P
```

All names are synthetic. Each experiment uses a subshell `( ... )` so assignment, export and unset changes disappear when it finishes. The subshell still has access to the fixture: it is not a sandbox. Do not turn on automatic exit-on-error or nounset for these controlled experiments; the fresh Bash normally has them disabled. Inspect the fixture with `ls -la -- input` and verify the starting physical directory before each experiment. All expected output below uses the specified fixture and a clean Bash with GNU tools; version or platform differences must be recorded rather than ignored.

## 9. Guided practical experiments

### Experiment 1 — Assignment, expansion and argument boundaries

**Predict:** Can the shell expand a value that an external command cannot see? What is the difference between a copied value and a variable reference?

```bash
(
  DEMO='trial A'
  DEMO_COPY="$DEMO"
  DEMO=updated
  printf 'current=<%s> copy=<%s>\n' "$DEMO" "$DEMO_COPY"
  printf 'suffix=<%s>\n' "${DEMO}_run"
  printenv DEMO
  printf 'lookup=%s\n' "$?"
)
```

Expected stdout:

```text
current=<updated> copy=<trial A>
suffix=<updated_run>
lookup=1
```

The copy is an independent string; the braces delimit the name. No environment entry was supplied to `printenv`. Its status 1 is expected, while the final `printf` succeeds. No files should change.

### Experiment 2 — Roadmap baseline: export and temporary override

```bash
(
  DEMO=local
  bash -c 'printf "child=%s\n" "${DEMO-unset}"'
  export DEMO
  printenv DEMO
  env DEMO=temporary bash -c 'printf "%s\n" "$DEMO"'
  printf '%s\n' "$DEMO"
  unset DEMO
  printf 'after=<%s>\n' "${DEMO-unset}"
)
```

Expected stdout:

```text
child=unset
local
temporary
local
after=<unset>
```

The original six roadmap commands are preserved. `export` changes visibility, `env` temporarily overrides the value, and `unset` removes it. A child cannot see the unexported `local` until export is performed. The final check is an additional observation, not part of the original baseline.

### Experiment 3 — Empty is not missing

```bash
(
  unset -v DEMO
  printenv DEMO
  printf 'missing_rc=%s\n' "$?"
  export DEMO=
  printenv DEMO
  printf 'empty_rc=%s\n' "$?"
  printf 'absence-default=<%s> empty-default=<%s>\n' "${DEMO-unset}" "${DEMO:-default}"
  printenv DEMO DEMO_MISSING
  printf 'mixed_rc=%s\n' "$?"
)
```

Expected stdout (the two blank lines are intentional):

```text
missing_rc=1

empty_rc=0
absence-default=<> empty-default=<default>

mixed_rc=1
```

Explain why the mixed lookup can return some output and still fail. The default-value expansions do not change the variable. A blank line alone cannot establish whether an entry exists; capture the status.

### Experiment 4 — Export attributes survive reassignment

```bash
(
  export DEMO=first
  DEMO=second
  printenv DEMO
  export -n DEMO
  printf 'shell=%s\n' "$DEMO"
  printenv DEMO
  printf 'lookup=%s\n' "$?"
  export DEMO
  printenv DEMO
)
```

Expected stdout:

```text
second
shell=second
lookup=1
second
```

The new assignment retains the export attribute. `export -n` removes that attribute without removing the value. Re-exporting sends the value again. Do not assume this option exists in every shell.

### Experiment 5 — Parent, subshell and new Bash

```bash
(
  DEMO=parent
  ( printf 'subshell=%s\n' "$DEMO"; DEMO=subshell )
  bash -c 'printf "new-shell=%s\n" "${DEMO-unset}"'
  export DEMO
  bash -c 'DEMO=child; printf "child=%s\n" "$DEMO"; unset -v DEMO'
  printf 'parent=%s\n' "$DEMO"
  printenv DEMO
)
```

Expected stdout:

```text
subshell=parent
new-shell=unset
child=child
parent=parent
parent
```

The parentheses copy the shell's full variable state. A new Bash started as an external command receives the exported environment instead. The child's assignment and unset do not modify the parent's copy. Draw both branches of the process relationship before running.

### Experiment 6 — Prefix assignment, env and parent expansion

```bash
(
  DEMO=local
  DEMO=prefix printenv DEMO
  env DEMO=wrapper printenv DEMO
  DEMO=temporary bash -c 'printf "environment=%s argument=%s\n" "$DEMO" "$1"' _ "$DEMO"
  printf 'parent=%s\n' "$DEMO"
  printenv DEMO
  printf 'parent_lookup=%s\n' "$?"
)
```

Expected stdout:

```text
prefix
wrapper
environment=temporary argument=local
parent=local
parent_lookup=1
```

Here `_` is the child script's `$0`; the next argument is `$1`. This is a supervised recipe; positional parameters are taught in lesson 31. Neither prefix assignment nor `env` makes DEMO exported in the parent. The outer shell expands the last argument while its value is still `local`.

### Experiment 7 — Remove or minimize the environment for one invocation

```bash
(
  export DEMO=parent DEMO_LABEL='trial A'
  env -u DEMO printenv DEMO
  printf 'removed_lookup=%s\n' "$?"
  env -u DEMO printenv DEMO_LABEL
  env -i DEMO=isolated /usr/bin/printenv DEMO
  env -i DEMO=isolated /usr/bin/printenv DEMO_LABEL
  printf 'isolated_lookup=%s\n' "$?"
  printenv DEMO DEMO_LABEL
)
```

Expected stdout:

```text
removed_lookup=1
trial A
isolated
isolated_lookup=1
parent
trial A
```

`-u` removes one name for the invoked command, leaving other inherited entries. `-i` starts from no inherited entries. Neither alters the parent. Do not apply `-i` to a real application without an explicit required-environment contract.

### Experiment 8 — Quoting and data that resembles code

```bash
(
  DEMO='input/with space.txt'
  cat -- "$DEMO"
  printf 'quoted=<%s>\n' "$DEMO"
  printf 'unquoted=<%s>\n' $DEMO
  export DEMO='literal * $HOME; %s'
  printenv DEMO
  printf 'data=<%s>\n' "$DEMO"
)
```

Expected stdout:

```text
one
quoted=<input/with space.txt>
unquoted=<input/with>
unquoted=<space.txt>
literal * $HOME; %s
data=<literal * $HOME; %s>
```

The deliberately unquoted expression is allowed only in this harmless preview. Never use unquoted data for a filesystem mutation. The literal metacharacters are data: they do not turn into a command when expanded in a fixed quoted argument. The path still needs an authorization check; quotation does not validate it.

### Experiment 9 — Failure and variable lifetime

```bash
(
  export DEMO=local
  export 'DEMO-BAD=value'
  printf 'invalid_export=%s\n' "$?"
  env DEMO=temporary bash -c 'exit 7'
  printf 'child_rc=%s\n' "$?"
  unset -v DEMO
  printenv DEMO
  printf 'after_unset=%s\n' "$?"
  unset -v DEMO
  printf 'repeated_unset=%s\n' "$?"
)
```

Expected stdout on the baseline Bash:

```text
invalid_export=1
child_rc=7
after_unset=1
repeated_unset=0
```

Expect a diagnostic on stderr for the invalid variable name. Its wording may vary. The test only uses an intentionally invalid synthetic name. The child's controlled exit status is passed through `env`; the second unset succeeds because the absence condition is already satisfied. Notice that the overall subshell's final successful print is not proof that all commands succeeded. This is an intentional negative-test sequence, not production error handling.

### Experiment 10 — Integrated local configuration contract

Use an approved input path and a synthetic experiment label. Supply both variables to a child, capture the result and diagnostic streams separately, and verify an intentional missing-file override. The child command is a fixed trusted recipe, not a string assembled from input. The two possible paths are explicitly known synthetic paths within this fresh fixture. No arbitrary user-supplied paths are accepted. Verify `output/` and `logs/` are new fixture directories and contain no files before starting.

```bash
(
  export DEMO_INPUT='input/with space.txt' DEMO_LABEL='trial A'
  bash -c 'printf "label=%s\n" "$DEMO_LABEL"; head -n 1 -- "$DEMO_INPUT"' > output/result.txt 2> logs/result.err
  rc=$?
  printf 'result_rc=%s\n' "$rc"
  cat -- output/result.txt
  test ! -s logs/result.err
  printf 'empty_diagnostic=%s\n' "$?"
  env DEMO_INPUT=input/missing.txt bash -c 'head -n 1 -- "$DEMO_INPUT"' > output/missing.txt 2> logs/missing.err
  rc=$?
  printf 'missing_rc=%s\n' "$rc"
  test ! -s output/missing.txt
  printf 'empty_missing_result=%s\n' "$?"
  test -s logs/missing.err
  printf 'diagnostic_present=%s\n' "$?"
  printf 'parent_input=%s\n' "$DEMO_INPUT"
)
```

Expected stdout on the baseline:

```text
result_rc=0
label=trial A
one
empty_diagnostic=0
missing_rc=1
empty_missing_result=0
diagnostic_present=0
parent_input=input/with space.txt
```

Verify that `output/result.txt` contains exactly `label=trial A` and `one`, each followed by a newline (18 bytes: 14 + 4). `logs/result.err` and `output/missing.txt` should exist as empty regular files; `logs/missing.err` should contain a diagnostic for the missing file. Verify existence and type with `test -f` or `ls -l` before concluding that an empty-file check passed: `test ! -s` can also succeed when a file is absent. The successful original input still contains `one` plus a newline. A missing input is not equivalent to a valid empty result even though its output file is empty. This is a verification exercise with a deliberate failure, not a complete production job runner.

## 10. Troubleshooting, safety and compatibility

### 10.1 Evidence-first diagnosis

| Symptom | Likely question | Safe investigation |
|---|---|---|
| Shell can print a value; program cannot see it | Was it exported? | In a synthetic reproduction, compare fixed-format shell expansion and `printenv NAME`, recording status. |
| `printenv` seems blank | Is it empty or missing? | Save status immediately; test only a known nonsecret name. |
| Wrong label despite temporary assignment | Did the parent expand an argument first? | Compare a fixed child expansion to a parent-expanded argument. |
| Change disappeared after command ended | Was it command-local or in a subshell? | Draw the process tree and identify the assignment's execution context. |
| Exported value persists unexpectedly | Was an existing export attribute retained? | Use a clean synthetic shell and reproduce export, reassignment and removal. |
| New shell has a different value | Did startup processing or the launcher override it? | Reproduce in the clean lab; refer to lesson 22 for startup files. |
| Program fails with `env -i` | Does it require omitted settings? | Consult the program's environment contract; restore normal launch by leaving the temporary command, not by editing global settings. |
| Variable contains spaces or `*` | Were arguments split or globbed? | Preview with fixed-format `printf`, then quote the expansion. |

If troubleshooting a real application, verify the environment at the actual launch boundary (shell, scheduler, service manager, container launcher, IDE or CI runner). A variable exported in an unrelated terminal does not automatically reach that launcher. Do not restart services, inspect other users' processes, or alter production configuration to complete this lesson.

### 10.2 Credential and diagnostic protection

Environment variables are convenient for passing configuration, but they are not encrypted storage. A child may inherit values it does not need, logs and traces may expose them, and an authorized observer may be able to inspect a process's initial environment. Linux access to process environment information is subject to permission checks; it is not universally public and may not reflect later changes. Do not read other processes' environment files as an exercise.

Use only synthetic values here. In professional systems use an approved secret-delivery mechanism, limited scopes, short-lived credentials where supported and application-specific redaction. Minimize the names inherited by each workload. Do not print tokens, paste whole environments into chats or bug reports, put secrets in command history, pass secrets unnecessarily through arguments, enable broad tracing, or publish crash dumps. In the event of suspected exposure, follow organizational incident procedures and revoke or rotate the affected credential. `unset` is not revocation or secure memory erasure.

Never set arbitrary `PATH`, `HOME`, shell startup variables, loader-related settings or other security-sensitive names from untrusted input. They can alter program behavior or executable selection. Use fixed known variable names and validate values against the consuming program's contract. Do not treat a `.env` file as trusted executable shell code; formats and parsers differ. File loading and persistence are beyond this lesson.

### 10.3 Compatibility and trade-offs

Bash and common Bourne-style shells support ordinary assignments, export, unset and external-command prefix assignments. Bash-specific features such as `export -n` and function export require explicit compatibility checks. GNU utility options such as `env -u`, `printenv -0` and exact exit codes should be checked against the installed implementation. Do not assume all Unix-like systems have identical executable paths or GNU tools. Use local `help`, `man`, `--help` and `--version` as appropriate; missing tools are a documented limitation rather than grounds for unapproved installation.

Native Linux, a VM, WSL 2 and a container can all host this learning workflow if admitted and compatible. Initial environments may differ due to launchers, profiles, host integrations or container image configuration. A minimal environment does not remove inherited descriptors, restrict filesystem access or enforce authorization. If the utilities are unavailable, paper-trace the process boundaries and mark the corresponding live evidence pending.

## 11. Engineering applications and trade-offs

| Engineering context | Use of this lesson | Verification and trade-off |
|---|---|---|
| Software/backend engineering | Choose a synthetic application mode at startup. | Distinguish unset from empty; validate required settings instead of silently accepting defaults. |
| Data engineering | Pass the approved input and experiment label to a local data job. | Quote paths, verify the input and resulting data; configuration convenience does not enforce scope. |
| DevOps and CI | Give one test invocation a different configuration. | Command-local overrides limit accidental drift, but an actual CI launcher may supply different settings. |
| ML and MLOps | Run two reproducible experiments with distinct nonsecret labels. | Record the sanitized configuration and actual outputs; environment values alone do not make experiments reproducible. |
| GenAI and AI infrastructure | Configure a local synthetic inference mode without touching global settings. | Minimize credential inheritance, avoid logging secret values and verify that the application reads the intended name. |

An environment variable is useful for small textual launch-time configuration. Large or structured configuration, validation, secret management and coordinated updates often need purpose-built mechanisms. Those are downstream design topics, not implementation requirements here. A child cannot configure its parent through ordinary variable assignment; use explicit communication and validated configuration interfaces when designing more complex systems.

## 12. Independent practice

Attempt these without copying the guided examples or asking for complete solutions. Use fresh synthetic fixtures and names, approved commands and fixed trusted child script text. For every task record predictions, outputs, immediate statuses, parent state and verification. Hints identify the mechanism, not the complete solution.

| Task | Requirement and acceptance evidence | Hint |
|---|---|---|
| I1 — Assign and copy | Create a two-word label, copy it, modify the original, prove the copy is unchanged. | Assignment stores a value. |
| I2 — Visibility | Show a new Bash cannot see an ordinary fresh variable until it is exported. | Separate shell expansion from child lookup. |
| I3 — Empty or missing | Produce both cases with a different variable name; identify them using status and bytes. | Named environment lookup. |
| I4 — Export state | Reassign an exported variable; remove its export attribute without losing the value; restore it. | Bash builtin documentation. |
| I5 — Boundaries | Compare a subshell, new Bash and original shell with different values. | Inherited shell state versus environment. |
| I6 — Temporary configuration | Run two commands with different overrides; prove the parent state is unchanged. | Prefix assignment and env. |
| I7 — Selective removal | Launch a command without one of two exported names and verify both names remain in parent. | Modify only the child environment. |
| I8 — Quoting | Inspect a synthetic value containing spaces, `*` and a literal dollar sign; prove argument boundaries. | Use a fixed-format read-only preview. |
| I9 — Failure diagnosis | Diagnose a synthetic missing configuration without broad environment output; distinguish expected absence from a utility error. | Status plus named lookup. |
| I10 — Integrated workflow | Use a new label and another known fixture input, capture separate result/diagnostic streams to new files, deliberately override to a missing fixture path, verify both outcomes and unchanged parent. | Reuse 16–19; check bytes and status. |

Reasoning checkpoint: why can an unexported value appear in a command's argument vector? Why is a subshell different from a freshly executed Bash? Why does an environment override not establish a rollback boundary? What would you do if a real token appeared in a debug trace? Explain before reviewing any notes. No complete independent solutions are supplied here.

## 13. Evidence, explicit cleanup and mastery gate

Record each result as documented expected, illustrative, or observed in your own learner lab. Record shell and utility versions, non-root authorization, the synthetic name (not a real credential), initial state, expected export/child behavior, actual output and immediate status, verification of parent state, and any deviation. Avoid collecting actual usernames, home paths, full process environments or real configuration values. A useful worksheet:

| Experiment | Shell value (synthetic) | Exported? | Predicted child value/status | Observed value/status | Parent unchanged? | Explanation / limitation |
|---|---|---|---|---|---|---|
| Your record | | | | | | |

After each guided experiment, verify the four original inputs are intact and no unexpected files or links exist. For experiment 10 only, inspect the four explicitly created output/diagnostic files, then remove exactly those files after verifying they are regular files owned by you and located in the approved fixture. If any file is absent or unexpected, stop and reconcile the inventory; do not use a recursive deletion. The following is the cleanup for experiment 10 only; skip this block for experiments 1–9.

```bash
rm -- output/result.txt output/missing.txt logs/result.err logs/missing.err
```

Only after verification of the physical fixture path, regular input files, no links and empty output/log directories, remove the four known inputs and empty directories, then leave the fixture and remove its empty root. The variable `lab` must still be the exact private directory returned by mktemp, within the approved physical home. Check `pwd -P` and compare with the recorded path before executing. Stop if any step fails. Never use this recipe for real files.

```bash
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt &&
  rmdir -- input output logs &&
  cd -- "$HOME" &&
  rmdir -- "$lab"
```

For independent activities with different outputs, inspect and remove only the exact synthetic files you created, not the filenames of experiment 10 unless they actually match. A failure of `rmdir` indicates a remaining entry or another problem: inspect rather than escalate. After cleanup, leave the dedicated shell with `exit` (ensure it is not your outermost terminal). The outer shell is not changed by variable operations inside this session.

**Mastery gate (lesson-level learning checkpoint):** advance only when you can demonstrate assignment and quotation, correct empty/unset detection, export and unexport behavior, parent/child isolation, one-command overrides and safe selective inspection. Complete I1–I10 independently, explain the four reasoning questions, retain sanitized evidence for both success and failure, and verify cleanup. Any use of real secrets, unapproved state changes, broad environment dumps or unverified filesystem mutation requires remediation. Documentation-only work does not count as live practical mastery. These are lesson-level checkpoints; the later module assessment remains the authoritative integrated gate.

If you struggle with argument boundaries, revisit 15. If you cannot explain a status, revisit 04 and 19. If parent and child behavior is unclear, redraw the process model and repeat experiments 2, 5 and 6 with new values before reassessment. Use the relevant Lab 04 exercises later to integrate these skills.

## 14. Key takeaways and next lesson

- Assignment sets a value; export selects it for future executable environments. These are different operations.
- A separately invoked program receives its own environment; a Bash subshell also copies unexported shell state. Ordinary changes do not flow back to the parent.
- `printenv NAME` reads the environment, not the parent's complete shell state. Empty and unset can have different status and application semantics.
- `env` and prefix assignments support command-local configuration. `unset -v` removes a variable; Bash `export -n` removes only its export attribute.
- Quote data, validate values, inspect minimal named settings and verify real outputs and statuses. Never confuse exported credentials with secure storage.

Continue to [21 — PATH, HOME, SHELL, and locale configuration](21-path-home-shell-and-locale-configuration.md) after demonstrating mastery. Consolidate this lesson in [Lab 04 — Environment, PATH, and shell startup diagnosis](../Labs/04-environment-path-and-shell-startup-diagnosis.md).
