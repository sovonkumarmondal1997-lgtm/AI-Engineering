# Lab 03 — Stream Redirection and Exit Status Experiments

> Discipline: Computer Fundamentals · Stage: Linux Fundamentals · Module: Linux Fundamentals and Command Line  
> Lab ID: L03 · Guided experiments → negative tests → independent practice → evidence review  
> Suggested active time: 90–135 minutes guided, 45–75 minutes independent, 20–30 minutes review. Estimates are not time limits.

## 1. Mission, purpose and learning objectives

You are preparing a small engineering job that reads synthetic data, emits a result for another program, writes a diagnostic message, and reports whether the job completed successfully. Your downstream command must not treat an incomplete result as a successful dataset. Your logs must not accidentally become part of the machine-readable result. Your input must never be truncated by the same redirection that is meant to produce an output.

This is a practical laboratory, not a new theory lesson or a complete production job runner. The owning lessons explain stream and shell semantics; here you will make predictions, run controlled experiments, inspect evidence independently and explain differences. The central workflow is **predict the descriptor mapping → execute bounded commands → capture status immediately → verify bytes and filesystem state → decide whether to proceed**.

By the end, you should be able to:

- distinguish stdin (descriptor 0), stdout (descriptor 1), stderr (descriptor 2), and a command's exit status;
- trace descriptor mappings through input/output redirection, append, duplication and a pipeline;
- separate normal data from diagnostic messages and reproduce both orders of `2>&1` with observable results;
- create a quoted here-document without interpreting the literal text inside it; compare it with a Bash here-string;
- use `tee` to retain a copy of a finite stream and verify both the stored and downstream bytes;
- predict the result of `&&`, `||` and `;`, including a failed prerequisite that prevents a write;
- show how a failing producer can be hidden by a successful consumer and compare the default aggregate status with `pipefail` and individual pipeline statuses;
- distinguish expected false conditions, command failures, failed redirections and incorrect data despite status zero;
- reproduce the experiments in a fresh workspace without a supplied solution; retain sanitized evidence and remove only owned artifacts.

These abilities apply to training-job diagnostics, data preprocessing, build and CI logs, model-evaluation reports and command-line service automation. No GPU, network or real datasets are required. A successful lab is not a claim of production reliability or full Bash scripting mastery.

## 2. Prerequisites and lesson ownership

Complete the earlier navigation and safe file-operation laboratories or demonstrate equivalent skills first. Review the following source lesson IDs in the module. Use their exact paths to revisit the owning explanations.

