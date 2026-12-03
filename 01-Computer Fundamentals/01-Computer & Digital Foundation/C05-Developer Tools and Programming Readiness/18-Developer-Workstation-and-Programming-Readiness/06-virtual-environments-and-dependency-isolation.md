# Module 18 — Lesson 06: Virtual Environments and Dependency Isolation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**File:** `06-virtual-environments-and-dependency-isolation.md`

## 1. Lesson orientation, objectives and prerequisites

### 1.1 The problem you are learning to solve

In Lesson 05 you learned that a Python version number, the command used to start Python, the executable that actually runs, and the environment in which Python searches for libraries are related but different facts. A computer can contain more than one Python interpreter. Even two interpreters reporting exactly the same version can operate with different sets of installed libraries.

Now suppose you are preparing two projects. A backend application depends on version 1 of a fictional library, while a future machine learning experiment depends on version 2 of that library. Installing both into one shared Python package location can create a conflict. Changing that shared location could also affect other applications or tools that depend on it.

This lesson introduces a solution: create a separate project-specific Python virtual environment, verify which interpreter operates within it, and reproduce a minimal environment when necessary. You will use Python's built-in `venv` module, not write an independent application or install third-party libraries. This is a foundational development skill, not a complete software deployment or security architecture.

### 1.2 Learning objectives

By the end, you should be able to:

- Define a Python virtual environment, base interpreter, standard library, project dependency and `site-packages` directory.
- Explain why dependency conflicts arise in shared Python installations and how separate environments help prevent them.
- Explain the roles of `pyvenv.cfg`, the environment interpreter, base installation and environment-specific package locations.
- Create a normal project-local `.venv` using an approved existing Python interpreter.
- Inspect its structure, version, executable, runtime prefixes, default package installation location and pip association.
- Use an environment interpreter directly, optionally activate it in an appropriate shell, and deactivate it without changing global PATH or security policy.
- Distinguish terminal activation from VS Code interpreter selection and verify both independently where available.
- Explain why virtual environments do not isolate OS permissions, files, networks or untrusted code.
- Recreate a minimal dependency-free environment in a separate fresh project directory and compare the evidence without copying generated files.
- Diagnose failures safely, explain limitations and prepare evidence for subsequent package management and reproducibility lessons.

### 1.3 Prerequisite checkpoint

| Prior topic | What you must recall | Quick diagnostic |
|---|---|---|
| Modules 08–09: operating systems, processes and memory | A program becomes a running process with an OS execution context | Does starting another Python process automatically create a separate OS user? |
| Module 10: filesystems | Directories, paths, files, permissions and links at awareness level | Explain the difference between a directory and its contents. |
| Module 11: terminal and shell | Current directory, executable lookup, environment variables, commands and exit status | Identify your shell and inspect its current directory. |
| Module 12: runtime foundations | Source file, interpreter, libraries and program execution | Does opening a `.py` file execute it? |
| Module 14: security and reliability | Authorization, software provenance, least privilege and backups | Why must you not execute code merely because a file is named `python`? |
| Lessons 01–03 | Editor, terminal, workspace, trust and file-tree boundaries | Can the editor and terminal select different environments? |
| Lessons 04–05 | Approved base interpreter, version, executable, PATH and import resolution | Which property identifies the actual Python executable? |

Expected reasoning: starting a process is not the same as establishing a separate OS identity; the shell's working directory is independent of the editor; a filename alone is not evidence of provenance; `sys.executable` is the Python process's reported executable path. If you cannot explain these, revisit the relevant earlier file before attempting the practical activity.

### 1.4 Learning sequence and scope

Study the conceptual dependency problem, then the virtual environment architecture, runtime identity and shell activation. Next, inspect commands and perform the guided activity, followed by independent practice and mastery verification. A suggested study duration is 2–3 hours, adjustable to your access and prior understanding; it is not an assessment deadline.

This lesson uses `venv`, a component of the Python standard library. Other environment managers exist; their detailed behavior is deferred. Dependency installation and resolution belong primarily to Lesson 07; dependency declarations and lockfiles belong to Lesson 08. Git tracking and ignore rules are introduced only as a safety convention here and practised properly in Lessons 10 and 12. You are not expected to write Python algorithms, configure CI/CD, build containers, administer a shared system, or manage GPU drivers.

## 2. Fundamental concepts: environments and dependencies

### 2.1 What is a Python development environment?

A development environment is the collection of software and configuration used to edit, execute and inspect a project. In this lesson, a Python runtime environment is a narrower concept: an interpreter together with its applicable runtime paths and libraries. The editor, terminal, Git repository and OS also form part of the broader workstation, but do not all become part of a Python virtual environment.

A **base interpreter** is the approved installed Python from which we create a virtual environment. A **standard library** is the collection of modules distributed as part of Python, such as `sys` and `pathlib`. A **third-party distribution** is software packaged for installation separately from Python itself. An **importable module** is a unit of code Python can load; the name used in an import may differ from the distribution name used by an installer. A **dependency** is software a project needs in order to operate. A **dependency version** identifies a particular release of that software.

For example, a project may need a numerical library to perform calculations. That library may in turn need another distribution. You do not need to know how to implement these libraries yet. Your responsibility here is to identify the environment that would supply them, and avoid mixing dependencies between unrelated projects.

### 2.2 Shared installation problem

Consider this fictional scenario (ILLUSTRATIVE, not actual packages to download):

| Project | Requirement | Desired outcome |
|---|---|---|
| A: backend demonstration | `LibraryX` version 1 | Retain the interface expected by A |
| B: model demonstration | `LibraryX` version 2 | Use the newer interface required by B |

If A and B use the same package installation location, and only one normal installed version of `LibraryX` can occupy that location, replacing version 1 with version 2 can break A. Downgrading to satisfy A can break B. Some software supports alternative arrangements, but mixing incompatible requirements within one ordinary environment is not a reliable default.

```text
Shared Python package context (illustrative)

 Project A -------------------+
                              v
                        shared package location
                        LibraryX version 1 OR 2
                              ^
 Project B -------------------+

 Changing the shared library can change both projects' behavior.
```

A virtual environment separates these installation contexts.

```text
                       Approved base Python
                       (interpreter + standard library)
                         /                   \
                        /                     \
      Project A/.venv/                         Project B/.venv/
      environment interpreter                  environment interpreter
      A-specific site-packages                 B-specific site-packages
      LibraryX version 1                       LibraryX version 2
```

Both environments can be created from the same base Python and report the same Python version. That does not require them to have the same library versions. It also does not mean their standard libraries are independently copied or upgraded. The purpose is to manage separate project dependency contexts, not to duplicate an entire operating system.

### 2.3 What is a Python virtual environment?

A virtual environment (venv) is a directory-based Python runtime context built using an existing Python installation. It contains an environment-specific interpreter entry point, configuration and locations for installing project packages. With ordinary defaults, packages installed in the base Python's normal site directories are not automatically made available to the new environment. The base standard library remains available.

Python supplies a module named `venv` to create such environments. `.venv` is a common directory name, not a required Python keyword. The initial dot is a convention which makes the name hidden in many Unix directory listings. It does not itself make the directory hidden on Windows, and it provides no access-control protection on any platform.

A project may have one environment for ordinary development, another to reproduce an experiment, and others for justified compatibility testing. One environment per project is a useful beginner default, not an absolute rule. Sharing environments across unrelated projects makes dependency changes harder to reason about.

### 2.4 Distinctions that prevent mistakes

| Concept | Meaning | Not equivalent to |
|---|---|---|
| `venv` | Standard-library tool for creating Python virtual environments | A package resolver or OS virtualization system |
| `.venv/` | Conventional name of a generated environment directory | The entire project, or a Python source file |
| `python` | An executable command name whose resolution depends on context | A guarantee that the intended environment is selected |
| `pip` | Python package installation tool | Python itself, or a required editor extension |
| `site-packages` | One or more locations used for installed Python distributions | The entire standard library or all importable code |
| Activation | Shell-specific convenience for selecting environment executables | Creation of the environment or a security boundary |
| Interpreter selection | Choice made by an editor/tool for its Python operations | Automatic configuration of every other process |
| `.env` | Convention for a text file containing environment-variable assignments | `.venv/`, a virtual environment directory |
| `virtualenv` | A separately distributed environment creation tool | The built-in module `venv` |

