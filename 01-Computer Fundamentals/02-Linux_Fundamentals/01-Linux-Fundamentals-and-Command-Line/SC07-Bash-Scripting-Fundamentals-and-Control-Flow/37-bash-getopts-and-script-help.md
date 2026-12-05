# Bash `getopts` and script help

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/`  
**Original lesson:** 37 · **Scheduled position:** 38/62  
**Suggested study time:** 90–130 minutes, plus independent practice.

## 1. Purpose and learning outcomes

A script that takes a fixed first argument is useful for simple experiments. A script with a clearly defined command-line interface (CLI) can be used repeatedly with different settings, by another engineer or by an automation workflow. The interface is the contract between the caller and the implementation. It tells callers what inputs are accepted, which settings are optional, what will happen, and how they can detect a failure.

This lesson completes the Bash scripting fundamentals subcategory. It integrates positional parameters, tests, conditionals, loops, functions and arrays rather than reteaching them. You will build a small read-only CLI that selects a bounded number of lines from authorized synthetic files. It is not a data pipeline, a production job scheduler or a general-purpose file reader.

By the end, you should be able to:

- Distinguish options, option arguments and operands; design a usage synopsis and a stable invocation contract.
- Explain how Bash's `getopts` builtin advances its parsing state and how `OPTIND` and `OPTARG` relate to positional parameters.
- Define short flags, options requiring values, grouped flags and the end-of-options marker.
- Handle unknown options, missing option arguments, empty values, duplicate options, invalid values and unexpected operands explicitly.
- Remove only the parsed prefix with `shift`, preserve all remaining argument boundaries, and reset parser state for a fresh parse.
- Implement useful, non-mutating help and diagnostics; separate machine-readable results from diagnostic messages and return meaningful statuses.
- Verify an interface using success and failure test cases, including an operational failure after successful parsing.
- Explain when `getopts` is appropriate and when a different parser or programming language is justified.

## 2. Prerequisites and scope

Reuse the following lessons before attempting this one. If you cannot explain the relevant concept, revise it first.

| Previous lesson | Skill reused |
|---|---|
| [04 — command syntax](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Option, argument, operand and exit status |
| [05 — help and manuals](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Discover supported options instead of guessing |
| [15 — quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve a value as one argument |
| [16 — streams](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) and [19 — statuses](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Separate output from status; capture `$?` immediately |
| [30 — script execution](30-bash-scripts-shebang-execution-and-arguments.md) | Execute a known script with `bash` |
| [31 — parameters](31-bash-parameters-positional-arguments-and-shift.md) | `$#`, `"$@"`, `${1-}`, `shift` |
| [32 — tests](32-bash-test-brackets-comparisons-and-exit-codes.md) | Validate data before use |
| [33 — branching](33-bash-if-elif-else-and-case.md) | Match literal allowlisted options and values |
| [34 — loops](34-bash-for-while-until-and-loop-control.md) | Bounded iteration and termination |
| [35 — functions](35-bash-functions-local-variables-and-return-status.md) | Local state, output, return statuses |
| [36 — arrays](36-bash-indexed-and-associative-arrays.md) | Build a safe argument vector |

Later lessons own strict-mode exceptions, traps, static analysis, secure shell scripting and language portability in depth. Here use explicit status checks and a known clean shell; do not add `set -euo pipefail` mechanically. The [stage safe-command policy](../../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md) still applies. Only use authorized fixtures; no privileged commands, installation, network calls, secrets, production changes or destructive file operations are required.

Learning method: understand the interface → predict parser state on paper → run the controlled example → compare bytes and status → vary inputs → independently implement and verify a small interface.

## 3. From command line to argument vector

Consider the illustrative invocation:

```text
bash output/preview.sh -v -n 2 -l train -- 'with space.txt'
```

The calling shell interprets quotes, expansion and redirections before invoking Bash. It does not send the enclosing quote characters around `with space.txt` to the script. Inside the script, `$0` identifies its invocation name, while the positional parameters contain these seven distinct values:

| Index | Value | Intended meaning |
|---:|---|---|
| 1 | `-v` | Flag: verbose diagnostics |
| 2 | `-n` | Option requiring a value |
| 3 | `2` | Option argument: line limit |
| 4 | `-l` | Option requiring a value |
| 5 | `train` | Option argument: label |
| 6 | `--` | End of options |
| 7 | `with space.txt` | Operand: a filename |

`$#` is 7, not the number of characters or the number of options. `$0` is not included. The words `-v`, `-n` and `-l` have no universal meaning: this particular script defines them. Another utility might use `-n` for something entirely different.

Terminology:

- **Option:** modifies behavior, normally using an option prefix such as `-`.
- **Flag:** in this lesson, an option with no separate value, e.g. `-v`.
- **Option argument:** data associated with an option, e.g. `2` for `-n`.
- **Operand:** the object or value that the operation acts on, e.g. a filename.
- **Synopsis:** concise notation describing permissible syntax. Brackets in a synopsis indicate optional components; they are not literal characters to type.

The calling shell's argument processing is separate from the script's option processing:

```text
caller text → caller parses quotes/expansion → argv boundaries
                                                    |
                                            script positional list
                                                    |
                           getopts consumes option prefix logically
                           (does not remove arguments by itself)
                                                    |
                       case branches → configuration and parser errors
                                                    |
                          shift parsed prefix → operands remain
                                                    |
                            validate values and operands
                                                    |
                             execute fixed authorized operation
                                                    |
                               stdout / stderr / status
```

The script must not assume that a dash-prefixed string is always an option: it may be the value of an option or an operand after `--`. Likewise, quoting a string preserves its argument boundary but does not disable the receiving program's option parser.

## 4. Admission and synthetic workspace

All following Bash blocks are intended to be run in order in a new, dedicated non-root Bash lab shell, unless a block is explicitly labeled non-executable. Parenthesized blocks create a subshell for state isolation, but do not isolate the filesystem. Do not run against personal or shared files. Use a supported native Linux, approved Ubuntu VM or WSL Linux-home environment. In containers use an authorized non-root account and private writable storage; no host mounts. Read-only study is acceptable if execution is unavailable, but practical mastery remains pending.

Start a dedicated Bash shell with `env -u BASH_ENV bash --noprofile --norc` after confirming a trusted PATH and authorized environment. No elevated privileges. Confirm `$HOME` is an authorized physical Linux home, not a host mount or symlink. Check the utilities, and stop if any admission step fails. Use the printed physical path only locally; redact it from shared evidence. This lesson expects GNU `head`, `mktemp`, `mkdir`, `chmod`, `ln`, `rm`, `rmdir`, `cat` and `cmp`, Bash and an ordinary writable Linux filesystem. No optional editor is required; the prior editor lesson taught how to create/edit files, and here quoted here-documents make examples reproducible.

