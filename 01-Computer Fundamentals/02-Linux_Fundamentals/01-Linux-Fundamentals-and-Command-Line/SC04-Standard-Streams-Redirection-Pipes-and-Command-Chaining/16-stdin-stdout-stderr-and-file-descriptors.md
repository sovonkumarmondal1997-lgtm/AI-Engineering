# 16 — Standard Input, Standard Output, Standard Error, and File Descriptors

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/`

## 1. Purpose and learning objectives

Imagine a dataset-validation command that emits a valid record `records=3` and also prints a warning. If both messages become part of the same result file, a downstream program may reject the record or, worse, interpret the warning as data. Linux provides standard input and two conventional output channels so programs can exchange data independently of their diagnostic messages.

This lesson establishes the mental model behind those channels. It is the first lesson of SC04 and prepares you for redirection, pipelines and reliable command composition. You do not need to write Python or C programs.

By the end, you should be able to:

- Explain standard input (stdin), standard output (stdout) and standard error (stderr), and identify descriptors 0, 1 and 2.
- Distinguish a descriptor number, an open file description and the underlying resource.
- Draw the I/O mapping of a terminal-connected or redirected process.
- Explain how an external program receives inherited descriptors and why an input stream can be exhausted.
- Distinguish command arguments, input bytes, output bytes, diagnostic messages and exit statuses.
- Predict which destination receives a message and verify both output files independently.
- Recognize missing or closed descriptors, EOF, buffering, and basic terminal-dependent behavior.
- Safely diagnose an I/O problem without overwriting inputs or disclosing sensitive logs.

## 2. Prerequisites and learning method

| Prior learning | Reuse in this lesson |
|---|---|
| [03 — Terminal and TTY](../SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | Terminal emulator, PTY, shell and interactive execution |
| [04 — Command syntax and status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Arguments, output and immediate `$?` capture |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Verify local behavior and utility versions |
| [07 — Navigation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | Working directory and safe navigation |
| [09 — Temporary resources](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private synthetic fixture |
| [11 — File content inspection](../SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md) | `cat`, EOF and bounded text |
| [12 — Metadata and paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Inspect symlinks and file identity |
| [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Protect path and argument boundaries |

Reuse Stage 0 process management, I/O, file persistence and terminal knowledge, and the admission and safe-command policy of `00-Stage-1-Overview/`. Complete the [lab setup lesson](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) first. If you cannot distinguish a process from its terminal or explain why `$?` must be captured immediately, revise the relevant prerequisite before continuing.

Learning loop: draw the descriptor mapping → predict output, diagnostics and status → inspect help → run a small controlled example → compare the resulting bytes → explain the outcome → reproduce independently. All outputs below are **expected** or **illustrative**, not observations from your computer. Record your own results.

## 3. What is a stream?

A stream is a sequence of data exchanged over an I/O interface. A process can read bytes from an input resource and write bytes to an output resource. For this lesson we use small newline-terminated text records; the underlying interface can also transport binary data. A stream is not necessarily a file stored on a disk, an entire string in memory, or a sequence of complete lines.

Consider a command that reads three records, emits a result and reports a warning:

```text
                  +-------------------------+
input bytes ----> |       application       | ----> result bytes
                  |  read, process, report  | ----> diagnostic bytes
                  +-------------------------+
                             |
                             +----> exit status (separate control information)
