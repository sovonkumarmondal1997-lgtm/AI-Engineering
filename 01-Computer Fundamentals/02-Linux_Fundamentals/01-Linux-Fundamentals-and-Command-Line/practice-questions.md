# Linux Fundamentals and Command Line — Practice Questions

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**File:** `practice-questions.md` — module root, scheduled file 62/62  
**Version:** 1.0

## 1. Purpose, prerequisites and study method

This question bank consolidates the knowledge and practical reasoning from all 43 lessons, in the original order across eight subcategories. It is formative practice, not the formal [mastery assessment](mastery-assessment.md). Reuse your Stage 0 computer architecture, OS, processes, files, security and virtualization foundations, the Stage 1 admission rules and the module's seven labs and three projects. No advanced Python, cloud, administration, networking, data processing or ML knowledge is required.

Use [README](README.md) to locate lessons, [learning notes](learning-notes.md) to revise mechanisms, [command cheat sheet](command-cheat-sheet.md) to check syntax, and [command recall and troubleshooting drills](command-recall-and-troubleshooting-drills.md) for additional independent diagnosis. Read the linked lesson only after the first closed-book attempt. For implementation and environment differences, use installed help/man/Info or official documentation matching your version.

### Three levels

- **F (foundational):** explain definitions and relationships in your own words; no execution required.
- **I (intermediate):** interpret commands, arguments, streams and statuses, choose tools and reason about failures. Predict on paper before testing.
- **A (advanced within this module):** design, investigate, implement or justify an engineering approach on a fresh approved fixture. Demonstrate evidence, limits and trade-offs; no production workloads.

Question IDs are `F01`–`F43`, `I01`–`I43`, `A01`–`A43` (lesson 43 appears before lesson 30 in each level), plus prediction exercises `P01`–`P12` and integrated problems `X01`–`X08`. Work through one subcategory at a time or interleave topics during revision. Answers to F/I and prediction checks appear in a separate section at the end. A/X tasks intentionally have no complete solutions. Do not read the self-check section until you finish the relevant attempt. For formal mastery follow that document's independent conditions, not this practice schedule.

**Suggested retrieval method (not an official pass threshold):** answer closed-book, assign confidence (low/medium/high), consult documentation, run one bounded reproduction if appropriate, explain the result, try a variation, and record corrections. Revisit missed questions the next day, three days later and a week later, adjusting to your gaps. Correct guessing is not mastery. Never mark documented or simulated results as live evidence.

## 2. Safe practice environment and evidence

Follow the [stage lab admission](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md), [safe execution policy](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md) and [command matrix](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md). Use a normal-user authorized Ubuntu VM, WSL 2 Linux-home workspace, or approved native Linux. A restricted container may lack a TTY or packages. Never run as root, use sudo, change real startup files or system clocks, touch host mounts, inspect personal logs, credentials or complete environment, or execute unfamiliar downloads. A directory is not a security boundary; use a private workspace with no hostile concurrent writer. No paid cloud or GPU required.

All snippets assume Bash with default options (pipefail, errexit, nounset, nullglob, failglob and dotglob off unless specified; ordinary pathname expansion enabled), default IFS, a trusted PATH, no aliases/functions shadowing utilities, no inherited BASH_ENV, and GNU utilities where named. Use a clean dedicated lab Bash session; if those assumptions are uncertain, stop and consult the lab admission guide. Locale C is used for deterministic predictions where relevant. Shell variants and tool providers differ. Interactive exercises require a real TTY and verified owned sessions; if tools are missing, use documentation or paper traces and mark live checks pending. Do not install tools merely to complete practice. For source and destination, verify physical paths, file types and no symlink escape. Treat even quoted names as untrusted until validated. Use `--` only for utilities that support it. Avoid recursive deletion, forced overwrites, arbitrary dynamic shell commands and unbounded loops. Keep each example below a few KiB and each owned sleep job at most 20 seconds. Do not execute anything marked paper-only or intentionally malformed. Use a fresh fixture for every mutating exercise; do not run all snippets as one script.

### 2.1 Guided fixture initialization

Run only after manually verifying normal-user identity, authorized physical Linux home (not a host share or symlink escape), capacity, permissions, trusted tools and snapshot/recovery plan. Use a fresh dedicated Bash session that you can close without affecting other work. The following bounded setup creates a new private directory and enters it; failure exits only that dedicated shell. Inspect the displayed path before proceeding. No preexisting files should be overwritten.

```bash
if [ "$(id -u)" = 0 ]; then printf 'Stop: root is not allowed\n' >&2; exit 1; fi
umask 077
lab=$(mktemp -d -- "$HOME/linux-practice.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
pwd -P || exit 1
mkdir -- input output logs scratch || exit 1
printf 'alpha\nbeta\ngamma\n' > input/sample.txt || exit 1
printf 'one\n' > 'input/with space.txt' || exit 1
printf 'dash\n' > input/-note.txt || exit 1
printf 'hidden\n' > input/.hidden || exit 1
printf 'KEEP\n' > output/sentinel.txt || exit 1
```

Expected fixture (names only; actual path and metadata vary):

```text
linux-practice.<unique>/
├── input/
│   ├── sample.txt       (alpha, beta, gamma on separate lines)
│   ├── with space.txt   (one)
│   ├── -note.txt       (dash)
│   └── .hidden         (hidden)
├── output/
│   └── sentinel.txt    (KEEP)
├── logs/               (empty)
└── scratch/            (empty)
```

If setup fails, record exact owned resources and reconcile them; do not fall back to predictable shared locations. Preserve the sentinel's exact bytes and original input content. Create additional examples only within this fresh fixture. Before writing, identify the exact target, confirm parent and type, reject unintended existing destinations including dangling symlinks, inspect expansions, and plan recovery. Check state after each operation. After each exercise, retain sanitized evidence in an approved location, finish owned jobs and sessions, inspect the workspace, remove only individually identified synthetic files/links and use `rmdir` on verified empty directories, or revert the disposable VM snapshot. Do not recursively delete anything or signal unknown processes. If a mistake occurs, stop writes and restore via the approved recovery plan.

### 2.2 Answer and evidence template

For each question record: ID/date; first answer and confidence; predicted arguments, streams/status/state where applicable; version and documentation consulted; actual sanitized result (or documented-only/pending); explanation; correction; retest variant; remaining gap. For practical work include scope/admission, exact fixture, before/after evidence, negative case, unchanged sentinel and cleanup. Numeric statuses and stdout are distinct; zero is not proof of correct artifacts. Use [learning notes](learning-notes.md) for the longer notebook template.

### 2.3 Reading versus execution

All F/I items are first paper questions. Some refer to unsafe anti-patterns only for reasoning: never execute `cat input > input`, dynamic `eval` of input, broad deletion, or unauthorized path/signal operations. The P section contains explicit small runnable prediction snippets; A/X are independent activity specifications, not scripts to copy. Inspect any code before running. Missing capabilities remain pending. Use the original lab and project safety requirements where they are stricter.

## 3. Level F — Foundational concepts and terminology

### SC01-Linux-Architecture-Environment-and-Command-Basics

**F01 — [linux distributions kernel user space and shell](SC01-Linux-Architecture-Environment-and-Command-Basics/01-linux-distributions-kernel-user-space-and-shell.md)**

What is the difference between the Linux kernel, a distribution, a system library, a utility and Bash? Draw their relationships to hardware and user-space applications.

**F02 — [linux lab setup ubuntu vm wsl and safe sandbox](SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md)**

Compare native Linux, a VM, WSL 2 and a restricted container. Why is a directory not a security sandbox?

**F03 — [terminal shell console and tty](SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md)**

Distinguish a terminal emulator, shell, system console, TTY and pseudoterminal. Can two shells share a terminal?

**F04 — [command syntax options arguments and exit status](SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md)**

Identify the command name, option, option value and operand in `head -n 2 -- input/sample.txt`. Explain the role of the shell versus the utility.

**F05 — [help man info apropos whatis and command help](SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md)**

When would you use Bash `help`, `man`, `info`, `apropos`, `whatis` and a supported `--help`? What is a manual section?

**F06 — [whoami id hostname uname and os release](SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md)**

What do `whoami`, `id`, `hostname`, `uname` and `/etc/os-release` identify? Distinguish UID, GID, hostname, kernel release and machine architecture.

### SC02-Filesystem-Navigation-and-Safe-File-Operations

