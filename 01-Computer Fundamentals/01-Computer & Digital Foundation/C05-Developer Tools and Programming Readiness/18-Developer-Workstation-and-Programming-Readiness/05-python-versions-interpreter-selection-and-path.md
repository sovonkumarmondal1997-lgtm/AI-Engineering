# Lesson 05 — Python Versions, Interpreter Selection and PATH

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**File:** `05-python-versions-interpreter-selection-and-path.md`

## 1. Orientation, learning objectives and prerequisites

In Lesson 04 you learned how to obtain Python from an authorized source, verify a runtime and protect system-managed installations. This lesson addresses a different question: **when you ask your computer to run Python, which Python actually runs?** You may have several valid installations, and the one selected by VS Code can differ from the one selected by a terminal. The command can succeed, and the version can look correct, while the wrong environment is used.

Imagine that a data engineer opens a Python project in VS Code. The editor recognizes a library, but a terminal command reports that the library is missing. Installing another copy of Python or repeatedly installing the library may make the problem worse. First establish which interpreter and environment each operation uses.

This is a developer tooling lesson, not a Python syntax lesson. All Python inspection statements are supplied. No new runtime, package, cloud account, paid tool, administrator privilege or GPU is required. Creating and activating a virtual environment is the subject of Lesson 06; you will revisit the identity checks there.

### 1.1 What you will be able to do

- Interpret Python major, minor and patch versions and distinguish release identity from environment identity.
- Explain what environment variables are, how processes inherit them, and the purpose of `PATH`.
- Describe how Bash/zsh and Windows PowerShell discover commands, including aliases, functions, launchers and executable files.
- Distinguish a command name, its resolved entry point, and the interpreter that ultimately executes code.
- Use shell discovery and Python's `sys.executable` and `sys.version` to inspect an approved interpreter.
- Explain why `PATH`, `PYTHONPATH` and `sys.path` are not interchangeable.
- Identify how VS Code chooses a Python interpreter and why opening a terminal does not always guarantee the same selection.
- Compare the interpreter's package-tool identity using `python -m pip --version` without installing anything.
- Reconcile editor and terminal selections using scoped changes and explicit executable paths.
- Investigate a version or import mismatch safely and record what was observed, inferred or remains pending.

### 1.2 Prerequisite recall

| Earlier learning | Required knowledge |
|---|---|
| Module 08 — Operating Systems and Process Management | A process is a running instance of a program; it has an execution context. |
| Module 10 — filesystem concepts | Absolute and relative paths, directories and executable files. |
| Module 11 — Terminal, Shell and Linux Fundamentals | Shell commands, quoting, environment variables, working directory and exit status. |
| Module 12 — program/runtime foundations | Source code, runtime and library roles. |
| Module 14 — security, privacy and reliability | Trusted software, authorized activity and least privilege. |
| Module 18 Lessons 01–04 | Editor versus terminal, workspace root, trusted extensions, approved Python installation and executable verification. |

Before starting, explain why the terminal is not Python, how a relative path differs from an absolute path, and why an installed Python need not be the interpreter used by the editor. If Lesson 04's interpreter verification remains pending, complete the conceptual examples here and mark the live execution tasks pending; do not bypass installation policy.

### 1.3 Learning progression

Start with a version check. Next identify the shell's command entry point and runtime executable. Trace the environment and command search mechanism. Separate executable lookup from module lookup. Finally choose an approved interpreter in the editor and measure what a new terminal and an editor-run program actually use. Independent practice and mastery assessment follow.

## 2. Fundamental concepts — version, executable and environment identity

### 2.1 One language, multiple runtimes and installations

Python is a programming language. CPython is a widely used implementation that executes Python programs. An installation makes an implementation and associated runtime files available on a device. A Python environment is a context in which an interpreter runs with a particular set of libraries and configuration. An installation may serve as the base for more than one virtual environment.

The same device might contain an OS-managed CPython, an additional approved developer installation and several project-local environments. These do not necessarily represent different language versions. Multiple environments can use the same base interpreter release.

```text
Authorized computer
├── OS-managed Python (may be required by OS tools)
├── Developer Python installation (approved)
└── Learning projects
    ├── Project A
    │   └── Project-specific Python environment
    └── Project B
        └── Project-specific Python environment
```

This is an illustrative logical tree, not a required installation layout. A virtual environment can use a link or copy of a base interpreter and commonly shares its standard library; it is not necessarily a completely independent installation. Lesson 06 covers how this arrangement works.

### 2.2 Reading version numbers

Consider the illustrative version `3.13.5`:

| Part | Value | Meaning |
|---|---:|---|
| Major | 3 | Language release family |
| Minor | 13 | Feature-release series |
| Patch (micro) | 5 | Maintenance release within that series |

A release can also have a prerelease label (such as `a`, `b`, or `rc`) and a build can have additional identification. Do not compare versions alphabetically as ordinary text: `3.10` is a later minor release than `3.9`. A supported release compatible with the project's dependencies is preferable to an arbitrary latest or oldest release. Check the actual project requirements and publisher support before selecting a version. Do not treat this example as a recommendation to install Python 3.13.5.

A hypothetical project requiring Python `>=3.11,<3.14` permits versions in the 3.11, 3.12 and 3.13 series, subject to its other constraints. A 3.14 release does not satisfy that illustrative range. Version requirement syntax and dependency resolution are revisited in Lessons 07–08; no configuration file is required here.

### 2.3 Four layers of identity

| Layer | Example (illustrative) | Question answered |
|---|---|---|
| Command token | `python3` | What did the user type? |
| Resolved command entry | `/usr/local/bin/python3` | What does this shell resolve the command name to? |
| Executing interpreter | `/opt/approved-python/bin/python3.13` | What executable does the running Python report? |
| Runtime/environment context | CPython 3.13.5, associated library locations | Which release and environment are actually in use? |

The first two layers can be separated by an alias, function or command wrapper. The second and third can differ when a launcher or symbolic link is involved. Exact paths depend on installation and OS; even a reported path is not proof of provenance. Inspect all relevant layers and use Lesson 04's trust checks for unfamiliar files.

### 2.4 Same version, different environment

Suppose two authorized projects report the same version:

| Observation | Project A | Project B |
|---|---|---|
| Python version | 3.13.5 | 3.13.5 |
| Executable (illustrative Unix paths) | `/learn/a/.venv/bin/python` | `/learn/b/.venv/bin/python` |
| Project-specific packages | A's packages | B's packages |

The version strings match, but the environment locations and package inventories can differ. A version check alone cannot establish which environment a program used. Conversely, two path strings can refer to the same underlying binary through symbolic links. Do not resolve a virtual-environment executable to its base binary and then invoke that base path as a substitute: the original invocation location is important to normal virtual-environment behavior.

**Checkpoint:** If two environments share Python 3.13.5, must they share every third-party package? No. Each environment may expose a different collection of packages. Confirm the actual environment and package location.

## 3. Environment variables, PATH and process inheritance

### 3.1 Environment variables

