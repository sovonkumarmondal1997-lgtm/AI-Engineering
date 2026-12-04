# 21 — PATH, HOME, SHELL, and Locale Configuration

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC05-Shell-Environment-Configuration-and-Productivity/`

## 1. Purpose and learning objectives

A data preparation command works in your terminal but fails in a build job. Another machine produces the same records in a different order. A program looks for its configuration in an unexpected directory. The command and input data may be identical, but the execution environment is not. This lesson teaches you to isolate and verify that difference.

By the end you should be able to:

- Explain the responsibilities and limitations of `PATH`, `HOME`, `SHELL`, `LANG`, `LC_ALL` and individual locale-category variables.
- Predict which executable is selected for an ordinary external command and identify unsafe search paths.
- Distinguish a home directory, a current working directory and an account's configured home directory.
- Distinguish the recorded login shell from the shell currently executing commands.
- Inspect installed locales, effective locale categories, character encoding and locale-dependent formatting.
- Apply a temporary, narrowly scoped configuration and prove that the parent shell is unchanged.
- Diagnose configuration drift using command resolution, output, exit statuses and independently verified state.

Persistent Bash startup-file behavior is the subject of lesson 22. This lesson does not change account settings, install locales, modify real profiles or administer system-wide configuration.

## 2. Prerequisites and learning method

| Earlier file | Reuse |
|---|---|
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Confirm local utility options. |
| [06 — Environment inventory](../SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md) | Separate identity, kernel and distribution. |
| [08 — Paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md) | Relative paths, tilde and physical location. |
| [09 — Temporary resources](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private lab allocation. |
| [13 — Command resolution](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | Ordered search, builtins, functions, cache. |
| [14 — Expansion](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) | Pattern ranges and locale effects. |
| [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Keep values and arguments intact. |
| [19 — Chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Capture failures and gate changes. |
| [20 — Variables and environment](20-shell-variables-export-env-printenv-and-unset.md) | Export, child inheritance, temporary overrides. |

Reuse the Stage 0 process and filesystem concepts and the Stage 1 overview's safety and admission contract. If you cannot explain why a child process cannot directly change its parent's environment, revisit lesson 20.

For every example: predict the setting, the selected command and the result; inspect help; execute on a fresh fixture; capture the status and verify the actual state; explain differences; repeat independently. All displayed results are expected or illustrative, not observations from your machine.

## 3. Environment configuration as an execution contract

The environment is a collection of strings supplied to a process. The shell may interpret some of these itself, while other programs read them for their own purposes. A variable name is not an enforcement mechanism: each program must actually consult it.

```text
Account configuration / login mechanism / launcher
                    |
                    v
             Parent Bash
      PATH  HOME  SHELL  locale variables
                    |
        +-----------+-----------+
        |                       |
  shell interpretation      exported entries
  search / cd / tilde        + command overrides
                                |
                                v
                         Child executable
                         library / app logic
```

This is a conceptual diagram. An application can ignore environment settings, validate them, replace them or use command-line options that take precedence. An environment override does not change the operating system's account database or grant permission to access a file.

| Variable | Typical responsibility | Does not prove |
|---|---|---|
| `PATH` | Ordered search directories for executable names | Trustworthiness or correct version of a command |
| `HOME` | Home location used by shell and applications | Current working directory, ownership or authorization |
| `SHELL` | Recorded preferred/login shell, commonly inherited | Interpreter executing the current command |
| `LANG` | Default locale for categories without stronger overrides | Actual language or encoding of a file |
| `LC_COLLATE` | Collation rules | Natural numeric order |
| `LC_CTYPE` | Character interpretation/classification | That arbitrary input is valid Unicode |
| `LC_ALL` | Override all locale categories when nonempty | That the specified locale is installed |

## 4. PATH — executable search configuration

### 4.1 Structure and selection

`PATH` is a colon-separated sequence of directories. For ordinary Bash external command lookup, the shell considers directories in order and normally selects the first suitable executable. Reuse lesson 13: aliases are expanded during parsing; functions and builtins can take precedence over filesystem lookup; cached executable locations may be used. An explicit command pathname containing a slash bypasses ordinary PATH search, but does not itself establish trust.

Illustrative value:

```text
/usr/local/bin:/usr/bin:/bin
        1          2       3
