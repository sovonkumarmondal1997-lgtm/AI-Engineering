# Linux Fundamentals and Command Line — Command Cheat Sheet

**Discipline:** Computer Fundamentals · **Stage:** Linux Fundamentals · **Module:** 01  
**Reference scope:** lessons 01–43 (study lesson 43 before 30), Labs 01–07 and Projects 01–03.  
**Target:** admitted ordinary-user Bash on GNU/Linux; Bash-specific syntax and nonportable utilities are marked.  
**Use with:** [module guide](README.md), [lab guide](Labs/README.md), [project guide](Projects/README.md), [recall and troubleshooting drills](command-recall-and-troubleshooting-drills.md), [learning notes](learning-notes.md).

## 1. Read first: admission, notation and status

This is a lookup reference, not a replacement for theory, independent practice or the governing [safe-command execution policy](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md). Retrieve the upstream policy before running anything. Only admitted A/B work is in scope; C/D system changes are deferred. Installation is separately authorized. The labels below describe **local reference risk**, not a redefinition of those upstream classes.

| Tag | Meaning |
|---|---|
| R | Inspect/read known authorized data; output may still be sensitive. |
| S | Change only the dedicated lab shell, terminal or owned short-lived job/session. |
| W | Create, modify or release explicitly named synthetic resources inside the admitted private lab. |
| D | Documentation-only until the needed tool, runtime, permission or supervision is available. |

Provider tags: **B** = Bash builtin or Bash language (including Bash-specific flags); **P** = portable shell-language baseline (not a claim about every option); **G** = GNU Coreutils external utility; **E** = other external utility (verify package/version); **I** = interactive feature/key sequence. A command may have more than one implementation. For example, `pwd`, `test`, `printf`, `echo`, `true` and `false` may resolve to a builtin or executable. `type -a NAME` shows candidates; `command -v NAME` reports current resolution. Examples of options use the indicated provider. `NAME`, `FILE`, `DIR`, `N`, `PID`, `JOB` and `SESSION` in syntax descriptions are placeholders, not literal arguments. Pipe-table escapes render as literal pipes. Do not copy the Markdown escape into a command.

**Status convention:** 0 usually means that the particular command succeeded. Nonzero may indicate an expected false predicate, a difference, cancellation, a usage error or a failure. Consult the provider's status contract. Capture `$?` in the very next assignment or inspect via `if`; logging first destroys the original status. Verify bytes, paths and state independently. A command with status 0 can still have undesired side effects. Bash uses 126 for a found command that cannot be executed and 127 for command not found. For a process terminated by signal N, Bash conventionally reports 128+N (e.g., 130 for SIGINT); a program can also deliberately return that number. Do not infer the cause from status alone.

**Execution boundaries:** All examples are independent lookups unless a sequence is explicitly labeled. Use a fresh fixture for each write sequence; do not execute every row in order. Inspect the physical working directory, exact source and destination, types and link targets, permissions and ownership first. A quoted name can still escape the workspace; `--` ends options only for supporting commands. Neither a private directory nor a canonical-path check is a security sandbox against hostile concurrent changes. Do not run as root, edit real configuration, operate on host mounts, use arbitrary external input, execute recalled destructive commands, or perform recursive/force deletion. Use only bounded synthetic text and private logs. Never expose full environment, real history, credentials or unredacted identity. For interactive commands, use a dedicated admitted terminal, not CI or a shared session.

### Shared fixture for the examples

The roadmap's standard workspace is reproduced here in guarded form. Start in a **fresh dedicated Bash shell** (errexit and nounset off for the deliberate failure demonstrations), with an approved, owned Linux home (not a symlink, not a host-mounted share), trusted `/usr/bin` and `/bin`, no untrusted startup code, and a stable private filesystem. Review [lesson 02](SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) and [Lab 02](Labs/02-safe-file-operations-in-a-sandbox.md) for admission and recovery. On an admitted terminal you can launch `env -i HOME="$HOME" PATH=/usr/bin:/bin LC_ALL=C TERM="$TERM" HISTFILE=/dev/null bash --noprofile --norc -i` after inspecting the invoking environment. This intentionally clears inherited environment, including `BASH_ENV`; it does not make untrusted programs safe. Do not use that launcher as a substitute for environment admission.

Run the following setup **only once** per fresh example. Stop on any diagnostic; if setup partly succeeds, inspect the new lab before authorized cleanup. `exit` below is for the disposable lab shell only.

```bash
uid=$(id -u) || exit 1
[ -n "${HOME-}" ] || exit 1
home_real=$(realpath -e -- "$HOME") || exit 1
if [ "$uid" -eq 0 ] || [ ! -d "$HOME" ] || [ ! -O "$HOME" ] || [ -L "$HOME" ] || [ "$home_real" != "$HOME" ]; then
  printf 'STOP: verify the admitted non-root Linux home\n' >&2
  exit 1
fi
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
[ "$(pwd -P)" = "$lab" ] || exit 1
mkdir -- input output logs || exit 1
printf 'alpha\nbeta\ngamma\n' > input/sample.txt || exit 1
printf 'one\n' > 'input/with space.txt' || exit 1
printf 'hidden\n' > input/.hidden || exit 1
printf 'dash\n' > input/-note.txt || exit 1
printf 'fixture ready\n'
```

The four known input files contain 17, 4, 7 and 5 bytes (33 bytes total). Expected values here and below are learning oracles, not a record of your run. `output/` and `logs/` initially contain no entries. Every row marked W assumes a new exact target or an explicitly disposable target and manual authorization. Never use source names as redirection targets. For cleanup see §13; do not run the next experiment over old evidence.

### Version and availability notes

| Tool family | Inspect | Fallback if absent |
|---|---|---|
| Bash, GNU Coreutils | `bash --version`, `ls --version`, `cp --help` | Record real provider; only portable examples under compatible sh, not Bash-only labs. |
| man-db, Info | `command -v man`, `command -v info`, installed manuals | Consult version-matched documentation; no live credit for unavailable manual practice. |
| External optional utilities | `command -v less`, `command -v file`, `command -v cal` | Known text/metadata alternatives; record missing feature. |
| Sessions and editors | `tmux -V`, `screen --version`, `nano --version`, `vim --version` where available | One approved live tool for each required skill; document the unavailable alternative. |
| ShellCheck | `shellcheck --version` | Syntax, manual review and runtime tests; live static-analysis gate remains pending. |

Record provider, version, support limits and one failure case in the upstream [command reference and installation matrix](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md). GNU long options, GNU `stat -c`, `date -d`, Bash arrays and other extensions do not imply BusyBox/BSD/POSIX support. Do not install or repair system indexes to run this sheet. WSL discovery belongs in Windows PowerShell (`wsl -l -v`), not Linux Bash. For Debian/Ubuntu read-only package discovery use `apt-cache policy bash` only if that utility and package catalog are available; installing packages, changing repositories and configuring the host are out of scope.

## 2. Identity, terminal and documentation — lessons 01–06

| Command / provider / risk | Purpose and syntax or safe example | Behavior, status and common mistake | Lesson |
|---|---|---|---|
| `whoami` G/R | Effective account name: `whoami`. | Success 0; not necessarily real UID or logged-in human. Redact. | 06 |
| `id` G/R | IDs/groups; `id -u`, `id -g`, `id -un`. | Effective ID by default; `-r` with relevant ID option selects real ID. UID 0 is stop. | 02, 06 |
| `hostname` E/R | Display node name: `hostname` (no operand). | Provider varies; never supply replacement hostname. Not physical-host proof. | 06 |
| `uname` G/R | `uname -s`, `uname -r`, `uname -m`, `uname -n`, `uname -srm`. | Kernel name/release/machine/node; not distro version or complete hardware inventory. | 01, 06 |
| `cat /etc/os-release` G/R | Inspect distro-provided release text. | If absent, documented fallback `/usr/lib/os-release`; do not source untrusted metadata. | 01, 06 |
| `tty` G/R | `tty` reports terminal connected to stdin; `tty -s` silent test. | GNU status 0 terminal, 1 not terminal, 2 bad usage, 3 write error. Not proof of controlling terminal in every context. | 03 |
| `bash --version` E/R | Inspect Bash release. | `$BASH_VERSION` describes current Bash when set; `$0` can be chosen by invoker. Shell is not kernel. | 01–03 |
| `help` B/R | `help cd`, `help -s printf` (synopsis). | Builtin documentation only; 1 if no matching topic. | 05 |
| `--help` G/R | `ls --help`, `cp --help`. | GNU convention, not universal; verify provider, do not assume every program accepts it. | 04–05 |
| `man` E/R | `man 1 ls`, `man 2 open`, `man -k directory`, `man -f ls`. | man-db: 0 success; 16 no requested page matched; other failures possible. Section 1 commands, 2 system calls, 3 libraries. Pager q; search `/pattern` if pager supports it. | 05 |
| `info` E/R | `info coreutils`; navigation `n`, `p`, `u`, `q` in GNU Info. | Nodes are installed separately; reader presence does not prove topic presence. Consult actual manual. | 05 |
| `apropos` E/R | `apropos directory` searches short manual descriptions. | man-db indexes affect results; 16 no matches, not proof executable absent. | 05 |
| `whatis` E/R | `whatis ls` looks up short descriptions. | man-db indexes and matching names matter; 16 no matches. | 05 |
| `true`, `false` P/B/G/R | `true` succeeds; `false` returns failure. | 0 and 1 respectively for normal invocation. Useful controlled conditions, not application tests. | 04, 19 |
| `:` P/B/R | No-operation command: `:`. | Normally 0; redirections and expansions still occur, so not universally side-effect free. | 04, 19, 38 |

