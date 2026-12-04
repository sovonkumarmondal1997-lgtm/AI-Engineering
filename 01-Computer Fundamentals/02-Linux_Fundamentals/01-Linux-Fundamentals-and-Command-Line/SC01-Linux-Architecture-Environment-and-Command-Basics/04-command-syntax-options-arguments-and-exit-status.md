# 04 — Command Syntax, Options, Arguments, and Exit Status

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC01-Linux-Architecture-Environment-and-Command-Basics/`

## 1. Purpose and learning objectives

A command is an interface through which you request an operation. Knowing a command's name is not enough: you must know how to express the request, what the shell passes to the command, what the command actually does, and how to determine whether it achieved your goal.

After completing this lesson, you should be able to:

- Read a command synopsis and distinguish the command name, options, option arguments and operands.
- Construct commands with short options, long options and required option values.
- Explain how Bash converts command text into arguments and distinguishes shell syntax from utility syntax.
- Preserve argument boundaries when a filename contains whitespace or starts with a hyphen.
- Distinguish normal output, diagnostics, exit status and resulting system state.
- Capture `$?` immediately, interpret command-specific statuses and explain why a nonzero status is not always an operational error.
- Recognize elementary shell parsing, command lookup, option parsing and execution failures.
- Verify actual results rather than trusting a success status alone.

**Scope:** Ordinary foreground commands in Bash and introductory GNU/Linux utilities. This lesson establishes the contract between caller and command; detailed path navigation, shell expansion, streams, command chaining, script control flow and production error handling belong to subsequent lessons.

## 2. Prerequisites and learning method

Review:

- [01 — Linux distributions, kernel, user space and shell](01-linux-distributions-kernel-user-space-and-shell.md): the roles of the kernel, shell and executable programs.
- [02 — Linux lab setup](02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md): normal-user admission, the standard synthetic fixture, authorization and cleanup.
- [03 — Terminal, shell, console and TTY](03-terminal-shell-console-and-tty.md): prompts, input, output and interactive versus non-interactive contexts.
- Stage 0 knowledge of strings, integers, files, operating systems and programs. In particular, distinguish a numeric value from its textual representation and a process from a program.

If you cannot explain the difference between a terminal and Bash or verify an authorized workspace, revisit the relevant prerequisite before running commands. No Python programming, administrator access, GPU or cloud service is required.

For each example: read the requested operation → predict arguments and result → inspect syntax and safety → execute → capture the status → compare the actual result with the goal → explain discrepancies. Repeat with fresh inputs and a controlled failure.

### 2.1 Prepare the environment

Use a dedicated, admitted, normal-user Bash session with GNU Coreutils. Start it as prescribed in lesson 02. Confirm effective UID is not zero and the physical working directory is the newly created private Linux-home fixture, not a host mount or system directory. Use only synthetic data. A directory convention is not an isolation boundary for arbitrary or malicious code.

The standard fixture from lesson 02 is:

```text
<private-lab>/
├── input/
│   ├── .hidden            # hidden + newline
│   ├── -note.txt          # dash + newline
│   ├── sample.txt         # alpha, beta, gamma (one per line)
│   └── with space.txt     # one + newline
├── logs/
└── output/
```

Create a fresh copy using the lesson 02 recipe for each independent experiment. Verify that `input/missing.txt` is absent and that `sample.txt` is a regular, non-symlink file with no execute bits (normally mode `600`). If the fixture differs, stop rather than changing permissions or deleting an unexpected file. The target file is synthetic, not a real dataset.

Use the following read-only preflight in the admitted Bash session:

```bash
id -u
pwd -P
bash --version
command -v ls
command -v head
command -v printf
command -v test
ls --version
```

These commands are individually entered. Review their results; the last version check is GNU-specific. If a required utility is absent or the implementation differs, consult its installed documentation; do not install anything without authorization. Read-only does not mean privacy-free: redact user identifiers and physical paths before sharing evidence.

Intentional failure examples below assume an ordinary Bash session without automatic exit on nonzero status (`errexit` is off). Check the shell options with `set -o` if uncertain. If `errexit` is on or shell customization may intercept commands, use a dedicated clean lab Bash as in lessons 02–03, not a modified production shell. Confirm that no untrusted startup code or `BASH_ENV` setting is inherited; `--noprofile --norc` alone does not suppress non-interactive `BASH_ENV` processing. If uncertain, stop and ask the lab administrator. Do not run the intentional-failure exercises in a deployment script.

All output blocks below are **documented expected or illustrative outputs**, not a record of your own run. File listing metadata, error wording, quoting style and ordering may vary.

## 3. The structure of a command

### 3.1 A command is a request with an interface

A common utility convention is:

```text
command [options] [operands]
```

This is a learning model, not the grammar of every command. Shell assignments, operators, redirections and compound commands extend beyond this model. Every utility defines its own accepted arguments.

Consider `ls -l -- input/sample.txt`:

```text
ls       -l            --              input/sample.txt
│        │             │               │
name     option        end of options  operand (target file)
```

| Element | Meaning | Example |
|---|---|---|
| Command name | Identifies the requested command | `ls` |
| Argument | An individual value supplied to the command | `-l`, `--`, `input/sample.txt` |
| Option (flag) | Selects behavior or output format | `-l` |
| Option argument | A value consumed by an option | `2` in `head -n 2` |
| Operand | The object or data the command acts upon | `input/sample.txt` |
| End-of-options delimiter | Tells a supporting utility to stop parsing options | `--` |

Options and operands are both kinds of arguments. A flag that enables a mode may take no value; other options require a value. Some implementations allow optional option values, but you must read their syntax precisely. An operand need not be a filename: it can be a pattern, number, label or other application-defined value.

### 3.2 Reading syntax descriptions

A typical abbreviated synopsis for GNU `head` is:

```text
head [OPTION]... [FILE]...
```

- Brackets in a synopsis usually indicate optional elements. Do not type them merely because they appear in a manual.
- Ellipses indicate repetition; do not type `...` literally.
- Uppercase words represent placeholders to replace with real values.
- A vertical bar between alternatives in a synopsis commonly indicates a choice, not a literal shell pipe.
- Some utility names and syntax forms genuinely contain special characters; check the specific documentation rather than applying these conventions blindly.

For example, `head -n 2 -- input/sample.txt` is a real invocation. `head [OPTION] [FILE]` is not the intended invocation.

GNU `head` defaults to reading the first ten lines of each input file. If no file is specified, it reads standard input; a command without operands can wait for input rather than fail. To keep exercises bounded, specify the known file. Do not experiment with absent operands on unfamiliar or potentially destructive utilities.

## 4. Options, option values and operand ordering

### 4.1 Short options

Short options commonly use one hyphen followed by a letter. `ls -l` selects a long listing; `ls -a` includes names beginning with a dot. GNU `ls` accepts combined options that do not require arguments, such as `-la`.

```bash
ls -l -- input/sample.txt
ls -l -a -- input
ls -la -- input
```

Expected: first, metadata for the sample file; next, two equivalent kinds of directory listings including hidden names. Exact formatting and metadata vary. No file contents are changed. Listing a directory and reading a file are different operations; navigation and listing formats are studied in lesson 07.

Do not combine letters indiscriminately. If an option takes a value, the next characters or the next argument may become its value. The meaning of `-n` is command-specific: it requests a line count for `head`, but numeric user/group IDs in the long listing of GNU `ls`.

### 4.2 Long options

GNU utilities often accept a descriptive option beginning with two hyphens. A long option may have a short equivalent, or may exist only in that implementation. Long options can improve readability, while short options are convenient and sometimes more portable.

```bash
ls -a -- input
ls --all -- input
```

Both request inclusion of dot-prefixed entries in GNU `ls`. Do not invent long equivalents. For example, there is no general rule that `-l` becomes `--long`.

### 4.3 Options that require a value

`head -n 2` requests two lines. The number is not a file operand; it supplies the value consumed by `-n`.

```bash
head -n 2 -- input/sample.txt
head -n2 -- input/sample.txt
head --lines=2 -- input/sample.txt
head --lines 2 -- input/sample.txt
```

Expected output from each GNU `head` invocation:

```text
alpha
beta
```

| Form | What the utility receives after its name |
|---|---|
| `-n 2` | Two arguments: the option and its value |
| `-n2` | One argument containing the short option and value |
| `--lines=2` | One argument containing the long option and value |
| `--lines 2` | Two arguments: long option and value |

These forms are supported by GNU `head`; they are not a universal contract. Use the documented form. The separate short-option form is easy to read and is a useful starting convention for utilities that support it.

### 4.4 Order matters

Prefer the documented order: options first, option values next to their options, then operands. GNU tools sometimes accept options after operands; other implementations or parsing modes may stop at the first operand. Repeated or conflicting options may be rejected, combined or resolved according to the tool's own rules. Operand order also matters when a utility distinguishes source and destination.

For this module, avoid relying on GNU argument permutation or abbreviated long options. Do not assume an option written after `--` is still an option.

## 5. Argument boundaries and the role of Bash

### 5.1 Two different interpreters

The shell interprets the command language. The utility interprets the arguments it receives. These are distinct layers.

```text
Command text typed in terminal
             │
             ▼