```bash
id -u
printf 'Bash: %s\n' "$BASH_VERSION"
for tool in bash env id mktemp mkdir chmod head cat cmp ln rm rmdir; do
  command -v "$tool" || break
done
type getopts
help getopts
```

A user ID of 0, a missing or untrusted tool, unexpected shell or unapproved home is a stop condition. Bash `help getopts` is the functional local reference; exact wording varies. `getopts` is normally a shell builtin, not a standalone GNU Coreutils executable. `man bash` may also contain its description. Do not install software just to run this lesson.

After manually admitting the lab, create a unique directory. In the dedicated shell only, use the following block. An `exit 1` here exits that lab shell on setup failure; don't copy into your main login shell. Inspect `pwd -P` and stop if it differs from the intended newly created directory. All write operations below are limited to this private directory; no overwrites of existing data. Keep a record of its name to recover if interrupted. The directory is a safety convention, not a sandbox for malicious code.

```bash
[ "$(id -u)" != 0 ] || exit 1
umask 077
lab=$(mktemp -d -- "$HOME/linux-getopts.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
pwd -P
mkdir -- input output || exit 1
printf 'alpha\nbeta\ngamma\n' > input/sample.txt || exit 1
printf 'space one\nspace two\n' > 'input/with space.txt' || exit 1
printf 'dash one\ndash two\n' > input/-note.txt || exit 1
printf 'blocked\n' > input/blocked.txt || exit 1
ln -s -- sample.txt input/link.txt || exit 1
chmod u-r -- input/blocked.txt || exit 1
```

The `ln -s` target is deliberately inside the lab; it tests rejection, not external path traversal. The `chmod` operation removes owner read permission from the new synthetic file only (the private file was created with mode 600 under `umask 077`). The permission test assumes an ordinary non-root Linux environment without an overriding ACL or capability. Restore read permission during cleanup. If you cannot verify this condition, skip the unreadable-file experiment and record it as pending. Never change permissions on an unrelated file or use `sudo` to make a test pass. The `absent.txt` fixture is intentionally not created. Do not add extra files to the guided directory or rerun writes on an existing fixture.

## 5. `getopts` syntax and parsing rules

General syntax (notation, not a complete command):

```text
getopts OPTSTRING NAME [ARG ...]
```

`OPTSTRING` defines allowed option characters and which require arguments. `NAME` is the name of a shell variable to update (usually `opt`); do not prefix it with `$` in the call. If explicit arguments are omitted, the parser uses the current positional parameters. If a nonempty explicit argument list is supplied, it parses that list instead. The builtin maintains state in the current shell, which is why the normal pattern invokes it directly as a loop condition rather than in command substitution or a pipeline.

| Optstring | Meaning |
|---|---|
| `h` | `-h` takes no argument |
| `vh` | `-v` and `-h` take no argument |
| `n:h` | `-n` requires an argument; `-h` takes none |
| `:n:h` | Same options, but explicit silent error handling |
| `:vn:l:h` | `-v`, `-h` are flags; `-n`, `-l` require values; silent error handling |

A colon directly after a letter marks a required option argument, not an optional one. The colon at the beginning selects the error-reporting mode; it is not an option letter. Use simple ASCII alphanumeric option letters; `:` and `?` are reserved for parser control/error reporting. `getopts` does not provide a general optional-option-argument grammar such as `n::`, or a general long-option grammar.

```bash
(
  set -- -v -n 2 -- 'with space.txt'
  OPTIND=1
  while getopts ':vn:' opt; do
    printf 'opt=%s value=<%s> next=%s\n' "$opt" "${OPTARG-unset}" "$OPTIND"
  done
  printf 'end index=%s count-before=%s\n' "$OPTIND" "$#"
  shift "$((OPTIND - 1))"
  printf 'remaining=%s first=<%s>\n' "$#" "$1"
)
```

Expected output in Bash (all example output in this lesson is expected unless explicitly labeled otherwise):

```text
opt=v value=<unset> next=2
opt=n value=<2> next=4
end index=5 count-before=5
remaining=1 first=<with space.txt>
```

`set --` sets the positional list of the subshell; it is not an argument to `getopts`. The surrounding parentheses ensure that the outer shell's positional parameters and parser state are unaffected. The option variable is assigned `v` or `n`, without the leading dash. `OPTARG` holds `2` for `-n`, and is unset for a recognized flag without a value. `${OPTARG-unset}` is a display technique, not a real default configuration. The final parser call consumes the delimiter and returns nonzero to stop the loop. The positional list is still unchanged until `shift` is executed.

### 5.1 Work through the state transition

For `-v -n 2 -- 'with space.txt'`, `OPTIND` begins at 1. After `-v`, the next argument starts at 2. The `-n` option consumes positions 2 and 3, so the next argument is 4. The delimiter at position 4 is not an operand; at end of parsing the index becomes 5. The number of words to remove is `5 - 1 = 4`, leaving one operand.

The calculation uses a **word index**, not the number of parsed option letters. Grouped options demonstrate why this matters:

```bash
(
  set -- -vn2 'with space.txt'
  OPTIND=1
  while getopts ':vn:' opt; do
    printf '%s <%s> index=%s\n' "$opt" "${OPTARG-unset}" "$OPTIND"
  done
  shift "$((OPTIND - 1))"
  printf 'operand=<%s>\n' "$1"
)
```

Expected Bash output:

```text
v <unset> index=1
n <2> index=2
operand=<with space.txt>
```

While processing a grouped argument, Bash can keep the same `OPTIND` because its internal character cursor has not finished that word. Do not require `OPTIND` to increase on every successful call. After `-v`, `-n` takes the remaining characters `2` as its argument. `-vn2` is therefore equivalent here to `-v -n 2`, not to three separate flags. Prefer separate words for readability. Do not try to manipulate the internal cursor by setting `OPTIND` to arbitrary intermediate values.

### 5.2 What stops the option scan?

The normal scan stops at the first non-option operand (not a required option argument), an unconsumed `--`, or the end of the list. A lone `-` is ordinarily a non-option operand in Bash. It may have a special meaning to a later program, but the parser does not decide that. `getopts` does not permute operands to find options that occur later. If you want options anywhere, you need a different explicitly defined parser. Teach callers to put options first.

```bash
(
  set -- -v sample.txt -n 2
  OPTIND=1
  while getopts ':vn:' opt; do printf 'opt=%s\n' "$opt"; done
  shift "$((OPTIND - 1))"
  printf 'remaining=%s\n' "$#"
  printf '<%s>\n' "$@"
)
```

