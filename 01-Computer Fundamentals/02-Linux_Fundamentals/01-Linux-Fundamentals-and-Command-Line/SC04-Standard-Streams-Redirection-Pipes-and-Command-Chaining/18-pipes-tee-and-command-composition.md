# 18 — Pipes, tee, and Command Composition

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/`

## 1. Purpose and learning objectives

Imagine a dataset preparation program that emits records. You need to inspect the records, retain the complete intermediate stream, count the records, and keep diagnostic messages separate. Instead of rewriting the program, connect small tools through their standard streams. A pipeline is a way to compose programs, not a guarantee that the data is correct or that every program succeeded.

By the end of this lesson you should be able to:

- Explain a Linux anonymous pipe, its two ends, its finite buffer, and its use for interprocess communication (IPC).
- Draw the descriptor mapping for two or more pipeline stages and explain which bytes each stage receives.
- Construct bounded pipelines using `|`, `cat`, `head`, `wc` and `tee`.
- Select an intermediate observation point; retain a complete stream while deriving a smaller result.
- Separate diagnostics from normal data; intentionally combine streams only when the output contract permits it.
- Explain default pipeline status, inspect individual statuses and recognize the purpose of `pipefail`.
- Detect empty, incomplete or incorrect output even when the aggregate status is zero.
- Verify input preservation, output contents, safe target selection and cleanup independently.

Advanced here means reliable composition of small local CLI workflows. Regex, grep, sed, awk, structured data processing and large-file engineering belong to Linux module 03; detailed Bash failure handling belongs to lesson 38.

## 2. Prerequisites and study method

| Earlier lesson | Required capability |
|---|---|
| [04 — Command syntax and status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Separate arguments, output and immediate status. |
| [05 — Help and documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Verify utility options against the installed implementation. |
| [07 — Navigation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | Confirm the physical working directory. |
| [09 — Temporary resources](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Allocate private temporary workspaces. |
| [10 — Safe file operations](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | Inspect before copying, moving or removing a file. |
| [11 — File inspection](../SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md) | Use bounded text previews. |
| [12 — Metadata and canonical paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Identify links, inode aliases and existing destinations. |
| [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve pathname and argument boundaries. |
| [16 — Standard streams](16-stdin-stdout-stderr-and-file-descriptors.md) | Identify descriptors 0, 1 and 2 and distinguish a descriptor from its resource. |
| [17 — Redirection](17-redirection-append-here-documents-and-here-strings.md) | Predict descriptor duplication, append and truncation. |

Reuse Stage 0 process, OS, memory and I/O concepts rather than restudying them. Revisit lesson 16 if the numbers 0, 1 and 2 do not yet have a clear meaning. Use the admitted environment and safety policy from the Stage 1 overview. If you cannot identify the physical workspace, or do not know whether a target is a link, remediate lessons 07–12 first.

Study each example by drawing its data flow, predicting output bytes and status, consulting local help, executing it once, checking the result, and explaining any discrepancy. Do not simply memorize pipelines. Repeat independent tasks with new synthetic values.

## 3. The pipe mental model

### 3.1 What is a pipe?

An anonymous pipe is a kernel-managed, one-directional byte channel. It has a reading endpoint and a writing endpoint. Linux provides a system call that creates the pipe and returns descriptors for those endpoints. The shell connects these descriptors to commands when it interprets a pipeline. The `|` character is shell syntax, not an option accepted by `cat` or `tee`.

```text
                     Linux kernel
               +---------------------+
producer fd 1 -> write end [buffer] read end -> consumer fd 0
               +---------------------+
