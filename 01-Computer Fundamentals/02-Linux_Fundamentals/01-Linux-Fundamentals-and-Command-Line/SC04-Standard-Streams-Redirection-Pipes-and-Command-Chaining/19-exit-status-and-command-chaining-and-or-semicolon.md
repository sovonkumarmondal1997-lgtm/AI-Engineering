# 19 — Exit Status and Command Chaining: AND, OR, and Semicolon

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/`

## 1. Purpose and learning objectives

Imagine preparing a dataset before launching an experiment. The preparation command fails, but the next command still launches the experiment using stale data. The terminal prints a reassuring message and the overall command list returns zero. This is a control-flow defect, not necessarily a defect in either individual utility.

After this lesson you should be able to:

- Interpret exit statuses independently of stdout, stderr and resulting filesystem state.
- Capture `$?` immediately and preserve it for later reporting.
- Construct sequential lists with `;` and conditional lists with `&&` and `||`.
- Predict short-circuit behavior, operator precedence and the status of a complete list.
- Explain why `A && B || C` is not a general if-else statement.
- Gate dependent actions, preserve meaningful failures, and verify actual outcomes.
- Recognize pipeline-status limitations and choose a safe troubleshooting strategy.

Advanced here means reliable local command composition. Full conditional syntax belongs to lessons 32–33; comprehensive script error handling belongs to lesson 38. Do not use this lesson to deploy real systems.

## 2. Prerequisites and study method

| Earlier lesson | Reuse |
|---|---|
| [04 — Command syntax and exit status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Immediate status capture and command-specific conventions. |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Consult local help and manual pages. |
| [07 — Navigation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | Verify the working directory before writes. |
| [09 — Temporary resources](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Create a private lab. |
| [10 — Safe file operations](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | Preserve sources and inspect destinations. |
| [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Protect data and argument boundaries. |
| [16 — Standard streams](16-stdin-stdout-stderr-and-file-descriptors.md) | Distinguish stdout, stderr and status. |
| [17 — Redirection](17-redirection-append-here-documents-and-here-strings.md) | Understand when files are opened. |
| [18 — Pipes](18-pipes-tee-and-command-composition.md) | Predict aggregate pipeline status. |

Reuse Stage 0 Boolean reasoning, processes and runtime concepts; do not confuse a Boolean value with the numeric representation of shell success. Follow Stage 1 admission and safe-command policies. Predict which commands will run, predict the status, inspect help, execute one bounded example, verify bytes and state, then explain any discrepancy. Reproduce failures deliberately only in synthetic fixtures.

## 3. Exit status: the control-flow signal

A foreground command provides an outcome to the shell. For an external process, the kernel reports termination information to its parent; Bash derives a numeric status. Builtins can produce statuses without a separate process. Status is not a byte written to fd 1 or fd 2.

```text
                shell starts or invokes command
                              |
                   command executes or fails
                  /             |             \
            stdout bytes    stderr bytes    termination/status
                  |             |             |
              result data    diagnostics    shell decides next step
