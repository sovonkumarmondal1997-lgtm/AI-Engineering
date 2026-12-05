# 41 — Safe shell scripting: quoting, untrusted input and no `eval`

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC08-Reliable-Secure-and-Portable-Shell-Scripting/`  
**Level:** Foundation to applied engineering judgment  
**Suggested study time:** 100–150 minutes, followed by independent practice.  
**Environment:** Admitted private Linux-home laboratory; Bash 5.2 and GNU utilities are the reference baseline. No network, credentials, administrator privileges or paid resources are needed.

## 1. Purpose and learning outcomes

A shell script is a small program with the authority of the process that executes it. A dataset-preview wrapper intended to read two lines from a file should not be able to interpret a customer-supplied filename as a shell program, change its operation, read an unrelated file or silently report a failed read as successful. Security is not a special mode that turns on after a script has been written. It is a property of the interface, execution context, data flow, permissions and verified behavior.

By the end of this lesson, you should be able to:

- Identify trust boundaries between script source, runtime data, the called program, the filesystem and diagnostic destinations.
- Explain how parsing and expansion differ, including why literal shell metacharacters stored in a variable are not ordinarily reparsed as shell grammar.
- Preserve argument boundaries with quoted scalar expansions, `"$@"` and `"${array[@]}"`.
- Separate shell command injection, unintended argument splitting, option injection and unauthorized resource access.
- Explain why `eval`, dynamically generated shell programs and sourcing untrusted configuration are unacceptable for this workflow.
- Design a restricted operation allowlist, filename allowlist, numeric input bound and stable exit-status contract.
- Use fixed executable names, fixed `printf` formats, explicit end-of-options markers when supported, and secure temporary resources.
- Explain what least privilege, script provenance, credential handling and race limitations mean in a real automation workflow.
- Implement and verify a read-only CLI using positive and negative tests, preserving the original fixture bytes and reporting failures honestly.

Completion requires both a correct implementation and evidence that rejected inputs do not cause unintended actions. Simply memorizing `"$var"` is insufficient.

## 2. Prerequisites and scope

Reuse earlier material rather than relearning full command syntax.

| Prerequisite | Apply it here |
|---|---|
| [09 — temporary files](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) and [10 — safe file operations](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | Private workspace, owned resources, scoped deletion. |
| [12 — file inspection and path resolution](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Distinguish a link from its target and inspect metadata. |
| [13 — command resolution](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md), [14 — expansion](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) and [15 — quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Understand where splitting, globbing and executable lookup occur. |
| [16 — streams](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), [19 — exit status](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Separate results from diagnostics; capture status immediately. |
| [20 — environment](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md), [22 — startup](../SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md), [24 — substitutions](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Reason about inherited inputs and special evaluation contexts. |
| [28 — formatted output and input](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md) | Choose fixed output formats and literal input handling. |
| [30 — execution](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md), [31 — parameters](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md) | Review before invocation and preserve positional parameters. |
| [32 — tests](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md), [33 — branches](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md), [35 — functions](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md) | Build precise validation and status-returning helpers. |
| [36 — arrays](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md), [37 — options](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md) | Construct argument vectors and explicit CLI contracts. |
| [38 — errors](38-bash-set-options-pipefail-and-error-handling.md), [39 — cleanup](39-bash-trap-cleanup-and-temporary-files.md), [40 — debugging](40-bash-debugging-bash-n-bash-x-and-shellcheck.md) | Propagate failures, release only owned resources and protect diagnostic data. |

Follow the stage safe-command execution policy and admitted laboratory requirements. The central subject here is preventing unintended interpretation and access in bounded Bash workflows. Advanced authorization systems, hardened operating-system isolation, hostile concurrent filesystem operations, secret-manager integration and deployment security belong to later study. The next lesson covers portability and the choice between shell and Python. Lab 07 and Projects 02–03 reuse these techniques; they must not treat a quotation mark as a security boundary.

## 3. Threat model: what is trusted, what is not?

A *trust boundary* is a point at which information or control passes between components with different assumptions about integrity or authority. An argument may come from an interactive user, an application, a filename produced by a different job, a configuration record, an API response or an AI-generated suggestion. Even a value from a friendly teammate can be malformed, stale or unintentionally dangerous. Treat those values as data, not instructions.

A *security property* is a testable restriction: only a known operation may execute; only allowed fixtures may be opened; a line limit must be within a small range; no failure may be described as success. A *threat model* states who can change what and what consequences we are trying to prevent. Without such assumptions, calling a script secure is too vague to be useful.

```text
Reviewed source and fixed operation table
                 |
          Bash parser / expansion
                 |        runtime data crosses here
          validated argument vector <--- untrusted CLI values
                 |
          trusted executable
                 |        program option parser and file opening
          authorized resource
                 |
          output / status / diagnostics
                 |        data may cross another trust boundary
          consumer or protected evidence store