Expected: `opt=v`, then `remaining=3` and three lines `<sample.txt>`, `<-n>`, `<2>`. In the integrated CLI, this invocation will be rejected because it has too many operands; it will not silently honor `-n` after a filename.

To pass a leading-dash operand, use the appropriate delimiter before it, for example `-- -note.txt`. Quoting `'-note.txt'` alone does not stop option parsing. `--` is a marker only if the parser is looking for an option; it can be consumed as an argument required by the previous option. Verify each value against its own contract after parsing.

## 6. `OPTIND`, `OPTARG` and error reporting

`OPTIND` is initialized to 1 for a newly invoked shell/script. It records where the option scan is positioned. At normal completion it identifies the first remaining operand, or one past the final argument if none remains. `OPTARG` carries the option's associated data when required. With silent error reporting it also carries the offending option character in an error branch. It is not a persistent store of the previous value; copy it to a named configuration variable in the appropriate branch.

A successful `getopts` call is not necessarily a valid user request. Invalid options and missing required values are reported through the option variable; the loop can still run with status zero for these cases. This is why the parser needs explicit `case` branches and why a script must not simply exit zero when the loop ends.

| Encounter | Normal mode `n:h` (default diagnostics enabled) | Silent mode `:n:h` |
|---|---|---|
| Recognized `-h` | `opt=h`, `OPTARG` unset | Same |
| Recognized `-n 2` | `opt=n`, `OPTARG=2` | Same |
| Unknown `-z` | `opt=?`, `OPTARG` unset, diagnostic | `opt=?`, `OPTARG=z`, no automatic diagnostic |
| Missing final `-n` value | `opt=?`, `OPTARG` unset, diagnostic | `opt=:`, `OPTARG=n`, no automatic diagnostic |
| End of scan | nonzero status, `opt=?` | nonzero status, `opt=?` |

The end-of-scan `?` differs from the unknown-option `?` because the status is nonzero; it does not enter the loop body. Bash generally returns 1 for ordinary end of options. Do not make a universal claim that every nonzero parser return is benign; invalid builtin use can also fail. In the fixed, correctly formed parser invocation in this lesson, the caller input errors are handled inside the loop. If the builtin itself cannot run properly, diagnose the environment or code instead of trusting a result.

Try both modes using harmless fixed synthetic inputs. `OPTERR=0` in Bash suppresses automatic diagnostics even without the leading colon; it does not make normal mode supply the silent-mode `OPTARG` or distinguish missing from unknown. Use the leading colon for deliberate custom error branches; `OPTERR` is Bash-specific here, not a portable replacement for that convention.

```bash
(
  set -- -z -n
  OPTIND=1
  OPTERR=1
  while getopts ':n:h' opt; do
    printf 'opt=%s value=%s\n' "$opt" "${OPTARG-unset}"
  done
  printf 'end=%s\n' "$OPTIND"
)
```

Expected: `opt=? value=z`, `opt=: value=n`, `end=3`, no builtin diagnostic. This tracing loop intentionally continues after errors to teach the mechanism; a normal CLI should reject invalid input rather than continue into operations.

```bash
(
  set -- -z -n
  OPTIND=1
  OPTERR=1
  while getopts 'n:h' opt; do
    printf 'opt=%s value=%s\n' "$opt" "${OPTARG-unset}"
  done
)
```

Expected stdout: two lines `opt=? value=unset`. Expected stderr: two diagnostics, one for illegal `z`, one for missing argument to `n`; exact wording and ordering of combined streams depend on shell and locale. The loop itself has no explicit rejection action, so do not mistake its final success status for a valid input contract.

```bash
(
  set -- -z
  OPTIND=1
  OPTERR=0
  getopts 'n:' opt
  printf 'status=%s opt=%s value=%s\n' "$?" "$opt" "${OPTARG-unset}"
)
```

Expected Bash stdout: `status=0 opt=? value=unset`; no stderr. `OPTERR=0` is not a validation strategy. In the production-style recipe, the script owns the error message and status.

### 6.1 Missing versus invalid versus explicitly empty

For an option `-n` requiring a value, the parser consumes the next argument even if it looks like an option. The syntax layer cannot infer whether a value is meaningful to your application. Distinguish the following:

| Invocation fragment | Parsing result | Recommended action for a line-count option |
|---|---|---|
| `-n` at end | Missing option argument | Reject with usage error |
| `-n ''` | Value supplied, empty | Reject as invalid value |
| `-n -h` | Value is literal `-h` | Reject as invalid count; not help |
| `-n --` | Value is literal `--` | Reject as invalid count; not delimiter |
| `-n2` | Attached value is `2` | Accept if in allowed range |
| `-n=2` | Attached value is `=2` | Reject under the count contract |
| `-n 0002` | Value is `0002` | Reject if canonical decimal format is required |

```bash
(
  for value in '' -h -- '=2' 2; do
    set -- -n "$value"
    OPTIND=1
    getopts ':n:' opt
    printf 'opt=%s value=<%s> status=%s\n' "$opt" "${OPTARG-unset}" "$?"
  done
)
```

Expected: five lines with `opt=n`, values respectively empty, `-h`, `--`, `=2`, `2`, and status 0. The `$?` expansion in the `printf` command captures the status of `getopts` before `printf` runs. The lesson will use a small literal allowlist for counts so raw user input is never evaluated as Bash arithmetic. A larger production range needs validated syntax, length and range before arithmetic, as studied in lesson 32. Do not rely on `getopts` for semantic validation or authorization.

## 7. A first script — `options.sh`

This follows the roadmap's simple greeting example. It accepts a name option, default `world`, and `-h`. It has no file operands. Unlike the integrated preview CLI, this simple example uses immediate help: when `-h` is encountered it returns help without processing later arguments. A repeated `-n` uses the last value. Its text values must be ordinary trusted synthetic text; it is not an arbitrary-input logging utility. The empty-name value is rejected. Keep these choices explicit because scripts that handle the same option differently can confuse callers.

Create the following exact synthetic script only once in the fresh directory. A quoted here-doc delimiter prevents the current shell from expanding the script's variables before writing. Use explicit Bash invocation; executable permission is not necessary for this lesson.

```bash
cat > output/options.sh <<'END'
#!/usr/bin/env bash
name=world
while getopts ':n:h' opt; do
  case "$opt" in
    n) name=$OPTARG ;;
    h) printf 'usage: options.sh [-n NAME]\n'; exit 0 ;;
    :) printf 'missing option argument\n' >&2; exit 2 ;;
    \?) printf 'unsupported option\n' >&2; exit 2 ;;
  esac
done
shift "$((OPTIND - 1))" || exit 2
if [ "$#" -ne 0 ]; then
  printf 'unexpected operand\n' >&2
  exit 2
fi
if [ -z "$name" ]; then
  printf 'name must not be empty\n' >&2
  exit 2
fi
printf 'hello %s\n' "$name"
END
bash -n output/options.sh
```