```

| Status in Bash | Typical interpretation |
|---|---|
| 0 | Success, or a true predicate. |
| 1 | False predicate or failure, depending on command. |
| 2 | Often usage error; consult the command contract. |
| 126 | Command found but cannot be executed. |
| 127 | Command not found in ordinary resolution. |
| 128 + N | Bash convention for termination by fatal signal N. A program can also explicitly return the same number. |

Bash exposes statuses in the range 0–255. Do not infer an exact root cause from the number alone. A predicate such as `test -f path` returning nonzero can simply mean that the required regular-file condition is not satisfied. It does not explain whether the path is absent, inaccessible or of another type. `true` and `false` are convenient status-only commands; Bash's `false` returns 1, but portable logic should generally check zero versus nonzero.

### 3.1 Capturing the status

`$?` expands to the most recent foreground pipeline status. Save it before another command changes it. An ordinary assignment such as `rc=$?` saves the old value but itself normally returns zero. A later `printf` can succeed even if the original command failed. Quote the saved value when printing it with a fixed format. A saved variable is an ordinary value, not a live link to the original command.

Example mental trace:

| Step | New `$?` | Saved `rc` |
|---|---:|---:|
| `false` | 1 | — |
| `rc=$?` | 0 | 1 |
| `printf '%s\n' "$rc"` (successful output) | 0 | 1 |

A zero status is necessary for many workflows but insufficient to prove the result is correct. An empty output file, incorrect schema or wrong input path can still accompany success. Verify the application contract separately.

## 4. Command-list operators

Use the following as syntax templates; A and B are placeholders for commands or pipelines, not literal commands to execute.

| Syntax | When B executes | List result |
|---|---|---|
| `A ; B` | After A completes, regardless of its ordinary status | B's status if reached |
| `A && B` | Only when A returns zero | A's nonzero status if B skipped; otherwise B's status |
| `A \|\| B` | Only when A returns nonzero | A's zero status if B skipped; otherwise B's status |

An ordinary newline can separate complete sequential commands. A newline immediately after `&&` or `||` can continue an unfinished list. These are shell control operators, not arguments sent to the utility. Quoting or escaping them changes their meaning to literal data. Unlike `|`, they do not connect streams; unlike `&`, these examples do not start background jobs.

The rules assume a foreground list parsed successfully in a shell that remains running, with no automatic-exit option or trap interrupting it. A syntax error, `exit`, fatal expansion error or shell termination can stop later execution. Lesson 38 explains `errexit` and its exceptions; do not infer unconditional continuation from a semicolon in every environment.

### 4.1 Short-circuit execution

```text
Run A -> status zero? -- yes --> && runs B; || skips B
                      -- no  --> && skips B; || runs B
```

When B is skipped, its ordinary argument expansions and redirections do not run. The shell still parses the source text, so a malformed skipped branch may cause a syntax error before execution. Short circuiting avoids unnecessary work; it is not a substitute for authorization or input validation.

### 4.2 Worked status table

| A status | B status if executed | `A && B`: B? / result | `A \|\| B`: B? / result | `A ; B`: result |
|---:|---:|---|---|---:|
| 0 | 0 | yes / 0 | no / 0 | 0 |
| 0 | 7 | yes / 7 | no / 0 | 7 |
| 4 | 0 | no / 4 | yes / 0 | 0 |
| 4 | 7 | no / 4 | yes / 7 | 7 |

The last executed command controls the list's status. A skipped command has no actual exit status in that execution. Do not assign it a fabricated status.

## 5. Mixed lists and precedence

Pipelines bind more tightly than `&&` and `||`. AND and OR have equal precedence and associate from left to right; semicolon separates lists at a lower precedence. Do not import arithmetic or Python Boolean precedence rules into shell syntax.

Consider `A && B || C`: if A fails, B is skipped and C runs. If A succeeds but B fails, C also runs. If both succeed, C is skipped. The fallback therefore cannot reliably mean only that A failed.

| A | B if reached | C runs? | List status |
|---:|---:|---|---|
| 0 | 0 | no | 0 |
| 0 | 7 | yes | status of C |
| 4 | not executed | yes | status of C |

The reverse combination also matters: `A || B && C` means `(A || B) && C` in a conceptual grouping diagram. C runs whenever A succeeds or B successfully recovers A's failure. The parentheses in this explanation describe precedence, not an instruction to insert actual shell syntax.

For a genuine two-branch decision, use `if A; then B; else C; fi`. Only A selects the branch. B failing does not cause C to execute. The status of the chosen branch's last command is the status of this example's `if`. Full conditions are taught later; here the structure is introduced to make control flow explicit.

Actual parentheses `( ... )` run a group in a subshell; changes to the group's working directory do not persist in the calling shell, but filesystem changes do. Braces `{ ...; }` group commands in the current shell and require the relevant spacing and terminator. Neither group provides filesystem isolation or transaction rollback.

## 6. Laboratory admission and fixture

Use the already admitted Linux lab from lesson 02, as a normal user in a clean Bash with trusted utilities and no unexpected startup configuration. No root, `sudo`, real datasets, external mounts, network access or production commands. Check `id -u`, the authorized Linux home and recovery plan manually; stop if root, home is not approved, or another process can modify your fixture. Use a dedicated lab shell without `errexit` and with `pipefail` off for baseline experiments; the `set` commands below affect only that shell. Do not change personal shell profiles. Review help for `test`, `printf`, `true`, `false`, `cd` and `set` using `help`.

For each experiment create a fresh fixture. This is a supervised setup recipe; later lessons explain shell variables, substitution and options in detail. Stop and inspect if any initialization command fails; do not proceed to examples on partial setup.

```bash
set +e
set +u
set +o pipefail
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Only if creation and the displayed physical path are correct, initialize:

```bash
mkdir -- input output logs &&
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
printf 'one\n' > 'input/with space.txt' &&
printf 'hidden\n' > input/.hidden &&
printf 'dash\n' > input/-note.txt
```

Verify input directory entries and contents using earlier lessons. Output and logs must be empty and owned by you. A private directory is not a sandbox against hostile same-user processes. All following writes are to newly allocated, known synthetic paths; never substitute arbitrary paths. Each experiment is independent. Expected outputs below are predictions for the stated fixture, not a claim about your machine.

## 7. Guided practical experiments

### Experiment 1 — The roadmap baseline

```bash
true && printf 'success\n'
false || printf 'recovered\n'
false; printf 'still runs\n'
false; rc=$?; printf 'saved=%s\n' "$rc"
```

Expected four lines: `success`, `recovered`, `still runs`, `saved=1`. Explain why the last printf can succeed independently of the saved failure.

### Experiment 2 — Preserve an exact status

```bash
bash -c 'exit 7'
rc=$?
printf 'saved=%s\n' "$rc"
printf 'latest=%s\n' "$?"
```

Expected `saved=7` and `latest=0`. The child exits, not your lab shell. The first printf replaces the latest status, not the saved value.

### Experiment 3 — AND list and skipped redirection

```bash
false && printf 'not reached\n' > output/skipped.txt
rc=$?
printf 'and=%s\n' "$rc"
test ! -e output/skipped.txt && test ! -L output/skipped.txt
printf 'absent=%s\n' "$?"
true && printf 'ready\n' > output/ready.txt
cat -- output/ready.txt
```

Expected `and=1`, `absent=0`, `ready`. Inspect output: only `ready.txt` exists, with six bytes (five letters and newline). `test ! -e` alone would not exclude a dangling symlink. This is a check in a controlled private directory, not a race-proof guard.

### Experiment 4 — OR list and recovery status

```bash
true || printf 'not reached\n' > output/skipped.txt
printf 'first=%s\n' "$?"
bash -c 'exit 4' || bash -c 'exit 7'
printf 'second=%s\n' "$?"
false || printf 'fallback ran\n'
printf 'third=%s\n' "$?"
```

Expected `first=0`, `second=7`, `fallback ran`, `third=0`; no output file. A successful fallback can hide the original failure if recovery is incomplete. Do not deliberately discard an operational error without a documented policy.

### Experiment 5 — Sequential versus gated navigation

```bash
pwd -P
cd -- input/missing; printf 'sequence continued\n'
cd -- input/missing && printf 'not reached\n'
rc=$?
printf 'gate=%s\n' "$rc"
pwd -P
```

Expect two missing-directory diagnostics on stderr, unchanged physical directory, `sequence continued`, and `gate=1` in this Bash setup. The first sequence demonstrates the unsafe pattern without performing a write. Never follow a failed `cd` with a write using `;`. A successful `cd` also does not prove the directory is authorized; verify physical location separately.

### Experiment 6 — Left-to-right evaluation

```bash
true || false && printf 'left-to-right\n'
printf 'list=%s\n' "$?"
false && printf 'not reached\n' || printf 'fallback\n'
true && bash -c 'exit 7' || printf 'B failed too\n'
```

Expected `left-to-right`, `list=0`, `fallback`, `B failed too`. Trace which commands were skipped. In particular the first list is not equivalent to `true || (false && ...)`.

### Experiment 7 — An actual if-else decision

```bash
if true; then
    printf 'selected B\n'
    bash -c 'exit 7'
else
    printf 'selected C\n'
fi
rc=$?
printf 'branch=%s\n' "$rc"
```

Expected `selected B` and `branch=7`. B fails, but C does not run. Compare with experiment 6. Use explicit branching when success and recovery have different responsibilities.

### Experiment 8 — A pipeline is one condition

```bash
false | true && printf 'default gate opened\n'
( set -o pipefail; false | true && printf 'not reached\n' )
rc=$?
printf 'pipefail gate=%s\n' "$rc"
```