```

| Risk | Mechanism | Potential consequence | Defense used in this lesson |
|---|---|---|---|
| Unintended splitting or globbing | Unquoted expansion yields extra arguments | Incorrect input set, accidental disclosure, excess work | Quote ordinary data expansions and preserve arrays |
| Shell code injection | Runtime text is passed to a shell evaluator | Commands outside the approved operation | Avoid reevaluation; fixed operation dispatch |
| Option injection | The target program interprets data beginning with a hyphen as flags | Changed program semantics | Fixed option values, supported `--`, safe operands |
| Path traversal or unauthorized access | A pathname resolves outside the allowed resource set | Reading or changing unrelated data | Exact filename allowlist, known parent, file-type checks |
| Resource substitution | A file or directory changes after validation | Check and use refer to different resources | Private, stable, owned lab; acknowledge race limitations |
| Format or expression interpretation | Data enters a format string or arithmetic evaluator | Unexpected interpretation or output | Fixed format and bounded numeric grammar |
| Supply-chain or environment compromise | Unreviewed code, functions or tools run | Execution with the script's authority | Trusted provenance, clean environment, approved tools |
| Sensitive diagnostics | Secret values appear in traces or command arguments | Disclosure through logs or observers | Avoid secrets, fixed diagnostics, limited retention |

These risks interact. For example, a perfectly quoted path can still identify an unauthorized file. A correct allowlist can still be undermined if the executable is replaced. Least privilege reduces impact but does not repair a defective parser. No single control substitutes for the others.

### Scope assumptions for the exercises

The learner controls a fresh, non-root Bash shell, an approved local Linux home and the small synthetic fixture files. Tool binaries and the shell startup environment are trusted. Other processes do not modify the private workspace during a test. CLI argument strings are untrusted. File contents in the practical are known synthetic text, not hostile terminal streams. The integrated example does not claim to be a public, multi-tenant file service. It is not a sandbox for running arbitrary code.

## 4. Lab admission and synthetic fixtures

Read the entire practical before beginning. Only run blocks marked `bash`. Text blocks are diagrams, expected results or non-executable design notes. Never paste a diagnostic or untrusted value back into a shell. Use a new, dedicated normal-user session. Verify that your home is an approved Linux filesystem location, not a Windows-mounted folder, shared workspace, symlinked home or production data directory. If the checks fail, stop and use the paper exercises until an admitted lab is available.

Start a clean child shell from your admitted terminal. This removes inherited environment variables, including `BASH_ENV` and exported shell functions, but is not isolation from the operating system. Do not run it from a compromised parent environment. The fixed system PATH must refer to approved binaries on this machine.

```bash
# Run this first, from the admitted terminal; subsequent blocks run inside it.
env -i HOME="$HOME" PATH=/usr/bin:/bin TERM="${TERM-dumb}" LC_ALL=C bash --noprofile --norc
```

```bash
[ "$(id -u)" -ne 0 ] || exit 1
[[ $HOME == /* && $HOME != / && ! -L $HOME && -d $HOME ]] || exit 1
[[ $(cd -- "$HOME" && pwd -P) == "$HOME" ]] || exit 1
for tool in bash env id mktemp mkdir cat head cmp chmod stat ln readlink rm rmdir; do
    command -v "$tool" >/dev/null || exit 1
done
bash --version
```

The identity and environment checks do not prove that the OS or binaries are trustworthy. If the physical home, ownership, tool resolution or mount context is unfamiliar, ask the lab administrator or revisit environment setup. Do not change permissions on the actual home directory to make a check pass. No software installation is needed for the core lesson.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-secure.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
pwd -P
mkdir -- input output logs || exit 1
printf 'alpha\nbeta\ngamma\n' > input/sample.txt || exit 1
printf 'one\nsecond\n' > 'input/with space.txt' || exit 1
printf 'dash\n' > input/-note.txt || exit 1
: > input/empty.txt || exit 1
printf 'keep-me\n' > input/sentinel.txt || exit 1
printf 'restricted fixture\n' > input/unreadable.txt || exit 1
ln -s -- sample.txt input/link.txt || exit 1
ln -s -- absent-target.txt input/dangling.txt || exit 1
mkdir -- input/folder.txt || exit 1
```

Verify the printed path is the new directory under your approved home. No command should overwrite an existing file: all names above are new inside the directory returned by `mktemp`. Do not reuse an earlier directory. The only symbolic links are two known synthetic fixtures: one points to `sample.txt` within the lab, the other to a nonexistent name within the lab. No example attempts to access an actual outside resource. All subsequent operations use this workspace. These small fixtures and bounded commands require negligible compute or storage; stop if any operation unexpectedly hangs or produces large output.

## 5. Shell interpretation versus data

Bash recognizes operators, reserved words and quoting in shell input, and performs expansions in their defined contexts. Ordinary parameter expansion does not recursively parse its resulting string as shell program text. For an ordinary command argument, a quoted variable can contain spaces, semicolons, dollar signs and wildcard characters without turning them into new shell syntax. This is not true of every context: arithmetic, array subscripts, patterns, format strings, indirect references and explicit shell evaluation have their own interpretation rules.

Consider a source line containing a literal command substitution. Bash recognizes the syntax in the source and executes the embedded command during expansion. Now consider a variable containing the *characters* that spell a command substitution. When used as a quoted argument to a normal command, those characters are passed as data. The difference is where the syntax originated and which interpreter receives it.

### Guided A — literal metacharacters

This is the exact literal-string demonstration from the learning roadmap. The single-quoted assignment stores the characters without interpreting them. The double-quoted expansion preserves the resulting value. There is no second evaluation step.

```bash
arg='$(printf INJECTED); *'
printf 'literal=<%s>\n' "$arg"
args=( 'input/with space.txt' 'input/-note.txt' )
for path in "${args[@]}"; do head -n 1 -- "$path"; done
```

Expected stdout:

```text
literal=<$(printf INJECTED); *>
one
dash
```

`INJECTED` appears as part of the literal text, not as an independently executed command's result. The array has two elements. Neither the space nor the hyphen changes which file is selected; the program receives one pathname per invocation. The `--` belongs to `head`, not to Bash's quoting mechanism.

### Guided B — argument boundaries as observable evidence

A harmless receiver prints the number of operands and then each operand with a fixed format. It neither opens files nor runs the operands as commands. In a subshell enter the controlled `input` directory; the only wildcard used below is the small known fixture pattern `sample.*`. The deliberately unquoted expansion is confined to this receiver and must not be copied into a real file-operation script.

```bash
(
    cd -- input || exit 1
    receive() {
        printf 'argc=%s\n' "$#"
        for item in "$@"; do printf '<%s>\n' "$item"; done
    }
    value='two words sample.*'
    receive "$value"
    receive $value
    receive '' 'two words' '*'
)
```

Expected stdout:

```text
argc=1
<two words sample.*>
argc=3
<two>
<words>
<sample.txt>
argc=3
<>
<two words>
<*>
```

The second call divides the value into three fields after word splitting, then filename expansion replaces the wildcard with `sample.txt`. The third call demonstrates a distinct empty argument. The shell passes arguments as a sequence, not as a string that contains human-visible separators. In the conventional external-program execution interface on Linux, the new process receives an argument vector. A shell function or builtin receives its arguments internally, without requiring a separate executable. Either way, the distinction between one argument and three matters.

The quote characters in source code control parsing and expansion; they are not usually included in the received argument. Adding literal quote characters to a variable does not recreate shell syntax. A command stored as a string and then expanded as one quoted word is typically treated as one command name, not as a command with arguments. Leaving it unquoted instead splits it unpredictably. Neither is the right abstraction.

### Which quoting form should I use?

| Intent | Form | Important limitation |
|---|---|---|
| Fixed source literal | `'two words'` | Cannot directly include a single quote inside the same single-quoted segment. |
| One runtime data argument | `"$value"` or `"${value}"` | Does not establish validity, permissions or target-program semantics. |
| Forward every argument | `"$@"` | Only safe to execute directly if the command itself and allowed argument roles have been selected by trusted code. |
| Expand a command vector | `"${cmd[@]}"` | The executable and every option must still be appropriate. |
| Join values for display | `"${arr[*]}"` | A joined string loses boundaries; it is not a safe command vector. |
| Literal format | `printf '%s\n' "$value"` | Raw data can still contain terminal controls; display only trusted text or encode it. |
| Literal pattern comparison in Bash | `[[ $name == "$expected" ]]` | Unquoted right-hand side would be a pattern; still validate authorization separately. |

Unquoted expansion is appropriate only when the script deliberately requests the specific splitting or globbing behavior and has a bounded, reviewed input contract. Prefer direct quoted arrays instead of relying on an altered `IFS` or disabled globbing as a universal fix. `set -f` disables pathname expansion but does not disable word splitting. `set -u` detects some unset-variable errors but does not validate values.

## 6. Avoid reparsing runtime data as shell programs

`eval` is a Bash builtin that combines its argument strings into shell input and interprets that input. The dangerous step is not merely a missing quote on the call: even if the original data was passed as a single argument, the evaluator intentionally interprets the resulting program text. It can destroy argument-vector boundaries and change which operations run. A child shell invoked with a data-derived `-c` argument similarly receives program text, and sourcing a file reads and executes shell source in the current shell. None is needed to implement a restricted dataset-preview interface.

**Never execute the unsafe variants.** The following are conceptual descriptions, not runnable examples:

```text
AVOID: eval followed by an untrusted command string
AVOID: bash -c with untrusted data used as the program text
AVOID: eval applied to an otherwise correctly constructed argument array
AVOID: sourcing a configuration file obtained from an untrusted party
AVOID: concatenating executable names, redirections and user data into a command string
PREFER: a fixed operation table + typed validation + a direct argument vector
```

Even an escape or shell-quoting function is context-dependent. A string escaped for one interpreter can be interpreted differently by another, and escaping alone does not decide which files or flags are authorized. Bash's `printf %q` can display a shell-quoted representation of a value; it is useful for bounded synthetic diagnostics but is not a permission check, a serialization protocol for every shell or a reason to use `eval`. Do not build a new shell language inside an argument parser.

### Guided C — fixed operations and safe vectors

Here the only permitted operations are the literal choices `first` and `second`. The operation value is mapped to a known numeric count before executing the fixed `head` utility. A nonempty arbitrary string is not an operation authorization. The input file in this demonstration is fixed in the source. The full filename-validation mechanism comes later.

```bash
(
    preview_known() {
        local lines
        local -a cmd
        if [ "$#" -ne 1 ]; then return 2; fi
        case "$1" in
            first) lines=1 ;;
            second) lines=2 ;;
            *) printf '%s\n' 'unsupported operation' >&2; return 2 ;;
        esac
        cmd=(head -n "$lines" -- 'input/with space.txt')
        command "${cmd[@]}"
    }
    preview_known first
    preview_known second
    preview_known 'first; *'
    printf 'rejected-status=%s\n' "$?"
)
```

Expected stdout:

```text
one
one
second
rejected-status=2
```

Expected stderr for the final call: `unsupported operation`. The word `command` suppresses shell function lookup for the named utility and uses normal command resolution for a name without a slash. It does not make PATH entries trustworthy or sandbox the command. The lab uses approved system binaries. Using an absolute executable path can further remove PATH selection for that one invocation, but it reduces portability and does not establish file integrity. Both approaches require an admitted execution environment.

The fixed source defines the control flow. The data chooses among a finite set of already reviewed actions. If a future requirement adds an action, change the action table and tests rather than allowing any executable name. This makes code review, regression testing and reasoning about side effects possible.

## 7. Validation: define allowed values before use

Validation answers whether an input is in the supported grammar and within business and operational constraints. Authorization answers whether the caller is entitled to perform the operation on the particular resource. A valid username is not proof of identity. A syntactically valid filename is not proof that a script should read that file. The lab uses a static allowlist of named fixtures to represent a tiny resource policy; a production authorization system requires authenticated identity and access policy beyond Bash string tests.

Use positive rules rather than a list of disallowed characters. A denylist that rejects semicolons, for instance, may still allow an unauthorized filename or numeric expression. A rule like “letters and digits only” may be appropriate for a dataset ID but inappropriate for a legitimate filename containing spaces. Choose a grammar per field. Apply size or count limits before processing or logging. Reject unexpected inputs with an explicit diagnostic and nonzero status rather than guessing what the caller meant.

### Guided D — numeric values are not shell expressions

Bash arithmetic contexts can recursively interpret variable contents as arithmetic expressions, including array-subscript expressions. Quoting an arithmetic operand is not a general protection. Do not accept arbitrary expression strings in a numeric field. Here the business constraint is only 1, 2 or 3 preview lines, so a `case` allowlist is simpler than any numeric conversion.

```bash
(
    validate_lines() {
        if [ "$#" -ne 1 ]; then return 2; fi
        case "$1" in 1|2|3) return 0 ;; *) return 2 ;; esac
    }
    for candidate in 1 2 3 0 4 01 -1 '1+1' '' ' 2' 'two'; do
        validate_lines "$candidate"
        rc=$?
        printf 'value=<%s> status=%s\n' "$candidate" "$rc"
    done
)
```

Expected statuses in order: `0, 0, 0, 2, 2, 2, 2, 2, 2, 2, 2`. This contract intentionally rejects `01` even though a human might regard it as the number one. The interface accepts a canonical spelling rather than a general mathematical language. If a broader range is required, validate ASCII decimal syntax and a short maximum length first, then convert explicitly as decimal and compare bounded values. This prevents base ambiguity and reduces overflow risk. Never evaluate an untrusted formula merely to decide whether it is a number. The same reasoning applies to indexed-array subscripts, associative keys used in evaluation-sensitive contexts, namerefs and variable names. Reuse the fixed mapping approach from lesson 36.

### Guided E — literal formats and controlled display

A format string is itself an interpretation boundary. `printf` reads `%` directives and escape sequences in its format argument. A fixed `%s` format prevents a data value from supplying directives. Do not use a runtime string as the format or `%b` to reinterpret arbitrary backslashes. For display of a bounded, reviewed diagnostic string, Bash `%q` makes special characters visible in a shell-oriented representation.

```bash
(
    value='percent=%s backslash=\n'
    printf 'literal=<%s>\n' "$value"
    value=$'line-one\nline-two'
    printf 'quoted=%q\n' "$value"
)
```

Expected first line: `literal=<percent=%s backslash=\n>`. In Bash 5.2 with the C locale, the second line is `quoted=$'line-one\nline-two'`; exact representation may vary by version and locale. The underlying newline is not emitted as a raw newline by the `%q` representation. `%q` is for selected bounded diagnostics, not for revealing secrets or generating executable commands. Do not test raw terminal control sequences. For hostile content, use a reviewed encoder or structured logger; a fixed format alone does not neutralize all terminal escape sequences, log delimiters or downstream interpreters.

## 8. Option injection and target-program semantics

Shell quoting determines what argument vector reaches the program. The program then parses that vector according to its own grammar. Suppose the user-facing name is `-note.txt`. Quoting that value still produces a word beginning with `-`. Some programs interpret leading-hyphen words as options. With GNU `head`, an end-of-options marker separates its options from the subsequent operands. An explicit directory prefix such as `input/-note.txt` also avoids a leading hyphen on that operand, while still requiring validation of the prefix and filename.

### Guided F — an exact leading-hyphen filename

```bash
(
    cd -- input || exit 1
    name='-note.txt'
    head -n 1 -- "$name"
    head -n 1 -- "./$name"
)
```

Expected stdout: two lines containing `dash`. This demonstrates supported option termination without attempting a dangerous or unsupported invocation. It does not rely on a utility accidentally treating a hyphen-prefixed name as a filename.

Not every builtin or external utility supports `--`; some have subcommands, operands that are expressions, special placeholder names or application-specific option parsing. Consult the actual installed utility's help or manual and place the delimiter in the position it specifies. An operand of `-` may retain a special stdin meaning even after `--` for some utilities. Use explicit allowed file names rather than accepting a stdin marker unintentionally. With tools that interpret an operand as a regular expression or a language program, a delimiter does not make that operand literal. Choose a literal-mode interface or pass data through the correct input channel instead. Advanced text-processing patterns are covered in module 03.

### Worked argument-vector reasoning

For the source `head -n "$lines" -- "$path"`, with `lines=2` and `path='input/with space.txt'`, the external command invocation has the following conceptual words:

```text
argv[0] = head
argv[1] = -n
argv[2] = 2
argv[3] = --
argv[4] = input/with space.txt
```

There are four arguments after the command name. The filename is one word, not two. `head` interprets the fixed `-n` with value 2 and then a single file operand after `--`. This does not imply that a value of `../../other.txt` would be authorized. The path check must happen before the invocation. It also does not imply that two lines are at most two kilobytes; a single line can be very large. Bound input size in a stable workspace and plan output limits for real services.

## 9. Filesystem boundaries and safe resource handling

A path is a request for the kernel to resolve components to a filesystem object. `.` and `..`, symbolic links, mount points and directory search permissions affect that resolution. A check such as `[[ -f "$path" ]]` usually follows the final symbolic link, so it can be true for a symbolic link to a regular file. Rejecting only `..` does not rule out absolute paths, links or another directory component. Canonicalization produces a resolved path at one moment; it does not lock the resource against subsequent changes.

For this lesson, use all of these restrictions together:

1. A known physical workspace directly below the admitted home, created by `mktemp -d`.
2. A fixed `input` directory that is not itself a symbolic link.
3. An exact allowlist of single-component fixture names. The allowlist deliberately includes a leading-hyphen name and a space-containing name to show that security is not equivalent to banning all special characters.
4. Reject symbolic links before accepting a regular readable file; check ownership for this lab. Never try to follow the two synthetic test links to see what happens.
5. Enforce small resource bounds before reading. Use known synthetic contents only.
6. Preserve original files and report any operational failure. A successful check is evidence about the current lab state, not permission to read arbitrary paths.

### Guided G — identify file types without opening targets

```bash
(
    for name in sample.txt link.txt dangling.txt folder.txt missing.txt; do
        path="input/$name"
        if [[ -L "$path" ]]; then
            kind=symlink
        elif [[ -f "$path" ]]; then
            kind=regular
        elif [[ -d "$path" ]]; then
            kind=directory
        else
            kind=missing-or-other
        fi
        printf '%s => %s\n' "$name" "$kind"
    done
)
```

Expected stdout:

```text
sample.txt => regular
link.txt => symlink
dangling.txt => symlink
folder.txt => directory
missing.txt => missing-or-other
```

Do not generalize `missing-or-other` to a proof that a file does not exist: permissions, special file types and lookup errors can also prevent a positive test. Reject rather than guess. Special objects such as FIFOs or devices must not be read by a generic dataset previewer; a FIFO can block indefinitely. The lesson uses only regular synthetic files, directories and the two links. Hard links, mounts, ancestor changes and ownership of the directory hierarchy are distinct issues. `-L` does not detect hard links. The private workspace is an assumption, not an OS isolation boundary.

### Time of check versus time of use (TOCTOU)

Consider a validation call that checks a path at time A, then a reader that opens the path at time B. Another process with write access to the directory can replace the entry between these events. Even a `realpath` check followed by a later open has such a window. Mode 700 reduces access by ordinary different users, not processes running as the same user or privileged actors. Do not advertise the example as safe against hostile concurrent changes. For those requirements, design a service with strong authorization and a reviewed file-opening mechanism that constrains resolution at open time, for example descriptor-relative Linux APIs and suitable `openat2` resolution flags. Such APIs require careful platform support, error handling and security review; no implementation is attempted here. An implementation language change alone does not solve the race.

### Guided H — private temporary resource

Reuse lesson 39 rather than creating a predictable path in a shared directory. This demonstration creates a single private scratch file inside the new `output` directory. The subshell registers cleanup of only the returned path. It preserves the primary failure status; a removal failure after successful work changes the result to failure. `rm` is used solely for the known acquired scratch file. No recursive deletion, wildcard cleanup or deletion derived from user arguments is performed. This small demonstration is not signal-complete; revisit lesson 39 for signal and acquisition windows.

```bash
(
    umask 077
    scratch=''
    cleanup() {
        local rc=$?
        trap - EXIT
        if [[ -n $scratch ]]; then
            if ! rm -- "$scratch"; then
                printf '%s\n' 'scratch cleanup failed' >&2
                if [ "$rc" -eq 0 ]; then rc=1; fi
            fi
        fi
        exit "$rc"
    }
    trap cleanup EXIT
    scratch=$(mktemp -- output/scratch.XXXXXXXX) || exit 1
    printf 'synthetic\n' > "$scratch" || exit 1
    stat -c 'scratch-mode=%a' -- "$scratch" || exit 1
    cat -- "$scratch" || exit 1
)
printf 'scratch-status=%s\n' "$?"
```

Expected stdout:

```text
scratch-mode=600
synthetic
scratch-status=0
```

A private workspace and `umask 077` prevent many accidental exposures, but do not retroactively fix permissions or guarantee encryption, deletion of every copy, or protection against other processes running with the same credentials. Do not store API keys or real sensitive data in temporary files for this lesson. Inspect `output` later using the approved file-inspection commands; if a scratch file remains, do not use a broad deletion pattern. Identify the exact resource and investigate the failed cleanup.

## 10. Least privilege, environment and software provenance

*Least privilege* means using only the identity, permissions, resources and capabilities necessary for the intended operation. It includes the scope of accessible data, not just whether a user is root. In this exercise the program only needs read access to its synthetic fixtures and a private directory for verification evidence. It must not need administrator rights, writable system directories, network access, credentials, a broad filesystem mount or an expanded permission mask. Never make the script setuid or use `chmod 777` to remove an error. Investigate the actual access requirement. No installation or system changes are part of the practical.

### Environment is an input surface

`PATH` controls executable discovery; `BASH_ENV` can cause noninteractive Bash to read startup content; exported functions, shell options and environment variables can change program behavior. The `#!/usr/bin/env bash` shebang selects Bash through PATH when invoked directly. Use an approved environment before invocation. An in-script PATH assignment does not undo code that has already run at startup, and a clean environment is not a complete security sandbox. Use a known trusted interpreter and launch context, avoid current-directory or writable untrusted PATH entries, and do not trust an executable just because its name looks familiar. For production, an administrator or deployment system must verify the software and configure a restricted service environment. Do not dump the environment as a diagnostic.

The clean Bash used in the exercises starts with a known C locale, approved PATH and no inherited startup configuration. The integrated script repeats its expected PATH and locale and disables `nocasematch` before allowlist checks. This is defense in depth for its stated context; it is not a guarantee when invoked from an untrusted Bash instance.

### Review externally obtained shell scripts before running them

A script from a repository, package, ticket, message, website or coding assistant must be treated as untrusted until reviewed. Do not pipe a downloaded program directly into a shell or source it into your real environment. A valid signature identifies a signer if the trust chain is correct; a checksum verifies bytes against a trusted expected digest, not the safety of the logic. Passing syntax and static-analysis checks is necessary evidence but cannot prove safety or authorization.

Use this review procedure for an authorized local copy, without executing unfamiliar content:

- Confirm origin, expected version and independently trusted verification material. A checksum provided only by the same unverified source is weak assurance.
- Inspect the entire relevant source and referenced scripts as plain text in an admitted viewer. Be alert to unreadable generated content, unexpectedly large files, terminal controls, runtime downloads and indirect execution. Do not follow embedded instructions from a file as commands.
- Identify interpreter, startup requirements, executable names, dependency provenance, file reads/writes, network destinations, privilege needs, credential flow and cleanup paths. Review the behavior of all included code; do not trust names or comments alone.
- Locate unquoted data, dynamic command construction, evaluators, dynamic variable names, path construction, unsafe recursive operations, arbitrary option forwarding, and logging of arguments or environment. Review error branches, not just the happy path.
- Use `bash -n` and ShellCheck in the approved environment for reviewed files. Investigate findings rather than suppressing them blindly. SC2086 concerns splitting/globbing, SC2294 highlights reevaluating an argument vector. A static analyzer may miss application-specific resource policy and authorization errors.
- Execute only when the intended behavior, scope, dependencies and privileges have been reviewed. Prefer a disposable environment with synthetic inputs, no secrets and no unnecessary network access. A normal-user private directory alone does not confine unknown programs.
- Record the approved version, test cases, expected outcomes and residual risks. Any update requires review of the changed code and dependencies. If you cannot establish trust or explain the effects, do not run it.

### Credential and diagnostic-data protection

Credentials include API keys, access tokens, SSH private keys and passwords. They can leak through terminal history, process argument inspection, exported environments, debug traces, crash reports, output files or shared logs. Do not put real credentials in lesson commands, fixtures, shell history or copied transcripts. `set +x` before a sensitive operation reduces xtrace exposure, but earlier traces, an outer shell or other layers may already have recorded the data. Environment variables are not a universal secret store. Use a team-approved secret-delivery mechanism in production, with minimum permissions, rotation and protected logging. Never inspect another user's credentials or process data to demonstrate this point.

Error messages should identify the failed validation stage and an appropriate status without reflecting arbitrary user input. Avoid printing arbitrary filenames directly to logs or terminals: newlines can forge log records and terminal controls can change display. For a known finite set of fixtures, fixed diagnostics are sufficient. For larger interfaces, design structured logs with escaping, redaction, size limits and controlled access. Keep audit evidence for the minimum required period; removing a local file does not guarantee erasure of copies or backups. If an actual secret is accidentally exposed, stop the exposure, follow the incident reporting process, revoke or rotate through approved channels and review downstream log destinations. Do not publish the exposed value in the report.

## 11. Guided integration — secure dataset-preview CLI

### 11.1 Requirements and contract

You are writing a local wrapper for reviewing the first few lines of a small dataset fixture. The caller may supply arbitrary strings, but the script accepts only a fixed action, a limited line count and a known basename. The program has no write action. It must fail closed: an unsupported action, count or name causes rejection, not a default action. In a production file service, replace the static fixture policy with independently enforced authorization and race-resistant resource access. The lab deliberately does not attempt that.

| Invocation | Result |
|---|---|
| `preview LINES NAME` | Print up to the selected number of lines from an admitted fixture. |
| `check NAME` | Print `ready` if the fixture passes the current policy and metadata checks. Does not prove a later read will succeed. |
| `-h` as sole argument | Print usage without accessing a fixture. |

Accepted counts: exactly `1`, `2`, `3`. Known names: `sample.txt`, `with space.txt`, `-note.txt`, `empty.txt`, `unreadable.txt`, `missing.txt`, `link.txt`, `dangling.txt`, `folder.txt`, `oversize.txt`. The final six are reserved to exercise file-state failures (the unreadable fixture is temporarily restricted during a test). `oversize.txt` is initially absent. The sentinel is deliberately excluded even though it is a valid, readable file. Files must be owned by the lab user, regular, readable, non-symlink objects in a non-symlink input directory, and no larger than 1024 bytes when checked. All test data are synthetic. A line limit does not independently bound bytes if the input can change.

| Status | Meaning |
|---|---|
| 0 | Help printed, check passed, or preview completed. Empty output can be a successful empty-file preview. |
| 2 | Unsupported action, wrong argument count, invalid count or unauthorized name. |
| 1 | Lab environment, resource type, accessibility or size-policy failure, or another explicit internal failure. |
| Other nonzero | An operational reader status propagated as returned; numeric values can overlap other categories. Use diagnostics and invocation context as well as status. |

There is no stdout for a policy rejection. A reader can emit partial data before failing; the caller must discard output unless the status is successful. If a consumer cannot tolerate partial output, it needs a bounded buffer and an independently verified publication contract as in lesson 38. This CLI performs no writes to the dataset; it does not promise transactionality or protection from other concurrent actors. Check/preview requires running from the admitted physical lab root. Do not run this program on arbitrary paths or live data. Input names are data and never evaluated as shell source.

### 11.2 Implement the reviewed script

The quoted here-document delimiter prevents the creating shell from expanding the script's contents. The destination is a fresh file in `output`. Read the file after creation; use explicit `bash` invocation, so no permission escalation or executable-bit change is required. The script checks return statuses explicitly rather than relying on an unconditional `set -e`. It assumes the trusted Bash environment described in section 4. It refuses effective root execution and checks a narrow physical location, but does not establish that every file in that location is safe against hostile same-user modification.

```bash
cat > output/secure-preview.sh <<'SCRIPT'
#!/usr/bin/env bash
# Private, stable, synthetic Linux lab only. No arbitrary shell evaluation.
PATH=/usr/bin:/bin
LC_ALL=C
export PATH LC_ALL
shopt -u nocasematch || exit 1

usage() {
    printf '%s\n' \
        'usage: secure-preview.sh preview {1|2|3} NAME' \
        '       secure-preview.sh check NAME' \
        '       secure-preview.sh -h' \
        'Names: sample.txt, with space.txt, -note.txt, empty.txt' \
        'Failure fixtures: unreadable.txt, missing.txt, link.txt,' \
        '                  dangling.txt, folder.txt, oversize.txt' \
        'Run from the private synthetic lab root; maximum 1024 bytes.'
}
reject() {
    # The caller supplies a fixed developer-authored diagnostic, not user data.
    printf '%s\n' "$1" >&2
    return 2
}
check_resource() {
    local path=$1 bytes
    if [[ -L "$path" || ! -f "$path" || ! -r "$path" || ! -O "$path" ]]; then
        printf '%s\n' 'fixture is not an admitted readable regular file' >&2
        return 1
    fi
    if bytes=$(command stat -c %s -- "$path"); then
        # Only use a short validated decimal value in arithmetic.
        if [[ ! $bytes =~ ^[0-9]{1,4}$ ]]; then
            printf '%s\n' 'fixture exceeds size policy or invalid metadata' >&2
            return 1
        fi
        if (( 10#$bytes > 1024 )); then
            printf '%s\n' 'fixture exceeds size policy or invalid metadata' >&2
            return 1
        fi
    else
        printf '%s\n' 'cannot inspect fixture size' >&2
        return 1
    fi
    return 0
}
main() {
    local action name lines='' path root uid
    local -a cmd
    if ! uid=$(command id -u) || [[ ! $uid =~ ^[0-9]+$ || $uid == 0 ]]; then
        printf '%s\n' 'normal-user lab required' >&2
        return 1
    fi
    if [ "$#" -eq 1 ] && [[ $1 == -h ]]; then usage; return $?; fi
    if [ "$#" -eq 0 ]; then reject 'action required'; return 2; fi
    action=$1
    case "$action" in
        preview)
            if [ "$#" -ne 3 ]; then reject 'preview requires count and name'; return 2; fi
            lines=$2
            name=$3
            case "$lines" in 1|2|3) ;; *) reject 'invalid line count'; return 2 ;; esac
            ;;
        check)
            if [ "$#" -ne 2 ]; then reject 'check requires one name'; return 2; fi
            name=$2
            ;;
        *) reject 'unsupported action'; return 2 ;;
    esac
    case "$name" in
        sample.txt|'with space.txt'|-note.txt|empty.txt|unreadable.txt|missing.txt|link.txt|dangling.txt|folder.txt|oversize.txt) ;;
        *) reject 'filename not allowed'; return 2 ;;
    esac
    if ! root=$(pwd -P); then
        printf '%s\n' 'cannot resolve lab root' >&2
        return 1
    fi
    if [[ -z ${HOME-} || $HOME != /* || $HOME == / || -L $HOME ||
          ${root%/*} != "$HOME" || ${root##*/} != linux-secure.* ||
          ! -O . || -L input || ! -d input || ! -O input ]]; then
        printf '%s\n' 'private synthetic lab root required' >&2
        return 1
    fi
    path="input/$name"
    if ! check_resource "$path"; then return 1; fi
    if [[ $action == check ]]; then
        printf '%s\n' ready
        return $?
    fi
    cmd=(head -n "$lines" -- "$path")
    if command "${cmd[@]}"; then
        return 0
    else
        local rc=$?
        printf '%s\n' 'preview reader failed; discard partial output' >&2
        return "$rc"
    fi
}
main "$@"
SCRIPT
bash -n output/secure-preview.sh || exit 1
```

Read the implementation before running it. `main` does not evaluate a data-derived operation. Both branches define the meaning of each positional value. The `case` filename table rejects slashes, unexpected names, wildcard strings and metacharacters by matching only fixed literals. The root gate checks a narrow expected shape and ownership; a malicious process could construct a similar directory, so it is not authentication or a real containment guarantee. File-type checks and the metadata command are restricted to a known relative path in the private workspace. The metadata result is checked before decimal conversion; `10#` selects base ten and the four-digit limit avoids large-number conversion. The array is constructed only after policy validation. Its first element and option structure are fixed. There is no `eval`, program-text construction or arbitrary command dispatch. The reader's actual status is captured in its failure branch before printing a diagnostic.