producer fd 2 ------------------------------> original stderr
consumer fd 2 ------------------------------> original stderr
consumer fd 1 ------------------------------> original stdout
```

The producer need not know which consumer reads its output. The consumer need not know which producer generated its input. Both need an agreed data contract: encoding, delimiters, record shape, units and expected failure behavior.

A pipe is not a regular file, a durable queue, a shared variable, a network socket or a message broker. There is no ordinary disk pathname for the anonymous channel, no persistent copy after consumption, and no seek to a prior position. The kernel preserves bytes in their stream order, not application-level record boundaries. One write may be received through multiple reads; several writes may be received in one read. Newlines are meaningful to a line-oriented utility, not to the pipe itself.

### 3.2 Buffering, concurrency and backpressure

Bash arranges the connections and starts pipeline elements so their work can overlap. It waits for all elements of a foreground pipeline to finish before returning its status. The OS scheduler decides when each process runs. The pipe has finite capacity, which varies with system configuration; never assume an exact size.

| Pipe state | Typical blocking-mode behavior |
|---|---|
| Empty, with a writer still connected | A read can wait for bytes. |
| Contains data | A read can consume available data. |
| Full, with a reader still connected | A write can wait for space. |
| Empty, all writer descriptors closed | Reader sees end-of-file (EOF). |
| All reader descriptors closed | A subsequent write can raise SIGPIPE, or fail with EPIPE if the signal is ignored. |

A slow reader can slow the writer. This is **backpressure**. It limits bytes queued in the kernel but does not bound the application's own memory, disk output or runtime. Utilities may buffer their input/output separately in user space. A program may not display each line immediately, even though a pipe already exists.

Worked conceptual example: suppose a producer supplies 100 KiB/s and a consumer drains 60 KiB/s, with an initially empty hypothetical 40 KiB buffer. Ignoring scheduling and application buffers, excess production is 40 KiB/s, so the buffer fills in about one second. Thereafter the producer must slow or block if the consumer remains slower. This is an illustration, not a measurement of Linux capacity or throughput. No stress test is required.

A consumer such as `head -n 1` can finish before the producer finishes. If no reader remains, a later producer write may fail with SIGPIPE; a small producer may already have completed successfully. Do not predict a particular signal outcome solely from the existence of `head`. A file tapped by `tee` before a prematurely exiting consumer can be incomplete. A bounded complete-reader stage such as `wc` is preferable when verifying a full capture. Do not generate unbounded output to provoke a broken pipe.

## 4. Constructing a pipeline

### 4.1 Syntax and data flow

| Syntax | Meaning |
|---|---|
| `producer \| consumer` | Connect producer fd 1 to consumer fd 0. |
| `A \| B \| C` | Connect A to B and B to C, with a separate pipe between each pair. |
| `consumer < input/sample.txt` | Connect an existing file to stdin directly; no pipe necessary. |
| `producer \| consumer > output/result.txt` | Send final stdout to the named file. |
| `producer 2> logs/producer.txt \| consumer` | Separate producer diagnostics from its piped data. |
| `producer 2>&1 \| consumer` | Intentionally send producer stdout and stderr through the same pipe. |
| `producer \|& consumer` | Bash shorthand for the preceding merge; its implicit duplication occurs after the producer's explicit redirections. |

The names `producer`, `consumer`, A, B and C above are placeholders, not commands to execute. In a real example, `printf 'alpha\nbeta\n' | wc -l`, Bash starts the producer and consumer; `wc` counts two LF newline characters from stdin and emits a textual number. The output is not a command argument and is not an exit status.

```text
printf (two lines) -> pipe 1 -> tee -> pipe 2 -> wc -l -> 2\n
                                |
                                +--> saved intermediate file
```

Each additional stage must have a purpose: generation, selection, transformation, observation or reduction. Some tools accept filenames; others read stdin only under certain conditions. A named file operand can override the need to read stdin, depending on the utility. `head -n 2 -- input/sample.txt` and `head -n 2 < input/sample.txt` both avoid an unnecessary `cat` process. `cat` remains useful when concatenating several files or when explicitly demonstrating stream behavior.

### 4.2 Stages and process environments

In a normal multi-command Bash pipeline, each stage runs in its own subshell process environment. Changes to shell variables or working directory inside a stage normally do not modify the parent. Bash's `lastpipe` option can allow the final stage to run in the current shell when job control is disabled; other shells can differ. Do not design portable code around an assumed final-stage environment. Detailed shell variable and scripting behavior is covered later (lessons 20, 34 and 42).

### 4.3 Data contracts and counts

The sample used in this module is `alpha\nbeta\ngamma\n`, with three LF characters and 17 bytes: 6 + 5 + 6. `wc -l` counts newline characters, not necessarily logical records. A final text fragment with no LF is not counted by `wc -l`. `wc -c` counts bytes, not Unicode characters. `head -n 2` emits the first two lines, totaling 11 bytes for this sample. An empty stream is valid input to `wc`, which can return 0 successfully while reporting a count of zero. That may violate the business requirement for a nonempty dataset.

## 5. `tee` — observe and save a stream

Pronounced like the letter T, `tee` branches a stream: it reads stdin and copies bytes to stdout and to each specified file. It does not transform records or copy stderr automatically. It does not guarantee atomic multi-file writes or durable storage.

```text
                      +--> file A
