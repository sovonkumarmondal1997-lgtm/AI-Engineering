# 02 — File Tree, Workspaces and Project Structure

## 1. Lesson orientation

| Curriculum level | Original designation |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` (Stage 0) |
| Category | `C05-Developer Tools and Programming Readiness/` |
| Module | `18-Developer-Workstation-and-Programming-Readiness/` |
| File | `02-file-tree-workspaces-and-project-structure.md` |
| Previous lesson | `01-editor-ide-vscode-and-integrated-terminal.md` |
| Next lesson | `03-extensions-and-trusted-editor-configuration.md` |
| Learning level | Foundational; no independent programming required |

Imagine that VS Code displays a file named `hello.py`. You open a terminal in the same window and ask Python to execute `hello.py`, but the interpreter reports that the file cannot be opened. The file is visible in the editor, so why can the interpreter not find it?

The editor and the terminal may be working with different locations. The editor knows which file you opened; a shell command that receives a relative filename normally uses its own working directory. Understanding those separate contexts is essential before configuring a Python development environment.

This lesson teaches you to organize a small project, identify its real location, understand which files belong to it, and reason about the paths used by developer tools. You will also distinguish project roots, VS Code workspaces and Git repositories without configuring advanced tools.

### 1.1 Learning objectives

By the end, you should be able to:

- Explain files, directories, directory trees, names, extensions and absolute and relative paths.
- Identify the project root and distinguish it from the filesystem root, the editor workspace folder and the shell's current working directory.
- Resolve a relative path from different starting directories and explain a file-not-found error.
- Explain how VS Code presents a filesystem tree and adds workspace-specific context.
- Recognize single-folder and multi-root workspaces, Git repository boundaries, `.vscode/`, `.git/`, `.venv/`, `.gitignore` and `.code-workspace` files.
- Separate source files, documentation, configuration and generated local state.
- Create a small clean project using supplied file contents; compare the editor's Explorer with shell inspection and record evidence.
- Identify safe troubleshooting steps without altering global settings or existing repositories.

### 1.2 Prerequisite recall

| Earlier curriculum component | Knowledge reused in this lesson |
|---|---|
| Module 10 — Filesystems, Files and Data Formats | File and directory hierarchy, filenames, file extensions, paths and permissions |
| Module 11 — Terminal, Shell and Linux Fundamentals | Shell navigation, working directories, inspection commands and safe operations |
| Module 08 — Operating Systems and Process Management (supporting recall) | Separate process contexts and access permissions |
| Lesson 01 of Module 18 | Editor versus shell, saved versus unsaved files, integrated terminal and interpreter roles |

Before continuing, answer three questions: What is the difference between a file and a directory? What does a working directory identify? Does opening an editor tab execute its contents? If you cannot answer, revisit the relevant lesson. You should already be able to save a synthetic text file and identify the shell's current location.

**Scope:** We will not install Python, create a virtual environment, initialize a repository, configure extensions, develop packages, write independent programs, create complex workspace settings, or design a production software architecture. Recognition of future project components is sufficient here. The supplied Python file is a harmless fixture, not a programming assignment.

## 2. Fundamental concepts — from files to file trees

### 2.1 Files and directories

A file is a named filesystem object that can store data, such as source code, a text document or a configuration. A directory (often called a folder) organizes entries that refer to filesystem objects, including files and other directories. A directory is not simply a text document containing a list of file contents.

Consider the following example:

```text
learning-workspace/
└── module18-guided/
    ├── hello.py
    └── README.md
```

`learning-workspace` is the parent of `module18-guided`. The latter directory contains two files. `hello.py` and `README.md` are siblings because they have the same immediate parent.

The graphical tree is a representation of the hierarchy, not a literal set of lines stored inside the directory. Explorer indentation and tree connector symbols indicate relationships. A trailing slash in this diagram denotes a directory; it is not part of the directory's name.

| Term | Meaning in the example |
|---|---|
| Parent directory | The containing directory one level above an entry |
| Child entry | A file or subdirectory directly contained by a directory |
| Ancestor | A directory above another entry, possibly several levels away |
| Descendant | An entry below another directory, possibly several levels down |
| Sibling | Another entry with the same parent |
| Leaf | An entry with no children in the displayed tree; a regular file is a common example |

Why this matters: a developer must know which folder contains an input file, script or configuration. Merely recognizing the filename is not enough because different directories may contain different files with the same name.

### 2.2 Names, extensions and contents

A filename identifies an entry within its directory. In `hello.py`, the conventional extension `.py` suggests Python source; in `README.md`, `.md` suggests Markdown text. These conventions help people and tools choose how to display or process content. An extension does not guarantee the contents are valid or trustworthy, and it does not execute the file.

| Example | Intended role |
|---|---|
| `hello.py` | Plain-text supplied Python source file |
| `README.md` | Human-readable project documentation, with optional Markdown rendering |
| `.gitignore` | Conventionally a Git ignore-pattern file |
| `.venv/` | Common directory name for a project-specific Python environment |
| `.vscode/` | Directory commonly used by VS Code for folder-specific configuration |

A leading dot and a conventional filename extension are different ideas. `.gitignore` is a complete conventional name; do not rename it to `gitignore.txt`. Likewise, `README.md` must not accidentally become `README.md.txt`.

A file saved with a `.py` extension should contain plain text, not a word processor document. Use an approved plain-text or source-code editor. On Windows, File Explorer may hide known extensions depending on its view settings. Inspect the actual name using the shell rather than guessing from its icon. VS Code can also hide entries from its Explorer view through exclusion settings.

### 2.3 Filesystem tree versus project tree

A filesystem includes many unrelated files and directories: operating system components, applications, personal files and authorized work areas. A project tree represents only the part relevant to one project.

```text
Filesystem or volume root
├── operating-system and application locations  [outside practice scope]
├── personal locations                           [outside practice scope]
└── approved learning location
    └── module18-guided/                         [project root]
        ├── hello.py
        └── README.md