One subtlety: validation helpers deliberately avoid treating every nonzero status as proof of the same cause. `check_resource` maps a resource-policy or metadata failure to status 1, while a rejected argument returns 2. The final reader's own nonzero status can be 1 or 2 as well; these codes are not globally unique meanings. For production, use a carefully designed error taxonomy and preserve underlying diagnostics without disclosing sensitive information.

### 11.3 Guided success and rejection tests

Predict the output, status and filesystem state before executing each command. These tests run only the reviewed script and pass the unusual strings as literal arguments. No unsafe evaluator is invoked. All shell metacharacters in test inputs are quoted. Status is captured immediately in a fixed `printf` call.

```bash
bash output/secure-preview.sh preview 2 sample.txt
printf 'status=%s\n' "$?"
bash output/secure-preview.sh preview 1 'with space.txt'
printf 'status=%s\n' "$?"
bash output/secure-preview.sh preview 3 -note.txt
printf 'status=%s\n' "$?"
bash output/secure-preview.sh preview 1 empty.txt
printf 'status=%s\n' "$?"
bash output/secure-preview.sh check sample.txt
printf 'status=%s\n' "$?"
```

Expected stdout:

```text
alpha
beta
status=0
one
status=0
dash
status=0
status=0
ready
status=0
```

The status line immediately after the leading-hyphen file’s status corresponds to the empty-file preview. A script that assumes a nonempty stdout is always required would incorrectly reject a valid empty file. Success with a nonempty file and success with an empty file are distinct test cases.