stdin ---> tee ------>+--> file B (optional)
                      +--> stdout (display or next stage)
```

| GNU syntax/option | Purpose and caution |
|---|---|
| `tee -- FILE` | Write the stream to FILE and stdout; creates or truncates the file. |
| `tee -- FILE1 FILE2` | Copy the same stream to both files and stdout. A failure can leave partial results. |
| `tee -a -- FILE` | Append bytes to the file while still forwarding the stream; does not add separators. |
| `tee --help` | Inspect installed syntax and output-error options. |
| `tee -p` / `--output-error=MODE` | GNU options affecting behavior when a destination cannot be written; verify the installed manual before use. Not required in this lesson. |

`--` terminates option parsing for GNU `tee`. Quote filenames, including paths with spaces. A file named `-` can have implementation-specific treatment; avoid ambiguous names. Never use `tee` to update system configuration or to bypass a permission error. No `sudo tee` in this lab.

`tee` opens its own named files. Bash's `set -C` (`noclobber`) controls shell redirections, not `tee`'s internal file opens. Always inspect the destination before launching the pipeline. If an output aliases the input through a hard link, symbolic link or the same name, a truncating write can destroy the source. Do not execute `cat input/sample.txt | tee input/sample.txt`, even in a guided exercise. Do not assume that different strings are different filesystem objects. Keep fresh outputs in the dedicated `output/` directory.

### Choosing the observation point

Compare these two *schematic* workflows:

```text
full producer -> tee(full copy) -> reducer -> small result
full producer -> reducer -> tee(reduced copy) -> display
```

If the reducer is a complete reader such as `wc -l`, the first design can retain all input bytes and calculate a count. The second retains the count, not the original stream. Decide what needs to be preserved, why, and whether storage is authorized. For large workloads, logging or copying every intermediate byte can increase I/O, disk and privacy costs. Use bounded synthetic data in this module.

## 6. Diagnostics, redirection and pipeline status

### 6.1 Descriptor maps

Ordinary `|` connects only stdout to stdin. With a producer that emits `data\n` on stdout and `warning\n` on stderr, a consumer should usually receive only `data\n`. Save diagnostics separately if needed. Merging diagnostics into a machine-readable stream can corrupt records or inflate counts.

Bash establishes pipe connections before command-specific redirections. Explicit redirections can replace a pipe endpoint. With `producer > output/result.txt | wc -l`, the producer's fd 1 goes to the file, not the pipe; the count is zero if no other writer contributes bytes. With `producer | consumer < input/sample.txt`, the consumer's fd 0 is explicitly replaced; the producer might encounter a broken pipe. Do not use the latter pattern merely to force a failure.

The `|&` shorthand connects stderr to the producer's current stdout after its explicit redirections. Thus a prior `2> logs/warning.txt` can create or truncate that file even if `|&` subsequently replaces the diagnostic mapping. Avoid conflicting redirections. `2>&1 |` is the more explicit form and broadly portable; use `|&` only with known shell support. It merges bytes but does not promise application-level ordering when programs buffer output or write concurrently.

### 6.2 Status is a separate channel

For a foreground pipeline in Bash with `pipefail` disabled, `$?` normally reports the status of the final stage. For example `false | true` returns 0 despite the failed first stage. `cat` of a missing file followed by `wc -l` may produce a zero count and status 0. A successful `tee` can store incomplete input. Conversely, a failed `tee` can still forward bytes to the next stage. Neither visible output nor a status alone proves correctness.

| Stages (left to right) | Default status | With Bash `pipefail` |
|---|---:|---:|
| 0, 0, 0 | 0 | 0 |
| 1, 0, 0 | 0 | 1 |
| 0, 7, 0 | 0 | 7 |
| 7, 2, 0 | 0 | 2 |
| 0, 1, 3 | 3 | 3 |

`pipefail` selects the rightmost nonzero stage status (or zero when all succeed); it is not a bitwise OR or the maximum numeric status. It does not stop every other stage immediately or roll back writes. This lesson introduces it only in isolated child shells. Lesson 38 addresses exceptions, explicit error handling and the distinction between an intentional early reader exit and a genuine workload failure.

Bash also exposes `PIPESTATUS`, a special indexed array holding the most recent foreground pipeline's individual statuses. Capture both the aggregate status and stage vector before another simple command changes them. For learning, print them in one command immediately after the pipeline: `printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"`. The expansions occur before `printf` runs. The quoted `[*]` form joins the status values with the first character of IFS (space by default); it is appropriate for this diagnostic display, not arbitrary argument forwarding. Arrays are studied in lesson 36. Do not assume this variable exists in other shells.