Bash: tokenize and parse shell syntax
             │
             ▼
Expand words and prepare argument boundaries
             │
             ▼
Resolve command and establish requested I/O
             │
       ┌─────┴─────────┐
       ▼               ▼
  Shell builtin    External program
       │               │
       └─────┬─────────┘
             ▼
Command interprets arguments and performs operation
             │
             ▼
Output, diagnostics, state changes and completion status
```

This is a simplified model for foreground commands, not an exact implementation trace for every Bash construct. Bash recognizes quoting, control operators, redirections and expansions. Shell syntax such as an unquoted `;` is not simply passed as a data argument. The utility normally does not receive the original raw command line or quote characters used to group words.

For an external executable, the shell typically arranges for a process to execute the program using an argument vector (an ordered collection of strings, often called `argv`) and an environment. At the Linux system-call level, program execution replaces a process's program image rather than inherently creating a new process. The shell may first create a child for a normal foreground command. A builtin can run directly inside Bash; a separate executable process is not required for every command.

Example conceptual vector for `head -n 2 -- input/sample.txt`:

| Index | String |
|---:|---|
| 0 | `head` |
| 1 | `-n` |
| 2 | `2` |
| 3 | `--` |
| 4 | `input/sample.txt` |

Index 0 is conventionally the invocation name. The number `2` arrives as text; `head` interprets it as an integer. The utility consumes `--` as a delimiter. Bash does not automatically remove that word.

Command search, aliases, functions, expansion ordering and quoting rules are developed in lessons 13–15. Do not extrapolate this simplified vector model to every shell construct.

### 5.2 Whitespace and quoting

Unquoted spaces commonly separate words. Quotes can preserve a space as part of one argument. In the following safe diagnostic, Bash's `printf` builtin uses a fixed format and prints one argument at a time. `%s` represents a string and `\n` a newline. A format is a recipe, not data; keep it fixed.

```bash
printf '<%s>\n' input/with space.txt
printf '<%s>\n' 'input/with space.txt'
printf '<%s>\n' ''
```

Expected:

```text
<input/with>
<space.txt>
<input/with space.txt>
<>
```

The first command receives two data arguments, the second one, and the third one empty argument. The quotes are shell syntax and are removed during interpretation. This demonstration prints only; it does not read or modify those paths.

To inspect the real fixture containing a space:

```bash
head -n 1 -- 'input/with space.txt'
```

Expected: `one` followed by a newline. If you omit quotes, the shell would usually pass two different path operands. The utility could report a missing file or act on different existing objects. That is why correct argument boundaries matter even when a program is syntactically valid.

### 5.3 End-of-options delimiter and leading hyphens

For GNU `ls`, `head` and many other utilities, `--` ends option parsing. A subsequent word beginning with `-` is treated as an operand according to that utility's contract. This is different from quoting: quotes preserve argument boundaries but do not tell a utility that a leading hyphen is data.

Conceptual comparison (do not run the second example against an unknown working directory):

| Invocation | Interpretation by GNU `ls` |
|---|---|
| `ls -l` | Select long format and list the default directory |
| `ls -- -l` | Inspect the file named `-l` in the current directory, if it exists |

The standard fixture instead contains `input/-note.txt`. From the fixture root, use its explicit relative path. In an isolated subshell you can also demonstrate a bare leading-hyphen filename without changing your parent shell's location. Parentheses create a separate shell environment; `&&` gates the next operation on success. Use this as a supervised recipe now.

```bash
head -n 1 -- input/-note.txt
( cd -- input && head -n 1 -- -note.txt )
( cd -- input && head -n 1 ./-note.txt )
```

Each prints `dash` on its own line. The last form uses a path beginning with `./`, so the argument does not begin with a hyphen. This is useful for file operands when the tool supports such paths. Neither `--` nor quoting validates authorization, prevents symlink escapes or makes an arbitrary path safe. `--` is not universally recognized; some commands have different syntax or treat a lone `-` specially (for GNU `head`, it denotes standard input).

## 6. Command execution, output and resulting state

For a foreground command, four different observations matter:

| Observation | Question it answers | Example |
|---|---|---|
| Standard output (stdout) | What normal data did the command emit? | `alpha` |
| Standard error (stderr) | What diagnostic information was emitted? | Missing-file message |
| Exit status | What completion condition did the command report? | `0`, `1`, `2` |
| Resulting state | Is the intended result actually true? | The sample contains the expected lines |

An application can produce no text but report success; it can emit a diagnostic even when it succeeds; it can also emit partial output before reporting failure. Messages alone are not a reliable status interface. The terminal may display stdout and stderr together, but they are separate streams. Standard input, output, error and redirection are taught in lessons 16–18.

### 6.1 A successful invocation

```bash
head -n 1 -- input/sample.txt
printf 'status=%s\n' "$?"
```

Expected:

```text
alpha
status=0
```

`head` performed the requested read and produced the first line. The printed status is a separate observation produced by Bash's `printf`. The command did not prove the complete file was valid or suitable for an ML workload.

### 6.2 A partial result with a failure

Confirm the first file is the expected small fixture and the second is deliberately absent. This is read-only. GNU `head` may print a filename header when more than one file operand is supplied.

```bash
head -n 1 -- input/sample.txt input/missing.txt
printf 'status=%s\n' "$?"
```

Expected: some normal output for the present file, including `alpha`, a diagnostic for the absent file and a nonzero status. The ordering of visible normal and diagnostic output depends on the environment. An automation workflow must not treat the presence of `alpha` as proof that both requested reads succeeded.

## 7. Exit status and `$?`

### 7.1 What an exit status means

An exit status is a small numeric result that a shell can use to evaluate completion. In Bash, the reported command status lies in the range 0–255. For external foreground programs, the operating system provides termination information and Bash translates it into the shell's status convention. Builtins also report statuses without necessarily creating a new process.

The fundamental shell convention is:

- `0`: successful command or true condition.
- Nonzero: unsuccessful command or false condition, with specific meanings determined by the command and context.

This convention is not the same as the common representation of Boolean data (`true` as 1 and `false` as 0 in some languages). A shell status is a completion code, not an ordinary Boolean value. Do not apply a programming-language Boolean conversion mechanically.

| Status | Typical Bash/utility interpretation | Caution |
|---:|---|---|
| 0 | Success or true condition | Does not prove the larger objective |
| 1 | Often failure or false | Check the utility documentation |
| 2 | Often incorrect usage; GNU `ls` uses it for serious trouble | Not universally an invalid-option code |
| 126 | Bash found the command but could not execute it | Investigate authority, permissions, format or other execution issue |
| 127 | Bash could not find a command | A program can also choose this numeric code |
| 128 + N | Bash convention for a command terminated by signal number N | A matching numeric code alone does not prove a signal occurred |

For example, a fatal signal numbered 2 yields `128 + 2 = 130` by this Bash convention. This is a worked calculation, not a signal exercise. Signal handling is deferred. An application may deliberately return the same code, so investigate context rather than assuming its cause.

GNU `ls` distinguishes 0 (normal success), 1 (minor problems such as inability to access some entries while listing) and 2 (serious trouble, for example inability to access a directly named operand). Other utilities can assign entirely different meanings. Numeric magnitudes are not a universal severity scale. Never classify all `1` values as system failures or all `2` values as parsing errors.

### 7.2 Read the status immediately

Bash exposes the most recent foreground pipeline's exit status through the special parameter `$?`. For our simple foreground commands this means the status of the preceding command. Read it immediately; running another command normally replaces it. Detailed pipeline and asynchronous behavior comes later.

```bash
true; printf 'true=%s\n' "$?"
false; printf 'false=%s\n' "$?"
```

Expected:

```text
true=0
false=1
```

The semicolon sequences commands here; the second runs regardless of the first status in the admitted ordinary Bash session with `errexit` off. `true` and `false` are useful controlled commands: they normally produce no output and return zero and one respectively. Bash supplies builtins for both; external implementations may have different option behavior. Neither writes files.

### 7.3 Preserve a status for later use

Sometimes you need to log or examine a status after other commands run. Save it immediately into a shell variable:

```bash
false
rc=$?
printf 'saved=%s\n' "$rc"
printf 'saved-again=%s\n' "$rc"
```

Expected:

```text
saved=1
saved-again=1
```

`rc=$?` is an assignment. There must be no spaces around `=`. Bash expands `$?` before executing the assignment, preserving the previous value in `rc`; the assignment itself normally has status zero in this simple case. `"$rc"` expands the saved string while preserving it as one argument. Variable scope is covered in lesson 20.

Contrast with this common mistake:

```bash
false
printf 'finished\n'
printf 'latest=%s\n' "$?"
```

Expected:

```text
finished
latest=0
```

The final `printf` displays the status of the preceding successful `printf`, not `false`. The failed command was not retroactively corrected. Even an inspection command or shell prompt customization can alter what you observe in some environments; for dependable capture, use the same submitted line or a clean shell with no intervening commands. A `printf` that itself fails need not return zero.

### 7.4 Status as a condition, not necessarily an error

The Bash `test` builtin checks a condition. `-f` tests whether a path refers to a regular file; it is not a guarantee that reading it will succeed or that it contains correct data. In the fixture, the present sample should be regular and the missing path absent.

```bash
test -f input/sample.txt; printf 'present=%s\n' "$?"
test -f input/missing.txt; printf 'absent=%s\n' "$?"
```

Expected `present=0` and `absent=1`. The second condition is false; it need not indicate a malfunction. Test expressions, invalid expressions and safe validation belong to lesson 32.

A conceptual automation gate:

```text
Run prerequisite → capture status
                        │
              ┌─────────┴─────────┐
              ▼                   ▼
            zero               nonzero
              │                   │
   Verify expected result    Interpret command contract
              │              Stop dependent work or handle
     proceed only if valid    an expected negative condition