```

If two directories contain executables with the same name, order matters. If the first path has a different tool version, the same command text may select a different program. On merged-/usr distributions, `/bin` may refer to the same directory as `/usr/bin`; distinct spellings need not mean distinct executables.

| Operation | Meaning |
|---|---|
| `command -v ls` | Inspect the current shell's resolution of `ls`. |
| `type -a ls` | Show Bash's known candidates, including shell definitions. |
| `type -P ls` | Bash's path-oriented lookup (cache may influence it). |
| `hash -r` | Clear Bash's remembered external command locations. |
| `printf '%s\n' "$PATH"` | Inspect the value locally; it may contain private paths. |
| `( PATH=/usr/bin:/bin; command -v ls )` | Restrict lookup in a subshell; no parent assignment. |

An assignment to `PATH` clears Bash's command hash table. A stale cached location can still arise when executables change without a PATH assignment. Use the diagnostic sequence from lesson 13 rather than relying on `which` alone.

### 4.2 Security and safe modification

A leading colon, trailing colon or adjacent colons represent an empty path component; in Bash this denotes the current directory. A literal `.` or a relative directory also makes lookup depend on the working directory. A repository may contain an executable named like a trusted utility. Never add untrusted directories, arbitrary downloads or the current directory to the search path.

| Example value (illustrative only) | Concern |
|---|---|
| `:/usr/bin` | Current directory first |
| `/usr/bin:` | Current directory last |
| `/usr/bin::/bin` | Empty component between entries |
| `tools:/usr/bin` | Relative search path depends on location |
| `/usr/bin:/bin` | Predictable absolute list on a typical Linux lab; still verify ownership and trust |

A path can be absolute and still be unsafe: it may be writable by an unauthorized user, include a symlink to an untrusted directory or contain a malicious executable. Inspect provenance and permissions, not merely the string. Avoid directories controlled by other users; no `sudo` or system edits in this lesson.

The conceptual prepend operation is `PATH="$trusted_dir:$PATH"` and append is `PATH="$PATH:$trusted_dir"`. Do not apply either blindly: verify that the existing list is nonempty and safe, the added absolute directory is authorized, and no entry contains a colon. Quoting preserves the assignment but cannot remove the separator meaning of a colon inside the value. Prepending changes priority; appending may leave an earlier conflicting executable selected. A permanent change requires knowing the launcher and startup-file contract, a backup and a rollback procedure. Defer that work to lesson 22.

## 5. HOME — location, not identity

A login mechanism typically obtains the home directory from account information and supplies `HOME` to the session. A local account record traditionally has fields for the account's home and login program; directory services may also supply account information. Changing an environment variable does not change those records.

| Expression | Interpretation |
|---|---|
| `pwd -P` | Current physical working directory |
| `printf '%s\n' "$HOME"` | Current shell's HOME value |
| `printf '%s\n' ~` | Unquoted tilde expansion, ordinarily from HOME in Bash |
| `printf '%s\n' '~'` | Literal tilde character |
| `cd` | Default target normally comes from HOME |

`HOME` may be overridden for a child or sandboxed application. Such an override does not move the process immediately, create a directory, change UID or prevent other filesystem access. Some software ignores HOME or uses additional configuration variables. Never point HOME at another person's directory. Do not use an arbitrary HOME as proof of sandbox admission. A missing, invalid or inaccessible home may lead to failures or unexpected application defaults.

Bash's tilde expansion for bare `~` uses the user's account home when HOME is unset; `cd` without operands has its own behavior and may fail with HOME unset. An empty HOME is not the same as an unset value. Do not experiment with these exceptional states in a real session. Verify the actual working directory before a write.

## 6. SHELL — preference versus current interpreter

A login mechanism commonly sets `SHELL` from the configured login program. Bash may initialize this variable when it is absent. It remains an ordinary value that can be inherited or overridden. Starting Bash from another shell need not update `SHELL` to Bash.

```text
Account's configured login program: /bin/sh (illustrative)
          |
          v
