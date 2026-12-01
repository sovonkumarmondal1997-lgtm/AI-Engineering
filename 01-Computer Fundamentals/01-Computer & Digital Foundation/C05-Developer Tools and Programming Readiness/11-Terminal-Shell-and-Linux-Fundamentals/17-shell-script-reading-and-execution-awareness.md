# 17 — Shell-Script Reading and Execution Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](16-package-installation-and-updates-from-trusted-sources.md) · [Laboratory orientation](Labs/README.md)

> **Mandatory safety boundary:** Read and execute only the exact supplied Case G script, using the approved ordinary-user Bash environment and explicit interpreter invocation described below. Do not source it, make it executable, run unknown scripts, download executable content, modify shell profiles, alter PATH, install software, or elevate privileges. Syntax validity, file ownership and executable permission are not safety guarantees. If the environment, source bytes, path, ownership, or dependencies cannot be established, stop and use the paper trace. No real logs, secrets, system directories or production workloads are part of this exercise.

## 1. Introduction, prerequisites and learning outcomes

### 1.1 Why store commands in a script?

In Lessons 06–10 you inspected a log, selected records and assembled a three-command severity-count pipeline. Typing those commands repeatedly makes it easy to omit a field, select an incorrect file or forget a failure check. A shell script is a text file containing instructions written in a shell's language. A compatible interpreter reads and evaluates those instructions. Scripts make a reviewed sequence repeatable, but repeatability can reproduce errors as effectively as correct behavior.

Consider a teammate who asks for a severity summary of a small known sample log. A useful script should answer four questions: what input is accepted, what operations occur, what result is expected, and what indicates a failure? In this module, you will read an already supplied implementation and test its behavior. You are not expected to design a general-purpose log parser or learn programming syntax beyond the constructs required to read this example.

### 1.2 Recall before beginning

| Earlier topic | Required knowledge |
|---|---|
| Modules 08 and 10 | Processes, environment inheritance, file descriptors, paths, file metadata and integrity |
| Lessons 01–05 | Shell versus terminal, trusted environment, path navigation, safe file operations |
| Lessons 06–08 | Text inspection, matching, field extraction, sorting and duplicate counts |
| Lessons 09–10 | stdout, stderr, exit status, pipelines, pipefail, redirection |
| Lessons 11–13 | Quoting, argument boundaries, environment, command resolution, permissions |
| Lessons 14–16 | Bounded observations, owned processes, trusted dependencies and no unnecessary installation |

If you cannot explain why `cut -d '|' -f 2` selects severity, how `sort` and `uniq -c` cooperate, or why a successful final pipeline stage can hide an earlier failure, revisit the corresponding lesson before execution.

### 1.3 Outcomes and depth

| Depth | Learning outcome |
|---|---|
| M | Distinguish a script, its interpreter, its filename, executable permission and source text. |
| M | Distinguish explicit interpreter invocation from direct execution and sourcing. |
| M | Read every line of the supplied script, including argument guards, file tests, diagnostics and pipeline. |
| M | Inspect script integrity, dependency identity, workspace, input format, environment and resource limits before execution. |
| M | Explain why a syntax check is neither an execution test nor a security review. |
| M | Predict, observe and independently verify valid and invalid argument behavior, stdout, stderr and exit status. |
| M | Preserve source files and correctly verify a fresh optional redirected report. |
| A | Understand shebang portability, interpreter differences, environment risks and simple conditionals. |
| D | Defer loops, functions, robust automation, traps, retries, complex control flow, deployment scripting and general-purpose script engineering. |

M = mandatory mastery; A = awareness; D = deferred depth. Suggested study time: 2–3 focused hours within the module plan. The learner's evidence is separate from the expected outputs in this lesson.

## 2. Scripts, interpreters and execution models

### 2.1 From an interactive command to stored instructions

A terminal supplies an interface; a shell parses commands; an operating system provides processes and resource access. A script is not automatically an executable machine-code program. For the chosen Bash route, the Bash process reads text, recognizes shell grammar, expands arguments and runs built-ins or external programs. A script can start other processes, perform I/O, set variables or make decisions. Its effects depend on the code, inherited environment, privileges, filesystem, dependencies and invocation method.

```text
Interactive route:  learner -> terminal -> Bash -> command
Stored route:       learner -> terminal -> parent Bash
                                            |
                                      child interpreter
                                            |
                                      reads script text
                                            |
                                 built-ins / external tools
                                            |
                                 stdout, stderr, exit status
```

A script normally runs in a noninteractive interpreter when invoked as a file. It need not prompt for input. This script has a finite named file input and no interactive reads. Shell syntax is not universal: Bash `[[ ... ]]` is not required in POSIX `sh`. Do not infer that a `.sh` filename is compatible with every shell.

### 2.2 Shebang, extension and executable permission

A shebang is an interpreter marker at the start of a file, e.g. `#!/bin/bash`. On Linux, a supported direct executable-script invocation uses the interpreter path from the marker. The file must satisfy the relevant execution/access checks, the interpreter must exist and be usable, and system policy can impose further restrictions. The shebang is not a portable guarantee on every OS. A UTF-8 BOM or CRLF line ending can interfere with shebang recognition or the interpreter pathname on some systems. On the selected LF fixture no such issue exists.

