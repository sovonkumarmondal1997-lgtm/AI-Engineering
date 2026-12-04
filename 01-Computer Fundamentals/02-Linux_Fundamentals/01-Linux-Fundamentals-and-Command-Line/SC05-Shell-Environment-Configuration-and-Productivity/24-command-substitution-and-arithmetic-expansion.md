# 24 — Command Substitution and Arithmetic Expansion

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC05-Shell-Environment-Configuration-and-Productivity/`

## 1. Purpose and learning objectives

An ML engineer needs to count records in a small synthetic manifest, determine how many batches are required, and report the result. The shell must first collect the count, verify that the collection succeeded, validate the count as data, then calculate using a fixed expression. Merely printing a plausible number does not establish that the original command succeeded.

After this lesson, you should be able to:

- Use `$(command)` to capture stdout and explain which bytes are lost or preserved.
- Explain why legacy backticks are harder to read and nest, and recognize them in existing scripts.
- Preserve argument boundaries when using captured output, including embedded spaces and newlines.
- Distinguish captured text, diagnostics, and exit status; prevent a successful outer command from masking an inner failure.
- Explain the subshell environment and distinguish variable isolation from filesystem side effects.
- Evaluate integer expressions using `$((expression))`, variables, operators and parentheses.
- Predict integer division, remainder, base interpretation, invalid expressions and arithmetic limits.
- Validate bounded unsigned decimal text before calculating; reject arbitrary expressions and unsafe filenames.
- Choose shell arithmetic for simple bounded calculations and a suitable programming language for complex numeric processing.

This is a foundational Bash lesson with advanced reasoning within its scope. It is not a general arithmetic-expression evaluator, a data-science numeric library, or a replacement for later robust scripting and security lessons.

## 2. Prerequisites and study method

| Earlier learning file | Knowledge reused |
|---|---|
| [04 — Command syntax and status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Command results and immediate status capture. |
| [09 — Private temporary workspaces](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Safe fixture creation. |
| [14 — Expansion and globbing](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) | Splitting and pathname expansion. |
| [15 — Quotes and escaping](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Protected argument boundaries. |
| [16 — Streams and descriptors](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) | Stdout, stderr and inherited resources. |
| [17 — Redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | Separate output and diagnostic capture. |
| [19 — Chaining and status](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Gate dependent work. |
| [20 — Variables and environment](20-shell-variables-export-env-printenv-and-unset.md) | Assignments and child isolation. |
| [21 — PATH, HOME and locale](21-path-home-shell-and-locale-configuration.md) | Reproducible environment. |
| [22 — Startup files](22-bash-startup-files-profile-bashrc-and-login-shells.md) | Clean controlled shell invocation. |
| [23 — History and aliases](23-history-reverse-search-tab-completion-and-aliases.md) | Avoid unexpected interactive substitutions and secret exposure. |

Reuse Stage 0 concepts of processes, integer representation and finite memory. Revisit the Stage 1 overview safety policy and lab admission before executing anything. Predict values, output streams, exit statuses and side effects before each experiment. Execute one experiment on a fresh fixture, compare the observed evidence with the expected result, then explain any differences. All example outputs below are **documented expected** for the stated Bash/GNU environment; they are not results from your own machine.

## 3. Command substitution: use output as a value

### 3.1 What happens internally?

`$(command)` is a shell expansion, not a string literal or a function-return interface. Bash parses the enclosed command, executes it in a subshell environment and uses its standard output as replacement text. The outer shell continues expanding and constructing the containing command. This describes ordinary `$(...)` in Bash; do not assume every other shell extension behaves identically.

```text
Parent Bash parses: result=$(producer)
                       |
                       v
                subshell environment
                producer -> fd 1 -> capture
                         -> fd 2 -> inherited diagnostic destination
                       |
                       v
         capture stdout; remove all trailing LF bytes
                       |
                       v
           assign text to result in parent shell
           assignment-only status reflects substitution status