Manual-reading order: synopsis → option syntax → operands → side effects → status → examples. Documentation unavailability is not command unavailability. For sensitive output, retain only sanitized observations; kernel and user-space version are separate facts.

## 3. Navigation and path handling — lessons 07–08

| Command / provider / risk | Purpose and syntax or safe example | Behavior, status and common mistake | Lesson |
|---|---|---|---|
| `pwd` P/B/G/R | `pwd -P` physical path, `pwd -L` logical path. | 0 on success; logical path may retain symlink components. Confirm physical cwd before writes. | 07–08 |
| `ls` G/R | `ls -la -- input`; `-a` all entries, `-l` metadata, `-i` inode, `-d` directory itself, `-h` human-readable sizes with long format. | GNU 0 success, 1 minor trouble, 2 serious trouble (e.g. missing command-line file). Human display is not a robust filename parser. | 07, 10, 14 |
| `cd` P/B/S | `cd -- input`, `cd ..`, `cd -`, `cd` to HOME; `cd -P` physical. | Only current shell changes directory. Failed cd leaves prior cwd; `cd -` uses OLDPWD and may print destination. Verify each change; beware CDPATH. | 07–08 |
| `/`, `.`, `..` P/R | Absolute begins with `/`; relative starts from cwd. `./sample.txt` from `input/`; `../output` from input. | Relative path depends on cwd; symlink-aware path traversal can differ from lexical simplification. Never write at root. | 08 |
| `~`, `$HOME`, `$PWD`, `$OLDPWD` B/R | `printf '%s\n' ~ "$HOME"`; `printf '%s\n' "$PWD"`. | Bare tilde expands; quoted `"~"` is literal. PWD may be logical; HOME may not be trusted. | 08, 21 |

Predict first. Use `(cd -- input && pwd -P && head -n 1 -- sample.txt)` for a short subshell navigation example: it leaves the invoking shell's cwd unchanged. Never follow a failed `cd` with an unconditional write. Check symlink and ownership boundaries in addition to physical paths.

## 4. File creation, copying, movement, links and inspection — lessons 09–12

| Command / provider / risk | Purpose and syntax or safe example | Behavior, status and common mistake | Lesson |
|---|---|---|---|
| `mkdir` G/W | `mkdir -- output/stage`; `mkdir -p -- output/nested/leaf` for deliberate missing parents; `-m MODE` explicit permissions. | Nonzero on failure; `-p` tolerates existing directory, unsuitable for exclusive root acquisition. Use private umask and inspect modes. | 09 |
| `rmdir` G/W | `rmdir -- output/stage` after confirming it is empty and owned. | Nonempty directory fails; do not escalate to recursive removal. | 09 |
| `touch` G/W | `touch -- output/marker`; `-c` prevents absent-file creation; `-a`, `-m` select timestamps. | Existing file not truncated; timestamps change. `touch -c` success may mean no creation. | 09 |
| `mktemp` G/W | `tmp=$(mktemp -- output/scratch.XXXXXXXX)` with checked assignment; `mktemp -d -- output/work.XXXXXXXX` directory. | Creates a unique object; prints path, fails nonzero if creation fails. Never use `-u` as secure acquisition or guess shared temp names. | 09, 39 |
| `cp` G/W | `cp -i -- input/sample.txt output/copy.txt`; `-i` prompt, `-p` selected metadata preservation. | Copy is not a hard link. Existing destination may be overwritten without guards. A declined overwrite's status depends on implementation; inspect actual bytes. Recursive and special-file copying not exercised. | 10 |
| `mv` G/W | After verified copy: `mv -i -- output/copy.txt output/renamed.txt`. | Same-filesystem rename usually retains object identity; cross-filesystem move may copy/remove. `-i` prompts, not an atomic no-clobber guarantee. | 10 |
| `ln` G/W | After known copy: `ln -- output/renamed.txt output/hard.txt`. | Same device+inode and shared contents; hard links generally cannot cross filesystems. Directory hard links restricted. Link count is not backup count. | 10 |
| `ln -s` G/W | `ln -s -- ../input/sample.txt output/sym.txt`. | Separate link object containing target text; relative target is relative to link's directory; may dangle. | 10, 12 |
| `rm` G/W | `rm -i -- output/sym.txt` only after identifying the exact owned link and confirming. | Removes name, not guaranteed recoverable or secure erase. No recursive/force/wildcard deletion. Declining prompt can still return success; check existence including dangling links. | 10, 39 |
| `file` E/R | `file -- input/sample.txt`; `-L` follows links where supported. | Classification is heuristic, not integrity validation; a reported missing/unreadable object may not imply nonzero by default. Check output and provider. | 12 |
| `stat` G/R | `stat -- output/sym.txt`, `stat -L -- output/sym.txt`; `stat -c '%d:%i %h %s %a' -- input/sample.txt`. | GNU formatting: device:inode, links, size, mode. Default inspects link itself; `-L` follows it. Metadata varies; birth time may be unavailable. | 12 |
| `readlink` G/R | `readlink -- output/sym.txt`; `readlink -f` GNU canonicalization mode. | Default prints stored link text, not canonical referent. Nonlink default fails; -f is not equivalent to requiring every component exist. | 12 |
| `realpath` G/R | `realpath -e -- input/sample.txt`. | `-e` requires all components exist; GNU default can allow missing last component. A resolved path is not authorization; no race protection. | 08, 12, 41 |
| `umask` P/B/S | `umask` inspect; `umask 077` in dedicated shell. | Masks requested permission bits on new objects; typically files 600 and directories 700 for this fixture, not guaranteed with default ACLs or other requested modes. Existing modes unchanged. | 02, 09, 39 |
| `cmp` E/R | `cmp -s -- input/sample.txt output/copy.txt` after copying. | GNU Diffutils: 0 equal, 1 differ, 2 trouble. Check status rather than assuming empty output means equal. | 10, Lab 02 |
| `sha256sum` G/R | `sha256sum -- input/sample.txt`; `sha256sum -c logs/before.sha256` for a trusted synthetic manifest. | Digest comparison does not verify permissions, names or authorization; manifest paths must be trusted and bounded. | 10, Lab 02 |

The last two are supporting verification utilities used by the labs/projects; detailed text-processing tools belong to the later module. Before/after verification should compare exact inventory, independent bytes and relevant metadata. A symlink's referent and the symlink itself are different objects. `test -e` follows links and is false for dangling links; use `test -L` as well when checking collisions. Do not use `rm` as an automatic recovery response.

### Known text viewing — lesson 11

| Command / provider / risk | Purpose and syntax or safe example | Behavior, status and common mistake | Lesson |
|---|---|---|---|
| `cat` G/R | `cat -- input/sample.txt`; `cat -n -- input/sample.txt` numbered lines. | Streams bytes; no implicit newline insertion. Use small known text, not unknown binaries or huge logs. | 11 |
| `tac` G/R | `tac -- input/sample.txt`. | GNU reverse record order (lines by default), not character order; not baseline POSIX. | 11 |
| `head` G/R | `head -n 1 -- input/sample.txt`; GNU `-c N` first bytes. | Expected alpha. A short input is not necessarily failure; not proof of complete data validity. | 11 |
| `tail` G/R | `tail -n 1 -- input/sample.txt`; GNU `-c N` last bytes. | Expected gamma. `tail -f` follows until stopped; only own bounded log and manual Ctrl-C, never leave running. | 11 |
| `less` E/I/R | `less input/sample.txt`; Space next page, b back, `/beta` search, n next, q quit. | Requires compatible pager/terminal; avoid shell escapes or untrusted pager configuration. | 11 |
| `more` E/I/R | `more input/sample.txt`; Space, Enter, q if still open. | Keys/provider vary; may exit at EOF. Bounded head/tail fallback does not prove pager skill. | 11 |

