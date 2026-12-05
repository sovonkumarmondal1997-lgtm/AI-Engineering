# 32 — Bash Tests, Bracket Expressions, Comparisons and Exit Codes

| Curriculum context | Value |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `02-Linux_Fundamentals/` |
| Module | `01-Linux-Fundamentals-and-Command-Line/` |
| Subcategory | `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/` |
| File | `32-bash-test-brackets-comparisons-and-exit-codes.md` |
| Scheduled position | 33 of 62 (original lesson number 32) |
| Level | Beginner → advanced within foundational conditional evaluation |
| Suggested study effort | 100–140 minutes, plus independent practice and remediation |

## 1. Purpose and learning outcomes

A script that receives arguments but never checks them may run with an empty name, a nonexistent file or an invalid quantity. Before a dataset preparation tool reads a file, it needs to know whether the input is an acceptable regular file. Before an experiment launcher accepts a requested worker count, it needs to know whether the supplied text represents an allowed integer. The decision is separate from the action. This lesson teaches how to construct and evaluate those decisions; the next lesson teaches how to organize complete branches around them.

By the end, you should be able to:

- Explain why Bash represents successful conditions using exit status zero rather than a printed Boolean value.
- Construct simple `test` and `[ ... ]` expressions and explain their argument boundaries.
- Use `[[ ... ]]` as Bash conditional syntax and distinguish it from an ordinary command.
- Compare strings, validate bounded decimal integers, and interpret common filesystem predicates.
- Explain literal equality, shell-pattern matching and introductory regular-expression matching without confusing any of them with filename expansion.
- Combine conditions with AND, OR and NOT; predict short-circuit evaluation and its effect on status.
- Distinguish false, invalid expressions, shell syntax errors and failed operations.
- Use `(( ... ))` for arithmetic tests with known, validated values and understand its status convention.
- Reject missing, malformed, out-of-range and unauthorized inputs before operations; verify actual results after checks.
- Choose portable tests or explicitly Bash-specific syntax based on the script's interpreter contract.

## 2. Prerequisites and study sequence