A filename extension is a naming convention. Renaming a text file to `.sh` does not grant execute permission, validate syntax, select the interpreter in all environments, or establish provenance. Conversely, an executable script may have no extension. The executable bit authorizes a class of operation under the applicable access model; it does not certify code safety.

### 2.3 Invocation methods (conceptual comparison)

| Method | Interpretation | Permission / context | Lesson policy |
|---|---|---|---|
| `bash scripts/report.sh logs/events.log` | Explicit Bash reads file; shebang treated as comment | Script normally needs read access, path traversal; Bash itself must be executable | Use only guarded invocation in §7 |
| `./scripts/report.sh logs/events.log` | Direct path; kernel interpreter mechanism if supported | Script executable, accessible interpreter and other policy checks | Paper-only; do not change mode |
| `. scripts/report.sh` or `source scripts/report.sh` | Shell reads commands in current execution environment | Can change cwd, options, variables or terminate current shell | Prohibited |
| `sh scripts/report.sh logs/events.log` | Interpreter selected by `sh` resolution | Not guaranteed Bash-compatible | Paper-only; do not test |

The first two can both run script instructions in a separate process during ordinary interactive invocation. Direct execution is not simply an alias for passing a filename to Bash: kernel interpreter resolution, permissions and file format matter. Explicit interpreter invocation does not require setting the sample file's execute bit. Do not exploit interpreter invocation to evade an administrative restriction. The approved exercise uses the interpreter deliberately because the fixture is owner-readable text.

Sourcing is a language operation, not a way to isolate code. If the sample is sourced and an invalid argument reaches `exit 2`, the current shell can terminate; a valid run can change the caller's `pipefail` state. These are paper-only consequences. Do not try them.

## 3. Script language reading toolkit

### 3.1 Recognize syntax without learning general programming

| Notation | Meaning in the chosen Bash context |
|---|---|
| `#` | Comment introducer where recognized by Bash grammar; not every literal hash character is a comment |
| `$0` | Script invocation name in this context; not necessarily an absolute path |
| `$#` | Number of positional arguments, excluding `$0` |
| `$1` | First positional argument, when present |
| `"$name"` | Quoted expansion of a shell variable |
| `if ...; then ...; fi` | Conditional execution: run body when condition succeeds; `fi` closes the construct |
| `[[ ... ]]` | Bash conditional expression; special grammar, not an ordinary external command |
| `-ne` | Integer inequality in conditional context |
| `!=` | String/pattern inequality in Bash conditional; literal RHS here has no wildcard |
| `\|\|` | Logical OR inside the conditional; short-circuit when left side is true |
| `!` | Negate conditional test |
| `-d`, `-f`, `-L` | Directory, regular-file and symbolic-link tests respectively |
| `>&2` | Duplicate stdout onto current stderr destination for this command |
| `exit 2` | End current script interpreter with status 2 |
| `\|` | Connect stdout to next stage's stdin |
| `LC_ALL=C sort` | Set locale for this invocation of sort |
| `set -o pipefail` | Set Bash pipeline-status behavior in the executing shell |

A condition succeeds or fails according to its rules; the if body is executed on success (status zero). `[[ ]]` does not perform ordinary unquoted word splitting and pathname expansion on its operands. Do not generalize this to ordinary command arguments; the preceding quoting lesson remains applicable. Here the comparison to `logs/events.log` is exact under the selected case-sensitive Bash profile. Inherited `nocasematch` would change matching behavior; the selected route requires it off, as well as ordinary Bash settings. There is no need to write a loop in this lesson. The utilities already handle finite lines of input.

### 3.2 Streams and status

```text
parent Bash
  | launches trusted interpreter with script path and arguments
  v
child Bash -> guards -> pipeline -> stdout (report)
                |          |
                +----------+------> stderr (diagnostics)
                |
                +-----------------> exit status returned to parent
```

An explicit `exit` ends the child immediately. When Bash reaches the end of this script normally, the status of its final pipeline becomes the script status. Pipefail makes the pipeline status the rightmost nonzero stage status, or zero when all succeed. A zero status still does not establish that the input was semantically correct or that the report answers the intended question. The parent must capture `$?` immediately; the next command changes it. `PIPESTATUS` in the parent does not expose every internal stage of a child script; inspect intermediate stages independently as learned in Lesson 10.

## 4. Exact Case G script and line-by-line reading

### 4.1 Authoritative source (read only; do not recreate or paste as commands)

This is the original 12-line, 414-byte UTF-8-compatible ASCII/LF fixture with a final newline. It was created during the Case G setup in Lesson 03. Do not replace it with a modified script. Its SHA-256 reference is `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452`.

```text
#!/bin/bash
# Print level counts for the one supplied fixture file.
if [[ $# -ne 1 || $1 != logs/events.log ]]; then
    printf '%s\n' 'usage: report.sh logs/events.log' >&2
    exit 2
fi
if [[ ! -d logs || -L logs || ! -f logs/events.log || -L logs/events.log ]]; then
    printf '%s\n' 'sample log missing or unsafe' >&2
    exit 2
fi
set -o pipefail
cut -d '|' -f 2 -- logs/events.log | LC_ALL=C sort | uniq -c
```

### 4.2 Read each line in sequence