```

There are four distinct observations: what the program received, what it emitted as normal output, what it emitted as diagnostics, and how it terminated. The shell arguments that configure the program are a fifth, separate input mechanism.

| Channel | Conventional meaning | Example |
|---|---|---|
| Command arguments | Select program behavior or name resources | `cat input/sample.txt` names a file |
| stdin | Input byte stream | Contents supplied from an already-open file |
| stdout | Normal output or data | `records=3` |
| stderr | Diagnostics, errors, progress or warnings | `warning: synthetic test` |
| Exit status | Command-level termination outcome | `0` or a nonzero value |

A program may use none, some or all three standard streams. It may also directly open other files, sockets or devices. There is no kernel rule that forces errors onto stderr or makes stdout contain only successful results; those are interface conventions followed by well-designed tools.

## 4. Standard streams and terminal-connected processes

### 4.1 The conventional descriptors

A typical Unix-like command starts with these three descriptors available:

| Name | Abbreviation | FD | Typical direction from program | Common initial connection |
|---|---|---:|---|---|
| Standard input | stdin | 0 | Read | Terminal input |
| Standard output | stdout | 1 | Write | Terminal display |
| Standard error | stderr | 2 | Write | Terminal display |

These are conventional assignments, not immutable properties of a number. An application can close or replace a descriptor, or use another descriptor. The access mode of its underlying open resource determines whether a read or write is valid. A process launched without a terminal can still have all three descriptors connected to other resources.

### 4.2 Interactive terminal model

```text
                terminal emulator / PTY master
                         ^           |
                         | display   | keyboard input
                         |           v
                      PTY slave (kernel terminal interface)
                        ^ ^          |
                        | |          v
                       fd1 fd2      fd0
                    +--------------------+
                    | foreground process |
                    +--------------------+
```

In a typical interactive shell the streams point to the same terminal device. Both outputs appear on the same screen, but they remain separate descriptor entries. The terminal driver can echo keyboard input; seeing typed text is not necessarily evidence that the application wrote those characters to stdout. The shell prompt is also not part of the child's result stream.

Recall from lesson 03: `tty` reports the terminal associated with its standard input, not whether every descriptor points to a terminal or whether Bash is interactive. Bash's `test -t FD` tests whether the specified open descriptor refers to a terminal. A process with redirected stdin might still have stdout and stderr connected to a terminal.

### 4.3 Noninteractive and redirected model

```text
input/sample.txt -----> fd0   +------------------+
                              |   child process  | fd1 ----> output/stdout.txt
                              |                  | fd2 ----> output/stderr.txt
                              +------------------+
                                      |
                                      v
                                 exit status
```

The program can use the same read/write interface even when the parent changes these connections. An input may be a regular file, terminal, pipe read endpoint, socket or device such as `/dev/null`. Outputs can go to files, terminals, pipe write endpoints or other appropriate resources. Not every resource supports seeking. A read from an empty regular file at EOF or from `/dev/null` yields no bytes; a read from a pipe or terminal may instead wait for input. Use only known finite inputs here.

## 5. Internal mechanism — file descriptors and open resources

### 5.1 Three layers of identity

A file descriptor (FD) is a nonnegative integer used by a process to refer to an open resource. Think of it as a slot number in that process's descriptor table, not a physical disk address or a pathname.

```text
Process A: descriptor table         Kernel open-file state       Resource
  0 ------------------------------> open description A --------> input file
  1 ------------------------------> open description B --------> result file
  2 ------------------------------> open description C --------> diagnostic file
  3 ------------------------------> open description D --------> another resource

Process B: descriptor table
  0 ------------------------------> open description A (if inherited)
  1 ------------------------------> open description E --------> terminal