An environment variable is a named value made available in a process's environment. Programs can read these values to decide how to behave. Common examples include a home-directory location, locale preferences and executable search directories. Some environment variables may contain sensitive credentials; do not print or share the complete environment.

A shell has its own variables; exported environment variables can be inherited by child processes. In normal process creation, a child receives an environment derived from its parent unless the launcher supplies a different one. A child changing its environment does not retroactively change the environment of its parent or unrelated running processes.

```text
Editor process (environment E1)
    |
    +-- integrated terminal shell (inherited/adjusted environment E2)
            |
            +-- Python process (inherited/adjusted environment E3)

Separate terminal process --> shell (environment E4) --> Python process
```

E1 through E4 are labels for contexts, not necessarily different values. Shell startup scripts, editor configuration and environment activation can introduce differences. This explains why two terminal windows can disagree and why a new terminal may still inherit old settings from a long-running editor process.

### 3.2 What PATH is

`PATH` is an environment variable containing a sequence of directories consulted in executable command discovery. It normally contains directories, not Python statements or package names. Search conventions vary across shells and operating systems. In ordinary Bash external-command lookup, directories earlier in the list take precedence over later eligible executable matches, but aliases, functions, built-ins and cached resolutions also matter.

Illustrative Bash/zsh PATH:

```text
/opt/developer/bin:/usr/local/bin:/usr/bin:/bin
```

Illustrative Windows PATH:

```text
C:\Developer\Python\;C:\Windows\System32;C:\Windows
```

Unix-like systems generally use a colon as the delimiter. Windows uses a semicolon. Windows drive letters contain a colon, so splitting a Windows PATH on colons is incorrect. The strings above are examples, not settings to apply.

### 3.3 Worked lookup example

Assume a Bash session has the following directories, in order, with no alias, function, built-in or relevant cached resolution for `python3`:

| Search order | Directory | Eligible `python3` present? |
|---:|---|---|
| 1 | `/opt/team/bin` | No |
| 2 | `/opt/approved-python/bin` | Yes |
| 3 | `/usr/bin` | Yes |

Typing `python3 --version` selects the eligible file in directory 2. Directory 3 is not selected just because it also has Python. The chosen entry may be a link or wrapper; a later inspection of the executing runtime establishes which interpreter runs.

```text
python3 --version
       |
       v
Shell interprets command name and arguments
       |
       +-- alias/function/builtin or cached result, if applicable
       |
       +-- external search: PATH[1] -> PATH[2] -> PATH[3] ...
                                      |
                                      v
                               selected entry point
                                      |
                                      v
                         actual Python runtime starts
                                      |
                                      v
                            version printed; process exits
```

An explicit absolute executable path avoids ordinary name-based PATH search for that invocation. It does not prove that the target is trustworthy or eliminate all runtime configuration effects.

### 3.4 Process scope versus persistent configuration

| Scope | Typical effect | Lesson policy |
|---|---|---|
| Current shell process | A temporary change can affect commands started from that shell. | Inspect only; no PATH changes needed. |
| User-level persistent configuration | Can affect future processes started under that user. | Do not edit for this exercise. |
| Machine-level configuration | Can affect many applications and users; may require authorization. | Do not edit. |
| Editor/workspace-specific interpreter selection | Can affect Python extension operations for the chosen project. | Allowed in the authorized practice workspace only. |

A new terminal does not necessarily obtain a newly changed persistent environment if its parent process still has the old values. If a legitimate authorized software installation changed configuration, close and reopen the relevant editor or terminal application after preserving work; remeasure rather than assuming the change worked. Do not edit registry keys, shell profile files, startup scripts or system symlinks to force the result.

### 3.5 Security and reliability of command lookup

A malicious or unintended executable earlier in a search location can be selected in place of the intended tool. Relative or empty PATH entries can introduce current-directory search behavior in some Unix shells. Windows Command Prompt has its own current-directory and extension search rules. Do not add untrusted folders, download folders, shared writable locations or `.` to PATH. Do not remove unfamiliar entries either: they may support other applications. The safest first diagnostic is to inspect command resolution and use a verified executable path.

## 4. Internal working mechanisms — command resolution and runtime execution

### 4.1 Shell-specific command discovery

A command is not necessarily an executable file. Shells can provide aliases (alternate names), functions (named shell routines) and built-in commands. A launcher or version-manager shim can be an external executable that dispatches to another program. These are different mechanisms.

| Component | Responsibility | Example |
|---|---|---|
| Alias | Shell-level alternate command name or expansion | An alias named `python` |
| Function | Shell-defined behavior invoked by a name | A wrapper choosing an interpreter |
| Built-in / cmdlet | Functionality provided by a shell or its modules | Bash `command`, PowerShell `Get-Command` |
| Executable or link | Filesystem entry used to launch a process | `/usr/bin/python3` |
| Launcher / shim | Chooses and invokes another runtime based on rules | Windows `py` or a version-manager shim |
| Interpreter | Executes Python statements and reports its runtime identity | CPython process |

**Bash:** alias expansion is part of command parsing in applicable contexts. For an ordinary simple command name without slashes, Bash checks shell functions and built-ins before external lookup; it may use a remembered executable path (hash table) rather than search PATH afresh. Interactive and noninteractive behavior can differ. `command -v` is useful for discovering how the current shell identifies a name; its result need not be a filesystem path. `type -a` in Bash can show multiple matching command definitions and paths.

**zsh:** provides its own command discovery rules and `command -v`; `whence -a` is a zsh-oriented additional inspection tool. Do not assume every Bash option or hash-table rule applies identically to zsh.

**PowerShell:** when a command is not explicitly path-qualified, aliases, functions, cmdlets and external commands are considered under its command-precedence rules. `Get-Command` and `Get-Command -All` help inspect matches. PowerShell does not normally execute a program from the current directory merely because the filename was typed; use an explicit path such as `.\tool.exe` when intended. External discovery also involves Windows executable extension conventions.

**Command Prompt (cmd.exe):** uses different parsing, current-directory and PATH search behavior. `where python` locates matching files but does not prove which runtime a launcher subsequently starts. Do not use PowerShell's `$env:Path` or `Get-Command` in cmd.exe. This course uses PowerShell as its primary Windows shell.

### 4.2 Windows launchers and app execution aliases

Modern Windows Python install manager and the earlier Python launcher can coexist or conflict. An app execution alias may also resolve a command even when no usable runtime is installed. Thus `python.exe` or `py.exe` being found is not proof that an approved interpreter is ready.

| Entry point | Meaning and caveat |
|---|---|
| `python` | May resolve a direct installation, a manager alias or another entry point. |
| `py` | May be the modern install manager or the legacy launcher, depending on the installed tools and command precedence. |
| `pymanager` | Distinct entry point for the modern manager if available; helps avoid legacy name conflicts. |
| `py list` | Modern manager's installed-runtime inventory (use only when manager identity is established). |
| `py --list` or `py -0p` | Legacy launcher inventory or paths where supported; the modern manager retains compatibility forms. |