If syntax validation fails, stop; edit only this new file and recheck. `bash -n` does not execute the script or prove it works. The code intentionally uses fixed `printf` formats so `%` characters in data are not interpreted as format directives. That is not the same as sanitizing arbitrary text for terminal or log display. Do not feed untrusted escape sequences or real credentials into this demonstration. The generic error text avoids echoing unsupported option characters from untrusted sources.

Run these bounded calls and capture status after each. A status 2 in this script means an input/usage error. That is a designed convention, not a global rule for all programs.

```bash
bash output/options.sh; printf 'status=%s\n' "$?"
bash output/options.sh -n 'two words'; printf 'status=%s\n' "$?"
bash output/options.sh -h; printf 'status=%s\n' "$?"
bash output/options.sh -n; printf 'status=%s\n' "$?"
bash output/options.sh -z; printf 'status=%s\n' "$?"
bash output/options.sh -n ''; printf 'status=%s\n' "$?"
bash output/options.sh extra; printf 'status=%s\n' "$?"
```

| Input | Expected stdout (excluding the separate status line) | Expected stderr | Script status |
|---|---|---|---:|
| No arguments | `hello world` | empty | 0 |
| `-n 'two words'` | `hello two words` | empty | 0 |
| `-h` | `usage: options.sh [-n NAME]` | empty | 0 |
| `-n` | empty | `missing option argument` | 2 |
| `-z` | empty | `unsupported option` | 2 |
| `-n ''` | empty | `name must not be empty` | 2 |
| `extra` | empty | `unexpected operand` | 2 |

The script does not create or change any files while producing help or greetings. The script file was created during setup, which is distinct from CLI operation. Notice how `-n 'two words'` preserves one value, and how the guard after `shift` catches positional inputs that the parser did not consume.

## 8. Repeated parsing and function scope

A new process starts with fresh parser state. But invoking a Bash function twice in one process does not automatically reset `OPTIND` for each invocation. Reuse `OPTIND=1` at the beginning of a new independent scan; do not reset inside the loop. The following function uses Bash-local parser variables and performs each complete scan serially. No outer scan is in progress, so no assumption about saving the internal grouped-option cursor is necessary.

```bash
(
  parse_demo() {
    local OPTIND=1 OPTARG opt
    local label=default
    while getopts ':l:' opt; do
      case "$opt" in
        l) label=$OPTARG ;;
        :|\?) return 2 ;;
      esac
    done
    shift "$((OPTIND - 1))" || return 2
    printf 'label=<%s> operands=%s\n' "$label" "$#"
  }
  parse_demo -l train a b
  parse_demo -l test c
  parse_demo
)
```

Expected `label=<train> operands=2`, `label=<test> operands=1`, `label=<default> operands=0`. `local` is Bash-specific as used here. These functions parse their own positional list, and `shift` within the function removes elements of that list, not the caller's. `OPTIND`, `OPTARG` and the variable receiving the option are scoped intentionally to prevent accidental collisions. Bash uses dynamic scoping (lesson 35); avoid another parser function interleaving with an unfinished scan. Do not assume arbitrary nested parser-state restoration is portable.

An alternative is to supply a known nonempty explicit argument vector. This can help inspect a prepared array without changing the current positional list:

```bash
(
  set -- original caller
  args=(-l 'two words' -- 'one operand')
  OPTIND=1
  while getopts ':l:' opt "${args[@]}"; do
    printf 'opt=%s value=<%s>\n' "$opt" "$OPTARG"
  done
  printf 'array operand=<%s>\n' "${args[OPTIND-1]}"
  printf 'caller first=<%s> count=%s\n' "$1" "$#"
)
```

Expected `opt=l value=<two words>`, `array operand=<one operand>`, `caller first=<original> count=2`. `OPTIND` now indexes the supplied array's argument sequence, with the offset adjusted because array indexes start at zero. Do not `shift` the unrelated caller list. The example uses a fixed nonempty array with a known operand. General code must check index bounds first; an empty expanded array supplies no explicit arguments and the builtin would use the current positional list. You can instead pass the desired list as a function's positional parameters.

Calling `getopts` inside `$(...)` or a subshell and then expecting its updated variables to appear in the parent is incorrect. Keep parser operations in the same execution environment as the consumer of the results. Similarly, do not run a whole parser via an unreviewed command string. No `eval` is needed to parse or forward arguments.

## 9. Designing help and exit-status contracts

An interface is reliable when its documented behavior matches its actual behavior. The help message should answer: What does the script do? What options are available? Which ones require values? What are the defaults, constraints and operands? Where does output go? What is the meaning of a nonzero status? Does invoking help do any work?

For a small teaching CLI choose short, conventional names with clear explanations. `getopts` is not a general long-option parser, so don't advertise `--help` unless you explicitly implement it. The next exercise supports `-h` as a standalone request only, and rejects help mixed with operations. This is a design choice for predictability, not a universal convention. Many tools allow `--help` or immediate help anywhere. Either policy can be defensible if documented and tested. GNU-style tools often support `--help`; our restricted short-option interface does not claim to implement that convention.

| Situation | Stream | Suggested status in this lesson |
|---|---|---:|
| Valid operation | stdout for data, optional diagnostics on stderr | 0 |
| Valid help request | stdout for help, no operation | 0 |
| Invalid option/value/operand count | stderr for diagnostic and usage | 2 |
| Authorized file absent, unreadable or unsuitable | stderr | 1 |
| Reader command fails after validation | stderr, any already-written output may remain | reader's nonzero status |

Do not conflate a message printed to stderr with a failing exit code; both must be checked. A successful command may emit informational diagnostics on stderr; verbose mode deliberately does so. A failed command may already have written partial stdout. A consumer should verify the status and expected output shape before acting. Output cannot retroactively be erased by a nonzero return. Atomic publishing, cleanup and robust traps belong to later lessons.

A reusable `usage` function prints to stdout; calling `usage >&2` sends the same text to stderr for an error. A `die_usage` function can print a fixed diagnostic, call `usage >&2`, then terminate the script with 2. The helper intentionally uses `exit` because it is only used inside a standalone script; a reusable sourced function library should instead return an appropriate status to its caller. Never source this exercise's script into a real shell.

## 10. Guided integration — bounded dataset preview CLI

### 10.1 Problem and interface

A data engineer often needs to preview a small known sample, or attach a label to the diagnostic output of an experiment. A predictable CLI lets the same command be used by a person and an automated test. Here the input set is finite and synthetic. There is no CSV parsing or actual ML training. The line limit is bounded from 1 to 3, the label is an allowlisted string, and verbose messages are separated from the preview data.

