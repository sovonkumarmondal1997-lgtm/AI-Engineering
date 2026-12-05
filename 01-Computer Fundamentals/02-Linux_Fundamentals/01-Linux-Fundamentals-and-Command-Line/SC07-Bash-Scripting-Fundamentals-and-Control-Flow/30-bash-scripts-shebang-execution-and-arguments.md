# 30 — Bash Scripts, Shebang, Execution and Arguments

| Curriculum context | Value |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `02-Linux_Fundamentals/` |
| Module | `01-Linux-Fundamentals-and-Command-Line/` |
| Subcategory | `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/` |
| File | `30-bash-scripts-shebang-execution-and-arguments.md` |
| Scheduled position | 31 of 62 (original lesson number 30) |
| Level | Beginner → advanced within foundational script execution |
| Suggested study effort | 90–120 minutes plus independent practice and remediation |

## 1. Purpose and learning outcomes

Imagine preparing the same engineering workspace every morning: check the working directory, print an experiment label and inspect a small input file. Typing the same commands manually is possible, but it is easy to forget a step, change the order or use the wrong path. A Bash script records commands in a text file so that the workflow can be reviewed, repeated and tested.

This lesson establishes the execution model needed for every remaining Bash lesson. You will write a first script, select its interpreter deliberately, run it with arguments, distinguish output from exit status and verify that the actual result matches the intended behavior. The objective is not to automate an entire production environment yet. It is to understand exactly what runs, in which shell, with what input and with what authority.

By the end, you should be able to:

- Explain what a script is and how Bash interprets it.
- Construct a readable script with a shebang, comments, simple assignments and commands.
- Compare explicit interpreter invocation, direct execution and sourcing.
- Explain how Linux selects the interpreter for a directly executed script and how `PATH` affects `/usr/bin/env`.
- Safely inspect and adjust execution permission on a newly created private file.
- Distinguish the script's location from the current working directory.
- Pass a simple argument, including a value with spaces, and inspect the basic argument count.
- Separate stdout, stderr, exit status and resulting state.
- Diagnose common execution errors without escalating privileges or modifying the system.
- Create, execute and independently verify a small script in an authorized sandbox.

## 2. Prerequisites and learning method