| Line | Text or construct | Intent and effect |
|---:|---|---|
| 1 | `#!/bin/bash` | Interpreter marker for a compatible direct-execution route. For explicit Bash invocation it is a comment. |
| 2 | Comment | Documents the limited reporting purpose. Comments may be wrong; inspect code too. |
| 3 | `if [[ $# -ne 1 ... ]]; then` | Rejects an incorrect number of arguments or an argument unequal to the fixed relative filename. |
| 4 | `printf '%s\n' ... >&2` | Prints fixed usage message and LF to stderr. Format is constant. |
| 5 | `exit 2` | Stops execution before the remaining checks or pipeline. |
| 6 | `fi` | Ends first guard. |
| 7 | Second `if [[ ... ]]` | Rejects missing/wrong-type directory, directory link, missing/wrong-type file or file link. |
| 8 | `printf '%s\n' ... >&2` | Emits fixed unsafe/missing input message to stderr. |
| 9 | `exit 2` | Stops before text processing. |
| 10 | `fi` | Ends second guard. |
| 11 | `set -o pipefail` | Enables child Bash pipeline failure propagation. No parent option change on ordinary separate invocation. |
| 12 | `cut ...` then sort then uniq | Selects level, orders equal levels together, counts adjacent groups; final status comes from pipeline. |

The first condition has two tests joined by OR. One argument exactly equal to `logs/events.log` is required. For zero arguments the integer test is true, so Bash need not evaluate `$1`. The right side is a fixed string, not a general user-provided search pattern. The actual pipeline uses the literal path again; it does not interpolate `$1` into command text. Two arguments are rejected even if the first is correct.

The second condition contains four alternatives, evaluated left to right until a true one is found. `! -d logs` detects that the path does not resolve to a directory; `-L logs` also rejects a symlink to a directory. Likewise `! -f logs/events.log` and `-L logs/events.log` reject nonregular input and a symlink even if its target is regular. A dangling link fails the type test. These checks do not verify ownership, exact bytes, size, hard-link identity, all ancestors or resistance to races. The private, trusted workspace preflight is still necessary. Do not create unsafe objects to test the guard.

### 4.3 Read the final pipeline as a data transformation

```text
8 records in logs/events.log (185 bytes)
       |
       | cut -d '|' -f 2 -- logs/events.log
       v
INFO ERROR WARN INFO ERROR INFO ERROR WARN  (one value per line)
       |
       | LC_ALL=C sort
       v
ERROR ERROR ERROR INFO INFO INFO WARN WARN  (one value per line)
       |
       | uniq -c
       v
      3 ERROR
      3 INFO
      2 WARN
```

The delimiter is one literal pipe character inside quotes, not a shell pipeline operator. `-f 2` selects the second field and `--` ends options for GNU cut. `sort` uses the C locale to order lines; `uniq -c` prefixes adjacent group sizes. There are no quoted delimiters or multiline records in the fixture. The result is sorted by label, not by frequency. Count padding is presentation rather than a general structured schema. The total is 3 + 3 + 2 = 8. `cut`/`sort`/`uniq` must resolve to trusted compatible utilities. The fixture is ASCII and the parent locale is C. The script does not implement schema validation, max size, data sanitization or a complete failure contract for arbitrary logs.

### 4.4 Decision trace

```text
Start
  |
  v
Exactly one argument equal to logs/events.log?
  | no -> usage on stderr -> exit 2
  | yes
  v
logs is directory and not symlink;
logs/events.log is regular file and not symlink?
  | no -> missing/unsafe on stderr -> exit 2
  | yes
  v
Enable pipefail -> execute pipeline -> report on stdout
  |
  v
Return final pipeline status
```

The external safety gate precedes Start; internal checks are not the gate. The script makes no intended file changes, network requests, package transactions, elevation requests, loops or background jobs. It launches at most the finite pipeline's three utility stages, plus the interpreter, with small input. `sort` in general can use temporary files for larger workloads; the tiny approved fixture and trusted default settings avoid external sorting in this exercise. The claim of no intended writes is about this exact code and environment, not any possible execution environment.

## 5. Review safety before syntax or execution

### 5.1 Review layers

| Layer | Question | Evidence |
|---|---|---|
| Provenance | Is it the supplied script prepared by me? | Exact text and reference hash |
| Syntax | Can the intended interpreter parse it? | `bash -n` status |
| Dependencies | What code will actually run? | Known Bash, env, cut, sort, uniq and supporting utilities |
| Inputs | Is it the exact intended log and format? | Physical root, types, ownership, bytes, hashes, manual records |
| Side effects | What could change? | Line review; no requested write, optional external redirection only |
| Authorization | Am I allowed to do it? | Approved ordinary-user private workspace |
| Outcome | Is the result correct? | Predicted counts, stdout/stderr/status and independent tally |

Do not approve a script because it has a professional filename, comments, a familiar interpreter, a signature or a successful grammar check. A syntactically valid script may remove files, modify permissions, send data to the network, request elevation, install packages, consume excessive resources or execute further unreviewed code. A safe script may still produce an incorrect answer. When reading any unfamiliar script, identify all command names, input/output destinations, substitutions, external calls, privilege requests, dynamic code evaluation, loops and resource assumptions. If you cannot establish the behavior, do not execute it. Do not inspect untrusted executable bytes through a terminal; this lesson is limited to supplied trusted plain text.

### 5.2 Trusted child environment