```text
bash output/preview.sh [-v] [-n COUNT] [-l LABEL] [--] FILE
bash output/preview.sh -h
```

- `-v`: enable a single configuration diagnostic on stderr; default off.
- `-n COUNT`: exactly `1`, `2` or `3`; default 1. The actual file may contain fewer lines, and a successful shorter output is valid.
- `-l LABEL`: exactly `demo`, `train` or `test`; default `demo`.
- `-h`: standalone help only. Unknown flags, mixed help, repeated options and extra or missing operands are rejected. `--help` is unsupported.
- `FILE`: exactly one of the six known fixture names: `sample.txt`, `with space.txt`, `-note.txt`, `blocked.txt`, `link.txt`, `absent.txt`. The last three are deliberately failure fixtures. The latter two names do not authorize reading a link target or creating a missing file.
- Options must precede the operand. `--` allows `-note.txt` as a literal operand. Values with whitespace retain their boundaries; the filename allowlist is exact.

This script assumes execution **from the admitted lab root**, in a private single-user directory containing only the generated fixture. It reads relative paths under `input/`; it must not be run from a different directory or against an arbitrary filesystem. Validate the physical working directory before invocation. The script checks that `input` is a directory and is not a symlink, rejects file symlinks and non-regular/unreadable files, and constructs a fixed `head` argument vector. These checks are not race-free against concurrent modifications or hard links; no untrusted writers or existing user files are allowed. Trusted executables and clean startup state are prerequisites. The lab avoids real credentials, arbitrary filenames, control characters, network calls, external input directories, huge files and privileged permissions. This is not a production sandbox.

### 10.2 Implementation

The stages are deliberately separated: initialize defaults → parse options → validate counts/values/operand → check authorized fixture → construct arguments → execute once → preserve status. A validation error occurs before any file read. The script does not write a file or launch a background job. The only state changes during use are in its own process. The help branch returns before checking the file or invoking `head`.

Create this script once. Use the previous editor lesson to inspect it if desired; do not edit system configuration.

```bash
cat > output/preview.sh <<'END'
#!/usr/bin/env bash
# A bounded read-only CLI for this lesson's private synthetic fixture.
usage() {
  printf '%s\n' \
    'Usage: preview.sh [-v] [-n COUNT] [-l LABEL] [--] FILE' \
    '       preview.sh -h' \
    '  -v        diagnostics to stderr' \
    '  -n COUNT  1, 2 or 3 (default 1)' \
    '  -l LABEL  demo, train or test (default demo)' \
    '  -h        standalone help; no preview' \
    'FILE: sample.txt, with space.txt, -note.txt (synthetic input/).' \
    'Failure fixtures: blocked.txt, link.txt, absent.txt.' \
    'Options first; quote names with spaces.' \
    'Use -- before a leading-dash filename; do not repeat options.' \
    'Status: 0 success/help; 2 usage; 1 file precheck; reader failures propagated.'
}
die_usage() {
  printf 'error: %s\n' "$1" >&2
  usage >&2
  exit 2
}
main() {
  local OPTIND=1 OPTARG opt
  local count=1 label=demo verbose=0
  local seen_n=0 seen_l=0 seen_v=0
  local file path rc
  local -a cmd

  # Enforce literal case-sensitive matching even if nocasematch was enabled.
  shopt -u nocasematch
  if [ "$#" -eq 1 ] && [ "$1" = -h ]; then
    usage
    return "$?"
  fi

  while getopts ':vn:l:h' opt; do
    case "$opt" in
      v)
        [ "$seen_v" -eq 0 ] || die_usage 'duplicate -v'
        seen_v=1; verbose=1 ;;
      n)
        [ "$seen_n" -eq 0 ] || die_usage 'duplicate -n'
        seen_n=1; count=$OPTARG ;;
      l)
        [ "$seen_l" -eq 0 ] || die_usage 'duplicate -l'
        seen_l=1; label=$OPTARG ;;
      h) die_usage 'use -h alone' ;;
      :) die_usage 'missing option argument' ;;
      \?) die_usage 'unsupported option' ;;
    esac
  done
  shift "$((OPTIND - 1))" || die_usage 'invalid parser state'
  case "$count" in
    1|2|3) ;;
    *) die_usage 'COUNT must be 1, 2 or 3' ;;
  esac
  case "$label" in
    demo|train|test) ;;
    *) die_usage 'LABEL must be demo, train or test' ;;
  esac
  [ "$#" -eq 1 ] || die_usage 'exactly one FILE required'
  file=$1
  case "$file" in
    sample.txt|'with space.txt'|-note.txt|blocked.txt|link.txt|absent.txt) ;;
    *) die_usage 'FILE is not an allowed fixture' ;;
  esac
  path="input/$file"
  if [ -L input ] || [ ! -d input ] || [ -L "$path" ] || \
     [ ! -f "$path" ] || [ ! -r "$path" ]; then
    printf 'error: fixture unavailable, linked or unreadable\n' >&2
    return 1
  fi
  cmd=(head -n "$count" -- "$path")
  if [ "$verbose" -eq 1 ]; then
    printf 'preview: label=%s lines=%s\n' "$label" "$count" >&2 || return 1
  fi
  if "${cmd[@]}"; then
    return 0
  else
    rc=$?
    printf 'error: reader failed (status %s)\n' "$rc" >&2
    return "$rc"
  fi
}
main "$@"
END
bash -n output/preview.sh
```

Walk through the implementation before running it:

1. `local` variables contain defaults and parser state in `main`. `seen_*` flags are independent of option values, so a repeated default value is still a duplicate. The input `-vv` is two `-v` occurrences, not one flag.
2. `shopt -u nocasematch` affects this script's process only; it makes `case` matches literal and case-sensitive under the intended Bash environment. Do not source this script. `-h` alone is checked before the parser. Other uses of `h` are invalid, including grouped flags.
3. The parser copies option values as data. Its `:` and `\?` patterns represent the literal missing and unknown option markers. A bare `?` pattern would match any single character; escaping is essential. The error helper uses fixed messages to avoid printing arbitrary control characters.
4. After `shift`, validate count using literal matching. Never run user-supplied arithmetic text. Validate label using exact choices. Only then check operand count and exact filename. No path beginning with `/` or containing `../` is accepted, nor any unlisted name. Quoting alone would not provide this property.
5. File validation rejects unsuitable states before attempting the read. It cannot guarantee the file remains unchanged; the command result is still checked. `cmd=(head -n "$count" -- "$path")` keeps each argument separate and terminates `head`'s own option scan. An array does not make arbitrary executable names safe, so the program name is fixed and must resolve to a trusted `head`.
6. The `if` tests the actual reader result. `rc=$?` at the start of the `else` branch captures the failed command status. A form like `if ! head ...; then rc=$?; ...` captures the inverted status and is wrong for preserving the original failure. `main "$@"` is the last top-level command, so its return status becomes the script's normal exit status.
7. All variable expansions used as data arguments are quoted. No passwords, tokens, real dataset names, unreviewed commands or remote paths are printed. Verbose mode reports only allowlisted metadata, not a full command line or environment.

