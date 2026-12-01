# 10 — Pipes and Input/Output Redirection

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](09-stdin-stdout-stderr-and-exit-codes.md) · [Next lesson](11-shell-quoting-globbing-and-escaping.md)

> **Safety boundary:** Use only the verified private Case G workspace prepared in Lesson 03. Work as an ordinary nonroot user. Read-only commands may inspect only the supplied trusted fixtures. Write exercises use distinct, explicitly named disposable files in `out/`; all targets must be absent except the explicitly approved append to `out/levels.txt`. Never redirect output into an input file, override noclobber, use unknown executables, inspect real logs, or run examples marked paper-only. Run one step at a time, capture its status when instructed, verify the result, and stop on unexpected behavior.

## 1. Introduction, prerequisites and learning objectives

### 1.1 Why composition matters

Suppose you have eight fictional application log records and need a count of each severity. One program could extract the severity field, another could sort those values, and a third could count consecutive equal values. Instead of manually copying the result of each operation into the next program, the shell can connect their inputs and outputs. This is a **pipeline**. Each program retains a small responsibility and the shell arranges the connections.

A second requirement is to retain a report. Instead of showing a program's result on the terminal, the shell can arrange for that output to go into a named file. It can also read input from a file or keep diagnostics in a separate file. This is **redirection**. The pipe and redirection operators are shell syntax, not ordinary filename arguments.

These mechanisms are powerful precisely because programs do not need to know every other program that will use them. They are also dangerous when the input, destination, ordering, or completion status is misunderstood. A pipeline can print a convincing zero even when its input never existed. A shell can create an empty output file before a program fails. Therefore, engineering correctness means verifying the actual data flow and task outcome, not simply observing that a command ran.

### 1.2 Prerequisites

Recall Modules 02 (bytes and LF), 08 (processes, interprocess communication and signals), 10 (paths, descriptors, file operations, persistence and integrity). Review Lessons 03–05 (safety and filesystem operations), 06–08 (inspection, searching and text processing), and 09 (standard streams and statuses).

Entry diagnostic, closed notes:

1. What do descriptors 0, 1 and 2 conventionally refer to?
2. What does GNU grep return when it finds selected lines, finds none, or cannot read a named file?
3. What is the difference between `sort` and `uniq`?
4. Why is a relative path not meaningful without a working directory?
5. Why must a shell status be captured immediately?
6. What does a hash match demonstrate, and what does it not demonstrate?

Answer: stdin, stdout, stderr; 0, 1, 2 respectively in the ordinary GNU grep cases; ordering versus collapsing adjacent equal lines; the working directory supplies the starting point; subsequent commands change status; a trusted expected hash strongly supports byte equivalence but not provenance, durability or task correctness. Resolve all six before practical work.

### 1.3 Learning outcomes and depth

| Depth | Outcome |
|---|---|
| M | Draw a two-stage pipe and a three-stage pipeline, including each stage's fd 0/1/2 and separate status path. |
| M | Explain finite pipe buffering, concurrent execution, blocking, EOF and backpressure at introductory depth. |
| M | Predict and independently verify every stage of the Case G severity pipeline. |
| M | Use `>`, `>>`, `<`, `2>` and `2>&1` with the exact authorized paths, and predict the effect of redirection order. |
| M | Explain and demonstrate default Bash pipeline status, `pipefail`, and immediate `PIPESTATUS` inspection. |
| M | Detect a masked missing-input error, distinguish it from valid no-match, and reject an invalid report. |
| M | Verify output content and original input preservation, record evidence, and stop on unsafe conditions. |
| A | Explain subshell state, early pipe closure, native command versus PowerShell object pipelines and portability limitations. |
| D | Defer complex scripts, job orchestration, pipe sizing/tuning, process substitution, automated retries, production error handling and durable publication protocols. |

M = independently master; A = awareness/explain; D = defer implementation. This is an introductory operational lesson, not a production shell-scripting course.

## 2. Execution environment, fixtures and safety

### 2.1 Selected environment

The module's reference profile is GNU Bash 5.x on supported Linux with GNU Coreutils, GNU grep, GNU Findutils and procps-ng. The reference versions are Debian GNU/Linux 13, Bash 5.2.37, Coreutils 9.7, grep 3.11, Findutils 4.10.0 and procps-ng 4.0.4. These are version assumptions, not a requirement to install or upgrade. The deterministic text examples assume `LC_ALL=C`, ASCII-compatible UTF-8 input with LF and a final LF, normal Bash behavior, default IFS whitespace and no aliases/functions shadowing the expected commands. `pipefail` is initially off, noclobber on. Check the actual environment locally. Use existing native Linux, authorized WSL 2 Linux filesystem or approved Linux VM; no host mounts, shared/synced/network folders or privilege changes. PowerShell/macOS alternatives are described later; paper traces are acceptable while live Bash access is unavailable, but do not establish live Bash readiness.

Use the same Case G root created in Lesson 03. Do not recreate or overwrite original fixtures. If that case is unavailable or contaminated, prepare a fresh G root using Lesson 03's exact reviewed recipe. The separate I, P and M cases are reserved for the later lab, project and mastery work.

### 2.2 Exact fixture and schema

`ROOT` is a display label for the physical root recorded in your shell variable, not a literal directory name to type. The input tree is:

```text
ROOT/
├── data/
│   ├── .note
│   ├── labels.txt
│   ├── name with space.txt
│   ├── note.txt
│   └── numbers.txt
├── logs/events.log
├── out/                  (initially empty for this lesson)
├── scratch/              (only verified disposable lesson objects, if any)
└── scripts/report.sh     (text only; do not run here)
```

The canonical `logs/events.log` is exactly eight lines:

```text
09:00|INFO|api|200|12
09:01|ERROR|worker|503|80
09:02|WARN|api|429|25
09:03|INFO|db|200|8
09:04|ERROR|api|500|45
09:05|INFO|worker|200|15
09:06|ERROR|worker|502|60
09:07|WARN|db|429|30
```

Every row has five fields separated by literal ASCII `|`: time (HH:MM), severity, service, illustrative status code and integer latency in milliseconds. There is no header, quoting, embedded delimiter within a field, multiline record or secret. Severity `ERROR` is the defined criterion, not every code above a threshold. The file is 185 bytes including eight LF bytes. The auxiliary labels are `api`, `worker`, `api`, `db`, `db` on five LF-terminated lines; numbers are `2`, `10`, `2`, `1` on four LF-terminated lines. Inspect the schema before treating it as a simple delimiter-separated format. This is not a general CSV parser or production log tool.