**Important:** a modern manager can automatically acquire a runtime in some launch situations if none is installed or a requested runtime is missing and configuration permits it. Do not invoke a launcher just to see whether it will install something. Inventory existing runtimes first; use a known approved runtime executable directly for this lesson. Avoid online inventory options, installation commands and changing the manager's settings. If ownership or available runtime is uncertain, stop and use Lesson 04's authorized inventory route.

For example, a version-selector command can request a runtime series rather than an exact installed binary. If two patch releases or variants are present, selector policy matters. The reliable evidence is the executing interpreter's reported identity. No version-selector command is required in this lesson.

### 4.3 From shell to Python process

```text
User types a command
    |
    v
Shell parses command + arguments
    |
    v
Command discovery (or explicit executable path)
    |
    v
Optional launcher / wrapper / symbolic link
    |
    v
OS starts the selected runtime process
    |
    v
CPython initializes runtime and import search context
    |
    v
Supplied inspection statement runs
    |
    v
Output / error / process exit status
```

An OS starts an executable in a process with an execution context. CPython initializes runtime state and standard library access and interprets the supplied Python statements. A launcher can be an intermediate process or entry point; it is not the Python language implementation itself. Some tools use direct process APIs rather than a shell. An editor extension, for example, may use a previously chosen executable explicitly.

### 4.4 Reading runtime identity using `sys`

`sys` is a standard library module providing information about the running Python interpreter. In this lesson you will use a supplied snippet, not write a program independently:

```python
import sys
print(sys.executable)
print(sys.version)
```

`import sys` makes the runtime information available; `print` displays values. `sys.executable` normally reports the interpreter's absolute executable path; it may be empty or `None` if unavailable. `sys.version` reports version and build details, whose format is not intended for manual numerical comparisons. `sys.version_info` provides structured version fields; awareness is sufficient here.

A richer inspection fixture adds environment prefixes:

```python
import sys
print(sys.executable)
print(sys.version)
print(sys.prefix)
print(sys.base_prefix)
```

`sys.prefix` describes a runtime prefix used for environment-specific files and `sys.base_prefix` identifies the base installation prefix. In normal `venv` operation a differing prefix is evidence of a conventional virtual environment; matching values do not prove that every kind of environment manager is absent. In CPython versions before 3.14, suppressing normal `site` startup can affect this comparison; the provided checks use ordinary startup. Lesson 06 will teach this mechanism in detail. A virtual environment is dependency isolation, not a security sandbox.

### 4.5 Why paths alone are not perfect identifiers

A symbolic link can point to a file with a different name. A Python entry point can be a shim. Two paths can refer to one underlying file; different builds can report the same public version. Prefixes and package search locations help distinguish environment contexts. Do not automatically canonicalize away a venv path and run the base executable. Record the actual invocation, reported executable, version, prefixes and intended project context together. If `sys.executable` is unavailable, do not guess a path; report that identity check as pending.

## 5. PATH versus PYTHONPATH versus sys.path

### 5.1 Two separate searches

The shell needs to find an executable when you type `python3`. Once Python is running, it needs to find modules when an `import` statement is evaluated. These are separate searches with different responsibilities.

```text
Shell context                                  Python runtime context
--------------                                 ----------------------
Command token: python3                         Statement: import example
        |                                               |
        v                                               v
Shell resolution + PATH                        Python import machinery
        |                                               |
        v                                               +-- built-in/frozen modules, etc.
Python executable                                       +-- path-based search via sys.path
                                                        |
                                                        v
                                               module/package if found
```

The diagram is conceptual: not every import uses filesystem search. Python checks already-loaded modules and import finders; built-in and frozen modules can be resolved without finding ordinary files in a directory. The standard path-based finder uses `sys.path` for top-level imports and package-specific paths for submodules. Advanced import internals belong to formal Python study.

### 5.2 Comparison

| Property | `PATH` | `PYTHONPATH` | `sys.path` |
|---|---|---|---|
| Kind | Environment variable | Optional environment variable | List inside running Python |
| Main purpose | Executable command discovery | Additional import search entries at startup | Search entries for path-based Python imports |
| Consumer | Shells and programs that perform executable discovery | Python startup | Python import system |
| Examples | `/usr/local/bin`, `C:\Tools` | Additional module directories | Standard library and environment site-packages locations |
| Needed to find installed interpreter? | Often useful for name-based discovery | No | No |
| Automatically the same as the others? | No | No | No |

Normally CPython initializes import paths using the invocation mode, optional `PYTHONPATH`, installation layout, standard library, environment configuration and `site` processing. In ordinary startup, running a script can place the script directory near the beginning of the search list; `-c` and interactive usage typically use the current directory (represented by an empty string in relevant contexts). Startup options and configuration can change this. Do not infer an exact search order for every runtime or invocation mode.

### 5.3 Worked example: the package is missing

Suppose Project A's editor uses `/learn/a/.venv/bin/python` and the terminal uses `/opt/base/bin/python3`. Both report Python 3.13.5. The editor's environment contains a hypothetical third-party package, `example_library`, while the base environment does not. Running `import example_library` in the base interpreter can raise a module-not-found error even though the editor recognizes the package.

Changing PATH to point to a library directory does not directly repair Python import lookup. Adding another environment's site-packages directory to `PYTHONPATH` is not an appropriate repair either; it can load incompatible or untrusted code and obscure the actual environment. Instead select the correct approved interpreter and inspect its package state. Other explanations for an import error include a missing dependency, a different import name, local file shadowing, an internal dependency failure or a remote/local context mismatch. Do not infer a single cause from the error alone.

### 5.4 Why interpreter-bound pip inspection matters

`pip` is a Python package-management tool. A bare `pip` command can resolve to a script associated with a different interpreter than the one selected by `python`. Invoking the module using the same verified executable is a stronger starting point:

```text
verified Python executable  -m pip --version
         |                      |
         |                      +-- invokes pip in this Python's import context
         v
   runtime identity
```

The resulting version and location help diagnose association. They do not guarantee that all installation operations target one location: pip options, configuration and permissions can affect destinations. Here use `--version` only, with no installation or network access. If pip is unavailable, record it separately; do not install it just to pass the exercise. Details are deferred to Lesson 07.

## 6. Tools, commands and platform-specific verification

### 6.1 Safety and setup contract

Use your authorized learning workspace and a known approved Python executable verified in Lesson 04. Avoid running commands from unknown repositories: normal Python startup can execute environment-provided initialization code and can import from the current directory. The demonstrations assume trusted local startup configuration and no suspicious files such as `sys.py` or `pip.py` in the practice folder. Do not run any unknown executable discovered by a search. Use a separate, empty `module18-lesson05` directory under the private learning workspace, not the future integrated lab directory. Keep notes private; redact personal paths, account names and organization-specific directories before sharing.

Choose one relevant shell track. These code blocks are commands, not expected outputs. Run them individually after confirming each command's prerequisites. The commands do not intentionally install software, edit PATH or modify project files; normal application/shell startup may still produce routine local state. Do not bypass security controls to run them. If a command is absent, record the limitation and use a verified explicit path if available.