```

The capture is generally a pipe or equivalent shell-managed mechanism; do not rely on a specific internal descriptor number or implementation. The shell waits for the captured output to be collected. This is not a streaming interface for the caller: large output consumes memory and may block progress until the producer closes its output. Use files or pipelines for large or binary data.

| Form | Meaning | Engineering use |
|---|---|---|
| `value=$(command)` | Assign captured stdout; assignment avoids splitting and globbing | Collect a small result and check status. |
| `printf '%s\n' "$(command)"` | Pass one argument, preserving internal whitespace | Display small known-good output; does not propagate the producer's status. |
| `printf '%s\n' '$(command)'` | Print literal syntax | Explain a command without running it. |
| `` value=`command` `` | Legacy command substitution | Read older scripts; prefer modern form. |
| `$(< file)` | Bash shortcut for reading a file's contents into substitution | Small trusted text only; still removes trailing newlines. Not a portable replacement for `$(cat file)`. |

The syntax `$(...)` permits intuitive nesting, such as `$(printf '%s' "$(printf 'alpha')")`. Backticks require special backslash handling for nested substitutions and can be difficult to distinguish from apostrophes. Prefer the modern syntax when maintaining code. Both execute the command; neither is a sanitization mechanism.

### 3.2 Newlines, NUL bytes and argument boundaries

Consider stdout `one LF two LF LF` (LF means newline). The captured string is `one LF two`: all trailing LF bytes are removed, but the internal LF remains. In the C locale this is seven bytes (3 + 1 + 3), versus nine originally. An entirely newline-only output becomes an empty string. Trailing spaces are not the same as trailing LF and are retained unless later splitting removes them. A shell variable cannot faithfully store arbitrary binary bytes including NUL. Capture a binary stream directly to a file, not a variable.

The assignment `value=$(command)` preserves the resulting string without field splitting or globbing. But using `$value` unquoted later can split it and expand patterns. Similarly, an unquoted direct substitution in a command argument can yield zero, one or many arguments. Double quotes preserve the substituted text as one argument, even if empty. They do not prevent the inner command from executing. Single quotes suppress the substitution entirely.

Use `printf '%s\n' "$value"`, not `printf "$value"`: the latter makes data the format string. Quoting a pathname preserves boundaries, but does not establish that it is an authorized destination or prevent option interpretation. Do not blindly use returned text as a command, argument list, path or code. Avoid `eval` and dynamic shell-code construction.

### 3.3 Status and side effects are separate from output

| Question | Where to look |
|---|---|
| What bytes did the producer return? | Captured variable or output file. |
| What went wrong? | Stderr and the command's documented status. |
| Did the assignment-only substitution succeed? | `$?` immediately after assignment, or use an `if` gate. |
| Did the outer `printf` succeed? | Status of that `printf`, not the inner producer. |

An assignment-only command with a substitution normally returns the status of its last substitution (assuming the assignment itself succeeds). Multiple substitutions can therefore mask earlier failures. `export value=$(command)` is an invocation of `export`; its status need not reflect the producer's status. Separate assignment, verification and export. A substitution can return partial stdout even when its status is nonzero, and can succeed with empty output. Validate both status and data contract.

Ordinary substitutions execute in a subshell environment: changing a scalar variable or working directory inside does not update the parent's corresponding state. But file writes, network requests and other effects on shared resources are real. A subshell is not an isolation boundary for untrusted code. The lesson uses only bounded local synthetic inputs and no networking.

## 4. Arithmetic expansion: compute an integer value

### 4.1 Mechanism and syntax

Bash recognizes `$((expression))` as arithmetic expansion. It evaluates the expression using shell integer rules and substitutes the resulting text. Unlike ordinary command substitution, arithmetic does not require running an external calculator. Expressions can reference variables by name, and assignment or increment operators can modify variables in the evaluating shell. Use simple side-effect-free expressions until you need mutation deliberately.

```text
Expression: 3 + 4 * 2
              |   |
              |   +-- 4 * 2 = 8 (multiplication first)
              +------ 3 + 8 = 11
