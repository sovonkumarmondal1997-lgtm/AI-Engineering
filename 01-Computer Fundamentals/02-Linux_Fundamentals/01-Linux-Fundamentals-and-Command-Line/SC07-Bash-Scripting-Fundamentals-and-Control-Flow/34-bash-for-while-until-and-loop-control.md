# 34 — Bash `for`, `while`, `until` and Loop Control

| Curriculum context | Value |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `02-Linux_Fundamentals/` |
| Module | `01-Linux-Fundamentals-and-Command-Line/` |
| Subcategory | `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/` |
| Filename | `34-bash-for-while-until-and-loop-control.md` |
| Scheduled position | 35 of 62 (original lesson 34) |
| Level | Beginner → advanced within foundational Bash iteration |
| Suggested study effort | 100–150 minutes, plus independent practice and remediation |

## 1. Purpose and learning outcomes

A conditional statement selects a path once. A loop repeats a sequence of actions while a rule permits it. Imagine inspecting three synthetic dataset files before running a later engineering task. You could type the same inspection command three times, but a loop lets you specify the operation once and execute it for each eligible file. This reduces repetitive code, but it also magnifies mistakes: an incorrect target or an unbounded loop may repeat a failure hundreds of times. The goal is to develop *bounded, predictable, verifiable* iteration rather than merely shortening scripts.

After studying this lesson you should be able to:

- Trace initialization, condition evaluation, body execution, progress updates and termination.
- Choose a word-list `for`, arithmetic `for`, `while` or `until` based on the data and stopping rule.
- Preserve the exact argument boundaries of `"$@"`, including empty arguments and literal metacharacters.
- Safely iterate over a small private directory using a glob, distinguish no matches from a literal pattern, and handle filenames containing spaces.
- Read controlled text records using `IFS= read -r`, including a nonempty final record without a newline, and explain the effect of pipeline subshells.
- Use `break` and `continue` correctly in single and nested loops.
- Reason about iteration counts, off-by-one errors, invariants, progress, early exits and resource limits.
- Detect failures rather than trusting the overall loop's exit status; design explicit batch and retry contracts.
- Independently implement a finite read-only file-preview workflow, test success and failure paths, and verify that original inputs remain intact.

## 2. Prerequisites and scope