| Input | Expected bytes | SHA-256 of exact supplied bytes |
|---|---:|---|
| `logs/events.log` | 185 | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |
| `data/numbers.txt` | 9 | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | 21 | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `f0715328188f839fbc1c1435e327e1ce4e7d629d11ca5a03f76bba1016c0eddd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

Total original logical bytes = 662. Hashes identify expected fixture content, not permissions or origin. Reading can affect cache/access metadata even if no content changes.

### 2.3 Non-negotiable operating contract

- Only work inside the approved ordinary-user private root. A folder is not OS-enforced isolation. No symlinks/junctions, host-mounted folders, other users, real logs, system files, secret data or system configuration changes. No elevation, recursive/forced removal, wildcard deletion, arbitrary downloads or unknown executables.
- Workspace budget: at most 64 files, each at most 16 KiB, total at most 2 MiB logical data, maximum three directory levels per search and 20 lines per preview. At least 100 MiB available space before creating fixtures. These are educational limits, not kernel-enforced resource quotas. Stop foreground observation at 10 seconds, a pager at 30 seconds, and never create unbounded jobs. No pager or background job needed here. Known tiny inputs only.
- Confirm effective UID is not 0, physical cwd equals recorded root, command resolution and versions are expected, each parent is correct, owned and nonlink, and every source is an exact trusted regular file within scope. Confirm new destinations are absent, including dangling symbolic links. Verify output sizes and expected contents. Never use an input path as an output.
- `set -o noclobber` is a secondary guard, not an isolation or race-proof authorization mechanism. Do not bypass it. `>>` is allowed only for the explicitly designated existing teaching report after content inspection. Reject unexpected existing destinations instead of attempting overwrite or changing permissions.
- No raw process lists, full environment dumps, history dumps, private paths or actual secrets in notes. Preserve redacted diagnostics and status. Stop on unexpected errors; use authorized read-only diagnosis and never blindly retry with elevation.

### 2.4 Preflight (R/S)

Effect labels: R = read-only inspection; S = session-local state; W = named workspace write; P = bounded owned process action. Pipes involving known finite read-only sources are R, including the expected missing-input demonstrations; explicit file output is W. A subshell's option change is S. Paper examples are not execution instructions.

Run each line separately in the existing teaching shell. Do not paste entire sections or run this from an important session. First inspect privately:

```bash
id -u
pwd -P
printf '%s\n' "$ROOT"
```

`id -u` reports effective numeric UID. `pwd -P` resolves physical path. `printf` prints the already-recorded root; do not type a new guess or share the absolute path. Stop if UID is 0, root is empty or cwd differs. Confirm parent and root are still approved and owned. Check command identities with `type` and installed versions with supported local help. The following reports specific shell options without printing an entire environment:

```bash
set -o
```

Inspect only relevant option rows privately: `noclobber on`, `pipefail off`, `errexit off`, `nounset off` for the teaching demonstrations. If inherited options conflict, stop and return to the approved Lesson 03 teaching environment; do not alter someone else's shell or disable safety controls. The intentional failures require a shell that remains available to report status. Do not enable `set -e` for this lesson. Review `LC_ALL=C` and command identity. Verify all five subdirectories and seven inputs (including hidden note), absence of links and exact expected bytes before use. The listing below is bounded to specified objects; redact ownership/path data in shared evidence.

```bash
ls -ld -- . data logs out scratch scripts
ls -ld -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

Ensure each directory is a real directory and each named file is a regular file; check ownership, file sizes and intended root. No paths outside it. Inspect `out` and confirm every required output path is absent. Do not follow any link. Check capacity using the existing Lesson 03 procedure, not a broad scan. Before any write repeat these relevant checks; this list is not a one-time permission grant.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

Compare all seven hashes against the ledger. If hashing is unavailable, use the supplied exact data/manual comparison and mark strong byte verification U until it can be performed. No package installation required. Do not claim live observations from supplied examples.

## 3. Pipes: how processes exchange data

### 3.1 The smallest conceptual pipe

A pipe is an operating-system IPC (interprocess communication) facility. It has a write end and a read end. In the ordinary Unix byte-stream model, bytes written to one end become available at the other. It is not a persistent file containing the complete intermediate result, and the OS does not interpret those bytes as log records or JSON objects. The receiving program decides how to interpret the sequence.

The shell operator `|` requests that the left command's stdout be connected to the right command's stdin. The shell creates the pipe, arranges the appropriate descriptor references for the execution contexts, closes unneeded references and executes the stages. In the ordinary foreground Bash case it waits for completion of all stages. The actual details differ for builtins, subshells, optimization and other shells.

```text
                         PIPE (kernel-managed byte buffer)
                       write end                  read end
                        ┌────────────────────────────┐
source -> [ stage A ] --┤ bytes in order             ├--> [ stage B ] -> result
           fd 1         └────────────────────────────┘     fd 0         fd 1
           fd 2 -> terminal                                fd 2 -> terminal

           stage A completion ----> shell <---- stage B completion
```

The usual stderr destination remains inherited, often the terminal. It is not silently included in the pipe. A pipe carries data, not an exit status. The shell obtains completion information separately. Descriptor numbers are process-local: fd 1 in A and fd 0 in B can refer to different ends of the same pipe. Some programs intentionally read a filename argument rather than stdin; connecting a pipe does not guarantee they will read it.

### 3.2 Internal mechanisms: concurrency, buffering and EOF

At a simplified implementation level the shell establishes the endpoints using kernel interfaces; new execution contexts inherit descriptors and arrange the pipe endpoints as their standard streams (similar in effect to descriptor duplication). Unused ends are closed. The kernel schedules the participating processes; a foreground pipeline does not imply that the first command finishes before the second starts.

A pipe has finite capacity. Imagine a teaching buffer with capacity four bytes (not a real measured Linux pipe size). A writer produces A, B, C, D; if the reader has not consumed anything, the illustrative buffer is full. A blocking write of additional bytes may wait until space is available. Once the reader consumes A and B, space becomes available. If the buffer is empty and writers remain open, a blocking read can wait for data. If all write-end references are closed and buffered bytes are consumed, the reader sees end-of-file (EOF). An empty buffer alone is not EOF.

```text
Illustrative capacity: 4 bytes, not an OS configuration

writer -> [ A B C D ] -> reader     full: writer may wait
writer -> [ C D _ _ ] -> reader     space freed by reader
writer -> [ _ _ _ _ ] -> reader     no data: reader may wait
all write ends closed + drained     read returns EOF
```

Backpressure is the effect of a slow consumer limiting progress of an upstream producer through the bounded connection. User-space buffering can add latency: a program might accumulate output before writing it, and `sort` may need to collect input before producing sorted output. Streaming does not imply constant memory for every stage, immediate display, guaranteed parallel speedup, or a specific pipe capacity. Scheduling, computation, file I/O and buffering influence throughput. Actual Linux pipe capacity and write atomicity limits vary; do not tune them here. If all read ends are closed, a later writer may receive SIGPIPE or an EPIPE error depending on signal handling; an intentional early consumer exit can therefore produce a nonzero upstream status. This is awareness only, not an exercise to force signals or exhaust buffers.

### 3.3 A pipe is not a command argument or a literal separator

Compare the shell operator between commands with the quoted delimiter given to `cut`:

```text
cut -d '|' -f 2 -- logs/events.log | sort
       ^                             ^
       quoted literal argument       unquoted shell operator
```

The first vertical bar is the data delimiter and is passed as one character to `cut`. The second tells Bash to arrange two connected stages. If the delimiter were not quoted, the shell could interpret it as syntax. The detailed parsing/expansion rules belong to Lesson 11. For now, preserve the supplied quotes and exact argument boundaries.

### 3.4 Simple two-stage practice (R)

