# Lesson 04 — Install and Verify Python Interpreter from Trusted Source

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**File:** `04-install-and-verify-python-interpreter-from-trusted-source.md`

## 1. Orientation, learning objectives and prerequisites

In Lessons 01–03, you learned that the editor saves source files, the shell launches commands, a workspace organizes your work, and extensions add editor functionality. None of those facts establishes that a suitable Python runtime is installed. This lesson closes that gap: identify an existing interpreter, decide whether it meets your needs, obtain one from an authorized source only if necessary, and verify the executable that actually runs.

You are preparing a workstation, **not learning Python programming syntax yet**. All Python statements in this lesson are supplied inspection fixtures. You need not write a program independently, download a third-party library, create an account, buy software, or use a GPU. Later lessons cover interpreter selection and PATH (05), virtual environments (06), package management (07), and reproducibility (08).

### 1.1 What you will be able to do

By the end of this lesson, you should be able to:

- Distinguish the Python language, CPython, an interpreter executable, a runtime distribution, an installer, a launcher, a package manager and an editor extension.
- Explain the roles of executable files, libraries and the OS loader in starting Python.
- Identify your operating system, hardware architecture, installed Python release and executable path.
- Choose a supported, compatible, appropriately authorized Python distribution without automatically installing the latest release.
- Explain the difference between a downloaded installer, an installed runtime, command availability, successful execution and project compatibility.
- Verify the origin of an installer or package, interpret a publisher integrity check, and understand its limitations.
- Follow the appropriate Windows, Linux or macOS installation workflow if an installation is genuinely needed.
- Recognize system-managed Python installations and avoid replacing or modifying them to resolve a project-specific requirement.
- Collect redacted evidence of actual version and executable identity; safely diagnose a missing command, unexpected launcher, incompatible version or installation failure.

### 1.2 Prerequisite recall

| Earlier learning | Knowledge used here |
|---|---|
| Module 04 — CPU organization | Instructions, CPU architecture and native executable compatibility |
| Module 07 — motherboard, devices and boot | Platform identification, OS start-up and devices |
| Module 08 — OS and processes | Program versus process; operating system loads executable code |
| Module 11 — terminal and shell | Command lookup, quoting, working directory, exit status |
| Module 12 — programs, languages and runtimes | Source code versus executable, runtime, libraries |
| Module 14 — security, privacy and reliability | Trusted software sources, least privilege, evidence and recovery |
| Lessons 01–03 of Module 18 | Editor, workspace, shell, extensions and configuration trust |

Before proceeding, answer: Can an icon exist without a functioning executable? Does a 64-bit CPU necessarily run every 64-bit application? Can a terminal launch an executable that a code editor does not currently use? Why should you not run an installer from an unknown website?

If these distinctions are unclear, revisit the appropriate earlier material. The rest of this lesson assumes only that you can open an authorized terminal, distinguish a file from a folder, and recognize your current working directory.

### 1.3 Learning sequence

1. Understand the components of a Python distribution and its execution mechanism.
2. Inspect the platform and existing tools before making changes.
3. Evaluate compatibility, lifecycle and provenance.
4. Select the appropriate platform-specific installation route, only if required.
5. Verify the actual interpreter, interpret evidence and investigate discrepancies.
6. Complete the guided activity, independent practice and mastery check.

## 2. Fundamental concepts — language, interpreter and distribution

### 2.1 Python is a language; CPython is an implementation

Python defines a programming language: rules for expressing instructions, values and operations. A language specification or a document describing Python does not execute a program. A software implementation provides machinery that realizes those rules.

**CPython** is the widely used reference implementation of Python. Its runtime is largely implemented in C (with additional code in other languages, including Python). Its executable and supporting components allow Python source to be executed on a supported platform. Other implementations exist, such as PyPy; they can implement the same language while differing in execution strategy, internal architecture and compatibility with native libraries.

For this module, use an authorized CPython distribution when possible. You are not required to install an alternative implementation to compare them.

| Term | Meaning | Example or practical implication |
|---|---|---|
| Python language | Rules and semantics for programs | `print("Hello")` expresses an operation |
| Implementation | Software implementing the language | CPython or PyPy |
| Interpreter executable | OS-loadable entry point for the runtime | `python.exe`, `python3` |
| Runtime | Executing implementation plus relevant support components | Interpreter, memory management and libraries |
| Standard library | Modules supplied as part of a Python distribution, subject to distribution/platform differences | `sys`, `platform`, `struct` |
| Distribution | A packaged way of delivering an implementation and associated components | CPython from python.org, distro-packaged Python |
| Installer | Software that deploys a distribution | Windows installation package, macOS `.pkg` |
| Install manager | Tool that installs and manages runtime versions | Modern Windows Python install manager |
| Launcher | Tool that selects and starts an installed runtime | Legacy Windows `py` launcher |
| OS package manager | Tool managing OS-level software packages and their dependencies | APT, DNF |
| Editor extension | Editor integration, not the interpreter itself | VS Code Python extension |
| Python package installer | Tool that installs Python distribution packages into an environment | `pip` (Lesson 07) |

The term *interpreter* is sometimes used for the executable and sometimes for the larger runtime system. Be precise about which meaning is relevant: an executable path identifies the entry point used, whereas the runtime may also use libraries and configuration stored elsewhere.

### 2.2 Why installation and verification matter

A source file is data until software interprets or otherwise processes it. Installing a code editor, saving `hello.py` or viewing syntax highlighting is not sufficient to execute it. The intended runtime must be accessible, loadable, and compatible with the program and platform.

Consider a future machine learning project. The editor can recognize Python syntax and an installer can complete successfully, yet the selected runtime might be too new for a framework's compiled extension or too old for the project's language requirements. Installing another copy of Python without inspecting the current one can create confusion and additional maintenance work.

A good engineer therefore establishes evidence before making changes. The question is not simply "Do I have Python?" It is "Which implementation and release can I actually invoke, where does it reside, who manages it, and does it meet the intended requirements?"

### 2.3 Installation lifecycle and evidence ladder

```text
Select compatible, authorized distribution
                 |
                 v
Obtain installer / OS package from approved source
                 |
                 v
Verify source, publisher and available integrity evidence
                 |
                 v
Install only if necessary and authorized
                 |
                 v
Discover available command or known executable
                 |
                 v
Launch interpreter -> report version + executable identity
                 |
                 v
Evaluate project compatibility and remaining gaps
```

These are separate milestones. A successfully downloaded installer is not a successful installation. A successfully installed runtime may not be discoverable by a particular shell. A successful invocation proves that the selected runtime started and performed the requested operation; it does not establish that arbitrary future software is compatible, that all components are installed, or that the runtime is free of vulnerabilities.