SHELL=/bin/sh in inherited environment
          |
          +--> explicitly invoked /bin/bash
                     |
                     +--> BASH_VERSION reports Bash version
```

The setting does not switch interpreters. A script's interpreter is selected by the invocation or shebang, a topic developed in lesson 30. `$0` often describes how the shell or script was invoked; it can be deliberately chosen and is not conclusive process identity. `$BASH_VERSION` is useful evidence in a known Bash session; it is not an authentication mechanism. `readlink /proc/$$/exe` can inspect the shell process executable on Linux when `/proc` is available and access is permitted. Run that inspection from the top-level Bash of the lab, not inside a subshell where `$$` can retain the original shell PID. No account modifications are required; do not use `chsh` or edit account files.

## 7. Locale — language, character rules and reproducibility

### 7.1 What a locale changes

A locale describes conventions used by locale-aware software. On Linux, a C library program can initialize locale categories from its environment using `setlocale` with an empty locale argument. Not all programs use that mechanism; others may have their own Unicode or internationalization rules. Locale is not a global conversion of file contents and is not a time zone.

| Category | Typical effect | Example application |
|---|---|---|
| `LC_CTYPE` | Encoding and character classes | Recognize letters and multibyte characters |
| `LC_COLLATE` | String comparison and ordering | Sort a list of dataset IDs |
| `LC_NUMERIC` | Decimal point and numeric formatting | Display a metric |
| `LC_TIME` | Date/time formatting | Format a report date |
| `LC_MESSAGES` | Translatable messages | Read diagnostic text |
| `LC_MONETARY` | Currency formatting | Display a monetary value |

A locale name often follows `language_TERRITORY.encoding`, e.g. `en_US.UTF-8`. Names and installed data vary. The portable C and POSIX locales are the baseline; a UTF-8 locale such as `C.UTF-8` or `C.utf8` is implementation-dependent. Discover actual names with `locale -a`, not by guessing. GNU gettext's `LANGUAGE` can additionally influence translated messages; its behavior is not a universal locale-category rule.

### 7.2 Precedence

For a locale-aware program using the usual environment-based selection, the order for each category is:

```text
Nonempty LC_ALL?   yes -> use it for every category
        | no
Nonempty LC_<category>? yes -> use it for this category
        | no
Nonempty LANG?     yes -> use it as default
        | no
Implementation default (commonly C)
```

This assumes valid available locale names. An invalid name may cause warnings, failure or fallback; do not assume that `locale` printing a string proves the requested locale is usable. An unset or empty override does not necessarily mean the effective category is empty.

| `LANG` | `LC_COLLATE` | `LC_ALL` | Effective collation (valid locales assumed) |
|---|---|---|---|
| `C` | unset | unset | C |
| `C` | `C.utf8` | unset | C.utf8, if available |
| `C` | `C.utf8` | `C` | C |

### 7.3 Inspection and targeted configuration

| Command | Purpose |
|---|---|
| `locale -a` | List available locales. |
| `locale` | Display locale-related environment settings and implied categories. |
| `locale charmap` | Report the effective character map (glibc locale utility). |
| `locale decimal_point` | Inspect the locale's decimal separator. |
| `locale -k date_fmt` | Display the named date-format keyword, where supported. |
| `LC_ALL=C sort input/sample.txt` | Run this sort with the C locale. |

The locale command may be absent in a minimal image. Do not install packages, generate locales or edit `/etc/locale.conf` just to finish this lesson. Use local help and defer any unavailable live check.

### 7.4 Worked ordering and character example

For plain default GNU `sort` under `LC_ALL=C`, ASCII byte values determine the order for these sample strings. `A` is 65, `Z` is 90, `a` is 97 and `z` is 122. Thus `Z`, `a`, `b` is the sorted order for `b`, `Z`, `a`. Lexicographic order places `10` before `2`; numeric sorting is a separate operation. A natural-language locale may produce a different order; never assume two distinct locales must differ on every dataset.

The letter `é` (U+00E9) occupies two bytes in UTF-8 (`C3 A9`). A locale-aware character count can report one character in a UTF-8 locale, while a C-locale count can report two for those same bytes with GNU `wc -m`. Character counts are not grapheme-cluster counts. The byte count remains two in either environment. C is useful for reproducible byte-oriented machine processing, not a universal setting for human text. Changing LC_ALL does not transcode input or validate it.

## 8. Laboratory admission and standard fixture

Use an authorized normal-user Linux Bash session with the safety and resource budget of lesson 02. Confirm that `$HOME` is your approved Linux home, not a host share or a symlink, and that `/usr/bin` and `/bin` are trusted on this lab. Verify `bash`, `sort`, `cat`, `wc`, `mkdir`, `mktemp`, `chmod`, `rm`, `rmdir`, `id` and optionally `locale` using `command -v`. The examples assume GNU utilities and an available `/bin/bash`. Do not change the real PATH to make a missing tool work.

Use a fresh dedicated shell and fixture for each experiment. The following setup is a supervised recipe using previously studied tools. Stop if any line fails. Verify the printed location before creating the files. Do not run as root.

```bash
# SETUP — dedicated admitted normal-user shell only
umask 077
if [ "$(id -u)" -eq 0 ]; then
  printf 'Stop: normal user required\n' >&2