### 6.2 Windows PowerShell: identify shell and command entry points

```powershell
$PSVersionTable.PSVersion
Get-Location
Get-Command python -All
Get-Command py -All
```

| Command / element | Meaning and verification |
|---|---|
| `$PSVersionTable.PSVersion` | Reads the current PowerShell version; does not identify Python. |
| `Get-Location` | Shows current PowerShell location; verify it is the intended filesystem practice folder. |
| `Get-Command` | Discovers a command under the current session's rules. |
| `python` / `py` | Names being inspected, not executed by these discovery commands. |
| `-All` | Requests matching commands, including hidden alternatives where applicable. Inspect type, name and source/definition. |

An absent `py` command is not a failure if a direct approved Python runtime is available. An alias, function or app execution alias is not proof of a runtime installation. If discovery shows an unknown entry, do not invoke it. For an already identified modern manager, `py list` lists installed runtimes and `py list --format=exe` can display executable paths. For a confirmed legacy launcher, `py --list` or `py -0p` is appropriate where supported. Run only the inventory form for the identified tool. If unclear, use the verified executable path from Lesson 04 instead.

Inspect PATH locally if needed:

```powershell
$env:Path
$env:Path -split ';'
```

`$env:Path` reads the process environment variable; `-split ';'` displays separate entries on Windows. These commands do not assign a value. On non-Windows PowerShell use the platform delimiter and actual variable name. Do not share the full list if it contains private information. Do not paste any example directory into PATH.

Once `python` is confirmed to reach the approved installed runtime without an automatic installation, execute:

```powershell
python --version
python -c "import sys; print(sys.executable); print(sys.version)"
python -c "import sys; print(sys.prefix); print(sys.base_prefix)"
python -m pip --version
```

If `python` is ambiguous or refers to a manager alias, use the direct verified executable. The following is **non-runnable example syntax until the path is replaced with your actual authorized executable**:

```powershell
& "C:\path\to\approved\python.exe" --version
& "C:\path\to\approved\python.exe" -c "import sys; print(sys.executable); print(sys.version)"
& "C:\path\to\approved\python.exe" -c "import sys; print(sys.prefix); print(sys.base_prefix)"
& "C:\path\to\approved\python.exe" -m pip --version
```

The call operator `&` invokes the quoted executable path. Quotes keep a path containing spaces together. `-c` receives the complete inspection string as one argument. Use no path that has not been verified; the sample is not an actual installation location. A successful `--version` alone does not establish selection alignment. Compare the actual runtime path and prefixes.

For an optional immediate exit-status check following one Python invocation, enter `$LASTEXITCODE` before another native program changes it. Verify the output itself as well; a zero exit status does not prove you selected the intended interpreter.

### 6.3 Linux and macOS Bash/zsh: identify shell and command entry points

First identify the shell from the terminal profile or the session's startup context. Do not use `$SHELL` alone as proof: it commonly describes a configured login shell rather than the process currently interpreting commands. These commands apply in Bash/zsh; shell-specific supplementary commands are separated below.

```bash
pwd
command -v python3
command -v python
```

| Command / element | Meaning and verification |
|---|---|
| `pwd` | Reports the shell's current directory; check against the practice root. |
| `command -v python3` | Inspects the `python3` name; output can identify an alias/function or an executable. |
| `command -v python` | Checks the alternative command name. No output/nonzero status may mean it is unavailable. |

Optional deeper discovery in Bash only:

```bash
type -a python3
```

Optional deeper discovery in zsh only:

```zsh
whence -a python3
```

These are name-discovery commands, not complete inventories of all installed Python versions. A Python executable not on PATH may still exist. A cached command resolution may also differ from an intuitive reading of the directories. Prefer a verified explicit path and a new trusted shell rather than editing startup files. On macOS, do not accept an unexpected developer-tools installation prompt; use an already approved runtime. On Linux, do not replace or relink `/usr/bin/python3`.

Inspect PATH only when necessary:

```bash
printf '%s\n' "$PATH"
```

`printf` uses a format that prints the value as text followed by a newline; the double quotes keep the value intact as one argument. In Bash/zsh `PATH` is typically colon-delimited. This reads but does not change PATH. Do not run a full `env` dump. Record only the relevant search-order evidence, redacted as needed.

After confirming `python3` is the approved installed executable or trusted entry point, run:

```bash
python3 --version
python3 -c "import sys; print(sys.executable); print(sys.version)"
python3 -c "import sys; print(sys.prefix); print(sys.base_prefix)"
python3 -m pip --version
```

If the approved entry is named differently, use its actual verified path or command. Example syntax (**replace the illustrative path before running**):

```bash
"/path/to/approved/python3" --version
"/path/to/approved/python3" -c "import sys; print(sys.executable); print(sys.version)"
"/path/to/approved/python3" -c "import sys; print(sys.prefix); print(sys.base_prefix)"
"/path/to/approved/python3" -m pip --version
```

Unlike PowerShell, Bash/zsh can invoke a quoted executable path directly without a call operator. A path containing a slash bypasses ordinary external name search. Quote paths with spaces and do not copy a path from somebody else's machine. To inspect status immediately after a Python process exits, enter `echo $?` before any intervening command. Only a successful invocation with the intended identity supports the corresponding verification.

### 6.4 Command Prompt awareness (optional Windows track)

If you are using cmd.exe rather than PowerShell, the corresponding inspection syntax is:

```bat
cd
where python
where py
echo %PATH%
```

`cd` without a directory reports the current directory in cmd.exe. `where` searches matching file locations (including the current directory and PATH by default), not all shell configuration or launcher behavior. `echo %PATH%` displays a variable without setting it. No matches are a diagnostic, not proof of no installation anywhere. Do not run unfamiliar matches, and avoid auto-installing manager aliases.

After identifying an approved, already installed runtime, use a direct path if needed:

```bat
"C:\path\to\approved\python.exe" --version
"C:\path\to\approved\python.exe" -c "import sys; print(sys.executable); print(sys.version)"
```

These are illustrative path forms requiring replacement. A cmd.exe prompt is not a PowerShell prompt; the `&` call operator and `$LASTEXITCODE` example are not transferable. In an ordinary interactive cmd.exe session, `echo %ERRORLEVEL%` immediately after the native command can help inspect its status (assuming no overriding environment variable of that name). Do not treat this optional track as a requirement if PowerShell is available.

### 6.5 Understanding the Python inspection arguments

| Argument or statement | Meaning | Expected behavior / limits |
|---|---|---|
| `--version` | Print the runtime release and exit. | Example `Python 3.13.5`; not a required version. |
| `-c` | Execute the provided Python command string. | No separate source file required. Run only the supplied text in a trusted context. |
| `import sys` | Access standard runtime information. | No third-party installation required. |
| `print(sys.executable)` | Report interpreter path if available. | May report a path different from shell entry point. |
| `print(sys.version)` | Report version/build description. | Output varies by build. |
| `print(sys.prefix)` and `print(sys.base_prefix)` | Display current and base runtime prefixes. | Useful context; not a security or universal environment-manager test. |
| `-m pip --version` | Invoke the pip module and display its version/location. | Read-only inspection purpose; missing pip is a possible outcome. |