Expansion replaces the expression with the text 11.
```

| Operator group | Examples | Result or interpretation |
|---|---|---|
| Parentheses | `(3 + 4) * 2` | 14; explicit grouping. |
| Unary signs | `-7`, `+7` | Signed values. |
| Exponentiation | `2 ** 3` | 8 (Bash; not generally portable). |
| Multiply/divide/remainder | `7 / 2`, `7 % 2` | 3, 1. |
| Add/subtract | `9 - 4 + 1` | 6; left associative. |
| Comparison | `3 < 4`, `3 == 4` | 1, 0 respectively. |
| Boolean | `1 && 0`, `0 \|\| 1`, `!0` | 0, 1, 1 respectively. |
| Bitwise | `6 & 3`, `1 << 3` | 2, 8; revisit number representation. |
| Assignment/increment | `n += 2`, `n++`, `++n` | Can mutate shell state. |
| Conditional | `condition ? a : b` | Evaluate selected expression. |

This is a working subset of Bash's operator table, not a full precedence chart. Multiplication, division and remainder bind before addition/subtraction; comparisons bind before logical AND/OR. Use parentheses to make nontrivial intent explicit. Logical AND/OR inside arithmetic operate on integer truth (0 false, nonzero true), whereas shell command lists interpret exit status 0 as success. Do not confuse them.

### 4.2 Integer division, overflow and scope

Bash uses fixed-width signed integer arithmetic, without overflow checking. The exact width depends on the build. Division truncates toward zero: `7 / 2` gives 3 and `-7 / 2` gives -3. The remainder from `-7 % 2` is -1. For nonzero divisor `b`, within representable bounds, `a = (a / b) * b + a % b`. Division by zero is an error. Decimal fractions such as `2.5` are not ordinary Bash integer literals. Do not use Bash arithmetic for model metrics, probabilities, currency, large token-cost aggregates, or exact arbitrary-precision calculations without a separately justified numeric representation.

For small nonnegative `n` and positive `b`, the required number of groups of at most `b` items is `n / b + (n % b != 0)`. For example, 7 items in groups of 3 give 2 full groups and 1 extra group, hence 3 groups. This avoids the intermediate `n + b - 1` that could overflow near the maximum. It does not remove all bounds requirements.

`$((...))` supplies a value as text. By contrast, Bash's `((...))` is an arithmetic command: its status is 0 when the resulting value is nonzero, and 1 when the value is zero (an invalid expression can also fail). Use the latter carefully in status-sensitive code. Later lessons cover tests and robust control flow.

### 4.3 Variables, numeric bases and untrusted inputs

Arithmetic identifiers are not merely substituted as literal decimal strings. Bash can recursively evaluate a variable's contents as an arithmetic expression; explicit parameter expansion may also insert expression syntax. Unset or null variables ordinarily evaluate to zero in arithmetic when nounset is disabled, which can hide missing input. Do not use an arbitrary string as an arithmetic expression, even if double-quoted. Arithmetic contexts may evaluate unexpected references and expansions. Do not use a shell arithmetic context as a validation step for untrusted text, including array indices, integer-attribute assignments or numeric comparisons that evaluate expressions.

Integer constants beginning with `0` are interpreted as octal unless an explicit base is supplied; `010` means 8, not 10, and `08` is invalid in octal. `0x10` is hexadecimal 16. Bash's `10#digits` denotes decimal. Do not apply `10#` blindly to empty text, signed values, large numbers or arbitrary strings.

For this lab's small **unsigned decimal count**, use a fixed grammar of one to six ASCII digits. Reject all other values; then explicitly interpret the validated digits in base 10. The range is 0–999999, which is small enough for the calculations here. Signs, blanks, decimals, scientific notation and expressions are outside this contract. This is not a general-purpose validator. `[[ text =~ pattern ]]` is a Bash regex condition (a limited preview of later lessons): the literal pattern below is fixed, unquoted, anchored at both ends and contains an explicit list of the ten digits. Do not let input supply the pattern. The controlled lab uses `LC_ALL=C`. Length validation is important because a syntactically valid number can still overflow.

## 5. Choosing an appropriate operation

| Need | Choose | Trade-off |
|---|---|---|
| Small textual command result | Quoted `$(...)` with checked status | Convenient; removes trailing newlines. |
| Preserve all bytes or stream large data | File redirection or pipeline | No scalar capture; manage output lifecycle and status. |
| Bounded integer counts and simple grouping | Fixed `$((...))` after validation | Fast and local; finite range and no fractions. |
| Precise decimal or complex numerical analysis | Python or a suitable numeric tool | Additional runtime and explicit parsing; choose integer, decimal or floating-point semantics intentionally. |
| Full structured data | Proper parser | Do not infer record counts from arbitrary human-readable output. |