**F07 — [pwd ls cd and directory navigation](SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md)**

What is a process's working directory? Explain `pwd`, `pwd -P`, `ls -a`, `ls -l`, `cd ..` and `cd -`. Why is cd a builtin?

**F08 — [absolute relative paths dot dot and home](SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md)**

Distinguish absolute paths, relative paths, `/`, `.`, `..`, `~` and `$HOME`. Why does quoted `"~"` behave differently?

**F09 — [mkdir rmdir touch and mktemp](SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md)**

Explain `mkdir`, `mkdir -p`, `rmdir`, `touch` and `mktemp -d`. Why is a predictable shared temporary filename unsafe?

**F10 — [cp mv ln and safe rm](SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md)**

Compare a copy, rename, hard link, symbolic link and file removal. Why is a hard link not a backup?

**F11 — [cat tac less more head and tail](SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md)**

Choose between `cat`, `tac`, `less`, `more`, `head` and `tail` for small text, reverse line order, paging and bounded previews.

**F12 — [file stat readlink and realpath](SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md)**

Distinguish `file`, `stat`, `readlink` and `realpath -e`. What is metadata, and why is file classification not proof of content validity?

### SC03-Command-Resolution-Expansion-and-Quoting

**F13 — [which type command whereis and path](SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md)**

How do aliases, functions, builtins and external programs differ? Compare `type -a`, `command -v`, `which`, `whereis` and PATH.

**F14 — [shell expansion globbing and hidden files](SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md)**

Explain shell expansion, glob patterns `*`, `?`, `[abc]`, hidden names and the difference from regular expressions.

**F15 — [single double quotes escaping and whitespace](SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md)**

Compare single quotes, double quotes and backslash. What is an argument boundary? Does quoting prevent option injection or path traversal on its own?

### SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining

**F16 — [stdin stdout stderr and file descriptors](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md)**

Define stdin, stdout, stderr and file descriptor numbers 0, 1 and 2. Why are streams not necessarily attached to a terminal?

**F17 — [redirection append here documents and here strings](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md)**

Explain `<`, `>`, `>>`, `2>`, `2>&1`, a quoted here-document and Bash here-string. Why can `cat input > input` destroy data? (Paper only.)

**F18 — [pipes tee and command composition](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md)**

What is a pipe, what does `tee` do, and why do pipe stages sometimes block? Is stderr automatically piped?

**F19 — [exit status and command chaining and or semicolon](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md)**

Explain `;`, `&&` and `||`, short-circuiting and the relation between exit status and Boolean conditions.

### SC05-Shell-Environment-Configuration-and-Productivity

**F20 — [shell variables export env printenv and unset](SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md)**

Explain shell variables, exported variables, `export`, `env`, `printenv` and `unset`. Why can't an ordinary child change the parent's environment?

**F21 — [path home shell and locale configuration](SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md)**

Explain `PATH`, `HOME`, `SHELL`, `LANG`, `LC_ALL` and category-specific locale variables. Does SHELL identify the current interpreter?

**F22 — [bash startup files profile bashrc and login shells](SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md)**

Distinguish login versus non-login and interactive versus noninteractive Bash. Which startup files are normally considered in each mode?

**F23 — [history reverse search tab completion and aliases](SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md)**

Explain history, reverse search, completion and aliases. Why are aliases not reliable parameterized script interfaces?

**F24 — [command substitution and arithmetic expansion](SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md)**

Explain `$(...)`, legacy backticks, trailing-newline removal and `$((...))`. What is the difference between output capture and status capture?

### SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities

**F25 — [jobs bg fg nohup disown and terminal sessions](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md)**

Distinguish a process, PID, shell job, foreground/background, suspended state and job ID. Explain `jobs`, `bg`, `fg`, `wait`, `nohup` and `disown`.

**F26 — [screen and tmux session management](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md)**

What are server, client, session, window and pane in terminal multiplexing? Compare Screen and tmux at a conceptual level.

**F27 — [date cal timezones and timestamps](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md)**

Distinguish a wall-clock instant, time zone, locale, Unix epoch seconds and calendar output. Why use UTC in distributed logs?

**F28 — [printf echo read and terminal input](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md)**

Compare `printf`, `echo` and `read`. Why use a fixed format, `IFS=` and `read -r` for whole-line input?

**F29 — [clear reset stty and terminal recovery](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md)**

Distinguish `clear`, `reset`, `stty -a`, `stty sane` and shell/OS recovery. What do canonical mode and echo mean?

**F43 — [terminal text editing with nano and vim](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md)**

Compare Nano and Vim. What is a buffer? Distinguish Normal, Insert and command-line modes in Vim.

### SC07-Bash-Scripting-Fundamentals-and-Control-Flow

**F30 — [bash scripts shebang execution and arguments](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md)**

What is a script, shebang, interpreter and execution permission? Compare `bash file`, `./file`, `source file` and `. file`.

**F31 — [bash parameters positional arguments and shift](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md)**

Explain `$0`, `$1`, `${10}`, `$#`, `"$@"`, `"$*"`, `shift`, `${v-default}` and `${v:-default}`.

**F32 — [bash test brackets comparisons and exit codes](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md)**

Compare `test`, `[ ... ]`, `[[ ... ]]` and arithmetic tests. Explain string equality, integer `-eq`, file tests and their statuses.

**F33 — [bash if elif else and case](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md)**

Explain `if`, `elif`, `else`, `fi` and `case`. How does command status determine branch selection?

**F34 — [bash for while until and loop control](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md)**

Compare `for`, `while`, `until`, arithmetic for, `break` and `continue`. What determines loop termination?

**F35 — [bash functions local variables and return status](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md)**

Explain a Bash function's parameters, local variables, dynamic scope, stdout, return status and `return` versus `exit`.

**F36 — [bash indexed and associative arrays](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md)**

Distinguish indexed arrays and associative arrays. Explain `declare -A`, element count and `"${arr[@]}"` versus `"${arr[*]}"`.

**F37 — [bash getopts and script help](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md)**

Explain `getopts`, option string, `OPTARG`, `OPTIND`, `shift` and a leading colon. Is getopts a general long-option parser?

### SC08-Reliable-Secure-and-Portable-Shell-Scripting

**F38 — [bash set options pipefail and error handling](SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md)**

Explain `set -e`, `set -u`, `set -o pipefail` and `PIPESTATUS`. Why is strict mode not a reliability guarantee?

**F39 — [bash trap cleanup and temporary files](SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md)**

Explain `mktemp`, `trap`, EXIT, INT and TERM, cleanup ownership and status preservation. Can SIGKILL be trapped?

**F40 — [bash debugging bash n bash x and shellcheck](SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md)**

Distinguish syntax checking (`bash -n`), execution tracing (`bash -x`), ShellCheck, runtime failures and logical defects.

**F41 — [safe shell scripting quoting untrusted input and no eval](SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md)**

Explain command injection, option injection, traversal, symlink risks, input allowlists and why `eval` of untrusted data is unsafe. Does quoting alone ensure safety?

**F42 — [portable posix shell vs bash and when to use python](SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md)**

Compare portable sh syntax and Bash features such as arrays, `[[ ]]`, `<<<` and source. When should a workflow move to Python?

## 4. Level I — Intermediate command reasoning and interpretation

### SC01-Linux-Architecture-Environment-and-Command-Basics

**I01 — [linux distributions kernel user space and shell](SC01-Linux-Architecture-Environment-and-Command-Basics/01-linux-distributions-kernel-user-space-and-shell.md)**

A machine reports `Linux` from `uname -s`, while `/etc/os-release` reports Ubuntu. Explain why both can be correct; which value would help select a distribution package?

**I02 — [linux lab setup ubuntu vm wsl and safe sandbox](SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md)**

You have an approved WSL 2 environment but the project is under `/mnt/c`. Explain what to check and where to place disposable Linux fixtures. What does `id -u` equal to 0 require you to do?

**I03 — [terminal shell console and tty](SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md)**

Predict what `tty` may report with terminal-connected stdin versus stdin redirected from a regular file. Does a noninteractive shell necessarily lack a TTY?

**I04 — [command syntax options arguments and exit status](SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md)**

Compare `ls -l` and `ls -- -l`. After `false; printf 'done\n'`, what does the next `$?` describe?

**I05 — [help man info apropos whatis and command help](SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md)**