| Prior lesson | Knowledge to reuse |
|---|---|
| [03 — Terminal, shell, console and TTY](../SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | Shell vs terminal; interactive vs noninteractive execution. |
| [04 — Command syntax and exit status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Arguments and immediate status capture. |
| [07 — Directory navigation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md), [08 — Paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md), [09 — Temporary resources](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Location, private files and directories. |
| [13 — Command resolution](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md), [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | How Bash finds commands and preserves arguments. |
| [16 — File descriptors](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), [17 — Redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md), [19 — Command chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Streams, quoted here-documents and status-based gates. |
| [20 — Environment variables](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md), [21 — PATH and environment](../SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md), [22 — Bash startup](../SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md), [24 — Substitution](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Inheritance, startup behavior and capturing stdout. |
| [28 — printf and read](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md), [43 — Nano and Vim](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md) | Fixed output formats and saving text files. |

Reuse Stage 0 knowledge of processes, files, interpreters, execution and security. Follow the `00-Stage-1-Overview/` admission and safe-command policies. Review the earlier lessons if you cannot explain why `"two words"` is one argument or why a failed `cd` must not be followed by a write.

Study in this order: understand the mechanism → predict the result → inspect the script → check syntax → execute in the admitted workspace → capture the status → verify output and state → explain discrepancies → repeat independently. All examples below are **documented/expected** unless you personally execute them and record observations. Do not confuse reading, guided success or a syntax check with mastery.

## 3. What is a Bash script?

A script is a file containing instructions in a language understood by an interpreter. A Bash script contains Bash shell-language instructions. Unlike a compiled native executable, ordinary Bash source text is read and interpreted by Bash as it runs. The `.sh` suffix is a naming convention: it does not select an interpreter, confer execution permission or prove safety. A file without an extension may be an executable script; a file named `task.sh` may contain something entirely different.

An interactive Bash shell normally reads commands you enter. A Bash script normally runs noninteractively and reads commands from a file. Both use the same language, but startup configuration, job control, alias behavior and input availability may differ. A noninteractive script can still have terminal-connected standard streams. Conversely, a script in CI may have no TTY at all.

Scripts are useful for small, repeatable command orchestration: workspace setup, artifact inspection, launching a known program, recording experiment metadata and checking results. They make a procedure inspectable and version-controllable, but do not automatically make it correct, secure, portable, atomic or reproducible. A script repeats mistakes just as efficiently as correct commands.

### 3.1 Basic structure

The following is an illustrative complete script. It is not a command to paste directly at your prompt; save it as a file during the guided activity.

```bash
#!/usr/bin/env bash
# Print a greeting for an engineering lab.
name=${1-world}
printf 'hello %s\n' "$name"
```

| Line | Meaning |
|---|---|
| `#!/usr/bin/env bash` | Interpreter directive for direct execution on a compatible Linux system. |
| `# Print ...` | A comment describing the purpose. Bash ignores this comment. |
| `name=${1-world}` | Assign the first argument to `name`, using `world` if the argument is absent. An explicitly empty argument stays empty. |
| `printf 'hello %s\n' "$name"` | Print text with a fixed format and a quoted data value. The final command's status is the normal script status here. |

Use one logical step per line, meaningful variable names, comments explaining intent and constraints, and consistent indentation. Blank lines aid readability. Shell assignments do not have spaces around `=`. Comments start at an unquoted `#` beginning a shell word in ordinary script parsing; `#` in a quoted string is data. A comment is not a safety mechanism and does not disable adjacent executable commands.

The small `${1-world}` recipe previews parameter expansion. Detailed positional parameters, defaults, `shift` and argument forwarding belong to lesson 31. Conditions, loops and functions will be taught in their respective lessons rather than introduced prematurely here.

## 4. The shebang and interpreter selection

### 4.1 Why the first line matters

The shebang starts with the two bytes `#!` at the very beginning of a script. When a compatible Linux kernel is asked to execute that script directly, it recognizes the interpreter directive and arranges for the specified interpreter to run the script. For ordinary Bash parsing of the file, the shebang is a comment; its special role is at the operating-system execution boundary.

Common choices:

| Directive | Selection mechanism | Trade-off |
|---|---|---|
| `#!/bin/bash` | Use the executable at the specified absolute path. | Predictable path if it exists; does not pin an exact Bash version. Fails where the path is absent. |
| `#!/usr/bin/env bash` | Start `/usr/bin/env`, which locates `bash` using the inherited `PATH`. | Adapts to installations in different directories; requires `env` at that path and a trusted, appropriate `PATH`. |
| `#!/bin/sh` | Use the system's `sh` interpreter. | Appropriate only for scripts designed for the target shell's supported language. Do not assume `sh` is Bash. |

Choose Bash deliberately for this module. Use the roadmap's `#!/usr/bin/env bash` in the lab after checking the environment. A production image might prefer a known absolute interpreter path combined with a pinned image/version. Neither choice alone guarantees the same dependencies, environment or output across systems.

On Linux the optional text after an interpreter path is passed as a single optional argument; do not assume a shebang is parsed like a shell command line. For example, adding multiple separate flags to an `env` shebang is not generally portable. GNU `env -S` supports splitting arguments where available, but is unnecessary here. Use a short, simple directive. Do not place blank lines, spaces or a UTF-8 byte-order mark before `#!`. Use LF (Unix) line endings; CRLF can introduce a carriage return into the interpreter name or its argument. A missing or incompatible interpreter is an execution problem, not evidence that the script itself has vanished.

### 4.2 Internal execution model

```text
Interactive Bash (caller)
   │ parses words, quoting and redirection
   │ locates ./output/hello.sh by its supplied path
   ▼
Execution request in a process (Linux execve)
   │ checks file/path permissions and execution policy
   │ recognizes #!/usr/bin/env bash
   ▼
/usr/bin/env receives bash, script path and supplied arguments
   │ searches trusted PATH for bash, invokes it
   ▼
Bash interpreter reads the script as text
   │ sets script parameters, parses and executes commands
   ├── stdout (fd 1) → terminal or redirected output
   ├── stderr (fd 2) → terminal or redirected diagnostics
   └── exit status → caller, which can check $? or use &&
```

This is a simplified conceptual diagram of the ordinary foreground invocation. Bash commonly creates a child process for an external command and waits for it; `execve` itself replaces a process's program image rather than creating another process. `env` can likewise replace its own program image with the selected Bash executable. A Bash builtin can perform work within that interpreter without launching a separate executable. Other commands may create additional processes. Do not infer exact PID counts from this diagram.

The child normally inherits its working directory, exported environment, and open standard descriptors subject to redirection and execution rules. Shell-local variables are not ordinarily exported automatically. Noninteractive Bash may read the file named by `BASH_ENV`; merely using `--noprofile --norc` does not suppress that mechanism. Reuse lesson 22 for clean-shell diagnosis. The interpreter runs with the process's permissions; a shebang does not grant administrator privileges.

### 4.3 Explicit execution, direct execution and sourcing

| Invocation (known local script) | What selects the interpreter? | Script execute bit needed? | Shell-state effect |
|---|---|---|---|
| `bash ./output/hello.sh learner` | Caller resolves `bash`; that interpreter reads the file. | No; readable script and accessible path required. | Normally a separate Bash process; its variable assignments and `cd` do not change the caller. |
| `./output/hello.sh learner` | Linux recognizes a valid shebang during direct execution. | Yes, along with applicable access and execution policies. | Normally a separate execution context. |
| `source ./output/hello.sh learner` | Current Bash interprets the file; no kernel shebang selection. | No; readable file required. | Runs within current shell and can change its state. |
| `. ./output/hello.sh learner` | Current shell's dot builtin interprets the file. | No; readable file required. | Same current-shell effect; Bash `source` is a synonym for dot. |
| `sh ./output/hello.sh learner` | Caller explicitly selects `sh`. | No; readable file required. | Separate shell; Bash-only syntax may fail or behave differently. |

These statements describe normal invocation, not a guarantee of successful execution. Missing search permission on a directory, access restrictions, interpreter availability and mount policy can still prevent the intended operation. Explicit `bash file` does not use the script's shebang to choose an interpreter. It is not an authorized way to evade an administrator's execution policy. If the workspace is mounted `noexec` or direct execution is prohibited, stop and request an admitted lab instead of trying to bypass it.

Without a valid shebang, some shells attempt to interpret a text file after an executable-format failure. That fallback is caller-dependent and is not the same as a reliable kernel interpreter directive. Do not rely on it.

Sourcing is appropriate for trusted shell libraries or carefully reviewed environment setup that must change the current shell. It can change variables, directories, functions, traps and shell options, or even exit the shell if the sourced code calls `exit`. A child process is not a security sandbox either: its filesystem changes and external effects can remain after it exits. Do not source an ordinary script simply because direct execution fails.

## 5. Guided workspace admission and preparation

Use an approved normal-user Linux lab (native Linux, Ubuntu VM or WSL 2 Linux home). A restricted container is acceptable only if it permits the required operations and uses an unprivileged user without host mounts. No network, GPU, package installation, real credentials or remote server is needed. A private directory reduces accidental collisions; it does not contain malicious code.

In a dedicated Bash terminal, run these read-only checks, one line at a time:

```bash
id -u
printf 'Bash=%s\n' "$BASH_VERSION"
type -a bash
command -v bash
command -v env
command -v mktemp
command -v chmod
command -v cat
command -v cmp
```

Stop if the UID is zero, Bash is not the current shell, a required command is absent or resolves unexpectedly, or your environment is not authorized. `cmp` is optional for this exercise; if it is missing, use the weaker manual comparison described in section 10.3. Confirm `/usr/bin/env` exists and is executable before using that shebang, and confirm the trusted Bash executable resolution. Do not print your full environment or history. Start with a clean trusted shell and no unexpected `BASH_ENV` or exported functions; if in doubt, revisit the environment admission and startup lesson rather than executing unknown configuration. Do not alter real shell profiles.

Verify that `$HOME` is your authorized Linux home, not a host-mounted location or an untrusted symbolic link. Create the private workspace using the following supervised recipe:

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Continue only if the complete line succeeds and the displayed physical path is the intended newly created directory. `umask 077` limits permissions on newly created objects in this dedicated shell; it does not retroactively secure existing files. `mktemp -d` creates a unique directory. Do not reuse old exercise paths.

```bash
mkdir -- input output logs
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
```

Inspect the new workspace:

```bash
pwd -P
ls -la -- input output logs
cat -- input/sample.txt
```

The expected fixture contains three lines, `alpha`, `beta`, `gamma`; output and logs are initially empty. Stop on any setup failure. All later guided commands are sequential in this same workspace unless stated otherwise. Run only the guided command blocks at the prompt, not the illustrative complete script in section 3.1; expected output, editor keystrokes and syntax templates are not shell input. All writes target previously absent, explicitly named fixture files in this private directory. If a file already exists, stop and use a fresh lab. Never overwrite a real script, follow an unverified link, or change another user's permissions. Do not copy an entire block that spans a required inspection or failure checkpoint.

## 6. Guided activity A — Write and execute your first script

### Step A1: Create and inspect the file

Use the known fixture and a quoted here-document (lesson 17) to create the script. Alternatively, use Nano or Vim from lesson 43 and save exactly the same four lines in LF format. Choose one creation method, not both. Use the editor only after confirming the path is new.

```bash
cat > output/hello.sh <<'END'
#!/usr/bin/env bash
# Print a greeting for an engineering lab.
name=${1-world}
printf 'hello %s\n' "$name"
END
```

The quoted delimiter prevents the creating shell from expanding `$name` or `${1-world}` prematurely. The text is saved for interpretation later. `>` creates or truncates a file; its use here is safe only for the newly verified destination. The delimiter `END` must be alone on its closing line.

```bash
cat -- output/hello.sh
ls -l -- output/hello.sh
bash -n ./output/hello.sh
printf 'syntax status=%s\n' "$?"
```

Read the complete four-line file before executing it. `bash -n` checks Bash syntax without executing script commands; use it only in the trusted startup environment. A zero syntax status means this parser accepted the syntax, not that the script is safe or logically correct. Full debugging belongs to lesson 40. Expected permissions in this lab are normally `-rw-------` on a fresh redirection-created file with `umask 077`; ACLs or filesystem semantics may alter the observation. Inspect the actual mode rather than assuming it.

### Step A2: Invoke Bash explicitly

```bash
bash ./output/hello.sh learner
printf 'run status=%s\n' "$?"
```

Expected:

```text
hello learner
run status=0
```

Bash is invoked as an executable program and opens the script as input. The original script does not need an execute bit for this authorized interpreter invocation. The word `learner` becomes the first positional argument. The script's greeting is stdout; the second line is produced by the caller's `printf`, not by the script itself.

### Step A3: Observe the direct-execution boundary

Before adding execution permission, confirm that `ls -l` shows no execute bit and you are running as the file's normal owner. Use a dedicated lab shell with `errexit` off (the ordinary interactive default) for all supervised negative tests. If uncertain about the shell settings, consult lesson 22 or your approved lab setup before continuing; do not alter a shared shell. Then deliberately attempt to run only this known lab script. This is a controlled permission failure, not a test against protected system files.

```bash
./output/hello.sh learner
rc=$?
printf 'direct status=%s\n' "$rc"
```

Expected on the admitted Linux Bash environment: a permission diagnostic on stderr and `direct status=126`. If your environment has different permission semantics, record the actual result and do not proceed until the policy is understood. A 126 status is commonly used for a located command that cannot execute; it is not an exclusive diagnosis of the execute bit.

### Step A4: Enable owner execution and retry

```bash
chmod u+x -- output/hello.sh && ls -l -- output/hello.sh
```

Here `chmod` changes file mode bits; `u` selects the owner class, `+` adds the indicated permission and `x` is the execute bit. It does not change other classes or file contents. GNU `--` ends option processing. Only operate on this known regular file, owned by you, in the fresh workspace. Changing permission can make a file runnable by its owner; that is why reviewing the script first matters. Do not grant everyone access, use recursive chmod, use `chmod 777`, or escalate to `sudo`. If the command fails, stop and investigate authorization instead of trying broader changes.

Expected mode on the ordinary Linux fixture: `-rwx------`. After successful permission verification:

```bash
./output/hello.sh
printf 'run status=%s\n' "$?"
./output/hello.sh 'two words'
printf 'run status=%s\n' "$?"
./output/hello.sh ''
printf 'run status=%s\n' "$?"
```

Expected:

```text
hello world
run status=0
hello two words
run status=0
hello 
run status=0
```

The third greeting contains a trailing space before the newline. The argument is present but empty. `${1-world}` distinguishes unset from empty. Do not use unquoted expansion of `$name` or use the data itself as the `printf` format.

To reverse only the execute-bit addition on this same fixture, after the remaining activities if desired, use `chmod u-x -- output/hello.sh` and inspect `ls -l` again. This restores the earlier owner execute bit state because the initial state was verified absent; it is not a general permission backup procedure. You can alternatively retain the executable while working in the lab and remove it during cleanup.

## 7. Guided activity B — Understand script arguments

The script path is not the first user argument. Bash exposes the script name and user arguments through special parameters:

| Parameter | Introductory meaning |
|---|---|
| `$0` | Script name as provided to the interpreter in a normal script invocation; not necessarily an absolute or canonical path. |
| `$1` | First supplied argument, if present. |
| `$2` | Second supplied argument, if present. |
| `$#` | Number of supplied positional arguments. |
| `$?` | Status of the most recently completed command or pipeline in that shell. |

Create a second small, read-only-in-behavior script:

```bash
cat > output/inspect-args.sh <<'END'
#!/usr/bin/env bash
# Inspect the first two synthetic arguments without executing them.
printf 'script=<%s>\n' "$0"
printf 'count=%s\n' "$#"
printf 'first=<%s>\n' "${1-absent}"
printf 'second=<%s>\n' "${2-absent}"
END
```

Inspect it fully and run:

```bash
bash -n ./output/inspect-args.sh && bash ./output/inspect-args.sh 'training run' 3
printf 'status=%s\n' "$?"
```

Expected:

```text
script=<./output/inspect-args.sh>
count=2
first=<training run>
second=<3>
status=0
```

Before running the following three invocations, predict argument count and values:

```bash
bash ./output/inspect-args.sh training run
bash ./output/inspect-args.sh '*' ''
bash ./output/inspect-args.sh
```

| Invocation's user arguments | Expected count | First | Second |
|---|---:|---|---|
| `training run` | 2 | `training` | `run` |
| `'*' ''` | 2 | Literal `*` | Empty string |
| None | 0 | `absent` | `absent` |

The caller's shell parses arguments before the script receives them. Quotes preserve spaces, literal wildcard characters and empty values; the quote delimiters are not themselves passed as part of the argument. `3` is text at this boundary, not automatically a typed integer. This demonstration prints data and never interprets it as code, paths or arbitrary actions. Do not place credentials on command lines; they can appear in histories, diagnostics or process inspection. For real operations, validating argument meaning is a separate requirement. Lesson 31 teaches full parameter handling, and lessons 32–37 teach validation and control flow.

## 8. Guided activity C — Working directory vs script location

Every process has a current working directory. Executing a file in `output/` does not automatically change the interpreter's working directory to `output/`. A relative path inside a script is normally resolved from the current working directory at the time it is used.

Create a script that reads a known synthetic file. Its contract is that the caller launches it from the lab root.

```bash
cat > output/show-sample.sh <<'END'
#!/usr/bin/env bash
# Contract: start from the lab root containing input/sample.txt.
cat -- input/sample.txt
END
```

Inspect the file before running it. Verify the current directory using `pwd -P`.

```bash
bash ./output/show-sample.sh
printf 'root status=%s\n' "$?"
```

Expected `alpha`, `beta`, `gamma`, then `root status=0`.

Now use the same script from a different working directory in a subshell. Parentheses run the enclosed commands in a subshell environment, so this experiment does not change your parent shell's directory. Reuse lesson 19's `&&` to prevent execution after a failed directory change.

```bash
( cd -- output && bash ./show-sample.sh )
rc=$?
printf 'other directory status=%s\n' "$rc"
pwd -P
```

Expected: a file-not-found diagnostic, a nonzero status (normally 1 for GNU `cat` here), and the original lab root in the final `pwd`. The script file was found in both cases, but its relative data path was not found from the second working directory. Do not invent a fallback that scans unrelated directories. Do not change to an assumed path and continue regardless of failure.

A reliable tool must define its path contract. It may require a documented launch directory, accept an explicitly authorized data path, or resolve resources relative to a verified script location. `$0` alone is not a robust canonical path: invocation spelling, symlinks and sourcing complicate it. This lesson uses an explicit lab-root contract; advanced path validation and script organization are covered later. In CI, document and check the working directory instead of assuming the interactive environment.

## 9. Guided activity D — Execution versus sourcing

Create a harmless state fragment that assigns one synthetic variable and prints it. This file has no `exit`, file writes or directory changes. Do not source any other file for this demonstration.

```bash
cat > output/state-demo.sh <<'END'
#!/usr/bin/env bash
LAB_SCRIPT_STATE=inside
printf 'script state=%s\n' "$LAB_SCRIPT_STATE"
END
```

Inspect every line. Compare the two execution contexts inside one protective subshell. The subshell confines the demonstration's variable changes to that context; it does not sandbox filesystem operations.

```bash
(
    LAB_SCRIPT_STATE=outside
    bash ./output/state-demo.sh
    printf 'after execution=%s\n' "$LAB_SCRIPT_STATE"
    source ./output/state-demo.sh
    printf 'after source=%s\n' "$LAB_SCRIPT_STATE"
)
```

Expected:

```text
script state=inside
after execution=outside
script state=inside
after source=inside
```

Trace the state changes: the first Bash process assigns its own variable; its parent retains `outside`. Sourcing runs the assignment in the same shell context that owns the variable, so the value becomes `inside`. The outermost shell remains unaffected by the controlled variable changes in the subshell. The sourced file's shebang does not choose a different shell. `.` with an explicit path would behave equivalently in this Bash example. For operational scripts, normal execution is the default; source only trusted content whose purpose is to change the current shell.

## 10. Guided activity E — Outputs, exit status and verification

### 10.1 Define the success contract

A script has at least three observable interfaces: the bytes it writes, its process exit status and the external state it changes. A success message is not necessarily proof of success; even an exit status of zero does not prove the correct file was processed. Define the expected output, failure behavior and side effects before execution.

Create a tiny synthetic failure script. It always reports a controlled failure, performs no filesystem mutation and explicitly exits with status 7. Status 7 is a teaching choice for this fixture, not a universal Linux error code.

```bash
cat > output/failure-demo.sh <<'END'
#!/usr/bin/env bash
printf 'fixture diagnostic: simulated failure\n' >&2
exit 7
END
```

After inspecting and syntax-checking it, run the following commands one at a time. Use a dedicated shell without `errexit` for these supervised negative tests; if a nonzero result ends your shell, reopen the admitted lab and investigate the shell settings before continuing. Detailed `set` options belong to lesson 38.

```bash
bash ./output/failure-demo.sh > logs/failure.stdout 2> logs/failure.stderr
rc=$?
printf 'failure status=%s\n' "$rc"
cat -- logs/failure.stderr
ls -l -- logs/failure.stdout
```

Expected status 7, the diagnostic in `failure.stderr`, and a zero-byte stdout file. The caller creates the redirection files before executing Bash. Capture `$?` immediately; another command overwrites the most recent status. `exit 7` ends the script's Bash process, not the caller in this normal invocation. Never source this failure script.

Common Bash status conventions:

| Value | Interpretation |
|---|---|
| 0 | Command reports success. |
| 1 | Common failure or false condition; consult the command contract. |
| 2 | Often incorrect usage or syntax; not universal. |
| 7 | Explicit synthetic failure in this lesson. |
| 126 | Command found but cannot be executed (typical Bash convention). |
| 127 | Command not found (typical Bash convention); may also occur in interpreter lookup failures. |
| 128 + signal number | Bash convention for termination by a fatal signal. A numeric value alone does not establish the cause. |

Use small documented integer exit codes. Bash exposes process statuses in the range 0–255. In a simple script without an explicit `exit`, the status of the last executed command normally becomes the script's status; syntax failures and other exceptional cases can change it. Avoid blindly appending `exit 0`: it may hide a real failure.

### 10.2 A final successful command can hide earlier failure

Create a deliberately flawed but harmless synthetic script (do not use this as a production pattern):

```bash
cat > output/masked-status.sh <<'END'
#!/usr/bin/env bash
false
printf 'finished\n'
END
```

Inspect it, then run in a clean Bash whose `errexit` option is off (ordinary default):

```bash
bash ./output/masked-status.sh
printf 'masked status=%s\n' "$?"
```

Expected `finished` and `masked status=0`. `false` returns 1 but this script continues and the final `printf` normally succeeds. The message reports that execution reached that point, not that every earlier operation succeeded. For a small sequential dependency, the `&&` construct already learned in lesson 19 can preserve failure and stop the dependent command:

```bash
cat > output/gated-status.sh <<'END'
#!/usr/bin/env bash
false && printf 'must not run\n'
END
```

Inspect and execute:

```bash
bash ./output/gated-status.sh
printf 'gated status=%s\n' "$?"
```

Expected status 1 and no `must not run` message. These examples illustrate a dependency, not a complete error-handling framework. Lessons 32–35 and 38 teach explicit decisions, status propagation and failure handling.

### 10.3 Verify actual output independently

Run the original greeting with a known label and compare the output byte for byte. `cmp` is introduced here only as a verification recipe; the later filesystem and administration module owns detailed file comparison.

```bash
printf 'hello learner\n' > output/expected.txt
bash ./output/hello.sh learner > output/actual.txt 2> logs/hello.stderr
rc=$?
printf 'script status=%s\n' "$rc"
```

Proceed only after recording status 0. Then verify both the content and diagnostic stream:

```bash
cmp -- output/expected.txt output/actual.txt
printf 'comparison status=%s\n' "$?"
ls -l -- logs/hello.stderr
cat -- input/sample.txt
```

Expected comparison status 0, no output from `cmp` when files are identical, an empty stderr file and the original three-line input unchanged. For GNU `cmp`, 0 means identical, 1 means different and 2 means trouble. If `cmp` is absent, inspect the two small known text files manually, record the weaker evidence and do not claim a byte-level comparison. A command's silence is not proof of success unless its documented behavior and status support that interpretation.

## 11. Diagnose first-script failures systematically

When execution fails, stop any dependent write. Preserve the original script and relevant synthetic output. Identify which layer failed before choosing a fix.

```text
Unexpected behavior
  ├─ wrong workspace / wrong file? → pwd -P; ls -l; inspect known file
  ├─ cannot locate Bash? → command -v bash; type -a bash
  ├─ direct execution fails? → inspect mode, shebang, interpreter, policy
  ├─ parser rejects text? → bash -n; inspect line and preceding syntax
  ├─ missing input? → inspect launch directory and relative path contract
  ├─ wrong arguments? → check quoting and count
  └─ status/output differs? → capture immediately, compare expected state,
                             fix one cause, retest success and failure
```

| Symptom | Likely causes to investigate | Appropriate response |
|---|---|---|
| `Permission denied` on `./script.sh` | Missing execute bit, inaccessible parent directory, denied interpreter or mount/security policy | Inspect the exact owned file and permissions. Add owner execution only if approved; never use `sudo`, broad mode changes or bypass policy. |
| `command not found` for `hello.sh` | Filename without `/` is subject to command lookup; current directory is usually not on PATH | Use the verified explicit path `./output/hello.sh` in the admitted lab. Do not add `.` to PATH. |
| `No such file or directory` despite existing script | Missing interpreter, CRLF shebang, wrong path or broken link | Inspect known script and interpreter paths. Do not conclude from the message alone that the script is missing. |
| `env: ... No such file or directory` | Bash not available in the inherited PATH, or carriage return in interpreter argument | Check trusted executable resolution and LF line endings; use a compatible editor. |
| `syntax error` | Unclosed quote or malformed shell syntax; wrong interpreter | Read the entire small script; use Bash syntax check; correct the actual syntax. |
| Output differs when started elsewhere | Relative paths refer to current working directory | Check `pwd -P` and the documented launch contract. |
| Space-containing label splits | Missing caller-side quoting or unquoted script expansion | Compare count and values with the argument inspector; quote both at appropriate boundaries. |
| Empty output or unexpected prompt in CI | Different input streams, noninteractive environment, startup configuration | Check the documented stream and startup contract; avoid assuming a TTY. |
| Printed success but status or state wrong | Hidden earlier failure, inadequate verification | Check immediate exit status and actual expected data/state, then correct failure handling. |
| Sourcing changes shell unexpectedly | Script executed inside the current shell | Stop; preserve safe evidence and start a fresh admitted shell if needed. Do not source untrusted files. |

For a safe line-ending inspection of a small, known synthetic file, use `file -- output/hello.sh` if installed, or inspect its format in the editor. `file` is heuristic; do not treat it as a proof of correct shebang bytes. A Linux editor configured for LF is the simplest repair for a newly created fixture. Do not bulk-convert real repositories or execute an unknown file merely to discover its format. If a file is not the expected text, stop. Later lessons teach detailed debugging and portability.

Use `man bash`, `help source`, `help exit`, `man chmod`, `man env` and `man cmp` where available. Use local installed manuals to confirm options and behavior. If the documentation is absent, use the appropriate upstream manual rather than guessing or installing software without approval.

## 12. Engineering application and compatibility

### 12.1 Where this capability is used

| Engineering area | Example at this lesson's level | What to verify |
|---|---|---|
| Software/backend engineering | Run a repeatable local build preparation command | Intended interpreter, cwd, expected artifact and status. |
| Data engineering | Inspect a synthetic input sample before a pipeline | Correct data location, no unintended mutation, error on missing input. |
| DevOps/SRE/platform | Invoke a checked maintenance helper in a test environment | Permissions, trusted dependencies, diagnostic output and failure contract. |
| ML/MLOps | Launch a known local experiment wrapper with a label | Correct argument boundaries, exit status and expected result; no secret arguments. |
| GenAI/AI infrastructure | Invoke a bounded local validation or benchmark wrapper | Defined inputs and outputs; avoid uncontrolled jobs, unnecessary compute and accidental paid calls. |
| Distributed/cloud engineering | Use the same reviewed script in a controlled Linux image | Pin the environment where needed; do not assume an interactive profile or host filesystem. |

These are conceptual handoffs, not exercises requiring advanced knowledge. A shell wrapper is not a workflow scheduler, deployment system, distributed job manager or model-serving platform. Prefer small scripts when the job is command orchestration. If complexity, concurrency, data structures or hostile input grow, reassess the language and architecture rather than endlessly expanding Bash. Lesson 42 develops that decision.

### 12.2 Environment differences and trade-offs

| Environment | Expectations and limitations |
|---|---|
| Native Linux / Ubuntu VM | Normal Linux file permissions and shebang behavior on a suitable filesystem; inspect installed paths and versions. |
| WSL 2 | Use authorized Linux-home storage. Windows-mounted drives may expose host files and have different permission behavior; avoid them for this exercise. |
| Minimal Linux container | Bash or GNU utilities may be absent; execution may be restricted, and no TTY may exist. Use only an approved non-root container with suitable tools. The noninteractive script examples do not require a TTY. |
| Other shells and systems | `sh` may be dash, BusyBox ash, Bash in sh mode or another implementation. The Bash shebang, utility flags and interpreter locations are not universally portable. |
| No compatible lab | Trace commands and expected outputs on paper; mark actual execution and independent mastery pending. |

A fixed interpreter path reduces PATH ambiguity, while `/usr/bin/env bash` accommodates layout variation. Both can select a wrong or unavailable version if the environment is uncontrolled. Record the interpreter version and intended dependencies; do not dump private environment values. Keep scripts small, readable and testable. Using an explicitly approved ordinary account and synthetic files limits risk and cost. None of the examples needs internet, a GPU, a cloud account or a real dataset.

## 13. Independent practice — do not consult a complete solution first

Use a **new** admitted private workspace for these activities; do not reuse or overwrite the guided files. Re-create only the required synthetic inputs. First write down the intended interface and expected outcomes, then implement and test. Local manuals and previous conceptual lessons are allowed; do not copy the guided script wholesale or ask an AI to implement the independent task for you before attempting it yourself.

### Exercise 1 — First independent script

Create a script called `output/lab-label.sh` that prints `experiment=<LABEL>` using its first argument, or `experiment=<demo>` if no argument is provided. Preserve an explicitly empty argument. Do not read or modify any real files or accept paths. Include a Bash shebang and one useful comment.

Acceptance evidence:

- Explicit Bash execution works before adding the owner execute bit, with a readable regular file.
- Direct execution fails under normal Linux permissions before adding the bit, then works after a reviewed owner-only permission change.
- The normal, missing, empty and space-containing argument cases produce the specified output and expected status.
- The literal wildcard is printed as data when correctly passed.
- Script syntax, permission mode, output and error stream are independently checked.

### Exercise 2 — Diagnose working-directory dependence

Create a synthetic file `input/task.txt` containing two known lines. Build a script in `output/` that reads this file only from an explicitly documented launch directory. Predict its behavior from the lab root and from `output/`. Verify both outcomes, preserve the input, and explain how the same script can be found while its relative data path fails. Use only a controlled subshell for the alternate location.

### Exercise 3 — Prove the difference between invocation and sourcing

Create a tiny reviewed fragment that assigns one synthetic variable. In a subshell, compare the variable before and after ordinary Bash invocation and before and after sourcing. No exits, writes or other state changes in the fragment. Explain why sourcing is not an alternative fix for missing permissions. Record the outer shell's state as well.

### Exercise 4 — Verify failure propagation

Construct two harmless scripts with controlled commands: one should illustrate a preceding failure masked by later success; the other should suppress a dependent success message when the prerequisite fails. Use only fixed known commands and reuse the command-chaining model. Record exact statuses, stdout/stderr and whether the dependent command ran. Do not intentionally break your environment or use system files to provoke failure.

Hints if blocked: revisit lesson 15 for quoting; lesson 17 for file creation and redirects; lesson 19 for failure gates; lesson 22 for startup; lesson 43 for saving LF text. Use the diagnosis table rather than guessing commands.

## 14. Knowledge checks and guided reasoning

Attempt these without looking back, then consult the relevant section to check your explanation. No independent implementation solutions are supplied here.

1. Why is `.sh` only a naming convention? What actually determines the interpreter in each invocation form?
2. Why does a readable non-executable script work when passed to Bash explicitly, but fail when invoked directly under ordinary Linux permissions?
3. Draw the interpreter execution flow for `#!/usr/bin/env bash`. What assumptions are required about `env` and `PATH`?
4. What does `execve` change, and why is it inaccurate to say the system call itself always creates a child process?
5. What differs between an unset first argument and an explicitly empty one? How would the argument inspector expose that distinction?
6. Predict the argument count of `bash ./output/inspect-args.sh 'one two' '*' ''` and explain why.
7. Why might `cat input/sample.txt` fail when the script file itself was successfully located?
8. Explain why sourcing a script that calls `exit` can close the caller.
9. What does a successful `bash -n` establish, and what does it not establish?
10. A script prints `finished` and returns zero after an earlier command fails. Explain how that can happen and design a verification approach.
11. How would you diagnose a missing interpreter without changing permissions or escalating authority?
12. What evidence is necessary to conclude the correct bytes were produced and the input preserved?

## 15. Evidence, cleanup and mastery gate

### 15.1 Evidence template

Record your results locally using a sanitized table. The following is a blank template; do not fill it with expected results and label them observed.

| Test ID | Environment/tool version | Command and synthetic inputs | Expected output/status/state | Actual output/status/state | Interpretation and remediation |
|---|---|---|---|---|---|
| A2 | | | | | |
| A3–A4 | | | | | |
| B | | | | | |
| C | | | | | |
| D | | | | | |
| E | | | | | |
| Independent | | | | | |

Keep only the synthetic script text, relevant statuses, expected/actual comparisons and a redacted mode/path summary. Do not publish your home path, username, host details, credentials, environment dump or unrelated history. If you cannot run a command, label it documented-only or pending. The proposed evidence gate is a learning aid, not an invented official score threshold.

### 15.2 Cleanup and rollback

After recording sanitized evidence, inspect `pwd -P` and `ls -la -- input output logs` in the original guided lab. Confirm the root is the exact admitted path, each item is a fixture you created, no unexpected links/files exist, and no editor or job is still using them. The known guided inventory is listed below. If you skipped any activity, omit the corresponding absent names. If anything is unexpected, stop rather than using a wildcard or recursive deletion. Retain evidence only where authorized; do not export real data.

Only after manual confirmation, remove explicitly named synthetic files, checking each interactive prompt. Run this cleanup in the guided lab, not in the separate independent workspace. `rm -i` prompts before each removal; review the exact name and decline if uncertain. The removal is not a recycle-bin operation.

```bash
rm -i -- output/hello.sh output/inspect-args.sh output/show-sample.sh output/state-demo.sh
rm -i -- output/failure-demo.sh output/masked-status.sh output/gated-status.sh
rm -i -- output/expected.txt output/actual.txt
rm -i -- logs/failure.stdout logs/failure.stderr logs/hello.stderr
rm -i -- input/sample.txt
```

Inspect again. If the three directories are genuinely empty, remove them without recursive deletion:

```bash
rmdir -- input output logs
```

Stop on any remaining contents; inspect them rather than forcing removal. The lab root may now be empty. Verify the saved `$lab` value still names the exact newly created workspace, and `$HOME` is the admitted parent, then:

```bash
cd -- "$HOME" && rmdir -- "$lab"
```

If you retained evidence there, `rmdir` should fail harmlessly; do not escalate. Apply the same explicit-item cleanup process to each independent workspace using its own recorded inventory, or revert an authorized disposable VM snapshot if that is your approved recovery plan. Close the dedicated lab shell when finished; its temporary `umask` and variables then end. No global permission or shell-profile changes are required.

### 15.3 Mastery checklist

- [ ] Explain interpreter selection and the difference between Bash source text and a native executable.
- [ ] Write and independently inspect a script with a correct shebang, comment and fixed-format output.
- [ ] Demonstrate explicit and direct execution, including controlled missing-execute-bit failure and owner-only correction.
- [ ] Explain how PATH, startup configuration, cwd and permissions affect execution.
- [ ] Preserve whitespace, wildcard and empty arguments; distinguish argument count from argument meaning.
- [ ] Demonstrate current-shell versus child-shell variable behavior safely.
- [ ] Capture stdout, stderr and immediate exit status; verify actual content and failure propagation.
- [ ] Explain the limits of syntax checking and diagnose an execution failure without escalating privileges.
- [ ] Independently complete the exercises, preserve the input and document cleanup.

All safety-critical checks must be met before claiming mastery. If live execution is unavailable, complete the conceptual work and leave live verification pending. A failed task requires targeted remediation and a fresh independent attempt, not a fabricated pass.

## 16. Curriculum handoff

The next scheduled lesson is [31 — Bash parameters, positional arguments and shift](31-bash-parameters-positional-arguments-and-shift.md). It deepens the introductory `$0`, `$1`, `$#` and default-value recipes. Subsequent lessons add comparisons, branching, loops, functions, arrays and option processing. [Lab 06](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) integrates these skills after SC07; [Project 01](../Projects/01-reproducible-engineering-workspace-bootstrap.md) and [Project 03](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) reuse the execution and output contracts after SC08. Keep the original numbering and progress sequence. Do not substitute this lesson for later Linux administration, production orchestration or programming topics.