For known sample text, `cat` produces alpha, beta, gamma; `tac` reverses the lines; `head -n 1` and `tail -n 1` return alpha and gamma respectively. Confirm actual status separately.

## 5. Command resolution, expansion and quoting — lessons 13–15

| Command / construct / provider / risk | Purpose and syntax or safe example | Behavior, status and common mistake | Lesson |
|---|---|---|---|
| `type` B/R | `type -a printf`; `type -t cd` category; `type -P ls` executable path. | Bash reports alias/function/builtin/file/etc; cached executable path wording varies. `type -P` selects an executable even if a builtin shadows the name; a cached path can be returned, so inspect or clear the cache when diagnosing. | 13 |
| `command -v` P/B/R | `command -v ls`, `command -v cd`. | Resolution according to shell, not always pathname; failure nonzero. `command NAME` skips function lookup (aliases still parsed first where applicable). | 13 |
| `which` E/R | `which ls` where installed. | Provider-specific executable search, cannot reliably model current shell's aliases/functions/builtins. | 13 |
| `whereis` E/R | `whereis ls`, `whereis -b ls`. | Configured binary/source/manual search, not exact execution resolution; absence in output not proof of command absence. | 13 |
| `hash` B/S | `hash` inspect cache; `hash -r` clears dedicated shell's command cache. | May reuse earlier executable location. PATH assignment also affects cache; no system changes. | 13, 21 |
| `PATH` B/S | `printf '%s\n' "$PATH"` (sanitize); explicit `/usr/bin/ls` only if trusted/verified. | Colon-separated, searched in order; empty components can represent cwd. Slash-containing command bypasses ordinary PATH search. Do not prepend untrusted directories. | 13, 21 |
| `*`, `?`, `[abc]` P/B/R | `printf '<%s>\n' input/*.txt`; `input/?.txt` (syntax illustration). | Glob is not regex; slash/leading dot have special matching rules. Default Bash unmatched pattern remains literal. Match order depends on locale/options. | 14 |
| `shopt` B/S | `shopt nullglob dotglob failglob`; `(shopt -s nullglob; a=(input/*.missing); printf '%s\n' "${#a[@]}")`. | `-s` enables, `-u` disables; querying unset option gives nonzero. nullglob removes unmatched patterns, failglob makes expansion fail, dotglob includes dot names subject to special rules. | 14 |
| Single quotes P/B/R | `printf '%s\n' '$HOME *'`. | Entire contents literal; single quote cannot appear directly inside single quotes. | 15 |
| Double quotes P/B/R | `name='two words'; printf '<%s>\n' "$name"`. | Parameter/command/arithmetic expansion allowed; preserves spaces and prevents globbing, with special array/positional expansion behavior. | 15 |
| Backslash P/B/R | `printf '%s\n' input/with\ space.txt`. | Escapes next character outside quotes (newline continuation removes both); within double quotes only selected escapes are special. | 15 |
| `--` tool-specific/R | `head -n 1 -- input/-note.txt`; from input: `head -n 1 -- ./-note.txt`. | End option parsing for supporting commands, not a shell operator or universal option. Does not validate pathname. | 04, 15, 41 |
| `${name}` P/B/R | `name=sample; printf '%s\n' "${name}.txt"`. | Disambiguates name boundary; quote expansions carrying data. Unquoted expansion may split and glob. | 15, 20, 31 |

Expansion order reminder: brace (Bash extension), tilde/parameter/arithmetic/command substitution (and supported process substitution), word splitting, filename expansion, quote removal. Bash single- and double-quoted patterns have different meanings in `[[ ]]` and `case`. Preview globs using `printf` or an array, not destructive operations. `printf '<%s>\n'` with zero arguments still emits an empty formatted record, so check array count before interpreting it as a filename list. Avoid assuming `input/.*` never includes `.` and `..` across versions.

## 6. Streams, redirection, pipes and chaining — lessons 16–19

FD 0 = input, FD 1 = normal output, FD 2 = diagnostic output by convention. An FD may refer to a terminal, file, pipe or other opened object. The shell sets up redirection before invoking the command. It is not a property of the command's filename. Never redirect output back into the input file; truncation may precede execution, even if the command fails.

| Operator / provider / risk | Purpose and syntax or safe example | Behavior, status and common mistake | Lesson |
|---|---|---|---|
| `<` P/B/R | `head -n 1 < input/sample.txt`. | Opens input as fd 0; missing input can prevent command invocation. | 16–17 |
| `>` P/B/W | `printf '%s\n' alpha > output/new.txt` (fresh name). | Creates/truncates before command runs. Never reuse input name or unverified target. | 17 |
| `>>` P/B/W | `printf '%s\n' second >> logs/demo.txt` (owned disposable log). | Creates or appends; not overwrite protection for unrelated targets. | 17 |
| `2>` / `2>>` P/B/W | `ls -- input/missing.txt 2> logs/missing.err` (deliberate failure, fresh log). | Routes stderr only; number touches operator. Command status still matters. | 16–17 |
| `>&2` P/B/R | `printf 'synthetic diagnostic\n' >&2`. | Duplicates current stderr mapping to stdout for this command; no automatic failure status. | 16 |
| `2>&1` P/B/W | `command > output/combined.txt 2>&1` (syntax; use known bounded command). | Copies current fd1 mapping to fd2. With `2>&1 > output/only-out.txt`, fd2 keeps original stdout destination. | 17 |
| `3>` / `>&3` P/B/W | `(printf 'trace\n' >&3) 3> logs/fd3.txt`. | Extra descriptor scoped to command/group; do not confuse number and operand. Close unused descriptors. | 16–17, Lab 03 |
| `<<'TAG'` P/B/R | Quoted delimiter here-doc; see small example below. | No expansion in body when delimiter quoted; unquoted delimiter permits expansions. End marker alone at beginning of line. | 17 |
| `<<<` B/R | `cat <<< 'alpha'`. | Bash here-string appends newline, not baseline POSIX sh. | 17 |
| `\|` P/B/R | `printf 'alpha\nbeta\n' \| head -n 1`. | Producer stdout feeds consumer stdin; stderr separate. Kernel buffer bounded, stages may run concurrently. Early consumer exit may cause SIGPIPE. | 18 |
| `\|&` B/R | `known_command \|& known_consumer` (syntax). | Bash shorthand for piping both streams, implicit stderr duplication after explicit command redirections. Don't mix diagnostics into data inadvertently. | 18 |
| `tee` G/W | `printf 'a\nb\n' \| tee -- output/tee.txt`; `-a` append. | Copies stdin to stdout and named files; default truncates, writes can fail. Inspect pipeline and file bytes. | 18 |
| `&&` P/B/S | `cd -- input && pwd -P` (dedicated shell). | Right side only if left succeeds. Avoid chaining unchecked writes after cd. | 19 |
| `\|\|` P/B/S | `false \|\| printf 'expected false\n'`. | Right side runs when left fails; can mask original status. Avoid blanket `\|\| true`. | 19 |
| `;` P/B/S | `false; printf 'still runs\n'`. | Sequence regardless of preceding status. `A && B \|\| C` is not equivalent to if/else if B may fail. | 19 |
| `$?`, `!` P/B/R | `false; rc=$?; printf '%s\n' "$rc"`. `! false` negates status. | `!` maps success to false and nonzero to success; original numeric code is lost if captured after negation. | 04, 19, 38 |
| `set -C` B/P/S | `(set -C; printf 'new\n' > output/fresh.txt)` (fresh name). | Noclobber guards many existing regular files; not universal collision guard, can be bypassed by `>\|`. Does not make arbitrary paths safe. | 17 |

**Two redirection orders:** `>file 2>&1` sends both streams to file. `2>&1 >file` redirects stdout to file after fd2 already copied the original stdout mapping. Check both outputs rather than guessing terminal display.