Start at the verified root. Predict the first two records of the log. This finite pipeline reads a named trusted file, selects two lines, then counts their newline bytes:

```bash
head -n 2 -- logs/events.log | wc -l
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

Expected [C/S]: first output `2`; status line `pipeline=0 stages=0 0`. `head` selects the first two lines; `wc -l` counts LF bytes arriving via stdin. No file is created. The status inspection is explained in Section 5; enter it immediately after the pipeline, without another command in between. In this case two newline-terminated records produce two newline bytes. It would not count an unterminated last line as a newline.

Second example, prediction: three lines contain the exact `|ERROR|` marker. Validate the source format and run:

```bash
grep -F -- '|ERROR|' logs/events.log | wc -l
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

Expected `3` and `pipeline=0 stages=0 0`. `-F` searches literal text, and `--` terminates options for these GNU utilities. `wc` reads stdin because no file operand is given. Compare the three original records manually. An output count alone is not evidence that `grep` completed successfully.

## 4. Building and validating a multistage pipeline

### 4.1 Manual independent calculation

Before using the shell, number each Case G record and tally its severity. This is independent of the pipeline and will be the reference check.

| Line | Severity | Service |
|---:|---|---|
| 1 | INFO | api |
| 2 | ERROR | worker |
| 3 | WARN | api |
| 4 | INFO | db |
| 5 | ERROR | api |
| 6 | INFO | worker |
| 7 | ERROR | worker |
| 8 | WARN | db |

INFO occurs at 1, 4, 6; ERROR at 2, 5, 7; WARN at 3, 8. Counts: 3, 3, 2; sum = 8. This independently calculated invariant checks the aggregate total, but also compare each category: a report totaling 8 with incorrect categories is still wrong.

### 4.2 Stage 1 — extract the second field (R)

```bash
cut -d '|' -f 2 -- logs/events.log
printf 'stage=%s\n' "$?"
```

Expected [C/S]:

```text
INFO
ERROR
WARN
INFO
ERROR
INFO
ERROR
WARN
stage=0
```

`cut` reads the specified file, `-d` selects the one-byte delimiter, `-f 2` selects the second field, and the quoted bar is literal. A malformed row without a delimiter is not automatically rejected by plain `cut`; the known schema was checked first. Eight fields result. Compare each with the manual table. The final line is printed by the status inspection command, not by `cut`.

### 4.3 Stage 2 — group equal severities by sorting (R)

```bash
cut -d '|' -f 2 -- logs/events.log | sort
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

Expected [C/S]:

```text
ERROR
ERROR
ERROR
INFO
INFO
INFO
WARN
WARN
pipeline=0 stages=0 0
```

Under the C locale these ASCII values sort lexically. This changes order, not record multiplicity. `sort` consumes extracted values from stdin, not the original entire log. If you were interested in chronology instead, sorting could discard an important relationship; here the goal is frequency aggregation.

### 4.4 Stage 3 — count adjacent equal values (R)

```bash
cut -d '|' -f 2 -- logs/events.log | sort | uniq -c
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

Expected [C/S] in the GNU reference profile (leading count padding is formatting):

```text
      3 ERROR
      3 INFO
      2 WARN
pipeline=0 stages=0 0 0
```

`uniq -c` counts each consecutive group of equal lines, which is why sorting is required for these nonadjacent repeated values. The result has three rows, not eight rows. The sum of the counts is 8, not 3. Check the exact category/count pairs and all stage statuses. Never deduplicate actual event records merely because they look identical; frequency counting deliberately preserves multiplicity until aggregation.

```text
logs/events.log (8 records, 185 bytes)
        │ named input
        ▼
      cut -d '|' -f 2  ─── fd2 ──> terminal
        │ 8 severity values via pipe
        ▼
      sort             ─── fd2 ──> terminal
        │ 8 reordered values via pipe
        ▼
      uniq -c          ─── fd2 ──> terminal
        │ 3 count/category rows
        ▼
      stdout (normally terminal, or explicitly chosen output file)

      shell obtains separate completion status for each stage
```

Observe that each step above reruns the bounded known source, not an unverified saved intermediate. In larger workflows repeating stages costs resources; saving intermediate evidence may assist debugging but requires deliberate storage and privacy controls. Do not introduce intermediate output files here merely to imitate a production system.

## 5. Pipeline status and masked failure

### 5.1 Bash's aggregate status

Recall Lesson 09: `$?` describes the status of the most recent foreground pipeline or command as represented by the shell. In Bash with `pipefail` disabled, the status of an ordinary pipeline is the last command's status. If every stage succeeds, this is fine. If a preceding stage fails but the last stage succeeds, the aggregate can be zero.

`PIPESTATUS` is a Bash array containing the statuses of commands in the most recently executed foreground pipeline (including a one-command pipeline). Array details and scripting are deferred. In the given context with default IFS, `"${PIPESTATUS[*]}"` expands its values into one space-separated string. `$?` and this expression must be expanded in the same immediate observation, before another command replaces them. For example, the status-reporting `printf` below is safe and does not write files:

```text
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

The first `%s` is the aggregate status; the second `%s` is the sequence of stage statuses in left-to-right order. `\n` generates LF. The double quotes preserve each substitution as one argument. Do not first print `$?` and then inspect `PIPESTATUS`: the first print itself updates the status information. Likewise, a separate assignment to save one value replaces the other status context. The reporting line has its own status; it is not the status of the pipeline after the reporting command has run. Write down the emitted pair in your journal.

### 5.2 Expected missing-input demonstration (R)

Precondition: `logs/missing.log` does not exist, including as a dangling link; confirm by inspecting the known `logs/` directory without adding a file. Verify `pipefail` is off before the experiment. The missing path is deliberately named in the roadmap and is not a request to repair a system or create a log.

```bash
grep -F -- '|ERROR|' logs/missing.log | wc -l
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

Expected [C/S] for GNU grep and Bash: `wc` prints `0` to stdout; grep emits a missing-file diagnostic to stderr; immediate status line is `pipeline=0 stages=2 0`. The diagnostic wording and relative display order on the terminal may vary. `wc` reads an empty pipe and successfully counts zero newline bytes. It cannot tell from stdin alone why the stream was empty. `grep` did not examine the desired records because the input was missing. Reject the output as a report about error frequency.

```text
missing input -> grep [status 2] -> empty byte stream -> wc [status 0]
                   │                                      │
                   └─ stderr diagnostic                   └─ stdout: 0
                       default aggregate status: 0
                       verified task outcome: FAILED
```

### 5.3 `pipefail`: preserve failure information at aggregate level (R/S)

Bash's `set -o pipefail` makes the aggregate status of a pipeline equal to the status of the rightmost failing stage, or zero when all stages return zero. It does not stop stages from running, guarantee cancellation, validate output content, undo created files or eliminate the need to read diagnostics. Different shells support different options; use this only in the specified Bash environment. Use a subshell here so the parent teaching shell keeps its default option setting.

```bash
( set -o pipefail; grep -F -- '|ERROR|' logs/missing.log | wc -l; printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}" )
```

