# 17 — Redirection, Append, Here Documents, and Here Strings

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/`

## 1. Purpose and learning objectives

A dataset-validation utility prints a result and a warning. You need the result in a machine-readable file, the warning in a diagnostic log, and an unchanged source dataset. Redirection lets the shell choose these connections without modifying the utility. It can also destroy data before the utility starts if you choose the wrong output path.

By the end of this lesson, you should be able to:

- Explain how Bash prepares input and output descriptors before a command runs.
- Select `<`, `>`, `>>`, `2>` and `2>>` based on an explicit I/O contract.
- Distinguish descriptor duplication from opening a pathname twice; predict both redirection orders.
- Generate small, deterministic inputs with quoted and unquoted here documents and Bash here strings.
- Identify truncation, ambiguous redirection, path aliasing, permissions and partial side effects.
- Use a private workspace, fresh names and `noclobber` as complementary precautions.
- Verify actual file contents, output destinations and status independently.

The goal is reliable single-command I/O composition. Pipelines belong to lesson 18; detailed failure propagation, traps, and production-grade automation belong to later lessons.

## 2. Prerequisites and study method

| Prior lesson | Reuse |
|---|---|
| [04 — Command syntax and status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Capture `$?` immediately; status is not data |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | `help set`, local manual and version checks |
| [07 — Navigation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | Confirm physical working directory |
| [08 — Paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md) | Relative paths and symlink resolution |
| [09 — Temporary resources](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private temporary directories and umask |
| [10 — Copy, move and links](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | File identity and safe cleanup |
| [11 — File inspection](../SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md) | Small, known text streams |
| [12 — Metadata](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | File type, size, device/inode and canonical path |
| [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Shell expansion and argument boundaries |
| [16 — Standard streams](16-stdin-stdout-stderr-and-file-descriptors.md) | Descriptors 0, 1, 2 and open file descriptions |

Reuse Stage 0 filesystem, process and I/O concepts and the admission, safe-command policy and documentation register of `00-Stage-1-Overview/`. Complete [lab setup](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) before running anything. If you cannot draw three descriptors or tell a hard link from a copy, revise those lessons first.

Study loop: predict the descriptor mapping → predict the resulting bytes and status → check the authorized target → execute one small example → capture status immediately → inspect both streams and file state → explain deviations → repeat independently. All example outputs are **expected**, not observations from your machine. The independent tasks do not include solutions.

## 3. Redirection as a shell operation

A redirection is shell syntax that changes a command's connection to an I/O resource. It is not an ordinary argument passed to the program. Compare `cat input/sample.txt` (the program receives a filename) and `cat < input/sample.txt` (the shell opens the input and `cat` reads descriptor 0 without a filename argument). Both can print the same bytes, but the resource is opened by different components.

```text
command text
      |
      v
Bash parses words and redirection operators
      |
      v
Expands relevant operands and establishes redirections in written order
      |
      +-- setup fails --> diagnostic / nonzero status; earlier effects may remain
      |
      v
Command executes with its assigned descriptors
      |
      v
