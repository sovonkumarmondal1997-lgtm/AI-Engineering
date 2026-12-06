# Lab 06 — Bash Arguments, Conditions, Loops and Functions

> Computer Fundamentals · Linux Fundamentals · Linux Fundamentals and Command Line  
> Lab ID: L06 · Scheduled file 49/62  
> Suggested active study: 100–150 minutes guided, 50–80 minutes independent, 20–30 minutes review. These are estimates, not deadlines.

## 1. Mission and learning objectives

A data engineer needs a small utility to inspect the first line of several known synthetic dataset files before running a larger workflow. A teammate should be able to pass a label and selected filenames without accidentally splitting a filename into several arguments, interpreting a filename as an option, or reading an unintended file. A failed request must be recognizable to another script. The utility should not change the input data. Your job is to implement this contract and produce evidence that it works, not merely demonstrate that Bash accepts the syntax.

You will construct a read-only command-line interface (CLI) named `preview.sh`. It will accept a bounded number of exact filename operands, validate every operand, read one first line per file and produce a predictable record. You will design the control flow before coding, build small pieces, integrate them, test both success and failure, then independently change the label behavior and rerun the tests. This is a local engineering exercise, not a general-purpose dataset explorer, production security boundary, or a replacement for a structured-data parser.

By completion you should be able to:

- distinguish a script's positional parameters from shell options and option values; explain how `getopts`, `OPTIND` and `shift` cooperate;
- preserve empty, whitespace-containing, leading-hyphen and wildcard-containing arguments without interpreting them as shell code;
- use `test`, `[ ]`, `[[ ]]`, `if`, `case`, functions and explicit return statuses to validate a contract;
- use an indexed array and a bounded loop to preserve request order and stop invalid requests before access;
- compare a missing file, a disallowed name, a dangling link, a symbolic link and a successful empty-file result;
- distinguish normal output, diagnostics, shell status, function output and function return status;
- validate expected output bytes and status independently, including the absence of writes by the CLI;
- prepare a script, local README, test table and evidence package; independently modify a behavior and rerun the acceptance suite.

Engineering cycle: **contract → control-flow design → implementation → prediction → execution → independent verification → regression → recovery**.

## 2. Prerequisite and owning-lesson map

Reuse these lessons, rather than treating this lab as a second theory course.