| Earlier lesson | Reuse here |
|---|---|
| [04 — Command syntax and status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Command tokens and immediate status capture. |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Inspect the actual implementation's help. |
| [08 — Paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md), [09 — Temporary resources](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md), [10 — File operations and links](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md), [12 — Metadata and canonical paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Private fixture, object type, link versus target, path authorization. |
| [13 — Resolution](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md), [14 — Expansion](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md), [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Builtins, executable lookup, splitting and pattern syntax. |
| [16 — Streams](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), [19 — Chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Separate output from status and reuse conditional execution. |
| [24 — Arithmetic](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md), [28 — Terminal I/O](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md) | Integer arithmetic and safe fixed-format output. |
| [30 — Scripts](30-bash-scripts-shebang-execution-and-arguments.md), [31 — Parameters](31-bash-parameters-positional-arguments-and-shift.md) | Interpreter, arguments, missing versus empty values, explicit failure status. |

Reuse Stage 0 operating-system, filesystem and Boolean-logic knowledge and the lab admission and safe-command policies of `00-Stage-1-Overview/`. If you cannot explain why `"two words"` forms one argument, revise lesson 15; if you cannot capture `$?` or distinguish absence from an empty argument, revise lessons 19 and 31. A few minimal `if ... then ... fi` guards are used as supervised recipes. Full branching belongs to lesson 33; loops, functions, arrays, option parsing and detailed error handling belong to later lessons.

Learning cycle: predict the condition → inspect the syntax → execute a bounded test → capture status immediately → explain true, false or error → repeat with a contrasting value → verify actual data/state → record sanitized evidence. Do not advance merely because one example ran.

## 3. The conditional evaluation mental model

### 3.1 What is a condition?

A condition asks whether a proposition holds. For example, “Is the argument count exactly two?” or “Does this path resolve to a readable regular file?” A comparison is one way to form a condition; a command that completes successfully is another. Bash conditional control flow operates on command exit statuses. It does not require a Boolean variable type, nor does it parse a program's printed word `true` or `false`.

| Expression result | Conventional status from `test` / `[` | Interpretation |
|---|---:|---|
| Condition satisfied | 0 | True |
| Condition not satisfied (or no expression) | 1 | False |
| Invalid evaluation | Greater than 1 (often 2 in Bash/GNU) | Error; not evidence that the intended comparison was false |

The shell can use any command status for control flow: zero takes a success path, nonzero takes a failure path. The finer distinction above is specific to the test operation. A program may define other meanings for its nonzero statuses; inspect its contract. Shell syntax errors can prevent execution before any test runs. Not every malformed-looking test returns an error: argument-count rules can make a different valid expression out of the words you supplied.

### 3.2 How the shell evaluates a test

```text
Source text: [ "$count" -ge 1 ]
    |
    v
Bash parses ordinary command words and expands parameters
    [       3       -ge       1       ]
    |       |        |        |       |
 command  operand operator  operand  required final argument
    |
    v
Bash resolves [ (normally a builtin)
    |
    v
Builtin checks its expression and compares integers
    |
    v
Exit status 0, normally no stdout
    |
    v
Shell makes the status available through $? or a conditional list
```

This is a conceptual trace, not a recorded system-call trace. The shell performs expansion before the ordinary command receives arguments; the test evaluator interprets those arguments. File tests may obtain metadata or permission information from the OS. A Bash builtin normally executes within the shell process; an external utility uses a separate executable, subject to shell execution optimizations. `[[ ... ]]` instead has special grammar parsed by Bash itself. There is no external executable named `[[` required for Bash to evaluate it.

### 3.3 Output versus status

`test` usually prints nothing, even when true. For a valid expression it communicates via its status. Diagnostics for invalid expressions generally appear on stderr. An immediate `printf` can display the status for learning, but `printf` itself then becomes the latest command. For later reasoning, save the value first (`rc=$?`). A successful status indicates that the specific condition held at the instant it was evaluated; it does not prove your entire task succeeded.

## 4. Safe workspace and tool admission

Use an admitted Ubuntu VM, WSL 2 Linux home or normal-user native Linux lab. A container is suitable for these noninteractive operations if Bash, utilities and a writable private Linux directory are available. Do not use a Windows-mounted directory, shared project repository, personal data, privileged shell, production host or a directory another process can modify. No package installation, network, GPU or paid resource is required for the examples when the listed tools are present. A private directory is an operational boundary, not a security sandbox for hostile code.

Open a dedicated Bash session with no personal startup files (for example, `env -u BASH_ENV -u ENV bash --noprofile --norc` on GNU/Linux after checking the trusted Bash resolution). Use ordinary default Bash matching and compatibility settings; if your environment exports unusual shell options, use the approved clean lab profile instead of changing your main shell. Type commands one line at a time. First verify identity, implementation and required tools:

```bash
id -u
bash --version
type -a test '['
type '[['
command -v mktemp mkdir touch ln head cat cmp ls rm rmdir
help test
help '[['
```

Expected: a nonzero UID, Bash version, builtin descriptions for `test` and `[`, a keyword description for `[[`, and resolved tools. Stop if UID is zero, if you cannot establish authorization, or if a required tool is missing. `type -a` may also list external binaries. Do not blindly assume `man test` describes your shell builtin. In Bash, `help test` and `help '[['` describe its own behavior. `man 1 test` or `info '(coreutils) test invocation'` describes installed external GNU tools when available. Do not pass `--help`, `--version` or `--` to `test` assuming ordinary option parsing: some are interpreted as nonempty strings rather than options. GNU external `[` has specific help/version behavior, not shared by the Bash builtin.

Start from an authorized Linux home whose physical location you have verified. In this dedicated lab shell, ensure ordinary status exploration can continue after deliberate false conditions; these two options are for this disposable shell only, not changes to your real automation policies:

```bash
set +e
set +u
umask 077
lab=$(mktemp -d -- "$HOME/linux-test.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Only continue if the last line succeeded and its displayed physical path is the newly created private lab directory under the approved home. On failure stop; never continue writing in the previous directory. Keep the `lab` variable and stay in this directory for the remaining guided activities. In a new session create a fresh fixture, rather than reusing this one.

```bash
mkdir -- input output
mkdir -- input/folder
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\ntwo\n' > 'input/with space.txt'
touch -- input/empty.txt
ln -s -- sample.txt input/link.txt
ln -s -- missing.txt input/dangling.txt
ls -la -- input output
```

Check each operation before continuing. The commands create only synthetic files and links within the private directory. `missing.txt` must remain absent. The link targets are relative to `input/`. No links target outside the fixture. Do not recreate the fixture over an existing directory. The file `input/sample.txt` contains three lines with a final newline; `input/with space.txt` contains two lines; `input/empty.txt` has zero bytes. The `output/` directory is initially empty. Do not use real secrets in variables, process arguments or examples. All displayed outputs in this lesson are documented expected or illustrative, not observations of your machine. Your observed values belong in your evidence record.

## 5. Guided activity A — `test` and single brackets

### 5.1 Syntax and implementation

| Form | Meaning |
|---|---|
| `test expression` | Evaluate expression using the `test` command. |
| `[ expression ]` | Equivalent test-style command; `]` must be a separate final argument. |
| `[ -n "$value" ]` | Unary string test: one operator and one operand. |
| `[ "$left" = "$right" ]` | Binary string test: two operands separated by an operator. |
| `[ ! -e "$path" ]` | Negated simple file test. |

The square brackets in the single-bracket form are not generic mathematical grouping punctuation. `[` is a command name; `]` is part of the argument convention. A space or another valid token boundary is required after `[` and before `]`. Operators and operands must be separate arguments. Quote expanded ordinary string and path operands to preserve empty values, spaces and wildcard characters as single arguments. Use `[ ... ]` or `test` with simple expressions for portable shell scripts.

Run these one at a time from the lab root:

```bash
test 3 -lt 4; printf 'test=%s\n' "$?"
[ 3 -lt 4 ]; printf 'bracket=%s\n' "$?"
[ 3 -gt 4 ]; printf 'false=%s\n' "$?"
test; printf 'no-expression=%s\n' "$?"
[ ]; printf 'empty-expression=%s\n' "$?"
```

Expected output:

```text
test=0
bracket=0
false=1
no-expression=1
empty-expression=1
```

Both commands produce status without ordinary stdout. The `printf` commands are the only source of the displayed labels. Notice that `test` with no expression is false; it is not a successful no-op.

### 5.2 Common argument-count rules

The test evaluator must infer what you meant from its arguments. For example, with one expression argument the condition is true if that string is nonempty. With two, common unary operators such as `-n` and `-f` are recognized; with three, ordinary binary comparisons such as `=` and `-lt` are recognized. There are additional argument-count and precedence rules, especially involving `!`, parentheses and older compound operators. You do not need to memorize the entire grammar; keep tests simple, quote operands and combine separate commands.

```bash
[ false ]; printf 'nonempty-word=%s\n' "$?"
[ 0 ]; printf 'nonempty-zero=%s\n' "$?"
[ ' ' ]; printf 'one-space=%s\n' "$?"
[ '' ]; printf 'empty-string=%s\n' "$?"
```

Expected: `0`, `0`, `0`, `1` respectively. The string `false` is nonempty, the text `0` is nonempty and a space is one character. None of these is an arithmetic or Boolean literal comparison. Compare `[ 0 ]` with `[ 0 -eq 1 ]`; the second is a numeric proposition and is false.

## 6. String tests and safe quoting

### 6.1 Operators

| Operator / form | True when |
|---|---|
| `[ -z "$s" ]` | The string length is zero. |
| `[ -n "$s" ]` | The string length is nonzero. |
| `[ "$a" = "$b" ]` | Strings are equal, literally. |
| `[ "$a" != "$b" ]` | Strings are different. |
| `[[ $a == "$b" ]]` | Literal equality in Bash with quoted right operand (normal case-sensitive matching). |
| `[[ $a == prefix* ]]` | The string matches a Bash pattern beginning with `prefix`. |

Use `=` for portable single-bracket string comparison. Bash also accepts `==` in its single-bracket builtin, but portable scripts should not depend on that spelling. In Bash `[[ ... ]]`, case matching can be altered by the `nocasematch` shell option; these examples assume its default off. Shell patterns are distinct from regex and from file listings.

### 6.2 Guided activity B — Empty, absent and whitespace values

```bash
name=''
[ -z "$name" ]; printf 'empty=%s\n' "$?"
[ -n "$name" ]; printf 'nonempty=%s\n' "$?"
name='small dataset'
[ "$name" = 'small dataset' ]; printf 'equal=%s\n' "$?"
[ "$name" != 'large dataset' ]; printf 'different=%s\n' "$?"
unset lab_name
[ -z "${lab_name-}" ]; printf 'absent-or-empty=%s\n' "$?"
```

Expected statuses: `0, 1, 0, 0, 0`. The final test deliberately treats absent and empty as the same. Lesson 31 taught that this is not always the correct interface contract. To tell them apart, inspect `${variable+x}` (expands to `x` when set, even if empty). Bash also has `[[ -v variable ]]` for variable existence, with version and parameter-type caveats. For simple named variables in Bash 5.x:

```bash
unset lab_name
[[ -v lab_name ]]; printf 'unset=%s\n' "$?"
lab_name=''
[[ -v lab_name ]]; printf 'set-empty=%s\n' "$?"
[[ -z $lab_name ]]; printf 'zero-length=%s\n' "$?"
```

Expected: `1, 0, 0`. `-v` answers whether it has been set, not whether it has usable content. With `set -u` later in your curriculum, use guarded defaults where absence is allowed. `[[ ... ]]` does not universally disable unset-variable errors. A whitespace-only input can still pass `-n`; meaningful validation may require an allowlist, length limit or domain-specific format.

### 6.3 Why quoting is essential in ordinary tests

Run the following deliberately incorrect expression only on the fixed empty string in this private shell. It does not modify files.

```bash
value=''
[ -n $value ]; printf 'unquoted-empty=%s\n' "$?"
[ -n "$value" ]; printf 'quoted-empty=%s\n' "$?"
value='small dataset'
[ "$value" = 'small dataset' ]; printf 'quoted-space=%s\n' "$?"
```

Expected: `0, 1, 0`. The unquoted empty expansion disappears. The actual expression becomes `[ -n ]`, a one-argument test of the nonempty string `-n`, and succeeds for the wrong reason. When quoted, the empty string survives as an operand; `-n` can perform its intended test. An unquoted expansion containing spaces can instead yield extra operands, and one containing wildcard characters may expand to filenames. The test is not protecting you from the shell's earlier expansion.

A comparison involving data should have fixed operators, quoted operands and an explicit expected shape. Do not build an expression as a string and pass it to `eval`. Do not put user input in a `printf` format or in shell program text. Quote the data and validate its meaning separately.

## 7. Integer comparisons: values, not text

### 7.1 Numeric operators

| Operator | Mathematical meaning | Example | Expected status |
|---|---|---|---:|
| `-eq` | Equal | `[ 7 -eq 7 ]` | 0 |
| `-ne` | Not equal | `[ 7 -ne 9 ]` | 0 |
| `-lt` | Less than | `[ 7 -lt 9 ]` | 0 |
| `-le` | Less than or equal | `[ 7 -le 7 ]` | 0 |
| `-gt` | Greater than | `[ 7 -gt 9 ]` | 1 |
| `-ge` | Greater than or equal | `[ 9 -ge 9 ]` | 0 |

These compare integers, not floating-point numbers. In ordinary Bash `test` / `[ ... ]`, operands must be valid integer representations within the implementation's supported range. Use the numeric operators, not string equality or redirection characters. Strings `007` and `7` are not textually identical but can represent the same integer. Integer syntax and overflow behavior are not a substitute for application-level bounds.

### 7.2 Guided activity C — Compare text and numbers

```bash
[ '007' = '7' ]; printf 'text-equality=%s\n' "$?"
[ '007' -eq '7' ]; printf 'integer-equality=%s\n' "$?"
[ -2 -lt 0 ]; printf 'negative=%s\n' "$?"
[ 10 -ge 10 ]; printf 'boundary=%s\n' "$?"
[ 11 -le 10 ]; printf 'outside=%s\n' "$?"
[ 'two' -eq 2 ]; printf 'invalid-integer=%s\n' "$?"
```

Expected statuses: `1, 0, 0, 0, 1, 2` with the Bash builtin; the last prints a diagnostic to stderr. Exact wording can vary. The sixth condition is an error, not a valid numeric comparison that happens to be false. An empty operand or decimal fraction is not a suitable integer operand. Do not repair that error by suppressing diagnostics or guessing a default. Validate the representation before using it.

### 7.3 Worked example: bounded batch size

Suppose a local preview tool allows a line count between 1 and 5 inclusive. This is a teaching limit, not a system-wide resource policy.

For count 5, the lower bound `5 >= 1` holds and upper bound `5 <= 5` holds; both must hold, therefore the condition is true (status 0). For count 6, lower bound holds but upper bound fails; the combined condition is false (status 1). For `six`, neither comparison should be attempted until input is rejected as malformed. For empty input, decide whether it is required; in this contract it is invalid.

Validation order matters: (1) confirm argument count, (2) confirm representation and a short maximum length, (3) apply numeric range, (4) perform the authorized operation. Do not compare arbitrary strings as arithmetic expressions.

## 8. Bash double brackets: `[[ ... ]]`

### 8.1 How it differs from single brackets

`[[ ... ]]` is a Bash compound conditional command. Bash parses operators as part of its grammar, rather than passing an ordinary list of words to a `[` utility. Operands do not undergo ordinary word splitting or pathname expansion inside the construct. Parameter expansion and other applicable expansions still occur. For literal equality, quote the right-hand value if it is data; otherwise `==` interprets the right side as a shell pattern. Quoting conditional operators themselves is not a way to create grammar dynamically.

| Feature | `test` / `[ ... ]` | Bash `[[ ... ]]` |
|---|---|---|
| Evaluator | Ordinary command (often builtin) | Bash language construct |
| Expanded operands | Subject to ordinary splitting/globbing unless quoted | No ordinary splitting/globbing inside the construct |
| Equality | Literal `=` | Pattern `==` / `=`; quote RHS for literal match |
| Numeric operands | Integer strings | Arithmetic expressions for `-eq`, `-lt`, etc. |
| Combine tests | Separate commands with `&&` / `\|\|` | `&&`, `\|\|`, `!`, grouping inside construct |
| Regex match | Not supported by the portable test utility | `=~` uses extended regular expressions |
| Portability | Simple expressions in POSIX-style sh | Bash feature; do not assume deployed `/bin/sh` supports it |

### 8.2 Guided activity D — Literal text versus pattern

```bash
shopt -u nocasematch
text='alpha'
pattern='a*'
[ "$text" = "$pattern" ]; printf 'literal-single=%s\n' "$?"
[[ $text == $pattern ]]; printf 'pattern-double=%s\n' "$?"
[[ $text == "$pattern" ]]; printf 'literal-double=%s\n' "$?"
[[ 'alpha.txt' == *.txt ]]; printf 'suffix-match=%s\n' "$?"
[[ 'alpha.txt' == '*.txt' ]]; printf 'literal-suffix=%s\n' "$?"
[[ 'small dataset' == 'small dataset' ]]; printf 'space=%s\n' "$?"
```

Expected statuses: `1, 0, 1, 0, 1, 0`. In a pattern, `*` matches a sequence of characters; a quoted asterisk is a literal character. The pattern `*.txt` matches a string ending with `.txt` regardless of whether a file with that name exists. It is not a filesystem search and does not validate a file type. It can match a string containing a slash as well. The `shopt` command only changes the disposable shell's matching setting.

For lexical ordering, Bash supports `[[ $left < $right ]]` and `[[ $left > $right ]]`, using locale-sensitive ordering. In ordinary unquoted shell command text, `<` and `>` are redirection operators; do not try `[ 2 > 10 ]` because the shell can open or truncate a file named `10`. Use `-gt` for numbers and `=` for ordinary portable equality. Study this potentially state-changing mistake on paper only. For controlled ASCII lexical ordering, isolate locale in a subshell:

```bash
( export LC_ALL=C; [[ '10' < '2' ]]; printf 'lexical=%s\n' "$?" )
[ 10 -lt 2 ]; printf 'numeric=%s\n' "$?"
```

Expected: `0`, then `1`. Lexicographic order compares characters; first character `1` precedes `2`. Numeric order compares values; ten is greater than two. This distinction matters when sorting version-like labels or validating quantities. Version ordering and data-specific parsing are separate topics.

### 8.3 Introductory regex for bounded input validation

In Bash, `[[ string =~ regex ]]` evaluates a POSIX extended regular expression. Status 0 means a match, 1 means no match, and 2 means an invalid regex. A match can be a substring unless the pattern is anchored. `^` and `$` anchor the start and end; `[0123456789]` represents one ASCII digit in the following C-locale examples, and `{1,3}` repeats it one to three times. This is only the small regex fragment necessary to validate a number; full regex learning belongs to module 03.

```bash
(
  export LC_ALL=C
  digits='^[0123456789]{1,3}$'
  [[ '08' =~ $digits ]]; printf 'valid-digits=%s\n' "$?"
  [[ '2x' =~ $digits ]]; printf 'invalid-digits=%s\n' "$?"
  [[ '1234' =~ $digits ]]; printf 'too-long=%s\n' "$?"
  [[ '12' =~ "$digits" ]]; printf 'quoted-regex=%s\n' "$?"
  bad_pattern='['
  [[ '12' =~ $bad_pattern ]]; printf 'invalid-regex=%s\n' "$?"
)
```

Expected statuses: `0, 1, 1, 1, 2`. Here the regex is authored and fixed, not supplied by a caller. Quoting the entire RHS turns its pattern characters into literal characters in modern Bash's normal compatibility mode. To preserve regex meaning, keep the regex in a trusted variable and expand it unquoted within `[[ ... =~ ... ]]`. This is different from expanding unquoted values in ordinary commands. Do not expose an arbitrary regex to evaluate merely because the syntax supports one. Do not make a numeric regex optional when input is required.

## 9. Arithmetic tests: `(( ... ))`

Bash also evaluates arithmetic expressions as commands. `(( expression ))` returns status zero when the evaluated numeric value is nonzero, and status one for a value of zero (evaluation errors may also produce a nonzero status). This is distinct from arithmetic expansion `$(( expression ))`, which substitutes the calculated numeric value into an argument. Inside an arithmetic comparison `>` is numeric comparison syntax, not shell redirection.

```bash
n=3
(( n > 1 )); printf 'comparison=%s\n' "$?"
(( 0 )); printf 'zero-value=%s\n' "$?"
(( 5 )); printf 'nonzero-value=%s\n' "$?"
printf 'calculated=%s\n' "$((3 + 4))"
```

Expected: `comparison=0`, `zero-value=1`, `nonzero-value=0`, `calculated=7`. The numeric result 0 of arithmetic is false even though a command status 0 is success. The two layers are not the same. Arithmetic operators can change variable state; assignment or increment inside an expression is not a pure test. Use comparisons for conditions and keep state changes explicit in separate statements.

Bash arithmetic supports variable lookup, recursive interpretation of arithmetic variable values and base prefixes; a leading zero in arithmetic constants can indicate octal. Numeric `[[ ... -eq ... ]]` also uses arithmetic evaluation, unlike ordinary `[ ... -eq ... ]`. For controlled values, these are useful:

```bash
[[ 1+2 -eq 3 ]]; printf 'arithmetic-expression=%s\n' "$?"
[ 1+2 -eq 3 ]; printf 'integer-required=%s\n' "$?"
[ 08 -eq 8 ]; printf 'decimal-test=%s\n' "$?"
```

Expected: `0, 2, 0` in Bash 5.x, with a diagnostic from the ordinary test on `1+2`. Do not pass untrusted text directly into `(( ... ))`, `$(( ... ))` or numeric operators inside `[[ ... ]]`; quoting does not make an arithmetic expression a safe integer. In more complicated cases arithmetic evaluation can interpret subexpressions and cause side effects. Validate a strict bounded digit representation and use ordinary integer comparisons as in the integrated activity. For trusted decimal arithmetic with leading zeroes Bash provides `10#` notation, but this is not a validation mechanism. Floating point, large-number arithmetic and advanced arithmetic injection defenses are outside this lesson.

## 10. File and directory tests

### 10.1 Select the right predicate

File predicates ask questions about current filesystem state, generally following symlinks unless specifically checking the link itself. They do not inspect the entire file or prove a user is authorized to use it. Use the correct check for your intended operation and keep that operation in the admitted fixture.

| Predicate | True when (typical Linux/Bash behavior) | Important limitation |
|---|---|---|
| `-e path` | Path resolves to an existing object | A dangling symlink normally fails. |
| `-f path` | Path resolves to a regular file | May be a symlink to one; not proof of format. |
| `-d path` | Path resolves to a directory | Does not prove search/write access. |
| `-s path` | Object exists and reported size is greater than zero | Not a content-quality test; combine with `-f` for a regular file. |
| `-r path` | Read access is indicated for the current execution context | Actual open/read may still fail. |
| `-w path` | Write access is indicated | Not a guarantee that creation, overwrite or later write will succeed. |
| `-x path` | Execute access (search access for directories) is indicated | Does not prove a file has a valid interpreter or runnable format. |
| `-L path` / `-h path` | Final path component is a symbolic link | Can be true for a dangling link; parent links are not detected by this test. |
| `-t fd` | Open descriptor refers to a terminal | Not proof of a usable interactive program or controlling terminal. |
| `-p path`, `-S path` | FIFO, socket respectively | Do not open them as ordinary data files. |
| `a -nt b`, `a -ot b` | In Bash/GNU, newer/older modification time, with special missing-file rules | Not chronological workflow correctness or content equivalence. |
| `a -ef b` | In Bash/GNU, same device and inode | Hard links can be the same object; not a byte comparison of separate copies. |

Permissions depend on effective credentials, OS and filesystem behavior, access controls, mount policies and directory traversal. Do not run as root to make a predicate succeed. The full permissions, ownership and special-file administration curriculum follows in module 02. No new special files or administrative changes are required here. For `-nt` and `-ot`, consult the local manual for missing-path behavior; do not infer ordering when a file is absent. For example, Bash `a -nt b` can be true if `a` exists and `b` does not. Test existence first when both are required.

### 10.2 Guided activity E — Build a filesystem truth table

```bash
[ -f input/sample.txt ]; printf 'file=%s\n' "$?"
[ -d input/sample.txt ]; printf 'dir=%s\n' "$?"
[[ 'alpha' == a* ]]; printf 'pattern=%s\n' "$?"
[ 3 -lt 4 ]; printf 'number=%s\n' "$?"
[ -e input/missing.txt ]; printf 'missing=%s\n' "$?"
[ -d input/folder ]; printf 'folder=%s\n' "$?"
[ -s input/empty.txt ]; printf 'empty-size=%s\n' "$?"
[ -r 'input/with space.txt' ]; printf 'readable=%s\n' "$?"
[ -f input/link.txt ]; printf 'link-target-file=%s\n' "$?"
[ -L input/link.txt ]; printf 'link-itself=%s\n' "$?"
[ -e input/dangling.txt ]; printf 'dangling-exists=%s\n' "$?"
[ -L input/dangling.txt ]; printf 'dangling-link=%s\n' "$?"
```

Expected status sequence in the admitted fixture: `0, 1, 0, 0, 1, 0, 1, 0, 0, 0, 1, 0`. The first four are the roadmap's core example. Compare expected and actual for every line. If readability is not as expected, stop and diagnose the authorized environment; do not alter permissions indiscriminately.

| Fixture | `-e` | `-f` | `-d` | `-L` | `-s` |
|---|---|---|---|---|---|
| `sample.txt` | true | true | false | false | true |
| `empty.txt` | true | true | false | false | false |
| `folder` | true | false | true | false | filesystem-dependent |
| `missing.txt` | false | false | false | false | false |
| `link.txt` | true | true | false | true | true |
| `dangling.txt` | false | false | false | true | false |

These are expected states, not actual observations. Directory sizes need not be zero even when empty. A false `-e` does not necessarily prove the path is absent: path lookup may fail for other reasons, including inability to traverse a parent directory. A true `-f` is not permission to read arbitrary data. Test the expected type, scope and permissions separately.

### 10.3 Access checks, links and time-of-check/time-of-use

Consider a program that checks `-f` and then reads a file. A different process could replace the path between those two operations. This is a time-of-check/time-of-use (TOCTOU) risk. A final-component `-L` check cannot prevent a parent directory from being a symlink or a concurrent replacement. Canonical-path resolution is useful for inspection, but it is not an atomic authorization guarantee either. The check is a preflight, not a security boundary. The lesson uses a new, private, single-user fixture with no concurrent writers and a fixed allowlist of names. Do not deploy the example as a privileged validator or use it to process files in an adversarial directory. Robust filesystem access for such environments needs stronger OS-level mechanisms, ownership/isolation design and operation-specific handling, outside this lesson.

In an engineering script, use the check to provide a useful early diagnostic, then check the actual operation's status and verify output. A file may disappear, be unreadable or be incomplete even after a preflight pass. Never use a path test as a justification to access an unauthorized resource or overwrite a valuable file.

## 11. Logical conditions, negation and short circuit

### 11.1 AND, OR and NOT

For two valid propositions A and B, AND is true only if both hold, OR is true if at least one holds, and NOT reverses one truth value.

| A | B | A AND B | A OR B |
|---|---|---|---|
| true | true | true (0) | true (0) |
| true | false | false (1) | true (0) |
| false | true | false (1) | true (0) |
| false | false | false (1) | false (1) |

Use separate ordinary tests combined by shell `&&` / `||`, or combine conditions inside `[[ ... ]]`. Both approaches can short-circuit: AND skips the next operand if the first fails; OR skips the next operand if the first succeeds. `!` before a command/pipeline negates its success/failure; within `[[ ... ]]` it negates the expression. Be careful: negation of a nonzero error can look like success; these truth tables assume valid Boolean tests, not malformed operands or unexpected execution errors.

### 11.2 Guided activity F — Evaluate a compound predicate

```bash
count=3
[ "$count" -ge 1 ] && [ "$count" -le 5 ]
printf 'range=%s\n' "$?"
[ -f input/sample.txt ] && [ -s input/sample.txt ]
printf 'nonempty-regular=%s\n' "$?"
[ -f input/missing.txt ] || [ -d input/folder ]
printf 'either=%s\n' "$?"
[ ! -e input/missing.txt ]; printf 'not-exists=%s\n' "$?"
[[ -f input/sample.txt && ! -L input/sample.txt && -r input/sample.txt ]]
printf 'fixture-preflight=%s\n' "$?"
```

Expected: all five statuses are 0. A fixed valid condition may fail normally; test each side independently before composing a longer condition. The last example checks regular-file type, no final symbolic link and readability within the private fixture, not universal security.

To observe evaluation order without filesystem writes:

```bash
false && printf 'AND-right ran\n'
printf 'AND-status=%s\n' "$?"
true || printf 'OR-right ran\n'
printf 'OR-status=%s\n' "$?"
true && printf 'success-right ran\n'
```

Expected: `AND-status=1`, `OR-status=0`, `success-right ran`. The first two right-hand messages are absent. An AND/OR command list returns the status of the last command actually executed; not necessarily the left condition. The control flow uses any nonzero as failure, even error. Save the original status before negating when its precise value matters.

### 11.3 Precedence and grouping

Inside `[[ ... ]]`, parentheses group expressions and `!` has higher precedence than `&&`, which has higher precedence than `||`. Shell `&&` and `||` between commands have equal precedence and are left-associative. This difference can produce surprising results when you translate one syntax into the other.

```bash
[[ 1 -eq 1 || 2 -eq 3 && 4 -eq 5 ]]
printf 'inside-double=%s\n' "$?"
[ 1 -eq 1 ] || [ 2 -eq 3 ] && [ 4 -eq 5 ]
printf 'shell-list=%s\n' "$?"
[[ ( 1 -eq 1 || 2 -eq 3 ) && 4 -eq 5 ]]
printf 'explicit-group=%s\n' "$?"
```

Expected: `0, 1, 1`. Within double brackets, the conjunction of the two false comparisons is grouped before OR, so true OR false is true. The shell list evaluates the OR portion first, then AND with the last false comparison. Parentheses inside double brackets explicitly produce the grouped result. In portable shell use explicit nested conditions or a grouped command list where needed, rather than relying on a difficult precedence puzzle. Avoid combining complex expressions with `test`'s legacy binary `-a` and `-o`: argument-count ambiguities make them harder to reason about and less portable. Bash has other unary tests with the same spellings; the warning is about binary logical operators. Lesson 33 will teach clear branching structures.

## 12. Guided activity G — Assemble a safe read-only preview validator

### 12.1 Define the contract first

This small example reads only synthetic files in `input/` and prints the requested first few lines. It is a local learning tool, not a general-purpose file browser or a secure multi-tenant service. Launch it from the current lesson's admitted root. Do not source it. Its working directory must be trusted and contain the original fixtures, with no concurrent writer or symbolic-link parent directories. No absolute paths, traversal, arbitrary filename expansion or writes are permitted by the script. All accepted names are deliberately fixed; some correspond to negative test fixtures so that you can verify the filesystem guard.

| Input / result | Contract |
|---|---|
| Arguments | Exactly two: fixture basename and line count. |
| Basename | One of `sample.txt`, `with space.txt`, `empty.txt`, `missing.txt`, `link.txt`, `dangling.txt`, `folder`. |
| Count | One to three ASCII digits, decimal value 1–5 inclusive; leading zeros accepted. |
| File | Regular, readable, nonempty, not a final-component symlink. |
| Success | Preview lines on stdout; status 0. If requested count exceeds file length, `head` prints available lines. |
| Invalid arguments | Usage/validation diagnostic on stderr, no normal output, status 2. |
| Fixture unavailable or rejected | Diagnostic on stderr, no normal output, status 1. |
| Read failure after checks | Diagnostic and actual nonzero reader status propagated; partial stdout may already exist. |

The success contract includes actual output, not simply passing preflight. Exit conventions are proposed for this script only. A downstream tool consuming it must not treat nonzero as a completed successful preview even if some stdout was produced.

### 12.2 Implementation

Read the complete script before creating it. Use only the fresh `output/preview.sh` path; do not overwrite an existing file. The quoted here-document delimiter preserves the script text for later execution. `if` uses the test status; a small guard of the form `if CONDITION; then ...; fi` executes its body when the condition succeeds. `exit` ends this executed child script, not the lab shell. The next lesson teaches multi-branch design.

```bash
cat > output/preview.sh <<'SCRIPT'
#!/usr/bin/env bash
# Contract: run only from the admitted, private lesson lab root.
export LC_ALL=C
shopt -u nocasematch
if [ "$#" -ne 2 ]; then
    printf 'usage: preview.sh FIXTURE COUNT\n' >&2
    exit 2
fi
name=$1
count=$2
if [[ $name != 'sample.txt' && $name != 'with space.txt' &&
      $name != 'empty.txt' && $name != 'missing.txt' &&
      $name != 'link.txt' && $name != 'dangling.txt' &&
      $name != 'folder' ]]; then
    printf 'invalid fixture name\n' >&2
    exit 2
fi
# The pattern is fixed program data, not a caller-supplied expression.
if ! [[ $count =~ ^[0123456789]{1,3}$ ]]; then
    printf 'count must contain 1 to 3 ASCII digits\n' >&2
    exit 2
fi
if [ "$count" -lt 1 ] || [ "$count" -gt 5 ]; then
    printf 'count must be between 1 and 5\n' >&2
    exit 2
fi
path="input/$name"
if [[ -L input || ! -d input || -L $path || ! -f $path ||
      ! -r $path || ! -s $path ]]; then
    printf 'fixture must be a readable nonempty regular file, not a link\n' >&2
    exit 1
fi
# Treat both count and path as individual validated operands.
head -n "$count" -- "$path"
rc=$?
if [ "$rc" -ne 0 ]; then
    printf 'preview read failed (status %s)\n' "$rc" >&2
    exit "$rc"
fi
exit 0
SCRIPT
bash -n output/preview.sh
printf 'syntax-status=%s\n' "$?"
```

Expected syntax status 0. Do not continue if creation or syntax checking fails. `bash -n` only checks parsing; it does not check correctness, permissions or content. The example intentionally uses ordinary numeric tests after digit validation. All arithmetic inputs are tightly bounded before comparison, so leading zeroes are interpreted as decimal by the Bash builtin. The file predicate sequence rejects a symbolic-link `input` directory and final-component link, but is not robust against concurrent path replacement or untrusted ancestors. It is safe only under the lab contract. The script needs no executable-bit change because you explicitly invoke Bash.

### 12.3 Positive and negative tests

Before each invocation predict stdout, stderr and status. Capture status immediately. For convenience the following commands print labels after executing the script; in a real tool the label would not be part of the script's normal output.

```bash
bash output/preview.sh sample.txt 2; printf 'rc=%s\n' "$?"
bash output/preview.sh 'with space.txt' 001; printf 'rc=%s\n' "$?"
bash output/preview.sh sample.txt 5; printf 'rc=%s\n' "$?"
bash output/preview.sh; printf 'rc=%s\n' "$?"
bash output/preview.sh sample.txt ''; printf 'rc=%s\n' "$?"
bash output/preview.sh sample.txt 0; printf 'rc=%s\n' "$?"
bash output/preview.sh sample.txt 6; printf 'rc=%s\n' "$?"
bash output/preview.sh sample.txt 1+2; printf 'rc=%s\n' "$?"
bash output/preview.sh sample.txt 1234; printf 'rc=%s\n' "$?"
bash output/preview.sh '../sample.txt' 2; printf 'rc=%s\n' "$?"
bash output/preview.sh '*' 2; printf 'rc=%s\n' "$?"
bash output/preview.sh link.txt 2; printf 'rc=%s\n' "$?"
bash output/preview.sh dangling.txt 2; printf 'rc=%s\n' "$?"
bash output/preview.sh missing.txt 2; printf 'rc=%s\n' "$?"
bash output/preview.sh empty.txt 2; printf 'rc=%s\n' "$?"
bash output/preview.sh folder 2; printf 'rc=%s\n' "$?"
```

| Case | Expected script stdout | Expected diagnostic category | Expected status |
|---|---|---|---:|
| `sample.txt 2` | alpha, beta (two lines) | None | 0 |
| `with space.txt 001` | one (one line) | None | 0 |
| `sample.txt 5` | alpha, beta, gamma | None | 0 |
| No arguments | Empty | Usage | 2 |
| Empty count | Empty | Format | 2 |
| Count 0 / 6 | Empty | Range | 2 |
| Count `1+2` / `1234` | Empty | Format | 2 |
| `../sample.txt` / literal `*` | Empty | Name | 2 |
| Link / dangling link / missing / empty / folder | Empty | File validation | 1 |

No case changes the original files. Verify byte-level output independently rather than trusting printed labels. The following redirections create only new files in the private `output/` directory. `cmp -s` returns zero for identical contents, one for differing bytes, and a greater error status for trouble. Save the script's status before comparisons.

```bash
printf 'alpha\nbeta\n' > output/expected.txt
bash output/preview.sh sample.txt 2 > output/actual.txt 2> output/diagnostic.txt
rc=$?
printf 'preview=%s\n' "$rc"
cmp -s -- output/expected.txt output/actual.txt
printf 'bytes-equal=%s\n' "$?"
[ ! -s output/diagnostic.txt ]; printf 'no-diagnostic=%s\n' "$?"
printf 'alpha\nbeta\ngamma\n' > output/source-expected.txt
cmp -s -- output/source-expected.txt input/sample.txt
printf 'source-unchanged=%s\n' "$?"
```

Expected: four zero statuses. Check the preview status, bytes, empty diagnostic and preservation separately. `! -s` alone would also be true for an absent file; here the preceding successful redirection created the diagnostic file. In an independent verification, check existence/type as well. If output creation or any comparison failed, stop and investigate; do not declare the script correct. The generated script performs only read operations, while the surrounding test harness writes its named evidence files.

## 13. Troubleshooting and portability

### 13.1 Distinguish different classes of failure

Run these fixed, intentionally invalid commands separately in the private lab. The third is executed in a child Bash so a parse error cannot disrupt your main session. None modifies files.

```bash
[ 4 -eq 5 ]; printf 'valid-false=%s\n' "$?"
[ 4 -eq ]; printf 'malformed=%s\n' "$?"
bash --noprofile --norc -c '[[ 1 -eq ]]'; printf 'child-parse-error=%s\n' "$?"
[ 'word' -gt 2 ]; printf 'operand-error=%s\n' "$?"
```

Expected in ordinary Bash 5.x: `1, 2, 2, 2`, with diagnostics for the three errors. A parser error can prevent all or part of a script from executing; it is not the same as an ordinary comparison returning status 2. The examples assume a clean shell environment without unexpected startup hooks. If a child shell might inherit `BASH_ENV`, check and remove it in a disposable environment as described in lesson 22. Syntax errors should be diagnosed with `bash -n` on reviewed script text; run the smallest failing expression separately and capture actual status. Do not blindly `!` a test or use `|| true` to hide failure.

| Symptom | Likely cause | Correct investigation |
|---|---|---|
| `[: missing ]` | Closing token absent or joined to operand | Inspect exact arguments and whitespace. |
| Command not found for `[...` | `[` joined to other text | Separate command and operand words. |
| Too many arguments | Unquoted values split or globbed | Inspect expanded operands safely; quote data. |
| Integer expression expected | Noninteger, empty or unsupported magnitude | Validate representation and bounded range first. |
| `[[` unexpected or not found | Wrong shell / non-Bash interpreter | Inspect invocation and shebang; use supported syntax. |
| `[[ $value == $pattern ]]` matches unexpectedly | RHS pattern or case-matching setting | Quote RHS for literal value; check `nocasematch`. |
| `-f` succeeds for a link | Most file tests dereference symlinks | Inspect `-L`, `readlink`, scope and parent paths. |
| `-e` false for dangling link | Target not resolved | Check `-L`; do not automatically replace the path. |
| `-n` accepts spaces | Nonzero length is not valid domain value | Apply explicit allowlist/format. |
| Captured status always zero | Another command replaced `$?` | Save immediately; verify result bytes separately. |
| Status zero but operation fails | Check and use are separate; other failure | Check actual operation, preserve diagnostic and stop safely. |

Do not test risky syntax that contains unintended redirections. Use local documentation and a paper trace of tokens instead. For unexpected filesystem state, re-check `pwd -P`, `stat`, `readlink` and authorization without changing permissions or deleting files. For unexpected numeric results, print the fixed synthetic value with a fixed format and inspect whether you used string equality, integer comparison or arithmetic-expression evaluation. Avoid debugging real credential-bearing arguments or full environments.

### 13.2 Compatibility and engineering trade-offs

- POSIX-style `sh`: use simple `test`/`[ ... ]`, `=`, numeric `-eq` family and shell-level `&&`/`||`. Not every extension implemented by Bash or GNU `test` is portable. Consult the target implementation and standard. Do not assume `[[ ... ]]`, `(( ... ))`, `=~` or `-v` works in `/bin/sh`.
- Bash: choose `[[ ... ]]` for patterns, internal logic and safer ordinary operand expansion, with explicit quoting of literal RHS data and validated arithmetic inputs. Choose `[ ... ]` for simple integer-string comparisons and portable expressions. Bash options, versions and locales can change matching behavior.
- GNU external utilities versus builtins: `type -a test '['` identifies candidates. `/usr/bin/test` is a typical GNU/Linux external path but verify it locally. Builtins avoid a process launch in ordinary use; external tools are useful when intentionally testing that implementation. Do not depend on a hardcoded executable path on every platform.
- Native Linux and Ubuntu VMs typically provide familiar Bash/GNU behavior; WSL Linux-home paths are preferable to host-mounted filesystem paths. Containers may lack some tools or a TTY but the noninteractive tests can still work. Mount and credential semantics affect access checks. Do not assume results from one platform certify another.
- A compact test is not necessarily more maintainable. Prefer readable independent predicates with precise error messages. Most preflight checks are inexpensive, but repeated checks on large directory trees can add filesystem overhead and still cannot guarantee atomicity. Large-scale validation and data-format parsing belong to later modules. No load testing is needed.

Optional local portable subset check (only if `sh` is available and trusted):

```bash
sh -c '[ "$1" = "small dataset" ] && [ "$2" -ge 1 ]' sh 'small dataset' 2
printf 'sh-subset=%s\n' "$?"
```

Expected status 0. This demonstrates a simple compatible expression; it is not a proof that every deployed POSIX shell supports all lesson examples. The Bash-specific preview script should be executed with Bash, not rewritten or run under `sh` accidentally. If no suitable runtime is available, work through the truth tables and command traces on paper, record the activity as documented only and leave live mastery pending.

## 14. Real-world engineering applications

| Area | Representative use | What a conditional test does not establish |
|---|---|---|
| Software/backend engineering | Reject missing configuration and malformed CLI arguments | Complete application validity, authorization or service health. |
| Data engineering | Check a staging input is a regular nonempty file | Schema, integrity, completeness, freshness or data quality. |
| DevOps/SRE/platform | Validate release parameters and expected local artifacts before an operation | A successful deployment, race-free filesystem access or availability. |
| ML/MLOps | Validate synthetic experiment labels and bounded integer limits before a job | Correct training data, GPU capacity or model quality. |
| GenAI/AI infrastructure | Gate an authorized local benchmark on a valid request count or fixture | Real API permissions, cost budget enforcement or model evaluation correctness. |
| Distributed systems/cloud | Local configuration preflight prior to invoking a reviewed client | Distributed consistency, network reachability or service-side authorization. |

The reusable engineering principle is to separate contract validation, operation execution, result verification and failure reporting. Keep conditions specific, avoid deriving executable code from caller data, and preserve error meaning. A local test can make failure early and understandable; it is not an enterprise-grade admission controller. Do not add paid workloads or production access to practice this lesson.

## 15. Independent practice — attempt before requesting solutions

Use the same admitted lab environment but a fresh fixture for independent writes, with distinct authorized synthetic names. Do not modify the guided script or overwrite evidence. First write a prediction and a contract; then implement and compare against expected outcomes. Full solutions are deliberately withheld.

1. **String reasoning (beginner):** predict and verify tests for empty, whitespace-only, literal `*`, `0` and two-word strings. Include an explicit equality check and a nonempty check. Explain why each result occurs rather than just recording the status.
2. **File truth table (beginner):** make your own predictions for a regular file, directory, missing name, dangling symbolic link and empty regular file. Verify at least four predicates per object. Preserve all fixture objects until evidence is complete.
3. **Range validation (intermediate):** design a read-only script accepting exactly one argument: a decimal integer in 1–20, with at most two digits. Decide whether leading zeros are accepted. Test no args, extra args, empty, whitespace, negative, fraction, expression, 1, 20 and 21. Invalid usage must have nonzero status and no normal output. Do not evaluate unvalidated arithmetic.
4. **Literal versus pattern (intermediate):** design two conditions for a synthetic label, one literal equality and one suffix match. Test literal wildcard data, unexpected case, whitespace and an arbitrary filename that does not exist. Explain why pattern match is not filesystem existence.
5. **Guarded fixture preview (advanced within scope):** independently design a different two-argument validator for an allowlisted synthetic file and a small numeric line count. Refuse missing, directory, link and invalid-count inputs. Define expected stdout, stderr, status and unchanged-input evidence. Use only newly created known fixture files; do not implement arbitrary path access. Check the actual reader status. Describe the concurrency limitation in your documentation.
6. **Error diagnosis (advanced within scope):** for safe, fixed expressions, demonstrate one valid false result, one invalid integer evaluation and one malformed child-shell expression. Record their different statuses and explain why negating all nonzero values would discard useful error information. Do not run a malformed redirection example.

Assessment expectations: correct predictions with evidence; appropriate quoting; numeric format and bounds validated before comparison; no unsafe reads/writes; clear explanation of false versus error; actual file/byte verification after checks. If you use a hint, mark the task guided and repeat with different values independently.

## 16. Knowledge checks and guided reasoning

Try answering the following before consulting your own notes or requesting feedback.

1. Why does `[ false ]` succeed even though `false` is also a command name?
2. What happens to the operand in `[ -n $value ]` when `value` is empty? Why is that not a reliable test?
3. Is `[ '010' = '10' ]` the same question as `[ '010' -eq '10' ]`?
4. What is the difference between `[[ $name == $expected ]]` and `[[ $name == "$expected" ]]` when the expected value contains `*`?
5. Why can `[[ ... -eq ... ]]` evaluate an expression instead of rejecting it as noninteger text?
6. How does `(( 0 ))` return false even though status zero represents success elsewhere?
7. A link points to an existing regular file. Can both `-L` and `-f` be true? What about a dangling link?
8. Why does `-s` alone not establish a valid dataset?
9. What is short-circuit evaluation, and why does it matter before attempting a potentially failing operation?
10. Why can `!` hide an evaluation error? How would you preserve the exact status?
11. How can the same written-looking AND/OR expression behave differently within `[[ ... ]]` and between ordinary commands?
12. Why is it dangerous to use unquoted `<` or `>` in an ordinary test command?
13. Why does a successful `-r` test not guarantee that a subsequent read will succeed?
14. What must be checked before allowing any filesystem input to be used? Why is a final symlink check not enough on its own?
15. When should you select portable `[ ... ]` and when should you intentionally require Bash?

Self-explanation is required: trace the tokens, identify the evaluator, state the intended proposition, give the expected status and explain the safety boundary. Use lesson 33 only after you can explain this lesson's conditions independently.

## 17. Evidence, cleanup and mastery gate

### 17.1 Evidence record

Record expected behavior separately from actual observed behavior. Do not publish real usernames, absolute home paths, complete environments, tokens, real data or unrelated terminal history.

| Field | Record |
|---|---|
| Environment | Native Linux / VM / WSL Linux home / container; non-root admission. |
| Tool identity | Bash and utility versions; builtin versus external resolution. |
| Expression / invocation | Exact reviewed synthetic command and input. |
| Prediction | Intended proposition, expected stdout/stderr and expected status. |
| Actual | Immediate status, sanitized diagnostic, observed result bytes/state. |
| Analysis | Why true, false or error; differences from prediction. |
| Safety | Authorized private scope, no concurrent writer, no unexpected mutation. |
| Independence | Guided, independently completed, documentation-only or pending. |
| Cleanup | Known artifacts removed or disposable environment reverted; outstanding issues. |

Collect the four roadmap-example statuses, the file truth table, numeric and pattern results, short-circuit trace, and the preview contract matrix. For independent activities retain the script, its test plan and observed outputs/statuses, with synthetic data only. A recorded command result from the authoring environment is not evidence of your execution. A syntax check and a successful example are necessary observations but not complete functional verification.

### 17.2 Cleanup and rollback

When finished, review your evidence and preserve sanitized notes through an authorized location if required. Do not remove any personal data or unknown artifacts. These commands apply only to the exact guided fixture created in section 4, after all activities through section 12.3. If you did not create every named output, omit only absent known paths after inspection; do not substitute a wildcard. Keep independent fixtures separate. First check the physical location and list the exact contents:

```bash
printf 'expected-lab=%s\n' "$lab"
pwd -P
ls -la -- input output
```

Only if the displayed physical location matches the original private lab directory, the contents are exactly the known owned fixtures, and no other process uses them, approve deletion of those synthetic files. Stop if a link or directory differs from the original intended state. `rm` removes directory entries, not a guaranteed recoverable trash copy. The explicitly named link operands remove the links themselves, not their targets. Do not use recursive deletion, force flags or patterns. The commands below remove only the recorded synthetic files; run one line at a time, verify success, and stop at any unexpected error.

```bash
rm -- input/link.txt input/dangling.txt
rm -- input/sample.txt 'input/with space.txt' input/empty.txt
rm -- output/preview.sh output/expected.txt output/actual.txt output/diagnostic.txt output/source-expected.txt
rmdir -- input/folder
rmdir -- input output
cd -- "$HOME" && rmdir -- "$lab"
```

The last command removes only the now-empty original private directory after a successful directory change. Never escalate a failed `rmdir` to recursive deletion. If unexpected files remain, inspect and retain them until their ownership and purpose are clear, or revert your disposable guest using the approved recovery procedure. If a test failed, retain its sanitized evidence before cleanup. Close the dedicated shell when done, leaving your usual shell settings unchanged.

### 17.3 Proposed lesson-level mastery checklist

- [ ] Explain exit-status truth and error distinctions without memorizing printed outputs.
- [ ] Use `test` and `[ ... ]` with correctly separated, quoted operands.
- [ ] Use Bash `[[ ... ]]` deliberately and explain pattern versus literal equality.
- [ ] Select string, integer and file predicates correctly; validate numeric format and bounds first.
- [ ] Explain arithmetic-expression interpretation and avoid evaluating untrusted data.
- [ ] Predict logical combinations, grouping and short-circuit behavior.
- [ ] Reproduce the file truth table and explain symbolic-link behavior and access-check limitations.
- [ ] Independently implement and test a small validation contract, including invalid input and a failed precondition.
- [ ] Capture status and verify actual stdout/stderr, file state and unchanged inputs.
- [ ] Apply least privilege and cleanup correctly; distinguish documented from demonstrated skills.

All applicable gates must be demonstrated without unsafe behavior. An unavailable lab or missing evidence means pending, not passed. If you confuse string and numeric comparisons, repeat sections 6–9; if you cannot explain a file test, repeat section 10 and lessons 08–12; if you lose precise status, revisit lesson 19. Repeat the independent task on a different synthetic fixture before marking mastery. This checklist is a proposed lesson-level aid, not a new numerical stage assessment threshold.

## 18. Curriculum handoff

Continue to [33 — Bash `if`, `elif`, `else` and `case`](33-bash-if-elif-else-and-case.md) only after your prerequisite checks. That lesson uses conditions to select whole command sequences. [34 — Loops](34-bash-for-while-until-and-loop-control.md) uses status for repetition and termination. [38 — Error handling](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) will cover context-dependent shell options and partial failures; [41 — Secure scripting](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md) deepens input safety, and [42 — Portability](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md) formalizes implementation choices.

Reuse the verified predicates and argument-validation reasoning in [Lab 06](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) and later in [Project 01 — workspace bootstrap](../Projects/01-reproducible-engineering-workspace-bootstrap.md), [Project 02 — dataset organizer](../Projects/02-interactive-dataset-file-organizer-with-safe-bash.md) and [Project 03 — job runner](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md). These links identify planned curriculum destinations, not completed artifacts. Advanced permission administration, data validation, remote workflows, performance analysis and enterprise orchestration remain assigned to subsequent modules. Your goal here is to make accurate, safe conditional decisions and verify what the script actually does.