`wc -l` counts newline characters, not necessarily logical records. In this lesson, the fixture contains three newline-terminated text records, so the count is three. Real CSV may contain quoted newlines; a model dataset may have headers or binary storage. Choose the correct format-aware reader later in the curriculum.

## 6. Laboratory admission and standard fixture

Use an authorized Linux home, an ordinary non-root account and a dedicated Bash session (lesson 02). No host-mounted Windows data, symlinked home, shared production directory, real credentials, network calls or package installation. Confirm the absolute home is authorized, not a symlink and owned by the learner. Confirm utilities are the expected local Bash and GNU implementations. Inspect local `man bash` (EXPANSION, ARITHMETIC EVALUATION, SIMPLE COMMAND EXPANSION), `help printf`, `help test` and `wc --help` if available. If Bash or the required GNU options are unavailable, record the limitation and use paper predictions; do not mark live mastery passed.

Start a fresh dedicated controlled shell for each experiment. Do not run the blocks in your normal working shell. An example clean launch after admission is `env -i HOME="$HOME" PATH=/usr/bin:/bin LC_ALL=C HISTFILE=/dev/null bash --noprofile --norc -i`; verify the trusted system paths are suitable on your lab. Disable history recording in that shell with `set +o history`. This launcher does not create a security sandbox. Use only the literal, reviewed exercises. Never enter real secrets. Verify `id -u` is nonzero before continuing. Check Bash version and `LC_ALL=C`; default expansion options, no errexit or nounset for this lesson's intentional failure tests.

**Setup A — run once per experiment:**

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Stop unless the command succeeded and the physical path is the newly created private directory under the authorized home. Do not reuse an earlier fixture. Verify each write target is absent and the directories are not symlinks. Then run setup B; stop on any failure.

```bash
mkdir -- input output logs &&
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
printf 'one\n' > 'input/with space.txt' &&
printf 'hidden\n' > input/.hidden &&
printf 'dash\n' > input/-note.txt
```

All subsequent paths refer only to these synthetic files and fresh named outputs within this lab. Keep the session in the lab root. For each experiment, use a new fixture, perform its exact steps, then follow section 11 cleanup. For negative examples a child Bash confines fatal expansion errors to that child. Do not execute unrestricted or user-supplied arithmetic strings. No large allocations or destructive commands are required.

## 7. Guided practical experiments

### Experiment 1 — Roadmap baseline and worked arithmetic

Predict how many newline bytes remain and evaluate the two expressions on paper.

```bash
value=$(printf 'one\ntwo\n\n')
printf '<%s>\n' "$value"
printf 'total=%s\n' "$((3 + 4 * 2))"
printf 'division=%s\n' "$((7 / 2))"
```

Expected stdout:

```text
<one
two>
total=11
division=3
```

Expected status 0. The angle brackets surround one argument spanning two lines. Multiplication happens first; division is integer division. Explain why command substitution and arithmetic expansion are distinct operations even though both begin with `$(`.

### Experiment 2 — Legacy syntax, nesting and newline loss

```bash
modern=$(printf 'alpha\n')
legacy=`printf 'alpha\n'`
nested=$(printf 'outer:%s' "$(printf 'inner\n')")
raw=$(printf 'one\ntwo\n\n')
empty=$(printf '\n\n')
printf 'modern=<%s> legacy=<%s>\n' "$modern" "$legacy"
printf '%s\n' "$nested"
printf 'captured-bytes=%s empty-length=%s\n' "${#raw}" "${#empty}"
```

Expected stdout: `modern=<alpha> legacy=<alpha>`, `outer:inner`, `captured-bytes=7 empty-length=0` on separate lines; status 0. `${#name}` measures string length in characters (bytes coincide in this C-locale ASCII example). Explain why modern syntax is easier to nest and why an empty string does not prove failure.

### Experiment 3 — Quoted versus unquoted capture

This deliberately compares unquoted expansion only in a read-only `printf` on the standard fixture. Never transfer that unquoted pattern to file operations.

```bash
value=$(printf 'input/*.txt')
printf 'literal=<%s>\n' "$value"
printf 'expanded=<%s>\n' $value
printf 'quoted=<%s>\n' "$(printf 'two words')"
printf 'split=<%s>\n' $(printf 'two words')
```