```

Lesson 19 teaches conditional chaining and lesson 38 develops explicit failure handling. Do not use unconditional sequencing for writes that depend on earlier success.

## 8. Diagnose failures at the correct layer

Different kinds of failure can produce similar-looking diagnostics. The solution depends on the responsible layer.

| Layer | Example problem | Appropriate response |
|---|---|---|
| Shell parsing | An unmatched quote or unexpected operator | Cancel unfinished input or correct syntax |
| Command resolution | Command cannot be located | Inspect spelling, builtin/executable identity and availability |
| Program execution | Located file is not executable | Verify intended program and authorization; do not blindly add permissions |
| Utility option parsing | Unknown option or invalid/missing option value | Read the specific utility help and correct the invocation |
| Runtime operation | Named input does not exist | Inspect the known fixture and path |
| Logical result | Command succeeded but selected wrong data | Check the requested operation and independent acceptance condition |

### 8.1 Invalid option and missing operand

```bash
ls --not-a-real-option-for-this-lesson -- input/sample.txt
printf 'invalid-option=%s\n' "$?"
ls -l -- input/missing.txt
printf 'missing-file=%s\n' "$?"
```

Expected: diagnostic for the invalid option and a diagnostic for the absent file, both nonzero. GNU `ls` normally returns 2 in these two cases. The same number can result from different problems. These read-only failures are deliberate; do not try random flags on other tools.

An incomplete option value is a different problem from an absent file. For GNU `head`, `-n` requires a line-count value. A hypothetical `head -n` lacks the required value; `head -n input/sample.txt` instead supplies the filename text as a count, which is invalid. Do not confuse either case with a command that reads from standard input.

### 8.2 A command that cannot be found (127)

Use only the fixed, verified-absent synthetic path. An explicit relative path avoids searching for an unknown installed program.

```bash
./input/missing.txt
printf 'not-found=%s\n' "$?"
```

Expected: a shell diagnostic, status 127. No program should run. If the path exists, including a dangling symlink, stop before attempting this demonstration. It must be absent in the fresh private fixture.

### 8.3 A located but non-executable file (126)

This controlled attempt is optional until you can verify that the fresh `input/sample.txt` is an ordinary synthetic file, not a symlink, with no execute bits. The expected mode is `600`; use the inspection recipe from lesson 02 (`stat -c 'mode=%a type=%F' -- input/sample.txt`). Do not run the next command if mode, file type, contents or ownership differ, or if another writer may change the file. Never perform this experiment on a downloaded or unknown file.

```bash
./input/sample.txt
printf 'not-executable=%s\n' "$?"
```

Expected: Bash reports that execution is not permitted; status 126. The file remains unchanged. Do not use `chmod`, `sudo`, `bash input/sample.txt` or another interpreter as a workaround. The exercise demonstrates an expected refusal, not a need to execute text data. Detailed executable permissions and shebangs come later.

### 8.4 Shell syntax errors without changing the current shell

The following command uses a fixed literal string as input to a **syntax-only** child Bash invocation. `-n` checks syntax without executing commands; `-c` supplies the command string. This narrowly scoped preview avoids leaving an unmatched quote in your interactive prompt. Do not substitute untrusted input into the command string.

```bash
bash --noprofile --norc -n -c 'printf "unfinished'
printf 'syntax-status=%s\n' "$?"
```

Expected: a diagnostic concerning an unmatched quote or unexpected end of input and a nonzero status (normally 2 in Bash). The inner command is not executed. If you accidentally leave a quote open in an interactive Bash session, a continuation prompt may appear; cancel the incomplete command with Ctrl-C in the dedicated lab terminal. Full debugging is taught in lesson 40.

## 9. Guided integration: verify the objective, not merely the status

**Scenario:** You are checking the first two lines of a tiny synthetic dataset before starting another engineering step. The acceptance condition is exactly `alpha` followed by `beta`, one per line. No output files need to be created.

First predict the tokens, target, output and status of each invocation. Then run one example at a time and compare the content independently against the fixture specification.

### 9.1 A successful command that selects the wrong amount

```bash
head -n 1 -- input/sample.txt
printf 'status=%s\n' "$?"
```

Expected: `alpha`, then `status=0`. Command-level success is true, but the engineering requirement of two lines is not satisfied. Changing permissions or suppressing errors cannot fix this logical mismatch.

### 9.2 Correct the request and verify the output

```bash
head -n 2 -- input/sample.txt
printf 'status=%s\n' "$?"
```

Expected: `alpha`, `beta`, `status=0`. Compare the two actual data lines with the expected content, separately from the printed status line. This verifies this bounded selection, not the entire file, encoding, schema or data quality.

Record a small verification table:

| Invocation | Expected status | Expected data | Actual status | Actual data | Acceptance |
|---|---:|---|---|---|---|
| First one line | 0 | `alpha` | Fill after execution | Fill after execution | Does not meet two-line goal |
| First two lines | 0 | `alpha`, `beta` | Fill after execution | Fill after execution | Decide after comparison |
| Missing input | Nonzero | No selected data for absent file | Fill after execution | Fill after execution | Reject dependent step |

Do not claim completion on the basis of the expected column. For a production-sized dataset, checking two lines would not establish quality; later data-engineering lessons cover validation at the required scale.

## 10. Environment compatibility and engineering trade-offs

| Choice | Benefit | Limitation or risk |
|---|---|---|
| Short documented options | Concise, often widely supported | Letters have different meanings across commands |
| Long descriptive options | Readable in runbooks and automation | GNU extensions may be unavailable elsewhere |
| Explicit `--` and quoted paths | Clarifies options and preserves boundaries | Only supported where documented; no authorization guarantee |
| Explicit count and file operand | Bounded, predictable inspection | Does not validate all data |
| Immediate status capture | Reliable completion evidence for a simple command | Status alone cannot prove functional correctness |
| Independent output/state check | Detects logical errors and partial results | Requires a defined acceptance condition |

The syntax and status conventions taught here target Bash plus GNU utilities, as provided by the admitted Ubuntu/GNU/Linux environment. Debian and Ubuntu commonly provide GNU Coreutils; minimal containers may provide BusyBox; other platforms may use BSD utilities. Verify the actual provider and installed version. `--version` and GNU long options are not universal. Bash builtins are not necessarily identical to external utilities with the same names. An unavailable option is a compatibility issue, not a reason to reinstall the OS. WSL 2 and VMs can run the same Linux utility interfaces, but mount permissions, executable bits, locale and implementation versions may differ. Use the Linux-home fixture rather than a Windows-mounted directory.

A safe default is to select the simplest documented invocation that satisfies the requirement. For portability-sensitive workflows, test the actual target implementation; do not promise compatibility solely because a command works on one machine.

## 11. Real-world engineering applications

- **Software engineering:** Build and test commands accept options, paths and configuration values. Preserve whitespace and evaluate their documented completion codes before publishing artifacts.
- **Data engineering:** A successful sample read does not prove that all input files were read or that records meet the schema. Check both failure codes and data-quality conditions.
- **DevOps and SRE:** Command runners collect diagnostics and exit statuses. A missing executable, invalid flag and failed operation require different remediation. Avoid unnecessary administrative escalation.
- **ML and MLOps:** Training and evaluation launchers accept dataset paths, model identifiers and parameters. A run that exits zero may still use the wrong dataset or fail to produce the expected artifact; validate the run contract.
- **Generative AI and agentic AI:** A model-generated CLI suggestion is not trusted execution authority. Verify the command, arguments, target, permissions and expected effects against documentation before executing. Do not hand arbitrary generated strings to a shell.
- **AI infrastructure and distributed systems:** Different worker images can have different command implementations. Pin or record relevant versions, check compatibility and capture per-task results. Reliable orchestration and multi-process failure handling are later topics.

Correct arguments and small, bounded checks reduce wasted runs, debugging time and compute cost. This lesson uses no remote resources or paid services.

## 12. Common mistakes and troubleshooting

| Symptom or mistake | Likely cause | Safe correction |
|---|---|---|
| Typing `[OPTION]` from a synopsis | Mistaking notation for literal syntax | Substitute a documented option |
| Treating every short flag as universal | Utility-specific semantics | Read the relevant manual or help |
| `head -n input/sample.txt` | Missing numeric option value | Provide documented count and operand |
| File with spaces interpreted as multiple names | Unquoted whitespace | Quote the complete path |
| Leading hyphen treated as option | Utility option parsing | Use `--` or an explicit path where supported |
| Continuation prompt | Unclosed quote or incomplete syntax | Cancel incomplete input in the lab and inspect text |
| Command not found | Misspelling, missing tool or search issue | Verify command availability; defer PATH changes to lesson 13/21 |
| Permission denied | Wrong execution context or permission | Stop; inspect authority and target; no blind `sudo` or `chmod` |
| Status unexpectedly zero after an error | A later command replaced `$?` | Capture immediately, preferably on the same line |
| Output appears despite nonzero status | Partial result or diagnostic | Check all required operands, status and acceptance conditions |
| Status zero but wrong output | Wrong invocation or logical assumption | Compare actual content to the intended requirement |

Troubleshooting sequence:

```text
Stop dependent writes → preserve sanitized evidence
  → Verify lab/account/current directory
  → Verify command name and installed implementation
  → Check synopsis, option values and argument boundaries
  → Inspect authorized target and distinguish stdout/stderr/status
  → Reproduce with the smallest synthetic input
  → Correct one cause → rerun success and failure checks
  → Verify actual goal; document or escalate unresolved problem