## 7. Laboratory admission and standard fixture

Use the existing admitted normal-user Linux Bash environment, with a private physical Linux home and no shared host mount. A directory is a safety convention, not a sandbox for untrusted code. Work with trusted tools, no concurrent writers, no real datasets, no credentials, no network, no system configuration and no privilege escalation. No installs are required. Budget: a few KiB of data and a few seconds per example. Stop unexpected activity; if a utility is absent use documentation and mark its live test pending.

Open a clean, dedicated Bash session with no inherited startup hooks or custom aliases/functions, default IFS, `errexit` off, `pipefail` off, and ordinary trusted PATH. Check `id -u` is nonzero, `$HOME` is the admitted physical home, `pwd -P`, `bash --version`, `type printf cat head wc tee true false`, and `tee --help`. `set -o` can show current options. Do not modify your normal startup files. The recipes below assume GNU utilities and Bash. If preconditions fail, stop and revisit lesson 02. Start each experiment independently in a new workspace.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Proceed only if the command succeeded and the displayed path is the new authorized physical directory. Then create the standard synthetic fixture:

```bash
mkdir -- input output logs &&
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
printf 'one\n' > 'input/with space.txt' &&
printf 'hidden\n' > input/.hidden &&
printf 'dash\n' > input/-note.txt
```

Inspect `ls -la -- input output logs` and verify `output` and `logs` are empty. The four input files are regular, not links; the parent directories are private. Record the path privately. Before each write, confirm `pwd -P`, check parent directory and target existence and stop if any unexpected entry, symlink or file collision appears. In experiment 5 the exact previously created output is intentionally reused only as specified. All other outputs start absent. Avoid overwriting input even if a path looks different. Use `stat` and `realpath -e` for existing objects where needed. Do not remove anything outside this fixture.

## 8. Guided practical experiments

Each numbered block uses a fresh fixture. The outputs below are expected, not evidence of your own execution. Stop on any unexpected nonzero status; deliberate failures are captured immediately. Run the entire block only in the admitted clean shell. Inspect intermediate files before cleanup. All example data is ASCII with LF endings unless explicitly stated. If your `wc` implementation pads counts, compare the numeric value.

### Experiment 1 — Compose a producer and consumer

Predict which command writes the bytes and which counts them.

```bash
printf 'a\nb\nc\n' | wc -l
cat -- input/sample.txt | wc -c
wc -c < input/sample.txt
head -n 2 -- input/sample.txt | wc -c
```

Expected numbers: 3, 17, 17, 11. No files are created. The second and third commands compute the same result; the third needs no `cat`. Explain why the first does not count the number of pipeline stages.

### Experiment 2 — Preserve the complete stream (roadmap example)

Draw both pipe endpoints and the `tee` file before running.

```bash
printf 'a\nb\nc\n' | tee -- output/stream.txt | cat
cat -- output/stream.txt
wc -c < output/stream.txt
```

Expected: `a`, `b`, `c` on separate lines twice, then 6. File content is exactly `a\nb\nc\n`. The last `cat` in the pipeline simply displays the forwarded stream; it is used for demonstration. `tee` writes both destinations, not just whichever output is visible.

### Experiment 3 — Tap before versus after reduction