| Source lesson ID | Application in this lab |
|---|---|
| [16 — stdin, stdout, stderr and file descriptors](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) | Predict the mapping and route each stream |
| [17 — redirection, append, here-documents and here-strings](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | Inspect file effects and redirection ordering |
| [18 — pipes, tee and command composition](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md) | Observe bounded stream duplication and status masking |
| [19 — exit status and command chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Trace branch selection and guard dependent writes |
| [38 — set options, pipefail and error handling](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) | Revisit the pipeline matrix after studying reliable scripting |

Supporting skills: lesson 04 for exit status, 09–10 for private temporary directories and safe file handling, 15 for quoting. See [Lab 01](01-terminal-navigation-and-help-scavenger-hunt.md) and [Lab 02](02-safe-file-operations-in-a-sandbox.md) for admission and filesystem preservation. The tiny producer below is a supplied fixture, not an independent scripting assignment. Its explicit argument contract uses simple later concepts as a supervised recipe. Lesson 38 owns the detailed `errexit`, `nounset`, `PIPESTATUS` and failure-propagation theory; Lab 07 owns debugging and traps. Do not expand this lab into general text parsing, process supervision or the job-runner project.

Before beginning, answer without executing: which descriptor normally carries diagnostic output? Does exit status 0 guarantee that the output file has the intended contents? What happens when a shell opens an existing regular file using `>` with noclobber disabled? If unsure, revisit the owning lesson before writing files.

## 3. Environment, authorization and safety admission

Use an existing authorized Ubuntu LTS VM, WSL 2 Linux home, native Linux or approved unprivileged Linux container. The reference commands target Bash with GNU utilities. The GNU options in the recipes are not a claim of identical behavior on every Unix-like system. WSL learners must use an authorized Linux filesystem, not a Windows-mounted drive. Containers must not be privileged or have real data mounted into the lab. Use a normal user, not root. A private, stable directory without concurrent modifications is required.

| Tool | Application | Requirement |
|---|---|---|
| Bash, `printf`, `true`, `false`, `test`, `type` | Stream/status experiments | Required |
| GNU `cat`, `head`, `tee` | Finite data transfer and inspection | Required |
| GNU `id`, `mktemp`, `mkdir`, `pwd`, `ls`, `rm`, `rmdir`, `stat` | Admission and workspace lifecycle | Required |
| GNU `sha256sum`, `cmp` (Diffutils) | Content verification | Required for exact recipes |
| Installed command help or approved manuals | Option and dialect verification | Required documentation access |

Start a dedicated Bash session using `HISTFILE=/dev/null bash --noprofile --norc`. This skips ordinary startup files, not all inherited environment influences; it is not a sandbox for untrusted code. Verify the shell and each utility resolves to an approved builtin or executable. Never install tools, change permissions outside the lab, modify real profiles, or use `sudo` to make an exercise pass. If a required capability is missing, stop the affected live activity, record it pending, and obtain an approved environment through the setup workflow. Paper reasoning is useful, but cannot substitute for live mastery.

<!-- guided -->
```bash
id -u
printf 'Bash=%s\n' "$BASH_VERSION"
pwd -P
type bash cat head tee printf true false test id mktemp mkdir ls rm rmdir stat sha256sum cmp
command cat --version
command tee --version
command cmp --version
```

Confirm the numeric user ID is not 0, the version is Bash and the paths are trusted. Do not share the actual user ID, host path, home path or command history in evidence. Examine `help set`, `help printf`, `help true`, `help false`, `cat --help`, `head --help`, `tee --help` and `cmp --help` as needed. Understand `tee -a`, `head -n`, `cmp -s`, and option termination `--` for these GNU utilities. A successful aggregate `type` is not a substitute for inspecting every resolution.

<!-- guided -->
```bash
unset CDPATH BASH_ENV ENV
export LC_ALL=C
umask 077
set +e
set +u
set +C
set +o pipefail
```

These settings are confined to the dedicated shell. Removing inherited startup-file variables from this shell prevents the supplied noninteractive Bash child from automatically reading a user-selected BASH_ENV file; it does not establish trust in the executable or remove every inherited influence. Intentional nonzero statuses must not terminate the laboratory before inspection. Noclobber is disabled specifically for the controlled truncation experiment; it is enabled in a separate subshell for a negative test. Do not disable protections in your usual shell. If these settings cannot be established safely, stop. Before every block check the intended working directory and all destination names. Run commands sequentially, inspect the result, and stop on unexpected failure. Do not paste the entire Markdown document or all blocks at once. A displayed expected result is not a command.

Safety rules for every experiment:

- All writes target newly created, explicitly named files beneath `output/` or `logs/`, apart from the initial synthetic input setup. Only two intentionally disposable destinations are reused in the append/truncate or tee-append experiments.
- Never use the same file as both input and redirection output, even under a different hard-linked name. Never test this hazard on a real input. A shell may truncate the target before the command runs.
- Use only the supplied small text and bounded commands. Do not pipe devices, network responses, system logs, large datasets, `yes`, or unbounded input. Use `cat` without an operand only with a known finite stdin source.
- Never merge real secrets or tokens into diagnostic logs. Do not use broad tracing, untrusted shell fragments, `eval`, unknown paths or recursive deletion. No actual disk-full test or hardware failure simulation is required.
- An existence check or private directory assumption is not an atomic security guarantee against hostile processes. Stop if a target unexpectedly becomes a symbolic link, an unexpected object appears, or ownership becomes unclear.

| Admission record | Learner entry |
|---|---|
| Lab ID and owning lesson IDs | L03 / 16–19; revisit 38 |
| Environment category, Bash and utility versions | |
| Approved user and private filesystem confirmed | |
| Known finite input and exact destination plan | |
| Pending tools or incompatible features | |
| Evidence and cleanup plan | |

## 4. Setup, synthetic inputs and protected baseline

Confirm `$HOME` is an authorized existing Linux directory, not a symbolic link, not a host share, and physically resolved to the expected home. The following setup is for a fresh run only. Never reuse a previous directory variable or create files in a directory whose creation or navigation failed.

<!-- guided -->
```bash
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Only continue when status is 0, the physical path matches the newly created private directory, and it belongs to you. Record the path privately; use `<LAB>` in shared notes, not in executable commands. Verify mode 700 on a normal Linux filesystem using `stat -c '%a' -- .`. If ownership or path is unexpected, stop rather than repairing system permissions.

<!-- guided -->
```bash
mkdir -- input output logs &&
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
printf 'one\n' > 'input/with space.txt' &&
printf 'hidden\n' > input/.hidden &&
printf 'dash\n' > input/-note.txt &&
printf 'keep\n' > input/sentinel.txt
```

The expected files are five regular synthetic inputs, with 17, 4, 7, 5 and 5 bytes respectively (38 bytes total). Mode 600 is expected under the stated GNU/Linux setup and `umask 077` (default ACLs or other filesystem semantics may vary; investigate differences). No empty input is needed in the guided fixture. `output/` and `logs/` must initially be empty. Inspect with `ls -la -- input output logs` and record the actual inventory. This is the only guided creation of original inputs; after this point they are read-only by policy, not necessarily read-only by mode.

<!-- guided -->
```bash
sha256sum -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt input/sentinel.txt > logs/input-before.sha256 &&
stat -c '%n %a %s %d:%i %h' -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt input/sentinel.txt > logs/input-before.meta
```

These files record content hashes and selected metadata: pathname, octal permission mode, byte count, device/inode identity and hard-link count. They do not assert unchanged access times (reads may change them). Check both command statuses and inspect the small manifests privately. Verify the sentinel independently using `printf 'keep\n' | cmp -s -- input/sentinel.txt -` (status 0). A checksum is a practical content comparison, not proof of authorization. Later, independently compare known expected bytes too.

### Supplied producer fixture

Create a known script that accepts exactly one argument, either `0` or `7`. It reads finite stdin through `cat`, writes the same bytes to stdout, emits `diagnostic` to stderr and returns the requested status. If input reading fails it propagates that failure, and invalid arguments return 2. The shebang is illustrative; invoke explicitly with Bash rather than making it executable. The quoted here-document is data for the outer `cat`, not executable code in the outer shell. Inspect before invoking.

<!-- guided -->
```bash
cat > output/producer.sh <<'SCRIPT'
#!/usr/bin/env bash
if [ "$#" -ne 1 ]; then
    printf 'usage: producer.sh 0|7\n' >&2
    exit 2
fi
case "$1" in
    0|7) ;;
    *) printf 'invalid status\n' >&2; exit 2 ;;
esac
cat || exit "$?"
printf 'diagnostic\n' >&2 || exit "$?"
exit "$1"
SCRIPT
```

<!-- guided -->
```bash
cat -- output/producer.sh
bash -n output/producer.sh
```

Expected: script text and successful parse status. Parsing does not prove execution, correctness or safety. `cat || exit "$?"` captures the failed cat status as the `exit` argument before another command overwrites it. Every invocation with an accepted argument must have explicit finite stdin. The supplied test contract intentionally permits a nonzero job status even when output bytes are correct. Never source the script; it contains `exit`, which would affect the calling shell when sourced.

## 5. Guided A — predict descriptor mappings and separate streams

A descriptor is a per-process numbered reference to an open I/O object. Stdout is not inherently a screen, and stderr is not inherently a log file. A process can inherit or receive different descriptor mappings. The exit status is reported independently when a command completes; it is not the same thing as bytes emitted through descriptor 1 or 2.

Draw this map before executing (fill predicted destinations):

```text
input/sample.txt ---> [0 | producer | 1] ---> output/split.txt
                                  [2] ---> logs/split.err
                        completion ---> shell status
