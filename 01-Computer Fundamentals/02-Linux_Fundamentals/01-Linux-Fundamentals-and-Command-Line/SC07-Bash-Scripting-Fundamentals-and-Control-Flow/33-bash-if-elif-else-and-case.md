# 33 — Bash `if`, `elif`, `else` and `case`

| Curriculum context | Value |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `02-Linux_Fundamentals/` |
| Module | `01-Linux-Fundamentals-and-Command-Line/` |
| Subcategory | `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/` |
| Filename | `33-bash-if-elif-else-and-case.md` |
| Scheduled position | 34 of 62 (original lesson 33) |
| Level | Beginner to advanced within foundational Bash branching |
| Suggested study effort | 90–130 minutes plus independent practice and remediation |

## 1. Purpose and learning outcomes

A comparison tells you whether a condition holds. A conditional statement tells the shell what to do with that result. In lesson 32 you learned how to evaluate an argument count, an integer comparison and a file predicate. Now you will arrange those evaluations into complete decision-making workflows. For example, an experiment launcher should validate its inputs before launching anything; an inspection tool should reject an unsupported action rather than interpret it as shell code.

By completing this lesson, you should be able to:

- Trace the execution of `if`, `then`, `elif`, `else` and `fi`, including conditions that invoke ordinary commands.
- Distinguish mutually exclusive branches from separate independent decisions, and nested conditions from combined predicates.
- Explain the exit status of a condition, the selected command list and the overall compound command.
- Capture an operational failure immediately, separate expected false results from errors, and explicitly report invalid usage.
- Use `case` to select actions from a fixed set, understand shell patterns and their ordering, and design a meaningful default branch.
- Build a bounded, read-only command-line inspection workflow with input validation, diagnostics, output and status contracts.
- Verify success and failure paths independently, preserve source data and choose readable, portable structures.

## 2. Prerequisites and scope