Expected stdout, under the C locale and default glob settings:

```text
literal=<input/*.txt>
expanded=<input/-note.txt>
expanded=<input/sample.txt>
expanded=<input/with space.txt>
quoted=<two words>
split=<two>
split=<words>
```

Expected status 0. Globbing runs after splitting; the match containing a space remains a single argument. The hidden file is excluded. The output of a substitution is not reparsed as shell command syntax, but unquoted text can still change argument boundaries.

### Experiment 4 — Stdout, stderr and partial results

```bash
value=$({ printf 'partial\n'; printf 'synthetic warning\n' >&2; exit 7; } 2> logs/capture.err)
rc=$?
printf 'capture=<%s> status=%s\n' "$value" "$rc"
cat -- logs/capture.err
```

Expected stdout: `capture=<partial> status=7` followed by `synthetic warning` on a new line. The brace group routes the producer’s stderr to the log *inside* the substitution; `cat` subsequently displays the saved diagnostic as stdout. In Bash, a redirection attached to the outer assignment is not a reliable way to capture diagnostics emitted during the assignment’s expansion. Place the redirection where the producer runs. The assignment status is 7, while the final `cat` should succeed. `logs/capture.err` contains the warning plus LF. Never accept the partial value as a successful result merely because it is nonempty.

### Experiment 5 — Masked status and guarded assignment

```bash
printf 'outer=<%s>\n' "$(printf 'partial'; exit 7)"
outer_rc=$?
printf 'outer-status=%s\n' "$outer_rc"
if value=$(printf 'partial'; exit 7); then
    printf 'unexpected success\n'
else
    inner_rc=$?
    printf 'rejected=<%s> producer-status=%s\n' "$value" "$inner_rc"
fi
```

Expected stdout: `outer=<partial>`, `outer-status=0`, `rejected=<partial> producer-status=7` on separate lines. The last reporting command succeeds, so the outer block ends with status 0. A production caller must propagate failure when required; this experiment prints the original status to teach the distinction. Never overwrite `$?` with a logging command before saving it. The `if` syntax is a preview of lesson 33.

### Experiment 6 — Subshell state versus shared files

```bash
label=parent
value=$(label=child; printf '%s' "$label"; printf 'created\n' > output/side-effect.txt)
rc=$?
printf 'capture=%s parent=%s status=%s\n' "$value" "$label" "$rc"
cat -- output/side-effect.txt
```

Expected stdout: `capture=child parent=parent status=0`, then `created`. The generated file exists and contains `created` plus LF. The variable change is isolated; the filesystem write is not. This is a fresh authorized target only. The last command inside the substitution determines its status in this example.

### Experiment 7 — Integer operators and variable evaluation

```bash
n=7
b=3
printf 'full=%s remainder=%s groups=%s\n' "$((n / b))" "$((n % b))" "$((n / b + (n % b != 0)))"
printf 'negative=%s remainder=%s\n' "$((-7 / 2))" "$((-7 % 2))"
printf 'grouped=%s power=%s compare=%s\n' "$(((3 + 4) * 2))" "$((2 ** 3))" "$((n > b))"
printf 'logic=%s bits=%s\n' "$((1 && 0))" "$((6 & 3))"
```

Expected stdout:

```text
full=2 remainder=1 groups=3
negative=-3 remainder=-1
grouped=14 power=8 compare=1
logic=0 bits=2
```

Expected status 0. Verify `7 = 2 × 3 + 1` and `-7 = -3 × 2 - 1`. Relate grouping to small data batches; no actual GPU or dataset processing is performed.

### Experiment 8 — Base interpretation and validated decimal input

```bash
printf 'octal=%s hex=%s\n' "$((010))" "$((0x10))"
raw=008
if [[ $raw =~ ^[0123456789]{1,6}$ ]]; then
    count=$((10#$raw))
    printf 'decimal=%s next=%s\n' "$count" "$((count + 1))"
else
    printf 'rejected\n'
fi
raw='3+4'
if [[ $raw =~ ^[0123456789]{1,6}$ ]]; then
    printf 'unexpected acceptance\n'
else
    printf 'expression rejected before arithmetic\n'
fi
```