The first pipeline retains full bytes; the second retains the count. Both use a complete consumer rather than an early-exit filter.

```bash
cat -- input/sample.txt | tee -- output/full.txt | wc -l
wc -l < input/sample.txt | tee -- output/count.txt
wc -c < output/full.txt
cat -- output/count.txt
```

Expected: counts 3 and 3, byte count 17, then count 3. The specified GNU `wc` invocation is expected to print `3\n`, so `count.txt` should be two bytes. `full.txt` is an exact content copy, not a metadata-preserving backup. Explain why changing the tap point changes storage size and meaning.

### Experiment 4 — Copy to more than one destination

```bash
printf 'record\n' | tee -- output/first.txt 'output/second copy.txt' | wc -c
cat -- output/first.txt 'output/second copy.txt'
```

Expected: 7, then `record` twice. Both files contain seven bytes. Spaces in the second filename must remain within one operand. Inspect both separately; identical visible data does not prove every destination succeeded.

### Experiment 5 — Explicit append versus replacement

Only this exact disposable output is intentionally changed after creation.

```bash
printf 'first\n' | tee -- output/events.txt
printf 'second\n' | tee -a -- output/events.txt
cat -- output/events.txt
wc -c < output/events.txt
printf 'new\n' | tee -- output/events.txt
cat -- output/events.txt
wc -c < output/events.txt
```

Expected: initial forwarded `first`, `second`; saved file then contains both (13 bytes = 6 + 7). Final forwarded and saved data are `new` (4 bytes). Repeated append is not idempotent; it adds bytes again. The final replacement is authorized solely for this synthetic file, not any existing input.

### Experiment 6 — Separate diagnostics and deliberately merge

The child command is fixed, reviewed source, not constructed from user data. It emits normal and diagnostic lines in sequence.

```bash
bash -c 'printf "data\n"; printf "warning\n" >&2' 2> logs/producer.txt | tee -- output/data.txt | wc -l
cat -- output/data.txt logs/producer.txt
bash -c 'printf "data\n"; printf "warning\n" >&2' 2>&1 | wc -l
bash -c 'printf "data\n"; printf "warning\n" >&2' |& wc -l
```

Expected: 1, `data`, `warning`, 2, 2. The saved data file is five bytes and the diagnostic file eight bytes. In the last two pipelines both streams reach the counter. Keep warnings out of machine-readable records unless the consumer explicitly expects them.

### Experiment 7 — Explicit redirection overrides the pipeline connection

Predict where the bytes end up. This is not a recommended production composition; it reveals mapping precedence.

```bash
printf 'alpha\n' > output/diverted.txt | wc -l
cat -- output/diverted.txt
wc -c < output/diverted.txt
```

Expected: 0, `alpha`, 6. The shell connects stdout to the pipe first, then replaces that connection with the file redirection. The consumer reads no bytes and finishes normally. Diagnose this apparent empty result using a descriptor diagram rather than adding random commands.

### Experiment 8 — Hidden upstream failure and status vector

Use isolated child shells so option changes cannot affect the parent. These examples intentionally fail at a stage but the diagnostic `printf` itself succeeds. Do not interpret the outer shell's status as the failed stage's status.

```bash
bash -c 'set +o pipefail; false | true; printf "last=%s\n" "$?"'
bash -c 'set +o pipefail; false | true; printf "pipeline=%s stages=%s\n" "$?" "${PIPESTATUS[*]}"'
bash -c 'set -o pipefail; false | true; printf "pipeline=%s stages=%s\n" "$?" "${PIPESTATUS[*]}"'
bash -c 'set -o pipefail; bash -c "exit 7" | bash -c "exit 2" | true; printf "pipeline=%s stages=%s\n" "$?" "${PIPESTATUS[*]}"'
```

Expected exact diagnostic lines:

```text
last=0
pipeline=0 stages=1 0
pipeline=1 stages=1 0
pipeline=2 stages=7 2 0
```

No files created. Note that 7 is not the aggregate status in the final example. Explain why `echo $?` after another diagnostic would be misleading.

### Experiment 9 — A destination fails while downstream succeeds

Confirm the directory `output/missing-dir` does not exist. Do not create it. GNU `tee` reports a failed named output; this particular implementation continues writing stdout. Capture status before examining the files. Other implementations can differ.