**Pipeline status:** default is the last command's status. Bash `set -o pipefail` reports the rightmost nonzero stage, or 0 if all succeed. `PIPESTATUS` is a Bash array; capture aggregate and components in the same assignment: `snapshot=("$?" "${PIPESTATUS[@]}")`. Even a successful capture assignment changes the live status variables. `pipefail` is failure detection, not transactional rollback or proof of correct output. Test with bounded producers; don't extrapolate SIGPIPE results from small inputs to arbitrary data.

## 7. Variables, configuration and productivity — lessons 20–24

| Command / construct / provider / risk | Purpose and syntax or safe example | Behavior, status and common mistake | Lesson |
|---|---|---|---|
| Assignment P/B/S | `DEMO=local` (no spaces around `=`). | Creates or updates variable; not necessarily exported. Child shell cannot ordinarily change parent's variable. | 20 |
| `export` P/B/S | `export DEMO=visible`. | Name/value passed to new commands; not secure secret storage. Avoid dumping all exports. | 20 |
| `env` G/S | `env DEMO=once bash --noprofile --norc -c 'printf "%s\n" "$DEMO"'` in admitted clean shell; `env -i` drops inherited env. | Per-command environment; `env` without command dumps environment, avoid. `env -i` may require explicit PATH/HOME/locale; cannot isolate filesystem. | 20–22 |
| `printenv` G/R | `printenv DEMO`. | GNU status 0 if requested variable found (even empty), 1 if absent; avoid no-argument dump. | 20 |
| `unset` P/B/S | `unset -v DEMO`; `unset -f demo_func` for owned function. | Removes selected shell binding, not child processes' existing environment. Readonly values may fail. | 20 |
| `HOME`, `SHELL`, `PATH` P/B/R | Inspect selected variables with fixed `printf` formats; redact. | SHELL often login shell label, not current interpreter. HOME is not cwd or trust boundary; PATH order matters. | 21 |
| `locale` E/R | `locale -a` lists available locales. | Locale availability varies. A missing locale may warn yet some commands return 0. Do not configure host locale. | 21 |
| `LANG`, `LC_ALL`, `LC_*` P/B/S | `LC_ALL=C sort input/sample.txt` (known bounded text; sort used only as locale demo). | LC_ALL overrides category settings and LANG; C collation deterministic for byte-oriented work, not universal Unicode policy. | 21 |
| `bash --noprofile --norc` B/S | Start admitted disposable shell with ordinary profile/rc suppressed; clear BASH_ENV via clean environment. | Flags alone do not suppress BASH_ENV. Avoid uninspected startup code and real config edits. | 22 |
| `bash --rcfile FILE -i` B/S/D | Explicit reviewed synthetic rc, non-login interactive shell. | Executes fixture code; inspect system rc policy. Only in admitted disposable environment; not a login-profile simulator. | 22 |
| `source` / `.` B/P/S | `.` portable, `source` Bash; use only known synthetic fixture per Lab 04. | Executes in current shell, can change variables/cwd/functions; do not source unfamiliar files. | 22, 42 |
| `history` B/I/R | Review only selected synthetic command in dedicated shell, e.g. `history 1`. | History may persist; does not ensure complete audit or secret removal. Don't capture real history. | 23 |
| Ctrl-R / Tab / arrows I/S | Reverse search, completion, line editing. | Review full recalled command before Enter; Readline and terminal settings vary. | 23 |
| `alias`, `unalias` B/S | `alias greet='printf "hello\n"'`; `alias greet` inspect; `unalias greet` remove. | Parse-time substitution, normally interactive. Newlines matter for definition vs use; `type -t` may not show a defined alias when expansion disabled. | 23 |
| `$(...)` P/B/R | `value=$(printf 'a\nb\n')`; then `printf '<%s>\n' "$value"`. | Captures stdout, strips all trailing newlines, stderr separate; cannot preserve NUL. Assignment-only substitution returns last substitution status. | 24, 35 |
| `$((...))` P/B/R | `printf '%s\n' "$((2+3*3))"` = 11; `$((10/3))` = 3. | Integer arithmetic, not decimal. Validate numbers; leading zeros can indicate octal; no untrusted expressions or division by zero. | 24 |

### Bash startup selection (ordinary invocation, not every special mode)

| Login? | Interactive? | Typical selected files |
|---|---|---|
| Yes | Yes | `/etc/profile`, then first readable `~/.bash_profile`, `~/.bash_login`, `~/.profile`. |
| No | Yes | `~/.bashrc`; possible distribution-specific system rc. |
| Yes | No | Login profiles for Bash invoked with `--login`; BASH_ENV may also apply. |
| No | No | File named by BASH_ENV when set and applicable. |

`--noprofile` suppresses login profiles, `--norc` suppresses ordinary interactive rc, `--rcfile FILE` chooses alternative interactive rc. `sh` invocation and remote-shell cases differ. Inspect interactive state via `$-` containing i, and Bash login state via `shopt -q login_shell` (0 yes, 1 no). Never source real profiles to debug this lab. Use inspected synthetic rc files and the controlled mode comparisons in [Lab 04](Labs/04-environment-path-and-shell-startup-diagnosis.md); do not claim ordinary login execution from a simulation. Child-process export and subshell variable copying are distinct; a subshell `( ... )` receives shell state even without export, while a separately invoked Bash normally receives exported environment only.

## 8. Job control and persistent sessions — lessons 25–26

Run interactive job-control examples only in a dedicated admitted terminal with job control enabled. Use one verified short owned job at a time. Job numbers vary; `JOB` in syntax is a placeholder. A shell job can be a pipeline or command group; PID is a process identifier, job number is local to a shell, and a process group is the unit of terminal foreground control. Completion, suspension and detachment are not equivalent.

| Command / construct / provider / risk | Purpose and syntax or safe example | Behavior, status and common mistake | Lesson |
|---|---|---|---|
| `sleep` G/R | `sleep 2` bounded delay, `sleep 20` for supervised suspension. | No normal output; 0 normal completion. Do not start indefinite jobs. | 25 |
| `&`, `$!` P/B/S | `sleep 2 &` then `pid=$!` immediately. | Starts async command; launch status is not workload completion. `$!` refers to most recent background job/process as defined by shell; not a general persistent ID. | 25 |
| `jobs` B/S | `jobs -l` shows jobs and IDs; `jobs -p` process group leader PIDs. | Only jobs tracked by current shell, not all system processes. | 25 |
| `ps` E/R | `ps -p "$pid" -o pid,ppid,pgid,stat,comm` (procps, verified owned PID). | Time-dependent; job may finish. No selection of unrelated processes. | 25, Lab 05 |
| Ctrl-Z I/S | Suspend foreground `sleep 20` in lab when configured. | Normally terminal sends SIGTSTP to foreground group; stopped process is not terminated. | 25 |
| `bg`, `fg` B/S | Syntax `bg %JOB`, `fg %JOB`; e.g. `%1` only after `jobs -l` proves it is your job. | bg resumes in background; fg moves to foreground and waits. Invalid jobs fail; job-control runtime required. | 25 |
| `wait` P/B/S | `wait "$pid"` for saved owned child; save status immediately. | Collects job completion status; 127 can mean unknown/nonchild PID, interruption may produce nonzero. With no operands waits for known jobs; use explicit identity. | 25 |
| Ctrl-C I/S | Interrupt only current authorized foreground job. | Usually SIGINT, not universal termination; verify status and actual process state. | 25, 29 |
| `nohup` G/S/W | `nohup sleep 2 > logs/nohup.txt 2>&1 < /dev/null &`, capture `$!`, wait. | Handles SIGHUP; does not background automatically or ensure survival of logout policy, shutdown or other signals. Explicit redirection avoids incidental nohup.out. | 25 |
| `disown` B/S | `help disown`; `disown -h %JOB` mark verified bounded job. | `-h` prevents Bash from forwarding HUP to marked job; default removes tracking. Not an OS-level process supervisor; don't lose ability to reconcile job. | 25 |
| tmux E/I/S/D | Use exact private socket, empty reviewed config and unique session per Lab 05; see below. | Session can survive detachment while server and host survive. Never attach unknown session or kill shared server. | 26 |
| GNU Screen E/I/S/D | Use exact private socket directory, reviewed config and unique session per Lab 05; see below. | Detach/reattach while server survives; socket config and IDs differ by provider. | 26 |

### Multiplexer quick controls (documented until live tool admitted)