```

<!-- guided -->
```bash
bash output/producer.sh 0 < input/sample.txt > output/split.txt 2> logs/split.err
rc=$?
printf 'producer=%s\n' "$rc"
cat -- output/split.txt
cat -- logs/split.err
```

Expected stdout of the inspection sequence:

```text
producer=0
alpha
beta
gamma
diagnostic
```

The diagnostic line appears during the later `cat` inspection, not because the producer wrote it to its stdout. During execution both streams went to separate files. Verify data independently:

<!-- guided -->
```bash
cmp -s -- input/sample.txt output/split.txt
printf 'data_cmp=%s\n' "$?"
printf 'diagnostic\n' | cmp -s -- logs/split.err -
printf 'error_cmp=%s\n' "$?"
```

Expected both comparison statuses 0. A `cmp` result of 1 means differing bytes; a higher status indicates trouble in the comparison. Do not treat them as the same failure. In these checks, the fixed `printf` produces tiny known bytes for comparison; the later pipeline exercises explain why status of a last stage alone is generally insufficient. Record the predicted fd map and actual bytes in your evidence table, not just the producer status.

Now deliberately return status 7 with the same finite input. Predict whether stdout and stderr will still exist and whether the shell automatically removes files on failure.

<!-- guided -->
```bash
bash output/producer.sh 7 < input/sample.txt > output/failed.txt 2> logs/failed.err
rc=$?
printf 'producer=%s\n' "$rc"
cmp -s -- input/sample.txt output/failed.txt
printf 'failed_data_cmp=%s\n' "$?"
printf 'diagnostic\n' | cmp -s -- logs/failed.err -
printf 'failed_error_cmp=%s\n' "$?"
```

Expected `producer=7`, `failed_data_cmp=0`, `failed_error_cmp=0`. Status 7 is a deliberately chosen failure in this fixture, not a universal code. A failed command can have written complete or partial bytes. Neither file presence nor a matching output alone authorizes publication. A production workflow would stage results and validate successful completion before publishing; that design belongs in the later job-runner project.

### Extra descriptor, limited lifetime

The following grouped command opens a known output on descriptor 3 for the duration of the group. The outer shell restores its prior mapping afterward. Avoid persistent `exec` redirections in the interactive lab. The ordinary stdout and diagnostic mappings remain independent.

<!-- guided -->
```bash
{ printf 'third channel\n' >&3; printf 'normal channel\n'; } 3> output/fd3.txt > output/fd1.txt
printf 'group=%s\n' "$?"
cat -- output/fd1.txt output/fd3.txt
```

Expected `group=0`, then `normal channel`, then `third channel`. Descriptor 3 is not intrinsically a third standard stream; the caller and program must agree on its purpose. Verify with fixed expected text. The group status is the last command's status; here both writes are small and independently inspected. Never assume that a successful last write proves all previous writes succeeded.

## 6. Guided B — input redirection, append, truncation and literal input

### Read finite input and select a prefix

<!-- guided -->
```bash
head -n 2 < input/sample.txt
cat < 'input/with space.txt'
```

Expected `alpha`, `beta`, `one` on separate lines. `head` reads its input from fd 0 because no file operand is supplied. `cat` reads the four-byte file; quoting preserves the filename. Without the input redirection, an interactive `cat` would wait for stdin; do not run that unbounded variant.

### Append versus truncate

The only intended overwrite in this subsection is `output/journal.txt`, created in this experiment. Confirm it is absent at the start and remains an ordinary owned file before each subsequent write. Predict its contents at every step.

<!-- guided -->
```bash
printf 'first\n' > output/journal.txt
printf 'second\n' >> output/journal.txt
cat -- output/journal.txt
```

Expected `first` then `second` (13 bytes). `>` created the file, `>>` added bytes at the end. Redirection is performed by the shell, not by `printf`. The target must be approved before opening it. Now intentionally replace this disposable artifact, never the original input.

<!-- guided -->
```bash
printf 'replacement\n' > output/journal.txt
cat -- output/journal.txt
stat -c 'journal_bytes=%s' -- output/journal.txt
```

Expected `replacement`, `journal_bytes=12`. The original lines are gone from this path; there is no general undo for truncation. A command like `cat input/sample.txt > input/sample.txt` would open the file for output before reading it. Treat that example as **paper-only**; do not execute it. A separate new destination is required even when a different name points to the same inode. In the lab, source and destination are distinct objects.

### Noclobber is a supplementary guard

In a subshell, enable `set -C` and attempt to overwrite the already existing regular disposable journal. Save the diagnostic separately. Do not use `>|` to bypass the protection. The enclosing redirection creates a fresh error log, not the journal itself.

<!-- guided -->
```bash
( set -C; printf 'unexpected\n' > output/journal.txt ) 2> logs/noclobber.err
rc=$?
printf 'noclobber=%s\n' "$rc"
cat -- output/journal.txt
```

Expected nonzero (commonly 1 in Bash) and `replacement` unchanged. Inspect the diagnostic privately; wording and path display vary. The parent shell's noclobber option remains off for the lab. Noclobber is not a universal protection against every filesystem object, race or program's own open operation. For example, it does not make `tee` safe on an existing valuable file. Always inspect the target first.

### Quoted here-document and Bash here-string

<!-- guided -->
```bash
cat > output/literal.txt <<'TEXT'
$HOME stays literal
2>&1 stays literal
TEXT
cat -- output/literal.txt
cat <<< 'one line'
```

Expected the two literal lines and then `one line` (each with a newline). Quoting the delimiter suppresses expansion of the here-document body, so no home path is inserted. It also does not execute the text as shell commands. The Bash here-string adds a newline; it is not a baseline POSIX shell feature. Do not place credentials or user-generated code into either recipe. Check the literal file separately, including the dollar sign and the newline.

## 7. Guided C — redirection order and descriptor duplication

This is a prediction-first exercise. A shell processes redirections in written order. `2>&1` duplicates descriptor 1's **current** mapping onto descriptor 2. It does not set a permanent rule that stderr follows any future change to stdout.

Use an outer group to capture what would otherwise have appeared on the original stdout. The outer `> logs/...` is applied before executing commands inside the group. Predict four destinations for each order: producer data, producer diagnostic, the group's saved status, and the final file state. The group contains only the producer so its status is the producer's status.

```text
Order A: > output/order-a.txt 2>&1
  initial: fd1 -> outer stdout ; fd2 -> original stderr
  step 1: fd1 -> order-a.txt ; fd2 unchanged
  step 2: fd1 -> order-a.txt ; fd2 -> order-a.txt

Order B: 2>&1 > output/order-b.txt
  initial: fd1 -> outer stdout ; fd2 -> original stderr
  step 1: fd2 -> outer stdout ; fd1 -> outer stdout
  step 2: fd1 -> order-b.txt ; fd2 still -> outer stdout