```

This is a conceptual tree, not an actual Windows, Linux or macOS disk layout. On Unix-like systems, `/` denotes the root of the filesystem namespace. Windows commonly uses drive roots such as `C:\` and also supports other forms, including network paths. The project's root can be many levels below either.

A project root is a chosen organizational boundary. It is not a special operating system permission boundary. Opening it in an editor does not prevent tools from accessing other paths for which they have permission.

## 3. Paths and location resolution

### 3.1 Absolute paths

An absolute, fully qualified path identifies a location without needing the caller's current directory as its starting point. The following paths are illustrative only. Do not create these locations or paste them directly into your terminal.

| Environment | Example absolute path |
|---|---|
| Windows filesystem | `C:\Learning\module18-guided\hello.py` |
| Linux filesystem | `/home/learner/learning/module18-guided/hello.py` |
| macOS filesystem | `/Users/learner/learning/module18-guided/hello.py` |

Read the Windows example from left to right: start at the root of drive `C:`, locate `Learning`, then `module18-guided`, then `hello.py`. The Unix-like examples start at `/` and follow the named directories.

An absolute path is not a guarantee that a file exists, that it is accessible, or that the same location exists on another machine. Mounts, permissions, symbolic links, renamed directories and different operating system layouts can all affect access. A path is a reference, not the file itself.

**Windows caution:** `C:Learning\hello.py` is not the same as `C:\Learning\hello.py`. The former is drive-relative. A path beginning with a single backslash can depend on the current drive. Use fully qualified drive-root paths for absolute Windows examples. Network paths are outside this lesson's local practice scope.

### 3.2 Relative paths

A relative path describes a location from a starting directory supplied by a tool or process. In ordinary shell file commands that starting directory is the shell's current filesystem location. A tool can deliberately use another base, such as a configuration file's directory; therefore, relative paths are not universally relative to the project root.

```text
learning-workspace/
└── module18-guided/
    ├── hello.py
    ├── README.md
    └── notes/
        └── paths.txt
```

| Starting directory | Relative path (Unix-style) | Target |
|---|---|---|
| `learning-workspace/` | `module18-guided/hello.py` | Project's supplied script |
| `module18-guided/` | `hello.py` | Same script |
| `module18-guided/` | `./hello.py` | Same script |
| `module18-guided/` | `notes/paths.txt` | Notes file |
| `module18-guided/notes/` | `../hello.py` | Same supplied script in parent |
| `module18-guided/notes/` | `hello.py` | A different candidate location; absent in this example |

For Windows PowerShell in a local filesystem, the corresponding explicit path forms include `.\hello.py`, `notes\paths.txt`, and `..\hello.py`. Use the syntax appropriate to the current environment.

`.` refers to the current directory; `..` ordinarily refers to its parent. In the simple directory tree shown here, `notes/../hello.py` from the project root leads to `hello.py`. Symbolic links and shell logical/physical directory modes can complicate such reasoning, so do not treat textual simplification as a complete filesystem identity check. Do not follow unfamiliar links or navigate outside your authorized practice area.

### 3.3 Worked example — resolve before running

Suppose your working directory is:

```text
/home/learner/learning/module18-guided/notes
```

You request `hello.py`. The candidate path is:

```text
/home/learner/learning/module18-guided/notes/hello.py
```

The example tree has no file at this location. If you request `../hello.py`, the ordinary directory lookup moves up to `module18-guided` and then finds its file. Alternatively, return to the project root and request `hello.py` there.

```text
current directory: notes/
                   |
                  ..
                   v
project root: module18-guided/
                   |
                   +-- hello.py
```

Use this reasoning before changing directories or running a program. The correct action is to specify the correct path or working directory, not to copy the script into every location where a command fails.

### 3.4 Current working directory (cwd)

The current working directory is a filesystem context used by a process when interpreting ordinary relative paths. A shell maintains a location for its session. An application launched from that shell ordinarily inherits an initial working directory unless the launching mechanism supplies another one. The application may later change its own directory.

A shell's `cd` operation changes its own working directory; it does not normally move files on disk or change another already-running terminal. Two terminals in the same VS Code window can be in different directories.

PowerShell additionally exposes provider locations, such as the Registry, and its location abstraction is not always identical to the process-level working directory. Use a normal local filesystem directory for this lesson. Do not navigate into other providers. The editor's visible file location, the shell's location and a child process's actual working directory must be verified separately when needed.

### 3.5 Spaces, capitalization and hidden entries

- Quote a path containing spaces so the shell receives it as one argument. For example, a PowerShell path `'.\my notes\paths.txt'` and a Bash/zsh path `'./my notes/paths.txt'` are each single quoted arguments. These are illustrative paths, not instructions to create additional folders.
- Match the exact capitalization of names. Case sensitivity depends on the filesystem and configuration, not solely on the OS name. `README.md` and `readme.md` can refer to different entries on a case-sensitive filesystem.
- On Unix-like systems, names beginning with a dot are conventionally omitted by ordinary `ls` listings. Use `ls -a` for a complete immediate listing including dot entries. On Windows, hidden file attributes are distinct from leading-dot naming; `Get-ChildItem -Force` includes hidden items that the caller is permitted to enumerate.
- Neither a hidden entry nor an editor exclusion constitutes access control or encryption. Do not open sensitive configuration or inspect unrelated hidden files.

**Checkpoint:** Explain why the same relative filename can resolve to two different absolute locations, and why an absolute path may still fail to open.

## 4. Project roots, workspaces and repositories

### 4.1 Project and project root

A software project is a coordinated set of files, resources and activities intended to accomplish a software-related objective. A project root is the directory chosen as its main organizational starting point. It is a convention recognized by developers and often by tools through project-specific markers. No single marker universally defines a project.

For our minimal project, `module18-guided/` is the intended root:

```text
module18-guided/
├── hello.py        # supplied source
└── README.md       # purpose and instructions
```

Opening the correct root makes it easier to find the script, write reproducible instructions and later locate environment or repository configuration. However, opening a directory in VS Code does not automatically install dependencies, choose the correct interpreter, initialize Git or execute the files.

### 4.2 What is a VS Code workspace?

A workspace is the editor's working context. In VS Code it normally comprises one or more opened folders, with relevant settings, editor state and configurations. When you use File > Open Folder to open a single folder, VS Code treats that folder as a single-folder workspace. No separate workspace file is necessary.

The Explorer view represents accessible filesystem entries under the opened folder or folders. It is not a second independent copy of the files. Editing and saving a file normally writes to its existing location, as studied in lesson 01. Workspace settings, filters, collapsed folders, access restrictions and unsaved documents may make the editor view differ from a shell listing.

The editor can maintain context such as opened tabs and preferences for the project. Certain folder-specific settings, tasks and launch configurations can be stored under `.vscode/`. This directory is not mandatory and opening a folder does not necessarily create it. Configuration files can affect tool behavior and should be treated as potentially security-relevant. We will study trusted configuration in lesson 03.

### 4.3 Single-folder versus multi-root workspaces

| Characteristic | Single-folder workspace | Multi-root workspace |
|---|---|---|
| Opened roots | One folder | Two or more distinct folders in a common editor context |
| Typical use | One small learning project | Coordinated work across multiple folders or projects |
| Configuration | Folder-specific configuration may live in `.vscode/` | A saved `.code-workspace` file can describe roots and workspace settings, alongside folder-specific settings |
| Terminal context | Commonly starts in the opened root by default | Depends on chosen folder and terminal configuration |
| Benefit | Simple navigation and fewer ambiguous locations | Multiple project folders accessible together |
| Trade-off | Less convenient for cross-project tasks | More contexts, settings and potential path confusion |

A multi-root workspace does not physically merge the folders or their Git histories. They may even have different parent directories. The location of a saved `.code-workspace` file is not necessarily the location of either project root. A `.code-workspace` file contains editor configuration, not Python application source.

```text
Conceptual multi-root editor window
├── service-a/   -> an existing folder on disk
└── service-b/   -> another existing folder on disk