Use [Lab 05](Labs/05-persistent-terminal-session-and-background-job-lab.md) for the exact safe setup and cleanup; the following is a syntax map, not a batch recipe. The variable `sock` is a freshly selected absolute socket in an owned private directory, `session` is a unique verified session name, `rc` is a reviewed empty/synthetic config path. Ensure paths meet socket-length limits, avoid host mounts, verify system config and use an explicit known shell where required.

| Operation | tmux (private server selected each time) | Screen (private SCREENDIR selected each time) |
|---|---|---|
| Start | `tmux -S "$sock" -f "$rc" new-session -s "$session"` | `SCREENDIR="$socket_dir" screen -c "$rc" -S "$session"` |
| Detach | Ctrl-B then d (default prefix) | Ctrl-A then d (default prefix) |
| List | `tmux -S "$sock" list-sessions` | `SCREENDIR="$socket_dir" screen -ls` |
| Reattach | `tmux -S "$sock" attach-session -t "$session"` | `SCREENDIR="$socket_dir" screen -r "$session"` (use verified full ID if ambiguous) |
| Close | Exit the last lab pane only after bounded work finishes; verify list. | Exit last lab window only after bounded work finishes; verify list. |

A failed list when no server/session exists may be normal. Do not assume a universal status code. Never use a broad kill operation. Detach does not checkpoint application memory or ensure survival of host shutdown. Missing tool → documented comparison only; actual live detach/reattach still required in the owning lab.

## 9. Interactive utilities, time and editing — lessons 27–29, 43

| Command / provider / risk | Purpose and syntax or safe example | Behavior, status and common mistake | Lesson |
|---|---|---|---|
| `date` G/R | `date -u '+%Y-%m-%dT%H:%M:%SZ'`; `date +%s`; `TZ=UTC date -d '@0' '+%Y-%m-%d %H:%M:%S %Z'`. | UTC log timestamp, epoch seconds, fixed epoch 1970-01-01 00:00:00 UTC. GNU `-d` not portable. Wall-clock can jump; never set clock/timezone. | 27 |
| `cal` E/R | `cal 12 2026` when installed. | Calendar display, provider options/layout vary. Not elapsed-time measurement. | 27 |
| `printf` P/B/G/R | `printf 'name=%s count=%d\n' 'demo sample' 3`; `%s` text, `%d` integer, `\n` newline. | Fixed format; repeats format for excess arguments; nonzero on certain conversion/write errors. Don't use data as format. Bash `%q` nonportable. | 28, 41 |
| `echo` P/B/G/R | `echo 'hello'` simple fixed text. | `-n`, `-e` and backslash behavior vary; prefer printf for precise bytes. | 28 |
| `read` P/B/S | `IFS= read -r line < input/sample.txt`; `printf '<%s>\n' "$line"`. | `-r` preserves backslashes, empty IFS preserves spaces for one variable. Returns nonzero on EOF even if partial line captured. Bash `-p` prompt, `-t` timeout vary by context; do not use for secrets. | 28 |
| `clear` E/I/S | `clear` only private terminal. | Presentation change; scrollback behavior varies; not secure erasure. TERM/terminal support required. | 29 |
| `stty` G/I/R/S | `stty -a` inspect, `saved=$(stty -g)` capture in same TTY; `stty "$saved"` restore only verified saved same-TTY state. | Non-TTY fails; modes such as echo/canonical affect line discipline. `stty sane` recovery, not exact original restoration. Do not deliberately break modes. | 29 |
| `reset` E/I/S/D | `reset` only when necessary in own terminal, after checking foreground work and TERM. | Reinitializes terminal, not reboot, not cleanup of jobs. | 29 |
| Ctrl-Q I/S | Resume output after Ctrl-S flow-control pause if IXON enabled. | Not universal remedy; check actual terminal state. Ctrl-C only if authorized to interrupt current job. | 29 |
| `nano` E/I/W/D | `nano output/nano-note.txt` (fresh fixture; approved configuration). | Modeless editor; buffer vs saved file. Save with Ctrl-O then Enter, exit Ctrl-X; decline save only for intended buffer. Verify bytes. | 43 |
| `vim` E/I/W/D | `vim -Nu NONE -i NONE -n output/vim-note.txt` in admitted editor setup (see lesson 43). | Normal/Insert/command-line modes; no user vimrc/viminfo/swap for this exercise; verify version and fixture path. Don't assume all plugins or system policy suppressed by a single flag. | 43 |

### Editor and terminal key recall

| Task | Nano (check bottom shortcut bar/help) | Vim (Normal mode unless stated) |
|---|---|---|
| Insert | Type text | `i`, type, Esc |
| Navigate | Arrows, page keys | `h j k l`, `gg`, `G`, arrows |
| Search | Ctrl-W, enter search (version/keymap varies) | `/pattern` Enter; `n` next |
| Undo | Alt-U in typical GNU Nano | `u` |
| Save | Ctrl-O, verify filename, Enter | `:w` Enter |
| Save and quit | Ctrl-O Enter then Ctrl-X | `:wq` Enter |
| Quit unsaved | Ctrl-X then answer no to save if appropriate | `:q!` Enter (discards unsaved buffer changes) |
| Help | Ctrl-G | `:help` then `:q` for help window |

Neither editor's displayed buffer proves disk contents. Compare saved known text using `cat` or `cmp`; exact newline may depend on configuration. Do not edit host files, enable arbitrary plugins, delete swap files of unknown origin, or use shell-escape commands in editors. If pager/terminal/editor not available, use documentation and leave live skill pending.

## 10. Bash scripting: invocation, parameters and conditions — lessons 30–33

| Command / construct / provider / risk | Purpose and syntax or safe example | Behavior, status and common mistake | Lesson |
|---|---|---|---|
| Shebang E/W | First line `#!/usr/bin/env bash` or reviewed absolute interpreter path. | Kernel/interpreter selection for direct execution; env resolves through trusted PATH. `bash FILE` explicitly chooses Bash regardless of shebang. | 30 |
| `bash FILE` E/S | `bash output/demo.sh 'two words'` for reviewed fixture script. | Requires readable script and interpreter, not necessarily executable script bit. `sh FILE` may not understand Bash syntax. | 30, 42 |
| `chmod` G/W | `chmod u+x -- output/demo.sh` (owned fixture). | Adds owner execute bit; inspect actual mode. No broad changes or world-writable files. | 30 |
| `./FILE` E/S | `./output/demo.sh` after permission and interpreter checks. | Requires execution permissions and compatible filesystem/shebang. Found but not executable typically 126 in Bash. | 30 |
| `exit N`, `return N` P/B/S | `exit 7` only disposable script/shell; function `return 2`. | Conventionally status 0–255; return exits function or sourced context, not parent process. Do not exit outer shell unintentionally. | 30, 35 |
| `$0`, `$1`…`${10}` P/B/R | Script name/invocation label and positional arguments. `printf '%s\n' "${1-}"`. | `$10` is `$1` followed by 0; braces for multi-digit. Missing and empty differ. `$0` not shifted. | 31 |
| `$#`, `"$@"`, `"$*"` P/B/R | `printf 'count=%s\n' "$#"`; `for arg in "$@"; do printf '<%s>\n' "$arg"; done`. | `"$@"` preserves zero or more argument boundaries including empty; `"$*"` joins into one string using first IFS character (if IFS unset, space). | 31 |
| `${name-default}`, `${name:-default}` P/B/R | `printf '%s\n' "${DEMO:-unset-or-empty}"`. | Without colon default only when unset; colon also when null. Defaults are not input validation. | 31 |
| `shift [N]` P/B/S | `if [ "$#" -gt 0 ]; then shift; fi`. | Default 1; consumes positional parameters; excessive shift fails. Validate count before consumption. | 31 |
| `test` / `[ ... ]` P/B/G/R | `[ -f input/sample.txt ]`; `[ "$a" = "$b" ]` (after assigning variables). | Need spaces around brackets and operands; 0 true, 1 false, >1 error (Bash test errors usually 2). Quote expansions. | 32 |
| `[[ ... ]]` B/R | `[[ 'alpha' == a* ]]`; `[[ "$a" == "$b" ]]` literal comparison if values defined. | Bash keyword, no word splitting/glob expansion of ordinary operands; unquoted RHS of == pattern, quoted RHS literal. `=~` regex not glob. | 32 |
| `(( ... ))` B/R/S | `(( 3 < 4 ))`; assignment with arithmetic changes state. | Status 0 if value nonzero, 1 if value zero, not printed result. Arithmetic side effects and errexit surprises; validate numeric inputs. | 32, 38 |
| `if/elif/else/fi` P/B/S | `if [ -f input/sample.txt ]; then printf 'present\n'; else printf 'missing\n' >&2; fi`. | Branch based on command status, not stdout. A failed branch test can be normal. | 33 |
| `case ... in ... esac` P/B/S | `(action=inspect; case "$action" in inspect) printf 'inspect\n';; *) printf 'reject\n' >&2; exit 2;; esac)`. | Pattern matching; first matching branch under normal `;;`. No matching branch can return 0; explicitly reject unsupported operation. | 33, 41 |