Parentheses create a subshell execution environment; the semicolons separate sequential commands within it. `set` changes the option there, not persistently or in the parent. This is one prewritten bounded teaching example; do not generalize to arbitrary code. The `printf` is immediately after the pipeline within the subshell. Expected: count `0`, missing-file diagnostic on stderr, line `pipeline=2 stages=2 0`. The subshell itself finishes with the final `printf` status (normally 0); do not confuse an outer `$?` with the printed inner pipeline result. Confirm `pipefail` remains off in the parent with the option inspection in Section 2, after recording the inner result.

| Stage statuses (paper reasoning) | Default aggregate | With pipefail | Reasoning |
|---|---:|---:|---|
| `0 0 0` | 0 | 0 | All stages successful under their contracts. |
| `2 0` | 0 | 2 | Earlier error hidden by final success in default mode. |
| `1 0` | 0 | 1 | Earlier nonzero may mean expected no match. |
| `2 1 0` | 0 | 1 | Rightmost nonzero, not greatest number or first failure. |
| `0 2` | 2 | 2 | Final stage fails. |

### 5.4 Valid empty selection is not missing input (R)

```bash
grep -F -- 'ABSENT_TOKEN' logs/events.log | wc -l
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

Expected stdout count `0`, no grep diagnostic, `pipeline=0 stages=1 0`. The valid file was searched successfully in the sense of performing the search, but the specific grep convention uses 1 for no selected lines. Contrast the previous `2 0` case. With pipefail enabled this valid no-match would produce aggregate 1. This is why a nonzero aggregate requires interpreting the command's contract, not blindly categorizing all nonzero statuses as the same kind of error. Some programs can emit partial output and then fail; reject incomplete results unless your task explicitly defines and validates partial data.

## 6. Redirection: changing the destination or source of a descriptor

### 6.1 Fundamental model

A pipeline wires commands together. A redirection changes which resource a descriptor refers to. The shell interprets the operators and opens/duplicates the resources as required before executing the applicable command. The command may not know whether its stdout is a terminal, a file or a pipe, except when it explicitly inspects that context. For a builtin the shell arranges equivalent I/O for the command. Some applications behave differently depending on terminal detection (for example buffering or formatting). Redirection can affect file contents even when the command ultimately fails.

| Bash operator | Default descriptor | Effect | Live boundary |
|---|---:|---|---|
| `< file` | 0 | Open existing file for reading as stdin. | Known trusted fixture or verified report only. |
| `> file` | 1 | Open/create output; ordinarily truncate existing regular file if allowed. | New exact output only, noclobber on. |
| `>> file` | 1 | Open for appending (may create if absent). | Only approved existing `out/levels.txt` here. |
| `2> file` | 2 | Route stderr into named output. | New exact diagnostic file only. |
| `2>&1` | 2 | Duplicate the current fd 1 destination onto fd 2. | Only supplied order examples. |
| `>&2` | 1 | Duplicate current fd 2 destination onto fd 1. | Only supplied diagnostic `printf`. |

The symbols in the first column are syntax diagrams, not commands. The number immediately adjacent to a redirection operator denotes the descriptor. `2> file` and `2 > file` are not equivalent: with the latter, the `2` is a command word/argument and the redirection defaults to stdout. The ampersand in `2>&1` identifies descriptor duplication rather than a filename `1`; this is not an arithmetic or Boolean operation. The order of operator application matters.

### 6.2 Safe write preflight before EACH W command

For the remainder of the lesson the exact targets are `out/levels.txt`, `out/missing.stdout`, `out/missing.stderr`, `out/combined.txt`, `out/data-only.txt`, and the independent practice file `out/services-lesson10.txt`. No other output paths. All must be absent initially. Check `pwd -P` against the recorded root again, check exact parent directory `out` with `ls -ld -- out` and inspect its listing with `ls -la -- out`. Verify parent ownership, type, no links, budget, input identity and absence of all targets of the particular command, including dangling links. If there is any unexpected file or uncertainty, stop; do not delete or overwrite to make the lesson pass. Use a fresh G root prepared according to Lesson 03 if necessary. No interactive confirmation is implied by `>` or `>>`. For the sole append, the target must instead exist, be owned regular nonlink, and contain exactly the verified three-row report from Section 7. Verify not an input and not a hard-link alias to a protected input (expected link count one for this fixture/output). Recheck after the command. If unexpected links, stop. Keep the workspace private: a manual check is not a defense against concurrent adversarial path substitution. Do not use this educational workflow on an uncontrolled directory.

When the shell opens an output file it may create an empty file before the program reads its input. If noclobber is disabled, an existing regular file can be truncated even if the eventual program fails. With noclobber enabled, Bash normally refuses `>` to an existing regular file, but the option is not a universal guard across object types or commands. It does not stop a program from modifying a file itself, nor prevent the permitted `>>` append. Never override the guard. A zero-byte output file may be a legitimate result, a failure artifact or a partially completed operation. Verify the command statuses and content.

## 7. Guided redirection workflow

### 7.1 Save the verified severity report (W)

Perform the full Section 6.2 write preflight, confirming `out/levels.txt` does not exist. The source is unchanged `logs/events.log`. The count was independently computed in Section 4. Execute and immediately inspect:

```bash
cut -d '|' -f 2 -- logs/events.log | sort | uniq -c > out/levels.txt
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

The last stage's fd 1 goes to the new file. Its stdout should not appear as report rows on the terminal; the separate status line should read `pipeline=0 stages=0 0`. Each stage's stderr remains inherited. If any status differs, stop, label the report unverified, inspect the cause read-only and do not append or publish. A later stage can succeed with missing earlier data. Creation of the output does not establish success.

```text
cut -> pipe -> sort -> pipe -> uniq -c --fd1--> out/levels.txt
  \fd2           \fd2             \fd2-------> inherited diagnostics
```

After verifying the new regular owned nonlink file and its size, inspect it:

```bash
cat -- out/levels.txt
wc -l < out/levels.txt
```

Expected [C/S]: the three count/category rows from Section 4, and `3`. `<` connects stdin of `wc` to the report; no filename argument to `wc`, so the normal count lacks the filename suffix. `cat` reads by filename operand. These are different ways of delivering input, not two copies of the data. Each line is an aggregate row. In the GNU reference format, `uniq -c` uses leading spaces before the count; the exact count/category pairs matter, not alignment. Compare against all three independent counts and the total of 8 records. Record this as a verified local teaching report, not production evidence.

### 7.2 Append an explicitly approved annotation (W)

This demonstration intentionally changes the report format. Before writing, inspect the same owned `out/levels.txt` again: exactly the three rows, no links, link count one, adequate capacity and no other content. Stop if already annotated or any check fails. The annotation is not a severity record. Do not append it to a canonical project deliverable.

```bash
printf '%s\n' 'reviewed' >> out/levels.txt
printf 'append rc=%s\n' "$?"
```

Expected status 0; original three rows retained and `reviewed` followed by LF appended. `>>` opens the output for append rather than replacement; if a file were missing it could create it, which is why the existence and content checks matter. The command does not automatically prevent repeating the annotation. Run it once only. Validate by reading the exact known file and counting:

```bash
cat -- out/levels.txt
wc -l < out/levels.txt
```

Expected [C/S]:

```text
      3 ERROR
      3 INFO
      2 WARN
reviewed
4
```