No files need to move for both roots to appear in one window.
```

Awareness only: do not create a multi-root workspace or edit JSON settings in this lesson. Prefer one folder and one simple project until you can independently identify all relevant contexts.

### 4.4 What is a Git repository?

Git is a version control system. A Git repository contains version-control data such as history and references; for a typical local non-bare repository it is associated with a working tree, which contains the files you work on. The working-tree root is the top-level directory of that working tree.

In a common repository setup, `.git/` stores Git administrative data at the root. Some legitimate setups instead use a `.git` file pointing to metadata elsewhere. A bare repository has no ordinary working tree. These variants are awareness only; do not create or edit Git metadata manually.

A normal folder can contain source files and documentation without being a Git repository. The editor opening that folder does not make it a repository. Conversely, Git can operate on an existing repository even when no editor is open.

In ordinary local working trees, Git can discover repository metadata in the current directory or an ancestor. Environment overrides, permissions, filesystem boundaries and special repository layouts can affect discovery. Therefore, use an appropriate inspection command to verify the actual working-tree root rather than assuming a visible `.git/` directory must exist in the current folder.

```text
approved-parent/
└── example-repository/       [Git working-tree root]
    ├── .git/                 [illustrative Git metadata]
    └── small-project/        [possible editor workspace and project root]
        ├── hello.py
        └── notes/            [possible shell working directory]
```

In this example, the four contexts are not the same. A Git command launched from `notes/` may discover the repository in `example-repository/`. It is not restricted to the folder shown in the editor. This is why later Git write operations require root verification before staging or committing anything.

Do not initialize Git in your home directory or another broad parent directory. Do not accidentally create a repository inside an existing repository. Lesson 10 introduces Git initialization and history; lesson 12 introduces ignore rules and secrets; lesson 16 teaches scoped change recovery.

### 4.5 The four-context mental model

| Context | Question it answers | Controlled by |
|---|---|---|
| Project root | Where is the project organized? | Project convention and developers |
| Workspace folder(s) | What folder context is open in the editor? | Editor and workspace configuration |
| Shell cwd | From where does this shell resolve ordinary relative paths? | Shell session and navigation |
| Git working-tree root | Which working tree does the Git command operate on? | Git discovery and repository configuration |

```text
Filesystem
    |
    +-- project root ----> intended file organization
    |
    +-- workspace root -> editor's view and settings
    |
    +-- shell cwd -------> base for ordinary relative paths
    |
    +-- Git root -------> working-tree / version-control context
```

All four may align for a simple project; only the first three apply before there is a repository. None should be inferred solely from another. In our practice exercise the project root, editor folder and initial terminal location should align. A later navigation step will intentionally change the shell cwd without moving the workspace or project.

**Checkpoint:** If VS Code opens `small-project/` but Git reports `example-repository/`, what would you inspect before using any Git write command? The correct response is to stop, recognize the parent repository boundary and select a separate authorized folder for new-repository practice.

## 5. Designing a small, understandable project tree

### 5.1 Start with the smallest useful structure

Use two main files first. Add one notes directory only to practise relative paths. The following is the target for this lesson's disposable exercise:

```text
module18-guided/
├── hello.py
├── README.md
└── notes/
    └── paths.txt