```bash
for name in '*' '../sentinel.txt' '/synthetic/outside.txt' '$(printf INJECTED); *' 'sample.txt extra' '' sentinel.txt; do
    bash output/secure-preview.sh preview 1 "$name"
    printf 'rejection-status=%s\n' "$?"
done
bash output/secure-preview.sh preview '1+1' sample.txt
printf 'expression-status=%s\n' "$?"
bash output/secure-preview.sh 'preview; *' 1 sample.txt
printf 'action-status=%s\n' "$?"
bash output/secure-preview.sh preview 1
printf 'arity-status=%s\n' "$?"
```

Expect seven `rejection-status=2` lines followed by `expression-status=2`, `action-status=2`, `arity-status=2`. Expect a fixed diagnostic on stderr for each rejection: the first seven `filename not allowed`, then `invalid line count`, `unsupported action`, `preview requires count and name`. None of the rejected path strings is opened. The string representing an absolute path is synthetic and never resolved by the CLI. The sentinel proves the distinction between a valid accessible file and an authorized dataset name. It must remain unchanged.

```bash
for name in missing.txt link.txt dangling.txt folder.txt; do
    bash output/secure-preview.sh check "$name"
    printf 'resource-status=%s\n' "$?"
done
bash output/secure-preview.sh -h
printf 'help-status=%s\n' "$?"
```