## 3. Internal working mechanisms

### 3.1 What a Python installation typically contains

A conventional installation includes an executable or executable entry point, the runtime implementation, standard-library modules, and platform-dependent supporting libraries and metadata. Some distributions also include tools such as `pip`, `venv` or IDLE, or make them available as separate packages. Do not infer the presence of one component from the existence of another.

```text
Illustrative Python installation (not a universal layout)
python-installation/
├── interpreter executable or entry point
├── standard-library modules
├── platform-dependent runtime libraries
├── configuration / distribution metadata
└── optional developer tools and package locations
```

The actual directory layout differs on Windows, Linux and macOS. A Linux distribution may divide Python into several OS packages rather than place everything in a single self-contained directory. Executables may be symbolic links, wrappers, application aliases or launchers. A macOS framework build may store its main components in a framework directory while exposing command-line links elsewhere. Do not manually rearrange these files.

### 3.2 How an installation tool works

An installer or package manager deploys files and configuration into a location it manages. Depending on the platform, it may verify package metadata, check compatible operating system and architecture, resolve dependencies, register installed software, and create shortcuts or command aliases. The exact operations depend on the package and installation method. User-scope installation is not the same as an isolated environment, and an installer may still write user configuration outside the project.

A distro package manager maintains a record of managed files and dependencies. Replacing its Python executable manually may leave those records inconsistent and break OS tools. An install manager can manage several runtime versions independently, but it also has its own defaults and lifecycle rules. You should identify the owner of an installation before modifying it.

### 3.3 What happens when a command runs

```text
Terminal (input / output)
        |
        v
Shell: resolve command name and parse arguments
        |
        v
Direct executable OR launcher / manager selecting runtime
        |
        v
OS loader: create process, map executable and required libraries
        |
        v
CPython runtime: initialize interpreter and library search state
        |
        v
Process supplied source or command-line expression
        |
        v
Output / error streams + exit status -> shell
```

A terminal is the interface; the shell performs command resolution. The OS loads native instructions and libraries into a process. CPython ordinarily parses Python source, compiles it to bytecode, and executes that intermediate representation through its evaluation machinery. Details and optimizations vary by implementation and version. The CPU ultimately executes machine instructions belonging to the runtime and any native code it uses. Python bytecode is not the same as native CPU machine code.

For the provided `-c` inspection command later in this lesson, the runtime initializes, imports a standard-library or built-in module, prints a value, and exits. This is a small operational check. It is not an exhaustive interpreter or operating-system test.

### 3.4 The shell command is not always the final runtime

A name such as `python`, `python3` or `py` can be resolved by the shell to an executable, alias, function, wrapper or launcher. The launcher may select a different executable according to its configuration and installed runtime list. A command-discovery result describes shell resolution; `sys.executable` reports the executable identity from inside the running Python runtime, where available.

```text
Illustrative Windows example
Get-Command py -> launcher or manager entry point
                          |
                          v
                      selected Python runtime
                          |
                          v
sys.executable -> path reported by that runtime
```

They can legitimately differ. Do not assume the launcher location is the interpreter installation directory. On Unix-like systems a `python3` path can be a link to another executable. Do not replace that link. Later Lesson 05 explains PATH and selection in depth.

### 3.5 Base installation versus project environment

A base installation provides the underlying interpreter and standard-library resources needed for subsequent work. A project-specific virtual environment normally uses a base Python while supplying its own environment configuration and dependency locations. You will create and verify such an environment in Lesson 06.

A user-level Python installation is still a base installation if used as such. A venv is not a separate OS installation and is not a security sandbox. If an existing interpreter reports that it is running in a venv, record that fact and locate the approved base interpreter before using it as the foundation for later tasks. Do not delete the environment to discover its base.

## 4. Platform and version compatibility

### 4.1 Identify your actual execution environment first

The operating system, CPU instruction set, executable architecture and runtime version are distinct compatibility dimensions. The computer on which you view VS Code might not be the computer or environment running the Python process. For example, a Windows machine with an existing WSL session runs a Linux Python inside WSL. A remote editor session can target another system. This lesson uses an authorized local environment, not a new VM or remote connection.

| Architecture label | Typical meaning | Important qualification |
|---|---|---|
| x86 / i386 / i686 | 32-bit x86 family | Support varies by OS and release |
| x64 / AMD64 / x86_64 | 64-bit x86 family | AMD64 does not mean AMD CPUs only |
| ARM64 / AArch64 / arm64 | 64-bit Arm family | Distinct native instruction set from x86-64 |
| universal2 (macOS distribution) | Binary build with Intel and Apple Silicon slices | Only on supported macOS releases; not a Windows or Linux installer |

An x86-64 program and an ARM64 program can both be 64-bit but use different instruction sets. Some OSes provide translation or emulation; do not assume it is available, authorized, or compatible with every library. Prefer the appropriate native build unless a documented, justified project requirement says otherwise.

Inspect the OS with the built-in system information tools. On Windows, use Settings > System > About and examine the Windows version and system type. On macOS, use Apple menu > About This Mac or System Settings > General > About; identify the Chip or Processor and OS version. On Linux, `uname -sm` reports kernel name and machine type; inspect `/etc/os-release` where provided to identify the distribution and release. These observations do not establish the bitness of every running process. A translated process or container may report a different view of the system.

### 4.2 Python version numbers

A release label such as `3.13.5` is an illustrative major.minor.micro version number:

```text
3 . 13 . 5
|    |    |
|    |    +-- micro / patch release
|    +------- minor release series
+------------ major release
```

A newer minor version may introduce new language features, change implementation behavior, deprecate features or alter compatibility for compiled packages. A patch release in an established series typically provides bug fixes or security fixes according to the release lifecycle. A prerelease label such as `a1`, `b2` or `rc1` indicates an alpha, beta or release candidate. Such releases are normally unsuitable for this beginner workstation unless a later specialized requirement explicitly calls for one.

`3.13.5` is only an example, not a mandatory version or a statement that this patch remains current. Python support is time-dependent. Check the release and support information from the approved distribution at the time you choose; upstream CPython and an OS vendor may have different maintenance schedules and backported security fixes.

### 4.3 Choose a compatible supported release

Use this decision order:

| Question | Reason | Decision |
|---|---|---|
| Is there a specified curriculum or project Python range? | A requirement constrains the choice | Follow it rather than guessing a release |
| Is an existing CPython suitable and maintained? | Avoid duplicate runtime installs and configuration changes | Reuse it if approved |
| Does the distribution support this OS version and architecture? | Native executables and libraries must load | Reject incompatible artifacts |
| Is the release stable and supported by its distributor? | Obtain maintenance and security fixes | Prefer supported stable releases |
| Are required native dependencies available for this combination? | Python version alone cannot establish library compatibility | Verify against actual project requirements when introduced |
| Can the runtime support subsequent local venv and package tooling? | Later labs depend on those tools | Inspect availability; document missing components |
| Is installation authorized and adequately resourced? | Installation affects disk, software and sometimes settings | Stop if no approval or sufficient space |

This lesson's supplied programs are dependency-free. No exact mandatory Python minor version was specified by the module roadmap. Use a currently maintained and approved version suitable for the subsequent curriculum; record any downstream compatibility requirements when they become known. Avoid inventing an exact version pin simply because a tutorial demonstrates it.

### 4.4 Worked compatibility examples

**Example A — existing interpreter.** An approved Ubuntu workstation has a maintained distributor-provided CPython and no special version requirement. The correct initial action is inspection and reuse. Installing a newer Python only because an advertisement promises better performance introduces unnecessary changes.

**Example B — project-specific version.** An illustrative ML framework supports Python 3.12 and 3.13 but not 3.14 on a particular platform. A team using that framework should choose a maintained release within the supported range, not automatically upgrade its production project to 3.14. The compatibility matrix is fictional, not a claim about any real framework. Later, consult the actual framework and package requirements.

**Example C — architecture mismatch.** A Windows ARM64 computer and an AMD64 installer both carry the label "64-bit." That label alone does not establish compatibility. Choose the approved native runtime or obtain documented approval for a translated environment.

**Example D — two installations.** Python A and Python B can report the same version while residing in different directories. Their package locations, distributor, architecture or configuration can differ. Do not remove either until its ownership and purpose are understood.

## 5. Trusted software sources and installation decisions

### 5.1 Source selection

For an actual installation, use one of the following authorized entry points:

- Official Python distribution: <https://www.python.org/downloads/>. Select the appropriate platform and release. On Windows, the official download page also provides the Python install-manager route. On macOS, select the supported installer for the release.
- An official, configured Linux distribution repository using the OS package manager; ask the environment owner if repository policy or access is unclear.
- An approved organizational distribution or software center whose ownership, package provenance and maintenance policy are known.

These are practical software acquisition entry points, not a requirement to download anything. Do not use third-party download aggregators, URL shorteners, copied installer archives of unknown origin, unofficial package repositories, or shell commands that fetch and immediately execute remote scripts. Never use an unsolicited installer sent by email or chat.

A familiar package name, HTTPS connection, search ranking, digital signature, or a well-known domain by itself is not proof of safety. Check the intended domain, publisher, exact artifact, distribution channel, authorization, and applicable verification evidence together.

### 5.2 Integrity, authenticity and trust

| Concept | Question answered | Limitation |
|---|---|---|
| Provenance | Who supplied this artifact and how was it distributed? | An approved source can still have defects |
| Integrity | Do the received bytes match an expected artifact? | A checksum from the same untrusted sender is weak evidence |
| Authenticity | Does an accepted verification mechanism associate the artifact with the expected publisher? | Signature validity alone does not prove that behavior is safe |
| Compatibility | Can the artifact operate in the intended environment? | A genuine installer may be incompatible |
| Authorization | May I install it on this device? | Availability does not imply permission |

A cryptographic hash is a fingerprint of bytes. Compare the computed hash with the **same algorithm** and the expected value supplied through a trusted channel for the **exact file and release**. Do not compare a SHA-256 result to an MD5 value. A valid signature involves verification of the signer or identity under a suitable trust policy, not simply the presence of a signature field. CPython publishes Sigstore verification materials for relevant releases; some installers also use platform signing. Use the exact artifact-specific procedure when applicable. Do not install extra verification software solely to satisfy a paper exercise on a restricted device; ask the owner for an approved verification mechanism.

A Linux package manager normally checks signed repository metadata and package integrity through its configured trust mechanism. Exact mechanisms differ by distribution. Do not add unapproved signing keys, turn off signature checking, or accept an unexpected signer just to complete an installation.

### 5.3 Optional artifact inspection (only if a download is genuinely required)

For an authorized Windows download, open its file properties and inspect the digital-signature information where supported. Verify the actual signer against the expected publisher and heed OS warnings. In PowerShell, these inspection commands can also be used for an appropriate, already downloaded artifact. Replace the example path with the known file's actual path; do not type a fictional path expecting a result.

```powershell
Get-FileHash -LiteralPath 'C:\approved-downloads\installer.exe' -Algorithm SHA256
Get-AuthenticodeSignature -LiteralPath 'C:\approved-downloads\installer.exe'
```

`-LiteralPath` treats the specified path literally; `-Algorithm SHA256` requests that digest. The signature command reports information about supported Authenticode-signed files on Windows. A valid status must still be checked against the intended signer; an unsupported package format requires its own verification mechanism. These commands read the file and report information, not install it. Do not infer that a particular downloaded MSIX, executable or package is authentic merely because one method returns information. Stop on a mismatch or unexpected warning.

On macOS use the OS's normal installer verification and publisher identity checks for the selected package; do not bypass Gatekeeper or approve an unknown developer. On Linux use the distribution's trusted package verification route. If an independent hash or signature check cannot be performed, record it as PENDING or not provided for that artifact, not as a pass. A permitted source-driven package-manager install may have a different appropriate integrity mechanism than a manually downloaded installer.

### 5.4 Installation authority and risk boundaries

Before any write operation, identify which tool owns the current installation, the intended install scope, device policy, free disk space, network access and any effect on existing projects. Prefer an existing approved interpreter. Never remove or replace the system Python, alter OS links, disable endpoint protection, bypass execution policies, disable signature verification or use administrator rights merely for convenience. If an installer requires elevated privileges, stop unless the owner explicitly approves the operation. This lesson does not require a system configuration change, a paid tool or a public network operation for its core conceptual work.

## 6. Platform-specific workflow and commands

### 6.1 Rules that apply to every platform

Perform the read-only inventory first, in an authorized local shell opened in a known private practice directory. Do not run a command that resolves to an unexpected application, unknown script or an untrusted wrapper. Inspect commands individually rather than pasting a whole series. A normal Python invocation can execute runtime startup code; use only an approved runtime and a trusted working directory without unknown Python files.

The command examples below are alternatives, not commands to execute on every OS. If you are using Windows Command Prompt instead of PowerShell, use the separate discovery syntax identified below. Do not include shell prompt characters such as `$`, `PS>` or `>>>` when typing commands. `>>>` is Python's interactive prompt, not the OS shell.