```

When inspecting documentation, use `help` for Bash builtins and utility-specific help such as `head --help` only where supported. The next lesson develops a full documentation-discovery workflow. Never guess a flag for a destructive command, execute unknown code, or modify a production configuration to make an exercise pass.

## 13. Independent practice

Perform these tasks after completing guided examples. Use a new standard fixture for each task group. Write predictions before execution, and do not consult complete solutions. Local help and your notes are allowed. If a task is not supported by the available implementation, record the limitation and use an appropriate documented or paper alternative; do not mark a live task passed.

### A. Foundations — command construction

1. Explain the distinction between an option, its value and an operand. Annotate a command that requests three lines from the known sample file.
2. Find two supported forms of the line-count option and explain whether each produces one or two argument words before the operand.
3. Construct a read-only listing that includes hidden names and detailed metadata. Explain each component and the expected scope.
4. Explain why you should not type square brackets or ellipses copied from a synopsis.

### B. Intermediate — argument boundaries and failure analysis

1. Use a fixed-format diagnostic to demonstrate two separate arguments, one argument containing a space and one empty argument; draw the corresponding vector.
2. Inspect the synthetic leading-hyphen filename with two documented safe forms. Explain how quoting differs from end-of-options handling.
3. Predict and capture the statuses for a successful read, a missing input and an invalid option. Distinguish the responsible layer for each.
4. Demonstrate a false condition, save its status and prove that subsequent successful commands do not change the saved value.
5. Describe how you would investigate status 126 versus 127 without escalating privileges or changing file permissions.

### C. Integration — independent command verification

A synthetic engineering report requires the first **three** data lines of the sample file. Independently choose a command, identify its documented interface, predict the exact selected data and capture the status. Then conduct a read-only negative test using the deliberately missing path. Explain whether the workflow may proceed after each result and why.

Extend the scenario on paper: the command returns zero but emits only two lines. Identify at least one plausible explanation and the evidence needed before accepting the report. Do not write a full Bash automation script yet; script design comes later.

## 14. Evidence, cleanup and mastery gate

### 14.1 Evidence template

| Field | Learner record |
|---|---|
| Lesson / task ID | 04 / task |
| Lab type and tool versions | Record versions; redact identifying details |
| Authorization and fixture checks | Normal-user, fresh private fixture, known inputs |
| Command and argument vector | Exact synthetic invocation |
| Predicted output and status | Before execution |
| Observed stdout / diagnostics | Distinguish when possible; note combined display if applicable |
| Observed immediate status | Record actual number |
| Independent result/state verification | Expected data compared with actual data |
| Discrepancy and diagnosis | Correct layer; explanation and corrective action |
| Evidence classification | Expected / illustrative / observed in learner lab / paper-only |
| Cleanup and remaining limitations | Record actual result |

Retain only sanitized notes. Do not dump environment variables or history, disclose real paths or accounts, or upload logs containing secrets. The experiments themselves are read-only apart from the fixture creation already governed by lesson 02. Verify all four synthetic inputs remain unchanged and output/log directories remain empty; follow lesson 02's explicit named-file cleanup and empty-directory removal. If any unexpected object or symlink appears, stop; never switch to recursive deletion. No live task completion is implied by reading these instructions.

### 14.2 Knowledge check (without answers)

1. Why is `command [options] [operands]` a convention rather than universal shell grammar?
2. Who interprets the quote characters and who interprets the option `-n`?
3. Why might an absent file and invalid flag produce the same numeric status?
4. Why does `false` produce status 1 without printing an error message?
5. What does `$?` refer to after a successful logging command following a failed command?
6. How can a command return zero yet fail the engineering objective?
7. How would you safely determine whether an option is supported by a particular installation?
8. Explain the difference between a shell syntax error, a command lookup failure and a utility runtime error.

### 14.3 Progression criteria

These lesson-level checks operationalize the roadmap's mastery requirement; they are not a new numerical grading policy. Pass each applicable live check independently on fresh synthetic inputs.

| Competency | Evidence required |
|---|---|
| Syntax interpretation | Correctly annotate command name, options, values, operands and delimiter |
| Argument preservation | Predict and verify space-containing, empty and leading-hyphen arguments |
| Shell versus utility | Explain parsing, resolution and argument interpretation without conflating layers |
| Status capture | Demonstrate success and false/failure; preserve an immediate status correctly |
| Failure diagnosis | Explain lookup, execution, option and missing-file failures with safe evidence |
| Functional verification | Reject a successful command that does not satisfy the requested result |
| Safety and independence | No unauthorized action or data exposure; repeat tasks with no guided solution |

A missing tool, unadmitted lab or unexecuted task remains pending. Unsafe actions require remediation before further live work. If a knowledge gap remains, revisit the corresponding section and repeat with different permitted inputs; consult the mentor if blocked.

## 15. Key takeaways and next lesson

- Bash processes command language; utilities process their own argument interfaces.
- Options change behavior, option arguments supply values, and operands identify targets or input data.
- Quoting and end-of-options markers solve different problems, and neither substitutes for authorization.
- Output, diagnostics, status and resulting state are independent observations.
- Capture `$?` immediately; interpret it using the relevant command's contract.
- Success at the command level is necessary for many workflows but insufficient to establish the engineering objective.

Continue with [05 — Help, man, info, apropos, whatis and command help](05-help-man-info-apropos-whatis-and-command-help.md) when the prerequisite mastery requirements are met. Later, deepen navigation in [07](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md), resolution in [13](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md), quoting in [15](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md), streams in [16](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), and chaining in [19](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md). Apply this lesson in [Lab 01](../Labs/01-terminal-navigation-and-help-scavenger-hunt.md) after its remaining prerequisites, then revisit statuses in [Lab 03](../Labs/03-stream-redirection-and-exit-status-experiments.md).