| Source ID and owning lesson | Applied competency |
|---|---|
| [15 — quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve literal arguments and fixed formats |
| [30 — scripts](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md) | Script creation, interpreter selection and execution |
| [31 — parameters and shift](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md) | `$#`, `$1`, `"$@"`, defaults and removing parsed words |
| [32 — tests](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md) | Safe comparisons and file predicates |
| [33 — if and case](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md) | Exact allowlist and failure branches |
| [34 — loops](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md) | Bounded iteration, ordering and termination |
| [35 — functions](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md) | Local state and return versus output |
| [36 — arrays](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md) | Ordered collection and quoted array expansion |
| [37 — getopts](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md) | Short options, help and explicit usage errors |

Supporting practice: [Lab 02](02-safe-file-operations-in-a-sandbox.md) for filesystem checks, [Lab 03](03-stream-redirection-and-exit-status-experiments.md) for streams and status, and [Lab 04](04-environment-path-and-shell-startup-diagnosis.md) for isolated shells. [Lesson 43 — terminal editing](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md) supports creating or changing a script. Lessons 38–42 and Lab 07 own advanced error handling, traps, tracing, security and portability; use explicit checks here without claiming that this lab replaces them. Projects 01–03 later integrate these skills into engineering deliverables.

Before proceeding, explain why `"$@"` is not the same as `"$*"`, why a function's `return 2` is not the string `2` on stdout, and why a readable file can still be unauthorized. Revise the corresponding lesson if you cannot explain these distinctions.

## 3. Admission, environment and safety

Use an authorized normal user on Linux, Ubuntu LTS VM, WSL 2 in the Linux home filesystem, or approved disposable Linux container. Use a private native Linux directory, not a Windows mount, shared host directory, network share or production machine. Bash 5.x and GNU utility syntax are assumed. The lab uses a few kilobytes of data; budget 1 MiB for synthetic artifacts and a few seconds per CLI invocation. There is no need for network access, installation, paid services, GPUs, root privileges or real datasets.

| Required component | Purpose |
|---|---|
| Bash 5.x, `getopts`, `printf`, `test`, `case`, `help` | Implement and inspect shell language behavior |
| GNU `env`, `id`, `mktemp`, `mkdir`, `pwd`, `chmod`, `ln`, `head`, `stat`, `realpath`, `readlink`, `sha256sum`, `ls`, `cat`, `rm`, `rmdir` | Create, inspect, read and release authorized fixtures |
| GNU `cmp` (Diffutils) | Independently compare exact output and metadata |
| An admitted editor (Vim, Nano or existing trusted local editor) | Inspect and modify the independent copy |

Check trusted command resolution and versions. If a required utility is missing or incompatible, mark the affected live activity pending. As a temporary learning alternative, draw the parser-state and validation-flow trace on paper, predict the argument counts, streams and statuses from the contract, and explain the expected file states. This is reasoning practice, not live verification; complete the execution in an approved Linux environment before claiming mastery. The script is Bash-specific; do not run it using `sh`. Optional ShellCheck analysis belongs to Lab 07; if it is available, record the version and actual result, not a guessed warning list. No installation is required by this lab.

Check that the real HOME is an absolute authorized, writable, private Linux directory, not `/`, not a symlink, not a host share and free of control characters. Verify `/usr/bin/env`, `/bin/bash` and `/usr/bin:/bin` are trusted before opening a dedicated shell. Use this launcher only from an admitted environment. It removes inherited environment values from the child, not privileges or filesystem access. Do not copy commands into a production shell.

```bash
/usr/bin/env -i HOME="$HOME" PATH=/usr/bin:/bin LC_ALL=C TERM="${TERM-dumb}" HISTFILE=/dev/null /bin/bash --noprofile --norc -i
```

In that dedicated shell, run one block at a time. Require a nonzero UID and trusted utilities. Review `help getopts`, `help test`, `help printf`, `head --help`, `realpath --help`, and `stat --help` locally; do not paste a full personal environment or history into evidence. The editor may read its own configuration; use the clean invocation procedures from lesson 43, or an approved local editor and open only the named synthetic copy.

```bash
id -u
printf 'bash=%s\n' "$BASH_VERSION"
type bash getopts printf test env id mktemp mkdir pwd chmod ln head realpath readlink stat cmp sha256sum ls cat rm rmdir
head --version
cmp --version
```

In the dedicated lab shell only, establish predictable settings. Expected negative statuses must be inspected, not accidentally interpreted as termination by inherited strict mode. These settings are not universal production recommendations.

```bash
[ "$(id -u)" != 0 ] || exit 1
set +e
set +u
set +C
set +f
set +o pipefail
set +o history
unset BASH_ENV ENV CDPATH HISTFILE GLOBIGNORE
shopt -u nullglob failglob dotglob nocasematch
umask 077
```

**Boundaries:** Only create or alter explicitly named synthetic files in the new workspace. Never use `eval`, dynamically constructed shell programs, arbitrary paths from user input, recursive deletion, `sudo`, broad permission changes, or an unreviewed downloaded script. Do not print credentials or run with real customer datasets. Quoting protects argument boundaries, not authorization. The checks in this lab assume stable, trusted single-user directories and executable implementations, no hostile concurrent renames, no malicious hard-link substitution, and known short ASCII text inputs. A private directory is not an adversarial security sandbox. Do not test these limitations using another person's files. If the workspace or target identity is uncertain, stop and retain it for inspection.

## 4. Controlled fixture and baseline evidence

Create a new workspace once; do not rerun initialization on an existing directory. If any setup step fails, stop, record the incomplete workspace and inspect it before recovery. `exit 1` in the setup is confined to the dedicated lab shell. The following creates inputs with explicit names, including a literal asterisk. `missing.txt` is reserved but deliberately not created. The two symlinks point only to known names within the fixture, never to external data.

```bash
lab=$(mktemp -d -- "$HOME/linux-lab06.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
[ "$(pwd -P)" = "$lab" ] || exit 1
mkdir -- input output logs empty || exit 1
printf 'alpha\nbeta\ngamma\n' > input/sample.txt || exit 1
printf 'space one\nspace two\n' > 'input/with space.txt' || exit 1
printf 'dash one\ndash two\n' > input/-note.txt || exit 1
printf 'literal star\nsecond\n' > 'input/star*.txt' || exit 1
printf 'KEEP\n' > input/sentinel.txt || exit 1
: > input/empty.txt || exit 1
ln -s -- sample.txt input/link.txt || exit 1
ln -s -- missing.txt input/dangling.txt || exit 1
printf 'blocked\n' > input/blocked.txt || exit 1
chmod u-r -- input/blocked.txt || exit 1
```

Require `input/blocked.txt` to be unreadable by the lab user. Its initial bytes are known, but checksum collection for this one fixture is deferred until permission restoration at cleanup; record its initial mode, link count and object identity now. If you can still read it through an ACL or capability, do not use the permission experiment; record it pending. The examples assume normal owner permissions and mode 600 before removing owner read (then mode 200). Do not adjust any actual user's ACL or permissions.

Initial workspace:

```text
linux-lab06.<unique>/
├── input/
│   ├── sample.txt          alpha / beta / gamma
│   ├── with space.txt      space one / space two
│   ├── -note.txt           dash one / dash two
│   ├── star*.txt           literal star / second
│   ├── sentinel.txt        KEEP (never authorized to preview)
│   ├── empty.txt           zero bytes
│   ├── blocked.txt         blocked (read permission removed)
│   ├── link.txt -> sample.txt
│   └── dangling.txt -> missing.txt
├── output/                 empty
├── logs/                   empty before manifests
└── empty/                  empty (for the no-match experiment)
```

The regular input files total 17 + 20 + 18 + 20 + 5 + 0 + 8 = 88 bytes. A symlink stores a target path, not a second copy of file contents. The output directory is a sentinel for unintended output files. No CLI invocation should write anything there.

Use arrays in the *lab shell* to establish an explicit baseline inventory. The array entries are not chosen from untrusted input. `stat` without `-L` reports the link itself; its format includes device, inode, mode, link count and byte size. Record link targets separately. Avoid using `ls` output as machine-parsed evidence.

```bash
protected=(input/sample.txt 'input/with space.txt' input/-note.txt 'input/star*.txt' input/sentinel.txt input/empty.txt)
objects=("${protected[@]}" input/blocked.txt input/link.txt input/dangling.txt)
sha256sum -- "${protected[@]}" > logs/before.sha || exit 1
stat -c '%d:%i %a %h %s %n' -- "${objects[@]}" > logs/before.stat || exit 1
ls -la -- input output empty
[ ! -r input/blocked.txt ] && printf 'blocked fixture is unreadable\n'
[ ! -e input/missing.txt ] && [ ! -L input/missing.txt ] && printf 'missing fixture absent\n'
```

Expected final lines: `blocked fixture is unreadable` and `missing fixture absent`. Device/inode numbers are variable. A checksum detects changed bytes; metadata comparison checks a different property. Neither alone proves that a command did not attempt a write. Later compare both, verify link targets, and inspect the output inventory. Access time is intentionally not part of the unchanged-state contract because reads can update it.

## 5. Design the interface and control flow before coding

Draw a control-flow diagram on paper before examining the implementation. Label the rejection branch and its status at every decision. Define the input contract first; it is the independent oracle for expected test outcomes.

### 5.1 CLI contract

Invocation: `bash preview.sh [-n LABEL] [--] FILE [FILE ...]` or `bash preview.sh -h`. Run from the workspace root, using the reviewed `preview.sh` in that directory. `-h` is a standalone request. `-n` is a label option, not a line-count option; exactly one first line is read for every operand. The default label is `preview`. A valid label is 1–16 ASCII characters, first an alphanumeric character and subsequent characters alphanumeric, `_` or `-`. Duplicate `-n`, mixed help and processing, unrecognized options, no operands, more than four operands, unknown names or duplicate operands are usage errors. Options must precede operands. A leading-hyphen operand needs `--`. The allowed names are literal, case-sensitive: `sample.txt`, `with space.txt`, `-note.txt`, `star*.txt`, `empty.txt`, `blocked.txt`, `missing.txt`, `link.txt`, `dangling.txt`. The last four are intentional failure fixtures. The sentinel is intentionally excluded even though readable. All operands are basenames, not paths.

Each file must exist as a readable regular file within the admitted `input` directory, not be a symlink, and contain at most 1024 bytes. The directory itself cannot be a symlink. Compare its physical location with the expected path. For this lab the contents are known short ASCII text, with LF-separated records or empty files. `head -n 1` selects the first physical line. Command substitution removes trailing LF, so the script deliberately emits a new terminating LF. An empty file yields an empty value after the final separator. This is not a byte-exact generic binary reader or CSV parser. A literal `|` in real file content would make the simple output format ambiguous; the fixtures contain no such value. The bounded size and operand count limit staged memory, but do not protect against arbitrary modifications by another process.

Normal records use the format `LABEL | FILE | FIRST-LINE`, one LF-terminated record per operand in request order. All requests are validated before reading; all reads must succeed before any records are emitted. This prevents reporting a successful earlier record on an invalid later operand or controlled reader failure. It is not atomic output to a downstream consumer: an actual output write failure can leave partial bytes. The caller is responsible for staging and checking any redirected result file. The CLI itself never writes files.

| Status | Meaning | stdout | stderr |
|---|---|---|---|
| 0 | Valid request or standalone help | Records or usage text | Empty under normal conditions |
| 2 | Usage or input-name rejection | Empty | Fixed `usage error: ...` message |
| 1 | Resource/location/size/permission failure | Empty before publication | Fixed `resource error: ...` message; an underlying utility may also diagnose a failure |
| Other nonzero | Reader or output failure | No record on a reader failure; possibly partial on output failure | Utility diagnostic and/or reader message |

Return codes are this program's interface, not global meanings for all commands. A reader may itself return 1 or 2; the diagnostic and stage distinguish it from the program's validation category. No raw rejected argument is echoed in diagnostics. This avoids printing arbitrary control characters. Approved names may be included because they come from a finite set.

### 5.2 Compare your diagram with the reference

```text
Start with original argv
  |
  +-- exactly -h? ------ yes --> emit help, return output status
  |
  +-- getopts loop: -n, bad option, missing argument, mixed help
  |     invalid --> usage error 2
  +-- shift parsed prefix; validate count and label
  |     invalid --> usage error 2
  +-- collect distinct literal allowlisted operands into array
  |     invalid --> usage error 2 (no input access)
  +-- verify workspace and input-directory identity
  |     failed --> resource error 1
  +-- for each name: regular? nonlink? readable? canonical path? size?
  |     failed --> resource error 1
  +-- for each name: capture first line with checked head
  |     failed --> preserve reader status (no record published)
  +-- format staged array; print all records; return print status
```

Count the maximum loop work: at most four accepted filenames, up to six pair comparisons during duplicate detection, four validation passes through the file-check function and four reads. Do not interpret the term “bounded” as guaranteeing an exact time limit for arbitrary storage; it describes the admitted finite input and loop limits. A usage error stops before `realpath`, `stat` or `head` is applied to any operand. Help is handled before workspace validation, so it can work from a different directory.

## 6. Guided component exercises

Predict the output and status of each exercise before executing it. The parentheses isolate scratch variables and parser state from the dedicated lab shell. They are not a new filesystem or security boundary.

### G1 — Arguments are an ordered sequence, not a sentence

```bash
(
  set -- 'with space.txt' '-note.txt' 'star*.txt' ''
  printf 'count=%s first=<%s>\n' "$#" "$1"
  for value in "$@"; do printf '<%s>\n' "$value"; done
  shift 2
  printf 'remaining=%s first=<%s>\n' "$#" "$1"
)
```

Expected:

```text
count=4 first=<with space.txt>
<with space.txt>
<-note.txt>
<star*.txt>
<>
remaining=2 first=<star*.txt>
```

The empty string is an argument, not the absence of one. Literal asterisk and leading dash are preserved; the caller's quoting determines whether Bash expands the pattern before the script starts. `shift 2` consumes two words, not two characters. Compare with a diagram of the original and remaining positional lists. Explain why unquoted `$@` is unsafe for these names.

### G2 — Validate names with literal case patterns

```bash
(
  shopt -u nocasematch
  valid_name() {
    case "$1" in
      sample.txt|'with space.txt'|-note.txt|'star*.txt') return 0 ;;
      *) return 2 ;;
    esac
  }
  for name in sample.txt 'star*.txt' sentinel.txt '../sample.txt' STAR.txt; do
    valid_name "$name"
    status=$?
    printf '%s => %s\n' "$name" "$status"
  done
)
```

Expected:

```text
sample.txt => 0
star*.txt => 0
sentinel.txt => 2
../sample.txt => 2
STAR.txt => 2
```

`case` matches patterns. Quoting the asterisk-containing pattern makes it literal, rather than authorizing a family of names. The final `*` pattern is intentional: reject everything not previously matched. The function returns a status but produces no stdout. The sample name checker is narrower than the integrated contract: more failure-fixture names are added in the final script. Rejecting before path construction is part of the design, not just a cosmetic check.

### G3 — Inspect filesystem predicates and distinguish function data from status

```bash
(
  show_kind() {
    local path=$1
    if [[ -L $path ]]; then
      printf 'symbolic-link\n'
    elif [[ -f $path && -r $path ]]; then
      printf 'readable-regular\n'
    elif [[ -e $path ]]; then
      printf 'other-or-unreadable\n'
    else
      printf 'missing\n'
    fi
  }
  for path in input/sample.txt input/link.txt input/dangling.txt input/missing.txt input/blocked.txt; do
    kind=$(show_kind "$path")
    status=$?
    printf '%s: %s (status=%s)\n' "$path" "$kind" "$status"
  done
)
```

Expected under the admitted permission model:

```text
input/sample.txt: readable-regular (status=0)
input/link.txt: symbolic-link (status=0)
input/dangling.txt: symbolic-link (status=0)
input/missing.txt: missing (status=0)
input/blocked.txt: other-or-unreadable (status=0)
```

This classification function succeeds when it reports a kind, even for a missing file. Its output is not its return code. The integrated validator, by contrast, returns nonzero when a resource is not acceptable. Testing `-f` alone follows a symlink to a regular target; use `-L` before accepting the file. `-e` can be false on a dangling link while `-L` is true. No actual out-of-root file is needed to demonstrate rejection.

### G4 — Work through option parser state

```bash
(
  set -- -n batch-1 -- '-note.txt' 'with space.txt'
  OPTIND=1
  while getopts ':hn:' opt; do
    printf 'opt=%s arg=<%s> index=%s\n' "$opt" "${OPTARG-unset}" "$OPTIND"
  done
  printf 'end-index=%s\n' "$OPTIND"
  shift "$((OPTIND - 1))"
  printf 'remaining=%s\n' "$#"
  printf '<%s>\n' "$@"
)
```

Expected:

```text
opt=n arg=<batch-1> index=3
end-index=4
remaining=2
<-note.txt>
<with space.txt>
```

The option consumes two positional words; the delimiter consumes a third. The parser leaves positional parameters intact until `shift`. The leading colon selects silent error reporting. `getopts` may return success for an invalid option or missing argument; inspect `opt` for `?` and `:`. `OPTARG` is the required value or, in silent error mode, the problematic option letter. A required value may consume the following token even if it looks like an option; semantic validation is still required. Reset `OPTIND` for a fresh parse in a function. No long-option parser is provided.

### G5 — Array boundaries and a bounded loop

```bash
(
  selected=('with space.txt' '-note.txt' 'star*.txt')
  printf 'selected=%s\n' "${#selected[@]}"
  for name in "${selected[@]}"; do
    if line=$(head -n 1 -- "input/$name"); then
      printf '%s | %s\n' "$name" "$line"
    else
      status=$?
      printf 'reader failed\n' >&2
      exit "$status"
    fi
  done
)
```

Expected:

```text
selected=3
with space.txt | space one
-note.txt | dash one
star*.txt | literal star
```

This exercise is safe only because its three values are fixed synthetic names. It does not validate arbitrary input. An indexed array preserves order and boundaries when expanded as `"${selected[@]}"`. An array is not inherently an allowlist. The checked assignment captures reader output and the status of `head`; the `else` branch saves the status before another command changes `$?`. `--` separates the utility's options from operands, but is not a path authorization check. No `head` pipeline is needed, and no SIGPIPE is introduced by a deliberately early consumer. For this small workload staging all records is inexpensive. Large workloads require a different resource and output contract.

## 7. Guided integrated implementation

Review the entire script before creating or running it. Its fixed names and operations implement the contract; no user-supplied string is evaluated as a program. The here-document has a quoted delimiter so its variables and command substitutions remain literal at creation time. Create `preview.sh` only in the admitted root, once; this is a new synthetic script, not a real configuration file. You may type it using an approved editor instead, then compare the intended text and parse it before running. Do not source it into the interactive shell: the script uses `exit`.

```bash
[ "$(pwd -P)" = "$lab" ] && [ ! -e preview.sh ] && [ ! -L preview.sh ] || exit 1
cat > preview.sh <<'SCRIPT' || exit 1
#!/bin/bash
# Lab 06: read only a fixed set of small, synthetic text files.
export LC_ALL=C
shopt -u nocasematch

usage() {
  printf '%s\n' 'Usage: bash preview.sh [-n LABEL] [--] FILE [FILE ...]' \
    '       bash preview.sh -h' \
    'LABEL: 1-16 ASCII letters/digits/_/-, begins alphanumeric; default preview.' \
    'One to four distinct files; options precede operands.' \
    'Names: sample.txt, with space.txt, -note.txt, star*.txt, empty.txt,' \
    '       blocked.txt, missing.txt, link.txt, dangling.txt.' \
    'Last four are deliberate failure fixtures. Run from the lab root.'
}

usage_error() {
  printf 'usage error: %s\n' "$1" >&2
  return 2
}

resource_error() {
  printf 'resource error: %s\n' "$1" >&2
  return 1
}

allowed_name() {
  case "$1" in
    sample.txt|'with space.txt'|-note.txt|'star*.txt'|empty.txt|blocked.txt|missing.txt|link.txt|dangling.txt)
      return 0 ;;
    *) return 2 ;;
  esac
}

validate_file() {
  local root=$1 name=$2 path resolved size
  path="$root/input/$name"
  if [[ -L $path || ! -f $path || ! -r $path ]]; then
    resource_error "unavailable file: $name"
    return 1
  fi
  if ! resolved=$(realpath -e -- "$path"); then
    resource_error "cannot resolve file: $name"
    return 1
  fi
  if [[ $resolved != "$path" ]]; then
    resource_error "unexpected resolved path: $name"
    return 1
  fi
  if ! size=$(stat -c '%s' -- "$path"); then
    resource_error "cannot inspect size: $name"
    return 1
  fi
  # stat produces decimal bytes in the admitted GNU environment.
  # Reject unexpected representations before arithmetic comparison.
  if [[ ! $size =~ ^(0|[1-9][0-9]{0,3})$ ]] || [[ $size -gt 1024 ]]; then
    resource_error "size exceeds limit or is invalid: $name"
    return 1
  fi
  return 0
}

main() {
  local OPTIND=1 OPTARG opt label=preview seen=0
  local root script_path input_root name prior line status
  local -a selected=() records=()

  if [[ $# -eq 1 && $1 == -h ]]; then
    usage
    return $?
  fi
  while getopts ':hn:' opt; do
    case "$opt" in
      n)
        if [[ $seen -ne 0 ]]; then
          usage_error 'duplicate label option'; return 2
        fi
        label=$OPTARG
        seen=1 ;;
      h) usage_error 'help must be standalone'; return 2 ;;
      :) usage_error 'missing option value'; return 2 ;;
      \?) usage_error 'unknown option'; return 2 ;;
    esac
  done
  shift "$((OPTIND - 1))" || return 2
  if [[ ! $label =~ ^[A-Za-z0-9][A-Za-z0-9_-]{0,15}$ ]]; then
    usage_error 'invalid label'; return 2
  fi
  if [[ $# -lt 1 || $# -gt 4 ]]; then
    usage_error 'expected one to four operands'; return 2
  fi

  # Validate the whole argument vector before accessing fixture paths.
  for name in "$@"; do
    if ! allowed_name "$name"; then
      usage_error 'unauthorized filename'; return 2
    fi
    for prior in "${selected[@]}"; do
      if [[ $prior == "$name" ]]; then
        usage_error 'duplicate operand'; return 2
      fi
    done
    selected+=("$name")
  done

  # Require this script in the current, physical laboratory root.
  if ! root=$(pwd -P); then
    resource_error 'cannot determine workspace'; return 1
  fi
  if [[ -L ${BASH_SOURCE[0]} ]] || ! script_path=$(realpath -e -- "${BASH_SOURCE[0]}"); then
    resource_error 'invalid script location'; return 1
  fi
  if [[ $script_path != "$root/preview.sh" || -L $root/input || ! -d $root/input ]]; then
    resource_error 'invalid workspace or input directory'; return 1
  fi
  if ! input_root=$(realpath -e -- "$root/input") || [[ $input_root != "$root/input" ]]; then
    resource_error 'invalid resolved input directory'; return 1
  fi
  for name in "${selected[@]}"; do
    validate_file "$root" "$name" || return $?
  done

  # Read only after every selected name and file passes validation.
  for name in "${selected[@]}"; do
    if line=$(head -n 1 -- "$input_root/$name"); then
      records+=("$label | $name | $line")
    else
      status=$?
      printf 'reader error: %s\n' "$name" >&2
      return "$status"
    fi
  done
  # Return printf's status. No file is opened for writing by this CLI.
  printf '%s\n' "${records[@]}"
}

main "$@"
exit $?
SCRIPT
bash -n preview.sh
printf 'syntax status=%s\n' "$?"
```

Expected `syntax status=0`. If the parser reports an error, inspect the source and correct it before running. A syntax check does not establish correct semantics. Bash can execute a readable script without adding the executable bit when invoked with `bash preview.sh`; the shebang declares the intended Linux interpreter for direct execution if permission is granted. This lab does not require that change. Do not use `chmod 777`.

### 7.1 Walk through the implementation

`main` owns parsing and request execution. `local OPTIND=1` gives the parser a fresh state. The help branch checks exactly one `-h` and avoids all workspace access. The `while` condition asks the builtin for the next option; the `case` branches interpret the option and handle parser errors. The label regex uses a fixed pattern under the C locale. It never uses the supplied label as a regex or arithmetic expression. After `shift`, the script validates count before the operand loop. Duplicate detection compares each name against the accepted array so that a repeat cannot produce a repeated record. The array has at most four entries. The inner loop is bounded by the number of already accepted names.

`allowed_name` is a pure predicate: no path lookup, stdout or global state changes. The result of the function controls a branch. `validate_file` assumes the caller passed an already-authorized name and a verified physical root. It checks link status and file type before resolution. `realpath -e` requires the path to exist and gives the canonical physical path; comparing it with the intended path catches unexpected resolution within the stable fixture. A lexical prefix match alone is insufficient: it may match a sibling directory with a similar prefix. Here equality of the entire expected canonical path avoids that ambiguity. The script does not accept arbitrary canonicalized filenames and then declare them authorized. The workspace identity check is a convenience constraint, not a cryptographic proof of authorization; a malicious copy of the script in a different tree would not be made safe by that check.

The file size guard uses a fixed decimal format and then numeric comparison; `||` short-circuits so malformed input is not evaluated as arithmetic. `-r` predicts readability under current credentials but cannot guarantee later successful open or read. Checked `head` assignment detects a later reader failure. `records` stores formatted values only; they are never executed as commands. The final `printf` uses a fixed format, so `%` in a value would be data, not a new format instruction. Its status becomes the main function's status and then the script's process status. The reader and output errors are intentionally not hidden by a later `echo done`.

This code assumes a clean trusted Bash invocation, short ASCII fixtures with no embedded NUL or separator, stable ownership and directory contents, and trusted `head`, `realpath`, `stat`. It does not guarantee atomic checks and use under hostile concurrency, hard-link containment, a strict byte count if a file grows during reading, arbitrary binary record preservation, or authorization based solely on a file's existence. Those are later engineering/security concerns; do not overclaim this introductory implementation.

## 8. Guided verification and negative tests

### G6 — Direct successful and failed requests

Run separately. Predict the actual output and capture each status immediately. Expected diagnostic lines come from the script's contract, not the display order of a terminal merging two streams.

```bash
bash preview.sh sample.txt
printf 'status=%s\n' "$?"
bash preview.sh -n run-7 -- '-note.txt' 'with space.txt' 'star*.txt'
printf 'status=%s\n' "$?"
bash preview.sh empty.txt
printf 'status=%s\n' "$?"
```

Expected:

```text
preview | sample.txt | alpha
status=0
run-7 | -note.txt | dash one
run-7 | with space.txt | space one
run-7 | star*.txt | literal star
status=0
preview | empty.txt | 
status=0
```

The empty-file record ends in a space followed by LF. It is not “missing data due to failure.” Check exact bytes rather than visually guessing trailing whitespace.

```bash
bash preview.sh sample.txt missing.txt > logs/probe.out 2> logs/probe.err
status=$?
printf 'status=%s stdout-bytes=%s\n' "$status" "$(stat -c '%s' -- logs/probe.out)"
cat -- logs/probe.err
bash preview.sh sample.txt sentinel.txt > logs/probe.out 2> logs/probe.err
status=$?
printf 'status=%s stdout-bytes=%s\n' "$status" "$(stat -c '%s' -- logs/probe.out)"
cat -- logs/probe.err
```

Expected:

```text
status=1 stdout-bytes=0
resource error: unavailable file: missing.txt
status=2 stdout-bytes=0
usage error: unauthorized filename
```

Although the first operand is valid, no record is published. The shell creates or truncates the two explicitly named capture files before executing the script; this is a deliberate caller-side write in `logs`, not a CLI write. Never interpret “read-only CLI” as meaning that the command line containing redirections has no side effects.

### G7 — Build an independent expected-result checker

Use literal expected values derived from the fixture specification rather than constructing expected output with the script under test. The test function below captures stdout and stderr separately, compares exact bytes and checks the status. Each call supplies a case name, expected status, expected stdout, expected stderr and the actual argument vector. Here `$'...'` is Bash's ANSI-C quoting for explicit LF bytes; `''` denotes an empty expected stream. The test function writes only four named files under `logs`, reusing them intentionally after each result is inspected. Run from the same lab root. This is a test helper in the lab shell, not part of the CLI.

```bash
check_case() {
  local title=$1 expected_status=$2 expected_out=$3 expected_err=$4 actual
  shift 4
  printf '%s' "$expected_out" > logs/expected.out || return 1
  printf '%s' "$expected_err" > logs/expected.err || return 1
  bash preview.sh "$@" > logs/actual.out 2> logs/actual.err
  actual=$?
  if [[ $actual -eq $expected_status ]] &&
     cmp -s -- logs/expected.out logs/actual.out &&
     cmp -s -- logs/expected.err logs/actual.err; then
    printf 'PASS %s status=%s\n' "$title" "$actual"
    return 0
  fi
  printf 'FAIL %s expected=%s actual=%s\n' "$title" "$expected_status" "$actual" >&2
  return 1
}
```

The helper returns 0 only when all three independent checks match. If any case fails, stop, preserve its four files, inspect bytes using a safe viewer, and fix the root cause. Do not change the expected result just to make a test green. Use `cmp` without `-s` for first-difference diagnostics on the known captures. Do not submit a table containing only PASS labels: include the actual status and evidence of both stream comparisons. The test helper does not capture unexpected program side effects; section 11 checks those separately.

```bash
check_case default 0 $'preview | sample.txt | alpha\n' '' sample.txt
check_case space 0 $'preview | with space.txt | space one\n' '' 'with space.txt'
check_case dash 0 $'preview | -note.txt | dash one\n' '' -- -note.txt
check_case literal-star 0 $'preview | star*.txt | literal star\n' '' 'star*.txt'
check_case label 0 $'run-7 | sample.txt | alpha\n' '' -n run-7 sample.txt
check_case attached-label 0 $'run7 | sample.txt | alpha\n' '' -nrun7 sample.txt
check_case ordered 0 $'preview | -note.txt | dash one\npreview | sample.txt | alpha\n' '' -- -note.txt sample.txt
check_case empty-file 0 $'preview | empty.txt | \n' '' empty.txt
```

Expected eight PASS lines, status 0 in every line. `-nrun7` is the attached form of the required short-option value. The delimiter is consumed by the parser, not passed to the file-reader. The name containing an asterisk must remain literal at the invoking shell. The expected record order is intentionally not alphabetical.

```bash
check_case no-args 2 '' $'usage error: expected one to four operands\n'
check_case unknown-option 2 '' $'usage error: unknown option\n' -z sample.txt
check_case missing-value 2 '' $'usage error: missing option value\n' -n
check_case empty-label 2 '' $'usage error: invalid label\n' -n '' sample.txt
check_case invalid-label 2 '' $'usage error: invalid label\n' -n 'bad label' sample.txt
check_case duplicate-label 2 '' $'usage error: duplicate label option\n' -n a -n b sample.txt
check_case mixed-help 2 '' $'usage error: help must be standalone\n' -h sample.txt
check_case excessive 2 '' $'usage error: expected one to four operands\n' sample.txt 'with space.txt' empty.txt 'star*.txt' sample.txt
check_case duplicate 2 '' $'usage error: duplicate operand\n' sample.txt sample.txt
check_case empty-operand 2 '' $'usage error: unauthorized filename\n' ''
check_case traversal 2 '' $'usage error: unauthorized filename\n' '../sample.txt'
check_case absolute 2 '' $'usage error: unauthorized filename\n' "$lab/input/sample.txt"
check_case sentinel 2 '' $'usage error: unauthorized filename\n' sample.txt sentinel.txt
check_case late-option 2 '' $'usage error: unauthorized filename\n' sample.txt -n x
check_case unprotected-dash 2 '' $'usage error: invalid label\n' -note.txt
```

Expected 15 PASS lines with status 2. The last test needs careful analysis: `-note.txt` begins with recognized option `-n`, so `getopts` consumes `ote.txt` as its attached value. That label is invalid because of the dot. An oracle that predicted `unknown option` would be wrong even though it predicted status 2 correctly. Verify the diagnostic, not only the code.

A leading-hyphen filename is valid only when passed as an operand. The safe invocation `-- -note.txt` was already tested; the negative example is intentionally an invalid request, not a suggestion to parse options by guessing their meanings.

```bash
check_case missing 1 '' $'resource error: unavailable file: missing.txt\n' missing.txt
check_case link 1 '' $'resource error: unavailable file: link.txt\n' link.txt
check_case dangling 1 '' $'resource error: unavailable file: dangling.txt\n' dangling.txt
check_case unreadable 1 '' $'resource error: unavailable file: blocked.txt\n' blocked.txt
check_case late-missing 1 '' $'resource error: unavailable file: missing.txt\n' sample.txt missing.txt
check_case late-unknown 2 '' $'usage error: unauthorized filename\n' missing.txt sentinel.txt
```

Expected six PASS lines if permission admission succeeded. The final case proves the name-validation phase completes before the file-validation phase. Even though `missing.txt` is unavailable, the unauthorized operand is rejected first. The dangling-link case is distinct from a regular missing file, but both are rejected with the same resource-status contract. The diagnostic contains only a previously admitted name.

### G8 — Empty glob and help

An unmatched wildcard normally remains as a literal word; `nullglob` instead removes it. Use a separate subshell so option changes do not escape the experiment. The `empty/` directory was deliberately created empty. Never use a glob over a real dataset to drive this exercise. The first array expansion represents zero operands, not one empty string.

```bash
(
  shopt -s nullglob
  files=(empty/*.txt)
  printf 'glob count=%s\n' "${#files[@]}"
  check_case empty-glob 2 '' $'usage error: expected one to four operands\n' "${files[@]}"
)
```

Expected `glob count=0` and `PASS empty-glob status=2`. If the directory was not empty, stop and inspect the workspace instead of deleting its contents. Quoting the pattern at collection time would prevent expansion and invalidate this experiment; quoting the array expansion at invocation time preserves the resulting argument list.

```bash
printf '%s\n' \
  'Usage: bash preview.sh [-n LABEL] [--] FILE [FILE ...]' \
  '       bash preview.sh -h' \
  'LABEL: 1-16 ASCII letters/digits/_/-, begins alphanumeric; default preview.' \
  'One to four distinct files; options precede operands.' \
  'Names: sample.txt, with space.txt, -note.txt, star*.txt, empty.txt,' \
  '       blocked.txt, missing.txt, link.txt, dangling.txt.' \
  'Last four are deliberate failure fixtures. Run from the lab root.' > logs/help.expected || exit 1
bash preview.sh -h > logs/help.actual 2> logs/help.err
status=$?
if [[ $status -eq 0 && ! -s logs/help.err ]] && cmp -s -- logs/help.expected logs/help.actual; then
  printf 'help contract verified\n'
else
  printf 'help contract FAILED\n' >&2
fi
```

Expected `help contract verified`. The expected help text is explicitly specified rather than obtained by invoking the same help function twice. Help must not read a fixture or require a working input directory.

### G9 — Location rejection and help outside the workspace root

Use the existing empty directory as a different working directory; do not move the script or read unrelated paths. The only script accessed is the previously created lab file. The capture paths remain inside the lab.

```bash
(
  cd -- "$lab/empty" || exit 1
  bash "$lab/preview.sh" sample.txt > "$lab/logs/probe.out" 2> "$lab/logs/probe.err"
  status=$?
  printf 'wrong-root status=%s stdout-bytes=%s\n' "$status" "$(stat -c '%s' -- "$lab/logs/probe.out")"
  cat -- "$lab/logs/probe.err"
  bash "$lab/preview.sh" -h > "$lab/logs/help.actual" 2> "$lab/logs/help.err"
  status=$?
  if [[ $status -eq 0 && ! -s $lab/logs/help.err ]] && cmp -s -- "$lab/logs/help.expected" "$lab/logs/help.actual"; then
    printf 'help outside root verified\n'
  fi
)
```

Expected:

```text
wrong-root status=1 stdout-bytes=0
resource error: invalid workspace or input directory
help outside root verified
```

Your current lab shell remains in the original root because the directory change was inside parentheses. Help is a special non-mutating operation; normal data access requires the admitted workspace. The test checks the intended location, not an attempt to read an external file.

## 9. Troubleshooting and engineering review

| Symptom | Likely reason and safe diagnostic | Corrective action |
|---|---|---|
| Syntax error near `fi`, `done` or `esac` | Missing closure earlier in source; `bash -n preview.sh` | Inspect matching constructs; fix and repeat parsing |
| `[[` or array syntax fails under `sh` | Wrong interpreter | Invoke admitted Bash explicitly |
| `with space.txt` becomes two operands | Caller omitted quoting or script expanded `$@` unquoted | Inspect the argument vector with G1; quote at both boundaries |
| A literal asterisk admits other names | Pattern in `case` was not quoted | Quote the literal pattern and retest unauthorized names |
| Dash filename is parsed as option | No `--` before operands | Use documented delimiter; do not disable all validation |
| Empty request appears as one word | Unmatched glob remains literal, or `"${array[*]}"` used | Inspect count and `nullglob` locally; use quoted `[@]` |
| Missing label appears to consume `-h` | Required option argument consumes next word | Validate label semantically; reject mixed/invalid input |
| Second parse behaves unexpectedly | `OPTIND` reused in same shell | Reset it in the correct function scope |
| Valid-looking file rejected | Wrong root, link, unreadable file, wrong name or size | Inspect only known path using `stat`, `-L`, `realpath -e`; never loosen the allowlist just to pass |
| Function prints `2` but script succeeds | Output confused with status | Use `return 2` and inspect `$?` immediately |
| Error shown but caller sees zero | Last successful command masked failure | Save status before logging; explicit `return`/`exit` |
| Unexpected partial records | Publication began before validation/reading finished or downstream output failed | Separate validation, staging and publication; check status; do not consume partial data |
| cmp fails though terminal text looks equal | Trailing newline, spaces or incorrect record order | Compare exact bytes and expected LF contract |
| Parent environment seems changed | Sourced script or ran scratch settings outside lab | Use explicit child invocation; stop and restore only known lab settings |

Explain the design trade-off: full prevalidation plus in-memory staging makes the interface predictable for small data, but increases memory and delays the first result. Streaming gives early results but must define partial-result semantics. A large dataset, structured records, concurrency, strong filesystem containment or transaction guarantees usually warrants a different design and later tools. Do not implement those here. Lab 07 deepens syntax checks, tracing, cleanup traps and static analysis. An AI-generated script is not verified merely because it looks similar to this one; require independent tests and explain the branch structure without AI assistance.

## 10. Independent practical assessment — no supplied solution

Use a fresh private workspace, not the guided one. Complete the guided preservation/cleanup procedure in sections 11–12 first, or retain the guided workspace safely for comparison and start a new admitted shell. Use the same clean-shell admission and `umask 077`. The following is fixture setup only; it intentionally does not implement the independent CLI or its tests. Use a separate variable `practice` and check its identity before any writes.

```bash
[ "$(id -u)" != 0 ] || exit 1
umask 077
practice=$(mktemp -d -- "$HOME/linux-lab06-independent.XXXXXXXX") || exit 1
cd -- "$practice" || exit 1
[ "$(pwd -P)" = "$practice" ] || exit 1
mkdir -- input output logs empty || exit 1
printf 'iris\nlotus\n' > input/train.txt || exit 1
printf 'red fox\nblue bird\n' > 'input/validation set.txt' || exit 1
printf 'holdout\nsecond\n' > input/-hold.txt || exit 1
printf 'literal question\nnext\n' > 'input/q?.txt' || exit 1
printf 'DO NOT READ\n' > input/guard.txt || exit 1
: > input/blank.txt || exit 1
ln -s -- train.txt input/alias.txt || exit 1
```

Independent contract: keep the same basic interface and four-operand limit, but change the default label to `AUDIT` and require labels of 1–12 ASCII characters (first character an uppercase letter, remaining characters uppercase letters, digits or underscore). The chosen format is `LABEL :: FILE :: FIRST-LINE`. New allowlist: `train.txt`, `validation set.txt`, `-hold.txt`, `q?.txt`, `blank.txt`, `absent.txt`, `alias.txt`. `absent.txt` deliberately does not exist; `alias.txt` is a symlink. `guard.txt` must not be previewed. Retain standalone `-h`, duplicate rejection, status contract, no writes to input or output, bounded first-line reads, location and link checks, explicit quoting, staged publication and no record on a rejected request. Update help to match the new grammar.

Tasks (complete without a generated solution):

1. Draw your own decision-flow diagram with validation, data access and publication phases. State the input/output and status contracts, including the new default and length limit. Identify trusted and untrusted values and maximum work.
2. Write an independent `preview.sh` using a validation function, `getopts`, `case`, an indexed array, a bounded loop and explicit statuses. Use an approved editor. Reuse concepts, not an unchanged copy of the guided implementation. Include comments explaining why boundaries matter.
3. Implement new label behavior and adjust help. Test the default, valid override, attached option, maximum label length and a one-character overflow; reject lowercase user-supplied labels, empty label and mixed help. Distinguish an option value from an operand.
4. Derive exact expected outputs independently from the new fixture bytes; test one and four valid names, a whitespace name, a leading dash, a literal question mark, empty file, argument order and zero operands from a genuinely empty glob. Ensure duplicates and more than four operands reject.
5. Test unknown option, missing value, extra operands, unknown readable guard, missing allowlisted file, symlink, path traversal and an absolute-path operand. Use only synthetic paths. Test a valid first operand followed by a failing operand; verify no stdout records and no changes to inputs or output.
6. Save an independent regression table with expected/observed status, stdout, stderr, actual comparison result and file-state verification. Deliberately introduce one harmless syntax mistake in a *separate named scratch copy* of your script, use parsing to detect it, then correct it and rerun. Do not execute malformed or unknown code. Remove only the scratch copy after review.
7. Modify one label rule intentionally (e.g. change the maximum length from 12 to 10 while retaining the other rules). Update the contract, help and independent expected-result table first; rerun all cases, including old valid cases that should now reject. Record which results changed and why. Do not make a failing test pass by deleting it.
8. Produce a local `README.md`, script and sanitized test table describing how to reproduce the interface, versions, admission steps, limitations, result verification and cleanup. Demonstrate the script and explain each branch without consulting the guided solution or AI. Independently prove the input preservation and clean the workspace only after capturing evidence.

The independent README is a learner artifact inside this private workspace, not another curriculum file. The source roadmap calls for a script, README and test table. These instructions specify what to produce but intentionally do not supply the complete independent script, exact test commands or finished evidence. If you are blocked, revise the owning lesson and request a hint after attempting the task. Mark missing live work pending rather than filling in plausible output.

## 11. Evidence, technical reasoning and independent verification

Return to the guided lab root only after checking the exact previously recorded path. The following verification assumes its variables `lab`, `protected`, `objects` are still defined in the guided shell. If you exited, reconstruct the arrays from section 4 and verify the recorded directory manually before executing any cleanup. The commands write only new named after-state manifests inside `logs`. The comparison is independent of `preview.sh`.

```bash
[ "$(pwd -P)" = "$lab" ] || exit 1
sha256sum -- "${protected[@]}" > logs/after.sha || exit 1
stat -c '%d:%i %a %h %s %n' -- "${objects[@]}" > logs/after.stat || exit 1
if cmp -s -- logs/before.sha logs/after.sha && cmp -s -- logs/before.stat logs/after.stat; then
  printf 'input hashes and metadata unchanged\n'
else
  printf 'input preservation FAILED; retain workspace\n' >&2
fi
```

```bash
if [[ $(readlink -- input/link.txt) == sample.txt && $(readlink -- input/dangling.txt) == missing.txt && ! -e input/missing.txt && ! -L input/missing.txt ]]; then
  printf 'link targets and missing path unchanged\n'
fi
(
  shopt -s nullglob dotglob
  produced=(output/*)
  printf 'output entries=%s\n' "${#produced[@]}"
  if [[ ${#produced[@]} -eq 0 ]]; then printf 'output directory unchanged\n'; fi
)
```

Expected: `input hashes and metadata unchanged`, `link targets and missing path unchanged`, `output entries=0`, `output directory unchanged`. Require all four observations. `dotglob` includes hidden entries in the controlled inventory. The manifests do not include access time or enforce preservation against concurrent adversarial changes. They cover the named input objects; review `ls -la -- input output empty` against the initial inventory to detect unexpected extra objects. All captured logs are deliberate caller/test-helper writes. If the input differs, stop, preserve evidence and do not delete the modified fixture to conceal the failure.

The protected unreadable fixture is checked for identity and permissions in the before/after metadata. At cleanup you will restore its original owner read permission and compare its content against the known literal `blocked` plus LF. That is a separate content check, not a claim that its bytes were hashed while unreadable.

### Evidence package

Use a local document or plain Markdown table. Do not publish raw private paths, user names, hostnames, terminal logs, environment variables, secrets or screenshots containing unrelated material. Replace the workspace suffix with a neutral token in shared copies while retaining exact local evidence. Preserve actual test statuses, byte values and diagnostic categories. Clearly mark expected, observed, documented-only and not tested separately. Evidence from authoring tests is not your evidence of mastery.

| Evidence ID | Required item | Acceptance evidence |
|---|---|---|
| E01 | Admission and version inventory | Normal-user check, trusted utilities, admitted physical workspace, Bash and GNU versions |
| E02 | CLI contract and control-flow drawing | Each decision, validation boundary, error and publication stage labeled |
| E03 | Guided script and component predictions | Script source, parser success, G1–G5 observations |
| E04 | Positive matrix | Expected and actual bytes for default, label, order, special names, empty file and help |
| E05 | Negative matrix | Each representative usage/resource failure, actual status and stderr, empty stdout, accurate diagnostic oracle |
| E06 | Preservation and scope | Before/after manifest comparisons, no additional input or output entries, link targets unchanged |
| E07 | Independent deliverables | Own script, README, test table, fresh fixture manifest, explanation and label-rule regression |
| E08 | Cleanup | Confirm exact targets, permission restoration, no unexplained artifacts, workspace removed or retained with reason |

In addition to the guided script and test table, prepare a short guided README recording the invocation, accepted names, label grammar, status contract, exact test procedure, platform and known limitations. Save it with your sanitized evidence in an approved local location; if you choose to put it inside the lab, explicitly include that new owned file in your cleanup inventory after preserving the evidence. Do not add a second curriculum file.

For each test, use a row with `case ID | prediction | expected status | observed status | expected stdout bytes | observed stdout comparison | expected diagnostic | observed diagnostic comparison | state check | result`. Record an observed nonzero status for an intentionally invalid CLI request as a PASS only if the specified result matches. A syntax check, green test table or author's sample output is not enough on its own. Keep the oracle independent of implementation, and do not let an automated tool rewrite expected tests to match a broken script.

### Technical reasoning questions (answer before checking the lesson)

1. Why is the caller responsible for quoting a wildcard before Bash constructs the script's argument vector?
2. What is the distinction between a zero-length string and zero positional parameters?
3. Explain how `OPTIND` and `shift` behave after `-n value -- name`.
4. Why might an option parser consume `-h` as a value, and what independent validation must follow?
5. Why must the literal `star*.txt` case pattern be quoted? What does `nocasematch` change?
6. Why does `allowed_name` produce no normal output but still return useful information?
7. Why must the outer validation loop finish before `realpath` or `head` is called on any operand?
8. What is the difference between `-f`, `-L` and `-e` for a dangling symlink?
9. Why does a successful `-r` test not guarantee a successful subsequent read?
10. Why does a quoted absolute path remain unauthorized if it is not in the allowlist?
11. What changes if you publish each record as soon as it is read? How would a caller distinguish partial results?
12. Explain why `printf '%s\n' "$value"` is safer than using the value as a format string.
13. Why can `bash -n` pass when a script incorrectly returns success for a missing file?
14. Why are checksum equality, file metadata equality and output-directory emptiness separate evidence checks?
15. What prevents unbounded array growth in this lab, and what risks remain outside the stable fixture assumption?
16. Explain why a changed label grammar requires updated help, boundary tests and regression evidence.

## 12. Cleanup, rollback and recovery

Before removing anything, preserve the learner script, README and sanitized test evidence in an approved location if needed. Do not copy raw personal data. In the guided workspace verify the final manifests, known inventory and current physical directory. The `blocked.txt` file was created by you and deliberately changed to mode 200; restore just its owner read permission, compare with the known bytes, and verify mode 600. Do not restore permissions on any unrelated object. If any target has unexpected identity or is a link where a regular file was expected, stop. The guide assumes stable filesystem conditions; do not attempt cleanup during concurrent modifications.

```bash
[ "$(pwd -P)" = "$lab" ] && [ -f input/blocked.txt ] && [ ! -L input/blocked.txt ] || exit 1
chmod u+r -- input/blocked.txt || exit 1
printf 'blocked\n' > logs/blocked.expected || exit 1
if cmp -s -- logs/blocked.expected input/blocked.txt && [[ $(stat -c '%a' -- input/blocked.txt) == 600 ]]; then
  printf 'blocked fixture restored and bytes verified\n'
else
  printf 'blocked fixture verification FAILED\n' >&2
fi
ls -la -- input output logs empty
```

If any verification is not successful, retain the workspace and inspect; do not proceed. The original four directories and all named files should match the inventory. The following removal is explicit and nonrecursive. `rm --` handles leading hyphens safely; symlinks themselves are removed rather than followed. `rmdir` refuses nonempty directories. These commands assume the listed guided blocks have all been run; if a file was not created, inspect and revise the removal list of *your own* fixture rather than using a broad wildcard or forcing deletion. No original personal file belongs in this list. In a real interactive session you can use `rm -i` with individual confirmations instead; do not pipe automatic confirmation responses into destructive commands.

```bash
[ "$(pwd -P)" = "$lab" ] || exit 1
rm -- input/sample.txt 'input/with space.txt' input/-note.txt 'input/star*.txt' input/sentinel.txt input/empty.txt input/blocked.txt input/link.txt input/dangling.txt preview.sh logs/before.sha logs/before.stat logs/after.sha logs/after.stat logs/probe.out logs/probe.err logs/expected.out logs/expected.err logs/actual.out logs/actual.err logs/help.expected logs/help.actual logs/help.err logs/blocked.expected || exit 1
rmdir -- input output logs empty || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$lab" || exit 1
if [[ ! -e $lab && ! -L $lab ]]; then printf 'guided workspace removed\n'; fi
```

The last line should confirm removal. `rmdir` is not a guarantee that every prior step succeeded; explicit status checks guard the sequence. If cleanup fails, record which named artifacts remain and diagnose individually. Never use `rm -rf` or expand the deletion scope to eliminate an unexpected artifact. If a setup failed before a manifest existed, preserve and inspect the incomplete lab rather than applying the entire deletion list blindly. For the independent fixture, construct your own precise cleanup inventory from the artifacts you actually created and repeat the same preservation logic. This is part of the assessment, not a supplied solution. If you need to retain the workspace for evaluation, record its location locally and mark cleanup pending. Exit the dedicated lab shell using `exit` only after returning to a safe location; your original parent environment should not be modified.

## 13. Acceptance criteria and mastery review

Score actual learner evidence, not the expected output text in this guide. Suggested rubric (100 points):

| Capability | Points | Measurable criterion |
|---|---:|---|
| Admission, authorization and fixture | 10 | Correct normal-user scope and baseline inventory, no real configuration or data access |
| Argument/option reasoning and control-flow design | 20 | Correct parser index, shift, help, label validation and diagram |
| Functions, tests, arrays and bounded loops | 20 | Working implementation, return statuses, literal name checks and ordered records |
| Positive and negative functional verification | 20 | Exact stream comparisons and status for all applicable matrix cases including missing, space, dash, literal wildcard, symlink, extra operands and empty glob |
| Independent script and label-rule regression | 20 | Own README/script/test table, independent implementation, revised contract, rerun all tests and explain without assistance |
| Preservation, evidence integrity and cleanup | 10 | Original bytes/metadata/link targets unchanged, output empty, exact release or documented pending reason |
| Total | 100 | Suggested threshold 85/100 plus all mandatory gates |

Mandatory gates: authorized normal-user private environment; no unauthorized reads or writes; actual valid-case output and status; invalid input rejected before opening unauthorized paths; no unquoted argument splitting; correct option and label behavior; all applicable negative cases with expected nonzero status and diagnostics; independent implementation and changed label behavior with regression rerun; independently verified fixture and output inventory; honest evidence and scoped cleanup. If a permission test or required tool is unavailable, record it pending, not passed. Passing a numeric threshold cannot compensate for violating a safety gate or failing independent practice. A read-only CLI under these lab conditions does not establish security in production. The independent tasks are not graded until you execute and explain them.

You are ready for Lab 07 when you can reconstruct the argument-processing flow, reason about each status and input boundary, write and test a new bounded CLI without the guide, and defend the changes using evidence rather than memorized command sequences. Record unresolved topics and revisit the owning lessons before continuing.