`apropos directory` finds nothing, yet `ls` works. Explain possible causes and how to find version-appropriate help without changing the system.

**I06 — [whoami id hostname uname and os release](SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md)**

Given illustrative `id -u` = 1000, `uname -m` = x86_64 and `ID=ubuntu` in os-release, which conclusions are justified? Can you infer GPU type or physical host identity?

### SC02-Filesystem-Navigation-and-Safe-File-Operations

**I07 — [pwd ls cd and directory navigation](SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md)**

Starting from the fixture root, `cd input` succeeds, then `cd missing` fails. Where are you now? Why must a write not proceed after the failed change?

**I08 — [absolute relative paths dot dot and home](SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md)**

From fixture `output/`, resolve `../input/sample.txt`. A symbolic link in output contains `../input/sample.txt`; explain its resolution when accessed from the fixture root.

**I09 — [mkdir rmdir touch and mktemp](SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md)**

An existing file contains `alpha`. What does `touch` normally change? What happens if `rmdir` is applied to a nonempty synthetic directory?

**I10 — [cp mv ln and safe rm](SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md)**

In the fixture, `output/hard.txt` is a hard link to an owned copy of sample, and `output/sym.txt` points to that copy by name. Predict what happens to each link if only the original copy name is removed.

**I11 — [cat tac less more head and tail](SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md)**

For sample lines alpha, beta, gamma, predict `head -n 2`, `tail -n 1` and `tac`. Why is `tail -f` different?

**I12 — [file stat readlink and realpath](SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md)**

A link contains `../input/missing.txt`. Predict whether readlink can print its text and whether GNU `realpath -e` can resolve an existing target. Compare `stat` and `stat -L`.

### SC03-Command-Resolution-Expansion-and-Quoting

**I13 — [which type command whereis and path](SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md)**

`which cd` finds no executable but `cd` succeeds. Explain the result. Why can a cached path or conflicting executable complicate command discovery?

**I14 — [shell expansion globbing and hidden files](SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md)**

Given `input/sample.txt`, `input/with space.txt`, `input/-note.txt` and `input/.hidden`, what does `input/*.txt` match? Predict an unmatched pattern with default Bash, nullglob and failglob.

**I15 — [single double quotes escaping and whitespace](SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md)**

Let `x='two words'`. Predict arguments passed by `printf '<%s>\n' '$x' "$x" $x` under default IFS and no matching wildcards. What changes with an empty quoted value?

### SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining

**I16 — [stdin stdout stderr and file descriptors](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md)**

A program writes `OK` to fd1 and `warn` to fd2, then exits 7. What can be inferred from each observation independently?

**I17 — [redirection append here documents and here strings](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md)**

Compare `producer > out 2>&1` and `producer 2>&1 > out` with both streams initially terminal-connected. Which destination receives diagnostics?

**I18 — [pipes tee and command composition](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md)**

In Bash with pipefail off, predict the status of `false | true`. What changes when pipefail is enabled? Why can a successful final stage be misleading?

**I19 — [exit status and command chaining and or semicolon](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md)**

For `true && false || printf 'fallback\n'`, predict execution. Why is `A && B || C` not a general if/else equivalent?

### SC05-Shell-Environment-Configuration-and-Productivity

**I20 — [shell variables export env printenv and unset](SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md)**

In a clean shell, assign `DEMO=local` without export. What does a child see? After export, what changes? Predict parent value after `env DEMO=temp bash -c 'printf "%s\n" "$DEMO"'`.

**I21 — [path home shell and locale configuration](SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md)**

A sort order varies between two systems and an executable resolves differently. What observations would separate locale drift from PATH drift?

**I22 — [bash startup files profile bashrc and login shells](SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md)**

A Bash script run with `--noprofile --norc` still sees a variable from BASH_ENV. Explain why. Why is `source` risky for unfamiliar files?

**I23 — [history reverse search tab completion and aliases](SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md)**

You recall a command via Ctrl-R and see a stale output path. What should you do before pressing Enter? Why might a noninteractive Bash not expand your alias?

**I24 — [command substitution and arithmetic expansion](SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md)**

Predict arithmetic `3 + 4 * 2` and `7 / 2` in Bash. What does a substitution containing `one\ntwo\n\n` retain if printed with a fixed format and quotes?

### SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities

**I25 — [jobs bg fg nohup disown and terminal sessions](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md)**

A command is launched with nohup but no `&`. Is it automatically backgrounded? Does disown guarantee survival after reboot?

**I26 — [screen and tmux session management](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md)**

A tmux client detaches while its session still exists. What can reattachment recover? What if the server or host stopped?

**I27 — [date cal timezones and timestamps](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md)**

Interpret GNU `TZ=UTC date -d '@0' '+%Y-%m-%dT%H:%M:%SZ'`. Why is subtracting two wall-clock readings not a guaranteed elapsed-duration measurement?

**I28 — [printf echo read and terminal input](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md)**

Given the line `  back\slash  ` followed by newline, explain the expected value after `IFS= read -r line`. What if EOF occurs before a newline?

**I29 — [clear reset stty and terminal recovery](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md)**

A terminal stops showing output after accidental Ctrl-S, or input echo seems absent. What safe observations and recovery choices apply? Does clear erase history?

**I43 — [terminal text editing with nano and vim](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md)**

How would you save and exit a newly edited synthetic file in each editor? In Vim, what does `:q!` discard, and what does it not undo?

### SC07-Bash-Scripting-Fundamentals-and-Control-Flow

**I30 — [bash scripts shebang execution and arguments](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md)**

A Bash script works via `bash output/task.sh` but direct execution fails. Name plausible causes and what to inspect before changing permissions.

**I31 — [bash parameters positional arguments and shift](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md)**

With args `alpha`, `two words`, empty string and `*`, what is `$#`? After one shift, how many arguments remain and what are they?

**I32 — [bash test brackets comparisons and exit codes](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md)**

Predict `[ 4 -gt 2 ]`, `[ 2 -gt 4 ]`, `[[ alpha == a* ]]`, and `[[ alpha == "a*" ]]`. Why are invalid numeric inputs not simply ordinary false?

**I33 — [bash if elif else and case](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md)**

A case arm for unknown action prints an error then ends with successful printf. Why may the script report success? How should the CLI contract distinguish invalid usage?

**I34 — [bash for while until and loop control](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md)**

Why can `for f in $(ls input)` corrupt filenames? What issue arises with a default unmatched glob? Why might a line reader miss an unterminated final line?

**I35 — [bash functions local variables and return status](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md)**

A function prints `alpha` and returns 7. If called by `value=$(func)`, what is captured and what status can the assignment have? Why not combine declaration and substitution when checking failure?

**I36 — [bash indexed and associative arrays](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md)**

An indexed array contains `alpha`, `two words`, empty string and `*`. How many elements? What changes when forwarding using the joined expansion? Is associative iteration sorted by contract?

**I37 — [bash getopts and script help](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md)**

For option string `:n:h`, identify the arguments required for `-n` and `-h`. What should happen with a missing -n argument, unknown option or unexpected operand?

### SC08-Reliable-Secure-and-Portable-Shell-Scripting

**I38 — [bash set options pipefail and error handling](SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md)**

Predict status of `false | true` with and without pipefail. In `set -e; if false; then :; fi; printf 'alive\n'`, does the final printf run?

**I39 — [bash trap cleanup and temporary files](SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md)**

A task returns 7; cleanup succeeds. What status should be reported? If cleanup fails while primary status is 0, what policy should be documented?

**I40 — [bash debugging bash n bash x and shellcheck](SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md)**

A script passes syntax checking but splits one filename into two words. What kind of problem is this? Why can a trace leak secrets?

**I41 — [safe shell scripting quoting untrusted input and no eval](SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md)**

Given literal input `$(printf INJECTED); *`, predict its display when passed as a quoted argument to a fixed printf format. Should it be evaluated as shell code?

**I42 — [portable posix shell vs bash and when to use python](SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md)**

A script uses Bash arrays but declares `#!/bin/sh`. Explain why it can fail. Does passing bash -n and sh -n prove identical execution everywhere?

## 5. Level A — Advanced independent applied exercises

### SC01-Linux-Architecture-Environment-and-Command-Basics

**A01 — [linux distributions kernel user space and shell](SC01-Linux-Architecture-Environment-and-Command-Basics/01-linux-distributions-kernel-user-space-and-shell.md)**