You will encounter package managers, Conda-style environments, containers and other approaches later. Their behavior is not identical to `venv` and must not be inferred from the name alone.

## 3. Internal working mechanisms and directory architecture

### 3.1 What happens when `venv` creates an environment?

The shell resolves the approved Python executable, or you invoke its verified path directly. Python starts and runs the standard-library module specified by the `-m venv` arguments. The tool creates an environment directory with configuration, interpreter entry points, package directories, activation scripts and normally a bundled pip installation. The precise directory layout and implementation depend on platform, Python build and release.

```text
Shell command / verified explicit executable
                |
                v
         Existing Python process
                |
                v
          Run module: venv
                |
     +----------+------------+----------------+
     v                       v                v
  pyvenv.cfg          interpreter entry    package directories
                      points + scripts     and usually pip
     |                       |                |
     +-----------------------+----------------+
                             v
                New project-local environment
```

This process is a local filesystem operation with the permissions of the current user. It is not a new OS installation, nor does it automatically fetch a different Python version. A normal CPython distribution with `venv` and its bundled `ensurepip` support can create the basic environment without a network request. Some distribution-managed Python builds require an additional approved OS package before `venv` or pip bootstrapping works. Do not assume all installations contain these components.

The default `venv` operation normally invokes `ensurepip`, which bootstraps the bundled pip without accessing the internet. This is distinct from upgrading pip from an online package index. Do not add `--upgrade-deps` here: that option can attempt to obtain newer packaging tools and is unnecessary for the lesson. Do not use `--without-pip` for the full practical track, because the later package inspection gate needs pip. Do not use `--system-site-packages`, which weakens the intended separation of installed package contexts. Never apply `--clear` or `--upgrade` to an existing environment in this exercise; these can change or remove state you have not reviewed.

### 3.2 Representative filesystem layouts

The following are illustrative trees for a CPython 3.13-style environment. Actual names, file counts, scripts, links and directories vary. Do not create any of these generated files manually as part of the setup.

Unix-like OS (Linux or macOS):

```text
module18-lesson06-a/
├── environment_identity.py          # supplied project source
├── README.md                        # learner's project notes
└── .venv/                           # generated environment
    ├── pyvenv.cfg
    ├── bin/
    │   ├── python                   # executable or link, platform dependent
    │   ├── python3                  # additional entry point, if provided
    │   ├── pip                      # if bootstrapped
    │   └── activate                 # Bash/zsh activation script
    ├── lib/
    │   └── python3.13/
    │       └── site-packages/        # environment's installed packages
    ├── include/                     # layout varies
    └── .gitignore                   # may be generated in newer Python
```

Windows (native Windows Python):

```text
module18-lesson06-a/
├── environment_identity.py
├── README.md
└── .venv/
    ├── pyvenv.cfg
    ├── Scripts/
    │   ├── python.exe
    │   ├── pythonw.exe              # where supplied
    │   ├── pip.exe                  # if bootstrapped
    │   ├── Activate.ps1             # PowerShell
    │   └── activate.bat             # Command Prompt
    ├── Lib/
    │   └── site-packages/
    ├── Include/                     # layout varies
    └── .gitignore                   # may be generated in newer Python
```

In Python 3.13 and later, the standard `venv` command normally creates a Git ignore file inside the environment by default (unless configured otherwise). Older releases may not do so. Do not rely on this implementation detail as your repository's only exclusion rule. Later you will explicitly exclude generated `.venv/` directories at the project repository level.

### 3.3 The configuration file `pyvenv.cfg`

A normal `venv` places this small text file near its interpreter entry points, at the environment root. It records configuration relevant to identifying the base installation and package visibility. Here is a shortened ILLUSTRATIVE Unix example; it is not a file to paste into your project:

```ini
home = /example/approved/python/bin
include-system-site-packages = false
version = 3.13.5
```

| Field | Meaning | Interpretation |
|---|---|---|
| `home` | Location associated with the base Python executable | A clue to the originating installation, not proof it still exists or is authorized |
| `include-system-site-packages` | Whether normal base/system site directories are included | `false` is expected for our ordinary isolated lab environment |
| `version` | Version metadata commonly recorded by the creator | Compare with the version reported by the running interpreter; metadata may become stale |
| Other keys | Release- and implementation-dependent metadata | Some installations record executable or creation command paths; not all keys are portable |

Read the actual file locally to understand it. Do not edit `home` to point to another Python, manually change package visibility, or share unredacted local paths. A configuration file is evidence of intended configuration, not sufficient evidence that a program runs with the intended environment. Pair it with runtime inspection.

### 3.4 Interpreter entry points, standard library and package paths

A virtual environment may contain copies, symbolic links or platform-specific launcher/redirector executables that use the underlying base Python installation. A symbolic link is a filesystem reference to another path. An environment executable can therefore look like a small entry point rather than a complete separate installation. The fact that its target points to a base executable does not by itself mean the environment is broken.

When the environment Python starts in the ordinary supported configuration, Python establishes runtime paths that distinguish the virtual environment from its base installation. The standard library is generally provided by the base installation. Environment-specific installed packages are normally found in the environment's own site directories. Python also considers other import mechanisms, including built-in modules, the script location and permitted path configuration. For this reason, package isolation is not the same thing as a complete restriction on every possible import.

```text
              Run .venv's Python entry point
                           |
                           v
             Discover environment configuration
                           |
                 Establish runtime paths
                  /                    \
                 v                      v
       Base Python standard library   Environment site-packages
                 \                      /
                  v                    v
                     Python process
                           |
                           v
         Other applicable import rules / project source
```

The diagram is conceptual. It does not assert a literal chronological import search order. Python can use built-in, frozen, cached and other import mechanisms before or alongside path-based search. On CPython 3.14, virtual-environment prefix assignment moved earlier into path initialization; on earlier releases it depended on ordinary `site` initialization. This lesson uses ordinary invocations, not special startup flags such as `-S` that suppress `site` processing and can alter observations across versions. Do not infer identical startup internals for all Python implementations.

### 3.5 Why environment recreation is preferred to copying

The environment may refer to an absolute base installation path. Installed command scripts may embed absolute interpreter paths; compiled packages may depend on a particular OS, architecture, Python ABI or system library. Even if moving an empty environment happens to work on one computer, it is not a reliable portability contract.

Treat an environment directory as generated local state. Retain project source, documented interpreter requirements, dependency declarations and appropriate lock information instead. Recreate with compatible tools in the intended new location. This lesson recreates a dependency-free project only; Lesson 08 extends this principle to dependencies. A venv does not contain your project source automatically. Never assume it is a backup of your source code.

## 4. Runtime identity, isolation and its limits

### 4.1 Four independent identity observations

Python supplies runtime information through `sys` and other standard-library modules. You may inspect the following without learning Python syntax in detail yet.

| Attribute / observation | What it reports | Why it helps |
|---|---|---|
| `sys.version` / `--version` | Running Python release and, for `sys.version`, build details | Compatibility evidence, but not unique environment identity |
| `sys.executable` | Python's reported executable path, when available | Which entry point the process is associated with |
| `sys.prefix` | Current runtime installation prefix in ordinary use | Identifies the environment prefix in a normal venv |
| `sys.base_prefix` | Base Python installation prefix | Compare with current prefix to identify a venv |
| `sysconfig.get_path("purelib")` | Default pure-Python package installation directory in the active default scheme | Helps locate the intended package context; not a universal guarantee for every install invocation |
| `python -m pip --version` | Pip release, module location and Python release | Checks association with the invoked interpreter if pip is available |

A prefix is a directory that anchors runtime and installation paths. For an ordinary base Python process, `sys.prefix` and `sys.base_prefix` normally match. For a normal Python `venv` created here, they differ.

Consider these illustrative records for the same base Python release:

| Property | Base runtime | Project A venv | Project B venv |
|---|---|---|---|
| Version | 3.13.5 | 3.13.5 | 3.13.5 |
| Executable | `/example/python/bin/python3` | `/work/a/.venv/bin/python` | `/work/b/.venv/bin/python` |
| Current prefix | `/example/python` | `/work/a/.venv` | `/work/b/.venv` |
| Base prefix | `/example/python` | `/example/python` | `/example/python` |
| Prefix inequality | `False` | `True` | `True` |

