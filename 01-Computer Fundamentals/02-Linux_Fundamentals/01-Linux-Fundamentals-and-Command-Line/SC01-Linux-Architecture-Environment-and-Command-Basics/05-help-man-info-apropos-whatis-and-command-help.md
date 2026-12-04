# 05 — Help, man, Info, apropos, whatis, and Command Help

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC01-Linux-Architecture-Environment-and-Command-Basics/`

## 1. Purpose and learning objectives

A professional Linux engineer does not memorize every command and option. The more important ability is to find the correct documentation, understand its meaning, predict the consequences of a command, and independently verify its behavior in the actual environment.

Documentation is part of a command's interface contract. It explains supported syntax, inputs, outputs, side effects, limitations and, where specified, exit statuses. It does not guarantee that a particular invocation is safe or accomplishes your engineering objective.

After this lesson, you should be able to:

- Select Bash `help`, `man`, GNU `info`, `apropos`, `whatis` or a documented utility-specific help option according to your question.
- Distinguish documentation for a shell builtin from documentation for an external executable, a kernel interface or a library function.
- Locate the right manual section and navigate a manual page or Info node.
- Interpret a synopsis, options, operands, defaults, exit statuses, examples and side effects.
- Diagnose missing documentation, missing indexes and implementation/version mismatches independently.
- Verify an unfamiliar option using a bounded, read-only experiment or a controlled synthetic fixture.
- Produce an accurate local reference card for `cd`, `ls` and `cp` with versions, safe options, source locations and status caveats.

The goal is independent technical reasoning, not reliance on memorized commands, internet snippets or AI-generated answers.

## 2. Prerequisites and learning method

Review the following preceding lessons:

- [01 — Linux distributions, kernel, user space and shell](01-linux-distributions-kernel-user-space-and-shell.md): shell versus external programs and system calls.
- [02 — Linux lab setup](02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md): authorized normal-user workspace, standard synthetic fixture, cleanup and evidence.
- [03 — Terminal, shell, console and TTY](03-terminal-shell-console-and-tty.md): interactive terminal sessions and prompts.
- [04 — Command syntax, options, arguments and exit status](04-command-syntax-options-arguments-and-exit-status.md): argument boundaries, option values, statuses and actual state.

If you cannot distinguish a command option from an operand or capture `$?` immediately, revise lesson 04 first. Detailed command resolution is taught in lesson 13; only the minimum necessary to select documentation is introduced here.

### 2.1 Environment and safety

Use the admitted Linux environment from lesson 02. For practical experiments create a fresh copy of the standard fixture in your authorized Linux home. The fixture contains `input/sample.txt` (three lines: alpha, beta, gamma), `input/with space.txt`, `input/-note.txt`, `input/.hidden`, and empty `output/` and `logs/` directories. Ensure `input/missing.txt` does not exist. Verify the physical location, ownership and absence of unexpected files or links before continuing. Do not use host-mounted or personal directories.

Run examples one at a time in an ordinary, dedicated Bash shell with trusted startup configuration and `errexit` disabled (intentional nonzero statuses are part of this lesson). Check `set -o` if unsure; use the clean-session guidance in lessons 02–04 rather than changing a production shell. Do not run an unknown program simply to find out whether it supports a help flag. A help request invokes the program, and an arbitrary executable may ignore the flag or have side effects. Consult trusted documentation first for unfamiliar utilities.

No administrator rights, package installation, database rebuilding, network access from the lab, cloud service or GPU is required. A missing tool or documentation file is a legitimate observation, not permission to install it. Browser-based official documentation is an acceptable study fallback, but does not establish live terminal navigation mastery.

All outputs below are **expected or illustrative**, not a record of your own execution. Text, paths, locale and software versions may differ. Do not type prompt symbols or expected output as commands.

### 2.2 The learning loop

```text
Engineering question
        |
        v
Identify command and implementation
        |
        v
Find the right version of the documentation
        |
        v
Read syntax, semantics, side effects and status contract
        |
        v
Predict result -> run a minimal authorized experiment
        |
        v
Compare output, status and actual state -> record evidence
        |
        +--> discrepancy? Recheck assumptions and documentation