Expected stdout: `octal=8 hex=16`, `decimal=8 next=9`, `expression rejected before arithmetic` on separate lines; status 0. The second input is never evaluated. The grammar and length bound precede conversion. Do not change the example into a user-controlled calculator.

### Experiment 9 — Controlled arithmetic failures and zero-valued results

Each error is deliberately invoked in a separate clean noninteractive child Bash. Only fixed literal expressions are passed. Do not run the failing expressions directly in a shell you rely on.

```bash
bash --noprofile --norc -c 'printf "never=%s\n" "$((7 / 0))"' 2> logs/division.err
rc=$?
printf 'division-status=%s\n' "$rc"
test -s logs/division.err && printf 'division diagnostic present\n'
bash --noprofile --norc -c 'printf "never=%s\n" "$((08))"' 2> logs/octal.err
rc=$?
printf 'octal-status=%s\n' "$rc"
test -s logs/octal.err && printf 'octal diagnostic present\n'
(( 1 - 1 ))
rc=$?
printf 'arithmetic-command-status=%s\n' "$rc"
printf 'expansion=%s\n' "$((1 - 1))"
```

Expected on the stated Bash environment: `division-status=1`, `division diagnostic present`, `octal-status=1`, `octal diagnostic present`, `arithmetic-command-status=1`, `expansion=0` on separate lines. Diagnostic wording and exact error status can vary; require nonzero error status, nonempty diagnostics and absence of `never=` output. The final `printf` succeeds. Arithmetic expansion of zero is valid; the arithmetic command's false status is a different contract. Do not infer that a nonzero arithmetic-command status necessarily means an invalid expression.

### Experiment 10 — Integrated bounded metadata and batch planning

```bash
(
    if raw=$(wc -l < input/sample.txt) && [[ $raw =~ ^[0123456789]{1,6}$ ]]; then
        count=$((10#$raw))
        batch=2
        groups=$((count / batch + (count % batch != 0)))
        (set -C; printf 'records=%s\nbatch-size=%s\ngroups=%s\n' "$count" "$batch" "$groups" > output/summary.txt)
        write_rc=$?
        printf 'write-status=%s\n' "$write_rc"
        if test "$write_rc" -eq 0; then
            cat -- output/summary.txt
        else
            exit "$write_rc"
        fi
    else
        printf 'count collection or validation failed\n' >&2
        exit 1
    fi
)
```

Expected stdout:

```text
write-status=0
records=3
batch-size=2
groups=2
```

Expected status 0, summary contains the last three lines plus terminal LF. GNU `wc -l` with standard input only produces the count here. Other implementations may pad with spaces: reject rather than silently reinterpret unexpected formatting, then consult their documentation. The batch size is a fixed positive integer, so division is valid. `set -C` (noclobber) runs in a subshell; it refuses ordinary existing regular-file output targets. It is not a general symlink or race defense. The outer parentheses create a subshell so that the explicit failure exits do not terminate the dedicated lab shell. The outer block propagates the failed write status, or returns 1 for failed collection/validation. Capture its status immediately. If the write failed, stop and inspect the synthetic directory. On a successful run, verify with `cat -- output/summary.txt` and `stat -- output/summary.txt`. In production, also require a publication policy that accounts for partial writes and durability; those patterns are covered downstream.

## 8. Troubleshooting, safety and compatibility

| Symptom | Likely mechanism | Safe response |
|---|---|---|
| Lines appear joined | Trailing LF removal, or unquoted expansion splitting internal whitespace | Compare direct file capture and quoted output; preserve bytes using redirection. |
| Output appears valid despite failure | Producer emitted partial data, or outer command masked status | Separate the assignment and immediately capture status; reject on failure. |
| Value becomes several arguments | Unquoted splitting/globbing | Quote the expansion and inspect arguments before acting. |
| Value looks like a number but changes meaning | Octal prefix or recursive arithmetic evaluation | Validate bounded decimal text before explicit base conversion. |
| Division produces an unexpected integer | Truncation toward zero | Check units and numeric contract; use an appropriate numeric tool for fractions. |
| Expansion reports an error and command never runs | Invalid arithmetic or zero divisor | Inspect fixed expression and inputs; reproduce only in a disposable child. |
| Result wraps or seems implausibly negative | Fixed-width overflow | Bound operands and intermediate results; choose a larger or arbitrary-precision representation. |
| Parent variable unchanged | Ordinary substitution runs in a subshell environment | Return needed small data via stdout; do not rely on child mutations. |
| A file changed unexpectedly | Shared filesystem effects persist | Stop; inspect exact authorized target and recover from known-good fixture. |