```

The name `module18-guided` follows the module roadmap. To avoid colliding with the later integrated lab, use it inside a distinct new parent folder named `module18-lesson02-practice`. Later laboratory exercises must start in their own clean authorized locations. This demonstration structure does not modify the curriculum's original project tree.

### 5.2 Recognize the future development tree

```text
module18-guided/
├── hello.py              # source file
├── README.md             # documentation
├── .gitignore            # version-control rules
├── .vscode/              # optional editor configuration
├── .venv/                # generated local Python environment
└── .git/                 # typical Git repository metadata
```

This second diagram is an illustrative future state, not an instruction to create these entries now. The notes directory from the exercise could also exist; it is omitted here to highlight development tooling. The exact generated files and directory structure vary by tool and platform. The lesson does not require `.vscode/`, `.git/`, `.venv/` or `.gitignore` to exist.

| Component | Purpose | Who generally creates/manages it? | How to treat it in this lesson |
|---|---|---|---|
| `hello.py` | Supplied source instructions | Developer | Save exact fixture as plain text |
| `README.md` | Explain project purpose and use | Developer | Write minimal human-readable description |
| `notes/` | Local synthetic learning notes | Learner | Create only the named harmless example |
| `.gitignore` | Rules for eligible untracked paths Git should ignore | Developer | Recognize its purpose; detailed rules deferred |
| `.vscode/` | Optional editor-specific folder settings and task/debug configurations | Editor or developer | Recognize, do not modify settings |
| `.venv/` | Project-specific Python environment, usually recreated from known inputs | Environment tooling | Do not create, copy or manually edit it yet |
| `.git/` | Typical Git administrative storage for history and state | Git | Do not initialize, open internals, modify or delete it |
| `.code-workspace` suffix | Optional saved VS Code workspace configuration | Editor or developer | Recognize; not a required project file |

### 5.3 Source, documentation, configuration and generated state

These categories describe responsibilities, not permanent rules about version control. A source file is what a program reads or executes as instructions. Documentation explains the project. Configuration supplies settings or instructions to a tool. Generated state is produced by running a tool or program and may depend on the local computer.

For example, `.venv/` commonly contains executables or links, installed packages and environment metadata. It is usually reconstructed rather than copied between computers or included in version control. `.git/` is Git-managed state that should be protected; it is not interchangeable with a disposable cache. `.vscode/` may contain intentionally shareable settings or machine-specific information, so review its contents before deciding what belongs in version control later.

Do not assume that all configuration is safe to share or that all generated data is unimportant. Logs and notes can contain personal details; generated results may be valuable evidence. When unsure, preserve data and consult the project owner rather than deleting files.

### 5.4 Why good structure matters

Suppose two learners receive the same dependency-free project. A README that says to open the root and use the provided relative filename is easier to follow than a command containing one learner's private home path. A consistent small structure makes it possible to compare results, identify missing files and reconstruct an environment later.

A descriptive name improves orientation, but complex folder hierarchies add navigation overhead. Create a folder when it has a clear role. Do not introduce empty `src/`, `tests/`, `configs/` or deployment directories just because enterprise projects often use them. Those structures will be learned when their purposes arise in the curriculum.

## 6. Safe inspection commands and platform awareness

### 6.1 Preconditions

Use an authorized local learning workspace, an approved plain-text editor (preferably existing VS Code), and a terminal running a known shell. No administrative privileges, installation, network access, paid service, GPU or additional hardware is required. For the main activity, Python and Git are optional and need not be installed. If using VS Code's Restricted Mode or organization-managed restrictions, preserve them. A plain editor and standalone terminal are suitable alternatives; mark VS Code-specific demonstrations pending if unavailable.

In the following commands, no terminal prompt is included. Run one command at a time in the designated shell. Use the file manager to select your new practice folder; do not paste illustrative absolute paths. Do not execute a command when the current location is unknown.

### 6.2 PowerShell on Windows (local filesystem)

| Command | Purpose and syntax | Expected behavior and affected state |
|---|---|---|
| `Get-Location` | Report the current PowerShell location | Displays location; no file change |
| `Get-ChildItem -Force` | List immediate child entries; `-Force` includes hidden items where permitted | Enumerates current location; no file writes or permission bypass |
| `Get-Item -LiteralPath '.\hello.py'` | Inspect the named entry literally, without wildcard expansion | Returns item information if present; does not execute it |
| `Test-Path -LiteralPath '.\hello.py' -PathType Leaf` | Test whether the supplied path refers to a leaf (a file in this exercise) | Typically `True` or `False`; not a guarantee that all contents are readable or valid |
| `Get-Content -LiteralPath '.\hello.py'` | Read text from the known file | Displays saved fixture text, not program output |
| `Set-Location -LiteralPath '.\notes'` | Change shell location to the named child directory | Changes this shell's location; no file move |
| `Set-Location -LiteralPath '..'` | Return to parent in the simple practice tree | Changes location; verify with `Get-Location` |

`-LiteralPath` treats the specified path as a literal rather than a wildcard pattern. `-PathType Leaf` asks for a non-container item; in the ordinary local filesystem exercise this is the file being checked. `-Force` is used only with listing here. Other commands may use `-Force` for quite different and potentially destructive purposes.

Run `Get-Location` first and ensure it shows the approved filesystem folder, not a different drive or provider. If the path does not exist or access is denied, stop and inspect the name and authorization. Do not run as administrator to bypass a failure.

### 6.3 Bash or zsh on Linux and macOS

| Command | Purpose and syntax | Expected behavior and affected state |
|---|---|---|
| `pwd` | Print the shell's working directory | Displays location; no file change |
| `ls -a` | List immediate entries, including dot-prefixed names | Displays names, usually including `.` and `..`; no file writes |
| `ls -l ./hello.py` | Show information about the named entry; `-l` requests long format | Lists metadata if present; does not execute it |
| `test -f ./hello.py` | Check whether the path resolves to a regular file | Returns a status; normally no text output |
| `cat ./hello.py` | Read the known supplied text file | Displays contents, not program output |
| `cd ./notes` | Change shell cwd to the named child directory | Changes current shell only; no file move |
| `cd ..` | Return to parent in the simple tree | Changes shell cwd; verify with `pwd` |

For a `test -f` check, run `echo $?` immediately afterward if you need to see the exit status. Expected `0` when the path resolves to a regular file, typically `1` when false; errors can also produce nonzero status. This is a file-type check, not a read-permission test. Do not use `cat` on unknown binary files or real credential files. No recursion or wildcard expansion is necessary.

The shell's `pwd` can report a logical location when symbolic links are involved. Use the real simple practice directory without links. Do not assume all Unix utilities have identical optional flags across Linux and macOS. The commands above use broadly available basic operations, with shell-specific behavior explicitly identified.

### 6.4 Other environments

| Environment | Handling in this lesson |
|---|---|
| Windows Command Prompt | It is not PowerShell. The basic equivalents are `cd` (show current directory), `dir /a` (list including hidden entries), and `type hello.py` (read known text). For navigation, `cd notes` and `cd ..` change within the simple tree. Do not copy Bash flags or PowerShell cmdlets into cmd. |
| Existing WSL | Use the Linux shell commands inside the authorized Linux environment, and verify the editor and terminal refer to the same environment and folder. Do not confuse Windows paths with Linux paths. No WSL setup required. |
| Restricted or read-only device | Draw the supplied tree and solve path exercises on paper. Use a permitted editor/terminal only if available; mark actual creation and shell checks pending. |

The main guided activity uses PowerShell or Bash/zsh. If Command Prompt is the only authorized shell, use its basic equivalent inspection actions; record any unavailable checks as pending rather than installing another shell. None of these instructions requires changing a machine-wide setting.

### 6.5 Optional read-only Git root inspection

If an approved Git executable is already installed and the directory has been verified, the following command checks the working-tree root:

```text
git rev-parse --show-toplevel
```

`git` invokes the version-control program; `rev-parse` provides repository and revision-related information; `--show-toplevel` requests the working tree's top-level absolute path. In a normal fresh directory outside any repository, expect a nonzero result and a not-a-repository diagnostic. In a normal directory within a working tree, expect its top-level path. Other errors (permissions, ownership, missing executable, special repository setup) are not proof of absence of Git metadata. No Git initialization or repository writes are required for this inspection.

If the command reports an existing repository, do not modify it; choose a new authorized location outside the repository for the lesson. If Git is unavailable, do not install it for this check. Use an approved learning location known to be separate from existing projects and mark the Git-boundary inspection pending. More extensive Git checks belong to lesson 10 and the labs.

## 7. Guided practical activity — create and verify a small project

### 7.1 Purpose and setup

The goal is to create the minimal tree, prove which directory the editor opened, inspect saved files with a shell and explain how a relative path changes when the shell navigates. You will not run independent Python code, install packages or initialize Git.

Use the private approved learning location established in earlier modules. Confirm you are not using a system directory, a shared or synchronized folder, the curriculum source tree, an employer project or an existing repository. Make a new parent folder `module18-lesson02-practice`, then a new child folder `module18-guided`. If either name is already in use, stop and choose a new distinct approved parent; do not overwrite existing work. The child folder must be fresh and empty. If Git is available, perform the optional repository-boundary check before creating lesson files.

Use the file manager to create folders. You may also use the approved editor's Explorer New Folder action within the verified project. Do not enable unnecessary automatic actions, accept unfamiliar tool recommendations or change Workspace Trust just to make a demonstration work.

### 7.2 Open the project folder and create files

1. Open VS Code and select File > Open Folder. Choose `module18-guided`, not its parent and not only an individual file. If switching from a previous workspace, preserve any unsaved work before opening a new folder. Confirm the Explorer top-level folder name and its actual location. If VS Code is unavailable, use the approved editor and file manager as the alternative.
2. In the chosen folder, create `hello.py` using the editor's New File or Save As operation. Confirm that the editor will save plain text with the exact filename. Copy this supplied content:

```python
print("Hello, Module 18!")
```

The statement is supplied for later execution: it asks Python to write the given message to standard output. At this point, saving the source file is sufficient. Do not press Run and do not install Python or an extension when prompted.

3. Create `README.md` with the following text:

```markdown
# Module 18 path practice