Those are not observed outputs from your machine. Actual values depend on the installation and platform. A runtime launched by the verified `.venv` entry point should report the intended environment prefix, not merely any different prefix. Checking inequality alone cannot establish that A's interpreter was selected rather than B's.

**Important:** compare the reported environment path with your intended directory, accounting for platform case/path representation and known filesystem links. Do not resolve the environment executable to its underlying binary and then run that base target as a substitute. The entry point's location can be important to environment detection.

### 4.2 Dependency isolation is a default behavior, not absolute separation

In this lesson, isolation means that the ordinary installed-package locations for projects are separate. The default `include-system-site-packages = false` also excludes normal base and user-site package locations under standard venv behavior. It does not guarantee that no external code can be imported. For example, inherited `PYTHONPATH`, project-local modules, import hooks, `.pth` files or explicit path changes can alter the runtime's module search behavior. `PYTHONHOME` can interfere with base/environment path determination. Packages may also load native libraries from system locations.

Do not introduce these mechanisms into your beginner workspace. If they are unexpectedly configured, inspect their presence without collecting secret-bearing full environment dumps and seek authorized help. A clean, fresh shell and explicit interpreter invocation reduce ambiguity but do not sanitize all inherited configuration.

A venv supplies a separate package context; it does not resolve dependency conflicts within that same context. If a single project needs mutually incompatible versions of a library, creating one venv does not make both requirements satisfiable. The design may need compatible dependencies or separation of components; those are later engineering considerations.

### 4.3 What a venv does not isolate

| Resource or boundary | Normal Python `venv` behavior |
|---|---|
| Installed Python packages | Separate default environment installation context |
| Base Python runtime and standard library | Remain a dependency of the environment |
| OS user account and permissions | Inherited from the launching process; no new security identity |
| Files and directories outside the project | Accessible to the extent permitted by the OS and applicable security controls |
| Environment variables and credentials | Generally inherited from the process that starts Python, subject to configuration |
| Network access | Not blocked merely by using a venv |
| CPU, RAM, disk, GPU usage | No resource quotas imposed merely by creating a venv |
| Other processes and system services | Not separated or contained by the venv itself |
| Malicious code | Can execute with applicable process permissions; a venv does not make it safe |

A container or a virtual machine can provide different forms of resource or OS separation depending on configuration. Neither is automatically a complete security solution. Those are distinct mechanisms covered elsewhere. A Python venv does not create a guest kernel, a separate filesystem namespace, a separate user or a network policy.

**Example:** if a Python process already has permission to read a private document outside the workspace, launching it through `.venv` does not revoke that permission. If an untrusted distribution executes code during installation or import, the environment is not a protective sandbox. Do not demonstrate this by reading private files, contacting the network or installing untrusted code. The conceptual distinction is sufficient.

### 4.4 Environment identity is not environment health

The following observations establish different things:

- `True` from a prefix comparison supports normal venv identification, but does not prove correct dependencies, permissions or security.
- A successful pip version check supports interpreter/tool association, but does not prove that every package is compatible, safe or correctly configured.
- A successful supplied script run establishes a selected behavior, not arbitrary application correctness.
- A correct `.venv` directory tree does not prove the editor uses that environment.

A reliable engineering conclusion combines relevant independent evidence with a precise scope. You will build more complete health checks later.

## 5. Activation, deactivation and editor integration

### 5.1 Direct invocation is the fundamental method

If the current directory is the project root, the environment executable can be invoked directly as `./.venv/bin/python` on Linux/macOS, or `.\.venv\Scripts\python.exe` on Windows. In PowerShell, the call operator `&` explicitly invokes the supplied executable path. Direct invocation does not require a preceding activation command. It is particularly useful when the generic command `python` is ambiguous or a shell policy prevents running an activation script.

Direct invocation selects that entry point for that particular command. It does not permanently change PATH, automatically configure VS Code, or remove inherited settings. It also does not authorize executing an unknown file merely because its path looks correct. Use only the environment you just created from a verified base.

### 5.2 What activation changes

Activation executes a shell-specific script generated in the environment. For the standard activation scripts, it typically preserves the previous PATH, prepends the environment's executable directory, sets `VIRTUAL_ENV`, adjusts the prompt unless disabled, and performs other shell-specific bookkeeping. Some scripts handle `PYTHONHOME` and command lookup caches. Details vary by shell and version.

```text
BEFORE (illustrative PATH order)
  /approved/base/bin : /usr/bin : ...

                    activate .venv
                           |
                           v
AFTER (illustrative PATH order)
  /work/a/.venv/bin : /approved/base/bin : /usr/bin : ...

  A normal lookup for python can now find the venv executable first.
```

On Windows the separator is generally a semicolon instead of a colon. Shell functions, aliases and launchers may still influence resolution. Verify the actual runtime instead of trusting PATH order alone.

Activation changes the current shell and the environment inherited by subsequently launched child processes. It does not retroactively change unrelated processes or every terminal window. If you open another terminal, its configuration and parent process can determine a different PATH. An activation script is code; execute it only if the generated environment and its provenance are trusted and local policy permits it.

### 5.3 Activation versus runtime identity

| Shell state | Command | Expected runtime in an ordinary clean setup |
|---|---|---|
| Not activated | `python3` or another base command | Whatever approved interpreter that command actually resolves to |
| Not activated | Explicit `.venv` executable | The specified environment |
| Activated A | `python` | Normally A, subject to shell resolution; verify |
| Activated A | Explicit B executable | B (with any inherited settings still relevant) |
| Deactivated | Explicit A executable | A still exists and can be invoked |

The prompt prefix `(.venv)` is a convenience indicator, not proof. `VIRTUAL_ENV` is set by ordinary activation but may be absent when a virtual environment is used directly or may refer to a different activated environment. It is not sufficient runtime detection. Use `sys.prefix`, `sys.base_prefix`, executable and expected path together.

### 5.4 Deactivation

In supported activated shells, `deactivate` restores the saved shell state, including the previous PATH, and normally removes the activation prompt and variable. It does not delete files, uninstall packages, terminate unrelated processes, revert any earlier global configuration changes or guarantee that the previous interpreter was the system Python. The previous state might itself have used another environment. Start from a fresh trusted terminal for this lesson to minimize such ambiguity.

Only use `deactivate` if activation in that shell succeeded and the command is available. If no activation occurred, there is nothing to deactivate. If unsure about the shell state, close the dedicated practice terminal and open a fresh approved one. Existing environment files remain available.

### 5.5 VS Code interpreter selection

If the approved Python extension and appropriate environment support are available, open your own project folder in VS Code, choose the command **Python: Select Interpreter**, and select the actual `.venv` interpreter for that workspace. If it is not listed, use the available interpreter-path selection or refresh discovery if offered by your installed version. Do not change user-wide search settings or install extra extensions merely to complete this activity. If the editor asks for trust, trust only your own reviewed, authorized workspace; do not disable Restricted Mode for unknown code.

VS Code normally uses the selected environment for its Python language and run/debug features, subject to settings and overrides. Terminal auto-activation behavior depends on the installed extensions, their versions, the shell and settings. Open a new terminal after selection, inspect command resolution, and run the supplied identity fixture to confirm. The editor status bar alone does not establish what an already-open terminal or external process uses. Avoid automated environment creation commands here because they may install dependencies or select tools not intended for the exercise.

If no Python extension is available, use the approved editor for text and a separate terminal for direct invocation. Record editor-specific selection and activation evidence as pending. Do not invent a successful UI observation.

## 6. Tools, command syntax and platform-specific procedures

### 6.1 Preconditions and safety contract

Use an authorized computer, your private learning workspace and two new empty sibling directories created through an approved file manager: `module18-lesson06-a/` and `module18-lesson06-b/`. They are instructional fixtures, not additions to the original curriculum tree and not the later guided lab directory. Make sure neither is within another repository or shared/synchronized sensitive folder. If uncertain, choose a known approved location with the environment owner's guidance. Do not initialize Git in this lesson.

Use the approved Python release and executable identified in Lesson 04/05. The executable must be a suitable base installation, not a stale environment path or an unknown alias. Verify its ordinary prefixes first; a base interpreter for this exercise normally reports equal prefixes. If your only available runtime is an existing managed venv, ask the environment owner which base installation can be used; do not assume you may modify that environment or its parent. Do not expose real paths, usernames, tokens or environment dumps in shared evidence.