### 6.2 Windows — inventory before any invocation

In Windows PowerShell, inspect the command names individually:

```powershell
Get-Command python -All
Get-Command py -All
```

`Get-Command` discovers commands visible in the current PowerShell session. `-All` requests all matching commands, not just the first that would normally run. This can reveal aliases, functions and executables. It does not start Python or prove a runtime exists. A missing command can produce an error; that is useful diagnostic evidence. Inspect the source and command type rather than running an unexpected result.

For Command Prompt (`cmd.exe`), use the following alternatives (not PowerShell's `where` alias):

```cmd
where.exe python
where.exe py
```

`where.exe` searches for matching files using its normal search locations, including the current directory and PATH. It does not enumerate every PowerShell alias or every Python installation. A result inside a WindowsApps directory may be a legitimate app execution alias, but a path alone does not prove that a runtime has been installed. Do not execute an unknown local file with the same name as a system command.

Modern Python install manager and legacy Python launcher have similar command names but different behavior:

| Tool already identified | Installed-runtime inventory | Interpretation |
|---|---|---|
| Modern Python install manager | `py list` (or the documented `pymanager list` if the manager command is available and verified) | Lists known installed runtimes without `--online` |
| Legacy Windows launcher | `py --list` (or `py -0p` on a compatible launcher) | Lists discovered installations; path output depends on option/version |
| Direct executable | Known path from approved installation record | Does not require a launcher to run |

**Important:** A modern install manager may automatically obtain a runtime when launching Python and no suitable runtime is installed, depending on command and configuration. Merely having a `python` or `py` alias is not proof that a runtime exists. Do not use a launch command as a no-install availability test when runtime inventory is unknown. If unsure whether `py` is the manager or legacy launcher, inspect the authorized installed-app record, executable identity and relevant documentation first. Do not experiment with manager subcommands on an unidentified launcher. If no installed runtime is confirmed, stop and record that installation would require authorization.

Once an approved runtime and selection are confirmed, run the applicable verification commands in the OS shell:

```powershell
python --version
python -c "import sys; print(sys.executable)"
```

Or, if a verified compatible launcher is the intended route and its selected runtime is known to exist:

```powershell
py --version
py -c "import sys; print(sys.executable)"
```

Use the same route for both commands and compare the result with the intended installation. For a known executable path with spaces, use PowerShell's call operator `&` followed by a quoted path. Example syntax (substitute only a verified actual executable):

```powershell
& 'C:\approved-python\python.exe' --version
& 'C:\approved-python\python.exe' -c "import sys; print(sys.executable)"
```

In Command Prompt, a quoted executable path can be invoked without PowerShell's `&`. All paths above are illustrative, not claims about your installation. A direct invocation avoids ambiguity about launcher selection, but it still must be an authorized executable.

### 6.3 Windows — installation only if needed

Choose the route that matches the selected release and organization policy.

**Modern Python install manager route:**

1. Confirm there is no suitable installed runtime. Verify the platform and intended supported Python series.
2. Use the official Python download entry point in Section 5.1 or the official manager listing reached from that site. Verify publisher and package authenticity through the supported mechanism. If the Store is blocked by policy, do not bypass it; ask the owner for the approved distribution.
3. Install the manager only with authorization. The manager and runtime are distinct. Do not change machine-wide execution settings to accommodate it.
4. Open a fresh PowerShell window and verify the manager identity. Use its installed-runtime listing. If an approved runtime is already present, reuse it.
5. If no suitable runtime exists and authorization includes the runtime download, use the manager's documented installation command for the approved release tag. For example, for an approved `3.14` series, the manager command is:

   ```powershell
   py install 3.14
   ```

   This is a conditional example, not a prescribed version. It requires the **modern** manager to be the command resolved by `py`, approved access to its configured trusted source, compatible platform and sufficient disk. It writes a managed runtime installation and may create command aliases or other user configuration. Do not use update/force options, custom indexes or broad upgrades for this exercise. Read the manager's prompts. Stop on unexpected permissions, sources or verification failures.
6. After installation, inspect `py list`, confirm the intended runtime and run the version and executable checks in Section 6.2. If selection is ambiguous, use the approved executable path or the documented runtime selector instead of repeatedly installing Python.

**Legacy standalone installer route (for releases and distributions that provide it):**

1. Select the correct official installer for the approved release and Windows architecture. Older releases can use a traditional executable installer with user/all-users choices and optional launcher or PATH options; newer release procedures can differ.
2. Check publisher and integrity before launch. Prefer the approved user-scope option where supported. Review all proposed changes. Do not enable a system-wide option or alter PATH globally simply because a tutorial says to tick every box.
3. Complete the installation only within the authorized scope. Record release and distribution owner. Reopen the shell and verify with the applicable existing-runtime discovery and execution commands.

Do not uninstall a legacy launcher, delete aliases or remove existing Python runtimes without understanding their consumers and obtaining authorization. In Windows, a Store opening unexpectedly is a stop-and-inspect condition, not evidence that Python is unavailable everywhere. A shell opened before installation may have an older environment; opening a new shell is safer than blindly modifying PATH.

### 6.4 Linux — distro-managed runtime first

In Bash or zsh on an authorized Linux system:

```bash
uname -sm
cat /etc/os-release
command -v python3
```

The first reports kernel name and machine type; the second reads the distribution-release file if it exists; the third reports how `python3` would be resolved by the shell. If `/etc/os-release` is absent, use the approved distribution's system information instead. `command -v` can report a shell function or alias as well as a path. If it finds nothing, do not assume Python is absent from the entire filesystem. If the identified command is unexpected, stop rather than running it.

Once the executable is known and approved:

```bash
python3 --version
python3 -c "import sys; print(sys.executable)"
```

Most Linux distributions provide Python in their own package ecosystem; the OS can depend on that version. An already suitable system Python can be the base for a project-local virtual environment. Do not replace `/usr/bin/python3`, change its symlink, install arbitrary packages into system-managed locations, or build CPython from source for this module.

If Python is missing or a required component is missing, identify the distro and release. On Ubuntu, the authorized distro package route can provide the interpreter and venv support through packages such as `python3-full`. On Fedora, Python 3 is normally already available, with additional versions/components available through the supported repository. These names and availability depend on the distro/release. Never apply Ubuntu APT commands to Fedora or DNF commands to Ubuntu.

For an Ubuntu device where the owner explicitly authorizes installation and the package is appropriate, an administrator may use the following standard package-manager workflow:

```bash
sudo apt update
sudo apt install python3-full
```

This is an **administrator-authorized example**, not a required learner exercise. `sudo` requests elevated rights, `apt update` refreshes package metadata from configured sources and writes package-manager state; `apt install` installs the named package and dependencies and may affect existing system packages. Confirm trusted configured repositories and review the proposed transaction; do not accept unexpected removals, upgrades or new repositories. If you cannot authorize elevation or network activity, do not execute these commands. Ask the owner to provide the minimum needed packages. A smaller distro-specific interpreter/venv package selection may be preferable if the owner confirms it. No system-wide install is needed when an appropriate runtime already exists.

After any authorized install, repeat the read-only inventory and verification commands. Missing `venv` or pip does not necessarily indicate a broken interpreter: distro packages can split them. Keep the missing capability pending for Lesson 06/07; ask the owner about the appropriate package. Do not use `sudo pip`, override externally managed environment protections or fetch bootstrap scripts from random sites. Python package installation is a different operation from OS package installation.

### 6.5 macOS — inspect existing interpreter and choose native compatible route

Use About This Mac to establish OS and physical chip type. In an approved Bash or zsh terminal:

```bash
uname -sm
command -v python3
```

On a Mac, architecture reporting can be affected by translation. Compare with the physical chip and selected interpreter build, not just this output. If discovery points to an Apple development-tool stub or prompts to install developer tools, stop unless that installation is explicitly approved. The existence of a stub is not a verified Python runtime.

After confirming the runtime:

```bash
python3 --version
python3 -c "import sys; print(sys.executable)"
```

If an appropriate approved runtime exists, reuse it. Otherwise select an appropriate official python.org macOS installer for your OS release and chip, or the organization's approved package channel. Supported universal2 installers can contain native code for Intel and Apple Silicon. The applicable minimum OS version depends on the selected release; check it before acquisition.

1. Verify the exact release, installer format, OS compatibility and publisher. Obtain the package through the approved source.
2. Review the installer and requested scope. Do not bypass macOS verification or remove Apple's system-managed/developer-tool runtime. If the installer needs elevated privileges, obtain authorization from the owner or mark installation pending.
3. For a python.org installer, follow the applicable release's post-install instructions. Some framework installers include `Install Certificates.command` in the Python applications folder to configure HTTPS certificate support for that installation. It can involve network activity and installation-specific changes; run only the verified provided script when applicable and authorized, not an arbitrary replacement. This is not a prerequisite to the dependency-free version/path check.
4. Open a new terminal and repeat discovery, version and executable verification. Record which Python distribution is actually selected; shell commands may find an existing Python rather than the new one.

### 6.6 Existing WSL and restricted environments

If already using approved WSL, open the intended Linux distribution and follow its Linux track. Do not use a Windows executable or venv as the default Linux runtime just because the host is Windows. Interoperability may expose host commands, so inspect the actual selected executable. Installing WSL, a VM, Docker, a cloud runtime or a remote SSH connection is beyond this lesson. If the workstation lacks suitable tools and access cannot be granted, use the supplied evidence exercise in Section 7 and record actual installation/verification as PENDING.

### 6.7 Understanding and verifying the supplied inspection commands

In this table, `python3` denotes the approved direct command used on the Unix-like track. On Windows, substitute the confirmed `python`, `py`, or direct executable route described above; do not substitute shell syntax mechanically.

| Command | Purpose and syntax | Expected behavior and affected state | Verification and common limitations |
|---|---|---|---|
| `python3 --version` | `--version` requests release information | Starts the selected runtime and reports its version; no intended installation or project-file change | Compare exact release to expected requirements; stop if launcher would install |
| `python3 -c "import sys; print(sys.executable)"` | `-c` executes the supplied quoted Python text | Prints runtime-reported executable path, normally absolute where available | Compare with approved installation; may be missing in unusual embeddings; not provenance proof |
| `python3 -c "import sys; print(sys.implementation.name)"` | Requests implementation name from `sys` | Normally `cpython` for CPython | Another implementation is not automatically unsafe, but may not meet the target |
| `python3 -c "import sys; print(sys.version_info)"` | Displays structured version components | Reports major, minor, micro and release-level information | Distinguish a final release from prerelease; format varies |
| `python3 -c "import struct; print(struct.calcsize('P') * 8)"` | Native pointer size in bytes multiplied by eight bits per byte | Reports pointer width of running Python process, commonly 32 or 64 | Does not uniquely identify instruction set or physical CPU architecture |
| `python3 -c "import sys; print(sys.prefix != sys.base_prefix)"` | Compares runtime prefix with base prefix | Typically `True` in a conventional venv, `False` in its base | A false result does not prove absence of every environment-management mechanism |
| `python3 -c "import platform; print(platform.machine())"` | Reports machine identifier through platform facilities | Architecture string may be affected by OS, process and translation | Compare with OS inventory; not conclusive evidence of binary architecture |

The supplied Python syntax can be read as: `import sys` makes interpreter information accessible; `print(...)` writes a result; `sys.executable` is the information requested. Semicolons separate two short statements in the `-c` string. You do not need to memorize these constructs yet. The shell passes the double-quoted text to Python as an argument; the single quotes inside the `struct` example are Python string delimiters. The `!=` expression means "not equal".

All these checks require a verified, trusted runtime. They execute small supplied expressions, not third-party package installation. Normal runtime startup and imports can load code; do not run them from an untrusted workspace or use an unexpected executable. The expressions do not deliberately modify existing files or settings. To inspect an exit status immediately afterward, use `$LASTEXITCODE` in PowerShell for a native command or `echo $?` in Bash/zsh; in Command Prompt use `echo %ERRORLEVEL%` on the next line. A zero result does not substitute for checking actual output. Do not run unrelated commands before recording the status. Lesson 14 develops exit-status interpretation in more depth.

## 7. Guided practical activity — inventory and verify an approved interpreter

### 7.1 Objective and resources

Establish a small interpreter verification record without unnecessary installs. Use an authorized computer, the approved shell, an existing editor or paper for notes, and a fresh private folder named `module18-lesson04-practice` created through the file manager if saving a local record. Do not use the later `module18-guided` lab directory. No Git initialization, venv creation, package download, elevated access or cloud service is necessary for the core activity.

If the device is managed, consult its software policy before any download or installation. If Python is absent and installation is not authorized, complete the paper track. Do not change security settings to make a command work.

### 7.2 Step 1 — predict and inventory

Record the intended OS, version, hardware architecture, shell, approved distribution source and whether the device is managed. Record whether you expect an existing interpreter to be present and why. Verify your working folder using `Get-Location` in PowerShell or `pwd` in Bash/zsh. Observe only information relevant to this lesson. Do not record serial numbers, usernames, hostnames or machine-wide environment dumps.

### 7.3 Step 2 — discover without installing

Use the correct discovery commands from Section 6. On Windows, distinguish the manager, launcher and direct executable before trying to launch anything. If the manager is confirmed, inspect its installed-runtime list without `--online`. On Linux/macOS, check whether `python3` resolves to an approved runtime entry point. If nothing suitable is confirmed, record the blocker rather than executing an unknown program. Complete the next conceptual decision step regardless of tool availability.

### 7.4 Step 3 — make the installation decision

Classify the result into one of these outcomes:

| Observation | Decision |
|---|---|
| Suitable approved base runtime exists | Reuse; skip acquisition and installation |
| Suitable approved venv found, but base unknown | Record venv identity; locate approved base with owner or installation record |
| Runtime exists but compatibility cannot be established | Verify requirements and release support; do not replace existing Python |
| No suitable runtime and authorization available | Follow the applicable platform route, verifying provenance first |
| No suitable runtime and authorization unavailable | Mark actual installation pending; use supplied evidence exercise |

If you obtain an installer, record its source, exact artifact name, selected series, platform compatibility, authorization and integrity/signature observations where applicable. Record whether the owner authorized scope and network use. Do not claim an installer was tested if only its download page was inspected.

### 7.5 Step 4 — verify the running runtime

Run the applicable `--version` and `-c` executable check. For example, in a verified Linux Bash context:

```bash
python3 --version
python3 -c "import sys; print(sys.executable)"
```

Capture each exit status immediately if recording it. Then inspect implementation, release information and base-prefix relationship with the optional expressions from Section 6.7. Compare process pointer width and machine information if architecture is in doubt. Repeat using a verified explicit executable path only if needed to resolve ambiguity. Do not change PATH or editor settings as part of this lesson.

**Illustrative output (not an observation of your machine):**

```text
Python 3.13.5
/approved/python/bin/python3
cpython
sys.version_info(major=3, minor=13, micro=5, releaselevel='final', serial=0)
64
False
```

Here, the illustrative version is a final CPython release, the path is an example of an executable identity, the pointer width is 64 bits, and the prefix comparison is consistent with a conventional base runtime. None of those values establishes maintenance status, origin, package compatibility or the absence of security defects. Your actual path, version and output may differ. If the output is empty, unexpected or an error occurs, record it accurately and use the troubleshooting guide.

### 7.6 Step 5 — document observations and limitations

Create a local note or paper record containing only the necessary evidence. Example fields:

| Field | Example entry (ILLUSTRATIVE) |
|---|---|
| Environment | Linux, x86_64, Bash |
| Authorized source | Existing approved OS-distributed runtime; ownership record checked |
| Command discovered | `python3` |
| Observed executable | Replace private prefix with `[redacted]/bin/python3` |
| Version / implementation | Fill from actual output, not this table |
| Installation decision | Reuse if supported and compatible; otherwise pending |
| Integrity evidence | Existing managed installation record, or exact applicable artifact check |
| Exit status | Record immediately for each actual operation |
| Remaining limits | Later project compatibility, venv/pip availability not yet established |
| Result | PASS, REMEDIATE, PENDING or STOP with explanation |

Keep raw paths in private local notes only if genuinely necessary. Preserve enough of a redacted path to distinguish interpreter A from interpreter B. Never paste confidential machine information into a public issue or repository. Evidence labels: OBSERVED = actually performed/inspected; EXPECTED = predicted result; ILLUSTRATIVE = fictional explanatory example; SUPPLIED = given evidence; PENDING = unavailable capability. A successful result must be independently compared with the intended release and source.

### 7.7 Alternative activity when live verification is unavailable

The following **SUPPLIED** scenario is fictional. No command execution or installation has occurred in your environment because you read this table.

| Observation | Value |
|---|---|
| Device | Managed Windows ARM64 workstation |
| Discovery | `python` resolves to an app execution alias |
| Runtime inventory | Verified install manager lists no installed runtime |
| Authorization | Downloads/installation not approved |
| Proposed third-party installer | Unknown publisher, x64 label |

Explain why running a launch command could be inappropriate, why x64 and ARM64 are different, and what evidence is still needed. The safe outcome is to defer installation, reject the unknown artifact, request an approved compatible runtime and later verify its version and executable. Conceptual understanding may be demonstrated now; actual runtime readiness remains PENDING.

### 7.8 Guided activity completion criteria

You must explain the entire decision process, not just reproduce commands. An existing suitable runtime is a valid outcome; installing a new interpreter solely for evidence is unnecessary. If a new runtime is needed, the task is not complete until the owner authorizes it and the selected runtime has been verified. Missing access should be reported truthfully. Close the practice terminal when finished; keep only your synthetic or sanitized notes. No cleanup of installed runtime files or OS package state is required or authorized in this exercise.

## 8. Engineering applications, best practices and trade-offs

| Engineering context | Why interpreter choice matters |
|---|---|
| Software engineering | Developers and CI workers need compatible language features and dependency versions |
| Data engineering | Schedulers and pipeline executors may launch a different interpreter than the developer's editor |
| DevOps / SRE | Reproducible toolchains reduce environmental drift; system package ownership protects operational tools |
| Backend development | Service runtime, OS architecture and native libraries must be compatible |
| Machine learning | Frameworks and numerical libraries may provide compiled wheels only for certain releases/platforms |
| MLOps / AI engineering | Training, evaluation and inference environments should record runtime provenance; model quality depends on more than interpreter identity |

### 8.1 Trade-offs and engineering judgment

| Decision | Advantage | Cost or risk | Beginner-appropriate policy |
|---|---|---|---|
| Reuse existing supported Python | Minimal change, time and disk use | May not match future project needs | Inspect and reuse when suitable |
| Install additional supported version | Satisfies explicit compatibility requirement | More versions to maintain and distinguish | Only when justified and authorized |
| Distro-managed runtime | Integrates with OS package and patch policies | Version may differ from upstream newest release | Preserve ownership; isolate projects later |
| User-scoped distribution | Often avoids machine-wide changes | Still executes with user access and needs maintenance | Prefer approved scope, not arbitrary installers |
| Newest stable version | New features and maintenance | Some dependencies may lag in support | Choose from actual compatibility constraints |
| Older maintained series | Broader support for some established stacks | Shorter remaining upstream lifecycle may apply | Check distributor maintenance and project needs |
| Native versus translated runtime | Native build often reduces compatibility surprises | Translation may be needed by a special dependency | Prefer supported native choice |
| Explicit executable path | Reduces selection ambiguity | Machine-specific path needs careful handling | Use for diagnostics; document portable selection later |

### 8.2 Maintain a reliable workstation

Do not equate convenience with correctness. Keep a record of distribution owner, version, authorization, and update policy. Use supported security updates according to the appropriate distributor and organization. Avoid unnecessary interpreters or alternative distributions. Do not change the runtime underneath an existing project without checking its requirements and planning a safe rebuild. A new Python installation is not a substitute for an isolated project environment. Installation requires disk space and sometimes network bandwidth; reuse an approved working environment when possible.

## 9. Evidence-based troubleshooting

Use a repeatable reasoning sequence: observe -> identify candidate causes -> inspect the smallest relevant boundary -> select the least invasive authorized action -> retest -> record the result. Do not modify several settings simultaneously; doing so destroys useful diagnostic information.

| Symptom | Plausible causes | First safe observation | Safe next action / verification |
|---|---|---|---|
| Windows `python` opens Store or manager prompts | App alias, manager without runtime, selection conflict | `Get-Command` and installed-runtime inventory after identifying manager | Close prompt if unauthorized; use verified existing executable or approved installation route |
| Windows `py` not recognized | Launcher not installed, manager not on lookup path | `Get-Command py -All`; approved installed-app record | Use known direct executable if present; do not reinstall everything |
| Linux/macOS `python3` command missing | No runtime, command not discoverable, unusual shell | `command -v python3`, OS inventory, owner records | Use approved known executable or distro/installer workflow |
| macOS developer-tool prompt appears | Stub rather than ready runtime | About This Mac, installed software and known executable | Stop prompt; use approved runtime or seek authorization |
| Wrong version | Different selected runtime, active environment, alias or launcher default | Version, `sys.executable`, prefix, command lookup | Use known approved path; defer PATH changes to Lesson 05 |
| Same version but different paths | Distinct installs, wrappers, symlinks or virtual environments | Runtime-reported path and ownership | Compare actual environment and project requirement; do not delete either blindly |
| Wrong architecture or loader error | Incompatible executable, missing OS library, translation constraints | OS/chip and artifact compatibility; exact error | Choose correct supported build through owner; do not download random DLLs |
| Signature or digest mismatch | Wrong artifact, corrupted download, unexpected publisher or tampering | Exact filename, algorithm, expected signer/source | Do not execute; stop and obtain approved artifact or escalate |
| Permission denied during install | Device policy, install scope or filesystem permissions | Installer request and policy | Stop; request approval or approved user-level alternative |
| Interpreter works but venv/pip unavailable | Split distro packages, minimal distribution, missing optional tool | Ownership and distro documentation | Record missing capability for Lessons 06–07; ask owner about supported components |
| Externally managed environment message | Distributor protects base environment | Identify environment and package-manager owner | Do not bypass; use approved project isolation in later lessons |
| Terminal works but VS Code does not | Editor selection or session differs | Compare approved interpreter identity and editor context | Reopen authorized editor/terminal and investigate selection in Lesson 05 |
| Version command succeeds but execution expression fails | Startup/module error, wrong command, quoting or unexpected runtime | Exact command and sanitized error, correct shell | Check spelling, context and approved runtime; do not install random packages |

### 9.1 Worked diagnosis — installation completed but wrong runtime starts

**SUPPLIED example:** A team installs an approved Python B alongside an existing Python A. The terminal's version check reports A's version; a direct verified invocation of B reports B's version. There is evidence that B can start, not that the default command selects it. The likely area is command resolution or launcher defaults. A safe short-term diagnostic is to invoke the known B executable, not uninstall A. Record both identities, then investigate selection in Lesson 05.

### 9.2 When to stop

Stop and seek appropriate help if an installation requests unauthorized elevation, a publisher or digest does not match, the selected executable is unknown, software policy is unclear, a command points to an unrelated project or system location, the disk is low, or a change could disrupt OS tools or existing projects. Do not run recursive searches over personal data to locate Python. Do not share secrets or complete system reports to diagnose a missing command. If a necessary verification is unavailable, mark it PENDING and identify the next authorized observation.

## 10. Independent practice and evidence collection

Attempt these tasks without copying the guided decision answers. Use the same authorized environment or a fresh practice folder; no installation is required for an existing suitable runtime.

1. Draw a diagram distinguishing the editor, extension, terminal, shell, launcher, OS loader, CPython and runtime libraries.
2. Identify your operating system, shell and hardware architecture. Explain which information describes the OS, which describes the process, and why 64-bit alone is insufficient.
3. Inspect command availability using the applicable discovery command. Predict what the version check and `sys.executable` will tell you; perform the checks only after verifying the runtime is approved.
4. Classify the discovered runtime as base, conventional venv, launcher-mediated or unresolved, explaining the evidence and its limits. These categories can overlap: a launcher can select a base runtime or venv.
5. Compare a hypothetical project requiring Python 3.12–3.13 with a workstation containing only 3.14. State why choosing an additional supported compatible version is different from replacing a system runtime.
6. Construct an installation decision record for an illustrative missing interpreter on your chosen platform. Identify the approved source, version-selection criteria, authorization, provenance checks, expected changes, and post-install verification. Do not actually install if the core objective can be achieved through reuse.
7. Diagnose the following SUPPLIED evidence: a download finished, an installer icon exists, `python` opens a Store prompt, and no runtime has been confirmed. Separate verified facts from assumptions and propose the smallest safe next action.
8. Write a redacted transcript of your actual verification or mark all unavailable execution evidence PENDING. Record one uncertainty that cannot be resolved by the current version check alone.

**Evidence template** (fill independently):

| Task | Prediction | Actual observation / supplied evidence | Interpretation and limitations | Status / next action |
|---|---|---|---|---|
| OS and architecture | | | | |
| Command discovery | | | | |
| Version | | | | |
| Runtime identity | | | | |
| Source and ownership | | | | |
| Compatibility decision | | | | |
| Safe remediation | | | | |

Do not replace a failed actual result with an expected one. If a live action is blocked, explain what you would inspect and why, and mark the corresponding practical capability pending.

## 11. Knowledge assessment

Answer before checking the key. Use your own words and reason from the observed or supplied evidence.

1. What is the distinction between the Python language and CPython?
2. Does installing a VS Code Python extension necessarily install a Python interpreter?
3. What are three typical components of a Python distribution?
4. Describe how a shell command starts a CPython process. Where does the OS loader fit?
5. Is Python bytecode the same as CPU-native machine code?
6. Interpret the illustrative version number `3.13.5`. Does it establish current support status?
7. Why are AMD64 and ARM64 not interchangeable merely because both are 64-bit?
8. What should you inspect before downloading an interpreter?
9. Explain why a supported older minor series may be preferable to the newest stable version for a particular project.
10. Why should a distro-managed Python not be manually replaced for an unrelated ML project?
11. What is the difference between verifying a hash, verifying a signature and evaluating compatibility?
12. A signature is valid. Is the installer necessarily harmless and appropriate for your machine?
13. What does `Get-Command python -All` or `command -v python3` establish, and what does it not establish?
14. Why can invoking `python` on a Windows machine with a modern install manager cause an unintended installation?
15. Which installed-runtime list command belongs to the modern manager, and which is used by the legacy launcher?
16. What does `--version` show? What additional information does `sys.executable` provide?
17. Why might the location of a launcher differ from the executable reported by Python?
18. What does a 64-bit native pointer size establish? Does it identify the physical instruction set uniquely?
19. If a runtime starts but `venv` is missing, is the runtime necessarily broken? What action is appropriate?
20. If `sys.prefix != sys.base_prefix` is `True`, what does it suggest? Does it establish security isolation?
21. A downloaded installer and a successful installation message exist. What further evidence is needed before claiming interpreter readiness?
22. What should you do when the correct installation requires approval you do not have?
23. A terminal invokes Python A while an editor selects Python B. Should you remove A to fix the discrepancy?
24. Why is an illustrative command output not proof of actual execution?

### 11.1 Answer key

1. The language specifies program behavior; CPython implements and executes it.
2. No. The editor integration and runtime are separate components.
3. Executable entry point, standard library, supporting runtime libraries/configuration; optional tools vary.
4. The shell resolves the command, a launcher may select a runtime, the OS loads the executable and libraries into a process, and the runtime initializes and executes the requested code.
5. No. CPython bytecode is an internal instruction representation processed by the implementation; the CPU executes native instructions.
6. Major 3, minor 13, micro 5; support depends on the release lifecycle and distributor at the time of use.
7. They use distinct instruction sets. Native binaries must target the appropriate OS/architecture or a supported translation mechanism.
8. Existing approved runtime, OS/release, architecture, project requirements, source, lifecycle, authorization, storage and applicable verification evidence.
9. The required dependencies and supported platforms may not yet support a newer minor version. Prefer a maintained compatible version.
10. OS tools and package-manager records may depend on it. Use approved project isolation or an additional compatible runtime instead.
11. Hash: compare artifact bytes to trusted expected digest. Signature: verify authenticity/integrity under a trust policy. Compatibility: determine whether the artifact suits the platform and intended workload.
12. No. Authenticity is one signal; evaluate authorization, correct signer, compatibility and security risks separately.
13. It reports command discovery in the current shell, not proof of an installed working interpreter, complete inventory or actual runtime identity.
14. Depending on its configuration and available runtimes, a launch may cause the manager to obtain a runtime automatically. Inspect installed runtimes first and obtain authorization for any download.
15. Modern manager: `py list`; legacy launcher: `py --list` or supported path-list option. Modern manager retains some legacy aliases, so distinguish ownership and behavior, not just syntax.
16. Version reports the runtime release; `sys.executable` reports the executing interpreter's path where available. Neither alone proves provenance or all compatibility.
17. The launcher is a separate entry point that selects and starts a runtime; shell resolution may target the launcher first.
18. It establishes native pointer width for that process, not uniquely its instruction set, physical architecture or translation mode.
19. No. Some distributions split optional tools into packages. Ask about approved distro-specific components and keep the missing capability pending.
20. It is consistent with a conventional Python venv; it is not evidence of OS-level security isolation.
21. Confirm the actual selected executable and version through successful invocation, compare with the approved source and requirements, and record any unresolved component or compatibility gaps.
22. Stop, mark the installation pending and request approved access or an existing authorized environment. Use conceptual practice in the meantime.
23. No. Inspect both identities and intended selection. Reconcile using safe scoped configuration later; do not remove an unknown installation.
24. It is a teaching example, not an observation of the learner's system. Label it accurately.

**Formative target:** At least 20 of 24 correct, including questions 7, 10, 11, 12, 14, 19, 22 and 24. This is a lesson-level revision target, not a replacement for the module's final project rubric. If a critical security or compatibility distinction is wrong, revise the relevant section and answer a new equivalent scenario before advancing.

## 12. Mastery verification and transition

### 12.1 Mastery checklist

| Capability | Evidence required |
|---|---|
| Explain the runtime architecture | Draw command-to-runtime execution chain; distinguish language, implementation and installer |
| Identify the platform | OS version and hardware architecture observations; explain process-width limitations |
| Make a compatible selection | Justify an existing or proposed supported runtime against actual requirements and source |
| Explain installation trust | Distinguish hash, signature, publisher, authorization and compatibility |
| Protect existing configuration | Explain why system Python must not be manually replaced and identify a safe alternative |
| Discover approved runtime | Actual command resolution or recorded tool/access blocker |
| Verify version and executable | Redacted actual outputs of applicable commands, interpreted against intended runtime |
| Troubleshoot safely | One reasoned diagnosis without unapproved installation or broad settings changes |
| Document evidence | Separate observed facts, expected outputs, supplied scenario and unknowns |

PASS means the applicable concept and required actual evidence have been demonstrated. REMEDIATE means a specific error requires correction and reassessment. PENDING means necessary tool access, authorization or actual execution evidence is missing. STOP means a safety or trust issue must be resolved first. No unnecessary new installation is required to pass if an existing runtime is approved and suitable. However, completing a paper scenario without running the verification commands cannot establish live interpreter readiness.

### 12.2 Final teach-back

Explain in your own words: a Python installer is not an interpreter; a command name is not always the actual executable; a version number is not complete compatibility evidence; and a verified publisher does not remove the need for authorization and safe installation practices. Describe how you would identify an existing runtime and why you would reuse it. Give one example where installation succeeds but the wrong runtime is invoked.

Keep the interpreter inventory and any pending issues for the workspace health check. At this point you have established, or identified a blocker to establishing, the runtime foundation. You have not yet verified an isolated project environment, installed third-party packages, certified reproducibility, or established programming readiness for the complete module.

### 12.3 Next scheduled file

`05-python-versions-interpreter-selection-and-path.md`

The next lesson examines the relationship among shell command resolution, interpreter versions, launcher selection, PATH and editor interpreter selection. Do not proceed to global PATH changes, new dependency installations or advanced Python programming as preparation. Continue only when instructed.

**End of Lesson 04.**