```bash
bash -c 'set +o pipefail; printf "row\n" | tee -- output/missing-dir/record.txt 2> logs/tee-error.txt | wc -l; printf "pipeline=%s stages=%s\n" "$?" "${PIPESTATUS[*]}"'
cat -- logs/tee-error.txt
```

Expected on GNU Coreutils: count 1, status line `pipeline=0 stages=0 1 0`, then a diagnostic naming the missing path (wording depends on locale). The log exists; the intended data file and missing parent do not. The presence of a count and the zero aggregate status are not sufficient evidence of successful capture. Do not retry with elevated privileges. Repair the *lab design* by selecting a new authorized output path in another fixture.

### Experiment 10 — Integrated verification of a dataset summary

Design the output contract first: original sample remains intact, full copy contains 17 bytes, result count represents three newline characters, diagnostics remain separate. The fixed producer emits a warning and uses `cat` to deliver the known input. The count is captured by final redirection. Check both aggregate and individual statuses.

```bash
bash -c 'set -o pipefail; bash -c '\''printf "synthetic notice\n" >&2; cat -- input/sample.txt'\'' 2> logs/notice.txt | tee -- output/capture.txt | wc -l > output/summary.txt; printf "pipeline=%s stages=%s\n" "$?" "${PIPESTATUS[*]}"'
cat -- output/capture.txt output/summary.txt logs/notice.txt
wc -c < output/capture.txt
wc -c < input/sample.txt
```

Expected: `pipeline=0 stages=0 0 0`, then `alpha`, `beta`, `gamma`, `3`, `synthetic notice`, then 17 and 17. `output/capture.txt` contains the original content exactly; `output/summary.txt` contains `3\n` on the specified GNU implementation; `logs/notice.txt` contains `synthetic notice\n` (17 bytes). The nested single-quote escape sequence constructs literal quotes for a fixed child script, following lesson 15. It is not an instruction to insert untrusted data into `bash -c`. The outer diagnostic command returns its own status, so inspect the printed vector, not just the outer exit code. Compare the captured and original contents and verify the actual directory listing. This is a teaching demonstration, not a production runner.

## 9. Troubleshooting and safe composition

When a pipeline produces unexpected output, stop new writes. Diagnose it by stage and preserve authorized evidence.

```text
Unexpected result
  -> correct physical workspace, permissions, tool version and command resolution?
  -> correct arguments, quoting, source and fresh destinations?
  -> draw fd 0/1/2 for every stage (including explicit redirections)
  -> reproduce producer alone with a bounded input and separate diagnostics
  -> inspect actual intermediate bytes (fresh tee output if appropriate)
  -> check aggregate and per-stage status immediately
  -> check downstream contract, expected bytes/count, source preservation
  -> correct one cause -> rerun on a fresh fixture -> record evidence
```

| Symptom | Plausible explanation | Safe response |
|---|---|---|
| No output and status 0 | Empty input, filter selected nothing, upstream failed, stdout diverted | Inspect producer independently and map descriptors; check expected record count. |
| Extra records or malformed data | Stderr merged into stdout; unexpected header or newline | Separate streams, inspect intermediate sample. |
| `tee` prints data but file is absent | Destination open/write failure masked by downstream status | Read diagnostic log, check each status and exact target; do not escalate. |
| Saved capture is shorter than input | Upstream failure, early reader exit, I/O failure | Do not declare capture complete; verify bytes and record count. |
| Command appears stalled | Input not finished, writer descriptor still open, consumer slow, application buffering | Stop with Ctrl-C if needed for the owned foreground lab; inspect bounded inputs. No blind signals. |
| Source unexpectedly changed | Same target or inode alias, unsafe `tee` overwrite | Stop, preserve evidence, restore only from approved backup/snapshot. |
| A variable set in a stage disappears | Pipeline subshell environment | Revisit process boundaries; use a deliberate design in later scripting lessons. |
| Different status on another machine | Shell options, implementation or signal differences | Verify installed help and environment; do not hardcode unverified status values. |