Check free space using the operating system's trusted storage UI. The basic exercise needs space for two generated environments and tiny text files; size varies. No GPU, cloud service, administrator access, payment, package-index access or new third-party dependencies are required. If Python lacks `venv` or its bundled pip, follow the applicable authorized distribution instructions or mark the relevant gate pending. Do not replace an OS-managed Python, use global pip installs, download random bootstrap scripts or bypass externally managed protections.

Use a fresh trusted terminal without an activated venv; identify the shell and working directory. If `PYTHONHOME` or `PYTHONPATH` is unexpectedly set, avoid proceeding with an assumed clean configuration. Use the diagnostic commands below to record presence only and seek approved guidance. Do not change global configuration. Never paste every command block at once. Stop after unexpected output, a failed step, a missing directory, a network/download prompt, an authorization warning, or evidence of unrelated files.

### 6.2 Command table — purpose and effects

| Command or operation | Purpose | Effect and safety |
|---|---|---|
| `pwd` / `Get-Location` | Identify current directory | Read-only; check actual root before relative paths |
| `ls -a` / `Get-ChildItem -Force` | Inspect directory contents including dot/hidden entries | Read-only listing; do not share private names |
| `python3 --version` (or approved explicit executable) | Report running version | Starts approved runtime, no project modification intended |
| `python3 -m venv .venv` | Run `venv` as a module and create a directory named `.venv` | Writes generated files and normally bootstraps bundled pip; fresh target only |
| `python -c "..."` | Run supplied short inspection statements | Only the provided snippets; starts a Python process |
| `python -m pip --version` | Run pip through the specified interpreter | Reports tool association if available; no package download required |
| `python -m pip list --disable-pip-version-check` | Inspect installed distribution inventory | Read-oriented; disables pip's version-check request for this command |
| `python -m pip check` | Inspect declared dependency consistency | No installation; not a complete security or runtime test |
| Activation script | Adjust the current shell's environment | Changes shell-local state; permitted only for trusted generated environment |
| `deactivate` | Restore activation-saved shell state | Does not remove environment files |

In the table `python` and `python3` are generic explanatory command names. The runnable commands in the following sections deliberately use the intended executable. A version or package inspection command can start code from the approved environment, so do not run it on an unknown or compromised installation.

### 6.3 Select and verify the base command

**Linux/macOS — Bash or zsh:**

```bash
pwd
ls -a
command -v python3
python3 --version
python3 -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"
```

- `command -v` reports the shell's resolution for a name; it can report an alias/function as well as an executable. Verify it is the approved interpreter from the earlier lesson before invocation.
- `--version` reports the runtime release. `-c` executes the supplied short Python inspection code. Semicolons separate the three print statements; `import sys` loads the system-information module.
- If `python3` does not select your approved base, do not run the creation command under that name. Substitute the quoted verified absolute path for the executable portion. Do not paste invented example paths literally.

Check only whether potentially relevant inherited variables are set:

```bash
if [ "${PYTHONHOME+x}" = x ]; then printf 'PYTHONHOME is set\n'; else printf 'PYTHONHOME is not set\n'; fi
if [ "${PYTHONPATH+x}" = x ]; then printf 'PYTHONPATH is set\n'; else printf 'PYTHONPATH is not set\n'; fi
```

These Bash/zsh parameter expansions detect whether a variable exists, including when its value is empty, without printing the value. They do not modify settings. A set variable is a reason to understand its provenance, not automatic proof of a problem.

**Windows — PowerShell:**

```powershell
Get-Location
Get-ChildItem -Force
Get-Command python -All
```

`-All` lists matching commands, including potential aliases or application entry points. If `python` was verified in Lesson 04/05 to resolve to the already installed approved base, and does not trigger an installation, run:

```powershell
python --version
python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"
```

If `python` resolves elsewhere, invoke the verified base executable path using PowerShell's `&` operator and quotes around the actual path. The `py` command may be a legacy launcher or newer install manager. Some newer manager commands can automatically install a runtime if none is installed; do not invoke them speculatively. Only use `py` for the exercise if the installed manager/launcher and selected existing runtime were verified in Lesson 04/05 and no download is triggered. An illustrative absolute executable path is not a command to copy literally.

```powershell
Test-Path Env:PYTHONHOME
Test-Path Env:PYTHONPATH
```

These check the presence of the environment-variable items without printing their contents. Do not modify them in this lesson. If the results or interpreter identity are unexpected, stop at this checkpoint. The intended base prefix comparison is equal in our ordinary setup; do not assume that all Python providers have identical layout.

### 6.4 Create and inspect the environment — Linux/macOS

From the verified new empty project A root (once the preceding base selection is correct):

```bash
python3 -m venv .venv
```

`-m` runs the named Python module; `venv` is the module name; `.venv` is the relative output directory. If your verified command is an explicit absolute interpreter path, use that instead of `python3`. Stop if `.venv` already exists, including if it is a link. Never rerun creation into an unknown or previously used target. A successful return status is not enough: inspect and verify the generated environment before using it.

```bash
ls -a
ls -a .venv
ls -a .venv/bin
cat .venv/pyvenv.cfg
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
./.venv/bin/python -m pip --version
./.venv/bin/python -m pip list --disable-pip-version-check
./.venv/bin/python -m pip check
```

`ls -a` includes dot entries; `cat` displays the specified small text file; `./` denotes a relative path from the shell's current directory. `!=` means not equal. The prefix comparison should print `True` in the expected normal venv. Verify the actual prefix is the intended `.venv` location, the base matches the approved runtime, and pip's reported module location is associated with this environment. The pip inventory may include bundled tools and may differ across Python releases. Do not expect a universally empty package list or a particular pip release. The `pip check` result should report no unsatisfied declared dependencies in a healthy fresh environment. If pip is missing, record that separately; a functioning interpreter alone is not the full lab gate.

### 6.5 Create and inspect the environment — Windows PowerShell

From the verified new project A root, use one of the approved base commands only. For a verified `python` command:

```powershell
python -m venv .venv
```

If the verified installed launcher selects the approved existing base without downloading anything, the equivalent may be `py -m venv .venv`. If neither command resolves appropriately, use the verified explicit executable path. Do not run both creation commands. Stop if the target already exists or there is a download prompt.

```powershell
Get-ChildItem -Force
Get-ChildItem -Force .\.venv
Get-ChildItem -Force .\.venv\Scripts
Get-Content -LiteralPath .\.venv\pyvenv.cfg
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix); print(sys.prefix != sys.base_prefix)"
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip list --disable-pip-version-check
& .\.venv\Scripts\python.exe -m pip check
```

`-Force` for the listing includes hidden entries; it is not a command to overwrite anything. `Get-Content -LiteralPath` reads the named configuration file without wildcard interpretation. `&` invokes the executable; `.\` is a relative path from the current directory. The expected runtime and pip evidence is the same in principle as Linux/macOS, while Windows paths and generated scripts differ. Do not manually replace Windows executables with Unix executables or vice versa.

### 6.6 Optional activation and verification

Use one platform-appropriate activation command only, after successful direct inspection. Run this in the dedicated practice terminal, not a shared or production shell. Record the base command resolution and runtime before activation so you can compare afterward.

| Platform / shell | Activation command | Typical deactivation |
|---|---|---|
| Linux/macOS — Bash or zsh | `source .venv/bin/activate` | `deactivate` |
| Windows — PowerShell | `.\.venv\Scripts\Activate.ps1` | `deactivate` |
| Windows — Command Prompt (cmd.exe) | `.venv\Scripts\activate.bat` | `deactivate` |

`source` executes the generated shell script within the current Bash/zsh shell. PowerShell and Command Prompt use their own scripts. Do not run a Bash activation script in PowerShell or a PowerShell script in Command Prompt. If PowerShell policy blocks `Activate.ps1`, do not weaken the policy, use an execution-policy bypass or elevate privileges. Direct invocation remains available. Record activation pending/blocked rather than claiming it succeeded.

After successful activation in Bash/zsh:

```bash
command -v python
python -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
python -m pip --version
deactivate
command -v python3
```

After successful activation in PowerShell:

```powershell
Get-Command python -All
python -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
python -m pip --version
deactivate
Get-Command python -All
```

In Command Prompt, after successful activation, `where python` lists matching executable paths and `python -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"` checks actual runtime identity. `where` is the Windows command in cmd.exe; in PowerShell use `Get-Command`, since `where` can be an alias for a different operation. If using cmd.exe, use its native executable path `.venv\Scripts\python.exe` for direct invocation. Do not reuse PowerShell's `&` syntax. The full guided tracks below use PowerShell or Bash/zsh; cmd.exe activation is optional awareness.

