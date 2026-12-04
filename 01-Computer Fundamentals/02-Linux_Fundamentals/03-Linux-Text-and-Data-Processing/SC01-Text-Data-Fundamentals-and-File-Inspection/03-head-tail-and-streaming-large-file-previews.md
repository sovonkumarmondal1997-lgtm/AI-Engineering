# 03 — `head`, `tail`, and Streaming Large-File Previews

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC01-Text-Data-Fundamentals-and-File-Inspection/`  
**Lesson:** 03/39 theoretical lessons; scheduled file 03/59  
**Suggested study time:** 2–3 hours including guided practice and independent verification; progress by mastery, not time.  
**Environment:** Bash with GNU Coreutils on an authorized Linux guest-native filesystem; ordinary user, synthetic inputs only.

## 1. Purpose and learning outcomes

You receive a 20 GB application log or a large text dataset. Opening everything in a text editor or printing it to the terminal may consume substantial resources and expose data unnecessarily. Often you need only the first few records to understand the format, the last few events to understand the current state, or a controlled live view of newly written bytes. A preview is a deliberate subset selected to answer an inspection question. It is not evidence that everything else is valid.

This lesson develops the ability to choose bounded inspection tools, reason about their input and output behavior, and recognize when an apparently small command can still require a complete scan. It builds on the file-viewing introduction in the command-line module rather than repeating navigation and basic shell syntax.

After completion, independently:

- Choose beginning, ending, suffix-from-position, or live append inspection according to the question.
- Explain and correctly use line-based and byte-based `head` and `tail`, including defaults, explicit counts, standard input, and GNU-specific options.
- Distinguish newline boundaries from complete logical records; identify incomplete final lines and truncated multibyte sequences.
- Explain file offsets, regular-file seeking, pipe buffering, EOF, blocking, read-ahead, and early consumer closure at a foundational level.
- Compare finite file reads, finite pipelines, and ongoing log-following; select `tail -f` or GNU `tail -F` appropriately.
- Estimate read volume, retained data, display volume and runtime risks without assuming an output limit bounds every resource.
- Diagnose empty output, read errors, missing paths, partial data and expected preview-related SIGPIPE.
- Independently verify preview bytes against a known fixture, preserve immutable inputs, and state what a preview cannot establish.

### 1.1 Prerequisites and entry diagnostic

Review [lesson 01](01-text-binary-files-newlines-encodings-and-locale.md) for bytes, LF, CRLF, UTF-8 and locale; [lesson 02](02-wc-line-word-byte-counts-and-data-volume.md) for counts, missing final newlines and logical records. Reuse `01-Linux-Fundamentals-and-Command-Line/` for redirection, pipes, quoting, Bash status and process control; `02-Linux-Filesystem-and-System-Administration/` for regular files, metadata, permissions and private workspaces. Reuse Stage 0 operating systems, memory, storage, file formats and terminal concepts. No Python, SQL or machine learning knowledge is required.

Before starting, explain (without executing unfamiliar commands):

1. Why `printf 'A\nB'` contains one LF but two apparent line segments.
2. What stdin, stdout and stderr mean; what `producer | consumer` connects.
3. Why a 2 GiB file does not necessarily require 2 GiB of process memory to inspect.
4. How you would prove that a read-only exercise did not change the content of a fixture.
5. Why reading a file requires authorization even when it is not modified.

If uncertain, revisit the corresponding upstream lesson and repeat the diagnostic. Do not proceed merely because you recognize the command names.

## 2. Mental model: preview selection versus validation

A **regular file** contains bytes addressable by offsets. A **stream** provides bytes over time through an input interface such as a pipe. A **line** in our simple text fixtures is a sequence ending in LF or a final nonempty unterminated sequence. POSIX formally defines a text line with a terminating newline; GNU utilities also handle the final unterminated sequence. A **record** is a logical unit defined by the data format, not by the viewing command. A **preview** is an output slice; a **validation scan** checks the entire declared input against a contract.

```text
Regular file (six newline-delimited entries)
  L1  L2  L3  L4  L5  L6
  |---|                  head -n 2: first two
                  |---|  tail -n 2: last two
          |-----------|  tail -n +3: from third through EOF
  |---------------|      head -n -1: everything except last (GNU)