```

<!-- guided -->
```bash
{ bash output/producer.sh 0 < input/sample.txt > output/order-a.txt 2>&1; } > logs/order-a.outer
rc=$?
printf 'order_a=%s\n' "$rc"
cat -- output/order-a.txt
stat -c 'outer_a_bytes=%s' -- logs/order-a.outer
```

Expected `order_a=0`, `alpha`, `beta`, `gamma`, `diagnostic`, `outer_a_bytes=0`. Both streams in order A share the open file mapping. Our producer uses sequential writes, so this particular order is predictable. General multi-process logging may be interleaved or buffered; do not infer a universal chronology from the example.

<!-- guided -->
```bash
{ bash output/producer.sh 0 < input/sample.txt 2>&1 > output/order-b.txt; } > logs/order-b.outer
rc=$?
printf 'order_b=%s\n' "$rc"
cat -- output/order-b.txt
cat -- logs/order-b.outer
```

Expected `order_b=0`, followed by `alpha`, `beta`, `gamma`, `diagnostic` when inspecting the two separate files. That visible sequence resembles A, but the underlying routing differs. Verify the actual files independently:

<!-- guided -->
```bash
printf 'alpha\nbeta\ngamma\ndiagnostic\n' | cmp -s -- output/order-a.txt -
printf 'combined_cmp=%s\n' "$?"
test ! -s logs/order-a.outer
printf 'outer_empty=%s\n' "$?"
cmp -s -- input/sample.txt output/order-b.txt
printf 'separate_data_cmp=%s\n' "$?"
printf 'diagnostic\n' | cmp -s -- logs/order-b.outer -
printf 'separate_error_cmp=%s\n' "$?"
```

Expected four zeros. In evidence, write `fd2 -> original fd1 mapping (outer capture)` for order B, not simply `fd2 -> terminal`; the original mapping can be another file or a pipe. `2 >file` is not the same as `2>file`: the separated `2` can be a command argument. Also, writing `>file 2>file` opens the path separately, which is not equivalent to descriptor duplication; do not run that ambiguous overwrite pattern.

## 8. Guided D — bounded pipelines, tee and failure visibility

A pipe connects a writer's output to a reader's input. Bash establishes the ordinary pipe connection before applying explicit redirections on the stage; a stage-specific stdout redirection can therefore replace the connection. The kernel uses a bounded buffer, and stages may run concurrently. A writer may block if the buffer fills; a reader may wait for input. When all writer ends close, a reader can see EOF after buffered bytes are consumed. A consumer that exits early can cause an upstream writer to encounter a broken pipe. Our pipeline deliberately uses a consumer that accepts all three tiny lines; do not replace it with an early-exit or unbounded stress test.

### Duplicate and retain an ordinary stream

<!-- guided -->
```bash
cat -- input/sample.txt | tee output/stream.txt | head -n 10 > output/downstream.txt
snapshot=( "$?" "${PIPESTATUS[@]}" )
printf 'pipeline=%s stages=%s,%s,%s\n' "${snapshot[@]}"
cat -- output/downstream.txt
cmp -s -- input/sample.txt output/stream.txt
printf 'tee_cmp=%s\n' "$?"
cmp -s -- output/stream.txt output/downstream.txt
printf 'downstream_cmp=%s\n' "$?"
```

Expected `pipeline=0 stages=0,0,0`, then three input lines and both comparisons 0. `tee` copies stdin to the named file and stdout. GNU `tee` overwrites existing regular output by default; the path here must be fresh. The downstream `head -n 10` accepts all three lines and reads to EOF. A direct `head -n 10 < input/sample.txt` would be simpler if there were no need to save a copy.

The snapshot is a supplied Bash recipe: an indexed array stores the aggregate status followed by all pipeline-stage statuses in one assignment, immediately after the pipeline. Do not insert `echo`, `printf`, `rc=$?`, or another command before taking this combined snapshot. Any new simple command can replace `PIPESTATUS`. The array itself is not a new learning objective; revisit lesson 36 and 38 for details.

### Append through tee

Only the previously created disposable stream file is reused. Its existing bytes must match the verified baseline before appending.

<!-- guided -->
```bash
printf 'delta\n' | tee -a output/stream.txt > output/append-echo.txt
snapshot=( "$?" "${PIPESTATUS[@]}" )
printf 'append=%s stages=%s,%s\n' "${snapshot[@]}"
cat -- output/stream.txt
cat -- output/append-echo.txt
```

Expected `append=0 stages=0,0`, then `alpha`, `beta`, `gamma`, `delta`, and then `delta` alone. The append file retains history; the stdout branch contains only the newly read bytes. Verify both; the previous downstream snapshot must remain the original 17 bytes. This matters when interpreting a log that aggregates multiple job attempts: it is not necessarily a snapshot of the current job's output.

### Default masking and pipefail

In the dedicated shell `pipefail` is off, and `errexit` is off. Predict the aggregate and individual statuses for each case. First use builtin-only commands that produce no data and cannot trigger a broken pipe due to early reading.

<!-- guided -->
```bash
false | true
snapshot=( "$?" "${PIPESTATUS[@]}" )
printf 'default=%s stages=%s,%s\n' "${snapshot[@]}"
( set -o pipefail; false | true; snapshot=( "$?" "${PIPESTATUS[@]}" ); printf 'pipefail=%s stages=%s,%s\n' "${snapshot[@]}" )
true | false
snapshot=( "$?" "${PIPESTATUS[@]}" )
printf 'downstream_false=%s stages=%s,%s\n' "${snapshot[@]}"
```

Expected:

```text
default=0 stages=1,0
pipefail=1 stages=1,0
downstream_false=1 stages=0,1
```

The default aggregate is the last command's status. Bash `pipefail` instead returns the rightmost nonzero stage status, or zero when all stages succeed. In the parent shell the option remains unchanged because the altered option was confined to parentheses. The subshell's final status above is that of the diagnostic `printf`; the captured status printed inside is the pipeline's status, not the status of that whole subshell. Never mistake a reporting command for the work it reports.

Now model a real producer failure without corrupting files or generating unbounded data. `tee` consumes all data, and stderr is kept separate. Both files below are **quarantined candidates**, not authorized published outputs.

<!-- guided -->
```bash
bash output/producer.sh 7 < input/sample.txt 2> logs/pipeline-default.err | tee output/pipeline-default.txt > output/pipeline-default.down
snapshot=( "$?" "${PIPESTATUS[@]}" )
printf 'default_job=%s stages=%s,%s\n' "${snapshot[@]}"
( set -o pipefail
  bash output/producer.sh 7 < input/sample.txt 2> logs/pipeline-checked.err | tee output/pipeline-checked.txt > output/pipeline-checked.down
  snapshot=( "$?" "${PIPESTATUS[@]}" )
  printf 'checked_job=%s stages=%s,%s\n' "${snapshot[@]}"
)
```

Expected `default_job=0 stages=7,0` and `checked_job=7 stages=7,0`. All four candidate data files still contain the three input lines. Both logs contain the diagnostic. `pipefail` reveals failure; it does not undo writes, remove partial data, or make a result correct. The correct decision is to reject **both** candidates because stage 1 failed. Verify with `cmp` or the exact byte expectations in section 11. Also observe that a diagnostic on stderr did not enter the data pipe. In other contexts `|&` merges stderr with stdout in Bash; it is inappropriate here because the data format must remain separate.

One last comparison uses only fixed subshell exit codes (no producer I/O) to distinguish two failing stages:

<!-- guided -->
```bash
( set -o pipefail; (exit 7) | (exit 9); snapshot=( "$?" "${PIPESTATUS[@]}" ); printf 'two_failures=%s stages=%s,%s\n' "${snapshot[@]}" )
```

Expected `two_failures=9 stages=7,9`. Rightmost refers to position in the pipeline, not the stage that failed first in time. The data flow and status flow are different. Revisit lesson 38 after its theory, reconstruct the following matrix without looking at the examples, and verify the two-failure case and your own all-success case. Do not treat `set -euo pipefail` as a universal correctness guarantee.

| Pipeline | Predicted default | Predicted pipefail | Actual default | Actual pipefail | Component statuses | Decision |
|---|---:|---:|---:|---:|---|---|
| `true \| true` | 0 | 0 | | | | |
| `false \| true` | 0 | 1 | | | | |
| `true \| false` | 1 | 1 | | | | |
| `(exit 7) \| (exit 9)` | 9 | 9 | | | | |
| producer status 7, tee success | 0 | 7 | | | | |

Fill observed cells only for executions actually performed. The guided code does not execute every matrix row in both modes; complete remaining cells in the independent work using bounded commands. POSIX.1-2024 includes `pipefail`, but older baseline shells and deployed versions differ. This is Bash-specific training; `PIPESTATUS` is Bash-specific, and a shell's name is not a feature test.

## 9. Guided E — conditional execution and failed prerequisite diagnosis

### Trace the decision, not merely the final status

Predict which message each list prints and its final status. All commands below are bounded builtins. The words are evidence labels, not messages from an actual service.

<!-- guided -->
```bash
true && printf 'success branch\n'
false || printf 'fallback branch\n'
false; printf 'unconditional next step\n'
false; saved=$?; printf 'saved=%s\n' "$saved"
true && false || printf 'second command failed\n'
```

Expected:

```text
success branch
fallback branch
unconditional next step
saved=1
second command failed
```

`&&` and `||` select the next command using the preceding status. `;` runs the next command regardless of the preceding status in this shell configuration. Bash evaluates chained AND/OR lists left-to-right; `true && false || ...` runs the fallback even though the first command succeeded. Do not use `A && B || C` as a general substitute for if/else when `B` may fail. Successful fallback handling may legitimately return 0, but report the original failure separately. A following `printf` also replaces `$?`; the original result survives only if saved immediately.

### A failed prerequisite must prevent a write

The target `output/blocked.txt` must be absent before this experiment. In a production job, a prerequisite might be an input-validation step. Here we use `false` to simulate rejection. Redirection belongs to the dependent command, not to the entire AND list. Predict the status and file presence.

<!-- guided -->
```bash
false && printf 'must not be written\n' > output/blocked.txt
rc=$?
printf 'gate_failure=%s\n' "$rc"
test ! -e output/blocked.txt && test ! -L output/blocked.txt
printf 'blocked_absent=%s\n' "$?"
true && printf 'authorized\n' > output/allowed.txt
rc=$?
printf 'gate_success=%s\n' "$rc"
cat -- output/allowed.txt
```

Expected `gate_failure=1`, `blocked_absent=0`, `gate_success=0`, `authorized`. The shell skips the dependent command entirely, including its redirection. If you put a redirection on an enclosing group instead, it can create or truncate a file even before the prerequisite runs. Do not create an empty marker and assume that it proves successful completion. A semicolon after a failed directory change is particularly dangerous: it can permit a write in the wrong directory. That hazardous variant is paper-only.

### Redirection failure before command invocation

Ensure `output/absent-dir` does not exist and `output/not-run.txt` is absent. The intentionally missing parent prevents opening the output. The inner command would create a marker if it actually ran. The enclosing group redirects the shell's diagnostic to a new log.

<!-- guided -->
```bash
{ bash -c 'printf "ran\n" > output/not-run.txt' > output/absent-dir/result.txt; } 2> logs/open-failure.err
rc=$?
printf 'redirection_failure=%s\n' "$rc"
test ! -e output/not-run.txt && test ! -L output/not-run.txt
printf 'command_not_run=%s\n' "$?"
test -s logs/open-failure.err
printf 'diagnostic_present=%s\n' "$?"
```

Expected nonzero (`1` in the reference Bash environment), `command_not_run=0`, `diagnostic_present=0`. Inspect the error log; do not create the missing directory to make the negative test succeed. A redirection failure is a shell-level setup failure, distinct from a program returning its own nonzero status. Redirections can fail after earlier redirections have already created a file; failure does not roll back filesystem changes. In this test no later output is authorized. Record status, marker absence and diagnostic separately.

## 10. Troubleshooting, recovery and technical reasoning

Use evidence before changing anything. A nonzero status may be expected (`false`, `cmp` reporting a difference), or it may be an operational failure. Do not indiscriminately silence diagnostics or append `|| true` to make a report green.

| Observation | Likely mechanism | Safe diagnostic and recovery |
|---|---|---|
| Output and diagnostics mixed | `2>&1`, `|&` or shared descriptor mapping | Draw fd map, inspect separate files, rerun in fresh workspace |
| Error unexpectedly appears in outer capture | `2>&1` was applied before stdout was redirected | Trace mappings left to right, compare actual file bytes |
| Input becomes empty | Output path opened with truncation before read | Stop; preserve evidence, recover from authorized original; never repeat against input |
| Output file has old records | Appending rather than replacing | Verify exact bytes and creation policy; do not delete real logs |
| `tee` displays correct bytes but job fails | Upstream status is nonzero or tee fails after a partial copy | Record aggregate and all component statuses, quarantine files |
| Pipeline appears successful despite upstream failure | Default last-stage status | Reproduce with finite fixture and inspect immediate status snapshot |
| All statuses are 0 but bytes differ | Wrong stream routing, wrong input, or logical error | Independently compare expected and actual files |
| `PIPESTATUS` shows only one element | Another command ran after pipeline | Capture aggregate and components in one assignment immediately |
| Redirection reports missing path or denied access | Shell could not open target | Verify authorized physical directory and file type; do not escalate privileges |
| `cat` appears to hang | No finite stdin or EOF | Interrupt only your current lab command if safe; use explicit finite input next time |
| Unexpected SIGPIPE on an altered pipeline | Consumer stopped early | Stop using the altered command; revisit lesson 38; use supplied bounded consumer |
| Here-document waits for more lines | Delimiter mismatch, spaces or indentation | Cancel only the current unfinished input safely, inspect any created artifact; restart the exact recipe in fresh workspace |
| `tee` unexpectedly overwrote a file | `tee` opens files itself; shell noclobber does not cover it | Stop and inspect; use fresh explicit destination and `-a` only if append is authorized |
| New artifacts or symlinks appear unexpectedly | State changed or workspace not private | Stop all writes, preserve evidence, obtain approved fresh workspace |

If the dedicated shell was accidentally closed, recover only by verifying the previously recorded physical lab path and exact inventory; do not trust an old variable or search broadly for deletion targets. If an unexpected write happened, do not hide it by cleanup before documenting the discrepancy. When a setup or check fails midway, preserve the partial fixture for inspection, identify the exact owned resources, then either recover carefully or start a fresh lab. Never force-remove an unexpected directory.

Reasoning questions (write your explanation before consulting the owning lessons):

1. What can descriptor 0 point to other than a keyboard? Can descriptor 1 and 2 refer to the same open file mapping?
2. Why is a `2>&1` duplication not a permanent link between the descriptor numbers? Trace each step for both orders in section 7.
3. Why does `cat` writing output to the same input path risk data loss even though the command appears to read first?
4. Why is `tee -a` not a way to validate job success? What should a consumer do with a candidate whose upstream returned 7?
5. Explain the difference between the observed bytes, the component status, and the aggregate pipeline status. Give an example in which all emitted bytes are valid but job success is false.
6. Explain how a successful reporting `printf` can hide the status being reported. Why is the combined snapshot necessary?
7. Why can `A && B || C` execute C even when A succeeds? Why is `A; B` inappropriate when B must depend on A?
8. Why is `head -n 10` a reasonable consumer for this three-line fixture, and why is a very large upstream stream with an early-exit consumer a different case?
9. Which experiments are Bash-specific and which have a portable shell form? Consult lesson 42 before making claims about alternative shell implementations.
10. How would you keep human-readable diagnostics separate from a machine-readable report in a CI job? Which validation would you perform before publication? Do not implement the later project here.

## 11. Evidence, independent verification and guided cleanup

Collect evidence before cleanup in your existing authorized notebook outside the fixture. Use a redacted `<LAB>` label instead of actual paths, and do not collect personal terminal history, host identity, real credentials or complete environment dumps. Expected results are design targets, not observed learner results. Record `observed`, `documented only`, `not run`, or `blocked` for each activity. For a live result, include the actual command or a precise description, expected and observed streams, immediate statuses, comparison results and a brief explanation. Record unexpected observations honestly; a documented-only activity is pending, not passed.

| Evidence ID | Required record | Your observations |
|---|---|---|
| L03-E01 | Admission, versions, normal-user and physical path checks | |
| L03-E02 | Baseline input inventory, hashes and selected metadata | |
| L03-E03 | FD map; producer 0 and 7; independent stdout/stderr checks | |
| L03-E04 | Append/truncate progression; noclobber result; literal input | |
| L03-E05 | Redirection-order predictions and file comparison | |
| L03-E06 | Pipeline default/pipefail table; component statuses; tee copies | |
| L03-E07 | Conditional decision trace; blocked write and redirection failure | |
| L03-E08 | Before/after input comparison, exact output/log inventory | |
| L03-E09 | Fresh independent fixture, decisions, failures and verification | |
| L03-E10 | Cleanup evidence and any unresolved blockers | |

### Verify the final guided state independently

The following expected inventory is a reference for the one completed guided run. If a step was skipped, explicitly record why; do not manufacture files to match the table. All paths are relative to the verified lab root.

| File(s) | Exact content or property |
|---|---|
| `output/producer.sh` | Supplied script; `bash -n` succeeds |
| `output/split.txt`, `output/failed.txt`, `output/order-b.txt`, `output/downstream.txt` | `alpha`, `beta`, `gamma`, each newline-terminated; 17 bytes each |
| `output/pipeline-default.txt`, `output/pipeline-default.down`, `output/pipeline-checked.txt`, `output/pipeline-checked.down` | Same 17 bytes each, quarantined because producer returned 7 |
| `logs/split.err`, `logs/failed.err`, `logs/order-b.outer`, `logs/pipeline-default.err`, `logs/pipeline-checked.err` | `diagnostic` plus newline; 11 bytes each |
| `output/order-a.txt` | The three input lines then `diagnostic`; 28 bytes |
| `logs/order-a.outer` | Empty regular file |
| `output/fd1.txt`, `output/fd3.txt` | `normal channel` and `third channel`, respectively, each newline-terminated |
| `output/journal.txt` | `replacement` plus newline; 12 bytes |
| `output/literal.txt` | Literal `$HOME stays literal` and `2>&1 stays literal`, each newline-terminated |
| `output/stream.txt` | Original three lines followed by `delta` plus newline; 23 bytes |
| `output/append-echo.txt` | `delta` plus newline; 6 bytes |
| `output/allowed.txt` | `authorized` plus newline; 11 bytes |
| `logs/noclobber.err`, `logs/open-failure.err` | Nonempty diagnostic logs; exact wording varies |
| `logs/input-before.sha256`, `logs/input-before.meta` | Initial baseline records |
| `output/blocked.txt`, `output/not-run.txt`, `output/absent-dir` | Absent, including no symlink with these names |

Run the following independent content checks, observing each named result. These do not rely on the producer to generate expected data. They use fixed literal expected bytes or the baseline input verified below. The loop is a supplied verification recipe; detailed loop design belongs to lesson 34 and Lab 06. `cmp -s` suppresses comparison messages; the status is the evidence. Each `printf` label identifies the comparison whose status was captured, not the status of the reporting command. Do not treat a loop's final status as all checks passing.

<!-- guided -->
```bash
for path in output/split.txt output/failed.txt output/order-b.txt output/downstream.txt output/pipeline-default.txt output/pipeline-default.down output/pipeline-checked.txt output/pipeline-checked.down; do
    printf 'alpha\nbeta\ngamma\n' | cmp -s -- "$path" -
    rc=$?
    printf '%s cmp=%s\n' "$path" "$rc"