### 10.3 Run a guided test matrix

Run the next calls from the admitted root only. Each `printf` reports the script's immediate exit status. Outputs shown in the table are expected; output from `bash -n` should be empty on success. Do not interpret a test's final `printf` status as the script's status.

```bash
bash output/preview.sh sample.txt; printf 'status=%s\n' "$?"
bash output/preview.sh -v -n 2 -l train -- 'with space.txt'; printf 'status=%s\n' "$?"
bash output/preview.sh -vn2 -- -note.txt; printf 'status=%s\n' "$?"
bash output/preview.sh -h; printf 'status=%s\n' "$?"
bash output/preview.sh -n; printf 'status=%s\n' "$?"
bash output/preview.sh -n -h sample.txt; printf 'status=%s\n' "$?"
bash output/preview.sh -n '' sample.txt; printf 'status=%s\n' "$?"
bash output/preview.sh -z sample.txt; printf 'status=%s\n' "$?"
bash output/preview.sh -vv sample.txt; printf 'status=%s\n' "$?"
bash output/preview.sh sample.txt -n 2; printf 'status=%s\n' "$?"
bash output/preview.sh -- ../sample.txt; printf 'status=%s\n' "$?"
bash output/preview.sh link.txt; printf 'status=%s\n' "$?"
bash output/preview.sh absent.txt; printf 'status=%s\n' "$?"
bash output/preview.sh blocked.txt; printf 'status=%s\n' "$?"
```

| Case | Expected preview stdout | Expected diagnostic (usage appended for status 2) | Status |
|---|---|---|---:|
| Default | `alpha` | none | 0 |
| Verbose, label train, two lines | `space one`, `space two` | `preview: label=train lines=2` | 0 |
| Grouped flags, dash filename | `dash one`, `dash two` | `preview: label=demo lines=2` | 0 |
| Help | usage text | none | 0 |
| Missing `-n` value | none | missing option argument | 2 |
| `-h` consumed as count | none | COUNT must be 1, 2 or 3 | 2 |
| Empty count | none | COUNT must be 1, 2 or 3 | 2 |
| Unknown flag | none | unsupported option | 2 |
| Duplicate flag | none | duplicate -v | 2 |
| Option after operand | none | exactly one FILE required | 2 |
| Path traversal | none | FILE is not an allowed fixture | 2 |
| Linked fixture | none | fixture unavailable, linked or unreadable | 1 |
| Absent fixture | none | fixture unavailable, linked or unreadable | 1 |
| Unreadable fixture | none | fixture unavailable, linked or unreadable | 1 |

Every diagnostic in the error rows starts with `error: `. The help text is written to stderr only for usage errors; a standalone successful help request goes to stdout. Actual rendering interleaves streams in a terminal, so verify them separately when precision matters.

### 10.4 Verify bytes and exit status independently

The following creates only new log/expected files inside `output/`. This is a controlled write by the **test harness**, not the preview CLI. Predict the exact output bytes first. Use the fixture names exactly; no existing logs are overwritten.

```bash
bash output/preview.sh -v -n 2 -l train sample.txt > output/actual.txt 2> output/actual.err
rc=$?
printf 'preview status=%s\n' "$rc"
printf 'alpha\nbeta\n' > output/expected.txt
printf 'preview: label=train lines=2\n' > output/expected.err
cmp -s -- output/expected.txt output/actual.txt; printf 'data cmp=%s\n' "$?"
cmp -s -- output/expected.err output/actual.err; printf 'diag cmp=%s\n' "$?"
bash output/preview.sh -n 4 sample.txt > output/rejected.txt 2> output/rejected.err
rc=$?
printf 'rejected status=%s\n' "$rc"
[ ! -s output/rejected.txt ]; printf 'rejected stdout empty=%s\n' "$?"
cat -- output/rejected.err
```

Expected preview status 0, both comparisons 0, rejected status 2, empty-output check 0, and count-validation diagnostic followed by usage. `cmp -s` checks exact bytes including line endings; status 0 means identical, 1 means different, and other statuses may mean an error in comparison. This is stronger than looking at a prompt. Also verify input content independently after the experiment; the script is read-only by contract, not merely because it says so.

```bash
printf 'alpha\nbeta\ngamma\n' | cmp -s - input/sample.txt; printf 'sample unchanged=%s\n' "$?"
printf 'space one\nspace two\n' | cmp -s - 'input/with space.txt'; printf 'space unchanged=%s\n' "$?"
printf 'dash one\ndash two\n' | cmp -s - input/-note.txt; printf 'dash unchanged=%s\n' "$?"
[ -L input/link.txt ]; printf 'link remains=%s\n' "$?"
[ ! -e input/absent.txt ] && [ ! -L input/absent.txt ]; printf 'absent remains=%s\n' "$?"
```

Expected all five checks return 0. For these small constant producer strings the expected bytes are known; the downstream comparison status is checked. Later lessons teach comprehensive pipeline status propagation. The blocked fixture is verified after permission restoration during cleanup.

A real I/O failure after the file precheck is possible despite validation. In a production test suite, inject a controlled reader stub in a separate private test environment (not by replacing a system utility or modifying normal PATH) and assert the exact propagated status. Do not intentionally corrupt files, unplug devices, change host permissions or disrupt another process to simulate failure. The integrated script's `else` branch is intended to preserve such a status; authoring tests and learner tests must be distinguished. Treat the actual preview bytes from a failed read as potentially incomplete.

## 11. Portability, long options and design trade-offs

| Mechanism | Good fit | Limitation |
|---|---|---|
| Bash `getopts` | Small stable short-option CLI with required values | No general long/optional argument grammar; scan state must be managed |
| POSIX shell `getopts` | Portable short options using `[ ]`, `case`, `while`, `shift` | Avoid Bash-only `local`, arrays, `shopt` and `OPTERR` assumptions |
| Manual fixed `case` parser | A few exact long options or a tiny specialized grammar | More code; test delimiter, missing values, progress and unknown options; do not invent partial parsers for complex inputs |
| Enhanced external `getopt` (e.g. util-linux) | Selected platforms needing richer CLI syntax | Different utility, quoting and compatibility rules; not interchangeable with builtin; no unsafe `eval` recipe here |
| Higher-level language/parser | Complex typed options, subcommands, validation, extensive tests | More runtime/dependencies; programming is taught in the next discipline |