Purpose: learn project roots, workspaces and relative paths.

The supplied hello.py file is for later verified Python execution.
No third-party packages are required by the supplied script.
```

4. Create a child folder `notes` and a file `notes/paths.txt` containing exactly:

```text
Relative paths depend on their starting directory.
```

5. Save all three files explicitly. Verify the resulting tree visually. If a file is missing or duplicated, inspect the actual saved location before making any correction. Do not overwrite unrelated files.

### 7.3 Compare Explorer with the terminal

Open a new integrated terminal (View > Terminal) or an approved standalone terminal. Verify the shell type. A new VS Code terminal often starts at the workspace root by default; settings, tasks, profiles and existing sessions can produce other locations. Never assume it is correct.

**PowerShell:**

```powershell
Get-Location
Get-ChildItem -Force
Get-Item -LiteralPath '.\hello.py'
Test-Path -LiteralPath '.\hello.py' -PathType Leaf
Get-Content -LiteralPath '.\hello.py'
```

**Bash/zsh:**

```bash
pwd
ls -a
ls -l ./hello.py
test -f ./hello.py
echo $?
cat ./hello.py
```

Run these only when the initial location has been checked. If the shell did not start at the project root, navigate to the confirmed folder using the file manager or a shell command with the exact authorized path, then recheck. For PowerShell use `Set-Location -LiteralPath` with the real path quoted; for Bash/zsh use `cd` followed by the real quoted path. Do not enter a placeholder or open an unknown directory.

**Expected results (not observations):** the working directory identifies `module18-guided`; the immediate listing shows `hello.py`, `README.md` and `notes`; the file test is true/zero; the text inspection displays `print("Hello, Module 18!")`. This is the source code, not the `Hello, Module 18!` output produced by executing it. Additional entries may exist because of approved editor behavior; investigate unexpected entries without opening secrets or editing metadata. `ls -a` normally also shows `.` and `..`.

Record the actual results in your own evidence sheet. Do not claim that seeing the source proves Python is installed or configured.

### 7.4 Demonstrate path resolution from a different directory

Before running the following steps, predict which of the two file paths will refer to the supplied `hello.py` when the shell is inside `notes/`.

**PowerShell:**

```powershell
Set-Location -LiteralPath '.\notes'
Get-Location
Get-ChildItem -Force
Test-Path -LiteralPath '.\hello.py' -PathType Leaf
Test-Path -LiteralPath '..\hello.py' -PathType Leaf
Get-Content -LiteralPath '..\hello.py'
Set-Location -LiteralPath '..'
Get-Location
```

**Bash/zsh:**

```bash
cd ./notes
pwd
ls -a
test -f ./hello.py
echo $?
test -f ../hello.py
echo $?
cat ../hello.py
cd ..
pwd
```

Check the location after each navigation before running the next command. If navigation fails, stop rather than executing later commands from an unknown directory. Use only the ordinary `notes/` directory you created, not a symbolic link.

| Check inside `notes/` | Expected interpretation |
|---|---|
| `hello.py` in current directory | Absent: false / status 1 in the clean fixture |
| Parent path `../hello.py` or `..\hello.py` | Present: true / status 0 in the clean fixture |
| Read parent path | Saved supplied source text |
| Explorer root | Still `module18-guided` if the workspace was not changed |
| After return to parent | Shell cwd again matches project root |

The key observation is that shell navigation changes the context used for relative paths. It does not move the script or change which folder is opened in the editor. If the first test unexpectedly succeeds, inspect the immediate names and actual cwd: the fixture may contain an additional file or the shell may not be in the intended folder. Do not delete files to make results match the table.

### 7.5 Relate paths to future Python execution (reasoning exercise)

Assume a compatible Python interpreter has already been selected and verified in later lessons. The following table describes hypothetical execution commands, not required commands for this lesson. Do not run these now to satisfy the activity; Python installation and interpreter selection will be studied in lessons 04–06 and actual execution evidence in lesson 14.

| Shell context | Unix-like example | PowerShell example (assuming `python` is verified) | Expected script lookup |
|---|---|---|---|
| Project root | `python3 hello.py` | `python .\hello.py` | Finds supplied file |
| `notes/` | `python3 hello.py` | `python .\hello.py` | Attempts missing file in notes |
| `notes/` | `python3 ../hello.py` | `python ..\hello.py` | Finds supplied file in parent |

These predictions assume the exact example tree, readable source, a working compatible CPython command and a normal local filesystem context. If the interpreter is unavailable, the failure occurs earlier at command lookup. If a file exists but cannot be opened, the issue may instead be permissions or another access problem. Selecting the correct script path does not establish which Python is running or where its dependencies are installed.

When an interpreter receives a script filename, it opens that script according to the path supplied and its execution context. It does not automatically change its cwd to the script's directory just because the script was located elsewhere. Python's module import search is a separate mechanism; the script's location can affect imports without changing cwd. This distinction prepares you for lessons 05–08 without teaching import mechanics prematurely.

### 7.6 Preserve the result and record evidence

Keep the small exercise folder private as a learning artifact. It is not the later lab workspace or an existing software project. Close the terminal and editor only after saving notes. No deletion, recursive cleanup or copying of system directories is necessary. If cleanup is required by your environment owner, use their approved file-management procedure for only your verified lesson artifacts after preserving required evidence; do not delete an unfamiliar folder, metadata directory or unique work.

| Evidence item | Record your actual result |
|---|---|
| Authorization and tool availability | Authorized folder; editor and shell type; optional Git availability |
| Project and workspace roots | Sanitized location; confirm whether editor points to correct folder |
| Initial shell location | Sanitized path or relative representation |
| File names and contents | Exact synthetic names and supplied text, no personal data |
| Child-directory tests | Current-file test result; parent-file test result; interpretation |
| Restored location | Result after returning to root |
| Git boundary | Observed result if applicable, or pending with reason |
| Limitations | Tool unavailable, unexpected entry, platform restriction, or other unverified claim |

Label actual results OBSERVED only when you performed the action. Label predictions EXPECTED, supplied text SUPPLIED, conceptual examples ILLUSTRATIVE and unavailable practical actions PENDING. Redact home paths, usernames and unrelated filenames before sharing evidence. Do not include screenshots of other applications, real projects or credentials. A drawn tree is not proof that files exist.

## 8. Engineering applications and trade-offs

### 8.1 Examples across engineering disciplines

| Discipline | Why reliable project boundaries matter |
|---|---|
| Software and backend engineering | A developer locates a service entry script and its configuration without confusing the service's folder with the larger repository. |
| Data engineering | A pipeline can locate intended test inputs and outputs. Relative paths must be defined against an explicit base to avoid reading the wrong dataset. |
| DevOps and SRE | A build or diagnostic command must run in the intended directory. A wrong root can select a different configuration or change unrelated resources. |
| Machine learning | A small experiment can distinguish source, configuration, documentation and generated results; later it can reconstruct its environment. |
| MLOps and AI engineering | A model or AI service has multiple tooling contexts. Recording project roots, execution context and input assumptions helps explain reproducibility and troubleshooting failures. |

These are applications of the foundational concept, not tasks you need to implement now. Later disciplines introduce data layouts, software packages, deployment configurations, model artifacts and distributed system boundaries in appropriate depth.

### 8.2 Engineering best practices

| Practice | Benefit | Trade-off or limitation |
|---|---|---|
| Choose a single clear project root | Predictable navigation and documentation | A larger system can need multiple project roots |
| Use descriptive, consistent file names | Reduces ambiguous references | Names are not proof of contents or role |
| Prefer relative instructions with a stated starting directory | Better portability across learners' computers | Wrong cwd still causes failures; absolute inputs may be needed for diagnosis |
| Use a verified absolute path during diagnosis | Isolates ambiguous relative-path errors | Machine-specific and potentially private; not ideal for shared docs |
| Keep generated environments separate from source files | Reduces clutter and improves rebuildability | Generated artifacts can be valuable; never delete blindly |
| Keep project structure minimal | Easier for beginners to understand and maintain | Additional folders become useful when responsibilities grow |
| Inspect actual names rather than icons | Detects double extensions and case mismatches | Listings may be filtered or access-restricted |
| Treat project configuration as a trust boundary | Reduces unintended execution or information disclosure | Trust decisions require understanding; a trusted editor alone does not make files safe |

A practical rule: before executing, configuring or versioning a project, identify the actual working context, confirm authorization and inspect the smallest relevant set of files. Prefer explicit and reversible actions to broad changes.

## 9. Evidence-based troubleshooting

Use the following sequence for a path or workspace problem:

```text
Identify the intended file and project
          |
          v