Noninteractive Bash can read the file named by an inherited `BASH_ENV` variable before script execution. `--noprofile --norc` alone does not prevent that behavior. The roadmap's exact invocation uses GNU `env -u BASH_ENV -u ENV bash --noprofile --norc ...`. Removing variables from the child environment is temporary and does not modify the parent. `ENV` is included as a defensive precaution for related startup contexts. This is not complete sanitization: imported functions, shell options, PATH, library loading, filesystem policy and other settings may influence execution. A clean trusted login/session with approved executables is a precondition; if uncertain, use the paper trace. Never print whole environments or secret variable values. Never try to bypass a restriction with a different interpreter or a changed profile.

## 6. Execution environment and mandatory preflight

### 6.1 Common command card (applies to all runnable examples)

Primary route: existing supported Debian-like Linux, GNU Bash 5.x, GNU Coreutils (reference 9.7), trusted ordinary-user terminal, LC_ALL=C, no overrides, no imported functions or unexpected shell options. Use the existing Lesson 03 Case G setup in a private local root, not a shared/synced/network/host-mounted directory. The directory is an organizational boundary, not OS isolation. No symlinks or other users inside. The selected script and log must be the exact original files. No installation or privilege escalation. If no compatible environment, follow §10 paper route. R = read-only sample inspection (access timestamps/cache may change); S = session-local state; W = explicitly named disposable write; P = bounded child invocation. Normal success status 0, failures command-specific; capture immediately where requested. Run individual commands in the stated order, not an unchecked multi-line paste. Stop on unexpected result, status, prompt, path or error except the named expected invalid-argument exercise. Stop owned foreground observation after 10 seconds using Ctrl+C only for your own command. No background jobs or artificial load. No memory allocation experiment.

Limits: at most 64 workspace files, each ≤16 KiB, total logical data ≤2 MiB, depth ≤3 for inspection, at most 20 preview lines, at least 100 MiB (102400 KiB) available before new fixture/output creation. The original seven files total 662 bytes; log 185 bytes, script 414 bytes. Optional new report is 40 bytes in the reference formatting, far below budget. Check actual space and sizes, not just these expectations. Retain evidence separately and redact absolute paths, numeric user IDs, machine names and credentials. Verify actual shell/tool identity and version locally; missing tools are a fallback condition, not a reason to install anything.

### 6.2 Establish workspace and command identities (R/S)

Use the approved existing Lesson 03 shell and recorded physical ROOT (or create fresh Case G by the exact previous recipe if necessary). `ROOT` here means the workspace, never the superuser or `/`. Verify all preconditions manually. In a trusted shell run these one at a time:

```bash
id -u
pwd -P
[[ -n "$ROOT" && "$(pwd -P)" == "$ROOT" ]]
printf 'root-check=%s\n' "$?"
```

`id -u` reports effective UID, must not be 0. `pwd -P` reports physical cwd, compare privately with recorded root. `-n` tests nonempty, `&&` requires both conditions, `$(...)` captures output, `==` compares to quoted root. Expected root-check=0; otherwise stop. The printed status is of the preceding conditional. Do not disclose raw IDs/paths. Check that ROOT itself is approved and privately owned; equality is not isolation or authorization.

```bash
type -a env bash cut sort uniq
type -a cat sha256sum stat ls wc df id
bash --version
env --version
```

`type -a` lists resolution candidates; verify only intended trusted candidates and no alias/function shadowing; remember GNU env resolves `bash` by PATH, not by Bash alias/builtin resolution. Check Bash and utility identities against Lesson 12. Version commands print implementation information, expected success and version-dependent output (do not share private paths or full candidate lists). If unexpected overrides, untrusted PATH or startup configuration, stop. Confirm ordinary Bash mode, `nocasematch` off, no inherited settings that alter script semantics (`SHELLOPTS`/`BASHOPTS`/functions), and Lesson 03 C locale and noclobber. Inspect only the relevant states privately, not the entire environment. For example the following read-only check returns 0 when the option is off:

```bash
! shopt -q nocasematch
printf 'case-sensitive-check=%s\n' "$?"
```

`shopt -q` queries without printing; `!` inverts status. This is a partial check of the parent, not proof of child settings. Do not change settings to conceal an unexpected environment. The selected course shell already has the required settings; if not, restart via the approved route or use paper evidence.

### 6.3 Inspect file types, ownership, contents and resources (R)

```bash
ls -ld -- . logs scripts out data scratch
ls -ld -- logs/events.log scripts/report.sh
stat -c '%u %h %a %s' -- logs/events.log scripts/report.sh
wc -c -- logs/events.log scripts/report.sh
```

`ls -ld` inspects named objects rather than listing directory contents; `--` stops option parsing on GNU tools. `stat -c` uses a format: `%u` owner UID, `%h` link count, `%a` permission bits in octal, `%s` byte size. Compare owner to your effective UID privately, verify regular nonlinks, single hard link, no extended access policy unexpected for private fixture, expected mode from setup (normally 600), script still nonexecutable, and 185/414 bytes. `wc -c` reports bytes, with a 599-byte total for these two. Check parent ownership and physical paths, including ROOT and all components; no links or alternate targets. Stop on mismatch; never chmod the original script or log to force the experiment. All outputs are inspection, not permission changes.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