`getopts` is not `getopt` (external utility), and neither is the C library's `getopt()` interface. `--help`, `--count=2`, optional arguments and arbitrary option ordering are not supported by the simple lesson parser. A script may implement an exact standalone `--help` check before a short-option parser, but this lesson deliberately doesn't add that interface to the integrated exercise. Avoid treating long option strings as groups of short flags; reject unsupported syntax. Do not use `eval` or `bash -c "$user_input"` to reinterpret user-provided options.

A minimal portable short-option example, using `sh` if installed:

```bash
sh -c 'label=demo; OPTIND=1
while getopts ":l:" opt; do
  case "$opt" in
    l) label=$OPTARG ;;
    :|\?) exit 2 ;;
  esac
done
shift "$((OPTIND - 1))" || exit 2
[ "$#" -eq 0 ] || exit 2
printf "%s\n" "$label"' example -l train
```

Expected `train`, status 0. The string supplied to `sh -c` is fixed, known code, never generated from the option value. `example` becomes `$0`; `-l train` are its positional parameters. This demonstrates the basic POSIX-style subset, not a proof of all shells/versions. The integrated script needs Bash because it uses Bash-specific variables/syntax including `local`, `shopt` and arrays; execute it with `bash`, not `sh`. Native Linux, VM and WSL can all provide Bash, but packages, versions and filesystem permission behavior differ. WSL Linux-home is preferred to Windows-mounted paths. Minimal containers can omit GNU utilities; use documented behavior and mark unavailable checks pending. No reason to buy infrastructure for this lesson.

When choosing an interface, balance the cost of dependencies against the cost of handwritten parsing. A dozen interacting subcommands and structured config files are a signal to move beyond a shell parser. For three options and one operand, `getopts` keeps the implementation small and maintainable. For durable operations, a stable documented interface matters more than adding many flags. Backward-incompatible changes in defaults or repeated-option policy can break existing CI jobs; treat them as an API change.

## 12. Troubleshooting and common misconceptions

| Symptom | Likely cause | Safe diagnostic and correction |
|---|---|---|
| A flag requiring a value is treated as a simple flag | Missing colon after option letter | Inspect `help getopts`, optstring, and one synthetic call |
| A value is unexpectedly `-h` | Previous option required a value | Validate the value; don't assume dash means missing |
| Error message appears but script returns 0 | Parser error branch printed without returning/exiting nonzero | Check `?` and `:` branches; capture script status |
| Unexpected help executes | `-h` branch exits before checking later inputs | Decide standalone versus immediate-help policy and test it |
| Unknown option branch catches valid flags | Bare `?` pattern matches any character | Escape it as `\?` in `case`, place default last |
| Second invocation skips options | `OPTIND` was not reset | Initialize to 1 for a fresh independent parse |
| Grouped flags processed incorrectly | Assuming one argument per option | Trace `OPTIND` and option variable; don't manually shift in loop |
| First filename disappears | Shift count used `OPTIND` instead of `OPTIND-1` | Trace first operand index and remove only the option prefix |
| Extra flags after filename ignored | `getopts` stopped at first operand | Validate remaining operands; require options before operands |
| Leading-dash operand rejected | No `--` before operand | Use delimiter; distinguish from `--` consumed as option value |
| Filename with space splits | Unquoted `$@` or data expansion | Restore quoting and argument vector boundaries |
| `getopts` state missing after a subshell | Variables changed in child only | Run parse in same shell environment as consumer |
| Script prints correct-looking lines but returns nonzero | Operational reader failure or output error | Separate streams, capture status and compare expected bytes |
| File check fails in WSL/container | Wrong working directory, permissions or implementation | Inspect actual environment and authorized fixture; no privilege escalation |
| Options work in Bash but not `sh` | Bash-specific constructs | Run under intended interpreter or redesign and test portable subset |

Debug by starting with a single smallest valid invocation. Verify the caller's argument list (synthetic data only), compare it with the documented grammar, trace option variables and index, check remaining operands, and isolate the failing validation branch. Avoid printing complete real argument vectors containing credentials. Use `bash -n` for syntax, not correctness. Later lesson 40 owns safe tracing and ShellCheck in depth.

## 13. Real-world engineering applications

- **Software engineering:** local build/test wrappers can accept a stable set of modes and flags. A typo must not turn into a destructive default operation. Help output and error statuses are part of interface tests.
- **Data engineering:** a file-preview or ingestion launcher can validate a selected synthetic input and a bounded record count before processing. Actual dataset schema and stream validation belong to later modules.
- **DevOps/SRE:** a deployment or diagnostic wrapper can reject unknown environments before running any workload. A green help command is not a successful deployment; a failed operational command must propagate its status. Production change controls and access authorization remain separate from parsing.
- **ML/MLOps and AI infrastructure:** an experiment wrapper can accept a validated run label, configuration choice and budget constraint. Do not confuse a parsed numeric value with a resource reservation or authorization. A CLI limit is not a GPU scheduler, and a shell wrapper is not a durable workflow engine.
- **Backend, cloud and agentic systems:** tooling exposed to other programs benefits from a narrow input contract, fixed executable selection, predictable errors and machine-readable results. Model-generated inputs must be validated and permission-checked; an agent should not be permitted to construct arbitrary shell source.

In each scenario, validate before side effects, keep help side-effect free, test failures independently, and document limits. These are engineering principles, not claims that this small lesson implementation is enterprise-ready.

## 14. Independent practice — attempt before requesting solutions

Use fresh synthetic fixtures in a separately admitted workspace. No complete implementation is provided for the following tasks. Do not overwrite the guided examples. First write an interface and expected test table on paper; then implement. Keep all operations read-only or restricted to new owned files. If you write another script, record its exact synthetic path and clean it separately.

| Task | Requirements and verification |
|---|---|
| A. Paper trace | For `-vn3 -l test -- -note.txt`, trace each `getopts` call, its value, index, stop condition and remaining list. Compare with a trace you implement yourself. |
| B. Greeting extension | Design `-g WORD`, `-n NAME`, `-h`. Decide empty value and duplicate behavior. Test defaults, two-word values, unknown flags, missing values, extra operands and help. |
| C. Parser-state experiment | Demonstrate two independent parses in one function and in a new Bash process. Predict why failing to reset state breaks a second parse. Preserve outer positional parameters. |
| D. Read-only inventory selector | Choose `-m brief` or `-m detailed`, a bounded `-n` and one fixed fixture operand. Validate before reading. No arbitrary paths or generated commands. Verify separate streams and exact statuses for all branches. |
| E. Help contract audit | Choose standalone versus immediate help, document the behavior for `-h -z`, `-n -h`, `-- -h` and no operands. Test the documented behavior; ensure help never performs the operation. |
| F. Robust failure tests | Add tests for grouped flags, `-n=2`, `-n --`, empty operands, `-- --`, a leading dash, invalid count/label, a linked file and a missing file. Explain which validation phase rejects each. |