An ML tool runs on one distribution but not another using a similar kernel. Outline a diagnostic plan that separates architecture, kernel, interpreter, libraries and utility dependencies. What evidence would you collect before claiming incompatibility?

**A02 — [linux lab setup ubuntu vm wsl and safe sandbox](SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md)**

Prepare an admission record for a resource-limited local VM. Include trusted software origin, snapshot/recovery, normal user, canonical workspace, versions and optional missing tools. Explain how a paper-only alternative changes evidence status.

**A03 — [terminal shell console and tty](SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md)**

Draw a terminal-to-PTY-to-shell-to-process diagram. Diagnose a pager that works interactively but not in an automated job. Propose an approved noninteractive inspection and a live follow-up.

**A04 — [command syntax options arguments and exit status](SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md)**

A wrapper reports success although a prerequisite failed. Design a status-capture and resulting-state verification experiment; explain 126 and 127 as Bash conventions, not universal application codes.

**A05 — [help man info apropos whatis and command help](SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md)**

Independently build a documentation card for two commands and one builtin. Identify synopsis, supported option, status caveat, side effect, provider/version and a harmless test.

**A06 — [whoami id hostname uname and os release](SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md)**

Produce a redacted inventory for two approved environments; compare kernel and user-space releases, account context and architecture. Explain how these affect a binary artifact without exposing identifiers.

### SC02-Filesystem-Navigation-and-Safe-File-Operations

**A07 — [pwd ls cd and directory navigation](SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md)**

Navigate between input, output and logs without hardcoding a home path. Verify physical locations, record a failed navigation and prove a dependent write did not happen.

**A08 — [absolute relative paths dot dot and home](SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md)**

A script is launched from different directories. Design a path contract that uses a trusted admitted root rather than a caller-controlled cwd. Describe missing components, symlink checks and recovery.

**A09 — [mkdir rmdir touch and mktemp](SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md)**

Construct a private nested scratch workspace with a unique temporary file, verify permissions/contents and remove only the recorded owned file and empty directories. Explain what happens on a name collision or failed creation.

**A10 — [cp mv ln and safe rm](SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md)**

Plan a reversible staging operation with spaces, leading dash, collision and dangling-link cases. Demonstrate on owned fixtures that source bytes and existing targets remain unchanged. Discuss cross-filesystem move risk and why broad recursive deletion is excluded.

**A11 — [cat tac less more head and tail](SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md)**

Design a bounded diagnostic workflow for an owned synthetic log that might be large or non-text. Specify type inspection, preview, pager exit and stopping follow mode. Explain why a preview is not complete validation.

**A12 — [file stat readlink and realpath](SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md)**

Design a preflight that detects link versus regular file, verifies an existing canonical target within the admitted root, and rejects a dangling or out-of-scope path. Discuss why this is not a race-free security design.

### SC03-Command-Resolution-Expansion-and-Quoting

**A13 — [which type command whereis and path](SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md)**

Investigate a simulated wrong-version executable without adding an untrusted PATH directory. Use a clean shell or trusted paths, record resolution and version, and explain how to avoid command shadowing in automation.

**A14 — [shell expansion globbing and hidden files](SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md)**

Write a read-only batch preview that correctly represents no matches, spaces, dash names and hidden-file policy. Compare default versus nullglob in a subshell; never pass broad globs to a removal command.

**A15 — [single double quotes escaping and whitespace](SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md)**

Create an argument-inspection routine and test spaces, empty strings, literal `*`, a leading dash and metacharacters. Explain safe forwarding and the additional validation required before any file operation.

### SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining

**A16 — [stdin stdout stderr and file descriptors](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md)**

Draw fd mappings for a process reading a fixture and writing separate result and diagnostic files. Verify bytes, status and target state with a bounded synthetic producer.

**A17 — [redirection append here documents and here strings](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md)**

Create new synthetic output files and demonstrate append versus replacement, literal versus expanded here-documents, and both redirection orders. Inspect the exact before/after state; explain how to prevent truncation of valuable data.

**A18 — [pipes tee and command composition](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md)**

Build a bounded preview pipeline that retains an intermediate copy, distinguishes diagnostics and checks each component. Explain early-reader exit/SIGPIPE, storage cost and what happens if tee fails.

**A19 — [exit status and command chaining and or semicolon](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md)**

Design a dependency-gated synthetic workflow where a failed setup cannot reach a write. Verify status immediately, deliberately inject a safe failure, and show no dependent output was created.

### SC05-Shell-Environment-Configuration-and-Productivity

**A20 — [shell variables export env printenv and unset](SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md)**

Demonstrate isolated configuration of two synthetic runs using a command-local environment. Verify parent is unchanged and explain risks of dumping environments, credentials or process arguments.

**A21 — [path home shell and locale configuration](SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md)**

Produce a reproducibility manifest with trusted search paths, interpreter, locale, command versions and selected synthetic settings. Test a command-local C locale and explain when byte-oriented behavior may be inappropriate.

**A22 — [bash startup files profile bashrc and login shells](SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md)**

Create a synthetic startup file in the lab and a clean comparison child. Diagnose a terminal-versus-CI difference without reading or changing real profiles; design a rollback plan for a future authorized change.

**A23 — [history reverse search tab completion and aliases](SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md)**

In a dedicated private shell using only synthetic commands, demonstrate safe recall/editing, completion and an alias with no persistence. Explain history privacy, cancellation and why shell history is not reproducible evidence.

**A24 — [command substitution and arithmetic expansion](SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md)**

Design a bounded metadata calculation with validated fixed numeric operands. Demonstrate how a failed substitution is detected and explain integer limits, leading zeros and why arbitrary user arithmetic is unsafe.

### SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities

**A25 — [jobs bg fg nohup disown and terminal sessions](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md)**

In an authorized TTY, manage one bounded owned sleep job (at most 20 seconds), record its verified identity and wait outcome. Explain how you would recover access after detach versus actual host failure; leave no running or stopped job.

**A26 — [screen and tmux session management](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md)**

Using one available multiplexer, create a uniquely named owned session, edit a tiny synthetic note, detach, reattach and verify the note; close that session only. Document the other tool's equivalent steps and record unavailable live checks.

**A27 — [date cal timezones and timestamps](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md)**

Create two representations of the same fixed instant with installed zone data, record versions and explain reproducibility; inspect a calendar if available. No clock or system zone changes.

**A28 — [printf echo read and terminal input](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md)**

Design an interactive synthetic label reader that handles spaces/backslashes, empty input and EOF, reports errors to stderr and never interprets input as code or format. Test with redirected fixture as well as TTY when available.

**A29 — [clear reset stty and terminal recovery](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md)**

Produce a decision tree for terminal presentation, flow-control and process failures. Inspect settings only in a private TTY, document recovery and avoid deliberately corrupting terminal modes.

**A43 — [terminal text editing with nano and vim](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md)**

Edit two owned new notes, verify persisted bytes outside editor, demonstrate a discard-unsaved-changes case, and document unavailable editor as pending. Explain why real config editing requires a separate backup plan.

### SC07-Bash-Scripting-Fundamentals-and-Control-Flow

**A30 — [bash scripts shebang execution and arguments](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md)**

Write a tiny non-mutating script with documented interpreter, one synthetic argument and an explicit result/status contract. Run by Bash and direct execution only after verifying the new file and authorized user-execute permission.

**A31 — [bash parameters positional arguments and shift](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md)**

Write a safe forwarding interface that validates argument count, supports a no-argument case and preserves spaces, empty arguments and literal wildcard. Verify each argument independently without relying on a display that loses boundaries.

**A32 — [bash test brackets comparisons and exit codes](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md)**

Design a validation table for a controlled regular file, directory, missing name and symbolic link, plus fixed numeric bounds. Separate malformed inputs from expected false and reject out-of-scope paths.

**A33 — [bash if elif else and case](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md)**

Implement a non-mutating allowlisted mode selector (`inspect`, `help`) with usage errors, correct streams and status. Test valid mode, unknown mode, missing mode and metacharacter input without executing it.

**A34 — [bash for while until and loop control](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md)**

Implement a bounded read-only iteration over exact allowed fixture names or arguments, including empty input and a name containing spaces. Show termination and test one skip condition; no endless polling.

**A35 — [bash functions local variables and return status](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md)**

Refactor a synthetic inspection workflow into validation and reporting functions. Verify missing-input failure, stdout/stderr separation and a local variable not overwriting the caller in a direct call.