SHA-256 reads exact bytes, prints digest and relative filename. Compare all seven with the ledger below, not just return status. A digest match supports byte equality to the trusted reference; it does not prove safety or provenance on its own. Before hashing, verify the named paths and parents are ordinary known sample files, not links, with approved ownership and sizes. If hashing unavailable, use the exact fixture text/byte comparison fallback from Lesson 03; if exact trusted script bytes cannot be established, do not execute. No private data is inspected.

| Path | Bytes | SHA-256 |
|---|---:|---|
| `logs/events.log` | 185 | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |
| `data/numbers.txt` | 9 | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | 21 | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `f0715328188f839fbc1c1435e327e1ce4e7d629d11ca5a03f76bba1016c0eddd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

### 6.4 Read original inputs and manually validate (R)

Only after the size, path and trusted source checks above:

```bash
cat -- scripts/report.sh
cat -- logs/events.log
```

`cat` reads the named regular files to stdout; no write or parser. Compare every line of script to §4.1 and all eight log lines to the exact Case G dataset. Expected success, 12 and 8 lines respectively. Check ASCII/LF, no BOM or embedded controls (reference digest), no header, five fields separated by `|`, expected time/severity/service/code/latency values. Do not execute text seen in output. Expected log:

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

The log is fictional. Severity exactly ERROR is the criterion, not status code alone. Record a prediction before continuing: ERROR records 2, 5, 7; INFO 1, 4, 6; WARN 3, 8. The procedure does not read any real application log.

## 7. Guided syntax and execution workflow

### 7.1 Predict before running

| Task | Expected stdout | Expected stderr | Expected status |
|---|---|---|---:|
| Syntax only | Empty | Empty | 0 |
| Correct single argument | Three severity-count lines | Empty | 0 |
| Incorrect single argument `wrong` | Empty | Usage line | 2 |
| Optional fresh output report | Empty from script at terminal | Empty | 0 |

These are calculated or supplied expectations, not learner observations. The separate status-printing command intentionally prints a line after each operation. Do not confuse it with script output.

### 7.2 Check syntax (R/P)

```bash
env -u BASH_ENV -u ENV bash --noprofile --norc -n scripts/report.sh
printf 'rc=%s\n' "$?"
```

Purpose: parse the exact script in the intended interpreter without executing its body. `env -u NAME` removes the named variable for the command, `bash` resolves through trusted PATH, `--noprofile` and `--norc` suppress applicable profile/rc reading, `-n` requests noninteractive syntax checking without evaluating script commands. The script path is a fixed relative operand. `printf` prints immediate status using constant format; `%s` expands the saved-as-argument numeric value, `\n` newline. The syntax command should emit nothing and succeed; `rc=0` is from the following print. A parse failure or any unexpected diagnostic is a stop, not permission to edit the supplied script. Startup environment checks still matter. This does not resolve all commands, open the log, validate types, check runtime permissions or prove safety. Do not syntax-check unknown code as a substitute for review.

### 7.3 Correct invocation (R/P)

Recheck the same physical root, sources, hashes and trusted interpreter. Use exactly this command:

```bash
env -u BASH_ENV -u ENV bash --noprofile --norc scripts/report.sh logs/events.log
printf 'rc=%s\n' "$?"
```

Without `-n`, Bash evaluates script instructions. First operand is the script, second becomes `$1`; `$#` is 1. The interpreter consumes the script and launches the three-stage pipeline only after the two guards pass. It does not require script execute permission. Predicted report (reference GNU output, padding not a general schema):

```text
      3 ERROR
      3 INFO
      2 WARN
```

Expected stderr empty and script status 0. The second command should show `rc=0`. If the numbers differ, stop and inspect inputs, locale, dependency resolution and prior manual tally; do not rerun with higher privilege. This invocation does not create a report file. The script process has its own environment and sets pipefail internally; ordinary child execution does not change the parent option. Check privately if needed using the selected shell's `shopt` or `set -o` read-only inspection, not an environment dump. In this route the parent was prepared with pipefail off. No persistent shell settings change.

### 7.4 Safe invalid invocation (R/P)

Recheck root and exact script. This is the one intentional nonzero-status case from the roadmap. `wrong` is a fixed non-path argument rejected before file selection; it is not a command to run or a filename to create.

```bash
env -u BASH_ENV -u ENV bash --noprofile --norc scripts/report.sh wrong
printf 'rc=%s\n' "$?"
```

Expected stdout empty from script; expected stderr:

```text
usage: report.sh logs/events.log
```

Expected status 2; `rc=2` is the separate parent's stdout. A terminal often displays both streams in the same area. Their destinations are distinct even if their text is visually adjacent. The stream classification follows the reviewed `>&2` syntax. The script never reaches the pipeline. Do not create a missing log, link or invalid file to force the second guard; trace it on paper. An unexpected status or additional output is a stop. The valid and invalid outcomes together demonstrate a limited argument contract, not a fully general validation system.

### 7.5 Optional new named report (W/P)

This step is optional and must not append to earlier `out/levels.txt` or overwrite any result. `>` opens a destination before Bash executes the script; even a failing script can leave an empty or partial file. Verify exact target absent including dangling symlinks, parent privately owned directory without links, source files verified, storage budget (at least 100 MiB available), `noclobber` on, and physical root unchanged. No input-as-output. If a previous run has already created `out/script-report.txt`, skip this step or use a fresh Case G workspace. Do not bypass noclobber.