```

An open file description holds state such as the current offset (for seekable files) and file status flags. The underlying filesystem object or other resource is a separate layer. Descriptor numbers are local to a process: FD 3 in one process need not identify the same resource as FD 3 in another.

When a process opens the same pathname twice independently, the two opens normally produce distinct open file descriptions with independent offsets. By contrast, duplication or inheritance may create different descriptor entries that reference the same open file description, sharing its offset. Two independently opened files can have the same inode without sharing their current read positions. A descriptor can continue referring to an open resource even if a pathname is renamed or removed (see lesson 10); never rely on this for recovery.

### 5.2 System-call awareness

| Conceptual Linux interface | Role |
|---|---|
| `open` / `openat` | Obtain a descriptor for an authorized resource |
| `read` | Request bytes through an appropriate descriptor |
| `write` | Send bytes through an appropriate descriptor |
| `close` | Release that descriptor reference |
| `dup` / `dup2` | Create or replace a descriptor reference to an existing open description |
| `fork` | Create a child process which receives copies of the parent's descriptors |
| `execve` | Replace the running program; normally preserve open descriptors except those marked close-on-exec |

These names describe mechanisms; they are not shell commands to execute here. Actual programs may use other related interfaces and optimized I/O paths. A successful read/write can transfer fewer bytes than requested; software must account for partial transfers, errors and EOF. For a positive-size read from an ordinary file, zero bytes indicates EOF. Closing one descriptor does not necessarily close the underlying resource if other references remain.

### 5.3 Parent shell and child inheritance

For a typical external foreground command, Bash interprets source text, expands arguments, establishes requested I/O mappings and starts the program with those mappings. Builtins can run inside Bash itself, with command-scoped redirections normally restored after execution. An explicit `exec` redirection without a command can change the current shell's descriptors persistently; do not use it for this lesson.

When a child inherits a descriptor from its parent, the referenced open file description can be shared. That is why successive children reading the same inherited regular-file input may not each receive the full file from the beginning. The process that opens a filename for itself usually gets a new read position. Close-on-exec is a per-descriptor flag that prevents that descriptor from surviving a successful program replacement; it is not a blanket rule that all descriptors disappear on execution.

### 5.4 Descriptor versus library stream

The kernel's descriptor is not the same thing as a buffered stream object in a programming language. For example, C's `stdin`, `stdout` and `stderr` are library-level stream objects normally associated with descriptors 0, 1 and 2 when the program starts. Libraries may buffer output before writing it to the kernel. Some runtimes change buffering depending on whether output is a terminal. This helps explain delayed output in logs and why the visible interleaving of two output streams is not a reliable chronology. Do not assume stderr is always unbuffered in every application or that a successful write implies durable disk persistence. Advanced buffering, synchronization and performance diagnosis are deferred.

## 6. Minimum shell syntax for observing the streams

This lesson uses only a small subset of redirection syntax. Lesson 17 owns the detailed grammar, append operations, duplication order, here documents and here strings. Lesson 18 owns pipes and pipeline composition.

| Syntax | Meaning for this command | Precaution |
|---|---|---|
| `cat -- input/sample.txt` | Utility opens named file and writes to fd1 | Known small text only |
| `cat < input/sample.txt` | Shell opens file for input and connects fd0 | Verify path first |
| `cat -` | Utility explicitly reads stdin | Use finite input or it may wait |
| `command > output/result.txt` | Shell connects fd1 to an opened output file | New path only; `>` can truncate an existing file |
| `command 2> output/diagnostic.txt` | Shell connects fd2 to an opened output file | New path only |
| `printf 'diagnostic\n' >&2` | Bash writes this message through current fd2 mapping | Fixed synthetic message only |

Here `command` is a placeholder for an appropriate known invocation, not an instruction to run the literal table entry. Use quoted path variables if substituting a value. The `2` in `2>` must be adjacent to `>`: `2 >` instead makes `2` a separate argument and redirects stdout. Quoting the whole redirection expression would turn it into ordinary text, not redirect a descriptor.

`>` acts before the utility executes. It may create/truncate a file even if the utility then fails. Never direct output to the same file as input, including through a different name or link. A failed redirection can prevent a command from running at all. Always check result files, not just command status.

### Worked example — one input and two outputs

Assume input `alpha\nbeta\ngamma\n` (where `\n` denotes a newline). A simple tool emits a result line `normal\n` and a diagnostic line `diagnostic\n`. The expected byte lengths under ASCII/UTF-8 for these characters are 7 and 11 respectively, including their final newline. With independent output redirections the result file should contain exactly seven bytes and the diagnostic file exactly eleven. The 18 combined bytes do not include the exit status, which the parent obtains separately. The input fixture is 17 bytes (6 + 5 + 6). These counts are properties of this synthetic fixture, not a rule that each line has a fixed length.

## 7. Laboratory admission and standard fixture

Use the previously admitted normal-user Linux/Bash environment. No administrator rights, host mounts, real datasets, credentials, external network, cloud or package installation are needed. A private directory is an operational boundary for trusted examples, not a sandbox against malicious code or same-user races.

Preflight manually:

- Confirm the environment and account are authorized; `id -u` must not be 0.
- Confirm `$HOME` is the admitted Linux home, not a host share or unintended symlink. Use `pwd -P` and previously verified path knowledge; stop if uncertain.
- Start a fresh dedicated Bash session with trusted configuration. Avoid aliases, modified `IFS`, exported Bash options, startup scripts and untrusted PATH directories. If unsure use a clean lab environment rather than editing your real configuration.
- Check `command -v bash`, `command -v cat`, `command -v mktemp`, `command -v readlink`, `command -v stat`, and `help printf` / `help test`. `readlink` and `/proc` are needed only for the optional Linux-specific portion of experiment 7.
- Check that stdout and stderr point to approved destinations (local terminal or lab capture), not an external log service. Never run with secrets in environment or input data.

Each guided experiment starts from a **fresh** fixture. Use the following supervised recipe in a dedicated lab shell only. `exit 1` stops that lab shell on failure. `umask 077` restricts new resource permissions in a typical Linux filesystem. The exact fixture matches the roadmap.

```bash
if [ "$(id -u)" -eq 0 ]; then
  printf 'Stop: root is not an admitted learner account\n' >&2
  exit 1