Do not assume stdout and stderr arrive in deterministic combined order for arbitrary processes. Avoid piping binary data or unknown terminal escape sequences to display tools. Do not use broad wildcards or untrusted text as executable code. For an intentionally terminating reader, interpret the producer's status in context; do not blindly suppress all pipeline errors. Use fixed commands and finite data. If the environment is not compatible, do not install tools or modify system settings merely to complete this lesson.

### Compatibility and documentation

`|`, `2>&1`, and basic `tee -a` are widely supported by POSIX-style shells and utilities; GNU long options and `--` should be checked for the actual tool. `|&` and `PIPESTATUS` are Bash features in this context, not guaranteed in `/bin/sh`; `pipefail` support varies by shell and version. Verify `help set`, `help printf`, `tee --help`, `man 7 pipe`, and the installed Bash manual if present. In restricted containers or WSL, pipelines work subject to the available shell and filesystem; path semantics, buffering, and installed tools can vary. No exact cross-platform capacity, performance or status claim is made. Do not confuse `tee` with file backup, durable journaling or transactional commit.

## 10. Real-world engineering applications and trade-offs

| Domain | Foundational application | Engineering boundary |
|---|---|---|
| Software engineering | Connect a build step to a diagnostic capture | Preserve actual build status; a green final stage is insufficient. |
| Data engineering | Capture a stream before calculating record counts | A count is not schema validation; larger pipelines require careful data quality controls. |
| DevOps/SRE | Observe a bounded diagnostic stream and retain approved evidence | Avoid sensitive logs and uncontrolled append; use approved retention policies. |
| ML/MLOps | Capture synthetic preprocessing output and check record counts | Do not feed warnings into datasets or call an incomplete capture a training artifact. |
| Backend/AI infrastructure | Compose small CLI checks across process boundaries | A shell pipe is not a durable queue; larger workflows need orchestration and failure recovery. |

Pipelines can reduce intermediate disk I/O and avoid unnecessary full-file materialization, but a slow stage can constrain throughput and multiple processes add overhead. `tee` improves observability at the cost of extra writes and potential leakage. A temporary intermediate file can make debugging and replay easier at the cost of storage and cleanup. Prefer the simplest composition that satisfies a clear output contract. Never infer production performance from these small examples.

## 11. Independent practice

Attempt without AI-generated solutions or copying a guided block verbatim. Local official documentation is allowed. Use new authorized synthetic fixtures and record predictions before running. Hints are conceptual only; no answer key is supplied.

1. Connect a fixed four-line producer to a line counter. Predict both the line count and bytes delivered to the counter.
2. Compare two ways of counting bytes from a known file, one with a pipeline and one without. Explain which needs fewer processes.
3. Design a workflow retaining the full three-line stream but displaying only a count. Verify file contents and count separately.
4. Move the observation point after reduction. Compare retained bytes with task 3 and explain when each design is appropriate.
5. In a fresh fixture, capture two batches into one log without replacing the first. Verify the exact final bytes and state whether re-running duplicates data.
6. A tool emits one data record and two diagnostics. Draw a descriptor diagram to retain them separately, implement using fixed synthetic messages, and independently verify counts and contents.
7. Predict both aggregate and stage statuses for the vector 4, 0, 9, 0 with and without `pipefail`. Test using bounded fixed child commands; explain why a nonzero status is not the same as stderr output.
8. Create a deliberate missing-file producer failure with an approved nonexistent fixture name. Preserve diagnostics, observe the downstream count and explain why the result is invalid even if the last stage succeeds.
9. On paper, trace a pipeline where an early reader closes while a producer still writes. Explain backpressure, EOF and SIGPIPE without creating a large or infinite stream. Identify which evidence is required to declare the capture complete.
10. Design a local synthetic job-summary workflow with separate diagnostics, full capture, final count, per-stage status and independent content checks. Include one missing-destination negative test, then repair it using a fresh fixture. Explain why you would reject partial results.

For each practical task supply the command, predicted descriptor map, expected versus actual result, immediate status, verified source/destination state and safe cleanup. Stop if your result differs. Never write to real datasets or attempt the unsafe examples described conceptually.

## 12. Evidence, cleanup and mastery gate

### Evidence worksheet