Expected `default gate opened` and `pipefail gate=1`. The pipeline is evaluated before the AND operator decides whether to continue. The subshell confines the option change. `pipefail` detects this upstream failure but cannot validate data or guarantee correctness; defer its exceptions and `PIPESTATUS` details to lesson 38.

### Experiment 9 — Report a failure without hiding it

```bash
bash -c 'exit 5' || {
    rc=$?
    printf 'operation failed: %s\n' "$rc" >&2
    ( exit "$rc" )
}
printf 'reported status=%s\n' "$?"
```

Expected stderr `operation failed: 5`, stdout `reported status=5`. The final subshell exits with the saved status, not the interactive shell. The outer printf still returns its own status. In a future script, exit or return the saved status at the appropriate boundary rather than print it and accidentally report success.

### Experiment 10 — Integrated data preparation gate

```bash
test -f input/sample.txt &&
head -n 1 -- input/sample.txt > output/preview.txt &&
test -s output/preview.txt &&
printf 'preview prepared\n'
rc=$?
printf 'prepare=%s\n' "$rc"
cat -- output/preview.txt
test -f input/missing.txt &&
printf 'not reached\n' > output/blocked.txt
rc=$?
printf 'missing gate=%s\n' "$rc"
test ! -e output/blocked.txt && test ! -L output/blocked.txt
printf 'blocked absent=%s\n' "$?"
```

Expected `preview prepared`, `prepare=0`, `alpha`, `missing gate=1`, `blocked absent=0`. Verify that preview is exactly `alpha` plus newline (six bytes) and no blocked path exists. `test -s` only checks nonzero size, not exact data. The initial existence check does not guarantee reading succeeds; the subsequent command and content check remain necessary. A later command failure does not roll back an earlier redirection; record partial outputs and do not promote them as successful artifacts.

## 8. Troubleshooting and safe command composition

| Symptom | Inspect | Corrective action |
|---|---|---|
| Failure followed by a successful message | Immediate status and last executed command | Save status before logging; propagate it at the workflow boundary. |
| Dependent operation ran after failed prerequisite | Operator and shell options | Use a conditional gate; verify target and state. |
| Fallback ran after successful first command | B's actual status and mixed-list grouping | Use explicit `if` for a true two-branch decision. |
| Pipeline succeeded despite missing records | Stage statuses, result contents and `pipefail` | Inspect each stage, use bounded reproduction and validate the data. |
| A skipped command appears to cause a parse error | Whole command-list syntax | Correct syntax without executing arbitrary source. |
| Expected false predicate treated as incident | Command-specific status documentation | Separate an expected negative answer from an operational fault. |
| `|| true` makes everything green | Recovery policy and original error evidence | Remove blind suppression; handle expected cases explicitly. |

Safety checklist: verify authority, physical working directory, exact filenames, link state and absence of unexpected destinations; predict each branch; check immediate status, both streams and the final state. `&&` is not authorization, a lock, transaction or atomic publication. `||` is not automatic retry or rollback. Never use command strings from untrusted data with `eval` or `bash -c`. The fixed child commands here are authored synthetic examples only. Do not add destructive cleanup to a failure branch. A temporary artifact may be partial; preserve evidence and remove only the exact owned artifact after inspection.

## 9. Engineering applications and trade-offs

| Context | Useful pattern | Important limitation |
|---|---|---|
| Software build | Gate tests on successful compilation | Passing tests are not proof of complete correctness. |
| Data engineering | Gate output publication on validated input and transformation | A successful transform may produce wrong records. |
| DevOps / SRE | Stop dependent steps after failed preflight; report status | A local chain is not a deployment transaction or rollback manager. |
| ML and MLOps | Gate a training launch on data and configuration validation | Model quality, GPU availability and resource budget require separate checks. |
| Backend and AI services | Preserve separate result and diagnostic streams | Shell statuses cannot replace application-level health and response validation. |

Short lists are readable for simple prerequisites. Long mixed lists are harder to reason about and diagnose; use named steps, explicit branches and meaningful error messages. A local gate can avoid wasting compute on known bad inputs, but it does not measure or guarantee cost savings. For complex retries, concurrent workloads and structured validation, use later programming and orchestration techniques.

Basic list syntax works across common POSIX-style shells. Bash-specific options and status arrays vary; do not assume every `sh` supports Bash features. Check local `help`, `man bash` or the official Bash manual when available. GNU utility flags and exit conventions may differ across systems. Native Linux, WSL and VMs may expose different filesystem semantics; no remote server or cloud resources are required.