fi
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
pwd -P || exit 1
mkdir -- input output logs || exit 1
printf 'alpha\nbeta\ngamma\n' > input/sample.txt || exit 1
printf 'one\n' > 'input/with space.txt' || exit 1
printf 'hidden\n' > input/.hidden || exit 1
printf 'dash\n' > input/-note.txt || exit 1
```

Confirm the displayed physical path is the new authorized directory and manually inspect the listing with `ls -la -- input output logs`. The `output` and `logs` directories must be empty and not links. If anything fails, stop, preserve evidence and recover only known resources. Do not rerun a write block in an old fixture. Each example below is independent; the simple branching and substitution in the setup are supervised recipes explained in later lessons.

## 8. Guided practical experiments

For each experiment record expected stdout, stderr, status and file changes *before* running. Displayed outputs are expectations, not actual captured execution. If the command returns an unexpected status, inspect the cause before proceeding; never add `sudo`. The diagnostic lines deliberately use fixed harmless text.

### Experiment 1 — Two outputs, one terminal

```bash
bash -c 'printf "normal\n"; printf "diagnostic\n" >&2'
printf 'status=%s\n' "$?"
```

Expected: a `normal` line from stdout, a `diagnostic` line from stderr and a `status=0` line from the parent shell's stdout. Both original lines may appear on the same terminal. Capture systems may display them in a different order. There are no fixture writes. Draw fd1 and fd2 as separate arrows ending at the same terminal; then explain why screen appearance does not identify the descriptor.

### Experiment 2 — Roadmap split-stream demonstration

```bash
bash -c 'printf "normal\n"; printf "diagnostic\n" >&2' > output/stdout.txt 2> output/stderr.txt
printf 'producer=%s\n' "$?"
cat -- output/stdout.txt
cat -- output/stderr.txt
cat < input/sample.txt
```

Expected: producer status 0; separate files contain `normal` and `diagnostic` respectively, each with a final newline. The final command prints alpha, beta and gamma on separate lines. The two `cat` inspections now emit their contents through *their own* stdout; the fact that the diagnostic text is visible does not mean it originally used stdout. Inspect file lengths with `stat -c '%s' -- output/stdout.txt output/stderr.txt` (GNU stat): 7 and 11. Never repeat this on a valuable file; both destinations are fresh. For cleanup, only these two extra files were created.

### Experiment 3 — Named operand versus inherited input

```bash
cat -- input/sample.txt
cat < input/sample.txt
cat - < 'input/with space.txt'
```

Expected: alpha/beta/gamma twice, then one. In the first invocation the program opens the named file. In the second and third, the shell prepares fd0, and `cat` reads it (explicitly via `-` in the third). Same content can reach the program through different mechanisms. The quoted name preserves its space. No fixture writes.

### Experiment 4 — Descriptor syntax and whitespace

```bash
printf '%s\n' normal 2 > output/spaced.txt
printf '%s\n' normal 2> output/adjacent.txt
cat -- output/spaced.txt
stat -c '%s' -- output/adjacent.txt
```

Expected: the second command displays `normal`; the first wrote two lines `normal` and `2` into spaced.txt; adjacent.txt is empty (0 bytes) because the second command produced no diagnostics. The space in `2 >` changes the grammar, not just visual style. These two files are the only extra files. Compare their byte counts and explain why an empty stderr file is not an error.

### Experiment 5 — EOF is not automatically failure

```bash
cat < /dev/null > output/empty.txt
printf 'cat_status=%s\n' "$?"
stat -c '%s' -- output/empty.txt
```

Expected: status 0 and size 0. `/dev/null` is a conventional empty input source on Linux. The application reached EOF without copying any bytes. This is different from waiting for input on a terminal. A zero-length result may still violate a business requirement; specify whether empty data is valid. The only extra file is empty.txt.

### Experiment 6 — Diagnostics and status are independent

```bash
bash -c 'printf "warning: synthetic\n" >&2; exit 0' > output/warn-data.txt 2> output/warn-diag.txt
printf 'warning_status=%s\n' "$?"
bash -c 'printf "partial result\n"; exit 7' > output/fail-data.txt 2> output/fail-diag.txt
printf 'failure_status=%s\n' "$?"
cat -- output/warn-diag.txt output/fail-data.txt
stat -c '%s' -- output/warn-data.txt output/fail-diag.txt
```

Expected: statuses 0 and 7, warning and partial-result lines when inspected, and sizes 0 and 0 for the two empty files. `exit` is within a child Bash, not the learner's parent shell. This example intentionally generates a failure; 7 is a chosen test status, not a universal error code. A caller must check the status and decide whether to accept or discard partial data. Four new files were created; do not promote partial output to a trusted artifact.

### Experiment 7 — Inspect the actual descriptor mapping

Optional live inspection requires Linux procfs and `readlink`. If unavailable or denied, draw the mapping and mark this part pending; do not mount procfs or inspect unrelated processes. This experiment creates two output files and examines only the dedicated child process's three descriptors.

```bash
bash -c 'readlink -- "/proc/$$/fd/0"; readlink -- "/proc/$$/fd/1"; readlink -- "/proc/$$/fd/2"' < input/sample.txt > output/fd-map.txt 2> output/fd-map-errors.txt
printf 'inspection=%s\n' "$?"
cat -- output/fd-map.txt
cat -- output/fd-map-errors.txt
```

Expected on a typical accessible Linux procfs: absolute path to sample.txt, absolute path to fd-map.txt, and absolute path to fd-map-errors.txt, each in the newly created lab. The child's `$$` is expanded inside the quoted script, so it refers to that Bash invocation, not to the outside parent or `readlink` process. The three lines are not file contents; they are link targets describing open resources. Do not read from or write to arbitrary `/proc/PID/fd/N` entries. If any lookup fails, do not assume the last command's success proves all three were found. Verify all three lines independently. Redact the actual lab path before sharing evidence. Two extra files were created.

### Experiment 8 — Inherited offset versus independent opens

```bash
bash -c 'cat; cat' < input/sample.txt
bash -c 'cat -- input/sample.txt; cat -- input/sample.txt'
```

Expected: the first invocation prints the three lines once; the second prints them twice. Both children of the first Bash receive the same inherited input open description, and the first `cat` consumes it through EOF. The second `cat` starts at that exhausted position. The second Bash instead names the file separately in each command, so each `cat` opens it anew. For this finite regular file, 17 bytes versus 34 bytes are emitted by the two invocations. No fixture writes. This is not a general guarantee about buffering or offsets on terminals and pipes; the controlled case uses an ordinary regular file.

### Experiment 9 — Failed input redirection

```bash
bash -c 'printf "COMMAND RAN\n"' < input/absent.txt
printf 'redirection_status=%s\n' "$?"
```

Expected: a shell diagnostic, nonzero status (normally 1 in Bash for this missing path) and no `COMMAND RAN` line. The input path is deliberately absent. No fixture writes. The command does not start because the shell cannot open the requested resource. Do not create the missing file or escalate privileges merely to suppress the diagnostic. Explain whether the error originates in Bash or in the invoked application.

### Experiment 10 — Integrated result and diagnostics contract

```bash
bash -c 'cat; printf "info: copied synthetic input\n" >&2' < input/sample.txt > output/result.txt 2> output/diagnostics.txt
printf 'job_status=%s\n' "$?"
cat -- output/result.txt
cat -- output/diagnostics.txt
stat -c '%s' -- input/sample.txt output/result.txt
```

Expected: status 0, exact three-line sample in result.txt, one informational line in diagnostics.txt, and equal sizes of 17 bytes. The result contains no diagnostic text. Inspect the actual lines as well as the lengths: equal lengths do not prove equal contents. This minimal example intentionally does not implement robust failure propagation; a failed `cat` could be masked by the subsequent `printf`. Lesson 19 and lesson 38 teach reliable status handling. Use only this known input and do not reuse it as a production job runner. Two extra files were created.

## 9. Optional terminal comparison

In a dedicated interactive Bash with an admitted terminal, use the following harmless inspection. `test -t` returns success if the specified descriptor is open and is a terminal. The values vary by environment. No writes occur.

```bash
tty
printf 'tty_status=%s\n' "$?"
test -t 0; printf 'fd0_tty=%s\n' "$?"
test -t 1; printf 'fd1_tty=%s\n' "$?"
test -t 2; printf 'fd2_tty=%s\n' "$?"
bash -c 'test -t 0; printf "child_fd0_tty=%s\n" "$?"' < input/sample.txt
```

If all three parent connections are terminals, expect 0 for each test. The final child fd0 is a regular file, so expect 1. A noninteractive runner can produce 1 for all three initial checks. Do not infer that the child has no controlling terminal from this alone. If `tty` is unavailable, record that limitation; do not install tools merely for this exercise.

## 10. Troubleshooting, safety and compatibility

| Symptom | Likely explanation | Safe investigation |
|---|---|---|
| Command appears to wait forever | Input connected to terminal/pipe with no EOF | Interrupt own foreground test with Ctrl-C if safe; use known finite file |
| Both messages appear together | Both descriptors point to same destination | Draw mapping; capture independently in fresh files |
| No visible output | stdout redirected, or program buffered/produced no bytes | Inspect approved destination and immediate status |
| Empty stderr | No diagnostics written, or different diagnostic mechanism | Verify status and result independently |
| Nonzero status with output | Partial result, error after output or command-specific outcome | Preserve evidence; reject incomplete artifact |
| Status 0 with warning | Warning not treated as failure | Read interface contract and validate output |
| Missing file diagnostic before command | Shell failed opening input | Verify current directory and authorized path |
| `readlink /proc/...` fails | procfs unavailable or permissions restricted | Use conceptual trace; leave live gate pending |
| Output file unexpectedly empty | `>` opened/truncated target before execution | Stop writes; recover authorized backup, never repeat blindly |
| Output ordering differs | Buffering and capture scheduling | Use independent stream contents, not visual chronology |

Troubleshooting sequence: identify caller and command → verify approved environment/current directory → inspect expected descriptor mappings → separate stdout and stderr → save immediate status → inspect exact output and input preservation → reproduce with smaller synthetic input → explain or escalate. Do not solve a mapping problem by arbitrary permissions changes or by merging diagnostics into data.

Bash and GNU Coreutils are the reference environment. Basic descriptor numbering and ordinary redirections apply widely across Unix-like shells, but shell syntax, utility flags, status details and `/proc` availability vary. GNU `stat -c` is not interchangeable with every BSD `stat` option. Native Linux, Linux VMs, WSL 2 and containers can all provide standard streams, but the attached terminal, procfs, host mounts and capture configuration may differ. Check local `help test`, `help printf`, `cat --help`, `man bash` (REDIRECTION) and `man 2 open` / `man 3 stdin` where available. If a tool or terminal is missing, use documentation and a paper trace; do not claim a live pass.

Security: only new output paths; no arbitrary FD inspection, no secrets in arguments, output or logs; no actual customer data; no unreviewed scripts; no descriptor closure or persistent shell remapping for experiments. Limit every read to synthetic finite data. Do not use an output file as an input in the same redirection, follow unknown symlinks or perform uncontrolled logging. Output separation is not a confidentiality boundary; both destinations must be authorized and protected. A private file's permissions do not prove an external logging service is safe.

## 11. Engineering applications and trade-offs

| Area | Example I/O contract | Why separation matters |
|---|---|---|
| Software/backend engineering | CLI emits structured result on stdout, progress on stderr | Another tool can consume results without human messages |
| Data engineering | Data conversion reads finite input and emits transformed rows | Diagnostics do not corrupt records |
| DevOps/SRE | Health check reports status, diagnostics and result independently | Automation can reject a failed check even if output exists |
| ML/MLOps | Experiment tool produces metrics and emits warnings separately | Metric ingestion remains parseable; failure must still be checked |
| AI/LLM infrastructure | Batch evaluation worker emits results and timing diagnostics | Enables traceable evaluation without mixing sensitive data into logs |
| Cloud and containers | Runtime collects output streams according to logging configuration | Stream labels help, but log collector behavior and retention must be verified |

Trade-offs: stream-oriented interfaces support incremental I/O and composition, but do not guarantee low memory use (a program may buffer everything). Separate diagnostic files improve inspectability, but require retention and access control. Merged output may be useful for human troubleshooting, but can lose machine-readable separation and cannot guarantee original chronological ordering. Terminal-attached programs may choose different formatting or buffering from batch programs. Choose an interface contract and verify it rather than relying on visual inspection alone. Production observability, distributed logging and workload orchestration are later topics.

## 12. Independent practice — attempt before requesting solutions

Use fresh fixtures and no real data. You may consult manuals and prior lessons. Do not copy a guided answer unchanged; predict, adapt and explain. No complete answer key is provided.

| Task | Independent requirement | Evidence/acceptance |
|---|---|---|
| I1 — Diagram | Draw a process with file input, terminal stdout and file stderr | Identify 0/1/2 and direction correctly |
| I2 — Argument or stdin | Read the space-containing file using two different input mechanisms | Same data, explain who opens file |
| I3 — Separate messages | Use new fixed message text and separate output destinations | Exact bytes, status and no source mutation |
| I4 — Syntax fault | Explain and repair a spaced descriptor number using harmless `printf` | Predict extra argument and correct destination |
| I5 — Empty input | Distinguish empty result from failed input opening | Record status, bytes and diagnostic behavior |
| I6 — Status contract | Design a harmless child with nonzero exit and nonempty stdout | Reject partial result despite output |
| I7 — Descriptor map | Predict a different mapping, inspect only own child where supported | Record expected vs actual path classes, redact paths |
| I8 — Shared offset | Trace two consumers of one inherited regular-file input and independent opens | Explain EOF and output count without guessing |
| I9 — Terminal context | Compare terminal-associated and redirected fd0, if available | Separate fd0 result from interactivity and controlling terminal |
| I10 — Job interface | Define a synthetic data-producing CLI contract with normal/diagnostic output and status | Diagram, positive and negative case, output acceptance checks |

Reasoning prompts: Why is descriptor 1 not a disk filename? Can FD 0 in two processes refer to different resources? Why does matching file size not prove matching content? Can a warning coexist with exit status zero? Can a process produce data and still fail? What changes when two independent opens refer to the same inode? Why can a capture system reorder displayed messages? Explain in your own words before moving on.

## 13. Evidence, explicit cleanup and mastery gate

### 13.1 Evidence worksheet

Record only sanitized evidence. Keep actual hostnames, usernames, home paths, process identifiers and real environment data private.

| Field | Learner record |
|---|---|
| Environment, Bash/Coreutils version, tool availability | |
| Experiment ID and fresh fixture confirmation | |
| Predicted fd0/fd1/fd2 mappings | |
| Command and expected stdout/stderr/status | |
| Observed stdout/stderr/status | |
| Expected and observed output bytes/state | |
| Input-content preservation check | |
| Explanation and discrepancy resolution | |
| Cleanup evidence and remaining limitations | |

Distinguish documented behavior, illustrative expectations, observed learner output, and pending live tests. Reading this file does not establish competency.

### 13.2 Explicit cleanup

Before cleanup verify `pwd -P` matches the original lab, inspect all entries (including hidden files), and confirm each intended removal is a regular synthetic file created by your experiment, not a link or unrelated file. If anything is unexpected, stop. After recording sanitized evidence, remove only the exact extra files named in that experiment, using `rm --` followed by their verified quoted pathnames (lesson 10). Independent exercises use their own exact known filenames. Do not use wildcard, force or recursive deletion. The following removes only the common fixture after all extra files have been removed. Execute in the dedicated lab shell only and stop on failure.

```bash
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt || exit 1
rmdir -- input output logs || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$lab" || exit 1
```

Check that the exact lab directory no longer exists with `test ! -e "$lab"; printf 'absent=%s\n' "$?"` and close the dedicated shell. A failed `rmdir` means inspect, not escalate. If you used an authorized disposable VM snapshot instead, follow the approved rollback plan, preserving required sanitized evidence first.

### 13.3 Mastery gate

The following lesson-level checkpoints operationalize the roadmap's evidence requirements; they are not a new numerical curriculum grading policy. Advance when you can independently:

- Draw correct descriptor mappings for terminal-connected, file-input and split-output cases, including inherited descriptors.
- Explain descriptor, open file description, resource, library buffering and EOF without conflating them.
- Complete the core experiments and independently reproduce I2, I3, I4, I5, I6 and I8 with changed inputs; verify outputs and statuses, not merely command execution.
- Demonstrate terminal awareness and own-process descriptor inspection where supported; label unavailable live components pending rather than claiming mastery.
- Explain why a nonzero status with partial output must not automatically be accepted, and why stderr content alone is not a status.
- Preserve all source data and keep each write within the authorized fixture; complete safe cleanup with evidence.

If any core concept or safety check fails, revise the relevant section, use a fresh fixture, and repeat an independent variant. Reuse the stream evidence in [Lab 03 — Stream redirection and exit status experiments](../Labs/03-stream-redirection-and-exit-status-experiments.md), and later in [Project 03 — Reliable command-line job runner](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md). Actual module mastery remains subject to its assessment and upstream gates.

## 14. Key takeaways and next lesson

The three standard descriptors conventionally carry input (0), data output (1) and diagnostic output (2). They are process-local handles that may point to different resources. Inheritance can share underlying state; the parent controls ordinary child I/O connections through redirection. Output, diagnostics and exit status provide independent evidence. Verify them together, use only approved destinations, and never overwrite the input you intend to inspect.

Next: [17 — Redirection, append, here documents, and here strings](17-redirection-append-here-documents-and-here-strings.md). You will extend this descriptor model into a precise redirection grammar, including duplication and order. Pipes and command chaining follow in lessons 18 and 19. Do not proceed until the current concepts and safe practical requirements are understood.