```

Do not skip from the search result to execution. A manual may describe a dangerous option; the fact that it is documented does not authorize you to use it.

## 3. The Linux documentation ecosystem

### 3.1 Which tool answers which question?

| Question | Tool or source | What it normally provides |
|---|---|---|
| How does Bash's `cd` builtin work? | `help cd` | Help embedded in the running Bash implementation |
| What options does trusted GNU `ls` accept? | `ls --help` | Utility-provided usage and option summary |
| What is the complete interface of `ls`? | `man 1 ls` | Local reference page, if installed |
| How do related Coreutils operations work together? | `info coreutils` | Structured, linked manual, if installed |
| I know the task, not the command name. | `apropos directory` | Indexed matching names and descriptions |
| I know the name and need a short description. | `whatis ls` | One-line indexed descriptions, including section |
| Local documentation is missing or inconsistent. | Official implementation or distribution documentation | Version-matched fallback where available |

`man`, `info`, `apropos` and `whatis` are programs; their presence does not guarantee that every manual or index is installed. Bash help is part of Bash itself. GNU Info is both a documentation format and the name of a reader. These systems overlap but are not interchangeable.

### 3.2 Determine which implementation you are using

Names are not unique interfaces. Bash may implement a command internally while a separate executable with the same name also exists. A distribution may ship GNU Coreutils, BusyBox or other implementations. An alias or function can alter the behavior of an apparently familiar command. You will study the complete resolution mechanism in lesson 13.

In the admitted Bash session, use the following inspection recipe:

```bash
bash --version
printf 'Running Bash: %s\n' "$BASH_VERSION"
type cd
type -a printf
type -a ls
command -v ls
```

`bash --version` reports the Bash selected by that invocation, not necessarily the current running shell. `$BASH_VERSION` identifies the running Bash. `type` describes how Bash interprets a command name; `-a` lists available interpretations. `command -v` reports the shell's resolution, which may be a builtin, alias, function or executable path. It is not proof of software provenance.

Expected: `cd` is a Bash builtin in a clean session, `printf` is normally a builtin and may also have an external executable, and `ls` is generally an external command. If an alias or function intercepts one of these names, stop and return to the trusted clean lab shell. Do not guess at paths or execute unknown alternatives.

After confirming the GNU tools are the expected trusted executables, inspect their versions:

```bash
ls --version
cp --version
```

Version flags are not universal. These invocations are appropriate for verified GNU Coreutils. Record the actual local version rather than copying a version from an online manual.

## 4. Bash built-in documentation: `help`

### 4.1 How it works

A shell builtin is implemented by the shell. Bash's `help` command retrieves help topics compiled into or provided by Bash itself; it does not need a man page database or an internet connection. Its topics also include certain shell-language constructs.

The syntax is approximately:

```text
help [-dms] [pattern]
```

The square brackets describe optional elements; do not type the brackets. The options are Bash-specific.

| Invocation | Use |
|---|---|
| `help` | Browse the available topics |
| `help help` | Inspect the help command itself |
| `help cd` | Read the full topic for `cd` |
| `help -d cd` | Get a compact description |
| `help -s cd` | Get a short syntax summary |
| `help -m cd` | Display the topic in a manual-page-like layout |
| `help 'read*'` | Ask Bash help to match the quoted topic pattern |

A quoted pattern prevents filename expansion by the calling shell before the pattern reaches `help`. Pattern matching is explained fully in lesson 14. `help` is not a general utility documentation search engine.

### 4.2 Guided investigation: `cd`

```bash
help cd
help -s cd
help -d cd
help -m cd
```

A Bash release may show a synopsis resembling `cd [-L|[-P [-e]] [-@]] [dir]`. Treat the displayed syntax as version-specific. Here `dir` represents a directory operand, the entire bracketed operand is optional, and the vertical bar denotes alternatives rather than a shell pipe to be entered. Find the meaning of `-P` and the conditions under which `cd` reports failure. It is enough here to understand that `-P` requests physical path handling; navigation and links are covered in lessons 07–12.

**Important:** `help cd` displays information about `cd`; it does not change your working directory. A directory change occurs only when you invoke `cd` itself with suitable arguments.

### 4.3 A controlled negative lookup

```bash
help __linux_cli_no_such_builtin__
printf 'help lookup status=%s\n' "$?"
```

Expected: no matching topic, a diagnostic, and nonzero status (normally 1 in Bash). The status belongs to the documentation lookup, not to an attempted execution of a nonexistent utility. If Bash suggests alternate documentation tools, those suggestions are not proof that those tools are installed.

Try `help printf` to discover Bash's built-in formatting interface. If you need an external `printf`, inspect documentation for that implementation separately. Do not generalize Bash's builtin documentation to all programs of the same name.

## 5. Utility-specific help options

### 5.1 `--help`, `--version` and application-defined flags

GNU Coreutils generally recognizes `--help` and `--version`; use each as a standalone option for a trusted, known utility. Some programs require those options to stand alone, and non-GNU programs may use different conventions. A subcommand may have its own help syntax. Never assume that `-h` means help: GNU `ls -h` changes size formatting in applicable listing modes, and many other utilities use `-h` differently.

```bash
ls --help
cp --help
```

The help output may include usage forms, short/long option pairs, default behavior and a documentation pointer. It is usually shorter than the full manual. The installed utility supplies this text, so it is a useful starting point for the version you are actually invoking. Successful help output establishes that the help request worked; it does not validate a subsequent operation.

### 5.2 Worked example: interpreting a size-formatting option

Suppose you want a detailed listing of the authorized synthetic input directory and human-readable file sizes. Read the local `ls --help` descriptions for `-l` and `-h` and confirm they apply to GNU `ls`.

```bash
ls -l -- input/sample.txt
ls -lh -- input/sample.txt
```

Expected: both list metadata for the same synthetic file; `-h` requests human-readable units in the long listing. A tiny file may show the same number in both outputs. Do not create a huge file simply to see a unit suffix. `--` ends option parsing for this utility; the operand is the path.

This demonstrates a documented option in a minimal, non-destructive context. It also demonstrates why reading a help flag convention from a different program can lead to wrong assumptions.

## 6. Linux manual pages: `man`

### 6.1 Manual pages and section selection

`man` finds and displays installed reference pages. In a typical man-db installation it searches configured manual directories and section order, formats the page as necessary, then displays it using an appropriate pager. Local pages may be compressed files, and installations may provide cached formatted pages. The reader and formatter configuration can vary.

```text
man [options] [section] page
```

Common Linux manual sections:

| Section | Subject | Example |
|---|---|---|
| 1 | User commands and executables | `ls(1)` |
| 2 | System call interfaces | `open(2)` |
| 3 | Library functions | `printf(3)` |
| 4 | Special files and devices | `null(4)` |
| 5 | File formats and conventions | `os-release(5)` |
| 6 | Games and related programs | Section 6 pages, if installed |
| 7 | Overviews, conventions and miscellaneous topics | `man-pages(7)` |
| 8 | System administration commands | `mount(8)`; verify the actual section |
| 9 | Kernel routines, where supplied | Kernel development documentation |

Not every distribution supplies every section or example; section 9 is not usually present in ordinary user documentation. Names and subsection conventions may vary. `ls(1)` is a documentation identifier, not shell syntax. To open that page, type `man 1 ls`.

Two pages can share a name. For example, `printf(1)` describes an executable's command-line interface, whereas `printf(3)` concerns a C library function. Bash's `help printf` describes a different interface again. Do not copy C function syntax into Bash.

### 6.2 Guided page lookup and navigation

First check availability (these checks do not launch the named tools):

```bash
command -v man
command -v info
command -v apropos
command -v whatis
```

A nonzero status or no output indicates a lookup problem in the current shell; it does not establish that no package or file exists anywhere on the system. If `man` is available and trusted, try the following separately, quitting each page before continuing:

```bash
man 1 ls
man 1 cp
man 1 bash
man 3 printf
```

If the requested page is missing, record it and continue using the fallback guidance below. Do not install a package merely to open an example page.

When `man` uses the usual `less` pager, these are common controls. They are keys pressed **inside the pager**, not Bash commands.

| Key | Action |
|---|---|
| Space | Next screen |
| `b` | Previous screen |
| Up/Down arrows | Scroll by a line |
| `/OPTIONS` then Enter | Search forward for OPTIONS |
| `n` / `N` | Repeat the search in the same/opposite direction |
| `g` / `G` | Beginning/end |
| `q` | Quit pager and return to the shell |

If a different pager is configured, use its own controls. If the page was printed directly, there may be nothing to quit; you are already at the shell prompt. Do not type `q` into the shell by mistake. Avoid pager shell escapes, editing features or executing examples from inside a pager. Only open trusted installed documentation or official browser documentation.

### 6.3 Useful lookup options (man-db)

| Invocation | Meaning |
|---|---|
| `man ls` | Display the first matching page using configured section order |
| `man 1 ls` | Restrict the lookup to section 1 |
| `man -w 1 ls` | Locate the source page without displaying it |
| `man -f ls` | Invoke whatis-style short description lookup |
| `man -k directory` | Invoke apropos-style keyword lookup |
| `man 1 man` | Read the installed reader's own interface |

These examples target man-db; other implementations may have different options or status conventions. `man -w` identifies a documentation file, not the executable itself. A page path may also disclose system layout, so sanitize evidence.

When the page reader and relevant manuals are available, try:

```bash
man --version
man -w 1 ls
printf 'manual lookup status=%s\n' "$?"
```

Expected: a version, a page location, and status zero for a successful lookup. On man-db, a missing requested page generally returns 16; other failures have other statuses. A version mismatch or missing page calls for investigation, not a forced repair.

## 7. Reading and interpreting documentation

### 7.1 The usual page structure

| Heading | What to extract |
|---|---|
| NAME | Utility name and short purpose |
| SYNOPSIS | Legal invocation forms; required and optional arguments |
| DESCRIPTION | Semantics, defaults and general behavior |
| OPTIONS | Supported flags, values and interactions |
| EXIT STATUS | Meaning of the utility's success/failure codes, if documented |
| RETURN VALUE / ERRORS | Common in system/library interface pages; not necessarily process statuses |
| ENVIRONMENT / FILES | Configuration, environment and affected files |
| EXAMPLES | Representative usage, not a complete specification |
| NOTES / BUGS / STANDARDS | Limitations, differences and known issues |
| SEE ALSO | Related interfaces and deeper documentation |

Not every page includes every heading. If no dedicated status section exists, search the description and official detailed manual. Do not invent status codes or infer guarantees from silence.

### 7.2 Synopsis conventions

| Notation in documentation | Interpretation |
|---|---|
| `[OPTION]` | Optional element |
| `FILE...` | One or more FILE operands when the group is required |
| `[FILE]...` | Zero or more FILE operands |
| `SOURCE DEST` | Two required operands in this form |
| `A\|B` | Alternatives, depending on the documentation convention |
| Uppercase `FILE` or italicized name | Usually a placeholder to replace with an actual value |

Example: a GNU `ls` synopsis may be represented as `ls [OPTION]... [FILE]...`. The utility can accept options and zero or more file/directory operands; with no operand it uses the current directory. You do not enter `[OPTION]` literally. Do not assume these notation conventions mean that every option combination is valid.

A GNU `cp` manual has separate forms for copying one source to a destination and multiple sources to a directory. `DEST` is not always a new file: if it is an existing directory, copy behavior changes. Review the relevant form and target semantics before any file modification. Lesson 10 teaches the file-operation mechanisms in depth.

### 7.3 A status contract is command-specific

For GNU `ls`, the documented categories distinguish success (0), minor problems (1), and more serious problems (2). A missing explicitly supplied operand normally produces 2. Other implementations may differ. Do not interpret every utility's status 2 as the same problem.

Before executing, identify the difference between the status of the documentation reader and the status of the utility being documented. The following guided experiments use the standard synthetic fixture:

```bash
ls -l -- input/sample.txt
printf 'listing status=%s\n' "$?"
ls -l -- input/missing.txt
printf 'missing operand status=%s\n' "$?"
```

Expected: a listing and 0 for the existing file; a diagnostic and 2 for the nonexistent operand on GNU `ls`. If the missing file unexpectedly exists, stop and create a fresh fixture. Capture `$?` immediately; another command replaces the previous status. A zero status from `man 1 ls` merely means the manual request succeeded, not that `ls` ran successfully.

## 8. GNU Info documentation

### 8.1 Structure and internal navigation

GNU Info presents documentation as linked nodes. A node is a named unit of documentation, often corresponding to a section or subsection of a manual. Menus and cross-references connect nodes; some also link to other manuals. This is useful for subjects that benefit from a tutorial plus a reference, rather than an isolated manual page.

```text
Info directory (available manuals)
    |
    +--> Coreutils manual / top node
           |
           +--> File listing concepts
           |       +--> ls invocation
           |
           +--> Copying concepts
                   +--> cp invocation