Check actual interpreter selection again after deactivation using the previously approved base invocation. It should match the earlier shell resolution if no unrelated changes occurred. A generic `python` may be unavailable after deactivation; this is not proof that the base interpreter was removed. Direct invocation of `.venv` still works.

**WSL note:** If WSL is already installed and authorized, use its Linux Python and Linux shell instructions in a private Linux workspace. Do not mix Windows-generated environments with WSL environments. No WSL, VM or container installation is required.

## 7. Guided practical activity — Create, inspect and recreate a minimal environment

### 7.1 Objective and tools

Create a normal isolated environment for project A, establish its identity, optionally compare activation, then reconstruct the same supplied dependency-free program in a separate project B with a newly created environment. This is a lesson-level guided activity, not the later integrated laboratory or assessed project.

Required for the full local track: an authorized private workspace, trusted file manager/editor, Bash/zsh or PowerShell, a verified compatible base CPython with `venv` and pip bootstrapping support, enough measured free storage. VS Code with its approved Python extension is useful but not required for the core terminal activity. No external libraries are installed; no package upgrades, network calls or Git changes are necessary.

**Access alternatives:** If you have only an approved plain text editor and terminal, perform the same direct invocation steps; mark VS Code-specific live verification pending. If Python works but pip bootstrapping is unavailable, stop after the failure and record actual state; an authorized owner can arrange an appropriate installation later. If a normal environment can be created but pip is unavailable, you may inspect and run the supplied standard-library fixture, while the pip gate remains pending. If you have no authorized Python access, complete the supplied reasoning table in §10 using paper. That supports conceptual learning, not live creation or execution mastery.

### 7.2 Step 1 — Prepare two independent workspaces

In the private learning area established earlier, use the file manager to create a new parent directory and two new empty child project directories. Choose a different unused parent name if the example is already present. Do not delete or reuse prior lesson folders.

```text
module18-lesson06-practice/
├── module18-lesson06-a/
└── module18-lesson06-b/
```

Open A in the approved editor. Open a fresh trusted terminal in A. Verify the actual current directory, list entries including hidden/dot files, and confirm `.venv` is absent. Do the base identity and inherited-variable checks in §6.3. Record the approved interpreter release, executable, current prefix and base prefix privately. If using an editor whose terminal auto-activates an environment, use a separate fresh terminal for the base inspection or a verified explicit base path; do not unknowingly create from an unrelated interpreter.

### 7.3 Step 2 — Supply the identity inspection program

Create `environment_identity.py` in A using the editor, with the following provided content. Save the file and verify its name. Do not modify the program before the initial run. This program uses only standard-library modules and performs no file writes, package installations or network calls itself.

```python
import sys
import sysconfig

print("Python version:", sys.version.split()[0])
print("Executable:", sys.executable)
print("Current prefix:", sys.prefix)
print("Base prefix:", sys.base_prefix)
print("Virtual environment:", sys.prefix != sys.base_prefix)
print("Default package directory:", sysconfig.get_path("purelib"))
print("Identity fixture completed")
```

Explanation, without assuming programming knowledge:

| Code | Meaning |
|---|---|
| `import sys` | Makes runtime system information available |
| `import sysconfig` | Makes Python installation-path information available |
| `sys.version.split()[0]` | Selects the first whitespace-separated part of the version string, sufficient for our normal version illustration |
| `print(...)` | Writes information to standard output |
| `sys.prefix != sys.base_prefix` | Compares two prefixes and produces a Boolean result |
| `sysconfig.get_path("purelib")` | Reports the default pure-Python package location for the active scheme |
| Last print | A simple expected completion marker, not a complete health check |

No syntax memorization or independent programming is required. The script is supplied to observe real runtime state. Do not use it to infer whether a specific distribution is installed or safe.

If the verified base command is `python3` (Linux/macOS) or `python` (PowerShell), run the corresponding `python3 environment_identity.py` or `python environment_identity.py` from A. Otherwise use the already verified base path. The expected ordinary base result has matching prefixes and `False`. Record actual results separately. If the base command instead reports a venv, reassess base identity before creation; do not assume the current shell is clean. The final marker is expected only if the process completes the supplied program normally.

### 7.4 Step 3 — Create A's environment and inspect it

Follow exactly one creation track in §6.4 or §6.5, after confirming the destination is new. Inspect `pyvenv.cfg`, generated executable and package directories, and check pip association and consistency. If creation failed partway, do not treat the partial directory as a known-good environment. Preserve failure information and choose a new authorized empty project location after the underlying issue is resolved. Do not blindly overwrite, repair or delete the partial directory.

Record the `include-system-site-packages` setting. Expect `false` for the default command. A newly created environment may contain pip and release-specific bundled packages; it need not be empty. If the configuration says `true` or points to an unexpected base, stop and investigate rather than edit the file to force the expected result.

### 7.5 Step 4 — Execute directly and interpret output

From project A, without activating it first, execute the supplied fixture with the environment's Python.

Bash/zsh:

```bash
./.venv/bin/python environment_identity.py
echo $?
```

PowerShell:

```powershell
& .\.venv\Scripts\python.exe environment_identity.py
$LASTEXITCODE
```

In Bash/zsh, `$?` is the most recent command's status. In PowerShell, `$LASTEXITCODE` reports the exit code of the last native program in this usage. Read it immediately following the completed Python invocation, before unrelated commands. If the executable did not start (for example, the path was wrong), do not assume a displayed old PowerShell value describes a successful run. Full process-output and status semantics are studied in Lesson 14.

Example output (ILLUSTRATIVE, redacted paths; not a transcript from your workstation):

```text
Python version: 3.13.5
Executable: /work/a/.venv/bin/python
Current prefix: /work/a/.venv
Base prefix: /example/approved/python
Virtual environment: True
Default package directory: /work/a/.venv/lib/python3.13/site-packages
Identity fixture completed
```

The expected immediate status is `0` if the fixture completes successfully. Verify separately that the output matches the intended environment. If the prefix points to B, an old project or the base, the identity objective fails even if the status is zero. Expected output values and actual results must remain distinct in your notes.

| Observation | Expected for A | Interpretation if unexpected |
|---|---|---|
| Version | Compatible with the verified base, normally same release | Recheck creation command and actual runtime |
| Executable | Entry point associated with A's `.venv` | Wrong invocation or unexpected layout |
| Current prefix | A's `.venv` | Wrong environment or runtime configuration |
| Base prefix | Approved originating base | Wrong base or unexpected configuration |
| Prefix inequality | `True` | Reassess actual invocation and configuration |
| Default purelib location | A-specific package location | Unexpected scheme or runtime configuration |
| Completion marker and status | Marker present, status `0` | Script execution issue or output-contract mismatch |

If the environment's executable path is a symlink, inspect it as a link without replacing it or invoking its resolved base target in place of the environment entry point. Compare environment prefixes and actual package locations instead of assuming that linked executables cannot provide isolation.

### 7.6 Step 5 — Compare activation and editor selection

First show that the direct invocation passed before activation. Then, if policy and shell support allow, follow §6.6 to activate A and run the same fixture using the normal `python` command. Verify the executable, prefixes and pip path. Compare the actual results to the direct invocation. They should describe the same environment in an ordinary correctly resolved shell. If `python` resolves elsewhere, diagnose the command lookup using Lesson 05. Do not alter global PATH.

Deactivate after successful activation; inspect the prior base resolution again and run the explicit A executable once more. A continues to work without an activated shell. If activation is blocked, show direct-invocation evidence and record the blocked optional demonstration. The conceptual activation explanation still matters.