else
  lab=$(mktemp -d -- "$HOME/linux-env.XXXXXXXX") && cd -- "$lab" && pwd -P
fi
```

Only continue if admission succeeded, `lab` is the newly allocated private directory and `pwd -P` confirms the location. Create the following fixtures using a fresh directory; check each operation before proceeding. The two tiny scripts are supplied fixtures, not an introduction to script development; their literal contents are shown and produce only fixed text. The directories must remain private and single-user.

```bash
# FIXTURE
mkdir -- input output logs home-demo bin-a bin-b
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\n' > 'input/with space.txt'
printf 'hidden\n' > input/.hidden
printf 'dash\n' > input/-note.txt
printf 'z\na\n' > input/order.txt
printf 'b\nZ\na\n' > input/case-order.txt
printf '\303\251' > input/utf8.txt
printf '#!/bin/bash\nprintf "variant A\\n"\n' > bin-a/demo-env-tool
printf '#!/bin/bash\nprintf "variant B\\n"\n' > bin-b/demo-env-tool
chmod u+x -- bin-a/demo-env-tool bin-b/demo-env-tool
```

Check both script contents with `cat -- bin-a/demo-env-tool bin-b/demo-env-tool`. Stop if unexpected. The trusted shell and utility binaries must already be installed. No downloads, package installation, real profile modifications, secrets, recursive deletion or arbitrary executable discovery. Run each guided block separately in the fixture root, with a clean Bash and no unexpected functions/aliases. Inspect actual paths privately and redact before sharing. A private directory is an isolation convention, not a security boundary against malicious processes.

## 9. Guided practical experiments

Each block is independent and uses the fixture in section 8. Expected output assumes the stated baseline and successful admission. Parent state should remain unchanged after each subshell or command-local override. If an optional utility or locale is unavailable, mark that portion pending, not passed.

### Experiment 1 — Roadmap baseline

Predict Bash version evidence, the command resolution and the order of the two lines. The example restricts PATH in a subshell; it does not install or execute an alternative `ls`.

```bash
printf 'shell process=%s\n' "$BASH_VERSION"
( PATH=/usr/bin:/bin; command -v ls )
printf 'z\na\n' | LC_ALL=C sort
if command -v locale >/dev/null; then locale -a; fi
```

Expected: a Bash version, a resolved `ls` pathname (location varies), then `a` and `z`; installed locales vary. `locale -a` is an inventory, not a test of each locale's behavior. Explain which output concerns the interpreter, executable selection and locale availability.

### Experiment 2 — Search order and parent isolation

The supplied scripts are harmless, explicitly reviewed and located in private directories. Only the subshell receives the lab directories in PATH; no real startup file is changed. Predict the selected program before running.

```bash
before=$PATH
(
  PATH="$PWD/bin-a:$PWD/bin-b:/usr/bin:/bin"
  command -v demo-env-tool
  demo-env-tool
  PATH="$PWD/bin-b:$PWD/bin-a:/usr/bin:/bin"
  command -v demo-env-tool
  demo-env-tool
)
[ "$PATH" = "$before" ] && printf 'parent PATH unchanged\n'
```

Expected: bin-a pathname and `variant A`, bin-b pathname and `variant B`, then the unchanged message. Confirm the exact executable, not just the presence of a command. A real tool's version or provenance must be independently verified.

### Experiment 3 — Missing search directory and explicit path

Use a deliberately empty fixture directory as the sole search location inside a subshell. Do not change the real PATH or invoke an unknown command.

```bash
(
  PATH="$PWD/home-demo"
  command -v demo-env-tool
  rc=$?
  printf 'lookup status=%s\n' "$rc"
  ./bin-a/demo-env-tool
)
```

Expected: lookup status nonzero (Bash typically 1), then `variant A`. A pathname containing a slash works independently of normal search, provided the executable and its interpreter are valid. The last successful command does not erase the captured lookup failure.

### Experiment 4 — HOME, working directory and tilde

Predict the current directory before and after `cd` in the subshell. The synthetic HOME is used only here; no application profiles are read or modified.

```bash
before_home=$HOME
before_pwd=$PWD
(
  HOME="$PWD/home-demo"
  printf 'HOME=%s\n' "$HOME"
  printf 'tilde=%s\n' ~
  printf 'literal=%s\n' '~'
  pwd -P
  cd && pwd -P
)
[ "$HOME" = "$before_home" ] && [ "$PWD" = "$before_pwd" ] && printf 'parent unchanged\n'
```

Expected: HOME and tilde name the synthetic home; literal remains `~`; the first working directory is the fixture root, the second is home-demo. The final line confirms that both parent variables are unchanged. HOME assignment did not itself change working directory.

### Experiment 5 — SHELL is not the interpreter

The child receives an illustrative preference `/bin/sh`, but its interpreter is explicitly `/bin/bash`. Clear BASH_ENV for this controlled invocation (startup behavior is covered in lesson 22).

```bash
before_shell=${SHELL-unset}
SHELL=/bin/sh env -u BASH_ENV /bin/bash --noprofile --norc -c 'printf "SHELL=%s\nBash=%s\n" "$SHELL" "$BASH_VERSION"'
[ "${SHELL-unset}" = "$before_shell" ] && printf 'parent SHELL unchanged\n'
```

Expected: `SHELL=/bin/sh`, a nonempty Bash version, and the unchanged message. The value is deliberately synthetic, not a claim about the account's actual login shell. No login shell has been reconfigured.

### Experiment 6 — Discover locale capabilities

If `locale` is absent, record the limitation and skip experiments 6–8 except for the C-locale `wc` check. Use only the installed names, not an assumed locale.

```bash
locale -a
LC_ALL=C locale charmap
LC_ALL=C locale decimal_point
LC_ALL=C locale -k date_fmt
```

Expected on glibc: locale list including a C locale; a C character-map label (often `ANSI_X3.4-1968`), a period decimal separator and a date-format keyword. Exact locale labels and date-format strings can vary. These commands are read-only; inspect actual output and status.

### Experiment 7 — Locale precedence without changing the parent

Use a UTF-8 locale only if the exact name `C.utf8` was listed in experiment 6. If your installation lists `C.UTF-8` instead, replace the occurrence of `C.utf8` in this example with that verified name. Otherwise mark the UTF-8 part pending.

```bash
before_locale=${LC_ALL-unset}
(
  unset LC_ALL
  export LANG=C LC_CTYPE=C.utf8
  locale charmap
  LC_ALL=C locale charmap
  locale charmap
)
[ "${LC_ALL-unset}" = "$before_locale" ] && printf 'parent locale unchanged\n'
```

Expected on the specified glibc setup: UTF-8, a C character map, UTF-8, unchanged message. The command-local LC_ALL setting overrides the category during only the middle invocation. Compare exact effective results, not only the values printed by `printenv`.

### Experiment 8 — Bytes versus characters

This file contains exactly two UTF-8 bytes and no newline. First check with C. Only run the third command if the exact UTF-8 locale is available; substitute the verified name as in experiment 7.

```bash
LC_ALL=C wc -c < input/utf8.txt
LC_ALL=C wc -m < input/utf8.txt
LC_ALL=C.utf8 wc -m < input/utf8.txt
```

Expected on GNU `wc`: `2`, `2`, `1`. This demonstrates that the same bytes can be interpreted differently. The locale override did not modify the file. If a different implementation handles invalid byte sequences differently, record its actual behavior and consult its local documentation. Do not generalize to grapheme clusters or arbitrary Unicode data.

### Experiment 9 — Reproducible machine-oriented sorting

Predict the lexicographic order using the ASCII values in section 7.4. The command-specific C locale does not modify the parent's configuration.

```bash
before_locale=${LC_ALL-unset}
LC_ALL=C sort input/order.txt
LC_ALL=C sort input/case-order.txt
printf '2\n10\n' | LC_ALL=C sort
[ "${LC_ALL-unset}" = "$before_locale" ] && printf 'parent locale unchanged\n'
```

Expected: `a`, `z`; then `Z`, `a`, `b`; then `10`, `2`; unchanged message. Compare results line by line. Do not mistake collation for numerical sorting. Advanced `sort` options and data pipelines belong to the next Linux module.

### Experiment 10 — Integrated environment contract

Prepare a small deterministic dataset preview in a newly created output file. Use a scoped trusted PATH and C locale, and check the actual result. The subshell's variables disappear afterward, but the output file remains because the filesystem is shared. `noclobber` is an additional guard, not a complete authorization mechanism.

```bash
before_path=$PATH
before_locale=${LC_ALL-unset}
(
  PATH=/usr/bin:/bin
  export PATH
  set -C
  command -v sort && LC_ALL=C sort input/order.txt > output/ordered.txt
)
rc=$?
printf 'workflow status=%s\n' "$rc"
if [ "$rc" -eq 0 ] && [ -f output/ordered.txt ]; then
  cat -- output/ordered.txt