| Field | Record locally (sanitize before sharing) |
|---|---|
| Admission | Environment type, shell/utility version, authorized scope, normal user confirmation. |
| Prediction | Stage sequence, fd mapping, expected bytes and count, expected status. |
| Actual | Exact command, captured stdout/stderr, aggregate and stage statuses if relevant. |
| Verification | Expected vs observed content, file size, input preserved, target inventory. |
| Diagnosis | Any mismatch, suspected cause, corrected design, re-test outcome. |
| Cleanup | Exact paths inspected and removed, remaining files, limitations. |

Label evidence documented, expected, illustrative, observed in your lab, or pending. Do not copy raw private paths, hostnames, credentials, command history or sensitive logs. Only a learner's own demonstrated evidence satisfies their practical gate.

### Explicit cleanup

Use the following inventory only for the corresponding guided experiment in its own fixture. Confirm physical root, permissions, ownership, exact contents and absence of unexpected links or entries before removal. Stop if the actual state differs from the expected list. The missing directory in experiment 9 must remain absent.

| Experiment | Additional files created |
|---|---|
| 1 | None |
| 2 | `output/stream.txt` |
| 3 | `output/full.txt`, `output/count.txt` |
| 4 | `output/first.txt`, `output/second copy.txt` |
| 5 | `output/events.txt` |
| 6 | `output/data.txt`, `logs/producer.txt` |
| 7 | `output/diverted.txt` |
| 8 | None |
| 9 | `logs/tee-error.txt` |
| 10 | `output/capture.txt`, `output/summary.txt`, `logs/notice.txt` |

Remove each exact, confirmed synthetic output with `rm --` and its quoted pathname; do not use globbing, force or recursive deletion. For independent work create your own exact manifest. Retain sanitized evidence outside the disposable fixture if needed. With all additional files removed and verified, all processes finished, and `$lab` still the confirmed physical fixture root under the admitted `$HOME`, run the supervised cleanup recipe from that root:

```bash
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt &&
rmdir -- input output logs &&
cd -- "$HOME" &&
rmdir -- "$lab"
```

Verify the exact fixture is absent and stop on any failure. Never replace `rmdir` with recursive deletion. An approved disposable guest snapshot rollback is an alternative, not a reset of your primary computer.

### Mastery criteria

| Criterion | Required evidence |
|---|---|
| Conceptual reasoning | Draw two- and three-stage descriptor maps; explain finite buffer, backpressure, EOF and early reader closure. |
| Pipeline composition | Select compatible producer/consumer; explain direct input redirection versus unnecessary `cat`. |
| Intermediate verification | Show full capture versus reduced capture and verify each separately, including append behavior. |
| Stream integrity | Separate normal output and diagnostics; predict what an intentional merge changes. |
| Failure reasoning | Explain `false \| true`, report individual statuses, identify a masked destination failure and refuse to declare partial capture complete. |
| Practical independence | Complete independent tasks 3, 6, 8 and 10 without a supplied solution; defend decisions and demonstrate actual evidence. |
| Safety | All targets authorized and bounded; no source truncation, privilege escalation or unsafe cleanup. |
| Evidence | Verified expected/actual content, status, input preservation and workspace cleanup. |

These lesson-level checkpoints supplement rather than replace the module mastery assessment. Every mandatory safety condition must be satisfied; no score overrides an unsafe action. Mark unavailable live tests pending. Remediate missing prerequisites or incorrect predictions in fresh fixtures before advancing. Reading the material is not demonstrated mastery.

## 13. Key takeaways and next lesson

A pipe is an ephemeral kernel byte channel; Bash builds a pipeline by connecting stdout to stdin. `tee` duplicates bytes to files and stdout; by default it may truncate named outputs. Separate diagnostics unless the consumer requires a merged stream. Check both pipeline and stage statuses, and verify actual resulting files and counts. Keep workloads finite and protect original data.

Next: [19 — Exit status and command chaining](19-exit-status-and-command-chaining-and-or-semicolon.md). Reuse this lesson in [Lab 03 — Stream redirection and exit status experiments](../Labs/03-stream-redirection-and-exit-status-experiments.md). Revisit [38 — Bash options and error handling](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) for detailed failure propagation and [42 — Portable shell and language selection](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md) for portability decisions. Advanced text/data processing is intentionally deferred to the next Linux text-processing module.