**A36 — [bash indexed and associative arrays](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md)**

Build an argument vector for a fixed harmless command and a fixed-key label map. Verify boundaries and count, include empty argument, and document Bash version/portability. No untrusted subscripts or eval.

**A37 — [bash getopts and script help](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md)**

Design a CLI interface accepting `-n LABEL` and `-h` with a fixed non-mutating behavior. Test no flags, help, whitespace label, missing value, unknown flag, `--`, extra operand and parser reuse in one shell.

### SC08-Reliable-Secure-and-Portable-Shell-Scripting

**A38 — [bash set options pipefail and error handling](SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md)**

Design a finite failure matrix for a synthetic pipeline and a missing required variable. Preserve primary status, verify result independently, explain conditional exceptions and do not mask failures with a blanket `|| true`.

**A39 — [bash trap cleanup and temporary files](SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md)**

Design a private temporary-file lifecycle for a finite task, with success, controlled failure and cleanup-failure plan. Verify exact owned resources and an untouched sentinel. Simulate abrupt termination on paper, not by killing unrelated processes.

**A40 — [bash debugging bash n bash x and shellcheck](SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md)**

Construct a minimal synthetic reproducer, classify a defect, check syntax and static analysis if installed, use a bounded redacted trace only after review, repair one cause and rerun success and failure tests.

**A41 — [safe shell scripting quoting untrusted input and no eval](SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md)**

Design a restricted read-only CLI that rejects unsupported operations, traversal, links and control characters, handles a leading dash under an explicit operand policy, preserves arguments and records no secrets. Test a rejection matrix without executing hostile strings.

**A42 — [portable posix shell vs bash and when to use python](SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md)**

Write an architecture decision note comparing a bounded command wrapper with a complex Unicode/structured-data workflow. Test an independently written portable subset on available sh and Bash, record utility differences and defer advanced Python implementation.

## 6. Command prediction laboratory — P01–P12

For each item, predict exact output (including spaces and newline boundaries), stderr, status and state changes before running. Use the admitted fixture from section 2 and a fresh clean Bash child or dedicated shell for each. Never combine snippets blindly. Every item is bounded; P04 alone creates two new named outputs. If those names already exist (including dangling links), stop and create a new fixture. For expected nonzero results, record status immediately; do not treat them as unexpected failures. To capture stdout/stderr separately, set up new owned log paths before execution. In P04 original stdout is the caller's destination; it need not be a physical terminal. All predictions assume successful redirections and available tools unless the question deliberately introduces a controlled failure.

### P01 — Argument boundaries

Identify each output line and number of data arguments. Why is the unquoted expansion different?

```bash
x='red blue'
printf '<%s>\n' '$x' "$x" $x ''
```

### P02 — Globs and no matches

Predict the displayed pattern and array count; explain why a quoted or unmatched pattern is not evidence of a file.

```bash
printf '<%s>\n' input/*.missing
( shopt -s nullglob; names=(input/*.missing); printf 'count=%s\n' "${#names[@]}" )
```

### P03 — Separate streams

Predict stdout and stderr independently, and final command status. No redirection changes in the parent shell.

```bash
bash -c 'printf "result\n"; printf "warning\n" >&2; exit 7'
```

### P04 — Redirection order

Predict terminal stdout/stderr and exact bytes in the two new files. Use only fresh output paths.

```bash
bash -c 'printf "normal\n"; printf "diag\n" >&2' > output/p04-a.txt 2>&1
bash -c 'printf "normal\n"; printf "diag\n" >&2' 2>&1 > output/p04-b.txt
```

### P05 — Pipeline failure

Predict the two printed status values. Which stage failed? Why does the option matter?

```bash
( set +o pipefail; false | true; printf 'default=%s\n' "$?" )
( set -o pipefail; false | true; printf 'pipefail=%s\n' "$?" )
```

### P06 — Conditional lists

Predict which messages appear and the final list status.

```bash
false && printf 'never\n'
true && false || printf 'fallback\n'
false; printf 'continued\n'
```

### P07 — Environment inheritance

Assume DEMO initially unset. Predict four printed values, explaining temporary override.

```bash
unset DEMO
DEMO=local
bash -c 'printf "%s\n" "${DEMO-absent}"'
export DEMO
bash -c 'printf "%s\n" "$DEMO"'
env DEMO=temp bash -c 'printf "%s\n" "$DEMO"'
printf '%s\n' "$DEMO"
unset DEMO
```

### P08 — Substitution and arithmetic

Predict exact output lines, including brackets. Explain trailing newline removal, precedence and integer division.

```bash
v=$(printf 'a\nb\n\n')
printf '<%s>\n' "$v"
printf '%s %s\n' "$((2+3*4))" "$((9/2))"
```

### P09 — Positional arguments

Predict the count and each forwarded element. `set --` modifies only the dedicated shell, so use this subshell.

```bash
( set -- alpha 'two words' '' '*'; printf 'count=%s\n' "$#"; shift; printf '<%s>\n' "$@" )
```

### P10 — Functions and assignment status

Predict captured value, status, stderr and why a function can produce useful data while failing.

```bash
report() { printf 'sample\n'; printf 'problem\n' >&2; return 7; }
value=$(report)
rc=$?
printf 'value=%s status=%s\n' "$value" "$rc"
```

### P11 — Arrays and comparisons

Predict count, elements and two branch results. Requires Bash arrays.

```bash
items=('one' 'two words' '' '*')
printf 'count=%s\n' "${#items[@]}"
printf '<%s>\n' "${items[@]}"
if [[ alpha == a* ]]; then printf 'pattern\n'; fi
if [[ alpha == "a*" ]]; then printf 'literal match\n'; else printf 'literal differs\n'; fi
```

### P12 — Errexit exceptions and literal data

Predict the output from the child and the fixed-format display. Explain why no unsafe evaluation occurs.

```bash
bash -c 'set -e; if false; then :; fi; printf "survived\n"'
arg='$(printf INJECTED); *'
printf '<%s>\n' "$arg"
```

## 7. Integrated independent problems — X01–X08

These problems are deliberately smaller than full projects and different from formal mastery tasks. Solve independently after the relevant labs. Specify success and failure criteria before implementation; retain initial predictions and failed attempts. Each uses only the authorized fixture. No complete solution is included. The supplied contracts are requirements, not implementation templates.

### X01 — Reproducible tool-selection report (SC01, SC03, SC05)

A teammate claims two Linux environments are identical because both report Linux. Prepare a sanitized report that distinguishes kernel release, distro, machine architecture, effective user class, current shell, selected executable and locale. Choose two builtins/utilities and use installed help to justify flags. If only one environment is available, compare it against a clearly illustrative manifest, not a fabricated second observation. Investigate one simulated missing utility without installing it. Deliver a concise inventory, version/source notes, execution stack diagram, conclusion and limitations. Verify that no private hostname, username, home or full environment is published. Explain why this matters for a reproducible engineering workstation.

### X02 — Safe copy and collision audit (SC02, SC03, SC08)

Stage two selected input files into a fresh `output/staging` directory, preserving the original source bytes. Include a space-containing name and a leading dash. Define a no-overwrite contract before implementing. Create one additional synthetic destination collision and a link pointing to another owned file inside this fixture; reject both without mutating their contents. Treat path escape as a paper-only test; no outside targets need be created. Deliver a before/after inventory, exact source/destination evidence, negative-test record, untouched sentinel and cleanup plan. Explain hard links versus copies and why canonicalization alone does not secure hostile concurrent writes.

### X03 — Diagnostic stream integrity (SC04, SC08)

Create two bounded synthetic producers that both emit a result and diagnostic, one ending 0 and one ending 7. Route data and diagnostics into separate fresh files and show why a downstream consumer can conceal the failing producer. Capture component and pipeline statuses immediately, independently verify bytes and define when an artifact can be considered valid. Include an append test and a failed prerequisite that must not create output. Deliver a descriptor diagram, expected/actual table and failure conclusion; no real service logs.

### X04 — Configuration drift without real profile edits (SC01, SC03, SC05)

A synthetic noninteractive task requires `DEMO_LABEL`. Reproduce absent variable, exported variable, command-local override and a fixture-only startup configuration. Compare a clean invocation and the synthetic BASH_ENV invocation. Document shell selection, command resolution and one deterministic locale example. Verify parent variable state before and after, and document that your commands never target real startup files; never read, write or source real startup files for this task. Deliver a diagnosis tree and explain the trade-off between convenience aliases and reproducible script interfaces.