fi
[ "$PATH" = "$before_path" ] && [ "${LC_ALL-unset}" = "$before_locale" ] && printf 'parent configuration unchanged\n'
```

Expected: a trusted sort path, `workflow status=0`, exactly two lines `a`, `z`, then unchanged message. Verify that input/order.txt remains `z` then `a`, and that no unrelated output exists. Immediately repeating this block in the same fixture should refuse the existing output with nonzero workflow status; do not override noclobber. Parent state remains unchanged. Compare the existing output bytes before and after the repeat.

## 10. Troubleshooting, compatibility and safety

```text
Unexpected command or text output
  -> stop writes; preserve sanitized evidence
  -> correct account, lab, physical working directory?
  -> type -a / command -v / version: intended executable?
  -> PATH entries absolute, trusted, expected order?
  -> HOME and working directory distinct and valid?
  -> actual interpreter vs SHELL preference?
  -> locale available? effective category and charmap?
  -> reproduce with scoped environment and synthetic input
  -> compare status, bytes, resulting state and parent state
  -> correct one setting; retest; document remaining differences
```

| Symptom | Possible cause | Safe response |
|---|---|---|
| Command not found | Missing package or restricted PATH | Inspect resolution and local docs; do not install automatically. |
| Wrong version | Earlier PATH entry, shell definition or cache | Inspect `type -a`, version, exact path; clear cache in lab if relevant. |
| Home-dependent file missing | HOME overridden or current directory differs | Inspect both; do not redirect HOME to unrelated files. |
| Script rejects Bash syntax | Invoked with another interpreter | Inspect invocation; defer script execution details to lesson 30. |
| Different output order | Different collation or sort options | Compare exact inputs, versions and `LC_COLLATE`/`LC_ALL`. |
| Locale warning | Locale data absent or invalid name | Inspect `locale -a`; choose verified locale for one command. |
| UTF-8 count unexpected | Wrong character locale or invalid input | Compare bytes and character map; avoid blanket C overrides. |
| Parent unchanged but file persists | Subshell isolated variables, not filesystem | Verify shared state and clean only owned artifacts. |

Linux, WSL 2, VMs and containers may expose different paths, installed locale data and launch environments. WSL can have Windows paths in its search list and host files mounted into Linux; don't modify Windows paths or use host shares for these exercises. Minimal images may omit `locale` or `sort`. BusyBox, BSD and alternative shells may differ in flags and details. `LC_ALL=C` is a portable locale selection for software honoring it, but it does not guarantee identical results across every utility version and all data formats.

Temporary configuration lasts for the selected shell/process scope. Persistent configuration can be supplied by login mechanisms, startup files, service managers, container definitions and CI runners. Which source applies depends on the launcher. Do not edit `/etc/profile`, `~/.bashrc`, `~/.profile`, `/etc/locale.conf` or account files here. Before persistent changes in later lessons, inspect the existing configuration and provenance, back up, test in an isolated context, validate new-session behavior, and prepare rollback. A fresh approved shell is the safe recovery for an accidental lab-only change.

Privacy: inspect individual settings rather than `env` or `printenv` without names. PATH and HOME may expose usernames, internal mount points or company names; locale settings can disclose regional preferences. Redact paths and identifiers in notes. Never copy a complete environment, shell history or secrets into logs. Environment values are data, not commands; don't evaluate them as shell code.

## 11. Engineering applications and trade-offs

| Engineering context | Configuration decision | Evidence required |
|---|---|---|
| Software builds / CI | Pin intended executable or trusted PATH; define per-job locale | Executable path/version, expected artifact, exit status |
| Data engineering | Use a deliberate locale for deterministic key ordering or user-facing collation | Input bytes, order contract, sample output |
| DevOps / SRE | Diagnose launcher differences before editing configuration | Sanitized environment comparison, reproducible failure |
| ML and MLOps | Keep experiment tool versions and data sorting stable | Version manifest and independent dataset checks |
| LLM and AI workloads | Preserve Unicode semantics for multilingual text; scope machine-oriented sorting | Encoding and character tests, evaluation outputs |
| Cloud/backend services | Make launcher configuration explicit; avoid relying on interactive shell preferences | Deployment configuration and service behavior (later modules) |

Reproducibility is a contract across executable version, input bytes, options, locale, environment, working directory and other dependencies. Absolute paths reduce search ambiguity but may reduce portability. A narrow PATH is easier to reason about but may omit required tools. C collation can simplify byte-oriented comparisons but may be inappropriate for language-aware processing. More configuration controls create more operational maintenance; use the smallest override that meets the requirement. None of these exercises needs a cloud account, GPU or paid infrastructure.

## 12. Independent practice

Attempt these without a complete solution, using a fresh admitted fixture and documentation from lesson 05. For each, write your prediction and required evidence before executing.

1. Draw the configuration-to-process diagram and explain which component interprets each of the four variable families.
2. Inspect two candidate commands in your lab; distinguish builtin, external and cached resolution. Redact the paths and record version evidence.
3. In a subshell, select the supplied B variant first, then A, without editing any script. Prove the original PATH is unchanged afterward.
4. On paper, classify a list containing a leading colon, a relative component, a trailing colon and an absolute but untrusted directory. Explain why an absolute path alone is insufficient.
5. From the fixture root, use an isolated HOME override and demonstrate the difference between home and working directory without changing any real profile.
6. Show that a recorded shell preference can differ from the running interpreter using an explicitly invoked child; identify what each observation actually establishes.
7. Construct a three-row locale precedence table using installed names. Test two rows if a UTF-8 locale is available; mark the unexecuted row pending if not.
8. Choose a different small ASCII dataset and predict C-locale ordering by byte value. Explain why a numeric-looking identifier may sort unexpectedly.
9. Create a synthetic UTF-8 text sample only in the fixture and compare byte count with character count under suitable installed locales. Explain why neither count alone guarantees valid human-readable text. Use only a fixed, reviewed input.
10. Design a small configuration contract for a reproducible dataset preview; include a controlled failed lookup, output verification, parent-state comparison and cleanup. Do not modify the real system environment.

Hints: use `command -v`, `type`, `pwd -P`, selective variable inspection, `locale -a` and command-local overrides. Test the result rather than just the return code. Record missing-tool cases separately. Complete solutions are intentionally withheld.

## 13. Evidence, explicit cleanup and mastery gate

### 13.1 Evidence record

| Field | Record |
|---|---|
| Lab ID and environment | Sanitized type, distro, Bash and utility versions |
| Authorization | Normal user, private lab, no host shares |
| Initial configuration | Redacted PATH structure, HOME status, shell identity, locale availability |
| Prediction | Selected command, effective category, expected bytes or state |
| Command and status | Exact safe command and immediate status |
| Observed result | Sanitized output and independent file/state checks |
| Parent state | Before/after comparison, whether shared files changed |
| Failure and recovery | Cause, isolated fix and repeated test |
| Limitations | Missing utilities/locales, untested platform, pending gates |

Distinguish documented behavior, expected examples and actual learner results. Never publish raw user paths or secret-bearing configuration. A successful exit does not prove the intended executable or complete output was produced.

### 13.2 Cleanup

Exit any experiment subshell before cleanup. From the fixture root, verify physical location, confirm `lab` is the specific directory created at admission, inspect contents with `ls -la` in each directory and compare with the expected inventory. No deletion if an unexpected entry, link or target appears. Remove only explicitly named owned files, then empty directories; no wildcard or recursive deletion. If experiment 10 was not run, omit its removal line. Any independent exercise additions require separate explicit inspection and cleanup. Do not reuse an old `lab` value after changing sessions.

```bash
# Run only after manually confirming the exact private fixture and its inventory.
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt
rm -- input/order.txt input/case-order.txt input/utf8.txt
rm -- bin-a/demo-env-tool bin-b/demo-env-tool
# If experiment 10 produced this exact owned file:
if [ -f output/ordered.txt ] && [ ! -L output/ordered.txt ]; then rm -- output/ordered.txt; fi
rmdir -- input output logs home-demo bin-a bin-b
cd -- "$HOME" && rmdir -- "$lab"
```

Stop on a failure; investigate before proceeding. An unexpected file should not be deleted just to make `rmdir` succeed. Verify the private directory is absent with `test ! -e "$lab" && test ! -L "$lab"` and capture the status. Keep only sanitized learning evidence outside the disposable fixture. Restore the approved guest snapshot only under the lab's separately authorized recovery plan if needed.

### 13.3 Progression gate

The following lesson-level criteria are a practical self-check, not a replacement for the module mastery assessment.

- Explain PATH selection and its security boundary, including empty components, without memorizing a command sequence.
- Demonstrate selected executable order, a deliberate lookup failure and parent-state preservation.
- Explain HOME versus working directory versus account information; demonstrate safe isolated navigation.
- Distinguish SHELL from the actual interpreter using separate evidence.
- Explain locale-category precedence, discover installed locales, and independently reproduce deterministic C-locale order.
- Explain the byte/character distinction and why indiscriminate C locale can be harmful. Complete live UTF-8 checks when a suitable locale exists; otherwise mark pending.
- Demonstrate the integrated workflow with expected output, failure handling and no unintended changes.
- Complete independent exercises, evidence and cleanup without unsafe commands.

If any mandatory safety or reasoning criterion fails, remediate the corresponding topic and repeat on a fresh fixture. Missing tools or environments leave applicable live competencies pending, not passed. Reading a lesson is not practical mastery.

## 14. Key takeaways and next lesson

`PATH` selects external executables within the shell's broader resolution rules; it is not a trust guarantee. `HOME` is a configuration value, not permission or current location. `SHELL` often records a preference, not the interpreter actually running. Locale settings influence locale-aware programs and must be validated against installed data and the intended processing semantics. Prefer narrow temporary overrides and evidence-based diagnosis over global changes.

Next: [22 — Bash startup files, profile, bashrc and login shells](22-bash-startup-files-profile-bashrc-and-login-shells.md). Reuse today's environment observations in [Lab 04 — Environment, PATH and shell startup diagnosis](../Labs/04-environment-path-and-shell-startup-diagnosis.md). Do not begin persistent configuration until the applicable prerequisites and safety checks are satisfied.