If the approved VS Code Python extension is available, select A's interpreter as described in §5.5. Run the saved provided file using the applicable Python extension run command only if the editor configuration and workspace are trusted. Inspect its output; open a fresh integrated terminal and inspect that shell independently. If no extension or approved UI access exists, use a terminal and mark editor-specific observations pending. Do not use a third-party run button whose execution behavior you cannot identify.

Record a comparison table with actual results:

| Invocation context | Intended interpreter | Actual executable (redacted) | Actual current prefix | Result |
|---|---|---|---|---|
| Base before creation | Approved base | To be observed | To be observed | PENDING |
| Direct A, not activated | A | To be observed | To be observed | PENDING |
| Activated A, optional | A | To be observed | To be observed | PENDING |
| After deactivation, optional | Prior shell state | To be observed | To be observed | PENDING |
| Explicit A after deactivation | A | To be observed | To be observed | PENDING |
| Editor Python run, if available | A | To be observed | To be observed | PENDING |
| Fresh integrated terminal, if available | Verify actual resolution | To be observed | To be observed | PENDING |

### 7.7 Step 6 — Recreate in project B, without copying A's environment

Leave A intact. Close its dedicated terminal if necessary and open a new approved terminal in the separately created empty B directory. Verify the current root, check hidden files and confirm there is no `.venv`. Use the same previously verified base interpreter as for A, not A's active command. Copy only the supplied source file text or recreate `environment_identity.py` from §7.3. Do not copy `.venv`, generated scripts, `pyvenv.cfg`, package directories or prior evidence as if it were new.

Create B's `.venv` using the applicable command from §6.4 or §6.5. Repeat the configuration, prefix, pip and fixture checks in B. Use the direct B executable from B's root. Capture its status immediately. Compare sanitized outputs from both projects.

```text
module18-lesson06-practice/
├── module18-lesson06-a/
│   ├── environment_identity.py
│   ├── README.md                  # optional practice record
│   └── .venv/                     # generated independently
└── module18-lesson06-b/
    ├── environment_identity.py
    ├── README.md                  # optional practice record
    └── .venv/                     # generated independently
```

The two environment prefixes and default package directories should be distinct, while the base prefix and release should normally match. Both should report `True` for the prefix inequality and print the completion marker. If both have healthy bundled pip, inspect their inventories individually. Do not assume equal pip version or distribution lists proves identical full behavior. These checks establish independent installation contexts and a repeatable minimal standard-library workflow. They do not demonstrate that incompatible third-party packages were actually installed, resolved or tested. That is not required for this lesson.

### 7.8 Step 7 — Evidence, notes and cleanup

In a private learning note, record date, OS/shell, approved base version, sanitized path labels, commands actually executed, expected/observed results, environment configuration setting, actual A/B prefix and package-path comparisons, pip association, optional activation/editor outcomes and unresolved issues. Do not copy entire PATH, environment variables, credential-bearing output or private filenames. Keep raw sensitive outputs private; replace personal prefixes consistently with labels such as `[private-root]/A/.venv` while preserving distinctions.

Use the evidence categories established in the module: OBSERVED for actually performed inspection or execution; EXPECTED for predictions; ILLUSTRATIVE for fictional examples; SUPPLIED for provided fixtures; PENDING where access or proof is missing. If an output differs, preserve the observation and revise your interpretation. Do not change a recorded result to make it match the answer key.

Retain A and B until evidence is reviewed or until you no longer need the practice. Deactivate if activated and close the practice terminals. When cleanup is authorized, inspect the exact created disposable folders through the file manager, preserve any unique notes or source, and remove only known generated state you explicitly intend to discard. Prefer the OS's ordinary recycle/trash facility where supported; recovery is not guaranteed. Never use recursive deletion commands, administrator privileges, or unknown `.venv` locations for cleanup. You can leave the environments intact for now. Do not use either as the later integrated lab's environment; that lab requires a fresh setup.

## 8. Engineering applications, best practices and trade-offs

### 8.1 Real-world applications

| Engineering discipline | Scenario | Value of verified environment isolation | Additional requirements beyond this lesson |
|---|---|---|---|
| Software/backend engineering | Two services need different framework versions | Avoid accidental cross-project package changes | Tests, deployment configuration, security reviews |
| Data engineering | Pipeline workers need controlled client-library versions | Investigate behavior against the intended dependency context | Data access controls, pipeline orchestration, schema validation |
| DevOps/platform engineering | A local automation tool and application need distinct dependencies | Explicit executable selection supports predictable execution | Build/release pipelines, system-level isolation, service identities |
| Machine learning | Training experiments use different library versions | Prevent a local library upgrade from silently changing another experiment | Data/model tracking, native library and GPU compatibility |
| MLOps | Training and inference projects have different dependencies | Establish separate local runtime contexts for validation | Build artifacts, environment manifests, deployment verification |
| AI engineering | A retrieval prototype and API integration have different SDK needs | Keep package changes scoped and easier to troubleshoot | Credentials, evaluation, production isolation and cost controls |

A working local venv is valuable evidence about a development context. It is not by itself a production deployment architecture, a reproducible model experiment, a secured runtime, or evidence of application correctness.

### 8.2 Recommended defaults and reasoning

| Practice | Why it helps | Trade-off or limitation |
|---|---|---|
| One ordinary environment per project | Clear ownership of installed dependencies | Repeated package files consume storage |
| Use approved compatible base Python | Reduces version/provenance ambiguity | A change to the base may require environment recreation |
| Explicit interpreter invocation for checks | Makes the execution target unambiguous | Paths can be platform- and project-specific |
| Activation for convenience when permitted | Shorter commands during interactive work | Shell state may differ across terminals; aliases may interfere |
| Use default package isolation | Reduces contamination from shared installed packages | Some legitimate specialized workflows intentionally share packages; not needed here |
| Record interpreter and package-tool identity | Supports investigation and handoff | Requires maintaining accurate notes, not just a prompt screenshot |
| Recreate from compatible inputs | Avoids brittle absolute paths and generated files | Rebuilding requires available compatible runtime and artifacts |
| Keep generated directories out of version control | Prevents large, local, nonportable state from entering history | Source, dependency declarations and reconstruction instructions must be retained separately |
| Minimize dependency and tool installations | Reduces configuration, supply-chain risk and resource use | Some later tasks legitimately require additional reviewed dependencies |

Do not treat a `venv` as universally better than all other environment management systems. It is suitable here because the task needs a lightweight project-local context for an existing Python and dependency-free supplied code. Other tools may manage Python versions, native dependencies or project workflows differently. Learn their documented capabilities later before choosing one.

### 8.3 Resource, security and reproducibility boundaries

Virtual environments generally require less setup than separate OS installations, but do not impose memory, CPU, GPU or disk limits on a running process. Installing many large numerical or ML distributions into multiple environments can consume substantial disk space. The lesson's two small environments use no additional third-party libraries. Measure available space rather than assuming a fixed environment size. Close unnecessary editors or processes if authorized; do not change system services.

Use a venv with a supported Python version and approved installation source. Do not download dependencies simply because an import error mentions their name. Do not assume package installation inside a venv makes the package trustworthy. Do not put passwords or `.env` files containing real credentials inside `.venv`; ignoring or deleting the directory does not establish that sensitive information was never copied or exposed. Credentials belong in appropriate approved mechanisms discussed later.

## 9. Evidence-based troubleshooting

### 9.1 Diagnostic method

Establish the intended result before investigating. Identify the exact project root, platform, shell, expected interpreter and operation. Inspect relevant read-only evidence. Form one plausible explanation, choose the smallest safe correction, and verify the same objective again. Do not change many settings at once. Record failures and what was actually fixed.

```text
Expected project + approved interpreter
                  |
                  v
   Inspect root, executable and runtime identity
                  |
                  v
   Compare prefix, config and package association
                  |
        +---------+---------+
        |                   |
     Match              Mismatch
        |                   |
   Check specific       Identify likely cause
   behavior             and smallest safe action
        |                   |
        +---------<---------+
                  |
            Verify and record
```

### 9.2 Common failures and safe responses