```bash
df -Pk .
ls -ld -- out
[[ -d out && ! -L out && ! -e out/script-report.txt && ! -L out/script-report.txt ]]
printf 'destination-check=%s\n' "$?"
```

`df -Pk .` reports workspace filesystem in KiB, check available capacity privately; `ls` checks parent. `[[ ]]` checks directory and absence, negation includes dangling symlink; expected 0, but ownership, permission, actual directory ancestry and noclobber require separate manual confirmation. Inspect noclobber status locally via `set -o` (do not share full settings); if off, return to approved Lesson 03 environment. Recheck immediately before write. These are secondary guards, not race-proof security.

```bash
env -u BASH_ENV -u ENV bash --noprofile --norc scripts/report.sh logs/events.log > out/script-report.txt
printf 'rc=%s\n' "$?"
```

`>` redirects fd 1 to new named file; stderr remains separate. Expected status 0; the report should match §7.3. On failure do not assume an existing report is valid, and do not overwrite or delete it blindly. Record incomplete result and stop. On success verify file is known regular, private, single-linked and within size limit before reading:

```bash
ls -ld -- out/script-report.txt
wc -l -c -- out/script-report.txt
cat -- out/script-report.txt
```

Expected 3 LF lines and 40 bytes with the reference GNU uniq padding; compare label/count values, not formatting on another implementation. The report is canonical counts only, not annotated. `wc -l` counts LF, `-c` bytes. No second write. Keep the sample for review or use the approved final workspace GUI cleanup; never remove wildcard or recursive targets from the shell. The optional report is not the assessed project report.

## 8. Independent verification and troubleshooting

### 8.1 Cross-check algorithm independent of the script

From the eight original records, tally each second field on paper. Do not use the script's output as the source for the tally.

| Level | Original record indices | Count |
|---|---|---:|
| ERROR | 2, 5, 7 | 3 |
| INFO | 1, 4, 6 | 3 |
| WARN | 3, 8 | 2 |
| Total | 1–8 | 8 |

This establishes the expected categories and count, not just total count: an incorrect report with 4 ERROR, 2 INFO and 2 WARN also sums to 8. Compare each field. As a supplementary cross-check run the trusted fixed-string commands on the already verified log; each `-c` counts matching lines, `-F` literal delimiters, `--` ends options, and status 0 is expected because each category occurs. No grep output file is created.

```bash
grep -Fc -- '|ERROR|' logs/events.log
printf 'rc=%s\n' "$?"
grep -Fc -- '|INFO|' logs/events.log
printf 'rc=%s\n' "$?"
grep -Fc -- '|WARN|' logs/events.log
printf 'rc=%s\n' "$?"
```

Verify `type -a grep` beforehand, same trusted GNU grep 3.11 reference route. Expected counts 3, 3, 2, each status 0. Because this exact fixture has known format and field values, the literal delimiter search is a valid independent check. It is not a general structured parser for arbitrary logs. Stop on mismatch, unexpected status, changed bytes or untrusted dependency.

### 8.2 Final original-input verification (R)

Reinspect all seven known paths and parents as in §6.3, then repeat the same SHA-256 command and compare all digests with the ledger and your preflight record. Verify file modes/ownership and expected names as well; hashes do not capture mode or ownership. No original bytes should change. Inspect `out` and `scratch` within the module budget, accounting for authorized earlier artifacts if a prior G root was reused. If a fresh root was used, the only permissible addition in this lesson is optional `out/script-report.txt`. No changes are permitted to the original script. If a discrepancy appears, stop and preserve sanitized evidence; do not rewrite a file to manufacture a passing hash. When final cleanup is authorized, use GUI trash for the exact disposable workspace after reviewing contents. Do not delete important data or evidence. Exit only the dedicated teaching shell when done, not another important session.

### 8.3 Troubleshooting decision table

| Observation | Possible explanation, not a diagnosis | Safe next step |
|---|---|---|
| Syntax command nonzero | Wrong shell/version, changed file, startup interference | Stop; check interpreter and exact bytes; do not repair original |
| Valid invocation prints usage | Wrong argument count/path, unexpected comparison mode | Check argument boundaries and settings privately; compare source |
| Valid invocation prints unsafe input | Wrong root, missing file, wrong object type or link | Recheck path and metadata; do not create replacements in existing root |
| Pipeline emits error | Missing/unusable dependency, read failure, resource limit | Stop; inspect known utility identity and bounded input; no install |
| Report has correct total but wrong label counts | Wrong field, format, source, comparison or logic | Manual row tally and per-category count; do not trust total alone |
| Status 0 but unexpected stderr | Some programs emit warnings on success | Read only sanitized diagnostic, investigate before accepting |
| Output file exists after failure | Shell opened destination before execution completed | Mark incomplete; do not append or overwrite |
| Script is not executable | Normal for owner-readable fixture | Use approved explicit Bash route; no chmod |
| Command runs longer than 10 s | Unexpected input, environment or process behavior | Interrupt only owned foreground command; stop, record status and seek authorized support |

Do not use `sudo`, broad permission changes, unreviewed code, package installation, shell startup edits or suppress diagnostics to obtain a clean-looking result. If a tool is missing, mark unavailable. A failing observation is evidence, not a learning failure to hide.