Output bytes, diagnostic bytes, exit status, resulting file state
```

This diagram is conceptual for ordinary simple commands. Expansion itself can execute substitutions before redirection setup; a failed setup prevents the command body from running, not necessarily every side effect of parsing or expansion. Builtins run in the shell when appropriate; temporary command redirections normally do not permanently change its descriptors. External commands receive configured descriptors in their execution context. Persistent `exec` redirection is outside the practical scope here.

### 3.1 Syntax and default descriptor

| Syntax | Meaning | Expected effect on regular file |
|---|---|---|
| `< PATH` or `0< PATH` | Open input for fd 0 | Reads existing file; fails if cannot open |
| `> PATH` or `1> PATH` | Open stdout for writing | Creates or truncates |
| `>> PATH` or `1>> PATH` | Open stdout for appending | Creates if absent; preserves existing bytes |
| `2> PATH` | Open stderr for writing | Creates or truncates diagnostic file |
| `2>> PATH` | Open stderr for appending | Creates or appends diagnostic bytes |
| `2>&1` | Duplicate current fd 1 onto fd 2 | No pathname is opened by this operator |
| `<<TAG` | Here document | Supplies multiline input |
| `<<< WORD` | Bash here string | Supplies expanded string plus newline |

The optional descriptor number must directly precede the operator: `2> file` changes fd 2, whereas `2 > file` supplies an argument `2` and redirects stdout. Spaces around the pathname are fine; quote a pathname containing spaces or a variable containing a pathname. In Bash an ordinary redirection operand may undergo expansions including filename expansion; multiple results can cause an ambiguous-redirection error. Quoting does not verify authorization or the file's identity.

### 3.2 What happens inside Linux?

Reuse the descriptor model from lesson 16. An input open normally uses read-only access. An output open for `>` normally uses write access, creation if absent and truncation (`O_TRUNC`) for an existing regular file; `>>` requests append behavior (`O_APPEND`) instead. The kernel stores open-file state such as offset and flags, and the descriptor refers to that state. Bash connects the appropriate descriptor to that resource before running the command.

On a normal local filesystem, append mode positions each write at the end as part of the write operation. This does **not** guarantee that an application-level record made of several writes is indivisible, that several processes log in chronological order, or that network filesystems implement append safely under concurrency. Successful writes also do not establish crash durability. For newly created ordinary files, a common requested mode is `0666` filtered by the umask (with possible ACL/filesystem differences); `0666 & ~0077 = 0600`. Existing files are not automatically made private by the umask.

## 4. Input, replacement, append and diagnostic separation

### 4.1 Input redirection

`<` changes where the command reads fd 0. It does not add a filename argument and does not make an arbitrary command read stdin. A utility that ignores stdin will still ignore it. Missing or unreadable input prevents command execution when the shell cannot establish that redirection. A directory is not a useful regular-file data source; an open may succeed but a later read may fail.

### 4.2 Replacement versus append

Suppose a fresh output receives `first` and a newline. There are six ASCII bytes. Appending `second` and a newline adds seven bytes, yielding thirteen. Replacing it with `new` plus newline leaves four bytes, not seventeen. Redirection adds no newline on its own; the producing command controls the emitted bytes.

```text
>  : [old content] --> [] --> [new bytes]
>> : [old content] --------> [old content][new bytes]
```

Use replacement only when the target is new or specifically authorized for regeneration. Use append for intentional accumulation; it is not idempotent by itself. Repeating a log entry duplicates it. A prior record lacking a trailing newline may join the next record on the same line. Inspect contents, not just sizes.

### 4.3 Diagnostics and status

Direct stdout and stderr to different files when a machine consumes stdout. Stderr can contain warnings from successful commands; nonzero status can occur with empty stderr. A shell redirection error may be reported through whichever stderr is established at that point, not necessarily the filename you intended for diagnostics. A successful status does not guarantee that output is complete or meaningful. Never store secrets in examples or debug logs.

## 5. Descriptor duplication and ordering

`2>&1` makes fd 2 refer to the open file description currently referenced by fd 1. It is not a permanent rule that follows future changes to fd 1, and it does not mean opening a file called `1`.

Assume both descriptors originally refer to the terminal, or to separate capture streams in an automated environment. Let `F` denote a newly opened output file, `T1` the original stdout destination and `T2` the original stderr destination.

| Operation | fd 1 | fd 2 |
|---|---|---|
| Initial | T1 | T2 |
| `> F` | F | T2 |
| then `2>&1` | F | F |

Both descriptors now refer to the same open file description. In the reverse order:

| Operation | fd 1 | fd 2 |
|---|---|---|
| Initial | T1 | T2 |
| `2>&1` | T1 | T1 |
| then `> F` | F | T1 |

The diagnostic appears at the original stdout destination, not necessarily the terminal. For combined append use `>> PATH 2>&1`; Bash also provides `&> PATH` and `&>> PATH` for combined replacement and append, respectively. The explicit ordered forms are clearer for learning and broadly portable (verify target shell).

Avoid `> PATH 2> PATH` for merging. It opens the same pathname separately, with independent offsets, and the second open can truncate it again before the program starts. Writes may overwrite one another. Descriptor duplication shares the open-file offset instead; it still cannot force buffered application output into an intended chronological order. Never deliberately test double-opening on a valuable file.

## 6. Here documents: multiline input

A here document is syntax for supplying multiple lines of input to a command. Use it for small synthetic configuration samples, records and repeatable test inputs. The shell reads the body up to a delimiter on a line by itself. That delimiter is not part of the input. It is not a filename or an arbitrary shell command.

- `<<'TAG'`: quoting any part of the delimiter word suppresses expansions of the body; the quotes are not part of the closing delimiter.
- `<<TAG`: an unquoted delimiter allows parameter, command and arithmetic expansion of the body. Body text is not subjected to ordinary field splitting and pathname expansion. Backslash can protect selected expansion characters; ordinary double quotes in the body do not suppress expansion of the body.
- `<<-TAG`: strips leading **tab characters**, not spaces, from the body and closing delimiter. Use plain `<<` for predictable indentation in fixtures.

For ordinary `<<`, put the closing delimiter at the beginning of a line with no trailing blanks. Choose a distinctive delimiter that does not occur as a complete body line. Do not add shell prompt markers. A missing terminator can consume subsequent script text or cause an interactive shell to keep waiting; cancel an unfinished interactive command with Ctrl-C rather than guessing. Quoted delimiters are the safe default for literal templates. Use unquoted ones only when you deliberately intend known expansions in trusted source text. Never construct a shell program from untrusted data. The input may be backed by a pipe or temporary storage depending on the shell and input; do not assume a seekable file.

## 7. Here strings: one expanded input value

Bash `<<< WORD` supplies the expanded word followed by one newline to fd 0 by default. Word splitting and pathname expansion are not applied to this operand, but parameter, command, arithmetic and tilde expansion and quote removal can apply. Quote variable references for readability and consistency with normal arguments. A value containing internal newlines remains multiline; an empty string supplies one newline, not zero bytes. If byte-exact binary input or no final newline is necessary, choose another method. Bash variables cannot contain NUL bytes.

Here strings are a Bash extension relative to the portable POSIX shell baseline (some other shells support them too). Do not assume `/bin/sh` supports `<<<`. A quoted here document or a small input file is a portable alternative for appropriate text. Full shell-portability decisions belong to lesson 42.

## 8. Laboratory admission and standard fixture

Use an already admitted normal-user Bash session in an authorized Linux home, preferably an isolated VM or WSL Linux filesystem. No host shares, no real credentials, no existing datasets, no `sudo`, no installs, no network or background workload. A directory alone is not a security boundary. The assumptions are a private directory without concurrent writers, trusted Bash and GNU utilities, and ordinary local filesystem semantics. The only writes are new synthetic files in that directory and deliberate changes to explicitly named output files. Budget: a few KiB of data per experiment; stop if unexpected activity occurs.

Each experiment is independent. Start a new dedicated Bash session with clean defaults (no inherited `BASH_ENV`, no `errexit`, no `noclobber` unless requested in the example); verify version and `id -u` (must not be 0). Verify `$HOME` is the admitted physical home, not a symlink or host share; check `pwd -P`, `type printf cat bash stat wc mktemp` and the local documentation. Run the following setup only after admission. Stop if any step fails; do not keep entering commands after a failed `cd`. The `&&` chains and `umask` are supervised recipes reused from earlier lessons.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Only after confirming the new physical directory, initialize the standard fixture:

```bash
mkdir -- input output logs &&
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
printf 'one\n' > 'input/with space.txt' &&
printf 'hidden\n' > input/.hidden &&
printf 'dash\n' > input/-note.txt
```

Inspect `ls -la -- input output logs`; the output and logs directories must initially be empty. `input/sample.txt` contains three lines and 17 bytes (6 + 5 + 6). Record the physical path privately and do not share it. For each experiment verify the working directory is still the new workspace and output paths are absent, or are the exact output created earlier in that experiment. Use `ls`, `stat`, and `realpath -e` for existing objects and inspect destination parents. Stop on unexpected files, links, nonregular targets or concurrent activity. If a tool is unavailable, use the official manual and mark that practical test pending; no installation required for this lesson.

## 9. Guided experiments

Run only one block in each fresh fixture. Unless explicitly marked as expected failure, stop on nonzero status and inspect the cause. Commands that intentionally fail capture status before the next command. All expected contents use LF newlines and ASCII. A `cat` inspection may update access times. Use `wc -c < file` for a byte count; it reads the file, does not change its content.

### Experiment 1 — Named operand and redirected stdin

Predict the output of each invocation and which component opens the file.

```bash
cat -- input/sample.txt
cat < input/sample.txt
cat < 'input/with space.txt'
wc -c < input/sample.txt
```

Expected: the first two each print `alpha`, `beta`, `gamma` on separate lines; the third prints `one`; the count is 17. There are no generated output files. Explain why `cat` does not receive a pathname argument in the second invocation.

### Experiment 2 — Append and authorized replacement

Only the new file `output/log.txt` is changed. Predict its size before and after every write. The final replacement is an intentional experiment on this disposable output, not on an input.

```bash
printf 'first\n' > output/log.txt
wc -c < output/log.txt
printf 'second\n' >> output/log.txt
cat -- output/log.txt
wc -c < output/log.txt
printf 'new\n' > output/log.txt
cat -- output/log.txt
wc -c < output/log.txt
```

Expected byte counts: 6, 13, 4. The intermediate content is `first` and `second` on separate lines; the final content is `new` with newline. Confirm `input/sample.txt` is still intact.

### Experiment 3 — Separate result and diagnostics, then append diagnostics

Predict the two files and the status. A known child Bash emits both messages and exits with status zero. Then append a second diagnostic to the same authorized log.

```bash
bash -c 'printf "normal\n"; printf "warning\n" >&2' > output/result.txt 2> logs/diagnostic.txt
rc=$?
printf 'status=%s\n' "$rc"
printf 'second warning\n' 2>> logs/diagnostic.txt >&2
cat -- output/result.txt
cat -- logs/diagnostic.txt
```

Expected: status 0, result `normal`, diagnostic lines `warning` and `second warning`. `2>>` opens fd 2 in append mode; the later `>&2` points stdout to that fd for the second `printf`. The status is independent of the warning.

### Experiment 4 — Merge with descriptor duplication

Before executing, trace the fd mapping after each operator.

```bash
bash -c 'printf "out\n"; printf "err\n" >&2' > output/both.txt 2>&1
cat -- output/both.txt
```

Expected: `out` and `err` in that order in this simple sequential Bash producer, eight bytes total. Neither message is printed at its original stream destination by the producer. `cat` then displays the combined file.

### Experiment 5 — Reverse redirection order

This is a safe extension of the roadmap's paper comparison. Use only a new output file. Predict where `err` appears before running.

```bash
bash -c 'printf "out\n"; printf "err\n" >&2' 2>&1 > output/only-out.txt
cat -- output/only-out.txt
```

Expected: `err` appears at the original stdout destination, then `cat` displays `out`. The file contains only `out` and a newline. In an environment capturing stdout, both displayed lines can appear in the outer capture. Compare the file with experiment 4. Do not infer destination from screen appearance alone.

### Experiment 6 — Literal and expanded here documents

Use synthetic values rather than actual account identifiers. The first delimiter is quoted and the second is not. The first body is the literal example required by the roadmap.

```bash
cat <<'END' > output/literal.txt
$HOME is literal here
END
label='demo sample'
cat <<END > output/expanded.txt
label=$label
count=$((2 + 3))
pattern=*
END
cat -- output/literal.txt output/expanded.txt
```

Expected literal line `$HOME is literal here`, then `label=demo sample`, `count=5`, `pattern=*`. Spaces are preserved and the asterisk in the body is not expanded to filenames. The delimiter never appears in either file. The arithmetic is an intentionally small trusted expression; detailed expansion and variables are revisited later.

### Experiment 7 — Here strings, spaces and newline

```bash
cat <<< 'one line'
label='two words *'
cat <<< "$label"
wc -c <<< 'one line'
wc -c <<< ''
```

Expected: `one line`, `two words *`, then counts 9 and 1. `one line` has eight ASCII characters; the appended LF is one byte. No output files are created. Do not run this Bash-specific syntax in an unknown `sh`.

### Experiment 8 — Noclobber as a guard

The only intentional failure is the second write to a regular file created in this experiment. Run in a subshell so the option does not change the parent. Do not use the override operator `>|` here.

```bash
(
  set -C
  printf 'keep\n' > output/protected.txt
  printf 'unexpected\n' > output/protected.txt
  rc=$?
  printf 'refusal=%s\n' "$rc"
  cat -- output/protected.txt
)
```

Expected: a Bash refusal diagnostic, nonzero `refusal` (1 in typical Bash), then `keep`. The body of the failed `printf` did not run; the file remains five bytes. The enclosing subshell may finish with status 0 because its last `cat` succeeds. Verify the captured refusal rather than the last command. `set -C` protects ordinary existing regular files against `>`; append and explicit override are not covered by that promise, and it is not a general authorization or symlink defense. Never rely on it as the sole safeguard.

### Experiment 9 — A failed later redirection can leave an earlier effect

Use a fresh output path and a deliberately nonexistent input. The two commands show why setup is not a transaction. Neither `printf` body should execute.

```bash
printf 'not run\n' > output/early.txt < input/missing.txt
rc=$?
printf 'first=%s\n' "$rc"
wc -c < output/early.txt
printf 'not run\n' < input/missing.txt > output/late.txt
rc=$?
printf 'second=%s\n' "$rc"
if [ ! -e output/late.txt ] && [ ! -L output/late.txt ]; then
  printf 'late absent\n'