For a controlled optional import-path observation, using the same confirmed runtime, run the applicable command:

```bash
python3 -c "import sys; print(sys.path)"
```

```powershell
python -c "import sys; print(sys.path)"
```

This prints the current interpreter's import path list. It is not a package inventory and does not prove any particular dependency is installed. An empty string in a usual `-c` invocation may represent the current directory; exact contents depend on startup configuration. The list can contain personal paths; inspect privately. Do not modify `sys.path`, `PYTHONPATH`, `PYTHONHOME` or startup configuration. If `python` / `python3` is not the approved name, substitute the already verified explicit executable as shown earlier.

### 6.6 VS Code interpreter selection — approved workspace only

Prerequisites: an authorized VS Code installation, the approved Python extension from Lesson 03, a trusted practice workspace and an approved Python runtime. If an extension is absent, do not install it merely to complete this demonstration. Do not trust an unknown workspace to unlock the command. Use the terminal-only alternative and mark editor-specific evidence pending.

1. Open your newly created practice folder using **File > Open Folder**. Do not open the entire home directory or a production repository.
2. In that folder, create the supplied `interpreter_identity.py` file from §7. Do not overwrite an existing file.
3. Open the Command Palette (normally `Ctrl+Shift+P` on Windows/Linux or `Cmd+Shift+P` on macOS), or use the menu if keybindings differ.
4. Choose **Python: Select Interpreter**. This selects an environment for applicable Python extension operations in the relevant project/workspace. The exact UI depends on installed extension versions.
5. Select the approved interpreter whose path you verified. If it is not listed, use an applicable explicit interpreter path selection option if available; otherwise record the discovery limitation. Do not choose **Create Environment** or an installation prompt for this lesson.
6. Record the selected interpreter identity from the UI privately. The status-bar label might display only an abbreviated environment name or version; inspect the actual path when available.
7. Preserve the output of any running tasks, then open a new integrated terminal. Run the same verified command discovery and runtime inspection using the applicable shell track. Do not assume automatic activation occurred.
8. Use the Python extension's **Run Python File in Terminal** command or equivalent Python-specific run action for the supplied file. Inspect the terminal command and its reported runtime. Avoid a generic third-party code runner or notebook kernel: it may select another context. If the action would install or activate unapproved software, stop.
9. Compare the selected editor interpreter, editor-run fixture result and manually typed terminal command result. If they differ, investigate before changing any more settings. Use the verified executable explicitly for the terminal operation when appropriate.

The selected interpreter commonly informs Python execution, language features and the default debugger environment. Debug configurations can override it, and other extensions, terminals, task runners, notebooks and external processes can choose their own environments. Terminal auto-activation depends on extension settings and shell support. A new terminal may be needed but is not sufficient evidence by itself. Do not change auto-activation settings, shell startup scripts or user-wide preferences for this activity. A UI selection is configuration evidence; a successful run is execution evidence. Neither alone proves that all tools use that interpreter.

## 7. Guided practical activity — reconcile interpreter identity

**Goal:** Identify what a shell resolves, verify which approved Python executes a supplied fixture, and compare that result with the editor selection. No new venv or package installation in this lesson. Expected duration: approximately 35–60 minutes, excluding access or installation blockers.

**Resources:** authorized workstation, private learning directory, approved Python from Lesson 04, supported shell, optional existing VS Code and Python extension. If Python is unavailable, perform the supplied-evidence reasoning task in Step 6 only. If editor access is unavailable, complete the terminal checks and mark editor reconciliation pending. Do not claim live results from paper exercises.

### Step 1 — create a private practice workspace

Using your file manager, create a new folder named `module18-lesson05` in the authorized learning directory, verify it is empty, and open it in the approved editor (or a plain-text editor). If the name already exists, choose a new clearly identified disposable sibling rather than overwriting anything. Confirm the shell working directory using `Get-Location` or `pwd`. Do not initialize Git or create `.venv` for this lesson; those are later activities.

```text
module18-lesson05/
├── interpreter_identity.py  # supplied inspection fixture
└── notes.md                 # private, sanitized evidence notes
```

Create the files yourself through the editor only in the verified new directory. A separate private evidence location may be used instead of `notes.md` if the practice folder is synced or shared.

### Step 2 — predict and inspect command resolution

Record OS, shell, current directory and the approved Python identity from Lesson 04. Predict what command token will find it and why. Run the discovery commands from §6 without launching unknown entries. If more than one match appears, label the alternatives; do not remove or reorder them. If no suitable match appears but an approved executable path is known, use the explicit-path form. If neither exists, mark live identity pending.

Illustrative result (not a transcript of your device):

```text
Command typed: python3
Shell discovery: /usr/local/bin/python3
Intended Python: approved developer runtime
```

The discovery result shows a shell entry point, not necessarily the final runtime path.

### Step 3 — run the approved interpreter checks

Run version, executable and prefix inspections from your shell track. Use the same verified interpreter to run the optional pip version check. Record exact local observations and a sanitized summary separately. If the command is a launcher with uncertain automatic-download behavior, use the verified direct path rather than the launcher.

Illustrative output:

```text
Python 3.13.5
/opt/approved-python/bin/python3.13
3.13.5 (illustrative build description)
/opt/approved-python
/opt/approved-python
```

The five lines represent the version check, two runtime identity lines and two prefix lines. This synthetic path and build description are not expected literally. Prefix equality is consistent with the base runtime in this example; it is not a universal proof that no environment tooling is present. If pip exists, its output may resemble `pip X.Y from .../site-packages/pip (python 3.13)`; the version, location and formatting vary. Do not copy this placeholder as observed evidence.

### Step 4 — execute a supplied identity fixture

Save the following exact text as `interpreter_identity.py` in the new practice directory:

```python
import sys
print("Interpreter:", sys.executable)
print("Version:", sys.version)
print("Prefix:", sys.prefix)
print("Base prefix:", sys.base_prefix)
```

The fixture reads Python runtime properties and prints them; it does not install packages, write project data, connect to a service or require independent programming. Normal interpreter startup still depends on the trusted environment. The strings label the output for easier interpretation.

From the verified practice root, run the appropriate command only after confirming the command token is safe:

```powershell
python interpreter_identity.py
$LASTEXITCODE
```

```bash
python3 interpreter_identity.py
echo $?
```

If using the direct-path form, replace the executable token with your verified explicit invocation and keep the script filename as the argument. The expected result is four labeled lines and a zero status under normal conditions. Verify that the reported runtime matches the previously approved identity. A zero status with a different executable is still an alignment problem. If Python cannot find the script, confirm working directory, file extension and saved filename rather than changing PATH.

### Step 5 — compare with the editor

Complete §6.6 if the editor and Python extension are available. Use the same supplied fixture. Record the UI-selected interpreter, the output from the Python extension's run action and the output from a manually typed command in a newly opened terminal. Compare the current directory as well; use the same project context and save the file before execution.