Check editor folder and saved filename
          |
          v
Inspect shell cwd and immediate entries
          |
          v
Resolve the exact relative or absolute path
          |
          v
Check existence, file type and permitted access
          |
          v
Choose the smallest safe correction
          |
          v
Repeat the inspection and record what changed
```

A successful listing does not prove a file is valid Python or that the intended interpreter can execute it. A failed lookup is not evidence that the file was deleted; several contexts or naming conventions could explain it.

| Symptom | Plausible cause | First observation | Smallest safe response |
|---|---|---|---|
| Visible script but shell cannot find it | Different cwd or unsaved document | Current location, actual saved file | Return to correct root or use verified relative path; save intended file |
| `hello.py` absent but `hello.py.txt` exists | Hidden extension or wrong Save As format | Exact listing and plain-text file type | In the disposable folder only, preserve and rename the known file using the editor/file manager after confirming destination does not exist |
| Same-looking name behaves differently | Capitalization or similar-looking characters | Exact actual name, case | Use the actual name; do not bulk rename |
| Path with spaces is split | Missing quotes | Review the literal argument and shell syntax | Quote the verified path |
| Explorer and terminal lists differ | Exclusions, hidden entries, different roots or permissions | Explorer root, cwd, hidden-inclusive listing | Reconcile context; do not globally disable exclusions or security settings |
| New terminal opens in unexpected directory | Profile, terminal setting or a different root | Shell cwd and editor context | Navigate deliberately to the approved project; defer settings changes |
| Git reports a parent directory | Folder lies within a repository or Git context is overridden | Verified working-tree root and authorized location | Stop; choose a new approved location outside existing repository; do not initialize or alter metadata |
| `.venv/` is absent | Environment has not been created | Current lesson scope and project tree | Expected for this lesson; wait for environment lesson |
| Access denied | Permission or policy restrictions | Error and authorized scope | Stop and ask environment owner; do not escalate privilege |
| File is present but Python command is missing | Interpreter not installed/available or lookup issue | Command availability (later lesson) | Record pending; no installation or PATH editing here |

### Worked troubleshooting case

**SUPPLIED scenario:** The editor opens `module18-guided/`, and the terminal reports `module18-guided/notes/`. The terminal cannot find `hello.py`, but a test of `../hello.py` succeeds.

**Reasoning:** The editor points to the project root, the terminal to the child directory. The relative name `hello.py` selects the wrong candidate path in the child directory. There is evidence that the parent path exists; there is no evidence that Python itself is broken.

**Safe correction:** Either use the known parent-relative path for a read-only check, or return to the parent and verify cwd. No file duplication, interpreter reinstallation, PATH modification or global editor change is justified.

**Verification:** Inspect the file from the root using the correct shell command. Record the observed source text and location. Program execution remains unverified unless later performed with the correct interpreter.

## 10. Independent practice and evidence

Try these tasks before checking the solutions in the next section. Do not create additional real repositories or alter your system. Use the existing synthetic fixture or draw a separate example on paper.

### Exercise A — Draw and label the project

Without copying the diagram, draw the created tree and label the project root, one parent, one child, two sibling files and the notes directory. Classify each file by responsibility. Add dashed annotations for the future `.venv/`, `.git/` and `.vscode/` locations without actually creating them.

### Exercise B — Predict paths from three starting points

Given this **ILLUSTRATIVE** tree:

```text
practice/
├── project-a/
│   ├── hello.py
│   └── notes/
│       └── progress.txt
└── project-b/
    └── hello.py