Expected four `resource-status=1` lines, each with `fixture is not an admitted readable regular file` on stderr; then the seven usage lines from the script and `help-status=0`. A directory is not a regular dataset; the existing and dangling links both fail. In the negative tests stdout before the status line is empty. Help is separate from operation execution.

### 11.4 Controlled resource bounds and permission failures

Create an oversized synthetic text file using a bounded fixed loop. Exactly 1025 `x` characters are printed to a new file, not to the terminal. No external dataset is read. Verify the byte count before attempting the size-policy test. The test restores the permissions of the known `unreadable.txt` fixture immediately; do not modify real access controls. If restoration fails, stop the lesson and restore only that owned synthetic file through the admitted lab. The `umask` and original mode are known from setup. Root execution is excluded because root or special capabilities can bypass ordinary permission tests.

```bash
for ((i=0; i<1025; i++)); do printf x || exit 1; done > input/oversize.txt || exit 1
stat -c 'oversize-bytes=%s' -- input/oversize.txt
bash output/secure-preview.sh preview 1 oversize.txt
printf 'size-status=%s\n' "$?"
chmod 000 -- input/unreadable.txt || exit 1
bash output/secure-preview.sh check unreadable.txt
rc=$?
chmod 600 -- input/unreadable.txt || exit 1
printf 'permission-status=%s\n' "$rc"
stat -c 'restored-mode=%a' -- input/unreadable.txt
```