Graduated hints: use the optstring to express required values; handle both error markers with `case`; copy option values before the next parse; reset `OPTIND` for a new scan; remove parsed words with `shift`; preserve operand boundaries; validate the semantic contract; use fixed commands and explicit failure checks. If a tool is unavailable, do the paper trace first and leave the live test pending. Do not substitute AI-generated code for independent reasoning: be prepared to explain every line and defend the failure tests without assistance.

## 15. Knowledge checks and guided reasoning

Attempt these questions before looking back at the relevant section. They assess understanding rather than memorization.

1. Why does `getopts ':vn:' opt` contain two colons? What does `opt` receive for `-v`?
2. Why can an invalid option produce a `getopts` status of 0? What must the script do with `opt=?`?
3. If `OPTIND` is 6 after parsing a seven-argument list, how many arguments must be shifted, and how many remain?
4. Why does `-n -h` not necessarily request help?
5. Why is `-n ''` different from a missing `-n` argument?
6. Why doesn't quoting `'-note.txt'` prevent option parsing? What does `--` do?
7. Why does `getopts` not remove an option argument automatically? Why is resetting the index inside a loop unsafe?
8. What happens to parser state inside command substitution? How can a Bash function keep independent parsing state?
9. How would you distinguish invalid input, unavailable authorized file, and a failed operational read in your caller?
10. Why is `head -n "$count" -- "$path"` insufficient if you haven't validated `$count` and `$path`?
11. When is a portable `getopts` interface more maintainable than an external parser? When would you choose a higher-level language?
12. How would you demonstrate that `-h` produces no operation side effect rather than relying on a successful status?

Worked reasoning (not the independent exercise solutions): in question 3 the parsed prefix occupies indices 1 through 5, so `shift "$((6-1))"` removes five and leaves two. In question 4 the required option-argument takes precedence over recognizing the next token as a new option. In question 9 the status and diagnostic carry distinct meanings; a caller must not rely on the mere presence of a message. In question 12 compare the file state before and after help, verify expected stdout/stderr and test help in a directory without the optional fixture; an explanation alone is not evidence of execution.

## 16. Evidence, cleanup and mastery gate

Record a sanitized evidence table with test ID, invocation (synthetic only), expected output, expected diagnostic, expected status, observed output/status, interpretation and any corrective action. Record Bash version and relevant utility implementation, lab type and limitations. Keep source code and test outputs private or share only synthetic material. Do not claim guided or independent practical mastery based only on reading this file. A source-verified expected result is not an observed result in your environment.

Before cleanup, inspect and confirm the original lab root, ownership and known file inventory. The commands below are for the guided fixture only. They change permissions on `input/blocked.txt` (owned synthetic file), remove explicitly named synthetic files and links, then remove empty directories. They never recursively delete or use wildcards. If any file is missing unexpectedly, replaced, or not owned by the lab, stop and inspect. If you added independent exercise files, handle them separately after checking their paths; `rmdir` refusing a nonempty directory is a safe stop, not a reason to use `rm -rf`. Do not paste the cleanup block if you skipped setup or changed directory.

```bash
# Manually confirm the printed physical directory equals the original lab root first.
pwd -P
[ "$(pwd -P)" = "$lab" ] && [ -d input ] && [ ! -L input ] && \
  [ -d output ] && [ ! -L output ] && [ -f input/blocked.txt ] && \
  [ ! -L input/blocked.txt ] || exit 1
chmod u+r -- input/blocked.txt || exit 1
printf 'blocked\n' | cmp -s - input/blocked.txt; printf 'blocked unchanged=%s\n' "$?"
```

Stop if the comparison is nonzero; preserve evidence and investigate. After confirming exact synthetic paths and no modifications by other writers, remove only the fixtures and known generated scripts/test outputs. The command does not follow the synthetic symlink to delete its target. You can retain your sanitized observations outside the lab before removal. Use no `sudo` or force flags.

```bash
rm -- input/sample.txt 'input/with space.txt' input/-note.txt input/blocked.txt input/link.txt \
  output/options.sh output/preview.sh output/actual.txt output/actual.err \
  output/expected.txt output/expected.err output/rejected.txt output/rejected.err && \
  rmdir -- input output && cd -- "$HOME" && rmdir -- "$lab"
```

Only if the entire chain succeeds is the guided workspace removed. The final `rmdir` must target the exact previously created directory. If a failure interrupts cleanup, inspect the remaining names and remove only individually verified synthetic resources; do not rerun indiscriminately. Once done, exit the dedicated shell normally. The earlier terminal recovery lesson applies if a session is unexpectedly interrupted; none of these examples intentionally corrupts terminal settings.

Suggested lesson-level mastery gate (a learning aid, not a replacement for the module's formal assessment):

- Explain `getopts`'s state transitions and error reporting without confusing a parser success with CLI success.
- Predict `OPTIND` at scan completion for separate, grouped, missing-value and delimiter cases; preserve all operands correctly.
- Independently write a short-option script that handles defaults, required values, unsupported flags, missing values, empty and invalid values, and operand count.
- Implement and test a documented help policy that performs no operation, and use separate stdout/stderr and exact statuses.
- Demonstrate rejection before any unauthorized read/write and preserve original fixture bytes. Explain the limitations of prechecks and the private lab assumption.
- Explain portable versus Bash-specific constructs, and show why complex interfaces warrant a different tool.
- Complete the independent tasks, at least one deliberate failure correction and a clean retest; record pending checks honestly. Resolve knowledge or safety gaps before advancing.

## 17. Curriculum handoff

This is the final theoretical lesson in SC07. It integrates the previous seven lessons and prepares the interface for more reliable scripting. The later [Lab 06](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) combines arguments, conditions, loops, functions, arrays and option handling; [Project 02](../Projects/02-interactive-dataset-file-organizer-with-safe-bash.md) and [Project 03](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) reuse validated CLI contracts and failure reporting. The [module assessment](../mastery-assessment.md) evaluates independent use, not simply completion of these guided steps.

Next study [38 — Bash set options, pipefail and error handling](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md). In that lesson, reason about how shell options affect conditionals, loops and failure propagation. Keep the explicit checks from this lesson: stricter shell settings do not replace a documented, validated interface. Follow [39 — traps and cleanup](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md), [40 — debugging](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md), [41 — safe scripting](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md) and [42 — portability](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md) in the original order. Do not prematurely start production automation before demonstrating the safety and error-handling gates.