| Symptom | Plausible explanations | First evidence | Safe action and verification |
|---|---|---|---|
| `python3` / `python` not found | Command absent, wrong PATH, wrong shell, unavailable installation | Approved inventory, command discovery | Use verified existing explicit path, or mark pending for authorized setup. Do not install randomly. |
| Windows opens an installation prompt | Store alias or manager selecting a missing runtime | Lesson 04 inventory and command identity | Cancel and use approved installed path. No automatic download for this lesson. |
| `No module named venv` | Minimal/distribution-specific Python, unsupported build, wrong interpreter | Base identity, applicable OS package information | Ask owner for approved distribution component. Do not use random bootstrap commands. |
| `ensurepip` missing or venv creation fails | Missing bootstrap support, permissions, storage, incomplete target | Original error, root, tool versions, available disk | Resolve authorization/dependency with approved route; use a new empty target; mark pip gate pending if unavailable. |
| `.venv` already exists | Prior attempt, unrelated project state, link or generated directory | File-manager inspection and ownership | Stop; choose a new known empty project. Do not use `--clear`. |
| PowerShell script blocked | Effective execution policy or organizational controls | Error, shell and successful direct Python inspection | Use direct executable instead if authorized; do not change policy. Record optional activation pending. |
| Activation appears successful but `python` wrong | Alias, function, shell configuration, other editor auto-activation | Command resolution and `sys.executable` | Use verified direct environment path; inspect new shell; do not change global PATH. |
| Prompt has no `(.venv)` | Prompt customization, direct invocation, activation failed | Runtime prefix and actual path | Use actual identity checks. Prompt text is not an authoritative gate. |
| Prefix inequality is `False` | Base interpreter ran, unexpected startup config, damaged environment | Executable, config, known base and invocation flags | Recheck path, use ordinary invocation, seek help for inherited configuration; recreate safely if justified. |
| Prefix inequality is `True` but wrong prefix | Another venv selected | Compare against intended A/B root | Invoke the correct entry point explicitly and reverify. |
| Pip reports location outside the expected environment | Wrong runtime, shared package paths, inherited configuration, missing local pip | Interpreter identity, `pyvenv.cfg`, pip output, variable presence | Avoid installing; diagnose with owner, recreate cleanly when appropriate. |
| `pip check` reports a dependency issue | Installed metadata inconsistent, unexpected initial state | Capture sanitized diagnostic and inventory | Do not install or force-upgrade to hide it. Investigate in Lesson 07 or with owner. |
| Editor selects A but terminal runs base | Terminal created earlier, auto-activation disabled or blocked, shell resolution | UI selection, new terminal, actual runtime output | Direct invocation or correct workspace selection/new terminal; verify independently. |
| Environment stopped working after being moved | Absolute paths, missing base, incompatible platform | Original location and approved base availability | Recreate in the intended new location from compatible inputs; preserve source and notes. |
| Same version but missing import | Wrong environment, different installed packages, import-path issue | Actual executable, prefix, package inventory | Determine environment before changing dependencies; Lesson 07 handles installation. |

Never infer from a single error message that the OS is damaged. Never run system-level reinstall commands, modify `pyvenv.cfg`, elevate permissions, use `sudo pip`, force an externally managed installation, disable security controls or execute downloaded scripts as a first response. If there is a suspected compromise, unexpected unknown executable, credential exposure, permission violation or risk to unique files, stop the activity and contact the appropriate owner. A pending learning gate is preferable to an unsafe workaround.

### 9.3 Worked diagnostic scenarios

**Scenario A (ILLUSTRATIVE):** You created `.venv`, but `python -c ...` reports the base executable and matching prefixes. The explicit `.venv` executable reports the intended current prefix and `True`. Conclusion: the environment can execute directly; ordinary name resolution is not selecting it. Activation may be absent or a shell rule may override it. The smallest safe action for a single run is explicit invocation. This does not prove editor alignment.

**Scenario B (ILLUSTRATIVE):** Both project A and B report Python 3.13.5. A's prefix is `/work/a/.venv`, B's is `/work/b/.venv`, and their purelib paths differ. Conclusion: they share a compatible base release but have independent default installation contexts. Do not infer that particular conflicting packages were installed.

**Scenario C (ILLUSTRATIVE):** PowerShell refuses to run `Activate.ps1`, but `& .\.venv\Scripts\python.exe --version` runs the verified approved environment. Conclusion: activation is blocked, while direct invocation works for that command. Continue only with approved direct invocations and record the optional demonstration as blocked. Do not weaken the policy.

**Scenario D (ILLUSTRATIVE):** The fixture prints its final marker and exits 0, but its `Current prefix` points to an older unrelated environment. The intended identity contract failed. Preserve the output, inspect the actual command, re-invoke the correct environment and recheck all identity fields. Successful execution alone does not establish the engineering objective.

## 10. Independent practice and evidence collection

### 10.1 Independent practical challenge

Complete after guided practice, without copying its recorded results. Use two fresh sibling directories if resources and authorization allow; alternatively reuse the known A and B environments for a read-only independent identity investigation and mark independent creation pending. Do not overwrite the guided environments.

1. Before touching a terminal, draw a file tree for the source, configuration, interpreter and environment-specific installed packages. Identify which files are source versus generated state.
2. Locate your approved base executable and predict its prefix comparison. Verify and record the actual result.
3. Create a new default `.venv` in a known empty authorized practice folder. Inspect its configuration and confirm the expected package visibility setting.
4. Run the supplied fixture using the explicit environment interpreter with no activation. Capture status and verify the actual prefix matches the intended folder.
5. Explain how you would identify pip's environment association and check dependency metadata without installing anything. Perform the inspection using the actual environment if available.
6. If allowed, activate and then deactivate in one fresh practice terminal. Predict and compare command resolution before and after. If blocked, explain why direct invocation is adequate for the core task and label activation pending.
7. Recreate the same fixture in a new directory without copying generated state. Compare both environments and explain why the same Python version is insufficient evidence of identical environments.
8. Diagnose a supplied editor/terminal mismatch using the smallest safe corrective action. Explain what evidence would remain pending if the editor cannot be used.
9. Write a short handoff record: interpreter provenance, environment identity, core evidence, optional gates and limitations. Explain exactly why no security-sandbox claim is justified.

### 10.2 Supplied paper exercise for limited access

These are fictional records, not actual command outputs. Consider project C, intended prefix `/learn/c/.venv`.

| Record | Version | Executable | Current prefix | Base prefix | Pip module location |
|---|---|---|---|---|---|
| R1 | 3.13.5 | `/tools/python/bin/python3` | `/tools/python` | `/tools/python` | `/tools/python/lib/python3.13/site-packages/pip` |
| R2 | 3.13.5 | `/learn/c/.venv/bin/python` | `/learn/c/.venv` | `/tools/python` | `/learn/c/.venv/lib/python3.13/site-packages/pip` |
| R3 | 3.13.5 | `/learn/d/.venv/bin/python` | `/learn/d/.venv` | `/tools/python` | `/learn/d/.venv/lib/python3.13/site-packages/pip` |

Without using commands, classify the base, the intended environment and the unintended environment. If the editor is configured for C but its existing terminal produces R3, propose an appropriately scoped diagnostic. Identify which records would produce `True` for the prefix comparison and explain why that Boolean is insufficient to distinguish C from D.

**Self-check:** R1 is the illustrated base; R2 is the intended environment; R3 is another environment. R2 and R3 both produce `True`. Inspect terminal resolution and invoke the verified C executable directly from the authorized project. Check UI selection separately. The supplied table does not prove any real environment was created or executed.

### 10.3 Evidence template

| Field | Your entry |
|---|---|
| Activity/date and OS/shell | |
| Authorization and workspace root (redacted) | |
| Approved base release and executable (redacted) | |
| A or independent environment root | |
| `include-system-site-packages` observation | |
| Current/base prefix comparison and paths | |
| Default package location | |
| Pip association, inventory and dependency check | |
| Supplied fixture expected/actual status and key output | |
| Activation before/after (or pending) | |
| Editor selection/run evidence (or pending) | |
| Independent recreation and comparison | |
| Evidence category and outcome | |
| Remaining limitation and next authorized action | |

Record evidence per operation, not just a single combined success claim. Use sanitized excerpts of actual output if sharing; retain exact private observations separately. Never submit real credentials or a complete environment dump. Where a step is unavailable, explain the specific access or compatibility blocker and what observation would be needed to resolve it.

## 11. Knowledge assessment — 24 questions

Attempt the questions before opening the answers. Explain the reason for each answer, not just the term.