```

Write relative paths to `project-a/hello.py` from `practice/`, `project-a/` and `project-a/notes/`. Explain why `hello.py` from `project-b/` refers to a different file. Use either Windows or Unix-style syntax consistently.

### Exercise C — Inspect independently

With your actual authorized lesson folder open, identify the root in the file manager, editor and shell. Read the supplied README from the shell using the same read-only method learned in section 6, substituting the exact known filename. Navigate to `notes/`, predict both file-test results, perform them and return to the root. Explain why the editor does not change its workspace folder when you navigate. If the editor or terminal is unavailable, write the predictions and mark actual verification pending.

### Exercise D — Diagnose three hypothetical failures

For each, write the intended state, evidence to collect, plausible explanation, safe correction and verification:

1. The editor shows `hello.py` but the actual directory listing shows `hello.py.txt`.
2. A Git root inspection reports a parent repository outside the intended project folder.
3. A colleague's README contains their own absolute home-directory path, which does not exist on your computer.

Do not deliberately create these failures in an existing project. They are supplied diagnostic situations.

### Exercise E — Explain the tooling boundaries

Teach another learner why `.git/`, `.vscode/` and `.venv/` are not interchangeable. Explain why you would not copy a virtual environment between unrelated computers, and why a leading dot does not make information secure. Keep the explanation conceptual; environment creation and Git operations remain later lessons.

**Evidence template:** task | prediction | action | actual observation or pending reason | explanation | safe next step. An independent attempt must demonstrate reasoning, not merely copy the guided record.

## 11. Knowledge assessment

Attempt these questions without looking at the answers. The target below is a formative recommendation for this lesson, not the module's final project rubric.

| # | Question |
|---:|---|
| 1 | What is a file tree, and what do its branches and indentation represent? |
| 2 | What is the difference between a filesystem root and a project root? |
| 3 | What makes an absolute path different from a relative path? |
| 4 | Is `C:Learning\hello.py` a fully qualified Windows path? |
| 5 | From `module18-guided/notes/`, which relative path selects the parent's `hello.py`? |
| 6 | If two terminals are in different folders, must the same relative path identify the same file? |
| 7 | Does opening a single folder in VS Code require a `.code-workspace` file? |
| 8 | Does a multi-root workspace merge its folders or Git histories on disk? |
| 9 | Can a project exist without a Git repository? |
| 10 | If Git reports an ancestor directory as its working-tree root, why should you stop before Git write operations? |
| 11 | What is the purpose of `.vscode/`, `.venv/` and a typical `.git/`? |
| 12 | Does a hidden file or leading dot protect confidential data? |
| 13 | What do `Get-ChildItem -Force` and `ls -a` help inspect, and what do they not prove? |
| 14 | Why could a file shown as `hello.py` actually be `hello.py.txt`? |
| 15 | Does reading `print("Hello, Module 18!")` with a shell text command prove the program executed? |
| 16 | Why can a correct script path still produce a Python execution failure? |
| 17 | What is the advantage and limitation of documenting relative paths? |
| 18 | If an approved directory or editor is unavailable, what should you record instead of claiming practical success? |

### Answer key — read after attempting

1. A representation of parent/child filesystem relationships; branches and indentation show which entries are contained under directories.
2. The filesystem or volume root is a top-level location; the project root is a chosen directory organizing a particular project.
3. A fully qualified absolute path fixes its starting location; a relative path depends on a base directory used by the relevant tool.
4. No. Without the backslash after the drive designator, it is drive-relative. `C:\Learning\hello.py` is fully qualified.
5. `../hello.py` (Bash/zsh) or `..\hello.py` (PowerShell in the local Windows filesystem).
6. No. Their starting directories may differ.
7. No. Opening one folder is enough; a saved workspace configuration file is optional.
8. No. It combines editor contexts, not physical folders or Git histories.
9. Yes. Source and documentation can exist without Git metadata.
10. Git may target a broader existing working tree. Verify root and authorization; choose a separate location before initializing or making changes.
11. `.vscode/` holds optional folder-specific editor configuration; `.venv/` commonly holds a project environment; `.git/` typically holds Git administrative state. They have different owners and purposes.
12. No. Visibility conventions are not authorization or encryption.
13. They list entries including otherwise omitted hidden/dot entries according to platform behavior. They do not override access restrictions or establish file validity, security or program execution.
14. The file manager may hide known extensions, or the editor may have appended `.txt` during saving. Inspect the real name.
15. No. It demonstrates saved source text, not interpreter execution or stdout from the script.
16. The interpreter may be missing, incompatible or misconfigured; the file may be unreadable or invalid, or execution may fail for another reason.
17. They reduce machine-specific assumptions, but their intended base directory must be documented and verified.
18. Record conceptual predictions and actual practical checks as PENDING with the access/tool blocker and safe next action.

**Independent exercise B solution:** From `practice/`, `project-a/hello.py`; from `project-a/`, `hello.py`; from `project-a/notes/`, `../hello.py`. The `project-b/hello.py` file has its own distinct directory location. Use corresponding backslashes for ordinary Windows filesystem paths. Exercise D: inspect actual filename and preserve before a scoped rename if authorized; stop at unexpected Git root and select separate workspace; document the project-root-relative instruction and verify it locally instead of copying another person's home path.

## 12. Mastery verification and transition

### 12.1 Conceptual and practical checks

| Mastery gate | Required evidence |
|---|---|
| File-tree understanding | Draw correct tree and identify relationships and file roles |
| Path reasoning | Resolve paths correctly from root and child directory |
| Context distinction | Explain project root, workspace, cwd and Git working-tree root without conflating them |
| Workspace creation | Actual authorized small directory and saved files, verified via available editor and shell |
| File inspection | Exact name, existence/type check and supplied text inspected independently |
| Navigation | Demonstrate changed cwd and correct parent-relative lookup, then return to root |
| Tool awareness | Explain future local/generated state and optional workspace configuration; no unnecessary tool installation |
| Safety and evidence | No unauthorized or destructive activity; expected versus actual evidence clearly separated |

Suggested formative knowledge target: at least 15 of 18 answers correct, including questions 4, 5, 10, 12 and 18. This is an instructional target chosen for this lesson; the module's formal assessment remains in its designated files. Correct misunderstandings using the relevant section and repeat equivalent questions. A score alone does not demonstrate practical competence.

### 12.2 Status and remediation

- **PASS:** Correct explanations and actual core file creation, inspection and path-navigation evidence on an authorized environment; no safety violation. If an alternative approved editor was used, note any VS Code-specific demonstration still pending.
- **REMEDIATE:** A correctable knowledge or practical mismatch exists. Diagnose the smallest cause, make a safe correction and repeat the relevant check.
- **PENDING:** A required tool or authorized environment is unavailable; predictions alone cannot establish actual performance. Complete conceptual practice and record what must be demonstrated later. Optional Git or Python operations are not core requirements for this lesson.
- **STOP:** Unexpected existing work, sensitive information, unauthorized access or unsafe changes are encountered. Preserve unique work, stop and seek appropriate assistance before retesting.

Before proceeding, write a short explanation in your own words answering: “Why can VS Code show a file while my terminal cannot find it, and how would I verify the actual location safely?” Include the difference between reading and executing a file. Record one corrected assumption in your learning notes.

### 12.3 Connection to subsequent learning

The next lesson explains editor extensions and trusted editor configuration. Later, interpreter selection and virtual environment lessons reuse the project root and workspace context; version-control lessons reuse the distinction between Git working-tree root and shell cwd; the documentation and health-check lessons require reliable relative instructions and verified file locations. The module prepares you for the integrated Stage 0 capstone, subsequent Stage 1 Linux studies and later formal Python programming, rather than replacing those gates.

**Next scheduled file:** `03-extensions-and-trusted-editor-configuration.md`

Do not advance until the conceptual checks are satisfactory and any practical blockers are clearly recorded. Preserve the original curriculum structure and keep this lesson's disposable project separate from subsequent laboratories.