```

The diagram is schematic, not a byte-offset scale. The command emits selected data to stdout; it does not alter the file unless another operation (for example a redirection) does so. Reading may update access-time metadata according to filesystem policy. A preview does not randomly sample the file. First and last lines may omit all errors in the middle; a growing file can change between observations.

| Inspection question | First choice | What it cannot prove |
|---|---|---|
| What does the header or opening data look like? | `head -n 3 -- file` | All records obey the header |
| What are the final few line segments? | `tail -n 3 -- file` | They are the latest events by event timestamp |
| What are the initial magic bytes? | `head -c 16 -- file` piped to `od` | The file is valid for the apparent format |
| What begins after a known header line? | `tail -n +2 -- file` | Every line is a data record; output can be huge |
| What is appended during a short observation? | `tail -n 0 -f -- file` with a time and output budget | Every event was observed, no loss, no duplicates |
| Is a dataset valid or a compressed file intact? | Full format-aware validation, not a preview | A successful preview alone is insufficient |

## 3. Command reference and syntax

Use explicit options rather than historical abbreviated forms. These examples target GNU Coreutils; consult `head --help`, `tail --help`, `man head`, and `man tail` where installed. `command -v` checks availability; `--version` identifies GNU versions, not a universal option.

```text
head [OPTIONS] [FILE...]
tail [OPTIONS] [FILE...]
```

| Form | Selection on GNU | Resource implication |
|---|---|---|
| `head FILE` | First 10 line segments, or all if shorter | Can stop early |
| `tail FILE` | Last 10 line segments, or all if shorter | May seek or drain stream |
| `head -n N FILE` | First N line segments | N lines can be enormous |
| `tail -n N FILE` | Last N line segments | Suffix may contain large lines |
| `head -c N FILE` | First N bytes (GNU extension to classic POSIX head) | Output at most N input bytes per file, excluding headers |
| `tail -c N FILE` | Last N bytes | Byte offset may split UTF-8 |
| `tail -n +N FILE` | Start at line N, 1-based | Emits rest of file, not N lines |
| `tail -c +N FILE` | Start at byte N, 1-based | Emits rest of file |
| `head -n -N FILE` | All except final N lines (GNU) | May need all input; not a bounded prefix |
| `head -c -N FILE` | All except final N bytes (GNU) | May need all input |
| `-q`, `-v` | Suppress or force filename headers on GNU head/tail | Headers change output format |
| `tail -f FILE` | Initial suffix, then appended bytes; GNU follows descriptor by default | Does not normally terminate at EOF |
| `tail -F FILE` | GNU name-follow plus retry | May retry indefinitely |

For signed start positions use positive integers at least 1. For simple prefix/suffix counts zero emits no data (except possible filename headers). GNU accepts explicit `--lines=3`, `--bytes=16` and byte-count suffixes, but use decimal integers in portable examples. Do not confuse `-n 5` (five lines) with `-n +5` (from line five onward). POSIX specifies `head -n` and `tail -n/-c/-f`; GNU `head -c`, negative head counts, `-F`, `-q`, `-v`, `--pid`, and `-z` should not be assumed available in every implementation. Some BSD or BusyBox utilities implement subsets/extensions; inspect local help rather than infer syntax from operating-system name. `--` ends option interpretation on GNU; a quoted path or safe `./` prefix prevents names from being treated as options, and quoting preserves spaces.

When a file operand is omitted, stdin is used. GNU accepts `-` as stdin. Multiple file operands ordinarily produce filename headers, which are meant for humans, not canonical data. Successful completion returns 0; nonzero denotes failure or interruption. A zero exit status does not guarantee requested length (short files may yield fewer bytes), complete record boundaries, or valid data. Error messages belong to stderr.

## 4. Laboratory admission and fixture contract

Run only in a dedicated ordinary-user Bash session. Use an authorized private writable parent directory on Linux, a VM, WSL guest-native filesystem, or a suitably isolated non-root container. Never inspect production logs, real credentials, hidden system paths, device nodes, unknown binaries, remote streams, or adversarial shared directories. Do not use `sudo`. Review available disk space and inodes with `df -h .` and `df -i .`; check RAM and resource limits using the previously learned lab procedure. Proposed maximum fixture size 1 MiB, scratch budget 10 MiB, individual demonstration timeout about 10 seconds. The actual fixtures here are much smaller. A timeout alone is not memory, CPU or output-byte isolation. Stop if admission fails. Commands operate only on the explicitly created files.

The following blocks are meant to be run in sequence in the same dedicated shell; all displayed results are expected results, not observations on your machine. Use a fresh workspace if restarting from block 1. The input hashes will be checked at the end; files under `output/` are deliberately mutable. Do not run a later block after a failed prerequisite. No automatic recursive cleanup is required. Follow your established lab cleanup procedure after saving sanitized evidence.

### Guided block 1 — create a private workspace and known fixtures

```bash
if [ "$(id -u)" -eq 0 ]; then printf '%s\n' 'Non-root lab required' >&2; exit 1; fi
umask 077
lab=$(mktemp -d ./linux-preview-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output || exit 1
export LC_ALL=C
set -o pipefail
for tool in head tail wc od cmp sha256sum seq timeout sleep mv; do
  command -v "$tool" >/dev/null || exit 1
done
head --version || exit 1
tail --version || exit 1
printf 'INFO req-1 ok\nERROR req-2 rate\nERROR req-3 timeout\n' > input/log.txt || exit 1
printf 'id,value\na,10\nb,20\nc,30\nd,40\ne,50\n' > input/table.txt || exit 1
printf 'a\nb\nc' > input/no-final-lf.txt || exit 1
printf 'a\r\nb\r\n' > input/crlf.txt || exit 1
printf 'A\303\251\n' > input/utf8.txt || exit 1
printf 'id,note\r\n1,"first\r\nsecond"\r\n2,ok\r\n' > input/multiline.csv || exit 1
printf '[\n  {"id":1},\n  {"id":2}\n]\n' > input/array.json || exit 1
printf '{"id":1}\n{"id":2}\n' > input/events.jsonl || exit 1
printf 'OK\nBROKEN\nOK\n' > input/middle.txt || exit 1
printf 'alpha\nbeta\n' > 'input/a space.txt' || exit 1
: > input/empty.txt || exit 1
sha256sum -- input/* > output/input.sha256 || exit 1
printf 'workspace ready\n'
```

Expected: GNU versions printed, then `workspace ready`. A fixed synthetic glob is safe here because it selects the known files in the newly created private directory and is passed as arguments, not as code. Paths include a space; hashes use the utility's filename escaping conventions. Do not use this simple pattern as a generic inventory of arbitrary trees. The setup writes new files; it is not an observational command. The hash manifest is a baseline for byte integrity, not proof that a dataset is valid. If required utilities are unavailable, review local documentation and obtain them only through authorized trusted distribution packages; mark live verification pending rather than silently using incompatible flags.

## 5. Inspecting the beginning with `head`

`head` is a prefix selector. With a positive line limit it scans enough input to identify the requested boundary and writes the prefix. A typical implementation reads blocks rather than one byte at a time; it may read ahead beyond the bytes emitted. Therefore a short preview is not a guarantee that the kernel read exactly the printed bytes, nor that an upstream producer did only that much work. For seekable input an implementation may reposition a shared file offset; for a pipe, bytes already consumed cannot simply be returned to the stream. Do not assume independent sequential reads from a single shared stream begin at precisely the output boundary.

### Guided block 2 — line selection and independent prediction

```bash
head -n 1 -- input/log.txt
head -n 2 -- input/log.txt
head -- input/table.txt
head -n 0 -- input/log.txt | wc -c
head -n 99 -- input/table.txt | wc -l
```

Expected stdout:

```text
INFO req-1 ok
INFO req-1 ok
ERROR req-2 rate
id,value
a,10
b,20
c,30
d,40
e,50
0
6
```

The table has one header and five data lines. Default `head` displays all six because the file is shorter than ten lines. `-n 99` does not manufacture 99 lines. `-n 0` intentionally emits zero bytes. A zero count is not automatically failure; inspect status and expected input contract. Predict how an empty input behaves and confirm later in block 8.

## 6. Inspecting the end with `tail`

`tail` selects a suffix. For an ordinary seekable regular file, a byte suffix can start near EOF based on file size. A line suffix usually requires scanning backward in chunks until the selected line boundary is found; if the final lines are large or there are few delimiters, much more data may be read. Do not assume a particular block size or constant runtime. A finite non-seekable stream cannot be repositioned, so determining its last N bytes/lines generally requires reading through EOF and retaining the relevant suffix (with implementation-specific buffering).

### Guided block 3 — suffix and starting position

```bash
tail -n 1 -- input/log.txt
tail -n 2 -- input/log.txt
tail -n +3 -- input/table.txt
tail -n +1 -- input/log.txt | wc -l
tail -n 0 -- input/log.txt | wc -c
head -n -1 -- input/table.txt | wc -l
```

Expected stdout:

```text
ERROR req-3 timeout
ERROR req-2 rate
ERROR req-3 timeout
b,20
c,30
d,40
e,50
3
0
5
```

The third line is `b,20`; `+3` includes it and all remaining lines. `head -n -1` excludes the final line and is not the same as `head -n 1`. For a large file, `tail -n +2` or negative head count may produce almost the full file. Bound a desired window by applying a second selector only if you understand early pipe closure (section 10). For example, start at line 3 and show two lines; see block 6.

## 7. Byte-oriented inspection, line endings and partial text

A byte count is a precise output-size bound on a single input's selected bytes, excluding diagnostic/header output. It is not necessarily a character boundary. UTF-8 `é` is `c3 a9`. A two-byte prefix of `41 c3 a9 0a` contains ASCII `A` and an incomplete UTF-8 sequence. A suffix starting in the middle of a character can also be invalid. Neither `head -c` nor `tail -c` promises a valid decoded string. Use a bounded hexadecimal rendering with `od -An -tx1` for byte evidence. Do not send unknown binary or terminal-control data directly to a terminal.

### Guided block 4 — exact byte reasoning

```bash
od -An -tx1 -- input/utf8.txt
head -c 2 -- input/utf8.txt | od -An -tx1
tail -c 2 -- input/utf8.txt | od -An -tx1
tail -c +2 -- input/utf8.txt | od -An -tx1
head -c -1 -- input/utf8.txt | od -An -tx1
head -n 1 -- input/crlf.txt | od -An -tx1
tail -n 1 -- input/no-final-lf.txt | od -An -tx1
tail -n 1 -- input/no-final-lf.txt | wc -l
```

Expected stdout (hexadecimal whitespace normalized):

```text
41 c3 a9 0a
41 c3
a9 0a
c3 a9 0a
41 c3 a9
61 0d 0a
63
0
```

Byte numbering for `tail -c +2` starts at one, so byte 2 is `c3`. By contrast zero-based file offsets would call that offset 1. CRLF is copied as-is, including CR. The final `c` exists even though `wc -l` reports zero for that suffix. Line-based selection can include the last unterminated segment; it does not add an LF just to make a complete record. Neither selector normalizes encoding. A binary prefix can suggest a file signature, but identification and interpretation are separate lessons (22–25).

## 8. Multiple files, stdin and composed previews

### Guided block 5 — distinguish headers and input routes

```bash
head -n 1 -- input/log.txt 'input/a space.txt'
head -q -n 1 -- input/log.txt 'input/a space.txt'
tail -v -n 1 -- input/log.txt
head -n 1 < input/log.txt
head -n 1 - < input/log.txt
printf 'one\ntwo\nthree\n' | tail -n 2
```

Expected output (GNU, header formatting shown):

```text
==> input/log.txt <==
INFO req-1 ok

==> input/a space.txt <==
alpha
INFO req-1 ok
alpha
==> input/log.txt <==
ERROR req-3 timeout
INFO req-1 ok
INFO req-1 ok
two
three
```

Multiple inputs give each its own preview; suppressing headers does not preserve source identity. For automated reports use one known file per measurement or record filenames separately in a robust format. The pipe form gives tail stdin and no filename operand. Redirection `<` opens a file as stdin; the descriptor is still seekable for a normal file. A pipe is different despite both being stdin. Shell `>` can truncate a source before a command even starts; never use a preview to overwrite its own input. If storing a view, use a new authorized destination and label it as partial, not a validated dataset.

### Guided block 6 — a window and a finite generated stream

```bash
tail -n +3 -- input/table.txt | head -n 2
seq 1 1000 | tail -n 3
seq 1 1000 | head -n 3
printf 'last' | tail -n 1 | od -An -tx1
```

Expected stdout (last row hex whitespace normalized):

```text
b,20
c,30
998
999
1000
1
2
3
6c 61 73 74
```

The tiny stream usually fits in ordinary buffers, but the third pipeline may encounter early closure depending on scheduling and implementation; inspect status rather than assuming the first producer always succeeds. To compare input provenance, `seq` is deliberately finite and small; do not use an infinite producer for this exercise. The final stream contains no LF and still emits the final segment.

## 9. Why seeking, buffering and EOF matter

```text
Seekable regular file                         Non-seekable pipe
 offsets: 0 ... EOF                           producer -> kernel byte buffer -> consumer
          |      ^                                             |
          | seek |                                             + cannot seek backwards
          +------+
 tail can start near end                      tail must consume until EOF to know suffix
 (subject to delimiter search)                head may finish before EOF
```

A file descriptor is a process handle for an opened resource. A file offset describes the current position of an open regular file description. Linux supports repositioning suitable descriptors through `lseek`; a pipe does not have a seekable offset. A kernel pipe holds a bounded number of bytes; it does not preserve logical message or line boundaries. An empty pipe with an open writer can block a reader; a full pipe can block a writer. EOF arrives when all write-end descriptors are closed and buffered bytes are consumed. A slow writer or an unclosed descriptor can delay tail indefinitely. EOF on a regular file means no bytes at the current offset at that moment; a following reader can later observe appends.

For an ordinary prefix of N lines, scan work is proportional to bytes actually examined until the Nth delimiter, plus bounded implementation read-ahead; if fewer delimiters exist, EOF is needed. A byte prefix emits at most N selected bytes, not necessarily exactly N bytes read. For a seekable suffix of B bytes, the implementation can often seek and read roughly B bytes plus overhead. For a line suffix of N lines, work depends on line lengths and search strategy. For a pipe suffix, input work scales with the entire finite stream size S; retained bytes depend on requested suffix length and implementation. These are conceptual models, not formal worst-case memory guarantees for every utility and input. One line may be hundreds of megabytes; line-count limits alone do not bound output bytes or retained state. A pipeline is not automatically a constant-memory process.

### Worked examples — resource and data-volume reasoning

1. A 120,000,000-byte dataset (120 MB, about 114.44 MiB) contains 1,000,000 records, each exactly 120 bytes including LF. A 10-line prefix contains 10 × 120 = 1,200 bytes; this is 0.001% of the records and bytes. With variable-length records the byte fraction changes. No claim about actual disk I/O follows from emitted size.
2. A 2 GiB finite stream is delivered at an assumed 50 MiB/s. Even if `tail -c 1024` emits only 1 KiB, reading 2,048 MiB takes 2,048 / 50 = 40.96 seconds under that constant-rate assumption, before other overhead. A normal seekable file may allow a much smaller read for that suffix. This is arithmetic, not a benchmark.
3. A 100-line log tail with each line 500 bytes would emit 50,000 bytes (approximately 48.83 KiB). If one line alone is 4 MiB, the output exceeds 4 MiB despite the same limit of 100 lines. A byte cap and a time budget may be appropriate in addition to line limits; a byte cap can split records.
4. Suppose the first and last 5 lines of a file of 1,000,000 fixed-line records are valid. At most 10 distinct records have been inspected, leaving 999,990 uninspected. The preview cannot establish a defect rate or completeness; even an apparently good beginning and end can hide all malformed records.

## 10. Early completion, SIGPIPE, and error interpretation

When a downstream `head` has enough data it can close its read end. A producer attempting to write after all pipe readers close may receive SIGPIPE (or EPIPE if the signal is ignored). On Linux Bash commonly reports 141 for termination by SIGPIPE (128 + signal 13). That is not guaranteed for every pipeline: a small producer may finish before the reader closes, or a program may handle the signal differently. `tail` normally needs the full finite stream to determine its last lines; by contrast `tail -n +N` starts emitting once its start position is reached.

Bash returns the last stage's status by default. `set -o pipefail` returns the rightmost nonzero stage status or zero when all succeed. `PIPESTATUS` captures individual stage statuses; expand it immediately with `$?` in one command, before another command resets the values. An intentional early preview and an incomplete full scan have different acceptance policies. Never blindly ignore nonzero status 141 in all workflows. A failed upstream may emit apparently correct data before failing.

### Guided block 7 — distinguish partial success from complete input

```bash
( set +o pipefail; (printf 'partial\n'; exit 7) | head -n 1; printf 'status=%s stages=%s\n' "$?" "${PIPESTATUS[*]}" )
( set -o pipefail; (printf 'partial\n'; exit 7) | tail -n 1; printf 'status=%s stages=%s\n' "$?" "${PIPESTATUS[*]}" )
( set -o pipefail; seq 1 100000 | head -n 1; printf 'status=%s stages=%s\n' "$?" "${PIPESTATUS[*]}" )
```

Expected first two cases exactly:

```text
partial
status=0 stages=7 0
partial
status=7 stages=7 0
```

Third case: prints `1` then the actual pipeline status and two stage statuses. A usual Linux observation is `status=141 stages=141 0`; a completed producer can yield `status=0 stages=0 0`. Other statuses need investigation. The finite generator is at most 588,895 bytes (verified by summing decimal digit lengths plus LF), within the proposed 1 MiB budget. Do not copy a status into your evidence without observing it. The first two producer failures are deliberately injected, not network or disk failures. Stop a complete-validation workflow on unexpected failure even if the printed preview looks valid. Full pipeline reliability and publication are developed in lessons 36–37.

### Guided block 8 — empty, missing and incomplete data

```bash
head -n 5 -- input/empty.txt
printf 'empty head status=%s\n' "$?"
tail -n 5 -- input/empty.txt
printf 'empty tail status=%s\n' "$?"
head -n 1 -- input/not-created.txt > output/missing-preview.txt 2> output/missing.err
printf 'missing head status=%s\n' "$?"
wc -c < output/missing-preview.txt
if [ -s output/missing.err ]; then printf 'diagnostic present\n'; fi
head -n 1 -- input/middle.txt
tail -n 1 -- input/middle.txt
wc -l < input/middle.txt
```

Expected on GNU 9.7:

```text
empty head status=0
empty tail status=0
missing head status=1
0
diagnostic present
OK
OK
3
```

The absent file is a failure, not a valid empty dataset. The output file exists because the shell opened it before the command failed. A preview's existence proves neither successful execution nor valid content. The first and last lines of `middle.txt` are both `OK`, yet its middle line is `BROKEN` under the hypothetical contract that every line must equal `OK`. A deliberate complete check would detect this; the edge preview does not. Preserve stderr, status and scope; discard failed staged results according to your lab policy.

## 11. Following a growing log

A normal `tail` exits after printing the current suffix. A following tail waits for additional bytes as another process appends them. GNU `tail -f` defaults to following an opened descriptor; an already-open file can remain readable after its pathname changes. GNU `tail -F` follows the pathname and retries opening it; it is generally the appropriate starting choice for a log whose path is recreated during rotation. It does not guarantee lossless capture.

| Mode | Initial output | After append | On rename/recreate |
|---|---|---|---|
| `tail -n 5 FILE` | Last five lines | No later reads after exit | No follow |
| `tail -n 5 -f FILE` | Last five lines | Outputs new bytes | Continues with opened file by default on GNU |
| `tail -n 0 -f FILE` | None from existing suffix | New bytes | Same descriptor behavior |
| `tail -n 0 -F FILE` | None from existing suffix | New bytes | Checks/reopens path and retries if absent |

```text
Before rotation:  app.log -> file object A <- tail -f descriptor
After rotation:   app.log.1 -> object A  <- tail -f descriptor
                  app.log   -> object B  <- tail -F reopens name
```

Linux GNU tail can use filesystem notifications (inotify) or polling; detection timing depends on environment. `-s SECONDS` controls polling/appropriate periodic checks, not a guarantee of latency. GNU `--pid` can terminate a follow when a specified process exits, but use only known owned process IDs and understand version-specific behavior. Truncation may cause GNU tail to restart reading from the beginning after it detects shrinking; fast truncate/regrow, rotation races, buffering, permission changes, multiple writers and process failure can still lead to gaps or duplicates. Log write time, event timestamp and ingestion time differ. Reading new bytes is not the same as receiving complete events: writers can buffer or split a line; stack traces may span lines. A live observation is diagnostic evidence for a time window, not an audit log or a verified root cause.

### Guided block 9 — bounded append observation

This block writes only private `output/` fixtures. `timeout` bounds the lifetime; the synthetic writer emits two short lines. The subshell tracks its own follower and waits for it. The initial marker is a readiness check, not a fixed sleep assumption. Do not attach to real application logs. The file is not rotated here.

```bash
(
  printf 'ready\n' > output/live.log || exit 1
  timeout -k 1s 5s tail -n 1 -f -- output/live.log > output/live.capture 2> output/live.err &
  follower=$!
  ready=0
  for ((i=0; i<30; i++)); do
    if [ -s output/live.capture ]; then ready=1; break; fi
    sleep 0.1
  done
  if [ "$ready" -ne 1 ]; then wait "$follower"; printf 'readiness failed\n' >&2; exit 1; fi
  printf 'INFO new-event\nERROR synthetic-event\n' >> output/live.log || { wait "$follower"; exit 1; }
  wait "$follower"; rc=$?
  printf 'follow timeout status=%s\n' "$rc"
  [ "$rc" -eq 124 ] || exit 1
  printf 'ready\nINFO new-event\nERROR synthetic-event\n' > output/live.expected || exit 1
  cmp -- output/live.capture output/live.expected || exit 1
  printf 'bounded append capture verified\n'
)
```

Expected output on an adequately scheduled GNU environment:

```text
follow timeout status=124
bounded append capture verified
```

The timeout status is intentionally nonzero because a following command normally keeps running. `timeout -k 1s 5s` sends the default termination signal after five seconds and escalates after another second if needed; 124 is the normal timeout outcome (other statuses are possible, including 137 after KILL). This is not a blanket exception for failures. Readiness or content mismatch is a failed exercise; retry in a fresh workspace after diagnosis, do not mark it as a successful observation. In a real interactive authorized follow, Ctrl-C stops the foreground command. Do not use `killall`, broad `pkill`, or arbitrary process IDs. GNU tail ignores follow on piped stdin without a named file operand; a named FIFO is different and may block. This lesson does not open FIFOs or devices.

### Guided block 10 — controlled rename and name-follow comparison

This experiment models rename-and-recreate, not production rotation. Both followers are time-limited and have separate evidence. Wait until both read the original marker, rename the file inside the private directory, create a replacement, and append an event to the renamed object. The small polling interval and max-unchanged-stats option support GNU name checks; timing remains environmental. An unsuccessful comparison is evidence to investigate, not permission to assume it succeeded.

```bash
(
  printf 'ready\n' > output/rotate.log || exit 1
  timeout -k 1s 7s tail -n 1 -f -- output/rotate.log > output/descriptor.capture 2> output/descriptor.err &
  descriptor=$!
  timeout -k 1s 7s tail -n 1 -F -s 0.1 --max-unchanged-stats=1 -- output/rotate.log > output/name.capture 2> output/name.err &
  named=$!
  ready=0
  for ((i=0; i<30; i++)); do
    if [ -s output/descriptor.capture ] && [ -s output/name.capture ]; then ready=1; break; fi
    sleep 0.1
  done
  if [ "$ready" -ne 1 ]; then wait "$descriptor"; wait "$named"; printf 'readiness failed\n' >&2; exit 1; fi
  if ! { mv -- output/rotate.log output/rotate.log.1 &&
    printf 'new-path-event\n' > output/rotate.log &&
    printf 'old-object-event\n' >> output/rotate.log.1; }; then
    wait "$descriptor"; wait "$named"; exit 1
  fi
  wait "$descriptor"; d=$?
  wait "$named"; n=$?
  printf 'descriptor status=%s name status=%s\n' "$d" "$n"
  [ "$d" -eq 124 ] && [ "$n" -eq 124 ] || exit 1
  printf 'ready\nold-object-event\n' > output/descriptor.expected || exit 1
  cmp -- output/descriptor.capture output/descriptor.expected || exit 1
  printf 'ready\nnew-path-event\n' > output/name.expected || exit 1
  printf 'ready\nold-object-event\nnew-path-event\n' > output/name-with-old.expected || exit 1
  if cmp -s -- output/name.capture output/name.expected; then
    printf 'name capture matched simple replacement\n'
  elif cmp -s -- output/name.capture output/name-with-old.expected; then
    printf 'name capture included old event before replacement\n'
  else
    printf 'name capture differed; inspect bounded evidence\n' >&2; exit 1
  fi
  # Do not claim capture completeness: record the actual diagnostic and bytes.
  printf 'descriptor and name capture verified for this experiment\n'
)
```

Typical output:

```text
 descriptor status=124 name status=124
 name capture matched simple replacement
 descriptor and name capture verified for this experiment
```

(Leading indentation is illustrative.) The alternative accepted message is `name capture included old event before replacement`. Name-follow may also read the event appended to the old object before reopening the new path, or may not detect the replacement within the window. Both expected capture byte sequences explicitly include the replacement event; any other capture fails this controlled exercise, without implying that a different real-world sequence is impossible. Check `output/name.capture` with `od` or a bounded view. To claim the name-follow observation succeeded, verify the original marker and the new-path event were observed and explain any old-object event. If the new event is missing, record that limitation and repeat after examining diagnostics; do not infer that the flag is broken or that event delivery is guaranteed. Rotation is simulated only using private files. The comparison is not a performance benchmark, a guarantee of delivery order, or a test of a real log rotation service.

## 12. Structured data and preview pitfalls

A textual preview observes byte and LF boundaries, not parser-level structure. Examples:

- For a simple TSV with a documented one-line-per-record grammar, a complete physical line can correspond to a record; a header is still not a data record.
- CSV may contain a quoted field spanning physical lines, including CRLF. A preview can end inside a quoted field or begin in the middle of a record. The header and last N lines may not form a valid CSV dataset.
- A JSON array can span multiple lines and requires its closing brackets and valid syntax. A prefix or suffix may not be a JSON document.
- JSON Lines (JSONL) is UTF-8, with one valid JSON value per physical line and no blank lines. A final LF is recommended, not required. A line prefix can select candidate records from a valid source, but does not validate syntax, schema or the rest of the input. A byte prefix can split a record. Escaped `\n` inside a JSON string is not a literal LF separator.
- Multiline application logs may represent one exception over many physical lines. A tail can begin inside a stack trace; event count is not line count. A log ordered by append time may not be ordered by event time.
- Compressed files contain compressed bytes. Previewing the raw file may show a format signature, not decoded records. A decompressor piped to head may stop early and fail to detect corruption later in the stream. Full decompression/integrity checks are covered in lesson 32. Do not decompress unknown input in this lesson.

### Guided block 11 — demonstrate counterexamples safely

```bash
head -n 2 -- input/multiline.csv | od -An -tc
tail -n 2 -- input/multiline.csv
head -n 2 -- input/array.json
tail -n 1 -- input/array.json
head -n 1 -- input/events.jsonl
wc -l < input/multiline.csv
```

Expected interpretation: the first preview contains `id,note\r\n1,"first\r\n` and ends inside an open quoted field. The suffix begins with `second"` followed by `2,ok` (CRLF retained); it is not a full CSV record set. The JSON array prefix contains `[` and `  {"id":1},` but no closing array; the suffix is just `]`. JSONL first line is `{"id":1}` with LF; it is a candidate record. The CSV has four LF characters but only two data records plus header. Use the proper parser in lessons 26–31 for reliable processing, not line slicing disguised as parsing. The oracle is the explicitly declared fixture grammar. If the parser contract is unknown, stop and identify it before using a preview for further transformations.

## 13. A repeatable engineering inspection workflow

```text
Authorized input + declared inspection question
        |
        v
Check path/type/permissions/size; select a small scope and limits
        |
        v
Choose bytes or physical lines; inspect known safe text or bounded hex
        |
        v
Record actual status, stderr, selected range, time window, tool version
        |
        v
Compare to independently predicted bytes/records and source hash
        |
        +--> Unexpected error, malformed boundary or changing input? Diagnose; do not publish
        |
        v
Label partial preview; if correctness is needed, perform full format-aware validation
```

### Guided block 12 — verify preview bytes and unchanged inputs

```bash
printf 'INFO req-1 ok\n' > output/first.expected || exit 1
printf 'ERROR req-3 timeout\n' > output/last.expected || exit 1
head -n 1 -- input/log.txt > output/first.preview || exit 1
tail -n 1 -- input/log.txt > output/last.preview || exit 1
cmp -- output/first.expected output/first.preview || exit 1
cmp -- output/last.expected output/last.preview || exit 1
wc -l -c < output/first.preview
wc -l -c < output/last.preview
sha256sum -c output/input.sha256 || exit 1
printf 'preview bytes and input integrity verified\n'
```

Expected counts: first 1 LF and 14 bytes, last 1 LF and 20 bytes. All eleven input checksum checks report OK; `cmp` is silent on equality. These expected files were derived from the known fixture, not by re-running head or tail to produce the oracle. The hashes establish unchanged content relative to the saved baseline, not unchanged metadata, valid source data, or authenticity. For a real growing log, a changing hash can be expected; use an authorized immutable snapshot or explicit observation window and never treat a live hash as a stable identity. Do not publish partial or failed outputs as final results. Atomic staging is developed in lesson 37.

## 14. Resource, security and portability considerations

| Risk or trade-off | Reason | Safe response |
|---|---|---|
| Terminal flooding | Lines can be arbitrarily long; `+N` and negative head count emit large ranges | Preview known small fixtures, use byte cap/hex view, time and storage budgets |
| Stream takes too long | Tail suffix needs EOF; a writer may stay open | Use finite input; bounded timeout; do not treat timeout as a complete scan |
| Producer does expensive work | Pipe consumer limits emitted data, not necessarily producer startup or buffering | Select bounded source, avoid untrusted generation/decompression |
| Sensitive content or escape sequences | Log fragments and binary bytes can reveal secrets or alter terminal rendering | Use synthetic data, bounded hex, restricted evidence; hex is not redaction |
| Wrong file or symlink | Name and object may differ; check trusted workspace and ownership | Use fixed quoted relative paths; do not scan shared attacker-writable trees |
| Data race | File grows, truncates or rotates between reads | Use snapshot/explicit time window; document limits |
| Loss of provenance | Headers suppressed, files combined, partial suffix mislabelled | Keep input ID and range separately; do not confuse preview with canonical data |
| Portability | GNU extensions, filesystem notification and timeout semantics differ | Record version/help; test exact environment; mark unsupported gates pending |
| Resource and cost | Full remote or decompression scans consume I/O and compute even with small output | Keep exercises local; no paid API, GPU, cloud VM or real traffic required |

Native Linux, Linux VM, WSL and containers may use different tool versions and filesystems. Guest-native filesystem is preferred for the rename exercise; host-mounted paths or network filesystems may have different event-notification timing and permission behavior. Do not extrapolate observed timing or retention to another environment. The POSIX baseline is intentionally narrower than the GNU reference. If `timeout` is missing, do not execute the asynchronous follow exercises without an equivalent trusted bound; theory and finite demonstrations remain possible, live follow mastery is pending. Read-only inspection still requires authorization; hashing and reading can expose sensitive information through evidence. Do not bypass access controls, change permissions, search broad paths, or collect real logs to practice.

## 15. Troubleshooting by evidence, not guesswork

| Symptom | Plausible explanation | Diagnostic decision |
|---|---|---|
| Nothing printed | Empty input, zero selection, start beyond EOF, error, or waiting for appends | Check status/stderr, verify contract and file size; distinguish follow from finite mode |
| Fewer than N lines | Input shorter, missing final LF, wrong unit | Compare known `wc -l` and final bytes; do not equate LF count with line segments |
| Unexpected extra lines | Multiple input headers, `+N`, incorrect selection | Check exact command and operand count; use single source and explicit options |
| Garbled text | Byte slice cuts multibyte sequence, wrong encoding or binary input | Use `od` on bounded bytes; inspect known encoding contract |
| Tail from pipeline seems stuck | No EOF, slow writer, suffix requires complete input | Check bounded fixture and writer lifecycle; stop safely on timeout |
| Head pipeline nonzero | Expected reader closure or actual producer failure | Capture per-stage statuses immediately; classify according to preview contract |
| Follow stopped showing new entries | Writer buffering, old descriptor after rotation, wrong path, permission or process failure | Review writer and rotation assumptions, stderr and follow mode; do not infer silence means health |
| `tail -F` duplicates or misses events | Rotation/timing/truncation race, retries, environment | Compare markers and time window; use proper reliable log collection later |
| CSV/JSON preview fails parsing | Sliced record/document boundary or malformed source | Inspect full format-aware input separately; do not repair by guessing |

Use a methodical sequence: reproduce on a small known fixture, verify tool/version and selected path, predict bytes independently, execute with stderr separate, compare actual result and status, change one variable, and document uncertainty. Avoid repeatedly running an unbounded command or broadening access just to get output.

## 16. Engineering applications and curriculum boundaries

- Software and backend engineering: inspect a test-generated config or build log, inspect first and last lines of a test report, separate observation from test success. A passing preview cannot replace full tests.
- Data engineering: inspect a local intake file's header and end, estimate record dimensions with lesson 02, then validate schema and logical records using appropriate parsers.
- DevOps/SRE and platform engineering: briefly follow authorized sanitized logs to see new entries, investigate rotation and output delay, and retain an evidence window. Full monitoring, alerting, incident response and remote operations belong downstream.
- ML/MLOps: inspect a small synthetic dataset or evaluation output, check encoding and header assumptions, then use a reproducible full profiling/validation workflow. Do not infer training suitability from a sample.
- Generative AI and AI agent engineering: inspect synthetic inference JSONL or agent trace headers/tails; avoid exposing prompt text, tokens, keys or customer data. Do not infer request counts or service error rates from a few events. Real serving, tracing and optimization are later disciplines.
- AI infrastructure: choose a bounded byte preview for artifacts, understand I/O and memory implications before large scans, and avoid transferring an entire remote file just to see a sample. Actual remote access and performance measurements are deferred to Linux modules 04 and 05.

The engineering trade-off is speed and simplicity versus evidence coverage. Prefix and suffix views are often fast and useful for orientation; their selection bias makes them inappropriate for completeness or correctness assertions. A bounded local preview is inexpensive, but scanning an entire stream merely for a short suffix may be costly. Choose tools based on input contract, not command familiarity.

## 17. Independent practice — attempt before reviewing any solution

Use a new authorized private workspace with tiny synthetic inputs. For each task, write the expected bytes/records and status before running commands. Do not simply replay guided fixtures; change the values and sizes. No complete solutions are provided here.

| Task | Challenge | Verification requirement |
|---|---|---|
| I1 | Create six short LF-delimited records with one header; select first two, last two, and from line four | Manually identify selected lines; compare byte-for-byte to independently written expected files |
| I2 | Make a file of three segments with no final LF and a CRLF file | Predict suffix bytes, `wc -l` and output differences; inspect bounded hex |
| I3 | Create UTF-8 text with a multibyte character at a boundary | Find a byte slice that splits a code point and one that preserves it; reason without rendering invalid bytes |
| I4 | Inspect two files including one with a space in its name, then a finite generated stdin stream | Preserve argument boundaries; explain GNU headers and differences in file vs stream |
| I5 | Demonstrate a valid empty preview and a missing-file failure | Record stderr separately and statuses; do not call both valid emptiness |
| I6 | Build a small finite producer that emits a known line then fails | Compare default and pipefail behavior in subshells; classify the output as incomplete |
| I7 | Observe appends to a new private log with an explicit time cap; if supported, simulate rename and recreate | Verify observed marker and new bytes independently; capture statuses and explain limitations. Missing support leaves this gate pending |
| I8 | Design a multiline CSV and JSON array whose prefix is incomplete, plus a line-delimited JSON fixture | Mark physical vs logical boundaries and explain why a proper parser is necessary; include a malformed middle record missed by edges |
| I9 | Compare a 5-line preview to a hypothetical 1 GiB stream tail at an assumed throughput | Calculate output size from declared record lengths and scan-time estimate; distinguish measured from estimated values |

### Reasoning questions

1. Why does `tail -n +5` not mean the last five lines? What does `head -n -5` do on GNU?
2. Why might `head -n 1` consume more bytes than it outputs, and why does that matter for a pipe?
3. Under what conditions can a tail of a regular file seek near its end? When would it still read much more?
4. What must happen before a pipe reader can observe EOF? Why can a finite-looking stream fail to terminate?
5. Why is `wc -l` zero on a nonempty unterminated tail segment?
6. Why can a byte preview be invalid UTF-8 even when the original file is valid?
7. Why might SIGPIPE be expected for one preview but unacceptable for a full validation workflow?
8. Compare descriptor-follow and name-follow after a rename. What cannot be guaranteed by either?
9. A log suffix contains three `ERROR` lines. Can you infer three failed requests or diagnose the cause? Explain missing evidence.
10. Why do ten valid-looking edge lines and a successful command status not establish the integrity of all records?
11. How would you bound a task involving extremely long lines without claiming that the byte slice is a complete record?
12. Explain why a generated output file and a checksum are not sufficient to prove that the command succeeded or produced semantically correct output.

## 18. Evidence and mastery verification

Record your environment (OS/guest type, Bash and Coreutils version, locale, non-root status, approved private workspace), the exact command and input contract, precomputed expected data, actual stdout/stderr or bounded escaped byte view, per-stage statuses when appropriate, input checksum before/after, and an explanation of differences. Record time windows and timeout statuses for follow, not confidential paths or actual operational logs. Label expected, simulated and actually observed evidence separately. Use a small manual byte/line oracle or a known expected file rather than regenerating expected output with the same selector under test.

Suggested evidence record:

```text
Task / purpose:
Authorized fixture and format:
Tool version / locale / environment:
Selected line or byte range / time and size limits:
Expected bytes, LF count and status:
Actual stdout (bounded view):
Actual stderr / status / PIPESTATUS:
Independent comparison result:
Input integrity check:
Interpretation / limitations / remediation:
```

Mastery gate (proposed file-level criteria): all applicable required tasks must pass independently; no aggregate score compensates for unsafe execution or misclassification of failed/partial data.

| Required capability | Acceptance evidence |
|---|---|
| Selection semantics | Correctly predict prefixes, suffixes, signed starting positions and short/empty inputs |
| Data boundaries | Explain and demonstrate missing LF, CRLF, multibyte truncation, multiline CSV/JSON limits |
| Stream mechanisms | Explain regular-file seeking, pipe EOF and why small output may require full input |
| Failure reasoning | Independently detect failing producer and missing input; classify expected early closure separately |
| Follow behavior | Bounded live append evidence, descriptor/name distinction and an honest explanation of rotation limitations |
| Resource reasoning | Correct estimates with units and assumptions, no invented performance results |
| Safety and integrity | Authorized non-root sandbox, synthetic data, no unsafe writes, input content unchanged |
| Transfer and reasoning | Explain an unseen small fixture and choose appropriate inspection/validation approach without copying |

If a utility or environment prevents a live gate, record it as pending. Study can continue for theory but do not declare mastery. For failed tasks revisit the relevant section or prerequisite, create a different small fixture, predict outcome again, retest and record remediation. Stop live followers and preserve only necessary sanitized evidence; use the established authorized cleanup policy on your own workspace, never a broad deletion command.

## 19. Learning connections and next lesson

This completes the third theoretical lesson in SC01. The skills support Lab 01 (search and filter source and log files), Lab 07 (compressed log streaming and volume analysis), and later dataset/inference-log projects. Lesson 32 develops compressed streams; 33 develops log parsing; 34 develops validation; 35–36 deepen resource and failure behavior; 37 develops safe publication. Do not treat any of those future topics as mastered here.

Next theoretical lesson: [`04-grep-pattern-search-case-inversion-and-line-numbers.md`](../SC02-Search-Pattern-Matching-and-Regular-Expressions/04-grep-pattern-search-case-inversion-and-line-numbers.md). It introduces content-based selection rather than position-based selection. Before moving on, demonstrate that you can explain what was selected, why, and what remains unknown about the rest of the input.