### Tests at a glance (normal non-error execution)

| Predicate | True when | Pitfall |
|---|---|---|
| `-e path` | Referent exists | False for dangling symlink; collision check also needs `-L`. |
| `-f path`, `-d path` | Referent regular file, directory | Follows links; not sufficient to reject symlinks. |
| `-L path` | Path is a symlink | Check separately before following target. |
| `-r path`, `-w path`, `-x path` | Access predicate according to current credentials | Not a guarantee future operation succeeds; directory x means traversal/search. |
| `-s path` | Size greater than zero | Not integrity check. |
| `-z "$s"`, `-n "$s"` | Empty, nonempty string | Quote with `[ ]`; nonempty doesn't mean valid. |
| `"$a" = "$b"`, `"$a" != "$b"` | String equal, unequal | `=` portable; don't use numeric operators for strings. |
| `-eq`, `-ne`, `-lt`, `-le`, `-gt`, `-ge` | Numeric equal/not equal/less/etc. | Validate integer operands before tests; no arbitrary arithmetic expressions. |
| `! command` | Command returns nonzero | Does not distinguish predicate false from operational error; save original status before inversion if needed. |

For portable compound predicates, combine separate tests with shell `&&` and `||`; avoid ambiguous `[ ... -a ... -o ... ]`. Bash `[[ ... && ... ]]` is a different grammar. `(( 0 ))` returns 1, whereas `$((0))` expands to text 0.

## 11. Bash scripting: iteration, functions, arrays and options — lessons 34–37

| Construct / provider / risk | Purpose and syntax or safe example | Behavior, status and common mistake | Lesson |
|---|---|---|---|
| `for ... in ...; do ...; done` P/B/S | `for f in input/*.txt; do [ -f "$f" ] \|\| continue; printf '%s\n' "$f"; done`. | Bounded fixture; unmatched glob may stay literal; do not parse `ls` output or split unquoted filenames. | 34 |
| `while` P/B/S | `n=0; while [ "$n" -lt 3 ]; do printf '%s\n' "$n"; n=$((n+1)); done`. | Continue while condition success; ensure progress and bound. | 34 |
| `until` P/B/S | `n=0; until [ "$n" -eq 3 ]; do n=$((n+1)); done`. | Continue while condition nonzero; avoid accidental unbounded loop. | 34 |
| `break`, `continue` P/B/S | Exit loop / skip to next iteration; optional count for nested loops. | Control flow not error status handling; don't hide failed operations. | 34 |
| `name() { ...; }` P/B/S | `greet() { printf 'hello %s\n' "${1-world}"; }`; `greet 'two words'`. | Function gets its own positional parameters; returns last command status or explicit return. | 35 |
| `local` B/S | Inside function `local value; value=$(printf 'ok\n') \|\| return 1`. | Bash function scope is dynamic; declaring and assigning substitution together may mask its failure. | 35, 40 |
| `return` P/B/S | `return 2` from known function if invalid input. | Integer status, not arbitrary string; use stdout for data and stderr for diagnostics. | 35 |
| Indexed arrays B/S | `items=('alpha' 'two words' '*')`; `items+=(last)`; `printf '%s\n' "${#items[@]}"`. | Zero-based normally, may be sparse; length is count, not maximum index. Not POSIX sh. | 36 |
| `"${items[@]}"`, `"${items[*]}"` B/R | `for item in "${items[@]}"; do printf '<%s>\n' "$item"; done`. | Quoted @ expands per element; quoted * joins into one string; empty array requires count-aware printing. | 36 |
| `declare -A` B/S | `declare -A labels=([train]=ready [test]=pending)`; `printf '%s\n' "${labels[train]}"`. | Bash 4+ associative arrays; iteration order unspecified; keys must be validated, do not accept arbitrary expression-like subscripts. | 36 |
| `${!items[@]}` B/R | Quoted expansion of existing indices/keys; iterate with `for i in "${!items[@]}"`. | Avoid assuming dense numeric indices or map order. | 36 |
| `getopts OPTSTRING VAR` P/B/S | `getopts ':n:h' opt` inside bounded parser loop; `-n` requires value, `-h` no value. | OPTIND next index, OPTARG argument; leading colon enables silent error reporting (`:` missing argument, `?` unknown). Stops at first nonoption or `--`; does not parse GNU long options. | 37 |
| `OPTARG`, `OPTIND` P/B/R/S | In `case`, read OPTARG for n; after parser `shift "$((OPTIND-1))"`. | Reset OPTIND=1 before deliberately reparsing a new argument set in same shell. Verify remaining operands and status. | 37 |

Provide help before touching resources, specify allowed options/operands, reject unsupported values/duplicates according to the contract, and keep usage errors separate from operational failures. `getopts` can consume a leading-hyphen value as the required value of an option. A leading-hyphen operand must be protected with the parser's `--` delimiter or appropriate relative pathname; it is not automatically invalid. See [Lab 06](Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) for the fully specified guided interface and independent tests. Do not copy the parser of a different project and silently change its exit-status contract.

## 12. Reliability, debugging, secure scripting and portability — lessons 38–42

| Command / construct / provider / risk | Purpose and syntax or safe example | Behavior, status and common mistake | Lesson |
|---|---|---|---|
| `set -e` / `set +e` P/B/S | Enable/disable errexit in a dedicated script/subshell. | Not universal exception handling: tests of if/while/until, nonfinal AND/OR components, inverted commands and pipeline positions have exceptions. Functions/subshells can differ. Explicit checks still necessary. | 38 |
| `set -u` / `set +u` P/B/S | `(set -u; printf '%s\n' "${UNSET_DEMO-default}")`. | Unset variable expansion often errors; use validated defaults when appropriate. Empty is not unset. | 38 |
| `set -o pipefail` B/S | `(set -o pipefail; false \| true; rc=$?; printf '%s\n' "$rc")`. | Bash 1 for this example; rightmost nonzero, otherwise 0. Don't assume deployed sh supports it. | 38, 42 |
| `PIPESTATUS` B/R | `snapshot=("$?" "${PIPESTATUS[@]}")` immediately after pipeline. | Aggregate and stages captured together before other commands overwrite them. | 38 |
| `trap` B/P/S | `trap cleanup EXIT` in owned script; `trap - EXIT` removes Bash handler. | EXIT is shell exit, not proof cleanup succeeded; handler saves `$?` first. POSIX signal 0 is exit trap. No reliable cleanup on SIGKILL, power loss or all crashes. | 39 |
| `trap 'exit 130' INT`, `trap 'exit 143' TERM` B/P/S | Known signal policy in dedicated script after ownership tracking. | Signal delivery and waiting behavior vary; run verified EXIT cleanup; not guaranteed supervisor. Never test signals on arbitrary processes. | 39 |
| `bash -n FILE` E/R | `bash -n output/demo.sh` after creating known fixture. | Parses without normal execution in intended mode, status 0 means syntax accepted only. Start clean to avoid unrelated startup code. | 40 |
| `bash -x FILE` E/S/W | `bash -x output/demo.sh 2> logs/trace.txt` for a reviewed synthetic script. | Executes real code; trace may contain expanded data, default on stderr. Not a dry run. Never trace credentials or actual environment. | 40 |
| `PS4`, `BASH_XTRACEFD` B/S/W | `PS4='+${LINENO}: '` in disposable shell; route xtrace to a verified open descriptor per Lab 07. | PS4 undergoes expansion; fixed trusted prefix only. BASH_XTRACEFD selects trace fd; unsetting/changing can close previous fd. | 40 |
| `shellcheck` E/R/D | `shellcheck -s bash output/demo.sh`; `shellcheck -s sh output/portable.sh`. | Static analyzer; inspect exit status and diagnostics, dialect matters. 0 no reported issues for selected checks, 1 findings, other codes invocation/processing errors. Not runtime proof. | 40 |
| `eval`, `bash -c` B/E/D | Do not execute user-derived command text. Fixed literal `bash -c 'printf "%s\n" "$1"' _ 'two words'` is a safe pattern only under admitted clean Bash. | `eval` reparses data as code; quoting outer value does not make eval safe. No arbitrary shell programs, untrusted arithmetic or dynamic command names. | 41 |
| Allowlist + quoted arguments B/P/S | `case "$action" in inspect) ... ;; *) ... ;; esac` with fixed reviewed actions (pseudocode); `head -n 1 -- "$path"` only after path validated. | Quoting protects boundaries, not authorization, options, symlink escape or races. Validate count, size, type and exact destination. | 41 |
| `sh -n`, `sh FILE` E/R/S | `sh -n output/portable.sh`, `sh output/portable.sh 'two words' '*'`. | Actual `/bin/sh` implementation may be dash, Bash, another shell. Test installed target, not just syntax. | 42 |