### X05 — Bounded session and editing recovery (SC06)

Using a real admitted TTY, create an owned session with a unique name using one available multiplexer. Run a bounded sleep (at most 20 seconds), collect completion evidence, create and verify a synthetic note using an available editor, detach and reattach while the server is alive, and close only the owned session. Describe the other multiplexer and editor if unavailable; record live evidence as pending. Do not deliberately break terminal state or simulate host failure by rebooting. Deliver a session lifecycle diagram and distinguish job status, terminal recovery and workload durability.

### X06 — Read-only label and file preview CLI (SC02, SC03, SC07)

Implement an independent Bash script for the fixed admitted fixture. Accept `-h` and `-n LABEL` plus one to four allowlisted input basenames. Treat every argument as data. Reject missing/unknown options, unsupported names, links, traversal, control characters and missing files. For valid inputs, print the label and first line of each file in caller order. No mutation: stdout is result, stderr diagnostics; proposed exit contract 0 success, 2 usage/input error, 1 operational error. Use functions, a bounded loop and an array where appropriate. Help is non-mutating. Include whitespace filename, leading dash via end-of-options handling, empty label policy (define it), repeated input policy (define it), zero operands and invalid paths. Reject all invalid operands before emitting result lines; operational failures must be nonzero and partial output documented. Supply your own script, test matrix and evidence; verify original bytes unchanged.

### X07 — Recoverable temporary output exercise (SC04, SC07, SC08)

Implement a finite script that creates exactly one private temporary file under `scratch`, writes a fixed synthetic record, reports success or a deliberately selected failure, and cleans only its owned file. Specify status 0 and a nonzero controlled failure, explicit error checks and primary-status preservation. Test creation failure safely by using a fixture path that is an existing regular file as a directory; do not change permissions broadly. For cleanup failure and abrupt kill, design paper scenarios with reconciliation steps instead of intentionally causing unsafe state. Verify sentinel unchanged and scratch empty after ordinary and controlled-failure runs. Syntax check, static analysis if installed, functional tests and limitations required. No arbitrary commands from input.

### X08 — Engineering review and language decision (SC01–SC08)

Review your X06 or X07 implementation as an engineer. Draw the flow from arguments through validation, execution, streams, status and cleanup. Identify one boundary error, add a negative test, repair the defect independently and repeat tests. Compare a portable `sh` subset and Bash-specific constructs; justify when a larger structured-data workflow belongs in Python instead of shell. Write a short decision record with constraints, trade-offs, version limitations, test evidence, and next curriculum module that owns the deeper topic. No advanced Python, deployment or network implementation is expected.

## 8. Coverage, practice tracking and remediation

The ID-to-lesson map below links all 43 lessons. Each row corresponds to F, I and A questions. Lesson 43 remains in SC06 before 30, matching the original tree. Integrated practice reuses, not replaces, the following labs and projects.

| Practice area | Linked laboratory | Related integrated practice |
|---|---|---|
| Lab 01 | [terminal navigation and help scavenger hunt](Labs/01-terminal-navigation-and-help-scavenger-hunt.md) | X01 |
| Lab 02 | [safe file operations in a sandbox](Labs/02-safe-file-operations-in-a-sandbox.md) | X02 |
| Lab 03 | [stream redirection and exit status experiments](Labs/03-stream-redirection-and-exit-status-experiments.md) | X03 |
| Lab 04 | [environment path and shell startup diagnosis](Labs/04-environment-path-and-shell-startup-diagnosis.md) | X04 |
| Lab 05 | [persistent terminal session and background job lab](Labs/05-persistent-terminal-session-and-background-job-lab.md) | X05 |
| Lab 06 | [bash arguments conditions loops and functions lab](Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) | X06 |
| Lab 07 | [shellcheck debugging and cleanup lab](Labs/07-shellcheck-debugging-and-cleanup-lab.md) | X07–X08 |

Consult [lab guide](Labs/README.md) for required practical evidence and [project guide](Projects/README.md) plus [project acceptance criteria](Projects/project-acceptance-criteria.md) for the three independent projects:

- [01-reproducible-engineering-workspace-bootstrap.md](Projects/01-reproducible-engineering-workspace-bootstrap.md)
- [02-interactive-dataset-file-organizer-with-safe-bash.md](Projects/02-interactive-dataset-file-organizer-with-safe-bash.md)
- [03-reliable-command-line-job-runner-with-logs-and-exit-codes.md](Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md)