```

This is a conceptual navigation diagram, not an exact reproduction of a particular version's menu structure. The installed Info reader uses installed manuals and search paths; the reader can exist without the desired document.

If GNU Info is available, inspect its own interface:

```bash
info --version
info --help
```

Then, in an interactive terminal, try these individually if the corresponding manual is installed:

```bash
info
info coreutils
info '(coreutils) ls invocation'
info info-stnd
```

Quit each session before entering another command. The quoted argument in the third invocation identifies a named node in the Coreutils manual. Quoting keeps parentheses and spaces together as one shell argument. Node names and availability depend on the documentation version. GNU Info can also use menu-item arguments or `-n` to select nodes. See its local help for the exact supported syntax.

### 8.2 Common standalone GNU Info keys

| Key | Action |
|---|---|
| Space / Backspace | Scroll forward/backward |
| `n` / `p` | Next/previous node according to links |
| `u` | Move to the parent (Up) node |
| `l` (lowercase L) | Return to the previously visited node |
| `m` | Select a menu item by name, then Enter |
| Tab | Move to a menu item or cross-reference |
| Enter | Follow the selected item/link |
| `s` | Search for text |
| `H` | Show a key-binding summary in standalone Info |
| `q` | Quit Info |

Bindings may be customized. Check local help if a key behaves differently. Note that `n` in Info follows a node link; in a typical `less` search it repeats a search instead. Do not confuse the reader's keys with shell commands.

**Guided task:** Open `info coreutils`, locate the file-listing topic, visit a node about `ls`, return to the previous node, and quit. If a menu is absent, record the documented-only portion and use an official HTML manual instead. To verify the exact installed version's manual search path when needed, consult `info --help` for `-w` / `--where`.

## 9. Discovering documentation: `apropos` and `whatis`

### 9.1 Search by task using `apropos`

When you know what you want to do but not the utility's name, use a descriptive keyword. On man-db, `apropos` searches indexed manual-page names and short descriptions, normally using regular-expression matching. It does not search the full body of every manual by default, and it is not a package manager or an executable search tool.

If available, try:

```bash
apropos directory
apropos -s 1 directory
man -k directory
```

Expected: candidate page names, section numbers and descriptions. Exact results depend on local documentation, language and index. The second example restricts the lookup to user-command pages in man-db. Search results are candidates, not instructions. A result might describe a utility that deletes a directory; read its full documentation and safety implications without executing it.

Use simple keywords for now. Quote patterns containing shell metacharacters so that the search tool receives the intended text. Advanced regular expressions belong to `03-Linux-Text-and-Data-Processing/`.

### 9.2 Search by name using `whatis`

When you already know the name and need a brief identification, use `whatis`. In man-db it searches indexed manual-page names (exact name matching by default, with pattern options available) and shows short descriptions.

```bash
whatis ls
whatis -s 1 printf
man -f ls
```

An illustrative result has the shape:

```text
ls (1) - list directory contents
```

A name can match multiple sections. `whatis` does not tell you which implementation Bash will execute. Follow the appropriate result with `man 1 ls` or the correct implementation-specific documentation.

### 9.3 Index architecture and failure interpretation

```text
Installed manual pages -> index of page names and descriptions
                                    |
                +-------------------+------------------+
                |                                      |
             apropos                                 whatis
        search by concept                         lookup by name