| Observation | External terminal | VS Code Python run | New integrated terminal (manual command) |
|---|---|---|---|
| Command/entry point | | | |
| Reported executable | | | |
| Version/build | | | |
| Current/base prefix | | | |
| Output/status or blocker | | | |
| Interpretation | | | |

If the editor uses the intended runtime but the manual terminal uses another, make a scoped correction by using the approved executable directly in that terminal, then rerun the fixture. You may reselect the intended interpreter for the practice workspace if it was incorrect. Do not force both command names to resolve identically on the entire computer. A direct invocation can establish alignment for that operation while ordinary name-based lookup remains different. Report that distinction explicitly.

### Step 6 — supplied mismatch scenario (all learners)

The table below is synthetic. Do not attempt to create the listed environments or install a package named `samplelib`.

| Evidence | Editor-run Python | Manual terminal Python |
|---|---|---|
| Executable | `/learn/demo/.venv/bin/python` | `/opt/base/bin/python3` |
| Version | 3.13.5 | 3.13.5 |
| Prefix | `/learn/demo/.venv` | `/opt/base` |
| Base prefix | `/opt/base` | `/opt/base` |
| `samplelib` | Supplied scenario says available | Supplied scenario says unavailable |

**Prediction:** Why could the editor recognize a library while manual terminal execution fails? Both use the same release but distinct environment contexts. The differing prefixes support that interpretation. A normal virtual environment can expose its own package locations. The supplied package result is not live evidence.

**Safe diagnostic sequence:** Confirm the actual script and interpreter for each run; inspect the package tool with the intended executable (`-m pip --version`), and compare package location only if needed using an approved read-only inspection. For awareness, `-m pip show samplelib` would query a named installed distribution if that distribution actually existed; this fictional name is not an instruction to run it or install it. Other causes of import failure still need evidence. Use the intended verified environment executable directly and observe the behavior again. Do not edit global PATH or import search paths, reinstall Python or install packages to hide the mismatch. Detailed environment creation is deferred until Lesson 06.

### Step 7 — evidence and cleanup

Use the following record for each observation:

| Field | Record |
|---|---|
| Date, OS, shell and tool versions | Actual observed information or PENDING |
| Intended workspace and approved runtime | Redacted identity; provenance from Lesson 04 |
| Prediction | Expected command and interpreter |
| Action | Exact applicable command or UI action |
| Result | Actual output/status, or why unavailable |
| Interpretation | What it supports, alternative explanation, what it does not establish |
| Classification | OBSERVED / EXPECTED / ILLUSTRATIVE / SUPPLIED / PENDING |
| Result status | PASS / REMEDIATE / PENDING / STOP |
| Next action | Safe, scoped correction or revisit after Lesson 06 |

Keep your fixture and notes for subsequent review if authorized. Close only the practice terminals when finished, after saving wanted work. No cleanup of installed software, PATH or existing projects is needed. If you later remove the disposable practice folder, first confirm its identity and contents and preserve any desired evidence; use a normal authorized file-manager operation rather than a broad recursive deletion command.

**Completion criterion:** Identify the shell's command entry point, verify the executing interpreter with the supplied fixture, compare with the editor if available, and explain any remaining difference. Without the required actual editor/run evidence, editor alignment remains pending even if conceptual understanding is correct. The learner repeats the checks after creating `.venv` in Lesson 06.

## 8. Engineering applications, best practices and technical trade-offs

### 8.1 Real-world applications

| Engineering discipline | Example failure | Identity-first investigation |
|---|---|---|
| Software engineering | A service starts with an unexpected Python feature level. | Compare actual executable and version with supported project requirements. |
| Data engineering | A pipeline works from an IDE but fails when a scheduler launches it. | Compare scheduler runtime, working directory and environment with the developer run; do not assume interactive PATH. |
| DevOps/SRE | A deployment check uses a system interpreter instead of an application interpreter. | Inspect the recorded execution command and runtime identity within authorized scope. |
| Backend engineering | An API imports successfully in one terminal and fails in another. | Compare runtime prefixes, dependency locations and invocation context before changing dependencies. |
| ML/MLOps | An experiment is run with a different Python/runtime build than expected. | Record interpreter and environment identity alongside experiment inputs. |
| AI engineering | An SDK appears installed but a local inference script cannot import it. | Inspect the actual execution context and package tool identity; version alone is insufficient. |

These are conceptual industry scenarios. Scheduler configuration, service deployment, native GPU-library compatibility, CI/CD, dependency locking and model reproducibility are covered later. No production changes are part of this lesson.

### 8.2 Engineering decisions and trade-offs

| Approach | Advantages | Limitations / trade-offs |
|---|---|---|
| Command by name (`python3`) | Convenient, readable, portable within a correctly prepared environment. | Depends on shell resolution and current configuration. |
| Explicit executable path | Stronger control of the entry point for one operation. | Machine-specific; path may become stale; still requires trust and actual runtime verification. |
| Version-specific command name | Can help express a feature-release preference if available. | May not specify exact installation, patch, build or environment. |
| Launcher/selector | Convenient choice among registered runtimes. | Selection rules, aliases and automatic acquisition can vary. |
| Project-specific editor selection | Supports relevant language and execution features without global changes. | Does not guarantee every terminal, extension or scheduler uses it. |
| Persistent PATH reordering | Can make a command available for future processes when legitimately needed. | Broad effects, stale parent environments and shadowing risks; inappropriate as a first fix. |
| Manual import-path modification | Can support special configurations in advanced contexts. | Can hide dependency mistakes, cause shadowing and undermine reproducibility; not needed here. |

Prefer project-local selection and verified direct invocation when diagnosing a mismatch. In documentation, describe how to locate and verify the interpreter rather than prescribing a personal absolute path. Record the project-supported Python version range when it becomes available. Do not equate runtime identity checks with complete security, dependency integrity or reproducibility.

## 9. Evidence-based troubleshooting

### 9.1 Diagnose in layers

```text
Problem: unexpected version, missing import, or failed execution
    |
    v
Check authorization, intended workspace and saved file
    |
    v
Identify shell and resolve command name (without running unknown entries)
    |
    v
Is an approved installed runtime available?
    | yes                           | no / uncertain
    v                               v
Run approved identity fixture       STOP / PENDING; revisit Lesson 04
    |
    v
Compare executable, version, prefix and intended environment
    |
    v
Compare editor-run and manual terminal results; inspect pip identity if needed
    |
    v
Choose smallest safe correction (explicit invocation or workspace selection)
    |
    v
Repeat checks; record observation, interpretation and remaining limits
```

Do not skip from a missing import to package installation. A failed command can originate in the shell, a launcher, the interpreter, an import, a script path, permissions or a tool configuration. Investigate the evidence that distinguishes these possibilities.

### 9.2 Common mistakes and safe responses