| Curriculum reference | Reuse |
|---|---|
| [04 — Command syntax and exit status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Shell tokens, command status. |
| [09 — Temporary files and directories](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private fixture creation and cleanup. |
| [14 — Globbing](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md), [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Patterns, literal strings, argument boundaries. |
| [16 — Streams](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), [19 — Chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | stdout, stderr, `&&`, `||`, immediate status capture. |
| [28 — Terminal input and output](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md) | Fixed `printf` formats; input is data. |
| [30 — Script execution](30-bash-scripts-shebang-execution-and-arguments.md), [31 — Parameters](31-bash-parameters-positional-arguments-and-shift.md) | Script interpreter, `$#`, `$1`, missing and empty values. |
| [32 — Conditional evaluation](32-bash-test-brackets-comparisons-and-exit-codes.md) | File and numeric predicates, logical combinations, errors versus false. |

Reuse the Stage 0 operating-system, runtime and Boolean-logic foundations and the admission rules in `00-Stage-1-Overview/`. If you cannot predict `[ 3 -lt 4 ]` or explain why `"$1"` needs quotes in ordinary command arguments, revise lessons 32 and 31 first. You do not need loops, arrays or functions yet. Detailed strict-mode behavior belongs to lesson 38, advanced security to lesson 41 and portability to lesson 42. This lesson does not teach system administration, service deployment or data pipeline implementation.

Learning method: predict → trace the condition's status → identify the selected branch → execute a controlled example → verify the data and status → deliberately test another path → explain the result without the guide.

## 3. The mental model of conditional control flow

Without branching, commands run sequentially. Branching is a decision point in that sequence. Think of a railway junction: a condition selects one permitted track. The condition is not the train itself; it is the selection mechanism. Commands in the selected branch still need to succeed independently.

Bash considers a zero command status a successful condition and any nonzero status an unsuccessful condition. It does not read the word `true` from stdout. A command can print nothing and succeed, or print `success` and fail. A shell predicate such as `[ -f input/sample.txt ]` is only one possible condition.

```text
Script source
    |
    v
Bash parses the entire compound command
    |
    v
Evaluate condition command/list
    |
    +-- status 0 ----> execute then list --------+
    |                                           |
    +-- nonzero -----> next elif, else, or skip  |
                           |                    |
                           +--------------------+
                                                v
                                     continue after fi
```

This conceptual diagram is not a system-call trace. Bash recognizes the reserved words in their grammatical positions; it does not launch executables named `if` or `then`. Ordinary commands inside the construct are expanded and resolved as they are executed. A builtin typically runs in the shell itself, whereas an external command normally runs as a separate process. The shell uses the command or list's completion status to choose its path. Syntax errors in an unselected branch may still prevent parsing the compound command; skipping a branch is not a way to hide invalid syntax.

An `if` does not create a new variable scope or process by itself. Assignment in the selected branch can change the current shell's variables. Explicit subshells, command substitution and pipelines have separate execution-context rules; do not infer scope from indentation.

## 4. Admission and fixture preparation

Use an authorized normal-user Linux lab (Ubuntu VM, WSL 2 Linux home, native Linux or a suitable container). Use a dedicated clean Bash session and trusted tools (for example, after checking trusted resolution, start `env -u BASH_ENV -u ENV bash --noprofile --norc` in the admitted Linux lab). Use ordinary default shell options; unusual inherited shell options or functions require the approved clean lab profile. Do not run in a shared repository, host-mounted Windows drive, production environment, or as root. No network, package installation, cloud resources or GPU is required. Check `$HOME` is an admitted Linux directory, not an untrusted symlink or shared mount. No other process should modify the fixture. A private directory is not a defense against hostile same-user processes.

The `bash` blocks in this lesson are a sequential guided activity in the same dedicated shell. Do not paste headings or expected output. Run one command or complete compound construct at a time. Stop on unexpected failure; deliberate failures are identified. `exit` commands in the example script run in a child Bash, not your interactive shell. Do not source the script.

```bash
id -u
bash --version
command -v bash sh mktemp mkdir printf head cat cmp ln rm rmdir ls
```

Confirm the identity is nonzero and every required utility resolves to the expected trusted implementation. If a tool is absent, use documentation/paper traces and mark practical checks pending. For Bash syntax help, use `help if` and `help case`; `man bash` where installed. These are functional references, not required installations.

Create a fresh private workspace. The `&&` operators stop dependent actions if a prerequisite fails. `umask 077` limits newly created file permissions in this shell; it does not change existing files.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-branch.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Only after verifying the displayed physical directory is the newly created one, initialize the fixture. Each redirection creates a new known synthetic file; rerunning in a preexisting workspace could overwrite evidence, so use a fresh one.

```bash
mkdir -- input output
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\n' > 'input/with space.txt'
: > input/empty.txt
ln -s -- sample.txt input/link.txt
ln -s -- missing.txt input/dangling.txt
ls -la -- input output
```

Expected: three regular files, two symbolic links (one dangling), an empty output directory. `input/missing.txt` is intentionally absent. `:` is a successful no-operation builtin; its redirection creates an empty file. Inspect the link destinations; never follow unknown links. Every later example uses only these synthetic names and fixed commands. Outputs below are documented expectations to compare against your own observations, not claims about your environment.

## 5. Basic `if`, `then`, `else`, `fi`

Syntax template (metavariables are not commands to paste):

```text
if condition-list; then
    commands-for-success
else
    commands-for-nonzero-status
fi
```

`if` begins the construct. `then` introduces the successful path. `else` is optional and introduces the alternative. `fi` closes it. A newline can replace the semicolon before `then`. Indentation helps humans read code but is not how Bash delimits branches. The command list must contain a command; use `:` for an intentional no-op rather than an empty body. Multiple commands can occupy either branch.

Start with the required roadmap example:

```bash
if [ -f input/sample.txt ]; then
    printf 'present\n'
else
    printf 'missing\n' >&2
fi
```

Expected stdout: `present`. `[` receives the predicate arguments and tests the path. Status 0 selects `then`. The `else` branch is skipped. Compare the missing fixture:

```bash
if [ -f input/missing.txt ]; then
    printf 'present\n'
else
    printf 'missing\n' >&2
fi
printf 'compound-status=%s\n' "$?"
```

Expected stderr: `missing`. Expected stdout: `compound-status=0` (assuming successful diagnostic output). The predicate was false, yet the compound command succeeded because the selected diagnostic `printf` succeeded. A message on stderr does not automatically mean a nonzero exit status. For a CLI that promises to reject missing input, return an explicit nonzero status from the script. Do not use `exit` in your outer interactive lab session.

### 5.1 Optional `else`

```bash
if false; then
    printf 'not executed\n'
fi
printf 'no-branch-status=%s\n' "$?"
```

Expected `no-branch-status=0`. If no condition succeeds and no else list runs, `if` returns zero. Otherwise its status is the last command executed in the selected body. This explains why an `if` without an explicit failure path cannot serve as a reliable validation contract by itself.

### 5.2 More than one command in a condition

A condition may be a command list, not simply one predicate. The list's status controls the choice. A semicolon sequences commands regardless of earlier failure. This is a deliberately harmless failure-masking example:

```bash
if false; true; then
    printf 'last condition command succeeded\n'
fi
if false && true; then
    printf 'unexpected\n'
else
    printf 'dependent command skipped\n'
fi
```

Expected the first and third messages only. In the first list, `true` runs after `false`, making the list status zero. In the second list, `true` is skipped and the list remains unsuccessful. Choose `&&` when every prerequisite must succeed. Do not append logging commands to a condition in a way that hides the status you meant to inspect.

## 6. `elif` and decision order

Use `elif` when several mutually exclusive outcomes exist. Bash evaluates conditions in order until one succeeds; later conditions and bodies are skipped. The final `else` handles everything not accepted earlier. For numeric thresholds, validate the input first (lesson 32). Here the value is a fixed trusted integer, not user input.

```bash
count=12
if [ "$count" -ge 20 ]; then
    printf 'large\n'
elif [ "$count" -ge 10 ]; then
    printf 'medium\n'
else
    printf 'small\n'
fi
```

Expected `medium`. The first predicate 12 >= 20 is false; the second 12 >= 10 is true. The final branch does not execute.

| Count | `>= 20` | `>= 10` (if reached) | Category |
|---:|---|---|---|
| 9 | false | false | small |
| 10 | false | true | medium |
| 19 | false | true | medium |
| 20 | true | skipped | large |

Changing the order to test `>= 10` first would incorrectly classify 20 as medium. This is a specification problem even if the script passes syntax checks. In production, derive mutually exclusive ranges or deliberately order overlapping conditions from most specific to broadest. Include exact boundary values in tests. For an external count, reject malformed values and enforce a safe bounded integer range before comparing; do not pass untrusted strings to arithmetic evaluation.

### 6.1 Independent versus exclusive decisions

```bash
count=20
if [ "$count" -ge 10 ]; then
    printf 'at least ten\n'
fi
if [ "$count" -ge 20 ]; then
    printf 'at least twenty\n'
fi
```

Both lines print. These are independent facts. By contrast, replacing the second `if` with an `elif` in a single chain would allow only the first matching branch. Use independent `if` statements when you must report every applicable condition (for example, multiple readiness warnings); use a chain when the contract requires exactly one category. Do not change between them solely to shorten code.

## 7. Nested conditions and guard clauses

A nested condition is an `if` inside another selected branch. It expresses dependency: the inner question is relevant only after the outer prerequisite holds. A link may resolve to a regular file, so if your policy rejects links, check that before accepting a file.

```bash
path=input/empty.txt
if [ -L "$path" ]; then
    printf 'link rejected\n' >&2
elif [ -f "$path" ]; then
    if [ -s "$path" ]; then
        printf 'nonempty regular file\n'
    else
        printf 'empty regular file\n'
    fi
else
    printf 'not an accepted regular file\n' >&2
fi
```

Expected `empty regular file`. For `input/link.txt` the first branch rejects the link. For `input/missing.txt` the outer else is selected. These are classification messages, not standalone CLI rejection statuses. A file predicate checks state at a moment in time; it cannot guarantee that the later read succeeds. A link rejection on the final component alone does not reject links in ancestor directories. The fixture is private and deliberately nonconcurrent; lesson 41 develops the safety model further.

When all you need is a yes/no answer, a combined predicate may be clearer: `[ -f "$path" ] && [ -s "$path" ]`. When each failure requires a different diagnostic, keep explicit branches. For scripts that must stop on invalid input, a guard clause handles the invalid case early and exits before the main workflow. This reduces indentation and allows readers to focus on the successful path. Keep related checks close to the operations they protect. Never assume a successful preflight replaces error checking on the actual operation.

## 8. Decisions based on commands and precise failure handling

### 8.1 Execute the actual operation inside the condition

Rather than checking file access and assuming the next operation succeeds, run the bounded operation and inspect its result. `head` is an external utility that reads and outputs a prefix of a file. The `--` marker terminates GNU options; the quoted fixed operand stays one argument. Use only the small known fixture.

```bash
if head -n 1 -- input/sample.txt; then
    printf 'read succeeded\n' >&2
else
    rc=$?
    printf 'read failed: status=%s\n' "$rc" >&2
fi
```

Expected stdout `alpha`; stderr `read succeeded`. In the failure path, capture `$?` as the first command in the else body, before logging. The condition is the actual reader, not `[ head ... ]`, which would invoke the test evaluator on unrelated arguments.

```bash
if head -n 1 -- input/missing.txt; then
    printf 'unexpected success\n'
else
    rc=$?
    printf 'reader-status=%s\n' "$rc" >&2
fi
```

Expected a utility diagnostic plus `reader-status=1` on typical GNU head; the exact failure status and diagnostic depend on implementation. The final compound status can still be zero because the final print succeeds. In a script that needs to propagate this failure, use `exit "$rc"` after the diagnostic (see the integrated script). A reader can emit partial stdout before an I/O error; consumers must examine status, not just whether text arrived. Do not claim atomic output or transaction guarantees from `if`.

### 8.2 False versus error

Some commands use distinct statuses. For `cmp -s` (GNU Diffutils), 0 means identical, 1 means different and 2 means trouble. It is incorrect to describe every nonzero result as “different.” Capture the raw result in `else`, and classify it. The `case` syntax below is a supervised preview of section 9.

```bash
if cmp -s -- input/sample.txt input/missing.txt; then
    printf 'identical\n'
else
    rc=$?
    case "$rc" in
        1) printf 'different\n' ;;
        *) printf 'comparison error: %s\n' "$rc" >&2 ;;
    esac
fi
```

Expected `comparison error: 2` on GNU cmp. Compare the two known regular files instead to obtain a legitimate difference. The command-specific contract determines the meaning; do not generalize these numbers to every tool.

### 8.3 Negation and the lost original status

```bash
if ! bash -c 'exit 7'; then
    printf 'inverted-status=%s\n' "$?"
fi
if bash -c 'exit 7'; then
    printf 'unexpected\n'
else
    rc=$?
    printf 'original-status=%s\n' "$rc"
fi
```

Expected `inverted-status=0` and `original-status=7`. The `!` pipeline modifier logically inverts the status; it does not preserve the original numeric value in `$?`. Use `if ! command` for a simple binary failure decision, but use `if command; then ...; else rc=$?; ...; fi` if the exact status matters. Do not log first and capture later.

### 8.4 Why `A && B || C` is not an if/else replacement

```bash
true && false || printf 'fallback executed\n'
if true; then
    false
else
    printf 'fallback executed\n'
fi
printf 'if-status=%s\n' "$?"
```

Expected one fallback line (from the AND/OR list) and `if-status=1`. In `A && B || C`, C runs when A fails OR when A succeeds and B fails. In the explicit if, C would run only if A fails. Failure of the selected body does not revisit the other branches. This difference matters for any write, deployment, or other state-changing action. Never put a destructive fallback after an output command that might fail. Use explicit control flow and handle failures in the selected body.

## 9. `case` — selection from patterns

`case` is particularly readable for choosing a named operation or categorical string. It evaluates a word and tries the patterns from top to bottom. With ordinary `;;`, the first matching clause runs and selection ends. The pattern is matched against the entire expanded word; it is not a regular expression and is not a command to execute.

```text
case word in
    pattern1) commands ;;
    pattern2|pattern3) commands ;;
    *) fallback-commands ;;
esac
```

`in` begins the pattern clauses; `)` ends a pattern list; `;;` ends the action list for a normal clause; `esac` closes the construct. An optional `(` before a pattern is allowed. Quote data on the word side for clarity. The word is not subject to ordinary argument word splitting and pathname expansion here. Patterns may contain shell expansions; in this lesson patterns are fixed and trusted, not supplied by users.

```bash
action=inspect
case "$action" in
    inspect) head -n 1 -- input/sample.txt ;;
    help) printf 'inspect or help\n' ;;
    *) printf 'unknown action\n' >&2 ;;
esac
```

Expected `alpha`, as in the roadmap. `inspect` selects a fixed invocation; the variable is never used as a command. The fallback diagnostic needs an explicit failure status in a real CLI (section 12).

### 9.1 Patterns and alternatives

| Pattern in a clause | Meaning | Example matches |
|---|---|---|
| `help` | Exact literal | `help` |
| `help\|--help\|-h` | Alternatives separated by unescaped `\|` in code | `-h`, `help` |
| `*.txt` | Any string ending in `.txt` | `sample.txt`, `with space.txt` |
| `part?` | `part` plus one character | `part1`, not `part10` |
| `run[123]` | `run` plus one listed character | `run2` |
| `''` | Empty word | empty argument |
| `'*.txt'` | Literal asterisk and suffix | `*.txt` |
| `*` | Any string, including empty | default |

In the table, backslashes before vertical bars escape Markdown table separators, not shell syntax. In actual `case` code use `help|--help|-h` without backslashes. Unlike pathname glob expansion, `case` matching does not enumerate files or require their existence. Slash and leading dot are not special pathname-component restrictions in this matching context. A suffix pattern is not a safe path allowlist: `../outside.txt` can match `*.txt`. Locale may influence ranges and character classes; ordinary default Bash matching is case-sensitive, but the `nocasematch` option changes this. The integrated script explicitly disables that option in its own process to make its literal allowlist predictable.

```bash
label='part2'
case "$label" in
    '') printf 'empty\n' ;;
    part[123]) printf 'known part\n' ;;
    part?) printf 'other single-character part\n' ;;
    *) printf 'other label\n' ;;
esac
```

Expected `known part`. Both middle patterns match, but the first match wins. Move the broad pattern to the top and it shadows later matches. Keep `*` last unless you intentionally want to make subsequent ordinary clauses unreachable.

### 9.2 Quoted pattern versus wildcard

```bash
name='sample.txt'
case "$name" in
    '*.txt') printf 'literal-star name\n' ;;
    *.txt) printf 'text suffix\n' ;;
    *) printf 'other\n' ;;
esac
```

Expected `text suffix`. Quoting the star makes it literal. This rule resembles the pattern distinction from lesson 32. Filename matching is not content validation, and suffix matching does not prove a file is a text file.

### 9.3 Compound status, default and extensions

```bash
case no-match in
    known) printf 'known\n' ;;
esac
printf 'unmatched-case=%s\n' "$?"
case known in
    known) false ;;
esac
printf 'matched-case=%s\n' "$?"
```

Expected `unmatched-case=0` and `matched-case=1`. A case with no matching clause returns zero, while an ordinary matched clause returns the last command's status. Include a default rejection branch for CLI dispatch even when the grammar does not require it. If several operations are needed in a matched body, check each required operation's status; a final successful print can mask a previous failure.

Bash also supports `;&` (run the next clause body without testing its pattern) and `;;&` (continue testing subsequent patterns). These are not needed for ordinary exclusive dispatch and are not suitable for assuming compatibility with older `/bin/sh` implementations. Know the difference, but prefer `;;` for this module's tools. A harmless Bash-only trace:

```bash
case x in
    x) printf 'first\n' ;&
    y) printf 'forced next body\n' ;;
esac
case x in
    x) printf 'first match\n' ;;&
    y) printf 'unexpected\n' ;;
    *) printf 'later matching pattern\n' ;;
esac
```

Expected `first`, `forced next body`, `first match`, `later matching pattern`. No command depends on these extensions in the integrated workflow.

## 10. Choosing the right conditional structure

| Situation | Choose | Rationale |
|---|---|---|
| One check with optional action | `if ... fi` | Express a single guard; no alternative needed. |
| Success versus failure of an operation | `if command ... else ... fi` | Handles exact command status explicitly. |
| Ordered numerical ranges | `if/elif/else` | Supports independent predicates and order. |
| Known action names or categorical patterns | `case` | Centralizes allowed values and default rejection. |
| Several independent warnings | Separate `if` statements | Every relevant check can execute. |
| Check B only after check A | Nested `if` or short-circuit AND | Makes dependency explicit. |
| Error early, main path afterward | Guard clause | Limits indentation and accidental fall-through. |

Neither `case` nor `if` is inherently more secure. Security comes from fixed commands, safe argument handling, explicit authorization and checked operations. Readability usually matters more than tiny differences in branching overhead. Avoid spawning unnecessary external commands when a builtin predicate is sufficient, but never replace a meaningful operational check with a cheaper approximation. A real engineering workflow may fail because of input, infrastructure or resource conditions; the branch should communicate which contract failed.

## 11. Designing a decision-based CLI contract

We will implement a small dataset-fixture inspector. It operates only in the private lab root created above. It reads tiny synthetic text files and never writes data itself. It accepts one action and, when needed, one fixture name. It is a learning tool, not a production data validator.

| Invocation form | Meaning | Result |
|---|---|---|
| `help`, `-h`, `--help` alone | Explain interface | usage on stdout, 0 |
| `inspect NAME` | Read first line of allowed nonempty fixture | first line, 0 if successful |
| `classify NAME` | Report allowed file as empty/nonempty | label, 0 |
| Unknown action, wrong count or disallowed name | Reject usage | stderr, 2 |
| Allowed but missing, linked, nonregular or inaccessible file | Reject operational precondition | stderr, 1 |
| `inspect` with empty file | Reject because a line is required | stderr, 1 |
| Actual reader fails | Propagate its status | stderr, original nonzero |

An empty file can be classified successfully but is unsuitable for `inspect` under this proposed contract. This is a design choice, not a universal shell rule. The allowed file list includes synthetic negative-test names. It is not a list of arbitrary paths. The lab root and its `input` directory must be authorized and controlled by the learner; the script checks `input` is not a symbolic link, rejects final-component links and uses fixed name prefixes. These checks do not guarantee protection against a concurrent path replacement or a malicious current directory. The shell must be launched from the admitted lab root; the script does not infer its own directory or change into an untrusted path.

```text
arguments -> count check -> action allowlist
                                |
                 help -> verify count -> usage -> exit
                                |
                 inspect/classify -> verify count and name
                                |
                  check input directory -> reject links -> regular/readable?
                                |
                        dispatch fixed action
                     /                         \
               classify                     inspect
           empty / nonempty           require nonempty
                                            |
                                       actual head
                                  status 0 / propagate failure
```

The workflow returns an explicit usage status for unsupported input and an operational status for unavailable data. These choices must remain consistent in documentation and tests. A result with status 0 still needs verification against the expected fixture content.

## 12. Guided implementation and verification

### 12.1 Create the script

This creates only the known new `output/branch-inspect.sh`. Before writing, confirm the current physical directory and that the destination does not exist (including a dangling symlink). If it already exists, stop and use a fresh lab rather than overwriting. Run the complete quoted here-document in the admitted lab root. The quoted delimiter prevents the outer shell from expanding the script's variables during creation. Inspect the saved text and syntax before running. The script is invoked with Bash explicitly; it does not need executable permission for this method.

```bash
cat > output/branch-inspect.sh <<'SCRIPT'
#!/usr/bin/env bash
# Read-only inspector for a private, synthetic lab fixture.
# Run from the admitted lab root with a trusted PATH.
shopt -u nocasematch || exit 1
if [ "$#" -eq 0 ]; then
    printf 'missing action; use help\n' >&2
    exit 2
fi
action=$1
case "$action" in
    help|-h|--help)
        if [ "$#" -ne 1 ]; then
            printf 'help accepts no operands\n' >&2
            exit 2
        fi
        printf 'usage: branch-inspect.sh help | inspect NAME | classify NAME\n' || exit 1
        exit 0
        ;;
    inspect|classify)
        if [ "$#" -ne 2 ]; then
            printf 'expected one fixture name\n' >&2
            exit 2
        fi
        ;;
    *)
        printf 'unknown action; use help\n' >&2
        exit 2
        ;;
esac

name=$2
case "$name" in
    sample.txt|'with space.txt'|empty.txt|missing.txt|link.txt|dangling.txt) ;;
    *)
        printf 'fixture name not allowed\n' >&2
        exit 2
        ;;
esac

# Guard ancestor and final-component links within the authorized fixture.
if [ -L input ] || [ ! -d input ]; then
    printf 'input directory unavailable or linked\n' >&2
    exit 1
fi
path="input/$name"
if [ -L "$path" ]; then
    printf 'symbolic link rejected\n' >&2
    exit 1
elif [ ! -f "$path" ]; then
    printf 'regular fixture unavailable\n' >&2
    exit 1
elif [ ! -r "$path" ]; then
    printf 'fixture not readable\n' >&2
    exit 1
fi

case "$action" in
    classify)
        if [ -s "$path" ]; then
            printf 'nonempty\n' || exit 1
        else
            printf 'empty\n' || exit 1
        fi
        ;;
    inspect)
        if [ ! -s "$path" ]; then
            printf 'empty fixture cannot be inspected\n' >&2
            exit 1
        fi
        if head -n 1 -- "$path"; then
            :
        else
            rc=$?
            printf 'reader failed: status=%s\n' "$rc" >&2
            exit "$rc"
        fi
        ;;
esac
exit 0
SCRIPT
bash -n output/branch-inspect.sh
```

The empty `case` action list after the allowed name patterns is legal; no action is needed because validation succeeded. `shopt -u nocasematch` changes only the child Bash's matching setting. No sourced scripts or dynamically evaluated command strings are used. The count check precedes `$2` access. The first dispatch validates mode-specific argument counts, the second validates names and the final dispatch performs the selected operation. The script has no loop, array or function prerequisites. `head` reads at most a line in the logical output, but a very long line could still produce large output; this exercise is deliberately restricted to tiny, known fixtures. Never apply it to unknown binary or unbounded files.

The final `exit 0` is reached only after the explicit checks and successful operation. Output operations have status checks. A failed diagnostic write may itself fail but does not replace the explicit rejection or saved reader status. The tool does not guarantee that stderr can always be written, or that the file remains unchanged between check and read. The `-r` and `-s` predicates are not proofs of future access or content correctness. The exact caller environment, including trusted PATH and clean Bash startup, remains part of the admission contract.

### 12.2 Run the roadmap-aligned success and failure tests

Run the following separately in the dedicated lab shell. Nonzero statuses here are expected test cases; the parent shell should not be using `errexit` for these demonstrations. Capture status before any other command.

```bash
bash output/branch-inspect.sh help; printf 'help=%s\n' "$?"
bash output/branch-inspect.sh inspect sample.txt; printf 'inspect=%s\n' "$?"
bash output/branch-inspect.sh inspect 'with space.txt'; printf 'space=%s\n' "$?"
bash output/branch-inspect.sh classify empty.txt; printf 'empty=%s\n' "$?"
bash output/branch-inspect.sh classify sample.txt; printf 'nonempty=%s\n' "$?"
bash output/branch-inspect.sh inspect missing.txt; printf 'missing=%s\n' "$?"
bash output/branch-inspect.sh inspect empty.txt; printf 'empty-inspect=%s\n' "$?"
bash output/branch-inspect.sh inspect link.txt; printf 'link=%s\n' "$?"
bash output/branch-inspect.sh inspect dangling.txt; printf 'dangling=%s\n' "$?"
bash output/branch-inspect.sh unknown; printf 'unknown=%s\n' "$?"
bash output/branch-inspect.sh; printf 'no-args=%s\n' "$?"
bash output/branch-inspect.sh inspect; printf 'missing-operand=%s\n' "$?"
bash output/branch-inspect.sh help extra; printf 'extra=%s\n' "$?"
bash output/branch-inspect.sh inspect ''; printf 'empty-name=%s\n' "$?"
bash output/branch-inspect.sh inspect '../sample.txt'; printf 'traversal=%s\n' "$?"
bash output/branch-inspect.sh inspect '*.txt'; printf 'pattern=%s\n' "$?"
bash output/branch-inspect.sh INSPECT sample.txt; printf 'uppercase=%s\n' "$?"
```

| Test | Expected status | Expected data or diagnostic |
|---|---:|---|
| help | 0 | usage |
| inspect sample | 0 | alpha |
| space | 0 | one |
| empty classification | 0 | empty |
| nonempty classification | 0 | nonempty |
| missing | 1 | regular fixture unavailable |
| empty inspection | 1 | empty fixture cannot be inspected |
| link, dangling | 1 each | symbolic link rejected |
| unknown | 2 | unknown action |
| no args | 2 | missing action |
| missing operand | 2 | expected one fixture name |
| extra help operand | 2 | help accepts no operands |
| empty name, traversal, literal glob | 2 each | fixture name not allowed |
| uppercase action | 2 | unknown action |

The test labels from the parent `printf` go to its stdout; they are not part of the inspected tool's output. Diagnostics from the child appear on stderr and their interleaving with stdout can vary. Verify streams independently in the next step.

### 12.3 Verify bytes and unchanged source, not merely printed success

These redirections create fresh named outputs. Inspect destinations first; only run once per fixture. A failed output redirection is a failure of the shell command and the script may never start. `cmp -s` verifies byte equality, including newlines. A successful comparison says only that the compared byte sequences match.

```bash
printf 'alpha\n' > output/expected.txt
bash output/branch-inspect.sh inspect sample.txt > output/actual.txt 2> output/diagnostic.txt
rc=$?
printf 'read-status=%s\n' "$rc"
if cmp -s -- output/expected.txt output/actual.txt && [ ! -s output/diagnostic.txt ]; then
    printf 'output contract matched\n'
else
    printf 'output contract mismatch\n' >&2
fi
printf 'alpha\nbeta\ngamma\n' > output/source-expected.txt
if cmp -s -- input/sample.txt output/source-expected.txt; then
    printf 'source preserved\n'
else
    printf 'source mismatch or comparison error\n' >&2
fi
bash output/branch-inspect.sh unknown > output/rejected.txt 2> output/rejected-diagnostic.txt
rc=$?
printf 'reject-status=%s\n' "$rc"
if [ "$rc" -eq 2 ] && [ ! -s output/rejected.txt ] && [ -s output/rejected-diagnostic.txt ]; then
    printf 'rejection contract matched\n'
else
    printf 'rejection contract mismatch\n' >&2
fi
```

Expected status 0 for reading, 2 for rejection, and all three matching/preserved messages. Confirm the diagnostic text equals the specified message, not merely that a file exists. These checks print verification labels; they are not a general automated test harness, and a successful print after a mismatch would not signal failure reliably. For a machine-executed test, require every assertion and preserve a nonzero failure status. Test all remaining fixtures as well, and verify no changes to the original files or links. If verification fails, investigate the precise stage rather than modifying the expected result to make the test green.

## 13. Portability and environment considerations

`if`, `elif`, `else`, `fi`, ordinary `case` with `;;`, `test` and `[ ... ]` are familiar POSIX shell constructs. Bash-specific features such as `[[ ... ]]`, `(( ... ))`, `shopt` and the extended case terminators require care on other shells. Do not assume `/bin/sh` is Bash. On Ubuntu it commonly resolves to dash; inspect your environment rather than relying on distribution names. The integrated script intentionally requires Bash because of its explicit `shopt` setting. GNU `head`, `cmp`, `mktemp` and their option support should be checked locally; `mktemp` usage is not a universal portable shell-language guarantee.

This isolated example uses only the ordinary portable branching subset. It runs a trusted fixed snippet with no writes.

```bash
sh -c 'mode=inspect; case "$mode" in inspect) if [ 3 -gt 2 ]; then printf "portable branch\n"; fi ;; *) exit 2 ;; esac'
```

Expected `portable branch`. One successful `sh` test is not universal portability certification. Shell version, locale, startup files, utility provider and filesystem semantics can differ between native Linux, VM, WSL and containers. No controlling TTY is required for this lesson. If `bash` is missing, the conceptual exercises are still possible, but the Bash practical gate stays pending. Do not install or escalate privilege to force a test. In CI or other noninteractive environments, ensure the startup and interpreter contract is explicit and do not rely on interactive aliases.

## 14. Common mistakes and troubleshooting

| Symptom | Likely cause | Diagnostic and correction |
|---|---|---|
| Syntax error near `then` | Missing separator before `then`, unclosed quote or bracket | Inspect preceding tokens; run `bash -n` on the saved script. |
| Unexpected end of file | Missing `fi`, `esac` or here-document delimiter | Match opening and closing constructs; inspect the full file. |
| Branch always runs | Test became a nonempty string, condition list ends in successful logging | Inspect the actual expression and immediate status; revisit lesson 32. |
| Wrong category at a boundary | `elif` order shadows a narrower condition | Trace ordered predicates; test boundary and adjacent values. |
| Two actions run | Independent `if`s instead of an exclusive chain, or extension terminator | Choose deliberate exclusivity; check `;;`. |
| Unsupported action appears successful | No default or diagnostic without explicit failure | Add rejection branch with status 2 in the child script. |
| Reader status unexpectedly 0 | `$?` captured after logging or after `!` | Capture immediately in the original else branch. |
| Whitespace name becomes multiple args | Unquoted invocation or expansion | Quote argument at call site and inside command. |
| `.txt` pattern accepts a path outside lab | Suffix match confused with authorization | Use literal name allowlist and admitted fixed directory. |
| File present but read fails | Actual access changed, provider error or incorrect working directory | Stop writes; check location, type and exact reader status; do not use sudo. |
| Bash code works locally but not with `sh` | Interpreter mismatch | Verify invocation and shebang; do not relabel Bash-specific code as portable. |

Debugging order: verify environment and working directory, check syntax, trace expected predicate outcomes on paper, run one bounded condition with immediate status, inspect which branch ran, check actual output bytes and any state changes, repair one cause and retest both success and failure. Do not enable verbose tracing on secret-bearing production scripts; detailed `bash -x` and ShellCheck use belong to lesson 40. Never retry a failed mutation blindly. Preserve evidence before any repair. If a condition represents a transient infrastructure issue, escalation and bounded retries will be addressed in later lessons; do not add infinite retry loops.

## 15. Engineering applications and trade-offs

| Domain | Example of a foundational decision | What is deferred |
|---|---|---|
| Software/backend | Select `check`, `help` or `run` from a fixed interface; report invalid usage | Service architecture and distributed requests |
| Data engineering | Validate an authorized input before reading and classify empty versus nonempty | Schema checks, distributed data quality and orchestration |
| DevOps/SRE/platform | Stop a local workflow if a required command fails; distinguish failure categories | Deployments, rollback controllers and service management |
| ML/MLOps/AI infrastructure | Reject unsupported experiment modes or malformed bounded resource parameters before starting a job | GPU scheduling, capacity allocation and model training |
| GenAI/agentic engineering | Route a known action label to a predefined operation with explicit rejection | Agent tool authorization, policy enforcement and sandboxing |

A Bash condition is a small local control-flow mechanism. It is not an access-control system, a distributed transaction, an enterprise workflow engine or proof of data correctness. Fixed branch actions reduce ambiguity and are inexpensive to audit. Overly nested code increases maintenance cost; flatten invalid prerequisites into guard clauses when that preserves meaning. Avoid optimizing away error checks for small performance gains. In a future production automation system, separate validation, execution, evidence and recovery components; reuse the reasoning learned here rather than copying this lab script onto live infrastructure.

## 16. Independent practice and reasoning checks

Attempt these without copying a complete solution. Use fresh private synthetic fixtures, record expected outcomes first, and do not run untrusted input as commands. No solutions to the independent tasks are included.

1. Trace an `if/elif/else` classifier for fixed integer counts 0, 4, 5, 9, 10. Define the mutually exclusive ranges before writing code. Include one test that exposes wrong branch ordering. Then extend it to reject malformed input using the bounded numeric validation from lesson 32.
2. Create a read-only classifier with actions `status`, `help` and `preview` and two explicitly allowed synthetic names. Define usage and operational statuses. Reject missing and extra arguments, empty action, traversal, literal wildcard and unexpected leading dash. Verify that help reads no fixture and rejection does not mutate any input.
3. Demonstrate two independent warnings and explain why converting them to an `elif` chain would lose information. Then express a separate mutually exclusive category with an ordered chain.
4. Compare two different known text files using `cmp -s`. Distinguish identical, different and operational failure. Use only a missing synthetic filename for the failure case. Preserve the exact status when a reader fails.
5. For a fixed harmless command returning 7, design a branch that prints a diagnostic and propagates 7 from a child script. Explain why `if ! command` followed by `$?` does not capture 7.
6. Design a `case` pattern table for `part1`, `part2`, `partX`, `part10`, an empty string and an unknown value. Predict the outcome of each. Explain how quoting a wildcard changes the match.
7. Explain why a script that reports a missing path and then exits 0 violates a stated rejection contract. Identify the exact line to change in your own solution and test the correction.
8. Draw a decision tree for the guided inspector. Identify which checks establish a precondition and which actual operation can still fail. State the trust assumptions, including the risk of concurrent directory changes.

Hints (not solutions): make a table of input, condition status, selected branch, stdout, stderr, final exit status and expected unchanged state; check count before using positional arguments; arrange the most restrictive patterns before broader ones; use fixed `printf` formats; inspect the return value before printing any diagnostic. Use `bash -n` first but require actual functional evidence. For questions involving unsafe alternatives, explain on paper without executing them.

## 17. Evidence, rollback and mastery

Record actual results separately from predicted outputs. Include environment type, Bash and utility versions, non-root admission, exact reviewed synthetic command, expected and observed branch, stdout/stderr, status, state before/after, explanation, and cleanup result. Redact actual usernames, paths containing personal identifiers, credentials and unrelated history. Do not publish whole environment dumps. A missing tool or unexecuted task is pending, not a pass.

For the guided activity retain the two `if` status traps, threshold trace, case pattern trace, the 17-case CLI matrix, byte comparisons and source preservation. For independent work retain the script and test plan and reproduce the result with different synthetic names. Record which evidence is guided or independently produced. No authoring-environment test establishes learner mastery.

### 17.1 Cleanup

The following applies only after completing the guided sequence in the original private lab, with no independent exercises mixed into it. Review and retain sanitized evidence first. Check exact ownership, physical location and contents. Do not use recursive removal, force flags or wildcard deletion. Remove only the explicitly named artifacts you created; if a known file was not created, omit it after inspection. Stop if any unexpected artifact, changed path or ongoing process is discovered.

```bash
printf 'lab=%s\n' "$lab"
pwd -P
ls -la -- input output
```

Only after verifying the physical path matches and the listed contents are expected, execute the following commands one by one. Removal is not guaranteed recoverable. Removing the two explicitly named symbolic links unlinks them, not their targets.

```bash
rm -- input/link.txt input/dangling.txt
rm -- input/sample.txt 'input/with space.txt' input/empty.txt
rm -- output/branch-inspect.sh output/expected.txt output/actual.txt output/diagnostic.txt output/source-expected.txt output/rejected.txt output/rejected-diagnostic.txt
rmdir -- input output
cd -- "$HOME" && rmdir -- "$lab"
```

An empty-directory removal failure means inspect, not escalate. If you are unsure of cleanup, retain the fixture or revert the disposable VM using the admitted recovery plan. Close the dedicated shell; its variable assignments and umask should not affect your ordinary shell.

### 17.2 Lesson-level mastery checklist

- [ ] Explain how Bash parses and executes conditional constructs, without equating them to printed Boolean words.
- [ ] Independently construct and trace simple, ordered and nested decisions.
- [ ] Select independent checks or exclusive branches according to the required behavior.
- [ ] Capture original status from a failed command and distinguish a false predicate from an error.
- [ ] Explain the no-match/no-branch status and why a successful diagnostic can mask failure.
- [ ] Select `case` for categorical dispatch, predict pattern order and include explicit rejection.
- [ ] Independently implement a read-only decision workflow and test both normal and negative cases.
- [ ] Verify output bytes, statuses, absence of unintended writes and cleanup.
- [ ] Explain interpreter compatibility, path trust, nonconcurrent fixture assumptions and scope limitations.

Demonstrate each applicable item without unsafe behavior before moving on. Remediate argument issues with lesson 31, predicate issues with lesson 32 and status masking with lesson 19. These are proposed lesson-level checks, not replacements for the module assessment or the upstream mastery policy. Repeat the independent exercise with a different fixture; if you only followed a recipe, mastery remains undemonstrated.

## 18. Curriculum handoff

Next: [34 — Bash for, while, until and loop control](34-bash-for-while-until-and-loop-control.md). The same status-driven decisions will control repetition and termination. [35 — Functions](35-bash-functions-local-variables-and-return-status.md) will help organize reusable guards; [37 — getopts](37-bash-getopts-and-script-help.md) formalizes short option processing. [38 — Error handling](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) covers contextual failure behavior, and [41 — Safe scripting](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md) expands input security. [42 — Portability](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md) deepens interpreter decisions.

Reuse the decision trees and verified status contracts in [Lab 06](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md), [Project 01](../Projects/01-reproducible-engineering-workspace-bootstrap.md), [Project 02](../Projects/02-interactive-dataset-file-organizer-with-safe-bash.md) and [Project 03](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md). These are planned curriculum destinations, not claims that their actual implementations or learner assessments are complete. Later Linux modules own system administration, advanced text processing, networking, performance and integrated readiness. Your goal here is to choose and verify one bounded, predictable course of action at a time.