1. What is a Python virtual environment, and why might two projects need different ones?
2. What is a base interpreter? Does `venv` install a completely independent operating system?
3. Why can two environments have the same Python version yet different installed libraries?
4. What is the difference between a standard-library module and a third-party distribution?
5. What does `python3 -m venv .venv` mean? Which part identifies the output directory?
6. Which configuration file is normally created at the root of a standard venv?
7. What does `include-system-site-packages = false` mean, and why does it not guarantee every external import is impossible?
8. Which directory normally contains the interpreter entry point on Linux/macOS, and which on Windows?
9. Why might a venv's Python executable be a link or a launcher rather than a full independent copy?
10. What do `sys.prefix` and `sys.base_prefix` describe in an ordinary venv?
11. If `sys.prefix != sys.base_prefix` is `True`, does that prove you are using the intended project's environment? Explain.
12. Does creating a venv restrict access to files outside the project or block network access?
13. What does the `source .venv/bin/activate` command generally change in Bash/zsh?
14. Is activation required to run the environment's Python executable?
15. Why can the `(.venv)` prompt or `VIRTUAL_ENV` variable be misleading as runtime identity evidence?
16. What does deactivation restore? Does it delete packages or the environment directory?
17. What should you do if PowerShell refuses to execute the generated activation script?
18. Why use the intended Python executable with `-m pip --version` rather than a bare `pip` command?
19. Does a successful `pip check` establish that every installed package is safe and the application will work?
20. Why should you not create a normal practice environment with `--system-site-packages` or `--upgrade-deps` here?
21. Why is recreating an environment in a new location normally more reliable than copying its directory?
22. The editor is configured for A but its terminal runs base Python. What independent checks and safe actions are appropriate?
23. The fixture prints its final marker and exits 0 but its prefix is another project's venv. Has the intended identity objective passed?
24. What does the successful dependency-free recreation exercise demonstrate? What does it not demonstrate if no third-party packages were installed?

### 11.1 Answer key

1. A directory-based runtime context with its own ordinary package installation locations. Separate projects may require incompatible dependency versions; separate contexts reduce accidental interference.
2. The approved existing Python installation underlying the new environment. `venv` does not install a guest OS or create a separate OS user.
3. Both can use the same base runtime release while having distinct environment prefixes and `site-packages` locations.
4. The standard library is supplied with Python. A third-party distribution is packaged separately for installation; distribution names and import names may differ.
5. Run the standard-library module named `venv` through the approved `python3` command. `.venv` is the relative destination directory from the shell's current location.
6. `pyvenv.cfg`, which records environment configuration including base-installation information and package visibility.
7. Normal base/system site directories are not automatically included under ordinary settings. Other permitted import paths, inherited configuration or import mechanisms can still make external code available.
8. `bin/` on Unix-like systems, `Scripts/` on native Windows, with appropriate executable names.
9. It relies on an existing base installation; platform-specific links, copies or redirector executables are valid implementation choices.
10. The current environment prefix and the underlying base Python installation prefix. They normally differ when using the environment interpreter.
11. No. It identifies a virtual-environment-style prefix distinction in ordinary operation, not which project. Compare the actual executable and prefix against the intended root.
12. No. A venv changes Python dependency context, not OS authorization or network policy. Untrusted code can still act with applicable process permissions.
13. It executes the trusted activation script in the current shell, typically prepending `.venv/bin` to PATH, setting activation state and adjusting the prompt. Verify resolution; unrelated processes are not reconfigured.
14. No. Use the known environment executable directly, for example `./.venv/bin/python` from its Unix-like project root.
15. Prompt changes and environment variables describe shell state or customization. Direct invocation can use a venv without them, and another explicit invocation may select a different runtime.
16. It restores activation-saved shell state, typically the previous PATH and prompt. It does not delete generated files, uninstall packages or undo unrelated modifications.
17. Keep the policy intact. If permitted, invoke the trusted `.venv` Python executable directly; record activation blocked/pending. Escalate if execution itself is unauthorized.
18. It runs pip as a module of the specified interpreter and reports its association. A bare command may resolve to another environment. This is not a guarantee for every possible pip configuration or installation option.
19. No. It checks installed distributions' declared dependency consistency, not application correctness, vulnerability status or package trust.
20. The first option deliberately includes base/system site packages, reducing the intended separation. The second can upgrade bundled tools using package sources, creating unnecessary network and state changes for this exercise.
21. Environment entry points and scripts may contain absolute paths, and dependencies can depend on a base interpreter and platform. Recreate from compatible inputs instead of relying on a copied directory.
22. Inspect the actual workspace, editor selection, terminal command resolution and runtime executable/prefix. Use the verified explicit environment path, or a newly opened correctly configured terminal. Avoid global PATH edits and verify actual execution separately from UI selection.
23. No. The process completed, but its identity contract failed. Use the intended explicit executable and compare actual prefix and output again.
24. It demonstrates selected repeatable environment creation, distinct default installation contexts and supplied standard-library behavior. It does not demonstrate arbitrary dependency resolution, identical cross-platform behavior, security isolation, GPU compatibility or installation of conflicting package versions.

**Formative target:** at least 20 of 24 answers correct, including questions 7, 11, 12, 14, 15, 17, 19, 20, 21, 23 and 24. This is a proposed lesson-level revision threshold, separate from the original module assessment rubric. Revisit incorrect safety and identity distinctions, then solve an equivalent scenario independently.

## 12. Mastery verification and curriculum transition

### 12.1 Mastery checklist

| Capability | Required verification evidence |
|---|---|
| Dependency isolation concept | Explain the two-project conflicting-library scenario and why the environments remain distinct. |
| Architecture | Draw base Python, configuration, entry point, standard library and environment package locations. |
| Safe preparation | Authorized private root, new absent target, compatible verified base, no unsafe settings changes. |
| Create and inspect | Actual fresh `venv`, readable config and default isolation setting; no unknown state overwritten. |
| Verify runtime identity | Actual executable, current and base prefixes, inequality, version and intended package location. |
| Direct execution | Supplied fixture run with correct explicit executable, expected identity and immediate status. |
| Pip association | Actual interpreter-bound pip version and consistency inspection, or a documented pending blocker. |
| Activation distinction | Correct explanation; optional before/after evidence where policy permits, or documented limitation. |
| Editor alignment | Actual relevant VS Code selection/run and terminal identity if available; pending if unavailable. |
| Independent recreation | Fresh second environment, distinct prefixes/package paths and matching minimal behavior without copying generated state. |
| Security reasoning | Explain why isolation does not establish a security sandbox or trust in packages. |
| Troubleshooting and documentation | Diagnose one mismatch safely; record evidence classes, limitations and the next authorized action. |

Use PASS only when a capability's required conceptual understanding and applicable evidence agree. REMEDIATE means revise the explanation or fix the specific problem safely and retest. PENDING means access, authorization or required actual evidence is missing. STOP means an unexpected trust/safety issue requires appropriate resolution. Optional live activation or editor-specific checks do not prevent practising direct terminal invocation, but must not be reported as observed when unavailable. If you cannot create, inspect, directly execute and recreate the normal local environment, practical mastery of this lesson remains pending even if conceptual answers are correct. No score overrides a safety or evidence-integrity failure.

### 12.2 Teach-back exercise

Without notes, explain this sequence: the approved base Python runs its `venv` module; the tool generates local configuration, interpreter entry points and package directories; Python uses the environment's runtime prefixes and default package scheme; activation merely adjusts shell selection; an editor can select independently; separate environments reduce dependency conflicts but share the underlying OS permissions and base runtime; a fresh reconstruction is preferred over copying generated state. Explain how you would prove you are running A, not B, even if both report the same release and prefix inequality.

Retain your sanitized evidence and learning notes. You have learned to create and verify a normal project-local Python environment and explain its limits. You have not yet learned to resolve arbitrary dependencies, use `uv` project workflows, construct dependency lockfiles, or certify complete workstation readiness. Those are later topics. Do not skip the integrated capstone or applicable downstream stage requirements.

### 12.3 Next scheduled file

`07-pip-uv-and-package-manager-roles.md`

The next lesson builds on this verified environment identity to distinguish installation tools, dependency resolution and package-management workflows. Do not install additional packages or tools in advance merely to prepare for it. Continue only when instructed.

**End of Lesson 06.**