The last `4` is printed by `wc`, not stored in the report. The report now has four LF bytes/lines, three aggregate data rows and one annotation. Do not treat four as a count of distinct severity categories. `reviewed` adds exactly nine bytes (eight ASCII letters plus LF). In a later project create a fresh clean report under its own prescribed path and put evidence or annotations separately. No repeated append or overwrite here.

### 7.3 Separate stdout and stderr for the deliberately missing input (W)

Repeat Section 6.2 for BOTH fresh outputs `out/missing.stdout` and `out/missing.stderr`; neither may exist or be a link. Confirm the known missing sample path `logs/missing.log` is still absent, and no actual input needs repair. The error is deliberate and bounded. Do not substitute another missing path or personal log.

```bash
grep -F -- '|ERROR|' logs/missing.log > out/missing.stdout 2> out/missing.stderr
printf 'missing rc=%s\n' "$?"
```

Expected printed status `missing rc=2` in GNU grep; no normal result or diagnostic goes to the terminal from grep because both descriptors are redirected to separate files. Shell errors (for example inability to set up redirection) may differ; stop if any redirection fails. The status-printing command still uses the terminal as its normal inherited stdout. After checking both output objects' type, ownership, path and size, inspect:

```bash
wc -c < out/missing.stdout
wc -c < out/missing.stderr
cat -- out/missing.stderr
```

Expected zero bytes in stdout file; nonzero bytes in stderr file with a missing-file diagnostic (wording and length may vary). The first count is expected 0; do not assert a universal diagnostic byte count. Read only this supplied relative-path diagnostic; redact actual private details if any. No real log output is involved. This is direct evidence that creating a file does not guarantee that the command produced useful data. Do not treat the empty file as a successful no-match report.

### 7.4 Input redirection without a pipe (R)

```bash
wc -l < logs/events.log
printf 'rc=%s\n' "$?"
```

Expected `8`, `rc=0`. Bash opens the input and connects it to fd 0 of `wc`; `wc` reads until EOF. The path is a redirection operand handled by the shell, not a file argument sent to `wc`. Compare `wc -l logs/events.log`, which reads a named file and commonly prints the name with the count. Both can count the same LF bytes but the display and responsibility for opening the file differ. If input redirection fails, the shell may not execute the intended program at all. Never use an uncontrolled device or terminal stream for this exercise.

## 8. Descriptor duplication and left-to-right order

### 8.1 What duplication means

Think of a descriptor as a numbered reference to an open I/O resource. Duplicating fd 1 onto fd 2 makes fd 2 refer to the destination that fd 1 refers to at that moment. It is not a rule that says fd 2 must follow all future changes to fd 1. In the normal terminal session let T1 = original stdout destination and T2 = original stderr destination; both may display in the same window but are distinct references. F = a newly opened output file.

```text
Initial mapping:
 fd 1 ──> T1 (inherited stdout)
 fd 2 ──> T2 (inherited stderr)

After > F:
 fd 1 ──> F
 fd 2 ──> T2

After subsequent 2>&1:
 fd 1 ──> F
 fd 2 ──> F
```

The shell applies redirections from left to right. In a pipeline, the ordinary pipe connection is arranged before command-specific redirections, so a stage's explicit redirection can change its input or output and leave the next stage with no data. This is a useful paper reasoning point, not a reason to experiment with unexpected destinations. The detailed shell grammar belongs later.

### 8.2 Order A — combine both outputs in one file (W)

First predict mapping on paper. Verify fresh `out/combined.txt` and all Section 6.2 conditions. Run this exact known, finite compound command:

```bash
( printf '%s\n' 'DATA'; printf '%s\n' 'DIAG' >&2 ) > out/combined.txt 2>&1
printf 'combined rc=%s\n' "$?"
```

Parentheses group both commands in a subshell; `;` separates them. First `printf` emits DATA to its normal stdout. The second `printf` uses `>&2` (equivalent in this context to `1>&2`) so its output goes to the group's current stderr destination. The outer `>` opens the fresh file and sets fd 1, then `2>&1` duplicates that file reference into fd 2. Both messages therefore enter the file. In this particular sequential group with simple `printf` commands the output order is DATA then DIAG. Concurrent writers or buffered programs may interleave or reorder observations; do not infer a universal chronological merge guarantee. The group status is the final command's status, so inspect content too. Expected status 0. Verify file identity, size and read it:

```bash
cat -- out/combined.txt
```

Expected [C/S]:

```text
DATA
DIAG
```

Ten bytes total: `(4+1)+(4+1)=10` ASCII bytes including LF. Neither message should appear on original stdout during the group; the subsequent status print and `cat` naturally do.

### 8.3 Order B — redirect only data, diagnostics to original stdout (W)

First predict mapping. Verify distinct fresh `out/data-only.txt`; never reuse the previous output. Same group, reversed outer redirection order:

```bash
( printf '%s\n' 'DATA'; printf '%s\n' 'DIAG' >&2 ) 2>&1 > out/data-only.txt
printf 'data-only rc=%s\n' "$?"
```

Initially fd 2 duplicates fd 1's original destination T1. Then `>` changes fd 1 to the new file. fd 2 still refers to T1, not the new file. During the group, DIAG goes to the original stdout (normally terminal), while DATA goes into the file. Expected status 0. Verify file identity, size and read:

```bash
cat -- out/data-only.txt
```

Expected [C/S]:

```text
DATA
```

Five bytes including LF. The phrase 'original stdout' is deliberate: if the outer shell were already redirecting stdout, DIAG would go to that inherited destination, not necessarily a physical screen and not the original fd 2 destination.

| Step | Order A (`> F 2>&1`) fd1/fd2 | Order B (`2>&1 > F`) fd1/fd2 |
|---|---|---|
| Start | T1 / T2 | T1 / T2 |
| First redirection | F / T2 | T1 / T1 |
| Second redirection | F / F | F / T1 |
| DATA destination | F | F |
| DIAG destination | F | T1 |

Draw your own arrows independently, then compare. Do not use merged streams when the next stage expects only clean structured data. An error string mixed with records can corrupt counts or parsing even if all bytes are captured.

### 8.4 Dangerous scenarios — paper only, NEVER execute

A diagram of input-as-output illustrates the loss mechanism without supplying a runnable destructive exercise:

```text
same protected file chosen as input AND output
     -> shell opens output (possible truncation before command starts)
     -> program reads truncated file instead of original bytes
     -> plausible empty result; original data may already be lost
```

A different failure occurs if stdout is accidentally redirected to the name of a directory, symlink, existing output or an unrelated important file. The shell may refuse the open, follow a path, or change an object depending on permissions/type/settings. No experiment is needed to demonstrate this risk. Correct approach: distinct new output, exact parent and filename verification, private trusted directory, no overwrite, check command statuses, confirm content. Do not disable noclobber, redirect to devices, hide diagnostic output, or reuse a protected input path. A safe pipeline is not made safe merely by placing quotes around an unsafe destination.

## 9. Independent practice — predict, execute and verify

Complete the tasks without looking at answer cards. Use the same approved G fixture and new exact names only. Paper-only tasks are not execution instructions. Record expected outputs before every live task, and verify actual streams and status. If an environment is unavailable, do the paper version and mark live evidence U. Never fabricate observations.