done
for path in logs/split.err logs/failed.err logs/order-b.outer logs/pipeline-default.err logs/pipeline-checked.err; do
    printf 'diagnostic\n' | cmp -s -- "$path" -
    rc=$?
    printf '%s cmp=%s\n' "$path" "$rc"
done
printf 'alpha\nbeta\ngamma\ndiagnostic\n' | cmp -s -- output/order-a.txt -
printf 'order_a_cmp=%s\n' "$?"
printf 'normal channel\n' | cmp -s -- output/fd1.txt -
printf 'fd1_cmp=%s\n' "$?"
printf 'third channel\n' | cmp -s -- output/fd3.txt -
printf 'fd3_cmp=%s\n' "$?"
printf 'replacement\n' | cmp -s -- output/journal.txt -
printf 'journal_cmp=%s\n' "$?"
printf '%s\n' '$HOME stays literal' '2>&1 stays literal' | cmp -s -- output/literal.txt -
printf 'literal_cmp=%s\n' "$?"
printf 'alpha\nbeta\ngamma\ndelta\n' | cmp -s -- output/stream.txt -
printf 'stream_cmp=%s\n' "$?"
printf 'delta\n' | cmp -s -- output/append-echo.txt -
printf 'append_cmp=%s\n' "$?"
printf 'authorized\n' | cmp -s -- output/allowed.txt -
printf 'allowed_cmp=%s\n' "$?"
```

Every `cmp` label must show 0. A mismatch blocks acceptance; investigate without overwriting any evidence. The tiny expected streams are bounded, and the literal producer is a known successful builtin, but lesson 38 explains how to inspect both stages of comparison pipelines generally. Verify the failure artifacts and absence conditions too:

<!-- guided -->
```bash
test -f logs/order-a.outer && test ! -s logs/order-a.outer
printf 'outer_a_empty_file=%s\n' "$?"
test -s logs/noclobber.err && test -s logs/open-failure.err
printf 'negative_logs=%s\n' "$?"
test ! -e output/blocked.txt && test ! -L output/blocked.txt && test ! -e output/not-run.txt && test ! -L output/not-run.txt && test ! -e output/absent-dir && test ! -L output/absent-dir
printf 'forbidden_artifacts_absent=%s\n' "$?"
```

Expected three zeros. Compare original inputs to the setup baseline and fixed expected contents. Use fresh output names for the after-manifests.

<!-- guided -->
```bash
sha256sum -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt input/sentinel.txt > logs/input-after.sha256 &&
stat -c '%n %a %s %d:%i %h' -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt input/sentinel.txt > logs/input-after.meta
cmp -s -- logs/input-before.sha256 logs/input-after.sha256
printf 'manifest_cmp=%s\n' "$?"
cmp -s -- logs/input-before.meta logs/input-after.meta
printf 'metadata_cmp=%s\n' "$?"
printf 'keep\n' | cmp -s -- input/sentinel.txt -
printf 'sentinel_cmp=%s\n' "$?"
ls -la -- input output logs
```

Check the after-manifest creation status before proceeding with comparisons; all three comparisons must return 0. Check exactly five original regular inputs, with no links or unexpected entries; compare their known bytes from section 4 as well. Mode, size, identity and link count must match the baseline. Access time and timestamps are not part of this preservation claim. Compare the output and logs inventory against the table plus the two after-manifests. Record any unexpected entries as a blocker. Do not mistake equal manifests for proof of no other artifacts; inspect the complete directory listing including hidden names.

### Guided cleanup — after evidence is saved

Check `pwd -P` against the privately recorded physical lab path and check the exact inventory again. Every listed removal below must be a known owned regular fixture, not an unexpected symbolic link, directory or external hard-linked object. No unexpected entries are authorized for removal. If you skipped or failed a step, do not execute the bulk list blindly: inspect and remove only individually identified resources from the known successful steps. This is an exact-name cleanup in a fresh, private workspace, not a general deletion pattern. No recursive deletion, glob deletion, force flag or privilege escalation. Stop on any unexpected failure. Removing these fixtures discards them; preserve sanitized evidence first.

<!-- guided -->
```bash
rm -- output/producer.sh output/split.txt output/failed.txt output/fd1.txt output/fd3.txt output/journal.txt output/literal.txt output/order-a.txt output/order-b.txt output/stream.txt output/downstream.txt output/append-echo.txt output/pipeline-default.txt output/pipeline-default.down output/pipeline-checked.txt output/pipeline-checked.down output/allowed.txt &&
rm -- logs/input-before.sha256 logs/input-before.meta logs/split.err logs/failed.err logs/noclobber.err logs/order-a.outer logs/order-b.outer logs/pipeline-default.err logs/pipeline-checked.err logs/open-failure.err logs/input-after.sha256 logs/input-after.meta &&
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt input/sentinel.txt &&
rmdir -- input output logs &&
cd -- "$HOME" && rmdir -- "$lab"
```

Expected status 0, and the recorded lab path no longer exists. A failed `rmdir` means inspect, not use `rm -rf`. In the successful guided run, 17 output files, 12 log files and five inputs are removed (34 regular files). Three child directories and the lab directory are released. Verify without creating new files:

<!-- guided -->
```bash
test ! -e "$lab" && test ! -L "$lab"
printf 'guided_removed=%s\n' "$?"
pwd -P
```

Expected `guided_removed=0` and the approved home path. Unset `lab` only after saving the result and confirming removal. If a cleanup step failed, keep the private path recorded for recovery. Return to the dedicated lab shell for the next section; do not change your regular shell settings.

## 12. Independent practical assessment — fresh fixture, no completed solution

Do not perform this section by copying the guided commands with only superficial substitutions. First write the predicted mappings, status and authorization decision for every task. Use the owning lesson references if needed; do not request complete solutions before attempting the exercises. No assessment score is earned by setup alone.

Start from the approved home in a clean dedicated normal-user Bash shell, with the admission and safety rules above. Use a new variable name and fresh directory. Re-establish the dedicated-shell settings in section 3 before running your own commands. This setup is supplied; the independent solutions are not. Only continue after the creation/navigation chain succeeds and the physical location and owner are verified. The independent directory names deliberately differ from the guided fixture.

<!-- independent-setup -->
```bash
umask 077
independent=$(mktemp -d -- "$HOME/linux-cli-independent.XXXXXXXX") && cd -- "$independent" && pwd -P
```

<!-- independent-setup -->
```bash
mkdir -- source results diagnostics &&
printf 'north\nsouth\nwest\n' > 'source/region list.txt' &&
printf 'untouched\n' > source/guard.txt &&
printf 'dash-only\n' > source/-record.txt
```

Expected fixture: three regular inputs (17, 10 and 10 bytes), results and diagnostics initially empty. Record and verify a baseline of bytes, permissions, identity and link counts. Before building any producer, define a narrow input contract and use only the known finite fixture. A supplied status must be chosen from a fixed allowlist, not interpreted as code. Your producer may be a small reviewed Bash script or a fixed bounded child-shell command; its normal bytes must be exactly the region-list input, its diagnostic exactly `review warning` plus newline, and its declared status either 0 or 5. No arbitrary user-selected shell code. This is not a general scripting assessment; the supplied producer in section 4 demonstrates the mechanism.

| Task | Required outcome and evidence |
|---|---|
| I1 — Stream isolation | Route normal bytes and diagnostic bytes into separate fresh files for both status 0 and 5. Capture actual status immediately. Verify contents independently of the producer. |
| I2 — Redirection order | Predict and demonstrate both orders using an outer capture so every destination is observable. Show exactly which artifact is empty and which contains the diagnostic. |
| I3 — Append versus replacement | Use one newly created disposable log to demonstrate initial write, append and intentional truncation. Record exact intermediate bytes. Create a separate literal here-document containing the text `$REGION` and a redirection-like string. |
| I4 — Pipe and duplicate | Preserve the region list through a finite pipeline using `tee`; verify both output copies. Use a bounded consumer that accepts all data. |
| I5 — Failure matrix | Complete all cells of section 8's matrix (including all-success and downstream failure in both modes) with fresh bounded commands. For your producer status 5 compare default and pipefail behavior and capture component statuses. Reject candidate data even if bytes match. |
| I6 — Conditional decision | Build a decision trace for `&&`, `||` and `;`. Prove a failed prerequisite does not create a named dependent file. Show a successful prerequisite permits a different named output. Do not redirect onto an input. |
| I7 — Negative test | Design a failed output-open or missing-input test entirely inside this fixture. Capture the relevant diagnostic and status, and verify a marker or target state that proves your explanation. No changes to system permissions or real directories. |
| I8 — Verification and cleanup | Compare all three inputs and the guard against their initial state, independently verify result bytes and expected absence conditions, preserve evidence, and remove only explicitly named owned artifacts and empty directories. |

For I1–I8 use distinct, explicit filenames you choose and record before executing; do not use arbitrary variables from untrusted input as output paths. The source files are protected. All new writes are in `results/` or `diagnostics/` except their supplied initialization. For the status matrix use a finite builtin-only experiment where no data is needed, and keep option changes scoped to a disposable subshell. A successful diagnostic-printing command is not proof that the previous command succeeded. For I7, a known missing parent is safer than deliberately changing a real file's permissions. Do not add a stress test, invoke unknown commands, or test truncation against protected data.

Hints, not solutions: draw fd destinations after each redirection operator; isolate changing shell options in parentheses; compare known bytes rather than relying on the last command status; distinguish the skipped command's redirection from a redirection on a whole list. If you cannot explain the result, reproduce the smallest safe example and revisit the relevant lesson. A different, equally safe command sequence is acceptable if it meets the evidence contract. For independent cleanup, derive a named removal list from your own authorized inventory, verify each entry and use `rmdir` for empty directories. Never paste the guided cleanup against the independent fixture. Preserve the exact physical independent path until removal is confirmed. End the dedicated shell only after cleanup or after documenting a retained workspace for authorized recovery.

## 13. Acceptance criteria, mastery and transition

Use the following rubric only after actual completion. Award the full category only when all its specified outcomes and evidence are correct; otherwise record which requirements are missing and remediate. Suggested threshold: 85/100 with all mandatory gates met. A numerical score alone is insufficient.

| Assessment category | Points | Full-credit evidence |
|---|---:|---|
| Admission and safety | 10 | Authorized non-root environment, exact directory and finite fixture, no real data or unsafe writes |
| Standard streams and descriptor reasoning | 20 | Both streams, status 0/7, fd3 and both redirection orders predicted and verified |
| Redirection, append and literal data | 15 | Exact intermediate and final bytes, noclobber refusal, here-document and here-string reasoning |
| Pipeline and failure analysis | 20 | tee duplication/append verified, default and pipefail matrix, component statuses, candidate rejection |
| Conditional execution and negative cases | 15 | Correct decision trace, skipped write proof, failed redirection and preserved state |
| Independent execution and evidence | 15 | All I1–I8 attempted independently, repeatable correct outcomes, reasoning answers and sanitized evidence |
| Preservation and cleanup | 5 | Original input bytes and selected metadata unchanged, exact owned-resource cleanup or documented recovery |
| Total | 100 | |

Mandatory gates: correct authorization and no unsafe action; no protected input altered; both redirection orders explained with actual file evidence; expected and observed statuses distinguished; actual upstream failure detected and candidate rejected; failed prerequisite provably prevents a write; live independent experiment and truthful evidence; cleanup verified. If any applicable live requirement is unavailable, mark pending and complete later in an approved environment. A documented example, score estimate or authoring test is not learner mastery. A safety violation blocks acceptance regardless of score. Review any failure, fix only your authorized fixture or start a new one, and reattempt the failed activity without the solution. Explain why the behavior occurred and reproduce it without the guide before marking the laboratory complete.

After lesson 38, revisit the default/pipefail and failure-masking matrix and explain why strict shell options are not a substitute for explicit validation. This lab contributes stream separation, status capture and conditional gating evidence to the later CLI job-runner project; it does not complete that project or its acceptance criteria. When ready, proceed to [Lab 04 — Environment, PATH and Shell Startup Diagnosis](04-environment-path-and-shell-startup-diagnosis.md). Use the [laboratory navigation guide](README.md) and module [mastery assessment](../mastery-assessment.md) when available. Those files and the subsequent laboratory are separate scheduled deliverables, not implicitly completed by this lab.