fi
```

Expected: two diagnostics, two nonzero statuses, zero-byte `early.txt`, and `late absent`. The first output open occurs before the missing input fails. The second input open fails before the later output open. Do not rerun this experiment on any existing valuable file. The exact diagnostic wording is environment-dependent.

### Experiment 10 — Integrated roadmap workflow

Start with a fresh fixture. Predict the three files, captured outputs and statuses. No previously created experiment outputs should exist.

```bash
printf 'first\n' > output/log.txt
printf 'second\n' >> output/log.txt
cat <<'END' > output/literal.txt
$HOME is literal here
END
cat <<< 'one line'
bash -c 'printf "out\n"; printf "err\n" >&2' > output/both.txt 2>&1
rc=$?
printf 'producer status=%s\n' "$rc"
cat -- output/log.txt output/literal.txt output/both.txt
```

Expected display: `one line`, `producer status=0`, followed by `first`, `second`, `$HOME is literal here`, `out`, `err`. Inspect each output independently after the combined display. The log is 13 bytes, the literal text is 22 bytes (including LF), and the combined output is 8 bytes. Source content should be unchanged. Explain why combining diagnostics may be fine for a human trace but unsuitable for a structured result file.

## 10. Safety, troubleshooting and compatibility

### 10.1 Prevent accidental truncation

**Do not execute** the following conceptual anti-pattern: `cat INPUT > INPUT`. The shell may truncate the file before `cat` can read it. Even two different path strings may designate the same file (hard links, symbolic links, or different path spellings). Inspect existing file identities using device and inode together, canonical paths, parent directories and link types; a string comparison alone is insufficient. For this lesson always generate a new output in the private fixture. A canonical path check does not prevent races if another process can alter directories. Real production replacement requires an explicit publication strategy, verification, backup/recovery and concurrent-writer controls; that is not taught as a safe shortcut here.

| State-changing action | Precondition | Verification and recovery |
|---|---|---|
| Create output/log | New path, approved private parent, normal user | Inspect content and metadata; remove exact owned artifact after review |
| Append | Exact known regular output owned by the current fixture | Check previous prefix and appended bytes; recreate synthetic fixture if wrong |
| Replace | Explicitly disposable output from same experiment | Verify source unaffected; do not attempt to recover valuable overwritten bytes with ad hoc commands |
| Cleanup | Exact inspected owned files, no unknown links or writers | Remove only listed names, then empty directories; if anything differs, stop |

Permissions depend on directory traversal, write authorization, existing target access, filesystem policy and other factors. Do not escalate privileges to resolve unexpected errors. Before each write, confirm authorized path, normal user, expected type, absence or intended overwrite, capacity and recoverability. No recursive cleanup, wildcards in destructive commands, host configuration, or intentional resource exhaustion. A failed redirection is not proof that no changes occurred.

### 10.2 Diagnostic workflow

| Symptom | First investigation |
|---|---|
| Permission denied / missing directory | Verify physical working directory, parent, target type and authorized access |
| Ambiguous redirect | Inspect expanded operand as data; use one quoted, approved path |
| Unexpected empty file | Stop writes; check `>` vs `>>`, same underlying source/destination, earlier successful open |
| Diagnostics not in expected file | Draw left-to-right descriptor mapping; check `2>&1` order and shell setup errors |
| Extra duplicate records | Inspect append history and rerun behavior; use new test run path |
| Literal variable appears unexpectedly | Inspect whether here-doc delimiter was quoted |
| Variable expanded unexpectedly | Use a quoted delimiter when literal input is intended |
| Shell waiting for closing delimiter | Check exact delimiter, trailing blanks and indentation; cancel unfinished command safely |
| Here string syntax error | Verify actual interpreter; use portable here document or file input |
| Output file present but command failed | Check immediate status, resulting bytes and prior side effects separately |

### 10.3 Implementation boundaries

The lesson targets Bash and common GNU utilities on Linux. Check `bash --version`, `help set`, `man bash` if installed, `cat --help`, and `wc --help` where supported. For an unavailable local manual, use the official Bash Reference Manual at <https://www.gnu.org/software/bash/manual/> as a functional documentation resource. Native Linux, WSL, VMs and containers may differ in mount permissions, filesystem behavior and available tools. Shell redirection works without an interactive TTY; the original stdout destination may be a CI capture or file. POSIX-style `<`, `>`, `>>`, `2>&1` and here documents are preferred for portable shell code, but test the intended shell and utility versions. `<<<`, `&>` and `&>>` should be treated as nonportable features. Avoid relying on exact diagnostic strings or assumptions about pipe/temporary-file implementation.

## 11. Engineering applications and trade-offs

| Engineering context | Appropriate use | Important boundary |
|---|---|---|
| Software and backend CLI | Capture a structured response separately from diagnostics | Output contract and status must both be checked |
| Data engineering | Generate a small reproducible fixture using a quoted here document | Not a substitute for a parser or bulk data pipeline |
| DevOps and SRE | Append synthetic run events and preserve logs | No concurrency, rotation or durability guarantees from `>>` alone |
| ML and MLOps | Store a small experiment result and a separate warning log | Real training data and secrets require governed handling |
| AI infrastructure | Prepare bounded local configuration/test inputs | Avoid leaking credentials; no production changes in this lab |

Replacing an output yields a simpler reproducible artifact but risks losing previous contents. Append preserves earlier bytes but may create duplicates or unbounded growth. Merged logs are convenient for human diagnosis; separated streams preserve machine-readable results. Here documents reduce setup overhead for tiny inputs but become difficult to maintain for complex data. Prefer explicit files for larger fixtures, validated formats for structured data, and a proper application language for complex transformations. None of these basic commands constitutes a complete logging, backup or workload orchestration system.

## 12. Independent practice (no solutions)

Complete only in fresh authorized synthetic fixtures. For each task predict the descriptor diagram, run your own command, capture statuses, inspect actual content, and record any difference. Do not use real data or unreviewed commands. Keep solutions separate until you attempt them.

1. Read the standard sample through fd 0 without giving the utility a filename argument. Confirm its byte count.
2. Create a new output with two intentionally separate records, then append a third; calculate the expected size before executing and check each record.
3. Generate a new result file and a separate diagnostic file using a fixed producer of your own. Make the producer return a nonzero status after writing both; preserve that status.
4. Draw mappings for both orders of stdout redirection and stderr duplication. Verify them with two fresh output files and a small synthetic producer.
5. Write a literal fixture containing a dollar sign, an asterisk, quotation marks and a path with spaces using a here document. Verify exact contents.
6. Generate a different fixture from one trusted variable and one small arithmetic expression. Explain the delimiter choice and verify the expansion.
7. Use a here string with an empty value and then a value containing a space. Predict and check both input byte counts.
8. In a disposable subshell, create a protected output and demonstrate refusal to replace it. Explain why append is not protected by the same rule, without modifying the protected file.
9. On paper, diagnose a command whose input and output paths are different names of the same inode. Specify a safe alternative design using a fresh output and verification. Do not execute the unsafe command.
10. Build a tiny independent fixture-generation workflow: literal config, two-record result, separate diagnostic log, and a recorded command status. Demonstrate a missing-input failure without touching the original sample. Explain how your checks would catch partial success.

## 13. Evidence, cleanup and mastery gate

Use a local sanitized record, not a screenshot of private identifiers. Record the Bash/utility versions, environment type, scope authorization, predicted mapping, command, immediate status, expected/observed output bytes, actual diagnostic destination, resulting file contents, input preservation, and cleanup result. Label each as documented, expected, observed in your lab, or pending. Never copy full environment, home path, account name or sensitive logs into a shared report.

### 13.1 Explicit cleanup

Each experiment uses its own workspace. Inspect the actual listing before cleanup. These are the **only** additional output paths expected:

| Experiment | Exact additional paths to remove after inspection |
|---|---|
| 1 | None |
| 2 | `output/log.txt` |
| 3 | `output/result.txt`, `logs/diagnostic.txt` |
| 4 | `output/both.txt` |
| 5 | `output/only-out.txt` |
| 6 | `output/literal.txt`, `output/expanded.txt` |
| 7 | None |
| 8 | `output/protected.txt` |
| 9 | `output/early.txt`; `output/late.txt` must be absent |
| 10 | `output/log.txt`, `output/literal.txt`, `output/both.txt` |

After checking ownership, physical location, expected contents, no links and no unexpected entries, remove each listed existing synthetic output with `rm --` followed by its exact quoted pathname, as learned in lesson 10. For independent exercises make a separate explicit manifest; never blindly reuse this list for other files. If a step failed and the state differs, stop and inspect; do not force deletion. When no additional files remain and all four inputs are verified, run the following supervised cleanup recipe from the fixture root. Ensure `$lab` still names the exact physical fixture root and that its parent is the admitted home; verify before `cd` and `rmdir`. If any check fails, stop. Retain sanitized evidence outside the fixture before removing it.

```bash
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt &&
rmdir -- input output logs &&
cd -- "$HOME" &&
rmdir -- "$lab"
```

Do not run if the exact original fixture and listed contents have not been confirmed. `rmdir` refuses nonempty directories; never substitute recursive deletion. Confirm the exact lab directory is absent; close only the dedicated shell if appropriate. Alternatively use an approved disposable VM rollback, not a reset of your main computer.

### 13.2 Mastery criteria

| Criterion | Required evidence |
|---|---|
| Conceptual understanding | Explain descriptor versus open file description, and draw both redirection orders without running them first |
| Functional correctness | Verify replacement, append, independent diagnostics and combined output with expected bytes |
| Here-input competency | Produce one literal and one expanded here document and verify an empty here string |
| Failure reasoning | Capture expected refusal and missing-input status, and explain the earlier output side effect |
| Safety | No unauthorized targets, no input truncation, no unsafe wildcard or recursive cleanup, no sensitive data |
| Independence | Complete tasks 3, 4, 5 and 10 without a supplied solution; explain the chosen syntax and verify the result |
| Evidence | Record observed results, versions, limitations, source preservation and successful cleanup |

These are lesson-level practice checkpoints, not a replacement for module assessments. All safety and required practical evidence must be demonstrated; no numerical score overrides unsafe behavior. If an environment cannot run a required exercise, label it pending and use a paper trace for learning until an approved lab is available. If a prediction is wrong, revise the relevant section, rerun in a fresh fixture and explain the discrepancy before advancing. Reading the file does not establish mastery.

## 14. Key takeaways and next lesson

Redirection is performed by the shell; `>` may truncate before the command runs, `>>` appends, and `<` supplies input. Descriptor duplication copies the current mapping, so order matters. Quoted here-doc delimiters preserve literal body text; here strings provide a Bash-specific expanded value plus LF. A reliable engineer checks data and resulting state as well as status, uses authorized fresh outputs and avoids treating a guard option as a security boundary.

Next: [18 — Pipes, tee and command composition](18-pipes-tee-and-command-composition.md). Reuse these descriptor maps in [Lab 03 — Stream redirection and exit status experiments](../Labs/03-stream-redirection-and-exit-status-experiments.md). Detailed status propagation and error handling will be developed in lessons 19 and 38; cleanup automation in lesson 39.