| Reference | What to reuse |
|---|---|
| [09 — Temporary resources](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private fixture creation. |
| [14 — Globbing](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) | Filename expansion, unmatched patterns. |
| [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Argument boundaries and literal data. |
| [16 — Streams](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) and [17 — Redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | Input redirection, stdout, stderr. |
| [18 — Pipes](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md) and [19 — Status and chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Pipeline context and status. |
| [24 — Arithmetic](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Integer updates. |
| [28 — Terminal input](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md) | Fixed formats and `read -r`. |
| [30 — Scripts](30-bash-scripts-shebang-execution-and-arguments.md), [31 — Parameters](31-bash-parameters-positional-arguments-and-shift.md) | Execution in child shells, positional arguments and `shift`. |
| [32 — Tests](32-bash-test-brackets-comparisons-and-exit-codes.md), [33 — Branching](33-bash-if-elif-else-and-case.md) | Numeric predicates, file tests, guard clauses, action allowlists. |

Reuse Stage 0 processes, filesystem, runtime and troubleshooting concepts. Follow the Stage 1 overview's admission, safe-command and mastery requirements. If you cannot explain why `[ 2 -lt 3 ]` succeeds, why `"$@"` is not `"$*"`, or why a quoted pathname can still be unauthorized, revise the linked lessons first. Study sequence: predict → trace → execute a small case → compare actual/expected → test a boundary and failure → explain → independently repeat.

Scope: local Bash loops over small controlled inputs. Functions, arrays, option parsers and detailed shell execution options belong to lessons 35–38; traps, debugging and security are developed later. Advanced NUL-delimited bulk processing belongs to Linux text/data processing. Do not turn this lesson into a parallel worker system, remote retry client, production scheduler or unbounded data parser.

## 3. The execution model of a loop

A loop is a compound command recognized by Bash's grammar. Reserved words such as `for`, `in`, `do`, `done`, `while` and `until` are not external commands. The shell parses the construct and repeatedly executes its body, expanding ordinary command arguments when needed. A builtin such as `printf` or `read` can execute in the shell; an external utility normally runs as a separate process and returns a status. A loop does not by itself create a new process or a new variable scope. Explicit subshells and pipeline execution contexts are separate rules.

```text
Initialization (if needed)
       |
       v
  Check condition / get next item ---- no more work ----> after loop
       |
       | permitted
       v
  Execute body ---- break -----------------------------> after loop
       |
       | normal completion or continue
       v
  Advance to next item / update state (as applicable)
       |
       +---------------------> next check
```

The progress step is conceptual: list `for` advances automatically; arithmetic `for` evaluates its update expression; `while` and `until` have no automatic counter update. In a `while`, `continue` jumps to the next condition check and skips later statements in the body, including any update you forgot to perform first.

| Form | Appropriate when | How the loop ends |
|---|---|---|
| `for name in words` | Finite known collection of items | Expanded list exhausted or early exit |
| `for ((...))` | Numeric iteration in Bash | Arithmetic condition becomes zero or early exit |
| `while condition` | Repeat while a command succeeds | Condition becomes nonzero or early exit |
| `until condition` | Repeat until a command succeeds | Condition becomes zero or early exit |

### 3.1 Progress and invariants

An invariant is a property that must remain true at a chosen point in each iteration. For a counter starting at 0 and increasing by 1 while less than 3, a useful invariant at each condition check is: `n` equals the number of completed iterations and lies between 0 and 3. A decreasing quantity, `3 - n`, is the number of remaining iterations. It reaches zero after three successful updates. If a branch skips the update, the reasoning fails. If a body blocks forever, a bounded iteration count alone cannot ensure termination.

For a positive step `s`, fixed start `a` and exclusive upper limit `b`, with no early exit or overflow, the count is zero when `a >= b`; otherwise it is the ceiling of `(b - a) / s`. For start 2, limit 9 and step 3, the values are 2, 5, 8; the next value 11 fails the check. `(9 - 2) / 3 = 7 / 3`, rounded upward to 3. This is a mathematical explanation, not Bash floating-point division. For inclusive conditions the boundary changes. Use small fixed integers in this lesson; never feed untrusted text directly to shell arithmetic (lesson 32).

## 4. Admission and fixture preparation

Use a dedicated normal-user Bash session inside an admitted Ubuntu VM, native Linux workspace, WSL 2 Linux home or suitable isolated container. Do not run as root or against production data, mounted Windows drives, shared repositories or another user's files. No network, GPU, package installation or cloud spending is needed. Use trusted command resolution and default options; a clean Bash started with `env -u BASH_ENV -u ENV bash --noprofile --norc` in the authorized lab avoids the ordinary startup files, but is not a security sandbox and does not erase every inherited setting. Use the approved lab profile, not an untrusted environment.

The Bash fences in this lesson form a sequential guided session unless described otherwise. Run each complete compound construct as one unit. Do not paste expected output, syntax templates or bad patterns. Stop on any unexpected failure; deliberate failures are labeled. `exit` in a generated script is executed by a child Bash, never by sourcing that script into your active shell.

```bash
id -u
bash --version
command -v bash sh mktemp mkdir printf cat head cmp ln rm rmdir ls
```

Confirm nonzero UID, trusted executables, authorized `$HOME`, no hostile concurrent writers and sufficient space (small text fixtures only). Missing tool: use installed help and paper traces, mark live practice pending. `help for`, `help while`, `help until`, `help break`, `help continue`, `help read`, `man bash` where available provide version-matched functional documentation. Do not elevate privileges.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-loops.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Proceed only if successful and the physical path is the newly created private directory beneath the admitted Linux home. Every write below is restricted to new files in that directory; do not rerun fixture creation against existing files. `umask 077` restricts permissions on new objects, not existing ones.

```bash
mkdir -- input output empty
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\n' > 'input/with space.txt'
printf 'dash\n' > input/-note.txt
printf 'hidden\n' > input/.hidden
printf '  alpha beta  \nback\\slash\n\nlast' > input/records.list
ls -la -- input output empty
```

Expected: three visible `.txt` files, one hidden file, one `.list` file; `empty` and `output` contain no ordinary files. The `records.list` fixture deliberately has an empty third record and a final record without a newline. All output examples below are documented expected results; compare with your own observations. There is no external dataset. Keep filenames and data small and synthetic.

## 5. Word-list `for` loops

Syntax template (not executable):

```text
for variable in item1 item2 ...; do
    command-list
done
```

The words after `in` are expanded once to establish the iteration list. Each element is assigned to the named variable in turn. Quoted literal values are single items; unquoted expansion may split and glob. Changing the variable or creating another matching file in the body does not rebuild the already expanded list. `do` begins the body and `done` ends it. A newline can replace the semicolon before `do`. The variable remains assigned after the loop if iterations occurred in the current shell; it is not automatically local. An empty list runs zero iterations.

```bash
for phase in prepare 'verify input' finish; do
    printf 'phase=<%s>\n' "$phase"
done
printf 'last=%s\n' "$phase"
```

Expected stdout:

```text
phase=<prepare>
phase=<verify input>
phase=<finish>
last=finish
```

Trace: first iteration assigns `prepare`; second assigns the whole two-word string; third assigns `finish`. There is no fourth element. The loop is sequential; it does not run three jobs concurrently. The fixed `%s` format avoids interpreting input as a format string.

### 5.1 Iterate over arguments, not words reconstructed from text

Use `for arg in "$@"` to preserve arguments. Omitting `in ...` (`for arg; do ...; done`) is equivalent to iterating over positional arguments in this form. `"$*"` joins them into one string; unquoted `$@` can split values and expand globs. Use a child Bash so the test does not replace the current shell's positional arguments.

```bash
bash -c 'for arg in "$@"; do printf "arg=<%s>\n" "$arg"; done' demo 'two words' '' '*' '-note'
bash -c 'count=0; for arg; do count=$((count+1)); done; printf "count=%s\n" "$count"' demo
```

Expected first four lines: `arg=<two words>`, `arg=<>`, `arg=<*>`, `arg=<-note>`. Second command prints `count=0`. `demo` is `$0`, not the first positional argument. A literal wildcard is data; the shell must not reinterpret it after quoted expansion. The angle-bracket display is illustrative, not a general serialization protocol for arbitrary strings.

### 5.2 Loop list versus mutable positional parameters

`shift` removes positional parameters, but does not change the `for` list already expanded. Use a separate `while` when your purpose is to consume arguments, not a mixture of both forms. The following controlled child-shell demonstration performs at most three shifts:

```bash
bash -c 'for arg in "$@"; do printf "item=%s remaining=%s\n" "$arg" "$#"; shift; done' demo a b c
```

Expected `item=a remaining=3`, `item=b remaining=2`, `item=c remaining=1`. This is a mechanism demonstration, not a recommended argument parser. For option parsing, defer to lesson 37.

## 6. Arithmetic `for` loops

Syntax (Bash-specific):

```text
for (( initialization; condition; update )); do
    command-list
done
```

The first expression is evaluated once. The second is checked before every iteration; arithmetic nonzero means true, zero means false. After a normal body or `continue`, the update executes before the next condition; `break` leaves without the update. This arithmetic truth convention differs from shell command status, where zero means success. An omitted arithmetic condition is treated as true; do not use that form for beginner practice. The three expressions may have side effects, so keep the structure simple.

```bash
for ((i=0; i<3; i++)); do
    printf 'i=%s\n' "$i"
done
printf 'after=%s\n' "$i"
```

| Check | Condition | Printed | Update |
|---|---|---|---|
| i=0 | 0 < 3, true | 0 | 1 |
| i=1 | 1 < 3, true | 1 | 2 |
| i=2 | 2 < 3, true | 2 | 3 |
| i=3 | 3 < 3, false | Nothing | None |

Expected: `i=0`, `i=1`, `i=2`, `after=3`. The arithmetic `i++` expression itself has the old value; as a standalone `((i++))` command when `i=0`, it returns status 1 even though `i` becomes 1. In the update slot of arithmetic `for`, it is not a standalone test of whether the loop should continue. Use `n=$((n+1))` for a simple assignment update in ordinary bodies. Lesson 38 addresses interactions with `errexit`.

```bash
for ((i=2; i<9; i+=3)); do printf '%s\n' "$i"; done
for ((i=3; i>0; i--)); do printf 'down=%s\n' "$i"; done
```

Expected 2, 5, 8, followed by `down=3`, `down=2`, `down=1`. The update must move in a direction that can make the condition false. Using `<=` rather than `<` when the start is zero gives one additional iteration if the limit is reachable. Do not build numeric loops using external `seq` unless that utility and exact bounds are actually appropriate: Bash arithmetic is clearer here and avoids generating an external list. Do not use arbitrary numeric input, huge counts or negative step arithmetic without a validated contract.

## 7. `while` — repeat while the condition succeeds

```text
while condition-command-list; do
    command-list
done
```

Bash evaluates the condition list before each iteration, using its last command's status. A status of 0 enters the body; a nonzero status ends the loop. A successful test is not printed `true`; it is communicated by status. Multiple commands in a condition list can hide an earlier failure, so prefer one clear predicate or explicit AND/OR semantics.

```bash
n=0
while [ "$n" -lt 3 ]; do
    printf '%s\n' "$n"
    n=$((n+1))
done
printf 'after=%s\n' "$n"
```

Expected `0`, `1`, `2`, `after=3`. The condition is evaluated four times. It is a pre-test loop: if the initial condition is false, no body executes.

```bash
n=5
while [ "$n" -lt 3 ]; do
    printf 'unexpected\n'
    n=$((n+1))
done
printf 'zero-iteration-status=%s\n' "$?"
```

Expected `zero-iteration-status=0` and no `unexpected`. Zero iterations can be correct, but it can also indicate a configuration bug. The loop's successful status does not establish that any work took place.

Consume a finite positional list in a child shell; guard `shift` with the count:

```bash
bash -c 'while [ "$#" -gt 0 ]; do printf "consume=<%s>\n" "$1"; shift || exit 2; done; printf "remaining=%s\n" "$#"' demo 'two words' '' '*'
```

Expected three records (`two words`, empty, `*`) and `remaining=0`. Each successful shift decreases the remaining count by one. If you needed to retain all original arguments, use a list `for` rather than consuming them.

## 8. `until` — repeat until the condition succeeds

```text
until condition-command-list; do
    command-list
done
```

`until` executes the body while the condition status is nonzero, and stops when the condition succeeds. It is also pre-test; it may run zero times. It does not automatically implement a timeout or distinguish temporary failure from permanent error. Use only conditions whose status semantics you understand.

The roadmap's counter sequence combines the two forms:

```bash
n=0
while [ "$n" -lt 3 ]; do printf '%s\n' "$n"; n=$((n+1)); done
until [ "$n" -eq 4 ]; do n=$((n+1)); done
printf 'end=%s\n' "$n"
```

Expected `0`, `1`, `2`, `end=4`. When `until` starts, `n=3`; the equality test is false, so it increments once. The next test succeeds. If `n` were already 5 and you kept increasing it toward an equality target of 4, you would not have a valid progress argument. Prefer a monotonic inequality guard plus validated start/limit where appropriate. Never run that broken variant.

### 8.1 Bounded retry model — simulation, not a real service

A retry should have a budget, a retryable condition, an explicit terminal outcome and a plan for elapsed time. This model uses synthetic status codes: success 0, retryable 75, any other nonzero permanent for this example. These are chosen contracts, not universal meanings of every program's statuses. A real operation may be unsafe to repeat (e.g. duplicate writes or payments); retry only known idempotent or otherwise safely deduplicated operations. Do not retry authorization errors or invalid input blindly.

```bash
bash -c '
max=3
attempt=0
result=75
while [ "$attempt" -lt "$max" ]; do
    attempt=$((attempt+1))
    if [ "$attempt" -eq 2 ]; then result=0; else result=75; fi
    printf "attempt=%s status=%s\n" "$attempt" "$result"
    case "$result" in
        0) break ;;
        75) : ;;
        *) exit "$result" ;;
    esac
done
exit "$result"
'
printf 'retry-status=%s\n' "$?"
```

Expected `attempt=1 status=75`, `attempt=2 status=0`, `retry-status=0`. This loop simulates an eventual success using arithmetic and an assignment, not a real external request. A failure-only simulation is deliberately bounded:

```bash
bash -c '
attempt=0
while [ "$attempt" -lt 3 ]; do
    attempt=$((attempt+1))
    printf "attempt=%s status=75\n" "$attempt" >&2
done
exit 75
'
printf 'exhausted-status=%s\n' "$?"
```

Expected three diagnostics and `exhausted-status=75`. No `sleep` is necessary for the simulation; it does no actual polling. For real polling, require a per-attempt timeout, total deadline, bounded attempt count, appropriate delay/backoff and cancellation; check the tool and workload contract. For example, with at most 3 attempts each bounded to 2 seconds and at most two 1-second inter-attempt waits, the planned time budget is at most 8 seconds plus overhead, provided every bound is actually enforced. Do not infer a deadline from a loop count alone. Production retry/jitter, orchestration, distributed idempotency and service SLOs are downstream topics.

## 9. `break`, `continue` and nested loops

`break` leaves the innermost loop by default, skipping the rest of its body. `continue` skips the remaining commands in the current iteration and proceeds to the next iteration. With a positive literal count, `break 2` leaves two enclosing loops; `continue 2` continues the second enclosing loop (skipping the rest of the inner and outer bodies). Only use valid positive counts within the known nesting depth. Complex multi-level jumps reduce readability; prefer clear guard clauses and later functions when appropriate.

```bash
for item in a skip b stop c; do
    if [ "$item" = skip ]; then continue; fi
    if [ "$item" = stop ]; then break; fi
    printf 'processed=%s\n' "$item"
done
printf 'finished\n'
```

Expected `processed=a`, `processed=b`, `finished`. `skip` consumes one list item without printing, `stop` exits the loop; `c` is never reached. `break` is not `exit`: the shell continues after `done`.

```bash
n=0
while [ "$n" -lt 4 ]; do
    n=$((n+1))
    if [ "$n" -eq 2 ]; then continue; fi
    printf 'n=%s\n' "$n"
done
for ((i=0; i<3; i++)); do
    if [ "$i" -eq 1 ]; then continue; fi
    printf 'i=%s\n' "$i"
done
```

Expected `n=1`, `n=3`, `n=4`, `i=0`, `i=2`. The first loop updates before the `continue`, preventing a stuck counter. The second performs its arithmetic update even when `continue` is used. A counter update placed after a possible `continue` in an ordinary `while` is a frequent source of nontermination. Do not demonstrate that defect live.

```bash
for outer in A B; do
    for inner in 1 2 3; do
        if [ "$outer:$inner" = A:2 ]; then continue 2; fi
        if [ "$outer:$inner" = B:2 ]; then break 2; fi
        printf 'pair=%s:%s\n' "$outer" "$inner"
    done
    printf 'outer-end=%s\n' "$outer"
done
printf 'all-done\n'
```

Expected `pair=A:1`, `pair=B:1`, `all-done`. Neither `outer-end` is reached. With no early exits there would be 2 × 3 = 6 inner iterations; with this control flow there are four inner checks and two printed pairs. Use separate variables for nested loops. Reusing `i` for both arithmetic counters can corrupt outer progress. Draw the trace before coding a nested loop.

## 10. File iteration with globs — safe, bounded and explicit

### 10.1 Roadmap baseline

Filename expansion provides separate pathname words. The pattern itself is unquoted so Bash expands it; the loop variable is quoted when used. `input/*.txt` matches visible names in that directory, not hidden names or arbitrary descendants by default. A glob can match directories and symlinks as well as regular files. Check type and scope before reading; `-f` follows symbolic links, so test `-L` separately. A path prefix is not a security boundary against symlink or concurrent replacement attacks.

```bash
(
    export LC_ALL=C
    set +f
    unset GLOBIGNORE
    shopt -u failglob dotglob nocaseglob
    shopt -s nullglob
    for f in input/*.txt; do
        [ -L "$f" ] && continue
        [ -f "$f" ] || continue
        printf 'file=%s\n' "$f"
    done
)
```

Expected set: `file=input/-note.txt`, `file=input/sample.txt`, `file=input/with space.txt`. With the C locale on the tested Bash, that is also the order. Other locale or glob-sort settings can affect order. The subshell parentheses confine option and locale changes to this example. `set +f` enables filename expansion; `GLOBIGNORE`, `dotglob`, `nocaseglob`, `failglob` may otherwise change results. `nullglob` removes unmatched words. Verify the actual shell version and options rather than assuming every implementation has these features. For a small owned fixture, globbing is a practical enumeration mechanism; for a huge directory, the glob itself creates a potentially large list before the first iteration. A counter inside the loop does not bound that expansion cost. Large/hostile collections require a streaming or explicitly indexed design in later modules.

### 10.2 Empty directories and no matches

```bash
(
    set +f
    unset GLOBIGNORE
    shopt -u nullglob failglob
    for f in empty/*.txt; do printf 'default=<%s>\n' "$f"; done
    shopt -s nullglob
    count=0
    for f in empty/*.txt; do count=$((count+1)); done
    printf 'nullglob-count=%s\n' "$count"
)
```

Expected `default=<empty/*.txt>` and `nullglob-count=0`. Default Bash behavior leaves an unmatched pattern as a literal argument. With `failglob` enabled, expansion instead fails before the body executes. Do not enable it for unrelated commands in your personal shell. For a portable guarded loop, check for regular files (and reject links) inside the body; a no-match literal will ordinarily fail the file predicate. For a Bash script with an empty collection policy, use scoped or explicitly configured `nullglob` and a counter. Report a no-work state deliberately if the engineering contract requires one.

### 10.3 Type, whitespace, leading hyphens and newlines

Add only these fresh synthetic entries. The link points to a known fixture; it is not followed during inspection. The directory deliberately ends in `.txt`.

```bash
ln -s -- sample.txt input/link.txt
mkdir -- input/folder.txt
newline_name=$'input/line\nbreak.txt'
printf 'newline-name fixture\n' > "$newline_name"
(
    export LC_ALL=C
    set +f
    unset GLOBIGNORE
    shopt -u failglob dotglob nocaseglob
    shopt -s nullglob
    good=0
    skipped=0
    for f in input/*.txt; do
        if [ -L "$f" ] || [ ! -f "$f" ] || [[ "$f" == *$'\n'* ]]; then
            printf 'skip=%q\n' "$f" >&2
            skipped=$((skipped+1))
            continue
        fi
        printf 'accepted=<%s>\n' "$f"
        good=$((good+1))
    done
    printf 'good=%s skipped=%s\n' "$good" "$skipped"
)
```

Expected three accepted paths and `good=3 skipped=3`; the diagnostics identify the directory, symbolic link and newline-containing name. `%q` is a Bash diagnostic format representing values in shell-escaped form; its exact representation can vary. Never evaluate that output as code. The leading hyphen is safely contained in the `input/` prefix; use `--` with supporting external utilities too. Whitespace is valid pathname data, not inherently invalid. Newline filenames are valid on Linux but break a newline-delimited manifest; this lesson rejects them for that specific format. For arbitrary filenames, use NUL-delimited methods in the downstream data-processing module. NUL cannot occur in a Linux pathname component. Do not assume shell quoting validates permissions or path authorization.

### 10.4 Why not `for f in $(ls ...)`?

Do not execute these anti-patterns:

```text
for f in $(ls input); do ...; done
for f in $(cat input/records.list); do ...; done
for f in "input/*.txt"; do ...; done
```

The first two capture text, remove trailing newlines, perform unquoted field splitting and may perform filename expansion again. A single `with space.txt` can become multiple items, and a literal wildcard from data can expand against unrelated names. Quoting the entire command substitution avoids splitting but creates one aggregate string, not the original list. The last example quotes the pattern itself and therefore iterates one literal word. Use a glob for filenames, quoted `"$@"` for arguments and a `read` loop for text records. `ls` is intended for listing, not a reliable filename serialization format.

## 11. Stream iteration with `while IFS= read -r`

`read` is a Bash builtin. It reads a record from an input descriptor (stdin by default), assigns the specified variable, and returns a status. Default delimiter is newline. `IFS=` prevents field splitting/trimming for this single-variable input; `-r` preserves backslashes. A blank line is a successful empty record. EOF is a nonzero status; a final unterminated nonempty record can still be assigned even though `read` returns failure. Other failures (e.g. read errors or timeouts with relevant options) are not universally distinguishable from EOF by checking only nonzero. Do not use these simple teaching loops to certify arbitrary damaged or hostile streams.

```bash
count=0
while IFS= read -r line; do
    count=$((count+1))
    printf 'record=%s <%s>\n' "$count" "$line"
done < input/records.list
printf 'count=%s\n' "$count"
```

Expected:

```text
record=1 <  alpha beta  >
record=2 <back\slash>
record=3 <>
count=3
```

The last `last` record lacks a newline; the simple condition does not enter the body for it. For known small text fixtures where that final partial record is valid data, use:

```bash
count=0
while IFS= read -r line || [ -n "$line" ]; do
    count=$((count+1))
    printf 'record=%s <%s>\n' "$count" "$line"
done < input/records.list
printf 'count=%s\n' "$count"
```

Expected the preceding three records plus `record=4 <last>` and `count=4` instead of 3. At EOF with no remaining text, both tests fail and the loop stops. This is a line-oriented text example, not a binary parser. Bash variables cannot faithfully represent embedded NUL bytes; CSV with quoted multiline fields, structured JSON and arbitrary binary files need suitable parsers in later modules. The sample is a regular, trusted, nonchanging file of a few bytes. For unbounded stdin, pipes, device files, enormous lines or slow producers, use a design with explicit byte/record/time limits, input format checks and reliable read-error handling. A count limit alone cannot bound the time or memory of a single read.

### 11.1 Why redirect the loop instead of piping into it?

Under normal Bash pipeline behavior, the last command of a pipeline also runs in a subshell (unless the `lastpipe` option applies with job control off). State changes there generally do not reach the parent. Redirection feeds the loop directly without creating that pipeline context.

```bash
(
    shopt -u lastpipe
    count=0
    printf 'a\nb\n' | while IFS= read -r line; do count=$((count+1)); done
    printf 'parent-count=%s\n' "$count"
)
count=0
while IFS= read -r line; do count=$((count+1)); done < input/sample.txt
printf 'redirected-count=%s\n' "$count"
```

Expected `parent-count=0`, `redirected-count=3`. Not every shell implements pipeline context identically; avoid depending on a shell option to keep counters in the parent when ordinary redirection suffices. A command inside the loop that reads from stdin can consume subsequent records; do not add such commands casually. Use a dedicated input descriptor or explicit input redirection for the other command when needed (descriptor mechanics from lesson 16; more elaborate streaming is deferred).

### 11.2 Opening failure and bounded record counts

```bash
(
    while IFS= read -r line; do printf '%s\n' "$line"; done < input/missing.list
    printf 'missing-open-status=%s\n' "$?"
)
```

Expected diagnostic about a nonexistent file and a nonzero status (1 in the tested Bash). No records are printed. Redirection must succeed before the loop runs. In a real CLI, treat opening failure explicitly instead of continuing with a misleading success. Also consider empty files: an empty but valid input may be acceptable or a data-contract failure. For a simple bounded preview of a known small file, stop after two records:

```bash
count=0
while IFS= read -r line; do
    printf 'preview=<%s>\n' "$line"
    count=$((count+1))
    if [ "$count" -eq 2 ]; then break; fi
done < input/sample.txt
printf 'previewed=%s\n' "$count"
```

Expected `preview=<alpha>`, `preview=<beta>`, `previewed=2`. It does not establish that the entire file was validated. A `break` from a pipeline consumer may cause the producer to receive SIGPIPE; pipeline error handling is a separate lesson. Here the input is a regular file.

## 12. Loop exit statuses and reliable batch contracts

Bash's ordinary word-list `for`, `while` and `until` report the last executed body command's status, or zero if no body executed. Arithmetic `for` likewise reports the last body status (zero when no body executes in normal valid cases; an invalid arithmetic expression can fail). The loop-condition failure that ends an ordinary `while` is not itself reported as the loop's failure. A `break` or `continue` may be the last successful command; neither proves that the earlier work succeeded. Always capture `$?` immediately or use `if command; then ...; else rc=$?; ...; fi`.

```bash
for item in fail pass; do
    if [ "$item" = fail ]; then false; else true; fi
done
printf 'last-body-status=%s\n' "$?"
for item in fail; do false; done
printf 'failed-body-status=%s\n' "$?"
until true; do printf 'unexpected\n'; done
printf 'no-body-status=%s\n' "$?"
```

Expected `last-body-status=0`, `failed-body-status=1`, `no-body-status=0`. The first example intentionally demonstrates a hidden failure. A loop that prints a summary after an error may also return zero as the summary succeeded. Explicitly define your policy:

| Policy | When suitable | Evidence |
|---|---|---|
| Fail fast | Dependent work, invalid input, or unsafe state | Stop on first failure; preserve its status and record partial work. |
| Continue and aggregate | Independent read-only checks when partial results are useful | Track counts and failures; return nonzero if required items failed. |
| Skip by policy | Clearly out-of-scope items such as directories in a file inventory | Track skipped count and reason; do not confuse skipped with successful. |
| Retry boundedly | Explicitly retryable and safe-to-repeat operation | Record attempts, terminal status, elapsed budget, no duplicate side effects. |

```bash
bash -c '
failed=0
succeeded=0
for item in good bad good; do
    if [ "$item" = good ]; then
        succeeded=$((succeeded+1))
    else
        failed=$((failed+1))
        printf "rejected=%s\n" "$item" >&2
    fi
done
printf "succeeded=%s failed=%s\n" "$succeeded" "$failed"
if [ "$failed" -gt 0 ]; then exit 1; fi
exit 0
'
printf 'batch-status=%s\n' "$?"
```

Expected `rejected=bad` on stderr, `succeeded=2 failed=1` on stdout and `batch-status=1` in the parent. This models independent outcomes with a counter; it does not execute a workload. State the invariant: successful plus failed equals processed items in this example. A richer implementation might also track skipped items and distinguish invalid requests from operational failures. Do not use `set -e` as a substitute for an explicit contract; detailed behavior belongs to lesson 38.

## 13. Guided integration — bounded file-preview CLI

### 13.1 Problem and contract

Create `output/preview-batch.sh`, a small read-only tool that previews the first line of a finite list of explicitly admitted synthetic files. It demonstrates preflight validation using one `for`, then actual reads with another. Do not use it on real data. The caller must start from the known lab root in a private single-user directory, with no symlink replacement or concurrent changes. This is not a comprehensive security sandbox. The names are fixed, not arbitrary paths; the containing directory is checked as well. There are at most 6 requested items, including duplicates. Duplicates deliberately repeat the preview; no deduplication or advanced data structures. `--help` is the sole standalone help argument. Usage failures exit 2 with diagnostics and no stdout; missing/inaccessible/incorrect-type admitted fixtures are operational failures (status 1, no stdout during preflight). Read failures propagate the original status; earlier successful output may already exist, so callers must reject partial output on nonzero. Empty file preview is permitted: label only; empty content is not proof of error. The specific synthetic files are nonempty.

```text
args -> help / count check
     -> validate every name and fixture (no preview yet)
     -> for each validated item: print label -> head -n 1 -> check status
     -> summary diagnostic -> success status
```

Safety: no `eval`, no dynamic command execution, no user-chosen arbitrary path, no recursive discovery, no privileged access. Use fixed format strings. `head` limits lines, not bytes of a single line; all inputs here are known small regular files. A precheck cannot prevent a concurrent writer from swapping the file; that threat is outside this exercise. In real workloads use stronger isolation and input-size/error-handling contracts.

### 13.2 Implementation

Create only the named new file in `output`; stop if it already exists. The heredoc is quoted so the parent shell writes literal script text. Run using `bash`, not `source`; permission changes are unnecessary.

```bash
cat > output/preview-batch.sh <<'SCRIPT'
#!/usr/bin/env bash
# Bounded read-only preview for this private lab only.
shopt -u nocasematch
if [ "$#" -eq 1 ] && [ "$1" = --help ]; then
    printf 'usage: bash output/preview-batch.sh NAME... (1..6)\n'
    exit 0
fi
if [ "$#" -lt 1 ] || [ "$#" -gt 6 ]; then
    printf 'expected 1..6 names\n' >&2
    exit 2
fi
if [ -L input ] || [ ! -d input ]; then
    printf 'invalid input directory\n' >&2
    exit 1
fi
# Validate the complete argument list before printing any preview.
for name in "$@"; do
    case "$name" in
        sample.txt|'with space.txt'|-note.txt) : ;;
        *) printf 'unsupported name\n' >&2; exit 2 ;;
    esac
    path="input/$name"
    if [ -L "$path" ] || [ ! -f "$path" ] || [ ! -r "$path" ]; then
        printf 'unavailable fixture: %s\n' "$name" >&2
        exit 1
    fi
done
processed=0
for name in "$@"; do
    printf 'file=%s\n' "$name" || exit 1
    if head -n 1 -- "input/$name"; then
        processed=$((processed+1))
    else
        rc=$?
        printf 'preview failed: %s (status=%s)\n' "$name" "$rc" >&2
        exit "$rc"
    fi
done
printf 'processed=%s\n' "$processed" >&2 || exit 1
exit 0
SCRIPT
bash -n output/preview-batch.sh
```

The case patterns are fixed and case-sensitive (`nocasematch` disabled). They reject empty names, traversal, wildcard data, unsupported links and unknown options. Count is bounded before work; the loop cannot exceed six previews under the stated conditions. The `head` read status is captured before another command overwrites it. A label might already have been printed when a read fails, so the script is not an atomic output transaction. Later job-runner work can stage and verify outputs before publishing. `bash -n` checks syntax, not all behavior. Run actual tests.

### 13.3 Verify success and failure without trusting exit status alone

```bash
bash output/preview-batch.sh sample.txt 'with space.txt' -note.txt > output/actual.txt 2> output/diag.txt
rc=$?
printf 'preview-status=%s\n' "$rc"
printf 'file=sample.txt\nalpha\nfile=with space.txt\none\nfile=-note.txt\ndash\n' > output/expected.txt
printf 'processed=3\n' > output/expected-diag.txt
cmp -- output/expected.txt output/actual.txt && cmp -- output/expected-diag.txt output/diag.txt
printf 'compare-status=%s\n' "$?"
```

Expected status 0 and byte-for-byte agreement for both streams. Read the files if comparison fails; do not overwrite expected bytes merely to make the test pass. Verify original data independently in the cleanup section. For deliberate bad requests use fresh output names:

```bash
bash output/preview-batch.sh sample.txt '../outside.txt' > output/rejected.txt 2> output/rejected-diag.txt
printf 'rejected-status=%s\n' "$?"
[ ! -s output/rejected.txt ] && printf 'no-preview-before-rejection\n'
cat -- output/rejected-diag.txt
bash output/preview-batch.sh --help
```

Expected `rejected-status=2`, `no-preview-before-rejection`, diagnostic `unsupported name`, then usage. The first valid name did not cause a preview before the second invalid name was rejected. This two-phase structure is useful when validation must precede side effects, although filesystem state could still change after validation. The output redirections create/truncate only named synthetic files; those shell actions happen before the script runs. “No stdout” here means the capture file has no bytes, not that the shell created no file.

Additional test matrix (execute independently with the script, recording streams and status; use fresh capture paths or direct terminal observations):

| Input/condition | Expected |
|---|---|
| One `sample.txt` | 0; label and alpha; processed=1 diagnostic |
| `sample.txt` twice | 0; repeated label/alpha; processed=2 |
| Six valid names | 0; six records in caller order |
| Seven valid names | 2; no stdout |
| No arguments | 2; no stdout |
| Empty string | 2; no stdout |
| Literal `*` (quoted) | 2; no stdout |
| `link.txt`, `folder.txt`, `.hidden` | Each rejected (2) by name allowlist |
| `SAMPLE.TXT` | 2; no stdout |
| `--help` plus another operand | 2; no stdout |
| Admitted file missing, unreadable, or replaced by symlink | 1; no stdout during preflight; reason on stderr |
| Admitted regular file exists but reader fails after validation | Nonzero reader status; partial output possible; diagnostic |

The last two scenarios are designed checks, not instructions to modify your original fixture or system PATH. Reproduce on a separate disposable copy only with explicit authorization, backup/restore plan and known synthetic targets; otherwise reason on paper and mark unexecuted. For a reader failure, a controlled test double (a trusted local test fixture that returns a known code) may be used in a dedicated test harness under supervision; never replace system `head` or import unknown executables. More detailed test harness design comes later.

## 14. Troubleshooting and environment compatibility

| Symptom | Likely cause and diagnostic | Corrective approach |
|---|---|---|
| Prompt continues with `>` | Unclosed loop or quote | Cancel the incomplete input with Ctrl-C in the owned lab shell; check `do`/`done`, quotes and separators. |
| One iteration with `*.txt` | Quoted pattern or unmatched default glob | Inspect pattern in private fixture, enable scoped `nullglob` or use a type guard. |
| A path splits at a space | Unquoted variable or `$(ls ...)` | Iterate a glob, quote the item; use `"$@"` for argument lists. |
| Unexpected count | Off-by-one, wrong increment or `continue` skips update | Trace zero/one/max inputs and all progress paths. |
| Counter resets after pipe | Pipeline subshell context | Redirect input into loop; do not assume `lastpipe`. |
| Final line lost | No terminating newline | For known text input, include nonempty partial final record if contract allows. |
| Backslash/space lost | `read` without `-r` or default IFS | Use `IFS= read -r line` and fixed `printf` format. |
| Link appears as regular file | `-f` follows links | Reject `-L` first and verify path authorization; checks are not race-proof. |
| Script prints errors yet returns 0 | Last command succeeds or no body runs | Capture original status and enforce explicit failure contract. |
| Repeated failure never stops | No budget or progress | Stop owned task if safe; impose validated bound, correct condition and deadline. |
| `for ((...))` syntax error | Wrong interpreter (e.g. dash) | Invoke Bash or implement a portable counter `while`. |
| Data values interpreted as options | Unvalidated leading hyphen | Use fixed allowlists, explicit path prefix and `--` where supported. |

For a runaway *owned foreground lab process*, Ctrl-C normally interrupts its foreground process group when terminal signal processing is enabled; it is not a universal termination guarantee. Check the job/session as taught in lesson 25. Do not signal unknown processes or close a terminal containing valuable work. Never intentionally run infinite examples. If terminal state is faulty, reuse lesson 29 rather than changing unrelated settings. Diagnose minimal reproducer: predict one iteration, inspect argument boundaries, test the predicate independently, trace progress on paper, then check status and resulting state. Avoid shell traces on real secrets.

### 14.1 Portable subset

`for name in "$@"`, `while`, `until`, `break`, `continue`, `[ ... ]`, `$(...)` and arithmetic expansion `$((...))` are established shell-language facilities supported by common POSIX-style shells. Arithmetic `for ((...))`, `[[ ... ]]`, `shopt`, `$'...'` on older shells/standards and Bash `printf %q` are not a safe universal deployed-sh baseline. Check the intended shell and installed version; newer standards may add facilities before installed implementations support them. GNU utility flags also vary. Bash scripts should be run by Bash, not assumed to work under `sh`.

```bash
sh -c 'n=0; while [ "$n" -lt 3 ]; do printf "%s\n" "$n"; n=$((n+1)); done'
```

Expected 0, 1, 2 on the admitted compatible `sh`. A successful test of one `sh` implementation does not certify every platform. Ubuntu VM, native Linux and WSL 2 generally support Bash when installed; a minimal container may lack Bash or GNU utilities. Noninteractive examples do not require a TTY, but the lab still needs normal-user permission and a writable isolated Linux directory. Do not install packages just to force a pass; use documented fallback and mark the live portion pending. Defer detailed shell-versus-Python selection to lesson 42.

## 15. Engineering applications and trade-offs

| Context | Appropriate foundational use | Boundary |
|---|---|---|
| Software/backend | Inspect a few named fixtures, run a fixed local check set | Not a replacement for a test runner or structured API client. |
| Data engineering | Enumerate a small private batch, count accepted records | Do not parse CSV/JSON or arbitrary filenames with whitespace splitting. |
| DevOps/SRE/platform | Run known read-only checks with explicit outcomes | No unbounded polling, fleet changes or privilege escalation. |
| ML/MLOps | Inspect tiny synthetic experiment inputs and validate a fixed set of run labels | No GPU training loops, large dataset scanning or model scheduling yet. |
| Generative AI/agentic systems | Bound local tool attempts and preserve failure evidence | Real agent budgets, tool authorization, idempotency and cost controls require additional architecture. |
| Cloud/AI infrastructure | Reason about attempt counts and per-action limits | Avoid real network/API calls; repeated requests can incur costs or side effects. |

A Bash loop is often convenient for composing small CLI operations. Each external utility may introduce process startup and I/O overhead; running it per line of a huge file can be much slower than a suitable streaming tool. A glob materializes a list; a redirected `read` loop processes one record at a time but still needs bounds on record sizes and input duration. Nested loops multiply possible work. For 6 files with at most 3 attempts each, at most 18 attempts occur if every attempt terminates and both limits are enforced; a separate deadline is still necessary. Prefer the simplest auditable sequential workflow until evidence justifies additional complexity. Do not introduce concurrency just to improve a small fixture exercise. For rich data structures, complex validation and large pipelines, the downstream data-processing and programming curriculum provides more suitable tools.

## 16. Independent practice — no complete solutions supplied

Attempt these in a fresh private fixture, or use paper reasoning when tools are unavailable. Keep the work bounded and read-only; no external data or system changes. Record predictions, actual output/status, and differences. Do not copy the guided implementation as a substitute for solving the task.

1. **Argument recorder:** accept at most four arguments; preserve their order, empties and whitespace. Print one record per argument with an index starting at 1. Zero args is valid with count zero. Reject five args before any record. Test `'a b'`, `''`, `'*'`, `'-n'`, and zero args. Explain why an omitted `in` list is equivalent here.
2. **Counter trace:** print 2, 4, 6, 8 in a `while` and then in an arithmetic `for`; use a different starting point for an `until` example. Prove the termination condition and trace the check at the boundary. Do not use an unbounded variant.
3. **Filtered inventory:** in a new directory create a file with a space, a regular file with a leading hyphen, an empty subdirectory ending `.txt`, and a known local symlink. Report counts of accepted, skipped and total matching candidates. Reject newline filenames if using line records. Test empty directory. Show that the original fixture remains unchanged.
4. **Text record audit:** construct a new four-record text file containing a blank line, surrounding spaces, backslashes and a final record without newline. Count records and print a bounded preview (maximum three). Separately test a full count. Explain the behavior when an empty file is supplied. Do not claim arbitrary I/O errors can be treated as EOF.
5. **Nested control-flow trace:** for two outer values and three inner values, skip one inner value, exit both loops when a specified pair appears, and record what was not executed. Use a paper trace first. Explain whether a function would make multi-level jumps clearer later.
6. **Retry simulation:** design a local fixed three-attempt budget; simulate (a) immediate success, (b) success on final attempt, (c) permanent failure on first attempt, (d) all attempts exhausted. Return the simulated terminal status and count exactly. No external operations or sleep necessary. Explain how a real attempt could exceed the intended total deadline.
7. **Independent batch preview:** design a new allowlist of three different small synthetic text files; set a maximum of four arguments; preflight every name before reading. Define help, invalid and operational failure statuses and whether partial stdout is acceptable. Test spaces, empty input, duplicate name, max+1, invalid name after valid name, missing fixture and a documented reader failure. Verify actual bytes and original inputs, not just the exit code. Do not implement functions/arrays yet unless you already know them; those are next lessons.

### Reasoning checks (answer before requesting feedback)

- Why are the conditions of `while` and `until` evaluated one more time than the successful iteration count when there is no early exit?
- What is the difference between arithmetic true and command success? Why can `((n++))` return 1 even though the update happens?
- What happens to `"$@"` when there are zero arguments? What about a single empty argument?
- Why can a `for` loop process one literal unmatched pattern? How does `nullglob` change it?
- Does `-f` reject all symlinks? Does quoting make a path authorized?
- Why is a blank record not EOF? Why does a final record without newline need special consideration?
- When does `continue` in a `while` prevent progress? How is arithmetic `for` different?
- What exit status should a zero-iteration loop report? Why might your CLI still reject zero items?
- Why does a successful last body command fail to prove all iterations succeeded?
- Can a limit of three attempts alone guarantee the workflow completes within three seconds? Justify.

## 17. Evidence, cleanup and mastery gate

For each exercise keep a local sanitized record: Bash version, admitted environment, fixture manifest, expected output and status, actual output/status, counts, why differences occurred, recovery, and remaining limitations. Label outputs `documented expected`, `simulated` or `observed (learner lab)`. Do not claim a practical pass for paper traces or a supplied solution. Never publish username, hostname, actual home path, real datasets, credentials or unrelated history. Record the exact shell options if behavior differs. Review test results independently; a printed "processed" count must agree with output and contract.

Verify preservation of the three original files and the line fixture using expected synthetic bytes and `cmp`. The pipelines below compare a small known producer's stdout to the file using GNU `cmp -`; producer failures are not exhaustively handled by this teaching comparison, so verify the fixed producer and both resulting files if there is any unexpected outcome.

```bash
printf 'alpha\nbeta\ngamma\n' | cmp -- - input/sample.txt &&
printf 'one\n' | cmp -- - 'input/with space.txt' &&
printf 'dash\n' | cmp -- - input/-note.txt &&
printf '  alpha beta  \nback\\slash\n\nlast' | cmp -- - input/records.list &&
printf 'original-fixtures-match\n'
```

Expected `original-fixtures-match` and status 0. If a check fails, stop and investigate; retain sanitized evidence. Verify that the lab root is still the authorized directory using `pwd -P`, inspect entries with `ls -la`, and check the known `newline_name` value. After verification, manually remove only these exact files created during the guided sequence. The `rm` and `rmdir` operations remove names and are irreversible without backups; use a disposable fixture and only perform them when ready to discard the test data. No recursion, wildcards, force flags, privilege escalation or cleanup of unknown items. If you created other files independently, leave them and inspect rather than broadening deletion. The following block assumes the guided sequence was completed; if it was not, adapt only by manually selecting explicitly known existing fixtures. Stop on unexpected failure.

```bash
pwd -P
ls -la -- input output empty
```

Only after confirming that you are inside the newly created lab and that each named item belongs to this exercise, run the following **one command at a time**, answering the interactive confirmation only for verified synthetic names. If you decline any prompt, do not continue to directory removal until inspection is complete. Bash's `$'...'` syntax here denotes the one known newline-containing path. Removing the known symlink removes the link itself, not its target.

```bash
rm -i -- input/link.txt input/sample.txt 'input/with space.txt' input/-note.txt input/.hidden input/records.list $'input/line\nbreak.txt'
rm -i -- output/preview-batch.sh output/actual.txt output/diag.txt output/expected.txt output/expected-diag.txt output/rejected.txt output/rejected-diag.txt
rmdir -- input/folder.txt input output empty
```

Verify the lab is empty (including hidden entries). Check `$lab` still identifies the exact created directory, then leave it and remove only that empty directory. Do not run the second command unless `cd` succeeds and you have verified the path. `rmdir` refuses nonempty directories; do not replace it with recursive removal.

```bash
ls -la -- .
cd -- "$HOME" && rmdir -- "$lab"
[ ! -e "$lab" ] && [ ! -L "$lab" ] && printf 'lab removed\n'
```

Close the dedicated lab shell only after verifying you are not ending an unrelated session. If a command fails, inspect what remains and retain evidence; there is no requirement to delete unexpected files. Do not remove directories or files that were not created for this lesson.

### Mastery gate

The following is a proposed lesson-level checklist supplementing the module's existing mastery gates, not a replacement for them. Mark each item demonstrated, needs revision or pending. Safety failures require remediation before advancement.

| Competency | Required independent evidence |
|---|---|
| Loop selection and trace | Correct zero/one/multiple iteration traces for all three forms, including arithmetic `for`. |
| Argument boundaries | Preserve spaces, empty values and literal glob, reject excessive count. |
| Filename iteration | Handle empty glob, link, directory, leading hyphen and whitespace with no unauthorized reads. |
| Record handling | Correct count and preview of blank, backslash, whitespace and final unterminated text record. |
| Progress and control | Explain `break`, `continue` and nested behavior; demonstrate finite progress on every path. |
| Status contract | Detect a hidden failure and explicitly report nonzero aggregate or fail-fast outcome. |
| Independent workflow | Implement and test own bounded batch preview with exact expected bytes, status and input-preservation evidence. |
| Safety and portability | Explain scope, non-root operation, resource bounds, Bash-specific syntax and no unsupported universal claims. |

If any criterion is pending, revisit the matching section and run a new independent fixture. A script that executes successfully is not sufficient evidence of correct behavior. Do not advance merely because you read this file.

## 18. Curriculum handoff

Next study [35 — Bash functions, local variables and return status](35-bash-functions-local-variables-and-return-status.md). Refactor repeated validations and preview logic into reusable components there, without confusing function status and stdout. [36 — Arrays](36-bash-indexed-and-associative-arrays.md) builds safe collections; [37 — getopts](37-bash-getopts-and-script-help.md) develops stable CLI interfaces; [38 — Error handling](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) revisits status propagation. Later [Lab 06](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) integrates these capabilities and [Project 02](../Projects/02-interactive-dataset-file-organizer-with-safe-bash.md) applies bounded batch processing to a synthetic dataset workflow. Project 03 reuses explicit failure and retry reasoning but is not a distributed scheduler. Complete the corresponding mastery checks and remediate gaps before claiming readiness.