| Symptom | Plausible explanations | First check | Safe response / verification |
|---|---|---|---|
| `python` not found | Name unavailable, PATH difference, missing installation | Shell discovery; Lesson 04 inventory | Use known approved executable if present; verify version and path. |
| `python3` found but invocation opens installer/store | Alias, launcher or missing runtime | Entry type and installed-runtime inventory | Stop; no automatic download without authorization. |
| `py` and `python` disagree | Legacy/modern launcher, default selection, different entry point | Discover both; inspect approved installed runtimes | Use direct known executable and verify. |
| Correct version but different paths | Multiple installations or environments, symlink, shim | `sys.executable`, prefixes and invocation | Determine intended environment; avoid replacing a venv path with base binary. |
| `pip` points elsewhere | Script found through different lookup or environment | Approved Python with `-m pip --version` | Use interpreter-bound inspection; defer installation to Lesson 07. |
| `No module named ...` | Different interpreter, absent dependency, wrong name, shadowing, nested failure | Identity, relevant error and package location | Reconcile context; inspect before any package change. |
| Editor warning but script succeeds | Editor analysis context or extension settings differ | Selected interpreter and actual run output | Select correct approved workspace runtime; check relevant extension configuration later. |
| Editor runs correctly but terminal fails | Terminal auto-activation absent or stale; different command | New terminal and manual invocation identity | Use verified executable directly, record remaining lookup mismatch. |
| PATH appears unchanged after an approved installation | Existing process inherited old environment | Compare fresh trusted application/session and actual command | Reopen relevant applications after saving work; do not manually reorder PATH. |
| `sys.executable` missing/empty | Runtime cannot report location, unusual embedding | Other trusted provenance and runtime information | Mark exact executable check pending; seek authorized help. |
| Script not found | Wrong directory, unsaved or wrong filename | `pwd` / `Get-Location`, editor file tree | Select correct root and saved file, not PATH edits. |
| Permission denied / unexpected file | Access policy or untrusted software | Scope and provenance | Stop and seek owner assistance; no elevation, no security-policy change. |

### 9.3 Worked diagnosis: terminal versus editor

**Supplied evidence:** The editor's Python action reports `/learn/project/.venv/bin/python` and prints the expected output. The new terminal reports `/usr/bin/python3`, and a manual invocation cannot import a project dependency. Both show the same minor release. These are hypothetical results, not measurements.

1. Form a hypothesis: manual terminal selection differs from the editor's environment.
2. Consider alternatives: a different script, working directory, package name or missing dependency could also explain the failure.
3. Inspect the two runtime identities, prefixes and exact command strings in their respective contexts.
4. Confirm the intended environment is approved, existing and appropriate for the project. Do not create or activate a venv as part of this lesson.
5. Use its explicit executable path for a controlled run of the supplied identity fixture.
6. If the fixture now reports the intended identity, the particular invocation is aligned. This does not by itself establish that the dependency is correctly installed or the original script is correct.
7. Record the remaining unresolved import or selection issue; inspect the dependency state later within the correct environment.

### 9.4 When to stop

Stop if the runtime or command entry point is unfamiliar, the workspace is unauthorized, a download or elevation prompt appears, credentials or private data are exposed, or a proposed correction would affect unknown applications. Preserve sanitized evidence and ask the device or environment owner. Never disable security tools, overwrite an OS-managed interpreter, remove unknown PATH entries, modify registry values or set global PYTHONPATH to solve a project-local mismatch.

## 10. Independent practice and evidence collection

Attempt these tasks without consulting the worked solutions. Use only your approved tools and the supplied identity fixture. No independent Python programming is required.

### Exercise A — predict an ordered search (paper)

A Bash session has the illustrative PATH `/tools/a:/tools/b:/usr/bin`. There are eligible `python3` executables in `/tools/b` and `/usr/bin`; there is no alias, function or relevant cached command. Predict the selected entry. Explain how an explicit invocation of the `/usr/bin` executable changes that outcome, and why you would still inspect the actual runtime.

### Exercise B — compare identities (paper)

Two supplied environments both report `Python 3.12.8`. The first executable is `/learn/a/.venv/bin/python`; the second is `/learn/b/.venv/bin/python`. Their prefixes differ, but their base prefix matches. Explain what is supported by this evidence, what remains unknown about package availability and why activation status alone is insufficient. Do not create these paths.

### Exercise C — observe your approved runtime (practical)

Open a fresh trusted terminal in the practice directory. Identify shell and working directory; inspect command lookup and runtime version, executable and prefixes. Explain each observed value. Inspect pip identity if available without installing anything. If using a direct path, also record the result of name discovery and distinguish the two operations. Record no actual result for a command you did not run.

### Exercise D — reconcile editor and terminal (practical)

If VS Code with the approved Python extension is available, independently choose the already verified interpreter for the disposable workspace. Run the fixture through the Python extension and in a manually controlled terminal. Compare the evidence. Use an explicit path if necessary; explain why matching version strings were insufficient. If the UI or runtime is unavailable, give a paper plan and mark the relevant live gate pending.

### Exercise E — troubleshoot a supplied error (paper)

The editor recognizes a hypothetical package; `python -m pip --version` in the terminal reports an unrelated environment location. Give three possible causes, order your inspections, and describe a safe corrective action and verification. Explain why editing PYTHONPATH or installing the package globally is not the first action.

### Exercise F — explain executable lookup versus import lookup (paper or optional read-only observation)

Draw two distinct arrows: from a shell command name through executable resolution to a Python process, and from an import statement through Python's import mechanism to a module. Optionally inspect `sys.path` with the verified interpreter. Explain why a directory in PATH need not occur in `sys.path`. Do not change either.

### Independent evidence contract

For each practical exercise record: goal, prediction, platform/shell, exact command or action, actual observation, evidence class, reasoning, safe response and result status. For paper exercises record SUPPLIED or ILLUSTRATIVE evidence, not OBSERVED runtime evidence. Compare with the guidance below only after attempting the tasks.

**Expected reasoning:** A selects `/tools/b/python3` under the stated assumptions; a path-qualified invocation selects its specified entry point instead. B supports distinct environment contexts but does not prove their exact dependency contents. C should establish an approved actual runtime, not just a version. D must distinguish selected configuration from actual invocation. E begins with runtime and command identity, then package inspection; global modifications are inappropriate. F distinguishes a shell's executable search from Python's import mechanism; PATH is not automatically `sys.path`.

## 11. Knowledge assessment — 24 questions

Attempt without notes first. Explain your reasoning rather than memorizing commands.