Prefer the ordinary portable `$(...)` and `$((...))` for basic arithmetic and capture. Bash-specific features in this lesson include `[[ =~ ]]`, explicit `base#number` notation, exponentiation and `((...))`; do not assume POSIX `sh`, dash, BusyBox or zsh behaves identically. Bash releases can also differ in extension syntax and error handling. Inspect installed documentation and record versions. The C locale is deliberately selected for deterministic pattern and character-count examples. If a command is unavailable, do not install it automatically; use documented/paper predictions and mark the live check pending.

Security rules: never evaluate arbitrary arithmetic or shell source, never expose environment values or real credentials in diagnostics, never capture unbounded logs or binary artifacts in shell variables, and never accept arbitrary command output as a trusted filename. Quoting is necessary for preserving text but is not input validation. Use a small known grammar, a range bound and a fixed expression. Review ownership, path authorization and symlink boundaries before each write. Limit experiments to the four tiny source files and named outputs.

## 9. Engineering applications and trade-offs

| Discipline | Application | Boundary |
|---|---|---|
| Software engineering | Collect a known version label, count synthetic tests | Check process status and expected output contract. |
| Data engineering | Count newline-terminated manifest entries; plan small batches | Structured formats require format-aware parsers. |
| DevOps/SRE/platform engineering | Collect bounded status metadata and compute worker-group counts | Do not treat human-readable status text as machine-readable truth. |
| ML/MLOps | Calculate the number of batches for a bounded manifest | Fractional metrics and large tensor operations belong to numeric libraries. |
| GenAI/agentic AI infrastructure | Count validated local task entries for a small queue | Do not execute agent-generated expressions; token costs require precise units and numeric handling. |
| Backend and solution architecture | Preserve diagnostics and result fields as separate interfaces | For complex workflows use structured results, explicit error propagation and a tested runtime. |

Command substitution trades convenience for buffering and potential loss of trailing newlines. Arithmetic expansion trades external process overhead for a limited integer representation and an expression-evaluation attack surface. Keep shell glue small; offload complex parsing, sensitive computation and multi-step business logic to a suitable language when the contract exceeds these bounds. No paid tools, GPU, services or cloud accounts are required.

## 10. Independent practice (no supplied solutions)

Complete these using fresh fixtures, the earlier concepts, and local documentation. Record predictions before running commands. Do not copy the guided solution with only a renamed variable. These are outcome-based tasks; no complete solutions are provided here.

| ID | Challenge | Acceptance condition |
|---|---|---|
| I1 | Capture a three-line synthetic value ending in three LF bytes and include a trailing space on the last nonempty line. | Predict and demonstrate which bytes survive; distinguish a space from LF. |
| I2 | Refactor a legacy nested backtick expression you invent using only fixed `printf` commands. | Same bounded output; explain readability and escaping differences. |
| I3 | Compare a synthetic empty capture, a multiword capture and a glob-like capture. | Demonstrate correct argument counts without executing any generated text. |
| I4 | Create a harmless producer with a different nonzero status and partial output. | Keep diagnostics separate and show why nonempty output is not proof of success. |
| I5 | Design a status gate for two independent producers, the first failing and second succeeding. | Show why capturing the final status alone is insufficient; dependent work must not run. |
| I6 | Predict results for 17 records in groups of 5, zero records in groups of 4 and exactly divisible counts. | Show quotient, remainder and group-count invariant without overflow-prone intermediate arithmetic. |
| I7 | Test an unsigned decimal validator with `000000`, `000009`, `999999`, empty text, a sign, seven digits, and a decimal fraction. | Reject outside-contract text before arithmetic; correct base-10 conversion of accepted text. |
| I8 | Explain three cases: `0` as arithmetic expansion, a false arithmetic-command result, and an invalid literal expression in a child shell. | Distinguish output, status and error; parent remains usable. |
| I9 | Capture a small known fixture's byte count and calculate a bounded estimate using fixed integer units. | Report source status, validation, units and range assumptions; preserve fixture contents. |
| I10 | Design a fresh summary workflow for an absent input file and for a valid input file. | No successful summary is published after failed collection; valid case has verified exact fields and safe destination. |