```

The man-db database is generated or refreshed by maintenance mechanisms such as `mandb`. You do not need to rebuild it for this lesson. An incomplete, stale or missing index can produce no results even when an executable or its manual page exists. `man -w 1 ls` and `command -v ls` answer different questions and may succeed independently of the index.

If both index tools are present, try these deliberately unmatched lookups:

```bash
apropos __linux_cli_no_such_topic__
printf 'apropos status=%s\n' "$?"
whatis __linux_cli_no_such_topic__
printf 'whatis status=%s\n' "$?"
```

Expected on man-db: no matching entries and status 16 for a no-match search; malformed invocation and index/system failures can have other statuses. Treat the exact result as implementation-specific. Do not interpret an empty search as proof that the requested functionality does not exist. If a tool itself is missing, skip its invocation rather than treating Bash's command-not-found status as the search tool's own status.

## 10. Guided integration: independently verify a command

### 10.1 Problem: inspect the input directory including hidden names

You are preparing a synthetic dataset directory for an engineering workflow. You need to inspect all entries, including names beginning with a dot, without changing any data.

1. Confirm the environment is the authorized fixture and the `ls` implementation is trusted.
2. Read `ls --help`, then find the complete local `man 1 ls` or Info entry where available.
3. Compare the meanings of `-a` and `-A`. GNU `-a` includes dot-prefixed entries including the implied `.` and `..`; `-A` omits those two implied names while still including other hidden entries.
4. Predict which names will be present before running the examples.
5. Execute the two read-only commands and compare their actual output.

```bash
ls -1a -- input
printf 'all status=%s\n' "$?"
ls -1A -- input
printf 'almost-all status=%s\n' "$?"
```

Expected: both list `.hidden`, `-note.txt`, `sample.txt` and `with space.txt`; the first also includes `.` and `..`. The order and quotation/display style may vary. GNU `-1` uses one entry per line; this is human inspection, not a safe parser for arbitrary filenames. These commands should return zero for the readable fixture. Read-only listings should not create, delete, rename or overwrite fixture files; filesystem access metadata may vary.

If output differs, inspect the command implementation, current directory, fixture contents and options. Do not change the files to force the expected answer.

### 10.2 Build a reference card: `cd`, `ls`, `cp`

Prepare your own three-entry command-reference card. The example below shows how to document **one** command. Use your actual observations rather than copying illustrative fields.

| Field | Example for `ls` |
|---|---|
| Implementation and version | GNU Coreutils; record actual `ls --version` value |
| Local or official source | `ls --help`; `man 1 ls` or matching official manual |
| Purpose | Inspect entries and their metadata |
| One safe option | `-l` for long format on authorized files |
| Expected status and caveat | 0 for success; serious errors may return 2 on GNU; correct listing still needs independent review |
| Safety class | Inspection (read-only intent); avoid sensitive paths or excessive output |
| Evidence | Actual status and sanitized output for a synthetic fixture |

For `cd`, use Bash's version, `help cd`, and a safe option/behavior verified in the lab. `cd` changes the current shell's working directory; successful navigation is not proof of arrival at the intended physical path. If you test it, use a new nested Bash or subshell and verify the path using `pwd -P`; do not navigate outside the authorized fixture. Detailed navigation follows in lesson 07.

For `cp`, inspect `cp --help` and the exact matching manual. Identify an option that reduces overwrite risk and its limitations; document the status caveat, including whether a skip can count as success in that implementation. **This is a documentation-only investigation of `cp`: do not execute a copy or overwrite exercise until lesson 10.** Mark that evidence documented rather than live. A prompt is not authorization, and protective flags do not replace destination checks. Include the source location and version for every entry. Do not create an additional curriculum file for the card; record it in your private notes or learning evidence.

## 11. Compatibility, missing documentation and troubleshooting

### 11.1 Local versus online sources

Prefer the trusted local documentation for the actual implementation and version. A current online manual may describe options not present on an older Ubuntu or Debian release. An installed manual can also be stale or shipped independently of the executable, so cross-check the local utility's version/help and distribution package documentation where possible. For a builtin, prefer Bash's local `help` and the matching Bash manual.

Use these functional documentation entry points when local pages are missing:

- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
- [GNU Texinfo standalone Info manual](https://www.gnu.org/software/texinfo/manual/info-stnd/)
- [Linux manual pages](https://man7.org/linux/man-pages/)
- [Ubuntu manual pages](https://manpages.ubuntu.com/) and [Debian manual pages](https://manpages.debian.org/)

Select the correct release/package/version when available. If exact version documentation cannot be obtained, label the limitation and do not present a newer option as supported. These links are for operational documentation access, not a research bibliography. Do not download or execute scripts merely because a documentation page links to them.

### 11.2 Environment differences

| Environment | Possible limitation | Appropriate response |
|---|---|---|
| Native Ubuntu/Debian or Ubuntu VM | Reader installed but pages or indexes missing | Read local help and matching distribution documentation; record pending checks |
| WSL 2 | Distribution image may omit packages and manual data | Same Linux lookup principles; avoid inspecting host mounts; follow lesson 02 |
| Minimal container | No man-db, no pager, no manuals, possibly no Bash or TTY | Use the present shell's documented interface or trusted browser manuals; live checks pending |
| BusyBox/other utility suite | Different flags and exit conventions | Identify implementation first; never assume GNU parity |
| CI/noninteractive execution | No interactive pager or terminal | Read local `--help`, versioned HTML docs or man-db `-w` if supported; use interactive lab for navigation practice |

Do not install optional tools, rebuild global indexes, change `MANPATH`, `PAGER`, `INFOPATH` or startup files to complete this lesson. If the approved lab owner later authorizes package setup, follow lesson 02 and the distribution's package guidance. Keep any live mastery requirement pending until the appropriate tool and documentation are available.

### 11.3 Diagnose by layer

| Symptom | Likely question | First safe action |
|---|---|---|
| `help` not found | Are you actually running Bash? | Check the current shell as in lessons 01–03 |
| `help` has no matching topic | Is this an external program or wrong topic? | Inspect `type` and use the appropriate reader |
| `man` command not found | Is the reader available in this environment? | `command -v man`; use matching official HTML documentation |
| `man` reports no entry | Is the section or local page missing? | Verify section and use `man -w` if available |
| `apropos`/`whatis` no match | Is the indexed name/description present? | Compare direct page lookup and command resolution |
| `info` has no menu item | Is the particular Info manual installed? | Check reader version/help; use official HTML manual |
| Help flag rejected | Is the option supported by this implementation? | Stop and verify version/official documentation |
| Page seems stuck | Am I in a pager or at the shell? | Use reader-specific quit key if in the pager |
| Documented option differs from output | Version, alias/function, locale or actual inputs? | Verify identity and reproduce with synthetic inputs |

Do not escalate privileges as a troubleshooting shortcut. A documentation lookup is normally informational; even an informational command can reveal sensitive filenames or run configured programs, so stay within the approved lab and use trusted reader configuration.

## 12. Real-world engineering applications and trade-offs

- **Software engineering:** verify compiler, interpreter and test-runner flags before adding them to a repository's build steps.
- **Data engineering:** validate filesystem and text utility options before creating dataset-processing pipelines; avoid mistaking human-readable output for a stable machine-readable format.
- **DevOps/SRE/platform engineering:** diagnose differences between local terminals and minimal CI images, and verify an unfamiliar tool before adopting it in automation or incident response.
- **ML/MLOps/AI infrastructure:** identify the installed runtime's supported options and defaults before configuring a training or inference job. Documentation verification reduces failed runs and unnecessary compute expense.
- **Backend/distributed systems and agentic AI:** treat suggested commands as proposals requiring independent verification. A plausible command produced by an agent is not an authorization or a functional test.

| Choice | Benefit | Limitation |
|---|---|---|
| Builtin or utility help | Fast and locally relevant | Often abbreviated; not a comprehensive explanation |
| Local manual page | Detailed reference, offline | May be missing, stale or differently packaged |
| Info manual | Rich linked explanations | Reader and matching manual both needed |
| Indexed search | Efficient discovery | Depends on available metadata/index, not full content |
| Official online manual | Useful for missing documentation and context | Network access, version drift and source validation |
| Bounded local test | Evidence of actual behavior | Only verifies tested inputs, version and environment |

Use documentation and execution evidence together. Neither replaces the other. A short version-aware reference card saves time, but it should not become a permanent substitute for checking the interface when the environment changes.

## 13. Independent exercises (no supplied solutions)

Attempt these after the guided investigations. Use a fresh synthetic fixture and the documentation tools; avoid AI-generated command answers until you have made your own attempt.

1. Locate the appropriate help for Bash `pwd`. Find an option affecting physical versus logical paths; explain the documented difference and record the exact source. Do not alter the fixture's links or navigate outside it.
2. Find a documented GNU `ls` option that sorts the authorized synthetic entries by modification time. Predict how equal timestamps affect your ability to verify an ordering, run a read-only test, and capture the status. Explain why equal timestamps may require a more discriminating fixture later.
3. Using `apropos` and `whatis` where available, discover a utility associated with empty directories and locate the appropriate manual section. Read its safety constraints without invoking any removal operation.
4. Compare the documentation for `printf` as a Bash builtin, an executable and a C library interface. Explain why the three interfaces must not be treated as identical. If a page is absent, use a matching official source and record the limitation.
5. Investigate a missing manual/index result and a missing executable lookup as separate problems. Provide a diagnosis that does not require installing a package or modifying system configuration.
6. Complete the three-entry reference card described in section 10.2. For every option explain why you consider it safe in the specified context, what could still go wrong, and how you would verify the intended state.
7. In an installed Info manual, locate a node using a menu or link, visit a second node, return, and quit. Record the key sequence. If unavailable, perform the equivalent conceptual navigation in a browser and mark terminal mastery pending.

For each task, state your prediction, chosen source, exact command or navigation sequence, status where relevant, actual output/state, and interpretation. If blocked, identify the missing capability and provide a targeted remediation plan. Do not invent evidence or substitute someone else's terminal output for yours.

## 14. Evidence, cleanup and mastery gate

### 14.1 Evidence record

| Field | What to record |
|---|---|
| Environment | Sanitized distro, Bash version, utility implementation/version and reader availability |
| Question | What you needed to learn or verify |
| Documentation | Reader, topic/section/node, version and relevant source location |
| Prediction | Arguments, behavior, expected result and status |
| Execution | Actual command or key sequence; immediate status if relevant |
| Result | Sanitized output, actual resulting state, discrepancies |
| Classification | Documented, illustrative, simulated, observed in your lab, or pending |
| Safety | Authorized scope, read/write intent and any limitations |
| Follow-up | Remediation and independent re-test if needed |

Do not publish your actual username, hostname, physical home path, shell history, complete environment or sensitive files. Record only what is needed to demonstrate the task. The documentation examples do not require writing outside the fixture or changing system configuration.

At the end, quit any open pager/Info session, close only the dedicated child shell if used, and verify your fixture is intact. If you created the fixture for this lesson only, follow lesson 02's explicit-file cleanup procedure after inspecting the contents, or revert your authorized disposable VM. Preserve sanitized evidence separately; do not delete anything unexpected or use recursive deletion. If a command unexpectedly changes state, stop and use the approved recovery plan.

### 14.2 Mastery criteria

These are proposed lesson-level checks derived from the roadmap, not a new module-wide numerical grading scheme.

| Competency | Evidence required |
|---|---|
| Choose documentation independently | Correctly select a mechanism for each of builtin, known external command, unknown task, known name and detailed linked manual |
| Interpret documentation | Explain section numbers, synopsis notation, option values/defaults and status caveat from a real page |
| Navigate documentation | Demonstrate page search and quit in a manual pager; node navigation and quit in GNU Info |
| Verify a command | Predict and observe a successful read-only listing and an intentional missing-operand failure; distinguish reader status from command status |
| Recognize source mismatch | Explain implementation/version mismatch and missing-index versus missing-command evidence |
| Document reusable knowledge | Complete all three reference-card entries with sources, versions, options and status caveats; label `cp` documentation-only |
| Safe independent execution | No unauthorized writes, elevation, index changes or sensitive-data disclosure; verify fixture integrity |

Mark each criterion **demonstrated**, **needs remediation** or **pending**. Missing tools may be handled with official documentation for conceptual study, but live navigation remains pending. Before claiming mastery, repeat the task independently on different synthetic inputs and explain the result without a supplied solution. Do not equate reading this file or seeing a successful help invocation with practical proficiency. Resolve safety and prerequisite gaps before further live work. Use [Lab 01](../Labs/01-terminal-navigation-and-help-scavenger-hunt.md) after the relevant navigation lessons to reinforce these abilities.

## 15. Key takeaways and next lesson

- Identify the exact shell or executable before selecting documentation.
- Bash `help` explains Bash topics; `man` offers reference pages; GNU Info offers linked manuals; `apropos` discovers topics; `whatis` identifies known names; utility help is implementation-specific.
- Read the entire relevant contract, especially defaults, affected state, operand meaning and exit statuses.
- Missing documentation is not proof of a missing executable. Successful documentation retrieval is not proof of successful task execution.
- Prefer version-matched documentation, small authorized experiments and independent evidence over memorization or blind copying.

Next: [06 — whoami, id, hostname, uname and os-release](06-whoami-id-hostname-uname-and-os-release.md). You will apply documentation-based reasoning to inventory the execution environment, distinguish kernel, distribution, architecture and identity, and redact system identifiers safely.