### Status handling and lifecycle patterns

- A resource is owned only after successful checked acquisition. Initialize tracking before acquisition, install an EXIT handler for owned resources, check the acquisition result, and guard every subsequent write. Follow [Lab 07](Labs/07-shellcheck-debugging-and-cleanup-lab.md) for exact ownership and recovery. Do not install a trap with an untrusted interpolated command.
- Save primary status at handler entry, remove only verified named resources, diagnose cleanup failure separately. A typical teaching contract preserves the primary work failure and turns cleanup-only failure into nonzero; Project 03 intentionally has a different outer runner policy (1 for runner failure, known job status recorded separately). Never silently replace the project contract.
- No trap runs on SIGKILL. Reconcile retained resources through explicit inventory and recovery, not recursive deletion. Don't remove evidence until verified and retained safely.
- Debugging order: reproduce → syntax → static analysis if available → small safe trace → exact stdout/stderr/status/state tests → fix → rerun positive and negative cases. ShellCheck SC2086 concerns unquoted expansion; SC2155 concerns declarations that can mask assignment failures. Warnings are evidence to investigate, not permission to disable checks indiscriminately.

### Portable subset versus Bash extensions

| Need | Broad sh baseline | Bash-specific or implementation-dependent |
|---|---|---|
| Interpreter | `#!/bin/sh` for compatible script, actual target validation | `#!/usr/bin/env bash`, Bash options, BASH_ENV |
| Tests | `[ ]`, `test`, separate `&&` and `\|\|` lists | `[[ ]]`, `(( ))`, Bash regex syntax |
| Data | Quoted scalar variables, positional parameters, `"$@"` | Indexed/associative arrays, `declare`, Bash local behavior |
| Input | Quoted here-doc, standard redirection | `<<<`, `\|&`, process substitution |
| Pipeline outcomes | Default final command; explicit per-stage status design | `PIPESTATUS`, Bash `pipefail`; some newer sh implementations support pipefail, verify actual target |
| Function/import | `name() { ...; }`, `.` | `function`, `source`, Bash dynamic local scope |
| Debug | `sh -n`, reviewed `sh -x`, actual tests | BASH_XTRACEFD, Bash-specific trace prefix and analyzer dialect |
| Tools | Check portable options separately | GNU `stat -c`, `realpath -e`, `date -d`, `tac`, GNU long options, nonstandard session tools |

Use Bash for bounded local orchestration with a known runtime; use the portable subset for multi-shell deployment when required. Choose Python later for complex structures, data parsing, Unicode, concurrency, robust validation and larger independently tested applications. This sheet does not teach Python, advanced filesystem administration, text-processing pipelines, networking, service management or performance monitoring beyond the owning module's requirements. Passing Bash and one installed sh is not universal POSIX conformance.

## 13. Bounded recall experiments, verification and cleanup

Use the fresh admitted fixture from §1, with default Bash options (errexit off, nounset off; the pipeline blocks explicitly set their own pipefail policy). These are **short reference checks**, not independent assessment solutions. The examples in this section can run sequentially in one fresh fixture, except optional tools/interactive examples elsewhere. All paths in this sequence have unique known purposes; stop if an unexpected output or failure occurs. Expected outputs are oracles, not observed learner evidence.

### A. Text, filename and argument boundaries

```bash
head -n 1 -- input/sample.txt
tail -n 1 -- input/sample.txt
printf '<%s>\n' 'input/with space.txt' 'input/-note.txt'
( shopt -s nullglob; items=(input/*.missing); printf 'matches=%s\n' "${#items[@]}" )
```

Expected: alpha, gamma, two bracketed filenames (one per line), `matches=0`. `nullglob` is limited to the subshell. No writes.

### B. Copy, link, canonicalization and byte check

```bash
cp -- input/sample.txt output/check-copy.txt || exit 1
cmp -s -- input/sample.txt output/check-copy.txt || exit 1
ln -s -- ../input/sample.txt output/check-link.txt || exit 1
readlink -- output/check-link.txt || exit 1
[ "$(realpath -e -- output/check-link.txt)" = "$lab/input/sample.txt" ] || exit 1
printf 'copy-and-link verified\n'
```

Expected link text `../input/sample.txt`, then `copy-and-link verified`. Inspect output names, no other copy destination or link. Copy and link are distinct filesystem objects; check size and device/inode if needed. Verify original bytes.

### C. Streams and immediate pipeline status

```bash
{ printf 'normal\n'; printf 'diagnostic\n' >&2; } > output/check-out.txt 2> logs/check-err.txt || exit 1
cat -- output/check-out.txt logs/check-err.txt || exit 1
cat <<'END'
$HOME is literal here
END
( set +o pipefail; false | true; printf 'default=%s\n' "$?" )
( set -o pipefail; false | true; snapshot=("$?" "${PIPESTATUS[@]}"); printf 'aggregate=%s stages=%s,%s\n' "${snapshot[@]}" )
```

Expected: normal, diagnostic, literal `$HOME is literal here`, `default=0`, `aggregate=1 stages=1,0`. The two capture files should contain exact single lines with trailing newlines. The pipeline checks deliberately return a failed stage. Do not confuse pipeline's final status with valid data.

### D. Variable inheritance and arithmetic

```bash
(
  unset CHEAT_DEMO
  CHEAT_DEMO=local
  bash --noprofile --norc -c 'printf "before=%s\n" "${CHEAT_DEMO-unset}"'
  export CHEAT_DEMO
  bash --noprofile --norc -c 'printf "after=%s\n" "$CHEAT_DEMO"'
  printf 'total=%s quotient=%s\n' "$((2+3*3))" "$((10/3))"
)
```

Expected: `before=unset`, `after=local`, `total=11 quotient=3`. This requires the clean admitted shell (no inherited BASH_ENV) and trusted Bash. The parent value is not changed by the subshell.

### E. Bounded arguments, function status and portable script

```bash
cat > output/check-portable.sh <<'END'
#!/bin/sh
for item in "$@"; do
    printf '<%s>\n' "$item" || exit 1
done
END
bash -n output/check-portable.sh || exit 1
sh -n output/check-portable.sh || exit 1
sh output/check-portable.sh 'two words' '*' '' > output/check-sh.txt || exit 1
bash output/check-portable.sh 'two words' '*' '' > output/check-bash.txt || exit 1
cmp -s -- output/check-sh.txt output/check-bash.txt || exit 1
cat -- output/check-sh.txt || exit 1
(
  probe() { printf 'probe\n'; return 7; }
  value=$(probe); rc=$?
  printf 'value=%s status=%s\n' "$value" "$rc"
)
```

Expected `<two words>`, `<*>`, `<>`, `value=probe status=7`. The function output and return status are independently visible. The portable script deliberately has no Bash extensions; testing two interpreters is not universal portability certification.

### F. Short background task and UTC timestamp

```bash
sleep 1 &
pid=$!
wait "$pid"; rc=$?
printf 'wait=%s\n' "$rc"
[ "$rc" -eq 0 ] || exit 1
TZ=UTC date -d '@0' '+%Y-%m-%d %H:%M:%S %Z'
```

Expected `wait=0` and `1970-01-01 00:00:00 UTC`. Does not establish live terminal job control or persistence after detach. Use [Lab 05](Labs/05-persistent-terminal-session-and-background-job-lab.md) for those gates.

### G. Cleanup of this exact recall sequence