## 9. Cross-platform and portability boundaries

| Environment | Appropriate route | Important distinction |
|---|---|---|
| Native Linux with approved GNU tools | Exact guided commands | Bash version and utility semantics must match |
| Existing WSL 2 | Same route only inside approved Linux filesystem | Windows mounts and translated permissions differ; WSL not isolation |
| Existing Linux VM | Same route if trusted and no shared host resources | Guest filesystem and environment must be verified |
| macOS | Use paper trace unless existing compatible authorized GNU/Bash setup verified | zsh often default, BSD utilities and Bash versions differ; GNU env/stat flags not assumed |
| Windows PowerShell | Paper trace or read-only trusted text in editor | `.ps1`, script scope, `$args`, streams and execution policy use different conventions |
| Restricted/no terminal | Paper-only trace with expected counts | Live Bash readiness remains pending |

PowerShell dot-sourcing can execute instructions in the current scope; ordinary invocation has its own script scope but can still cause external side effects. PowerShell execution policy is platform-dependent and not a substitute for authorization or a security boundary. Do not change it. Do not translate Bash `[[ ]]`, `pipefail`, `$#` or `>&2` as if PowerShell had identical semantics. PowerShell's `$?` is Boolean success and `$LASTEXITCODE` has native/script-specific behavior (Lesson 09). No native PowerShell script execution is required. On macOS, `sh` is not a promise of Bash 5 behavior. Use the supplied paper trace instead of installing tools or guessing flags.

## 10. Independent practice and answer cards

Complete predictions before reading the answers. For live evidence use the exact Case G file and only the commands approved in §§6–8. The paper tasks do not authorize creating unsafe fixtures, sourcing scripts or changing permissions. Live Bash competency is not inferred from paper work.

### 10.1 Tasks

1. Draw the relationship between parent Bash, explicit child interpreter, script, arguments, file descriptors and exit status. Label what happens to pipefail in the child versus the parent.
2. Explain each of the 12 lines from memory, then compare to §4.2. Distinguish the two guards and explain short-circuit OR.
3. Predict `$#` and `$1` for each paper scenario: no arguments; `wrong`; one exact `logs/events.log`; two arguments with the first correct; `./logs/events.log`; one correct argument but a missing log. Under the selected profile, predict stream, message and status. Do not execute the scenarios other than the approved good and wrong routes.
4. Explain why reading the script with explicit Bash does not require setting executable permission, and why sourcing the script may terminate the parent. Describe one limitation of shebang portability.
5. Complete preflight, syntax check and the approved valid/invalid invocation if permitted. Record stdout, stderr and immediate status separately. Perform manual tally and final hash verification. If restricted, record U and supply the S/C paper trace.
6. Predict the intermediate pipeline sequence and independently verify every severity count with the supplied log. Explain why the total alone is insufficient.
7. Paper-only: an early pipeline stage fails with status 2 but later stages return 0. Predict final child status with and without pipefail. Explain why stdout alone is not enough.
8. Optional: execute the fresh output report task if authorized. Predict output size and line count, then verify. If skipped, label not attempted; no new output is mandatory for the lesson.
9. Review a hypothetical script description: downloads code, runs it with elevated privileges, and writes to an unknown directory. Identify why a successful syntax check would not authorize this action. Do not create or execute such a script.

### 10.2 Worked answer cards

| Paper argument scenario | `$#` | `$1` | Guard/outcome |
|---|---:|---|---|
| No arguments | 0 | Unset | First guard, usage on stderr, status 2 |
| `wrong` | 1 | wrong | First guard, usage on stderr, status 2 |
| Correct path | 1 | logs/events.log | Both guards pass on verified G, report on stdout, status 0 |
| Two arguments | 2 | logs/events.log | First guard, usage on stderr, status 2 |
| `./logs/events.log` | 1 | ./logs/events.log | First guard, usage on stderr, status 2 even if same filesystem object |
| Correct path, absent log | 1 | logs/events.log | Second guard, missing/unsafe on stderr, status 2 (paper only) |

The argument check compares string identity, not canonical filesystem equivalence. A symlink to a regular file may satisfy `-f`, but the `-L` alternative rejects it. Exact path and hash preflight prevents the intended exercise from reaching a real unsafe input.

The correct pipeline extracts INFO, ERROR, WARN, INFO, ERROR, INFO, ERROR, WARN; then three ERROR, three INFO and two WARN values in order; then counts. With stage statuses `2 0 0`, default Bash pipeline status is 0; with pipefail it is 2. Since the pipeline is the final command in the supplied script, its status is the child status on that route. This does not prove the actual pipeline can produce only those statuses. Do not deliberately break dependencies or files to recreate it.

A syntax check concerns grammar, not permission, provenance, side effects or the truth of a report. Downloading, executing unknown code with privileges or writing outside scope are not authorized here. A successful exit or digest match alone cannot establish trust in unknown code. Explicit invocation needs a readable script, compatible executable interpreter, accessible path and authorization; sourcing instead shares current shell state and `exit` can end that shell. Extension and shebang are not universal execution policies.

## 11. Engineering application and trade-offs