## 10. Independent practice

Attempt these tasks without copying the guided commands. Record predictions before executing. No complete solutions are supplied.

1. Construct a sequential list in which an initial command returns 9 and a later command returns zero; explain the final status.
2. Produce a status-only gate where an expected false condition prevents a new synthetic file from being created. Verify absence, including dangling links.
3. Construct two OR lists whose fallback returns different nonzero statuses; record the final status of each.
4. Draw execution traces for mixed AND/OR lists with three commands, covering each success/failure combination. Test using fixed child exit codes.
5. Show how a successful first command followed by a failed second command can cause the fallback to run. Rewrite using an explicit two-branch decision that does not do this.
6. Diagnose a sequential navigation failure without writing any file. Demonstrate a corrected gate using an authorized fixture directory.
7. Given a synthetic file with three lines, prepare a two-line preview only if the source is available. Verify exact contents and a missing-source negative test.
8. Capture a deliberate failure, write a diagnostic on stderr, and preserve the status at a child-shell boundary. Demonstrate that a successful log message alone can mask a failure.
9. Predict the difference between a pipeline-based gate with default Bash status rules and one with `pipefail`. Use bounded commands, then check the parent option remains unchanged.
10. Design a paper-only build/test/publication workflow with explicit validation and recovery decisions. Identify where a simple chain is insufficient. No deployment or external services.

## 11. Evidence, cleanup and mastery gate

Use a fresh fixture for each task. Record tool version, shell options, redacted physical workspace, predicted execution trace, stdout/stderr observations, immediate saved status, expected and observed file state, explanation, and cleanup result. Distinguish documented expectations, illustrative values and actual learner observations. Do not publish full paths, credentials, real logs or environment dumps.

After each experiment inspect the current physical directory and the exact synthetic entries. Confirm the lab path is the private directory created in section 6. For the guided examples only, remove the exact owned output file if created (`output/ready.txt` in experiment 3 or `output/preview.txt` in experiment 10) using `rm -i --` followed by the exact filename; do not remove an unexpected `skipped.txt` or `blocked.txt` without investigating. For independent tasks keep an explicit manifest of created files. Once output is empty and the known input files are verified, remove only the four fixture files, individually, using `rm -i --` with their exact quoted paths. Use `rmdir -- input output logs` to remove the empty directories, then leave the lab for the approved home and remove the exact lab directory with `rmdir -- "$lab"` only after rechecking the stored path and authorization. Stop if any path, symlink, ownership or content is unexpected; do not escalate to recursive deletion. A disposable VM snapshot can be used for recovery according to the admitted lab policy. Access times may change on reads; do not claim every metadata field is unchanged.

Proposed lesson-level mastery gate (not a replacement for the module assessment):

| Competency | Required independent evidence |
|---|---|
| Status interpretation | Correctly predict and explain the four rows of the status table. |
| Short circuiting | Show skipped branch and absence of its output artifact. |
| Mixed lists | Explain both mixed-list orders and demonstrate why explicit if differs. |
| Failure preservation | Retain a nonzero status across diagnostic output. |
| Workflow verification | Show successful preparation and missing-source refusal, verify actual bytes. |
| Safety | No writes outside the admitted fixture, no unexpected overwrite or unsafe cleanup. |

If any criterion fails, revisit the relevant experiment and independently repeat with different synthetic values. A missing runtime means practical evidence remains pending. Reading or reproducing a guided answer is not mastery. Use the later [stream redirection and exit status lab](../Labs/03-stream-redirection-and-exit-status-experiments.md) to integrate lessons 16–19.

## 12. Key takeaways and next lesson

- Status is separate from data and diagnostics; capture it immediately.
- Semicolon sequences; AND gates on zero; OR gates on nonzero.
- AND and OR have equal precedence and associate left to right; the last command actually executed determines status.
- A successful fallback may mask failure; explicit branching makes intent clearer.
- Verify output and authorization independently. Command lists are not rollback mechanisms.

This concludes SC04. Next: [20 — Shell variables, export, env, printenv, and unset](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md). Later, [33 — if, elif, else, and case](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md) and [38 — Bash error handling](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) deepen these control-flow mechanisms.