For any extra synthetic output, record the exact filename before creating it, use a new private workspace, and remove it by exact name only after inspection. Do not expand scope into external files, network commands or arbitrary calculators. Ask for feedback only after submitting your own reasoning and observed evidence.

## 11. Evidence, explicit cleanup and mastery gate

For each experiment retain a sanitized record: ID, Bash and utility versions, environment class, exact synthetic command, predicted stdout/stderr/status, observed result, explanation, recovery and remaining limitation. Do not publish account names, actual home paths, complete environment, history or secrets. Separate **observed (learner lab)** from **documented expected**, and identify any paper-only result. Confirm source contents, file identity and modification time remain unchanged; access times may change from reads. Compare the summary or diagnostic contents and check actual existence when required (empty output alone is insufficient). If any result differs, stop and inspect the setup and documentation rather than forcing the predicted result.

**Cleanup:** stay in the lab root; verify `pwd -P` matches the original admitted private directory, verify all known entries are synthetic and no unexpected entries or symlinks exist. Inspect `ls -la -- input output logs` and confirm the exact targets. Preserve only sanitized learning notes outside the disposable directory in an authorized location. If the checks fail, stop; do not broaden the removal commands. After any independent exercise, remove its own explicitly identified synthetic additions separately. The following removes only this lesson's known names (some generated files are intentionally absent). Run only after verification.

```bash
rm -f -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt output/side-effect.txt output/summary.txt logs/capture.err logs/division.err logs/octal.err &&
rmdir -- input output logs &&
cd -- "$HOME" && rmdir -- "$lab"
```

Check status 0 and absence of the lab directory. If `rmdir` fails, inspect unexpected entries; do not use recursive deletion. Exit the dedicated lab shell after cleanup. In an authorized disposable VM, reverting the designated snapshot is an alternative recovery option. Do not modify actual profiles or global shell settings.

| Mastery gate | Evidence required |
|---|---|
| Explain command substitution | Correct diagram of execution, captured stdout, diagnostic stream, newline removal and outer expansion. |
| Preserve data boundaries | Predict and demonstrate single/multiple arguments, empty output and exact newline behavior. |
| Interpret statuses | Demonstrate successful capture, failed capture with partial data and masked failure, with correct immediate status capture. |
| Calculate accurately | Correctly explain precedence, division/remainder, base conversion and group-count examples. |
| Validate safely | Reject all invalid independent inputs before arithmetic; explain overflow and recursive evaluation hazards. |
| Apply independently | Complete I1–I10 with predictions, observed evidence or explicit pending status, and safe cleanup. |

Pass only when all core concepts can be explained without copying commands, all required independent exercises meet their acceptance conditions in an admitted environment, and no safety violation or unresolved mismatch remains. Paper-only evidence is useful but does not replace the practical gate. Reattempt failed tasks with a fresh fixture and corrected reasoning.

## 12. Key takeaways and next lesson

- `$(...)` captures stdout as text, removing trailing LF bytes; stderr and status are distinct.
- Quote substitutions and expanded variables to preserve argument boundaries, but validate data before acting on it.
- `$((...))` computes fixed-width integers, not decimal fractions. Use a fixed expression and validate bounded inputs before evaluation.
- The subshell's variable state is isolated; its filesystem side effects are not. Prefer explicit verification and small local workflows.
- Select an appropriate programming language for complex numeric, binary or structured-data processing.

This completes SC05's theoretical sequence. Apply the environment and shell-startup knowledge in [Lab 04 — Environment, PATH and shell startup diagnosis](../Labs/04-environment-path-and-shell-startup-diagnosis.md) when scheduled. Reinforce conditions in [lesson 33](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md) and safe input handling in [lesson 41](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md). Next scheduled learning file: [25 — Jobs, bg, fg, nohup, disown and terminal sessions](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md). Do not advance until the current lesson's required practice and mastery review are complete.