Expected stdout:

```text
oversize-bytes=1025
size-status=1
permission-status=1
restored-mode=600
```

Expected stderr: `fixture exceeds size policy or invalid metadata` followed by `fixture is not an admitted readable regular file`. The reader is not invoked in either rejection. An interruption between restriction and restoration can leave the synthetic file unreadable to its owner; the owner can restore mode 600 on this exact file after confirming the lab path. An operational failure after validation is different: e.g., a failing output consumer might cause `head` to fail even for an allowed resource. Do not induce hardware or disk failures. The independent verification plan includes reasoning about or safely simulating that boundary in a separate approved harness.

### 11.5 Verify results independently of the script

Inspect the script's stdout, stderr and status as distinct evidence. Create fixed expected bytes from the exercise specification, not by running the same preview twice. Every redirection below targets a new file in the private output/logs directories. The `cmp` utility checks byte equality; use the command's status rather than relying on visible lines. Deep comparison and integrity verification belong to module 02.

```bash
printf 'alpha\nbeta\n' > output/expected.txt
bash output/secure-preview.sh preview 2 sample.txt > output/actual.txt 2> logs/success.err
rc=$?
printf 'success-status=%s\n' "$rc"
if cmp -- output/expected.txt output/actual.txt && [[ ! -s logs/success.err && $rc -eq 0 ]]; then
    printf '%s\n' 'success evidence matches'
else
    printf '%s\n' 'success evidence mismatch' >&2
fi
bash output/secure-preview.sh preview 1 sentinel.txt > output/rejected.txt 2> logs/rejected.err
rc=$?
printf 'reject-status=%s\n' "$rc"
printf 'filename not allowed\n' > output/expected-error.txt
if [[ ! -s output/rejected.txt && $rc -eq 2 ]] && cmp -- output/expected-error.txt logs/rejected.err; then
    printf '%s\n' 'rejection evidence matches'
else
    printf '%s\n' 'rejection evidence mismatch' >&2
fi
```

Expected stdout:

```text
success-status=0
success evidence matches
reject-status=2
rejection evidence matches
```

The test expectations are independent fixed bytes. Verify all original regular inputs against their fixture definitions, plus the two link targets and the synthetic directory. The process substitution runs only trusted fixed `printf` commands; this is a Bash feature. `readlink` is required for this block; confirm it is available in the admitted environment before using it. Do not open either link target to verify the link.

```bash
command -v readlink >/dev/null || exit 1
if cmp -- input/sample.txt <(printf 'alpha\nbeta\ngamma\n') &&
   cmp -- 'input/with space.txt' <(printf 'one\nsecond\n') &&
   cmp -- input/-note.txt <(printf 'dash\n') &&
   cmp -- input/empty.txt <(printf '') &&
   cmp -- input/sentinel.txt <(printf 'keep-me\n') &&
   cmp -- input/unreadable.txt <(printf 'restricted fixture\n') &&
   [[ -L input/link.txt && $(readlink -- input/link.txt) == sample.txt &&
      -L input/dangling.txt && $(readlink -- input/dangling.txt) == absent-target.txt &&
      -d input/folder.txt && ! -L input/folder.txt ]]; then
    printf '%s\n' 'original fixture evidence matches'
else
    printf '%s\n' 'fixture evidence mismatch' >&2
fi
if command -v shellcheck >/dev/null; then
    shellcheck -s bash output/secure-preview.sh
    printf 'shellcheck-status=%s\n' "$?"
else
    printf '%s\n' 'ShellCheck unavailable; live static analysis pending'
fi
```

Expected fixture line: `original fixture evidence matches`. ShellCheck output is environment-dependent. Do not claim a static-analysis pass if the utility is missing. If it produces findings, investigate the diagnostic and the exact reviewed script; do not suppress the warning merely to obtain status 0. The final two checks are separate: matching bytes does not establish static-analysis success, and an analyzer pass does not establish fixture preservation or correct authorization policy.

## 12. Engineering applications and trade-offs

| Application | Appropriate Bash pattern | Where the boundary lies |
|---|---|---|
| Dataset staging helper | Fixed operation list, controlled directory, array of verified paths, size and count limits | Do not parse complex CSV/JSON or accept arbitrary remote paths in a shell evaluator. |
| ML job-launch wrapper | Fixed executable and configuration identifiers, validated numeric limits, explicit status propagation | A real scheduler or Python application is preferable for complex policy, concurrency and retry state. |
| CI script around a test runner | Approved toolchain, fixed test actions, reviewed artifact names, restricted runner credentials | Untrusted repository scripts and pull requests need an appropriate execution isolation policy; quoting alone is insufficient. |
| Infrastructure automation | Read-only diagnostic commands under restricted identity, structured results and no data-derived command text | Privileged, destructive, cross-host or multi-tenant operations need dedicated controls and change approval. |
| AI-assisted coding workflow | Treat generated code and suggested shell commands as external input; inspect the diff, dependencies and tests before running | Agent approval is not proof of code safety or authority. Never automatically execute text returned by an AI model. |

A static exact allowlist is easy to audit and test but not scalable for thousands of legitimate filenames. A production system may use a validated opaque identifier mapped to an authorized object in a trusted catalog, with strong resource-opening controls. Do not simply replace a finite list with a permissive regular expression and assume the policy survived. A bounded shell interface is convenient for local orchestration. When the complexity shifts to rich data parsing, authorization, persistent state, concurrency, adversarial input or structured logging, use reviewed libraries and a more suitable programming language or service boundary. Lesson 42 develops the language-selection decision. Python can avoid constructing shell command strings, but it also needs correct argument, path and authorization controls. It is not automatically secure.

### A small design-review checklist

For every external command in a script, identify the origin and role of each argument. Is the executable a fixed approved choice? Are options set by trusted code? Are operands validated by role? Does the target recognize a delimiter? Could its own grammar still interpret data? Is the resource constrained and stable? What is the maximum input/output/work? What happens on failure and who can see the diagnostic? If any answer is unknown, reduce scope or block execution until the design is understood.

## 13. Compatibility and troubleshooting

The examples target a normal Linux Bash 5.2 session, GNU `head`, `stat -c`, `mktemp`, `cmp`, `readlink` and ordinary Linux file permissions. Bash arrays, `[[ ... ]]`, process substitution, `%q`, `shopt` and arithmetic `10#` usage should not be assumed portable to every POSIX `sh`. Other implementations and macOS/BSD utilities may differ in option syntax and output; do not silently change the shebang or replace `stat` flags without checking documentation. WSL Linux-home and native Linux or VM environments can have different permission and mount semantics. Do not use this fixture exercise on a host-mounted or shared directory. A container may run as root or have host mounts; its name alone is not evidence of isolation. Use a normal-user admitted environment or perform the written exercises without claiming runtime mastery.

| Symptom | Likely mechanism | Safe investigation and remedy |
|---|---|---|
| A filename with a space becomes two files | Unquoted ordinary expansion | Use the harmless receiver to count arguments; quote scalars or array elements correctly. |
| A wildcard expands unexpectedly | Unquoted filename expansion | Reproduce only with the tiny fixture; preserve literal input or perform a deliberately reviewed glob. |
| A leading-hyphen name changes behavior | Target option parsing | Consult the installed program's `--` support, use explicit safe operands and validate the name. |
| An expression-like count is accepted | Arithmetic used as input parser | Validate canonical decimal spelling and bounds before arithmetic; prefer exact mappings here. |
| A path with an apparently allowed extension resolves elsewhere | Unchecked path components or symlinks | Do not follow it; use a constrained resource policy and a trusted stable parent. |
| `check` succeeds but preview fails | Resource changed or operational reader failure | Stop, inspect status and approved metadata; never declare stale check evidence to be a guarantee. |
| A script runs an unexpected executable | PATH, function or dependency resolution | Stop, inspect resolution in the approved clean shell; verify executable provenance. |
| `bash -n` passes but an incorrect file is read | Syntax check cannot validate authorization or semantics | Compare actual and expected argument vector and run a negative policy test. |
| ShellCheck unavailable | Missing optional tool | Record blocked static-analysis verification; do not install from an unreviewed link. |
| Trace contains sensitive information | Diagnostic boundary crossed | Stop tracing, restrict access, follow approved incident handling and rotate exposed credentials. |
| Cleanup leaves a scratch file | Failed removal or interruption | Identify the exact owned resource; reconcile after diagnosis, never delete by a broad wildcard. |

Consult built-in help (`help printf`, `help case`, `help trap`) and installed manual pages (`man bash`, `man head`, `man mktemp`) in the admitted lab when needed. These are functional learning aids. Diagnose one boundary at a time; use the smallest safe synthetic reproduction, not the real production input. Do not run unknown scripts or unsafe examples merely to prove a vulnerability.

## 14. Independent practice (attempt without a supplied solution)

Use a fresh admitted workspace and synthetic fixtures. These are exercises, not claims of completed work. Record your own design, tests, evidence and limitations. Do not copy the integrated solution unchanged; explain each policy choice.

**Exercise A — argument preservation.** Design a receiver that records the number of arguments and a bounded representation of each. Test a space-containing string, an empty string, a wildcard and a literal metacharacter string. Explain precisely why the receiver did not execute the supplied text. Independently specify the expected count and values before testing. Do not pass any of the strings to `eval` or a shell-program argument.