### Task I1 — Two-stage numeric ordering (R)

Use `sort -n` on `data/numbers.txt` and pipe into `wc -l`. Predict the sorted sequence first (verify it independently using the standalone sort), the final count, aggregate and two stage statuses. Explain why final count does not prove correct order. All inputs are finite, unchanged and trusted.

### Task I2 — Independent service frequencies (R, then W)

Use `cut -d '|' -f 3` on the known log to select service, then sort, then count adjacent groups. Verify each stage independently, predict three category counts and total 8, and capture statuses immediately after each pipeline. Once the read-only result is verified, perform Section 6.2 preflight for the one new name `out/services-lesson10.txt` and save the clean three-row report. Do not append or alter any other output. Verify report identity, bytes, line count and content. This is an extra formative teaching output, not a change to the project acceptance criteria or canonical data.

### Task I3 — Valid empty versus missing (R)

On the verified log, select literal `ABSENT_TOKEN` and count the result. Compare with the deliberate missing-path pipeline from Section 5.2. Predict both statuses separately and identify which report is invalid and why. No output files for this exercise. Confirm missing path remains absent; stop after expected diagnostic and interpretation.

### Task I4 — Descriptor map and overwrite risk (paper)

Given initial fd1 -> T1, fd2 -> T2, draw intermediate mappings for both orders in Section 8 and state output file contents, original stdout and diagnostics. Explain why a future reassignment of fd1 does not move fd2. Describe why output can be empty after a failed command, why the shell can truncate an input before reading it and why noclobber is secondary protection.

### Task I5 — Per-stage status reasoning (paper)

For stages `0 2 0`, `1 0`, `2 1 0`, and `0 0 0`, derive default and pipefail aggregate. Explain why a count alone cannot distinguish failures. Explain why recording `$?` and `PIPESTATUS` in two successive print commands is unreliable. No artificial failure executables or signal tests are required.

### Task I6 — Original integrity and output inventory (R)

Compare all seven input hashes with Section 2 and the initial observed ledger. Inspect only the named outputs produced in this lesson and compare to Section 10. Note whether optional scratch files from earlier lessons remain; do not delete them in this task. Confirm no original content was overwritten, no new objects outside approved outputs were created by these exercises, and no changes to persistent settings were made. Hash equality verifies input bytes but not all metadata. Do not claim to have audited the entire operating system.

### Answer cards (open after prediction)

I1: sorted numeric lines `1`, `2`, `2`, `10`; four LF bytes in that line-oriented output, aggregate 0 and stage statuses `0 0`. The count cannot certify ordering. Reference commands, one action at a time:

```bash
sort -n -- data/numbers.txt
sort -n -- data/numbers.txt | wc -l
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

I2: extracted order `api`, `worker`, `api`, `db`, `api`, `worker`, `worker`, `db`; sorted `api api api db db worker worker worker`; groups `api:3`, `db:2`, `worker:3`. All intermediate stages should be successful. Sum = 8. Execute separately and validate each result:

```bash
cut -d '|' -f 3 -- logs/events.log
printf 'stage=%s\n' "$?"
cut -d '|' -f 3 -- logs/events.log | sort
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
cut -d '|' -f 3 -- logs/events.log | sort | uniq -c
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

Only after successful checks and fresh write preflight, run:

```bash
cut -d '|' -f 3 -- logs/events.log | sort | uniq -c > out/services-lesson10.txt
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

Verify exact new file identity and all statuses before inspecting it:

```bash
cat -- out/services-lesson10.txt
wc -l < out/services-lesson10.txt
```

Expected three rows with counts 3, 2, 3; final `wc` prints 3. I3: both counts are 0 but valid empty selection has stages `1 0`, missing file `2 0` plus diagnostic. Default aggregate 0 for both. A valid search with no selected rows is an acceptable task outcome if it answers the intended question; missing input is not. I4: see the table in Section 8. Both outputs combined in A, only DATA in B with DIAG going to T1. Input-as-output can destroy input before reading; noclobber does not enforce all file safety. I5: default/pipefail pairs 0/2, 0/1, 0/1, 0/0. Both status expressions must be captured in one immediate action; the first reporting command would otherwise replace the context. I6: original seven hashes match the ledger and only named outputs have been added; compare actual results, not just expected answers.

## 10. Result inventory, troubleshooting and evidence

### 10.1 Expected workspace state after successful exercises

```text
ROOT/
├── data/                     (all five original inputs unchanged)
├── logs/events.log           (original unchanged; no missing.log)
├── out/
│   ├── levels.txt            (three counts + reviewed annotation)
│   ├── missing.stdout        (empty by design)
│   ├── missing.stderr        (expected diagnostic)
│   ├── combined.txt          (DATA then DIAG)
│   ├── data-only.txt         (DATA only)
│   └── services-lesson10.txt  (optional completed independent exercise)
├── scratch/                  (prior approved objects only, if any)
└── scripts/report.sh         (unchanged, not executed)
```

| Output | Expected contents / invariant |
|---|---|
| `levels.txt` | ERROR 3, INFO 3, WARN 2 represented as count-first rows, plus one `reviewed` line; four LF. |
| `missing.stdout` | Zero bytes, not a valid report. |
| `missing.stderr` | Nonempty expected relative-path diagnostic. |
| `combined.txt` | `DATA` LF `DIAG` LF, ten bytes. |
| `data-only.txt` | `DATA` LF, five bytes. |
| `services-lesson10.txt` | api 3, db 2, worker 3 represented as count-first rows; three LF. |

Leave the known teaching outputs as evidence until later approved cleanup. Do not use them as the clean project deliverable, and do not add them to the curriculum directory. For repeated exercises, use a fresh approved root, not recursive deletion. When ready for final workspace cleanup, follow Lesson 03/05 exact-target or approved GUI-trash procedure. A failure artifact is not an invitation to delete arbitrary files. Any future exercise that requires a clean G case must use a fresh verified G root or the explicitly approved cleanup procedure, not reuse annotated results as canonical data.

### 10.2 Troubleshooting decision table

| Observation | Possible explanation | Safe next action |
|---|---|---|
| Count zero and aggregate 0 | Valid empty selection or hidden earlier failure | Check immediate per-stage statuses, stderr, exact input and pattern. |
| Count differs from manual tally | Wrong input, schema, locale, field or missing stage | Verify original hashes and inspect each stage independently. |
| Output file exists but empty | Command failure, valid empty result or redirection created it first | Record statuses; inspect exact file and diagnostic; do not overwrite. |
| `>` rejected | Existing target, permissions, path or noclobber | Stop and inspect; choose fresh approved root, never override. |
| `>>` has extra repeated annotation | Command repeated or prior content was not checked | Mark teaching output invalid, stop; no blind retry. |
| Diagnostic appears on terminal in order B | fd2 points to inherited stdout | Trace descriptor destinations; expected here. |
| A later stage waits unexpectedly | Missing finite input, buffering or a blocked producer/consumer | Stop owned foreground work at the time limit; inspect scope/help, no force kill. |
| `PIPESTATUS` has one entry unexpectedly | Intervening command reset context | Repeat only a safe read-only pipeline with immediate combined inspection. |
| `pipefail` changes aggregate for no-match | grep's contract returns 1 | Interpret stage semantics; no automatic blanket failure rule. |
| Command syntax looks correct but output corrupt | Merged diagnostics, bad schema or wrong destination | Stop, separate data and diagnostics and compare expected content. |
| Missing command or unsupported flag | Utility implementation/version differs | Check identity and documented local help; fallback, not install. |

Diagnostic sequence: stop new writes; confirm authorization and physical scope; identify tool and version; capture known status if still available (otherwise mark U); examine expected diagnostic and fixture integrity; isolate one safe read-only stage; compare with the manual result; decide whether the task succeeded. Do not hide errors to make a report look clean. If an unexpected operation is ongoing, interrupt only the owned foreground command when appropriate and seek authorized support if it does not stop. Do not use elevated privileges.

### 10.3 Learning journal

Use the existing `learning-notes.md` Lesson 10 record. Evidence categories: O = actual learner observation, D = documentation-supported, C = calculated/manual expected, S = supplied synthetic data/trace, V = independently tested reference behavior (not learner observation), I = inference, U = unavailable. R/S/W/P effect labels are separate from evidence labels. Record the date, case, tool/version, sanitized cwd role, exact relative operands, approved destination and effect classification; predict data/diagnostic destinations, expected stdout/stderr, aggregate and per-stage statuses; then enter only actual observations with evidence class, independent manual check, output identity/content, source hashes, discrepancy and corrective action, score 0–2 and revisit date.

Example of a prediction entry (not observed evidence): G missing file pipeline, R; input expected absent; stdout `0` [C/S]; diagnostic [C/S]; aggregate 0, stages `2 0` [C/S]; interpretation invalid report [I based on supplied scenario]. Actual stdout/stderr/status: blank until you run or U. In a second entry record the pipefail demonstration and its inner status, not the status of the outer reporting command. Preserve the separate streams conceptually even when both appeared in the same terminal. Do not publish raw personal details or entire shell output histories.

## 11. Platform differences and portability

### 11.1 PowerShell object pipeline versus Unix byte streams

In Windows PowerShell 5.1 and modern PowerShell 7, cmdlets generally emit objects with properties rather than just newline-delimited bytes. A downstream cmdlet can consume objects through documented parameter binding. `Get-Content` normally emits string objects for text lines; `Measure-Object` counts pipeline objects, which is not identical to GNU `wc -l` for every file (for example an unterminated final line). Native external programs interact with byte/text streams and PowerShell adapters; do not assume all pipeline stages are object-based or all native data is preserved in all versions.

Optional read-only alternatives for an already approved Windows FileSystem-provider workspace holding the exact same trusted fixture; check local `Get-Help` and verify paths. No installation, no configuration or write exercises on this route. Each line is an independent finite example, not Bash syntax:

```powershell
Get-Content -LiteralPath 'logs/events.log' -TotalCount 2 | Measure-Object
Get-Content -LiteralPath 'logs/events.log' | Measure-Object
Select-String -LiteralPath 'logs/events.log' -Pattern '|ERROR|' -SimpleMatch -CaseSensitive | Measure-Object
```

Expected object counts 2, 8 and 3 for the supplied fixture; the display is an object summary, not guaranteed to match GNU formatting or byte counts. `-LiteralPath` treats the filename as literal; `-SimpleMatch` avoids regex interpretation; `-CaseSensitive` preserves case distinction. The quoted vertical bars are pattern data; the unquoted pipe connects commands. Windows PowerShell and PowerShell 7 have different behavior in some native command and encoding contexts. Record observed platform/version, not a guessed equivalence.

PowerShell uses success stream 1, error stream 2, warning stream 3, verbose 4, debug 5 and information 6; progress is handled separately. These are PowerShell stream identifiers, not a universal table of Unix process descriptors. Redirection of cmdlet output using `>`/`>>` commonly behaves like `Out-File`, with formatting and encoding dependent on version/settings; it can overwrite or append, so do not run write examples on this fallback route. PowerShell 7.4 introduced byte-preserving redirection of native stdout to files and byte-stream piping between native commands in supported cases; this is not a general statement for merged error streams or cmdlet objects. Windows PowerShell 5.1 and earlier PowerShell 7 releases cannot be assumed to have this native behavior. The Unix `<` input-redirection syntax is not a general PowerShell input mechanism. PowerShell merging supports its documented stream rules; do not transfer Bash descriptor-duplication order semantics as if they were identical. `$?` is Boolean success information and `$LASTEXITCODE` reflects applicable native/script exit codes, not a Bash-style per-stage array. Consult the exact version documentation. PowerShell equivalents here do not establish live Bash mastery.

### 11.2 macOS, WSL and other shells

Existing WSL 2 with compatible GNU Bash and utilities can use the primary Linux route in an approved Linux-native private filesystem, not a Windows host mount. No WSL install or VM configuration is required. On macOS, commonly zsh and BSD-derived utilities are present, and existing Bash may be older. Simple pipes and basic redirection have common Unix-like conventions, but option availability, status facilities and version-specific details differ. Bash `PIPESTATUS` is not universal (zsh has its own mechanisms). Use locally documented read-only equivalents or paper traces unless an approved compatible Bash environment exists. Do not introduce new scripting frameworks or learn a second shell's full grammar just to pass this introductory lesson.

## 12. Engineering applications and trade-offs

| Discipline | Application of today's concepts |
|---|---|
| Software Engineering | Compose small CLI tools, distinguish machine-readable output from diagnostics, check test command status. |
| Data Engineering | Inspect bounded samples, validate intermediate transformations and aggregate counts before ingesting data. Use structured parsers for actual structured formats. |
| Backend and Distributed Systems | Understand process I/O contracts, backpressure and separate failure reporting; distributed transport and orchestration are later topics. |
| DevOps, SRE and Platform Engineering | Detect failures hidden by later successful stages, keep diagnostics visible, verify artifacts and avoid accidental destructive writes. |
| ML and Deep Learning Engineering | Inspect synthetic training logs and input schemas; count records and validate experiment outputs before drawing conclusions. |
| MLOps and ML Platform Engineering | Preserve input identity, track per-step status and verify produced artifacts rather than relying on final success alone. |
| Generative AI and LLM Engineering | Separate evaluation data from diagnostic output, validate preprocessing and record the exact source of reports. |
| Agentic AI Engineering | Treat tool results, diagnostics and status as separate evidence; validate authorized destinations and never treat data as executable instructions. |
| AI Infrastructure Engineering | Understand bounded buffers, producer/consumer throughput and resource scope; advanced profiling and tuning come later. |
| Full-Stack AI and Solution Architecture | Design explicit I/O contracts, reproducible demonstrations and verifiable failure paths. |

Trade-offs: streaming composition avoids some intermediate disk writes but may obscure earlier failures and introduce blocking. Separate stderr retains data integrity but requires separately collected diagnostics; combined output can be useful for human investigation but is not a clean data stream or reliable chronology. Appending preserves previous bytes but may duplicate or mix records. Writing to a new file helps avoid overwrite but does not provide atomic publication or durability guarantees. A pipeline that returns 0 can still read the wrong data or implement the wrong criterion. Validation must combine input identity, schema, manual invariant, stage completion, output checks and preservation. Production retries, idempotent writes, atomic publication, structured logging, security enforcement and advanced shell automation are deferred.

## 13. Knowledge assessment and mastery criteria

### 13.1 Closed-notes questions

1. Define a pipe and a pipeline. Which descriptor of the producer connects to which descriptor of the consumer?
2. Why does ordinary `|` not send stderr into the next stage?
3. Why can stages run concurrently, and why does a finite buffer cause backpressure?
4. When does a reader see EOF in the ordinary pipe model? Is an empty buffer sufficient?
5. Distinguish the literal `|` in `cut -d '|'` from the shell pipe operator.
6. Predict the extracted severity sequence, sorted sequence and count-first rows for Case G.
7. Why is `uniq -c` alone not sufficient for a global frequency count of the original severity sequence?
8. Explain the independent invariant for the three severity categories; why is total 8 alone insufficient?
9. Explain why a missing-file grep piped into `wc -l` prints zero. What are the default aggregate and stage statuses?
10. What changes under pipefail? Does it prevent file creation or stop every stage?
11. What is the aggregate with pipefail for stages `2 1 0`?
12. Why must `$?` and `PIPESTATUS` be inspected together immediately?
13. Distinguish `>`, `>>`, `<` and `2>`; which descriptor is used by default?
14. Why might an empty output file exist after a command failure?
15. Why must output never name the input? Why is noclobber not sufficient?
16. Draw both redirection orders and predict where DATA and DIAG go.
17. Explain the difference between an empty valid selection and a failed search with zero output.
18. Why is the annotated report unsuitable as a canonical three-row project report?
19. Name five write-preflight checks and three stop conditions.
20. Explain two PowerShell portability distinctions and the native byte-preservation version boundary.

### 13.2 Answer key

1. Pipe = OS byte communication channel; pipeline = shell-composed stages; producer fd1 to consumer fd0.
2. Ordinary pipe connects fd1, while fd2 remains inherited unless explicitly changed.
3. Shell arranges stages together; kernel schedules them. A blocking writer may wait when the finite buffer is full; a slow consumer constrains upstream progress.
4. Buffered bytes drained and all write-end references closed; empty alone may mean a writer will produce more later.
5. Quoted bar is a literal one-character delimiter operand; unquoted operator connects stages.
6. INFO ERROR WARN INFO ERROR INFO ERROR WARN; sorted ERROR ERROR ERROR INFO INFO INFO WARN WARN; 3 ERROR, 3 INFO, 2 WARN.
7. It groups adjacent equal values only; sort brings equal severities together.
8. ERROR=3, INFO=3, WARN=2, sum=8; an incorrect category distribution can still sum to 8.
9. GNU grep cannot read the named file and emits a diagnostic, returns 2; `wc` gets EOF, prints zero and returns 0; default aggregate 0, stages `2 0`.
10. Aggregate becomes 2 here; pipefail changes status selection, not execution cancellation, side effects or output correctness.
11. 1, the rightmost nonzero value.
12. A subsequent command (including a status-printing command) can replace status context; expand both in one immediate observation.
13. `>` opens fd1 output, normally replacing when allowed; `>>` appends on fd1; `<` opens fd0 input; `2>` opens fd2 output.
14. Shell opens the destination before running the applicable program; later failure or no output may leave an empty file.
15. Output opening can truncate data before reading. Noclobber protects selected opens, not all writes, objects, authorization or race conditions.
16. A: F/F, both in file; B: F/T1, DATA file and DIAG original stdout. Duplication copies the current destination reference.
17. Valid no-match stages `1 0` with no diagnostic versus missing input `2 0` with diagnostic in this fixture. Count alone cannot distinguish them.
18. Fourth line is annotation, not a severity category. Keep project report clean and annotations separate.
19. Root/cwd, nonroot/authorization, parent ownership/type/no links, exact input/output and absence, budget/content; stop on mismatch, unexpected existing target/link, nonexpected status or resource issue. Any three valid stop conditions.
20. Cmdlet object streams versus Unix bytes; different status/stream identifiers and redirection behavior; PowerShell 7.4 introduced native stdout byte-preserving behavior in the documented cases, not all mixed streams or previous versions.

### 13.3 Lesson mastery gate

The roadmap requires an independent descriptor map and both redirection orders, manually verified three-stage pipeline, explanation/demonstration of masked failure, unchanged inputs and safe destination identification. The following formative scoring operationalizes that requirement without replacing the module-wide practice, lab, project and fresh mastery gates.

| Required mastery item | Evidence to show | Score 0–2 |
|---|---|---|
| Safe preflight and exact targets | Independently checks approved root, input, output, nonroot, ownership, links, budget and no overwrite. | |
| Pipe architecture | Draws fd maps and explains buffering, EOF, stderr and concurrent progress. | |
| Intermediate transformations | Extracted eight values, sorted eight values, three correct counts and manual sum. | |
| Pipeline status | Captures aggregate and all stages together, correctly explains `2 0` masked failure and pipefail result. | |
| Valid no-match distinction | Explains and verifies `1 0` versus `2 0` without suppressing diagnostics. | |
| Redirection | Demonstrates new output, input count, approved append and separate missing-input outputs with expected content. | |
| Order and duplication | Draws both maps and verifies exact DATA/DIAG destinations. | |
| Independent task and integrity | Service frequencies, verified output and unchanged seven original input hashes (or documented equivalent). | |

0 = cannot do/explain; 1 = needs assistance; 2 = independent with reasoning and evidence. Formative target: at least 17/20 closed-notes answers, with questions 9–16 and 19 correct; all eight practical mastery items at score 2, no safety violation, and unresolved gaps documented/remediated. A paper substitute can demonstrate conceptual understanding but live required Bash tasks remain U until independently performed in an approved environment. Never mark a score of 2 for an unperformed live competency. Module assessment remains separate: the practice-question bank, independent lab, assessed project and fresh case M requirements still apply.

## 14. Summary and downstream handoff

A pipe connects stdout to stdin; stderr and exit status remain independent unless explicit routing changes them. Pipeline stages can run concurrently and the finite pipe buffer creates backpressure. A correct multistage analysis verifies intermediate data, all statuses and an independently calculated expected result. Redirection changes descriptor destinations; output opens can have effects before program execution. `2>&1` duplicates the current stdout reference, and left-to-right order matters. Default Bash aggregate status can mask an earlier error; `pipefail` and immediate `PIPESTATUS` inspection expose useful completion information but do not replace validation. Always use distinct verified outputs and preserve original fixture bytes.

Update the learning journal with evidence, corrections and scores. If a required item is not independent, revisit it before proceeding. Lesson 11 explains why the shell treats quoted data and unquoted operators differently and how expansion, globbing and escaping affect arguments. Do not advance into full scripting, production operations or later modules here.

[Previous: standard streams and exit codes](09-stdin-stdout-stderr-and-exit-codes.md) · [Next: shell quoting, globbing and escaping](11-shell-quoting-globbing-and-escaping.md)