| # | Question |
|---:|---|
| 1 | What do the three numeric parts of `3.13.5` represent? |
| 2 | Why might a project use a supported older minor release rather than the newest release? |
| 3 | Can two approved interpreters have the same version and different available packages? Explain. |
| 4 | Distinguish a command token, resolved entry point and executing interpreter. |
| 5 | What is an environment variable, and how can a child process receive one? |
| 6 | Does a child process normally change its parent's environment when it modifies its own PATH? |
| 7 | What is PATH, and what is its normal delimiter on Windows versus Unix-like systems? |
| 8 | Why is PATH order alone not a complete description of shell command resolution? |
| 9 | What does `command -v python3` establish? What does it not establish? |
| 10 | What does PowerShell's `Get-Command python -All` reveal? |
| 11 | Why might a Windows `py` command report or launch a different runtime from `python`? |
| 12 | Why should you inventory runtimes before invoking an unfamiliar modern Python install-manager alias? |
| 13 | What does `sys.executable` tell you, and what if its value is unavailable? |
| 14 | Why are `sys.prefix` and `sys.base_prefix` useful in comparing environments? |
| 15 | What is the difference between PATH, PYTHONPATH and `sys.path`? |
| 16 | Why does an import not necessarily search ordinary filesystem directories in `sys.path`? |
| 17 | Why is `python -m pip --version` useful when investigating an interpreter mismatch? |
| 18 | Does selecting an interpreter in VS Code guarantee all terminals and external programs use it? |
| 19 | What is the safe advantage of invoking a verified absolute executable path? What does it not prove? |
| 20 | Why should a venv executable path not simply be replaced by its underlying base executable path? |
| 21 | How would you investigate a command that still resolves unexpectedly after an authorized installation? |
| 22 | Why is globally editing PYTHONPATH or installing packages not a first response to a missing import? |
| 23 | A script prints a version and exits with status zero, but reports the wrong executable. Has identity alignment passed? |
| 24 | If VS Code is unavailable and you complete a paper exercise, how should you record editor alignment and practical readiness? |

### Answer key — read only after attempting

1. Major release family, minor feature-release series and patch/micro maintenance release.
2. Project dependencies, runtime build and platform support may require a compatible version rather than the latest feature release.
3. Yes. Separate installations or environments can have different library locations and package inventories even when they use the same Python release.
4. The token is the name typed; the resolved entry is what the shell selects; the executing interpreter is the runtime that ultimately runs the code. A launcher or link can separate them.
5. A named process-environment value. A child commonly inherits an environment from its parent, possibly modified by the launcher.
6. No. Its environment change normally affects itself and later children, not the parent's already-running process.
7. A directory list used in executable discovery. Semicolon on Windows; colon on Unix-like systems.
8. Aliases, functions, built-ins, command caching, shell-specific current-directory/extension rules and launchers may affect selection.
9. It reports how the current shell identifies the name. It does not prove a successful runtime invocation, trustworthiness or a complete installation inventory.
10. Matching command definitions or applications in precedence order under that PowerShell session's rules. Inspect their types and locations; it does not run Python to verify runtime identity.
11. The commands may resolve to different entries, and the launcher/manager can select among installed runtime candidates under its own rules.
12. Some launch operations can automatically acquire a runtime if no appropriate one is installed. Verify manager ownership and installed inventory first; avoid unauthorized downloads.
13. The executing interpreter's reported executable path where available. If it is missing, record the check as pending; do not invent an identity.
14. They indicate current and base runtime prefixes; a difference is consistent with normal venv operation and helps distinguish environment contexts. It does not prove security isolation.
15. PATH assists executable lookup; PYTHONPATH can augment Python import paths at startup; `sys.path` is the runtime's list for path-based import resolution.
16. Python may use an already-loaded module, a built-in/frozen module or another import finder; submodules can have package-specific search paths.
17. It executes the pip module via the specified Python and shows pip version/location; useful association evidence, not proof of every installation destination or package's correctness.
18. No. Terminal activation, shell context, task configuration, debugger overrides, other extensions and external processes may differ. Verify actual invocations separately.
19. It avoids ordinary ambiguous name lookup for the invocation. It does not prove provenance, complete runtime configuration, dependency availability or correct program behavior.
20. The venv path can be a link or copy that participates in environment identification. Using the base executable path instead may select the base environment.
21. Check current command discovery and actual runtime; compare with a fresh trusted terminal/application and approved direct path. Avoid unapproved global configuration edits.
22. The error may be caused by the wrong interpreter or another import issue. Broad changes can introduce incompatible or unsafe code and obscure the cause. Verify identity and the intended dependency state first.
23. No. The process completed but the intended identity contract was not satisfied.
24. Paper reasoning is SUPPLIED/ILLUSTRATIVE evidence. Actual editor alignment is PENDING until the required live evidence is available; do not claim practical readiness from a conceptual demonstration.

**Formative target:** at least 20 out of 24 correct, including questions 3, 8, 12, 15, 18, 19, 20, 22, 23 and 24. This is a lesson-level revision target, not the module's final acceptance rubric. Revisit any incorrect or uncertain safety distinction, then answer an equivalent new scenario before advancing.

## 12. Mastery verification and transition

### 12.1 Mastery checklist

| Capability | Required evidence |
|---|---|
| Explain version identity | Interpret release fields and explain why equal versions need not imply equal environments. |
| Explain command resolution | Diagram shell lookup, PATH, entry point, optional launcher and actual interpreter. |
| Distinguish search contexts | Correct explanation of PATH, PYTHONPATH and `sys.path`; no global modifications. |
| Discover shell selection | Actual applicable discovery output or a documented access blocker. |
| Verify executing Python | Redacted actual version, executable and prefix evidence from an approved invocation. |
| Inspect package-tool association | Interpreter-bound pip version output if available, or documented pending tool state. |
| Compare editor and terminal | UI selection plus actual supplied-fixture results for relevant run contexts, or pending editor access. |
| Diagnose a mismatch | Justified scoped correction, verified explicit invocation or documented remaining discrepancy. |
| Maintain security and evidence integrity | No unknown execution, unapproved downloads, credential exposure or global configuration changes; accurate evidence labels. |

Use PASS only when the applicable required understanding and actual evidence meet the criterion. REMEDIATE means a gap needs revision and retest. PENDING means tool access, authorization or actual evidence is missing. STOP means a safety or trust issue requires resolution. A successful explicit interpreter invocation can pass the intended invocation check even if generic name resolution remains different, provided the discrepancy is recorded. It does not automatically pass editor reconciliation or complete workstation readiness. A conceptual demonstration alone cannot pass a live evidence gate.

### 12.2 Final teach-back

Explain this chain without notes: a shell reads a command, applies its lookup rules and locates an entry point; a launcher may choose a runtime; Python reports its own identity and uses its own import search context; VS Code may choose an environment separately. Explain why two matching versions can still have different libraries and why a correct terminal command is not proof that a debugger or editor uses the same runtime. Describe the smallest safe correction for an editor–terminal mismatch.

Retain the approved interpreter path and version in private notes, and the sanitized identity record for the eventual workspace health check. At this point you can establish, or identify a blocker to establishing, interpreter alignment. You have not yet demonstrated creation of an isolated environment, dependency reconstruction, end-to-end workstation health or Stage 1 handoff. Those are later requirements.

### 12.3 Next scheduled file

`06-virtual-environments-and-dependency-isolation.md`

The next lesson creates and verifies a project-local virtual environment using the approved base interpreter and repeats the identity checks in this lesson. Do not preemptively create environments, modify PATH or install dependencies as preparation. Continue only when instructed.

**End of Lesson 05.**