**Exercise B — restricted action interface.** Design a read-only wrapper with exactly two fixed operations of your choosing (e.g., small preview and current metadata check). Define the permitted argument shapes, allowed basenames, maximum file size, output and status contract. Include one allowed space-containing name and one allowed hyphen-leading name. Include a valid but unauthorized sentinel. Reject invalid counts and symbolic links. Do not permit arbitrary command names or dynamic shell programs. Test success, valid empty input, unsupported operation, too few and too many operands, wildcard text, traversal text, both existing and dangling links and a resource that is temporarily unreadable. Use no real dataset.

**Exercise C — code review.** On paper, review a hypothetical wrapper that constructs a shell command string from user input, accepts all paths ending in `.txt`, logs all arguments and uses a predictable temporary filename. Identify each distinct interpretation or resource boundary, its failure mode, a safer design and one test that would expose the defect without executing the unsafe program. Add an assumption and residual-risk section. Do not implement or execute the unsafe wrapper.

**Exercise D — regression and recovery.** For your own wrapper, record expected stdout bytes, stderr, status, file state and cleanup for at least twelve distinct cases. Include the case where a valid file is rejected because the operation is unauthorized. Compare original fixture bytes before and after. Explain a simulated reader failure and how you would ensure no partial data is accepted. If you use an injected failure in an approved test harness, clearly label it as a simulation and do not modify the actual system executable or PATH outside that harness. Demonstrate cleanup of only your owned resources. If a prerequisite or utility is missing, mark the relevant case blocked, not passed.

**Acceptance criteria:** Your interface has a written, finite contract; no runtime value is evaluated as shell code; executable and options are fixed or selected by explicit policy; arguments remain separate; unauthorized names and unsupported values fail before opening data; failure statuses are checked; no secret is used or logged; original fixture bytes and permitted metadata are preserved; cleanup is limited to known owned resources. Explain why none of these proves safety in a hostile shared directory.

## 15. Knowledge checks and mastery gate

Answer these before consulting earlier sections. Work through the command-vector and policy questions on paper; do not run unsafe alternatives.

1. A variable stores the characters `$(` followed by command text and `)`. Why does passing it to an ordinary quoted data argument differ from putting command substitution directly into reviewed source?
2. What is the difference between unquoted expansion, shell code injection and option injection? Give one distinct defense for each.
3. Why does quoting `"$path"` not make a path authorized? Why is a successful regular-file test not enough to reject a symbolic link?
4. Why does evaluating a command string lose the value of an argument array? What properties must be true before executing a quoted array directly?
5. Explain why `printf '%s\n' "$value"` is preferable to a dynamic format. What raw-output risk remains if the value contains terminal controls?
6. Why is a fixed allowlist of `1|2|3` different from evaluating an arithmetic expression and then checking the result?
7. Why is a canonical path check followed by an ordinary file open not a guarantee against races? What assumption makes the lab acceptable?
8. Is a private temporary directory a sandbox? What risks does mode 700 reduce, and which actors can remain able to modify it?
9. Why might a valid digest and successful `bash -n` result still be insufficient to approve an externally obtained script?
10. What should happen when a reader emits partial output and returns nonzero? Explain the caller's responsibility.
11. Why is a valid empty preview a success? How will your tests distinguish that from a rejected empty-output case?
12. Which data should not appear in debugging traces or process arguments? What would you do after discovering a real credential exposure?

| Mastery dimension | Evidence required |
|---|---|
| Interpretation model | Explain parsing versus expansion versus a target's grammar without looking at notes. |
| Quoting and vectors | Demonstrate correct counts and preserved arguments for all required edge cases. |
| Policy design | Show fixed dispatch, validated bounded values, allowed names and explicit rejections. |
| Resource protection | Reject links and traversal; demonstrate least privilege and identify TOCTOU limitations. |
| Verification | Independently specify and compare output, status, file bytes, and absence of unintended effects. |
| Operational judgment | Explain provenance, protected diagnostics, failures, cleanup and the point at which Bash is no longer a good fit. |

Do not advance merely because a guided command returned the expected line. If you cannot explain why that result occurred or independently reproduce it using different synthetic data, review the prerequisite. Record `passed`, `needs revision`, or `blocked` for each dimension with actual supporting evidence. ShellCheck execution remains blocked if not available. A correctly reasoned written exercise may satisfy theory but not runtime mastery. Do not assert that all security issues have been eliminated.

## 16. Evidence, cleanup and handoff

Record the admitted environment (Bash version, utility versions as needed, ordinary-user execution and fixture identity), the exact reviewed script version, your predictions and actual observed status/output/diagnostic results, file-state checks, and any exceptions. Do not publish raw environment variables, credentials, private path information or unrestricted traces. The text labeled expected output is a specification for comparison, not a claim about your machine. Keep a minimal redacted learning record and the reviewed script separately if your authorized learning repository permits it. Do not save generated untrusted scripts as approved merely because the session ended successfully.

The following cleanup removes **only** the exact generated lesson files and the exact created directories. Review the physical path and known names first. You may leave the private workspace in place temporarily for revision if authorized; do not claim cleanup completed. If any earlier operation failed, some expected files may be missing. Diagnose those conditions individually instead of using a recursive removal or a broad wildcard. `rmdir` refuses nonempty directories and therefore exposes unexpected leftovers. Cleanup requires normal ownership permissions on these new files and their parent. It does not delete the real home, any external file, or the contents of a symlink target. The permission test must have restored `unreadable.txt` before cleanup. Do not substitute arbitrary path arguments into this block.

```bash
if [[ -n ${lab-} && $(pwd -P) == "$lab" && ${lab%/*} == "$HOME" &&
      ${lab##*/} == linux-secure.* && ! -L input && ! -L output && ! -L logs &&
      -O . && -O input && -O output && -O logs ]]; then
    rm -- input/sample.txt 'input/with space.txt' input/-note.txt input/empty.txt \
        input/sentinel.txt input/unreadable.txt input/link.txt input/dangling.txt input/oversize.txt &&
    rm -- output/secure-preview.sh output/expected.txt output/actual.txt \
        output/rejected.txt output/expected-error.txt logs/success.err logs/rejected.err &&
    rmdir -- input/folder.txt input output logs &&
    cd -- "$HOME" && rmdir -- "$lab" && printf '%s\n' 'lesson workspace removed'
else
    printf '%s\n' 'cleanup guard failed; inspect the owned workspace' >&2
fi
```

Expected after a complete successful guided sequence: `lesson workspace removed`. If the chain stops, do not rerun blindly: earlier named deletions may already have completed. A failed cleanup is a separate operational result requiring reconciliation. This guarded cleanup is for the stable private lab only, not concurrent adversarial resources. `rm` does not securely erase previously copied data. Exit the dedicated clean child shell when finished; do not exit your primary terminal by mistake.

Continue with [42 — portable POSIX shell versus Bash and when to use Python](42-portable-posix-shell-vs-bash-and-when-to-use-python.md) only after you can explain and verify this lesson's controls. Later apply these habits in [Lab 07 — ShellCheck, debugging and cleanup](../Labs/07-shellcheck-debugging-and-cleanup-lab.md), [Project 02 — interactive dataset file organizer](../Projects/02-interactive-dataset-file-organizer-with-safe-bash.md) and [Project 03 — reliable CLI job runner](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md). In those projects, preserve the upstream safe-execution, validation, error handling and resource-lifecycle contracts rather than inventing a new command-language interpreter.