| Lesson | F/I/A IDs | Revision target |
|---|---|---|
| [01](SC01-Linux-Architecture-Environment-and-Command-Basics/01-linux-distributions-kernel-user-space-and-shell.md) | F01, I01, A01 | linux distributions kernel user space and shell |
| [02](SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | F02, I02, A02 | linux lab setup ubuntu vm wsl and safe sandbox |
| [03](SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | F03, I03, A03 | terminal shell console and tty |
| [04](SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | F04, I04, A04 | command syntax options arguments and exit status |
| [05](SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | F05, I05, A05 | help man info apropos whatis and command help |
| [06](SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md) | F06, I06, A06 | whoami id hostname uname and os release |
| [07](SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | F07, I07, A07 | pwd ls cd and directory navigation |
| [08](SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md) | F08, I08, A08 | absolute relative paths dot dot and home |
| [09](SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | F09, I09, A09 | mkdir rmdir touch and mktemp |
| [10](SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | F10, I10, A10 | cp mv ln and safe rm |
| [11](SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md) | F11, I11, A11 | cat tac less more head and tail |
| [12](SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | F12, I12, A12 | file stat readlink and realpath |
| [13](SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | F13, I13, A13 | which type command whereis and path |
| [14](SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) | F14, I14, A14 | shell expansion globbing and hidden files |
| [15](SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | F15, I15, A15 | single double quotes escaping and whitespace |
| [16](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) | F16, I16, A16 | stdin stdout stderr and file descriptors |
| [17](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | F17, I17, A17 | redirection append here documents and here strings |
| [18](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md) | F18, I18, A18 | pipes tee and command composition |
| [19](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | F19, I19, A19 | exit status and command chaining and or semicolon |
| [20](SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md) | F20, I20, A20 | shell variables export env printenv and unset |
| [21](SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md) | F21, I21, A21 | path home shell and locale configuration |
| [22](SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md) | F22, I22, A22 | bash startup files profile bashrc and login shells |
| [23](SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md) | F23, I23, A23 | history reverse search tab completion and aliases |
| [24](SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | F24, I24, A24 | command substitution and arithmetic expansion |
| [25](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md) | F25, I25, A25 | jobs bg fg nohup disown and terminal sessions |
| [26](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md) | F26, I26, A26 | screen and tmux session management |
| [27](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md) | F27, I27, A27 | date cal timezones and timestamps |
| [28](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md) | F28, I28, A28 | printf echo read and terminal input |
| [29](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md) | F29, I29, A29 | clear reset stty and terminal recovery |
| [43](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md) | F43, I43, A43 | terminal text editing with nano and vim |
| [30](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md) | F30, I30, A30 | bash scripts shebang execution and arguments |
| [31](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md) | F31, I31, A31 | bash parameters positional arguments and shift |
| [32](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md) | F32, I32, A32 | bash test brackets comparisons and exit codes |
| [33](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md) | F33, I33, A33 | bash if elif else and case |
| [34](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md) | F34, I34, A34 | bash for while until and loop control |
| [35](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md) | F35, I35, A35 | bash functions local variables and return status |
| [36](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md) | F36, I36, A36 | bash indexed and associative arrays |
| [37](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md) | F37, I37, A37 | bash getopts and script help |
| [38](SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) | F38, I38, A38 | bash set options pipefail and error handling |
| [39](SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md) | F39, I39, A39 | bash trap cleanup and temporary files |
| [40](SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md) | F40, I40, A40 | bash debugging bash n bash x and shellcheck |
| [41](SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md) | F41, I41, A41 | safe shell scripting quoting untrusted input and no eval |
| [42](SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md) | F42, I42, A42 | portable posix shell vs bash and when to use python |

### 8.1 Formative self-review (not a grading gate)

Use a suggested 0–2 scale for each F/I item: 0 incorrect or unable to explain; 1 partly correct but misses a mechanism, constraint or consequence; 2 correct mechanism plus justification and relevant caveat. For P, check stdout, stderr, status and any changes independently; mark each component correct, incorrect or not applicable. For A/X use the acceptance checklist below and mark demonstrated, needs revision, pending, or not applicable with explanation. Do not combine the formative scores into an official mastery grade. Formal Gate A, B and C decisions belong to the [mastery assessment](mastery-assessment.md) and project rubric. Safety issues cannot be offset by high practice scores.

| Check | Required evidence for independent practice |
|---|---|
| Scope | Authorized normal-user environment, exact owned resources and bounded task. |
| Reasoning | Explain why selected commands/constructs work and why alternatives differ. |
| Correctness | Predicted and actual output, status and resulting state agree or differences explained. |
| Failure handling | At least one relevant negative test for an implemented workflow; no silent false success. |
| Safety | Input and sentinel preserved, no unintended writes, no secrets, no unrelated process changes. |
| Reproducibility | Fresh fixture variant, documented versions, repeatable independent steps. |
| Cleanup | Owned resources reconciled and interactive jobs/sessions ended; no blind deletion. |
| Evidence | Observed versus documented/simulated separated, missing capability recorded pending. |

For any missed item, return to its exact linked lesson, explain the mechanism, inspect installed docs, reproduce a minimal safe case, and attempt a new variant without help. Preserve the first answer. For a safety failure, stop, recover and revisit admission before any retry. If no TTY or optional utility is available, record pending live work and do not award practical completion. If the correct result depends on local version, record both documented expectation and observation rather than treating one implementation as universal.

## 9. Separate self-check section — read only after your attempt

**Stop here until you have attempted the selected questions.** These explanations are formative verification cues, not full implementations or an answer key to the formal mastery assessment. They are not observations from your lab. Compare reasoning, not exact wording. For A/X, use the requirements and section 8 evidence checklist; complete solutions remain withheld until your independent attempt. Where a command is mentioned only conceptually, do not execute it outside the safety contract.

### 9.1 Foundational answers and reasoning cues

**F01.** A distribution packages a kernel and user-space components; Bash is a user-space interpreter; applications request kernel services through system calls, often via libraries.

**F02.** Native uses the installed OS; VM has a guest; WSL 2 uses a Linux kernel in a managed VM; containers share a kernel in the usual Linux container model. A directory does not enforce access boundaries.

**F03.** A terminal is an interface, shell an interpreter; a PTY provides terminal-like device endpoints. Nested shells can share a terminal.

**F04.** The command is head, `-n` option, `2` value, `--` ends options for this utility, and the path is the operand. Shell builds arguments; utility interprets them.

**F05.** Builtin help covers Bash builtins; man provides sectioned manuals; Info linked documentation; apropos searches descriptions; whatis gives short descriptions; help flags vary.

**F06.** whoami reports effective user name; id reports IDs/groups; hostname reports node name; uname kernel/system properties; os-release distribution metadata.

**F07.** cwd is per process; `pwd -P` resolves physical path; ls lists entries including dot names with -a and metadata with -l; cd changes the current shell's cwd.

**F08.** Absolute paths start at root; relative paths start at cwd; dot and dot-dot refer to directory relationships; unquoted leading tilde can expand, while quoted tilde is literal.

**F09.** mkdir creates directories; -p makes parents; rmdir removes empty directories; touch creates missing files or updates timestamps; mktemp creates unique resources.

**F10.** Copy creates separate data; rename changes names (cross-filesystem move may copy/remove); hard links share inode; symlink holds path; rm unlinks a name, not guaranteed secure erase.

**F11.** cat streams data, tac reverses records, pagers navigate interactively, head/tail select ends. Inspect file type first; avoid unknown binary data.

**F12.** file estimates type; stat shows metadata; readlink returns link text; realpath canonicalizes; -e requires existing components.

**F13.** Shell-aware type and command -v describe resolution; which typically searches executables; whereis searches configured locations. PATH order and shell lookup rules matter.

**F14.** Globs select names before command invocation; dot names require an explicit leading dot or suitable option; regex is a different language.

**F15.** Single quotes preserve literal text; double quotes allow certain expansions while retaining argument boundaries; backslash escapes in context. Quoting is not authorization.

**F16.** Descriptors are per-process integer handles; default streams can be connected to files, pipes or terminal devices. Streams and status are independent.

**F17.** The shell sets redirections before running commands; > truncates/creates, >> appends, quoted delimiter prevents body expansion, here-string supplies a string and newline.

**F18.** A pipe conveys a byte stream through bounded buffering; tee copies stdin to stdout and file(s); ordinary pipe carries stdout, not stderr.

**F19.** Semicolon sequences regardless of ordinary status; && needs success, || needs failure; Bash uses status 0 as true for conditions.

**F20.** Shell variables belong to shell; export passes selected values to child environment; env can override per command, printenv reads environment, unset removes selected variables/functions.

**F21.** PATH search order, HOME conventional home, SHELL often login shell, locale controls collation/messages/formatting; LC_ALL overrides categories.

**F22.** Login: /etc/profile then first readable personal login file; interactive non-login: ~/.bashrc; ordinary noninteractive Bash may read BASH_ENV. Distribution, sh invocation and other special cases vary.

**F23.** History recalls commands; reverse search finds earlier entries; completion helps names; aliases substitute tokens, not arbitrary argument interfaces.

**F24.** Command substitution captures stdout and removes trailing newlines; quote captured text. Arithmetic expansion uses integer arithmetic; prefer modern syntax over backticks.

**F25.** Jobs are shell-tracked commands/pipelines; background execution is distinct from hangup handling and job-table removal; wait collects child/job status.

**F26.** Multiplexers maintain terminal sessions separately from attached clients; windows/panes organize terminal workloads; commands and keybindings differ.

**F27.** Zone changes display, not the represented instant; epoch counts seconds from the epoch under ordinary Unix conventions; cal shows calendar, UTC supports comparison.

**F28.** printf has explicit formatting; echo behavior varies; read reads fields/lines, -r avoids backslash interpretation, IFS= preserves surrounding whitespace.

**F29.** clear affects display, reset reinitializes terminal, stty inspects/changes line discipline; canonical mode buffers line input and echo displays typed characters.

**F43.** Nano is modeless; Vim modal; buffer is in-memory editing state, which may differ from saved file.

**F30.** bash file explicitly chooses Bash; direct execution needs executable permission and valid interpreter; source/dot run in current shell. Shebang informs direct interpreter selection.

**F31.** $0 name, positional values, $# count; "$@" preserves each argument, "$*" joins; shift removes leading args; colon default handles unset or empty.

**F32.** Single brackets are command syntax with required tokens; double brackets Bash conditional syntax; pattern RHS differs when quoted; numeric comparisons require suitable operands.

**F33.** if runs conditions and tests statuses; case matches patterns and branches; use explicit error statuses in CLI validation.

**F34.** for iterates words or arithmetic control; while continues on success, until on failure; break ends loop, continue skips iteration.

**F35.** Functions have positional parameters; local is dynamically scoped; return sets status while printf produces data; exit terminates shell context.

**F36.** Indexed arrays use integer indexes; associative arrays use string keys (Bash 4+); quoted @ preserves elements, quoted * joins.

**F37.** getopts parses short options; OPTARG stores option argument or error detail, OPTIND next index; leading colon supports explicit error handling; shift parsed options away.

**F38.** errexit has contextual exceptions; nounset rejects many unset expansions; pipefail uses rightmost nonzero status; PIPESTATUS records stage statuses until overwritten.

**F39.** Create unique private resources, register cleanup, preserve primary failure, report cleanup failures; SIGKILL/power loss cannot run traps.

**F40.** Syntax check parses; tracing executes and displays expanded commands; static analysis flags patterns; tests check actual contract.

**F41.** Untrusted data must remain data; quote and use arrays, fixed commands, supported end-of-options markers, validation and authorized path boundaries. Avoid eval and dynamic shell code.

**F42.** Choose a matching interpreter; POSIX-style constructs and utilities offer broader portability, Bash extensions require Bash; complex data and testing favor a general-purpose language.

### 9.2 Intermediate answers and reasoning cues

**I01.** Kernel family and distribution identity answer different questions; distribution metadata helps choose its package ecosystem; verify architecture and release separately.

**I02.** Use an authorized Linux-home workspace, not a host mount; stop root execution. Verify environment, rights, capacity and recovery rather than reinstalling.

**I03.** A terminal path versus a diagnostic and nonzero status; shell interactivity and terminal attachment are separate properties.

**I04.** First requests long listing, second names an operand `-l`; the final status belongs to printf if no intervening command ran.

**I05.** Indexes/manuals can be missing or outdated; identify the actual utility and consult local help or corresponding official documentation.

**I06.** UID is nonzero, reported architecture x86_64 and distro ID ubuntu. No GPU or physical host identification follows from these values alone.

**I07.** Still in input; failed cd leaves cwd unchanged. A later relative write could hit the wrong directory.

**I08.** Both resolve to the input sample in this fixture. Relative symlink text is resolved relative to the link's containing directory, not the caller's cwd.

**I09.** touch does not truncate the existing file; timestamps may change. rmdir fails if not empty; inspect rather than escalate.

**I10.** Hard link still names the same file; symbolic link becomes dangling if the named target is absent. No real deletion is needed for prediction.

**I11.** alpha/beta; gamma; gamma/beta/alpha. Follow mode waits for updates until stopped.

**I12.** readlink can print the stored text even if dangling; realpath -e fails; stat inspects link itself by default, -L attempts target.

**I13.** cd is a shell builtin; which may not report it. Bash can cache external paths; functions/aliases or PATH order can change selection.

**I14.** Three .txt names, each one argument; default unmatched literal, nullglob removes it, failglob raises expansion error. Ordering depends on locale.

**I15.** Arguments after format are literal $x, one `two words`, then two and words. Quoted empty value remains one empty argument.

**I16.** Normal output and a diagnostic occurred; 7 is nonzero and interpretation is program-specific. Neither output alone proves task success.

**I17.** First both reach out; second stderr retains original stdout while stdout goes to out. Duplication captures the current descriptor mapping.

**I18.** Default status 0; pipefail gives 1 in this case. Last-stage success does not certify upstream work.

**I19.** fallback prints because the middle command fails. C can run even when A succeeds if B fails.

**I20.** First child lacks DEMO; after export sees local; temporary child sees temp, parent stays local.

**I21.** Compare actual `type`/`command -v`, provider versions and selected locale values; don't infer from shell name or dump all variables.

**I22.** Those flags do not suppress BASH_ENV for ordinary noninteractive Bash. source executes in current shell, not merely reads data.

**I23.** Inspect and edit the whole command, confirm target and authorization; noninteractive Bash normally does not expand aliases unless configured.

**I24.** 11 and 3; substitution retains embedded newline between one and two, removes trailing newlines.

**I25.** No automatic backgrounding; disown does not guarantee durability or host-reboot survival.

**I26.** Reattach accesses live session state if server and host remain; not a recovery mechanism for a destroyed server or reboot.

**I27.** 1970-01-01T00:00:00Z; clock adjustments may change wall-clock readings, so not guaranteed monotonic.

**I28.** Value retains surrounding spaces and backslash; EOF before newline may leave partial data but return nonzero, so contract must decide how to handle it.

**I29.** Ctrl-Q can resume configured flow control; inspect correct TTY, consider opening clean terminal or appropriate sane/reset recovery; clear does not guarantee history/scrollback removal.

**I43.** Nano Ctrl-O/Enter then Ctrl-X; Vim Esc then :wq/Enter. :q! discards unsaved edits, not already saved changes.

**I30.** Check executable permission, shebang/path, line endings, mount policy and file identity; don't chmod unrelated paths or grant broad permissions.

**I31.** 4 before shift, 3 after: `two words`, empty, literal `*`; quote forwarding.

**I32.** 0, 1, 0, 1 respectively; invalid operands can produce diagnostics/error status, not valid comparison evidence.

**I33.** A successful diagnostic command can become final status 0. Invalid usage should return a documented nonzero code, e.g. 2 in this module's proposed contract.

**I34.** Command substitution loses boundaries through splitting/globbing; default unmatched glob stays literal; read may assign partial final line while returning nonzero.

**I35.** value receives alpha (trailing newline removed if present), assignment status 7; a declaration builtin may mask substitution status.

**I36.** 4 elements; joined form typically gives one argument, losing individual boundaries. Associative order is not a sorted contract.

**I37.** -n needs a value, -h none. Distinguish missing and unknown option and reject unexpected operands under documented status/usage contract.

**I38.** 0 without, 1 with pipefail; conditional false is an errexit exception and alive prints.

**I39.** Report 7 when cleanup succeeds; on primary success plus cleanup failure, document nonzero or explicit failure reporting; reconcile stale resource safely.

**I40.** Logical/argument handling defect, possibly causing runtime failure. Traces can expose expanded sensitive arguments/values; use synthetic data only.

**I41.** Literal text displays unchanged; shell does not recursively parse expanded text as code. Never evaluate it or pass it to a dynamic shell program.

**I42.** An sh implementation may reject Bash-specific syntax or behave differently. Syntax checks and two local shells do not establish universal conformance.

### 9.3 Prediction checks (expected, not learner-observed)

These outputs assume the stated fresh Bash/GNU environment. All displayed stdout blocks end in a newline. Unless stated otherwise, stderr is empty and the last command status is 0. P04 writes two files; other snippets leave fixture file contents unchanged. In P05/P06/P10 distinguish the intermediate statuses from the overall snippet status.

**P01 — expected stdout**

```text
<$x>
<red blue>
<red>
<blue>
<>
```

Literal, quoted value, two split words, and empty argument.

**P02 — expected stdout**

```text
<input/*.missing>
count=0
```

Default unmatched glob stays literal; nullglob removes it; the subshell isolates option change.

**P03 — expected stdout**

```text
result
```

stderr is `warning` plus newline, status 7; normal output does not prove success.

**P04 — expected stdout**

```text
diag
```

Both lines in p04-a.txt; normal only in p04-b.txt. Diagnostic of second command reaches original stdout. Status 0 assuming redirections succeed.

**P05 — expected stdout**

```text
default=0
pipefail=1
```

First stage fails in both, but status policy changes. Subshell isolation leaves caller options unchanged.

**P06 — expected stdout**

```text
fallback
continued
```

First right-hand command skipped; middle failure causes fallback; semicolon allows continued; final printf succeeds.

**P07 — expected stdout**

```text
absent
local
temp
local
```

Unexported variable absent from child; export enables inheritance; command-local value does not change parent.

**P08 — expected stdout**

```text
<a
b>
14 4
```

Internal newline remains, trailing newlines removed; multiplication first, integer division truncates.

**P09 — expected stdout**

```text
count=4
<two words>
<>
<*>
```

Shift removes first argument; quoted @ preserves the other three including empty and literal glob.

**P10 — expected stdout**

```text
value=sample status=7
```

stderr is problem plus newline; assignment without a command reports substitution status; final printf is not that status.

**P11 — expected stdout**

```text
count=4
<one>
<two words>
<>
<*>
pattern
literal differs
```

Quoted array expansion preserves elements; unquoted RHS in [[ ]] is a pattern; quoted RHS literal.

**P12 — expected stdout**

```text
survived
<$(printf INJECTED); *>
```

Expected false condition is exempt from errexit. Fixed format and quoted expansion pass the string as data, not shell syntax.

### 9.4 Independent problem review prompts (no full solutions)

For X01, show how each reported observation supports a particular claim. For X02, demonstrate refusal and unchanged original bytes, not just a successful copy. For X03, prove the difference between stream content and status. For X04, show which process owns each configuration value. For X05, demonstrate session and job ownership and cleanup; no durable recovery claim. For X06, show a stable argument contract and negative tests before any result on invalid input. For X07, show exact ownership, status and cleanup evidence. For X08, explain your repair with a new regression test and state implementation limits. For every A task, derive the acceptance evidence from its own contract and the checklist; if a question asks for a design instead of implementation, provide reasoning, proposed checks and limits rather than invented observations.

## 10. Progression decision

When your independent practice is consistently correct and safe, complete remaining labs and projects, then attempt the formal mastery assessment under its own permitted-reference and independence rules. Do not equate this question bank or a high self-check score with module completion. Use the stage progress tracker to record remaining gaps. The subsequent module is `02-Linux-Filesystem-and-System-Administration/`, only after admission and mastery gates. Defer advanced permissions/services/storage, text processing, networking, remote management and performance analysis to their owning modules. Your goal is to explain, predict, execute safely, verify and defend the work without relying on an answer key.