Only after recording sanitized evidence and completing the bounded job, inspect the entire known tree (`ls -la -- "$lab" "$lab/input" "$lab/output" "$lab/logs"`). The following is for the §1 fixture **plus A–F only**. It is not a universal cleanup command for the inline lookup examples. Check every pathname, type, expected ownership, parent path and symlink targets manually. If anything unexpected exists, stop and reconcile the inventory; never expand the removal list using a wildcard. A refused removal is not necessarily failure, so confirm absence. `rmdir` intentionally fails if an unexpected entry remains. When executing with a keyboard, answer the prompts only for the verified names.

```bash
[ -n "${lab-}" ] && [ "$(pwd -P)" = "$lab" ] && [ -d "$lab" ] && [ ! -L "$lab" ] || exit 1
rm -i -- output/check-link.txt output/check-copy.txt output/check-out.txt \
  output/check-portable.sh output/check-sh.txt output/check-bash.txt \
  logs/check-err.txt input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt || exit 1
rmdir -- input output logs || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$lab" || exit 1
[ ! -e "$lab" ] && [ ! -L "$lab" ] || exit 1
printf 'recall fixture removed\n'
```

Expected: the exact root is absent, no other files affected. If you used a different example, inventory and clean **only its own** resources using the owner lesson/lab's steps or revert the approved disposable VM. Do not use this recipe on an old workspace. An incomplete setup requires a separately reviewed exact inventory, not a bulk deletion. Exit the dedicated lab shell after preserving only authorized evidence. No extra machine, cloud account or paid tool is required for these reference checks.

### Quick diagnostic crosswalk

| Symptom | First safe check | Owning lesson / lab |
|---|---|---|
| Command not found (127) | `command -v NAME`, `type -a NAME`; inspect trusted PATH and package/version. | 13, 21 / L04 |
| Found but cannot execute (126) | Inspect type, execute permission, interpreter and filesystem policy; do not chmod unknown objects. | 30 / L06 |
| Wrong directory or missing operand | `pwd -P`, `ls -la -- input`, verify status; stop writes. | 07–10 / L01–02 |
| Wrong filename count | Print quoted argument boundaries, inspect glob settings. | 14–15, 31, 36 / L06 |
| Existing file/link or unexpected destination | Inspect `-e`, `-L`, `stat`, canonical path; refuse collision. | 10–12, 41 / L02 |
| Empty or mixed output | Check redirection order, streams, status and exact bytes; never redirect to original source. | 16–18 / L03 |
| Pipeline succeeds despite failure | Reproduce bounded pipeline, capture status and PIPESTATUS in same assignment. | 18–19, 38 / L03, L07 |
| Child missing variable | Check selected exported value; distinguish subshell from executed Bash. | 20–22 / L04 |
| Terminal and CI differ | Inspect `$-`, login mode, selected BASH_ENV, PATH, locale and actual interpreter; isolate configuration. | 21–23 / L04 |
| Job disappears | Check only owned job and session state; distinguish detach, exit, shutdown. | 25–26 / L05 |
| Input/output appears frozen | Determine job vs terminal problem; same-TTY stty inspection, Ctrl-Q only if appropriate. | 28–29 / L05 |
| Saved note differs | Verify editor mode, actual path and file bytes; don't overwrite unrelated file. | 43 / L05 |
| Syntax passes but behavior wrong | Actual independent positive/negative tests, safe trace, analyzer when available. | 30–40 / L06–07 |
| Cleanup fails | Preserve primary status, identify exact owned retained resources, stop on uncertainty. | 39 / L07 |
| Untrusted metacharacters | Keep data literal, allowlist operations/paths, never eval. | 41 / L06–07 |
| Works in Bash but not sh | Check dialect and utility flags, choose compatible subset, test target. | 42 / L07 |

## 14. Owning lessons and retrieval practice

Use the lesson numbers in the tables as the keys to the index below. The links resolve to the original module paths; missing local materials must be retrieved rather than reconstructed from the reference. Use the owning lesson for details and the owning lab for exact interactive, safety and recovery procedures. Do not treat the command rows as a script or independent assessment answer key.

| Lesson | Owning file |
|---:|---|
| 01 | [01-linux-distributions-kernel-user-space-and-shell.md](SC01-Linux-Architecture-Environment-and-Command-Basics/01-linux-distributions-kernel-user-space-and-shell.md) |
| 02 | [02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md](SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) |
| 03 | [03-terminal-shell-console-and-tty.md](SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) |
| 04 | [04-command-syntax-options-arguments-and-exit-status.md](SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) |
| 05 | [05-help-man-info-apropos-whatis-and-command-help.md](SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) |
| 06 | [06-whoami-id-hostname-uname-and-os-release.md](SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md) |
| 07 | [07-pwd-ls-cd-and-directory-navigation.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) |
| 08 | [08-absolute-relative-paths-dot-dot-and-home.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md) |
| 09 | [09-mkdir-rmdir-touch-and-mktemp.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) |
| 10 | [10-cp-mv-ln-and-safe-rm.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) |
| 11 | [11-cat-tac-less-more-head-and-tail.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md) |
| 12 | [12-file-stat-readlink-and-realpath.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) |
| 13 | [13-which-type-command-whereis-and-path.md](SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) |
| 14 | [14-shell-expansion-globbing-and-hidden-files.md](SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) |
| 15 | [15-single-double-quotes-escaping-and-whitespace.md](SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) |
| 16 | [16-stdin-stdout-stderr-and-file-descriptors.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) |
| 17 | [17-redirection-append-here-documents-and-here-strings.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) |
| 18 | [18-pipes-tee-and-command-composition.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md) |
| 19 | [19-exit-status-and-command-chaining-and-or-semicolon.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) |
| 20 | [20-shell-variables-export-env-printenv-and-unset.md](SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md) |
| 21 | [21-path-home-shell-and-locale-configuration.md](SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md) |
| 22 | [22-bash-startup-files-profile-bashrc-and-login-shells.md](SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md) |
| 23 | [23-history-reverse-search-tab-completion-and-aliases.md](SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md) |
| 24 | [24-command-substitution-and-arithmetic-expansion.md](SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) |
| 25 | [25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md) |
| 26 | [26-screen-and-tmux-session-management.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md) |
| 27 | [27-date-cal-timezones-and-timestamps.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md) |
| 28 | [28-printf-echo-read-and-terminal-input.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md) |
| 29 | [29-clear-reset-stty-and-terminal-recovery.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md) |
| 43 | [43-terminal-text-editing-with-nano-and-vim.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md) |
| 30 | [30-bash-scripts-shebang-execution-and-arguments.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md) |
| 31 | [31-bash-parameters-positional-arguments-and-shift.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md) |
| 32 | [32-bash-test-brackets-comparisons-and-exit-codes.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md) |
| 33 | [33-bash-if-elif-else-and-case.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md) |
| 34 | [34-bash-for-while-until-and-loop-control.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md) |
| 35 | [35-bash-functions-local-variables-and-return-status.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md) |
| 36 | [36-bash-indexed-and-associative-arrays.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md) |
| 37 | [37-bash-getopts-and-script-help.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md) |
| 38 | [38-bash-set-options-pipefail-and-error-handling.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) |
| 39 | [39-bash-trap-cleanup-and-temporary-files.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md) |
| 40 | [40-bash-debugging-bash-n-bash-x-and-shellcheck.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md) |
| 41 | [41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md) |
| 42 | [42-portable-posix-shell-vs-bash-and-when-to-use-python.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md) |

### Compact learner reference-card template

| Field | Your record |
|---|---|
| Command / construct, owning lesson | |
| Purpose and syntax | |
| Builtin/external and exact installed provider/version | |
| Authorized fixture and safety tag | |
| Common options supported here | |
| Expected stdout, stderr, status and filesystem/session state | |
| Actual sanitized observation and independent comparison | |
| One failure case and reason | |
| Compatibility limit / missing tool | |
| Recovery and next review | |

Reconstruct a small category without looking, then verify it against installed help/manuals. Record unsupported commands and flags rather than memorizing every option. Repeat using a fresh fixture, compare actual results and explain the mechanism. Read [the recall drills](command-recall-and-troubleshooting-drills.md) for spaced retrieval, [practice questions](practice-questions.md) for independent reasoning and [mastery assessment](mastery-assessment.md) for final gates. All seven labs and three projects require independent evidence; no status, score or completion can be inferred from owning this sheet.