In software engineering, a reviewed script can reproduce test or build commands. In data engineering, it can orchestrate simple file inspection and preflight checks. In DevOps, scripts can inspect deployment conditions or collect bounded diagnostics. In AI engineering, a reviewed preflight may check model-artifact availability, input manifests, dependency versions and expected evaluation outputs before launching costly compute. The same principles apply: explicit dependencies, scoped inputs, clear output and error contracts, bounded work, verified results and least privilege.

| Benefit | Limitation or cost |
|---|---|
| Repeatable sequence | Repeats assumptions and errors too |
| Small pipelines | Line-oriented processing is not schema-aware |
| Explicit interpreter | Environment and executable identity still matter |
| Fail-fast input guards | Cannot eliminate filesystem races or validate all data |
| Separate stdout/stderr/status | Consumer must interpret them correctly |
| Syntax checks | No guarantee of operational safety or correctness |
| Manual cross-check | Effort increases with scale; appropriate for tiny fixtures |

Do not deploy this teaching script as a production log service. Enterprise automation requires versioned code, reviewed dependencies, structured parsing, error handling, tests, observability, access controls and lifecycle management. Those are downstream topics, not new prerequisites.

## 12. Learning evidence and mastery gate

### 12.1 Evidence classification

O = your actual observation; D = documentation-supported behavior; C = calculated/manual prediction; S = supplied synthetic data/trace; V = independently tested reference implementation (not your observed outcome); I = inference/hypothesis; U = unavailable. Use separate rows for predictions and observations. Never mark the paper route O. In the journal, capture environment type and tool versions, relative workspace role, scope and time relative to lab; no absolute paths, usernames, hostnames, environment dumps, credentials or raw personal logs.

| Evidence item | Prediction | Observation or fallback | Verification / difference |
|---|---|---|---|
| Preflight and seven hashes | Match supplied data | | |
| Line-by-line review | 12 lines, no unapproved effects | | |
| Syntax check | stdout/stderr empty, 0 | | |
| Valid invocation | 3 ERROR, 3 INFO, 2 WARN; 0 | | |
| Invalid invocation | usage stderr, 2 | | |
| Manual tally | 3 + 3 + 2 = 8 | | |
| Optional report | 3 lines, reference 40 bytes | | |
| Final hashes, modes and inventory | Originals unchanged | | |
| Limitations / remediation | Record honestly | | |

### 12.2 Formative mastery rubric

Score each criterion 0 (cannot explain/perform), 1 (with assistance or partial evidence), 2 (independent, correct with evidence). The following lesson-specific scoring supplements rather than replaces the module assessment and project criteria.

| Criterion | Independent score 2 evidence |
|---|---|
| K1 | Explain interpreter, shebang, extension, read/execute permissions and sourcing correctly. |
| K2 | Explain all 12 source lines and correctly trace both guards. |
| K3 | Identify dependencies, startup risks, input assumptions, side effects and safety boundaries. |
| K4 | Explain syntax check scope and limitations; predict syntax output/status. |
| K5 | Predict all six argument scenarios and correct stream/status distinctions. |
| K6 | Verify actual good/bad routes when permitted; otherwise explicitly label fallback and pending live readiness. |
| K7 | Derive each severity count independently, explain pipefail and status-versus-correctness. |
| K8 | Verify original inputs, account for optional output, and record sanitized evidence honestly. |

Maximum formative score 16. Target 2 on each criterion; if live execution is restricted, complete conceptual work but mark live evidence U and remediate in an approved environment before claiming Stage 1 Bash readiness. Mandatory safety gate overrides numerical score: stop for any unapproved execution, privilege escalation, sourcing, unsafe path, original-input mutation, missing preflight, or fabricated evidence. No actual installation or generalized shell programming is required. Do not proceed to assessed lab execution until the relevant conceptual gaps are remediated and authorization is established.

### 12.3 Final review checklist

- [ ] I can distinguish script text, interpreter, direct execution and sourcing.
- [ ] I understand every line of the exact script and can predict the two guard outcomes.
- [ ] I can identify unsafe effects and dependencies before running a script.
- [ ] I can explain why `bash -n` is not a safety guarantee and why `BASH_ENV` matters.
- [ ] I can predict the correct argument, stdout, stderr and status for the approved invocations.
- [ ] I can independently verify the report counts and preserve the original seven inputs.
- [ ] I can explain why child pipefail does not modify the parent and why status 0 is not sufficient.
- [ ] I can account for the optional output or explicitly record that it was skipped.
- [ ] I have documented actual observations separately from supplied predictions and fallback.

## 13. Summary and laboratory handoff

A shell script is stored instructions for a compatible interpreter, not a guarantee of safe or correct execution. The exact Case G script accepts one fixed argument, performs two supplementary guards, enables child pipeline-status propagation and produces a small severity summary. The safe route starts with environment, dependency, source and workspace checks; syntax checking is one step, followed by prediction, execution and independent verification. The original script and log must remain intact. Explicit interpreter invocation is different from direct execution and sourcing; no change of mode, profile, package state or privilege is required.

Update the Lesson 17 entry in `learning-notes.md` with your trace and evidence. This completes the theoretical sequence. The next scheduled file is `Labs/README.md`, which will organize guided Case G and independent Case I activities in separate fresh roots. Do not use the current G output as evidence for the independent lab or assessed project. No further script programming is required before the laboratory phase. Proceed only after the required mastery and safety checks.
