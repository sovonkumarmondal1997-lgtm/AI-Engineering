# 01 — Editor, IDE, VS Code and Integrated Terminal

## 1. Lesson orientation

| Curriculum level | Original designation |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` (Stage 0) |
| Category | `C05-Developer Tools and Programming Readiness/` |
| Module | `18-Developer-Workstation-and-Programming-Readiness/` |
| File | `01-editor-ide-vscode-and-integrated-terminal.md` |
| Previous file | `README.md` |
| Next lesson | `02-file-tree-workspaces-and-project-structure.md` |
| Learning level | Foundational; no independent programming required |

Imagine that a colleague gives you a Python file. You open it in Visual Studio Code (VS Code), see the text on the screen and expect a result. Nothing happens. This is normal: reading a program, saving a program and executing a program are different operations performed by different software components.

This lesson establishes a mental model of those components. You will learn to navigate an editor, save a harmless text file, independently inspect the saved content and compare two shell sessions. Later lessons will teach how to install and select Python, isolate dependencies and execute supplied programs. You do not need to install Python or write Python code for the core activity in this lesson.

### 1.1 Learning objectives

By the end, you should be able to:

- Distinguish a text editor, source-code editor, integrated development environment (IDE), terminal emulator, shell and interpreter.
- Identify VS Code's Explorer, editor tabs, Command Palette, Terminal, Output and Problems views, and recognize the Activity Bar and Status Bar.
- Explain how an editor's in-memory document relates to a saved file and how an operating system supports both file access and program execution.
- Explain why VS Code, a Python extension and a Python interpreter are separate components.
- Identify the active shell and its current working directory, and compare an integrated terminal with a standalone terminal.
- Save and independently locate a synthetic file, diagnose simple mismatches safely, and record observations without exposing personal information.

### 1.2 Prerequisite recall

| Earlier module | Knowledge reused here |
|---|---|
| 01 — Computer Systems and Digital Literacy | Applications, hardware, software and operating systems |
| 08 — Operating Systems and Process Management | Program versus process; parent and child processes; access permissions |
| 10 — Filesystems, Files and Data Formats | Files, directories, filenames, extensions and paths |
| 11 — Terminal, Shell and Linux Fundamentals | Shell commands, working directory, standard streams and safe command usage |
| 12 — Programs, Languages and Runtime Foundations | Source code, executable, interpreter and runtime |

Before continuing, explain why an application shown on the screen is a running process, why a file extension alone does not execute a file, and why `notes.txt` can identify different files in two directories. Revisit the relevant earlier module if these distinctions are unclear. Read the module `README.md` and record the orientation prerequisite checks before attempting the practical activity.

**Scope:** We will not install extensions, configure Python, modify PATH, create Git repositories, write independent programs, configure debugger launch files, automate tasks or use AI coding agents in this lesson. The goal is understanding and verifying the basic editing and execution workflow.

## 2. Fundamental concepts — from text to running software

### 2.1 Text editor

A text editor is an application for reading and modifying plain-text documents. Plain text consists of characters represented by encoded bytes when stored. It does not require the rich document formatting of a word processor.

For example, a file called `lesson01-notes.txt` might contain:

```text
Editor and shell are different tools.
```

A text editor lets you insert characters, remove characters, save changes and reopen that file. It does not have to understand a programming language. Windows Notepad and a plain-text editing mode in another approved application are examples of tools that can edit such a file.

**Why it matters:** Source code and many software configuration files are text. Developers must be able to distinguish the contents of those files from the application displaying them. A rich-text document named with a `.py` suffix is not necessarily a valid plain-text Python source file.

### 2.2 Source-code editor

A source-code editor is a text editor designed to help developers work with programming languages and related project files. It can offer features such as:

| Feature | Purpose | Limitation |
|---|---|---|
| Syntax highlighting | Color different parts of a language to make text easier to read | Color does not establish that the code is correct |
| Line numbers | Identify where text or an error is located | A line number is a location, not an explanation |
| Indentation support | Help maintain whitespace and readable structure | Automatic indentation can still be wrong for the intended logic |
| Search and navigation | Locate files and symbols | Search results depend on the scope and configuration |
| Code completion | Suggest possible words, functions or symbols | Suggestions are not proof of correct behavior |
| Diagnostics | Display problems detected by configured tools | Missing warnings do not establish correctness |

Language support may be built in, added through extensions, or provided by external tools. VS Code is a source-code editor with a workbench that can combine editing, language support, execution, debugging and source-control interfaces.

### 2.3 Integrated development environment (IDE)

An **IDE** brings several software-development capabilities together in one environment. Typical capabilities include a source editor, project navigation, language analysis, integration with build or execution tools and a debugger. Some IDEs include additional tools; others depend on separately installed components.

The word *integrated* means the components can coordinate work through common interfaces. It does not mean they are all the same executable or that a language runtime is necessarily bundled.

A full-featured IDE and a configurable source-code editor are not mutually exclusive categories. VS Code can provide IDE-like workflows when appropriate language support and tools are available. Examples of dedicated IDEs include Visual Studio and PyCharm. Visual Studio and Visual Studio Code are different products.

| Consideration | Plain-text editor | Configurable source-code editor | Full-featured IDE |
|---|---|---|---|
| Typical use | Simple text edits | General coding across languages | Integrated language/project workflows |
| Language assistance | Little or none | Built-in and extensible | Often extensive, depending on language |
| Execution/debugging | Usually separate | Can integrate external tools | Often integrated |
| Setup | Usually minimal | Depends on extensions and runtime | Depends on product and project requirements |
| Resource use | Often modest | Varies with project and extensions | Varies with product, indexing and features |

These are typical trade-offs, not guaranteed performance rankings. Choose the simplest authorized environment that supports the work. A plain-text editor and separate shell are sufficient to learn the core concepts of this lesson.

### 2.4 Terminal and terminal emulator

A terminal is an interface through which a user interacts with text-based applications. Modern graphical terminal emulators display text, accept keyboard input and communicate with command-line processes. A terminal can display a shell, an interactive interpreter, or another command-line application.

For example, Windows Terminal is a host application that can present PowerShell or Command Prompt. VS Code includes an integrated terminal interface. A standalone terminal and VS Code's integrated terminal can both host the same kind of shell.

The terminal itself is not necessarily the program that understands shell command syntax. Think of the terminal as the communication interface, not the language that interprets your instructions.

### 2.5 Shell

A shell is a program that accepts commands and interprets shell-specific syntax. Examples include PowerShell, Bash, zsh and Windows Command Prompt (`cmd.exe`). A shell can perform operations internally using built-in commands or functions, or it can request that the operating system start an external program.

For example, Bash has a built-in `pwd` command for reporting its current directory. Running that command does not require launching Python. Conversely, asking a shell to execute a Python file requires an available, appropriate interpreter command.

Different shells have different command syntax, quoting, variable expansion and startup configuration. A Windows machine may run Bash, and PowerShell is also available on operating systems other than Windows. Identify the shell before selecting commands; do not infer it solely from the operating system or the shape of the prompt.

### 2.6 Interpreter and runtime

An interpreter is software that executes instructions expressed in a programming language according to that language's implementation. CPython is a widely used implementation of Python. Its runtime provides execution machinery and supporting facilities such as built-in operations and access to the standard library.

For a normal saved Python script, CPython reads the source, parses and compiles it into an internal bytecode representation, then executes it through its runtime. This is a simplified implementation-specific model; other Python implementations and execution modes may differ. You will study Python behavior more deeply in later modules.

A source-code editor may recognize `.py` files without being able to execute them. A language extension may add completion and execution commands without itself being the interpreter. A Python interpreter can run a script from a standalone terminal without VS Code at all.

### 2.7 One example connecting all six concepts

Imagine receiving a supplied `hello.py` file with this content:

```python
print("Hello, Module 18!")
```

This is a **SUPPLIED** example, not a coding exercise. The statement asks Python to display the quoted message. You are not expected to memorize the syntax. The expected output, if executed using a compatible interpreter in a suitable environment, is `Hello, Module 18!` followed by a newline.

| Component | Responsibility in this example |
|---|---|
| Text editor | Displays and saves the characters in `hello.py` |
| Source-code editor | Adds language-aware editing conveniences |
| IDE or IDE-like workbench | Coordinates editing, project inspection and execution interfaces |
| Terminal emulator | Presents text input and output |
| Shell | Interprets the launch command and requests the interpreter process |
| Python interpreter/runtime | Reads and executes the supplied Python instructions |
| Operating system | Manages processes, memory, files, I/O and access rights |

Opening the file is not executing it. Saving the file is not executing it. Syntax highlighting is not execution evidence. The ordinary editing action changes document state; a separate launch action initiates execution. Some configured tools may run automatically on opening or saving a workspace, which is why trust and configuration matter.

## 3. Understand the Visual Studio Code workbench

### 3.1 What VS Code provides

The desktop VS Code application presents a workbench: a graphical interface combining editors, navigation views, commands and supporting tools. Its language and tooling features can vary by version, enabled extensions, workspace trust, platform and configuration. For this lesson, use an existing approved local desktop installation if available. Browser-based editors, WSL and remote workspaces can behave differently; they are not required.

The following schematic is an **ILLUSTRATIVE** default-style layout, not a screenshot. Panels and bars can move or be hidden.

```text
+----------------------------------------------------------------+
| Menu / title area                  Command Palette when opened |
+----+-------------------+---------------------------------------+
| A  | Explorer          | Editor tabs: lesson01-notes.txt       |
| c  | lesson01-demo/    +---------------------------------------+
| t  |  lesson01-notes.txt| Editor area                          |
| i  |                   | 1 Editor and shell are different ... |
| v  |                   |                                       |
| i  |                   |                                       |
| t  |                   +---------------------------------------+
| y  |                   | Problems | Output | Terminal | ...    |
|    |                   | Selected panel: shell prompt/output    |
+----+-------------------+---------------------------------------+
| Status Bar: language mode, line/column, other available status |
+----------------------------------------------------------------+
```

The schematic shows the approximate layout; available labels and panel placement can differ.

### 3.2 Six essential interface areas

| Area | What it displays or does | What it does not establish |
|---|---|---|
| Explorer | Workspace file/folder hierarchy and file navigation | That a terminal is currently in the same folder |
| Editor tabs | Documents opened in editor groups; may indicate unsaved changes | That the current text has been saved or run |
| Command Palette | Searchable VS Code actions by name | A shell command interpreter |
| Terminal | Interactive sessions with shells or other CLI processes | That a specific Python environment is selected |
| Output | Text produced by selected VS Code services or extension output channels | All terminal activity or program output in every configuration |
| Problems | Diagnostics reported by language services or configured tools | That code has been executed or is correct |

The **Activity Bar** switches between major views such as Explorer, Search, Source Control, Run and Debug, and Extensions. The **Status Bar** shows contextual status, such as cursor position, language mode and sometimes tool information. Their layout and available entries depend on the installed application and configuration.

**Important distinction:** The Output view is not a universal stdout stream. A script executed in an integrated terminal commonly writes output there, while an extension can send diagnostic or service messages to its own Output channel. The Problems view aggregates reported diagnostics. If Problems is empty, that only means no problems are currently reported there, not that a program has passed a test.

### 3.3 Command Palette versus shell prompt

The Command Palette accepts names of editor actions, for example `View: Toggle Terminal` or `Python: Select Interpreter` when the relevant feature is available. These actions are registered with the editor, including by extensions.

A shell prompt accepts commands in the active shell's syntax, for example `pwd` in Bash or `Get-Location` in PowerShell. These do not belong in the Command Palette as shell commands. Conversely, typing `Python: Select Interpreter` at a shell prompt will not normally invoke the VS Code action.

| Intent | Appropriate place |
|---|---|
| Open the terminal view | VS Code menu or Command Palette |
| Type notes into a document | Editor area |
| Inspect the working directory | Shell prompt |
| Inspect reported diagnostics | Problems view |
| Inspect extension/service messages | Relevant Output channel |

### 3.4 Useful navigation actions

| Action | Menu or action name | Default shortcut (where applicable) |
|---|---|---|
| Open a folder | File > Open Folder | Use menu for this lesson |
| Open Command Palette | View > Command Palette | Ctrl+Shift+P (Windows/Linux), Cmd+Shift+P (macOS) |
| Save active document | File > Save | Ctrl+S (Windows/Linux), Cmd+S (macOS) |
| Show integrated terminal | View > Terminal | Ctrl+backtick (Windows/Linux), Control+backtick (macOS) |

Use menu actions if shortcuts differ due to keyboard layout, custom bindings or product version. Opening a folder changes the editor's workspace context. Saving writes the selected document to its target file; this can overwrite prior content, so restrict it to your new synthetic file. Opening a terminal may start a shell and run configured startup code. Use only an approved known local environment; do not approve unfamiliar prompts.

## 4. Internal working mechanisms

### 4.1 Editing and saving: memory versus persistent storage

When an editor opens a local text file, it reads its contents through operating-system file services and represents the editable document in memory. You can change this representation before it is saved to the filesystem. On save, the editor encodes the document into bytes and writes the destination file using operating-system services.

```text
Existing file on filesystem
          |
          | read / decode
          v
Editor document in memory
          |
          | keyboard edits
          v
Changed document in memory
          |
          | save / encode / write
          v
Updated saved file
```

The schematic illustrates logical states; it does not specify the editor's internal save algorithm. Filesystem caching, encoding, line endings and the editor's save implementation affect how bytes are written. A successful save does not itself prove a durable backup or survival of sudden power failure.

Example: your saved file contains `Version A`. You type `Version B` into the editor. If the change has not been saved, an independent reader of the on-disk file may still see `Version A`. If Auto Save is active or a configured action saves the document, the saved content may already be `Version B`. Observe actual behavior rather than assuming that Auto Save is off. Do not change global settings for this activity.

The editor's unsaved-change indicator can help, but an independent file read is stronger evidence of what is currently available on disk. The editor may also restore unsaved buffers after restart; reopening a tab alone is not conclusive proof that its content is stored in the file.

### 4.2 Terminal, shell and child-process execution

The terminal displays the shell's prompt, receives keyboard input and passes it to the interactive process. In a typical local VS Code desktop session, a terminal communication layer (often based on a pseudoterminal or platform console facilities) connects the visible terminal interface with the shell process. Platform details differ between Unix-like systems and Windows.

The shell parses the command. For a built-in command, it can perform the operation itself. For an external executable, the shell resolves the command and requests process creation or execution from the operating system. The launched program receives arguments and an execution environment according to shell and OS rules. A normal foreground program returns control to the shell when it exits; details vary for background or interactive programs.

```text
Keyboard input
    |
    v
Terminal interface (integrated or standalone)
    |                   ^
    | input             | displayed text
    v                   |
Shell process -----------+
    |
    +-- builtin command: handled by the shell
    |
    +-- external command: resolve executable and request execution
                            |
                            v
                     Operating system
                            |
                            v
                     Program process
                     output / error / termination status
```

Standard input (stdin) supplies input to a program; standard output (stdout) carries ordinary output; standard error (stderr) carries diagnostics or other error-stream messages. These streams can appear together in a terminal and can be redirected. Exit status is separate termination information. These are logical channels; not every command-line program uses them in the same way, and interactive terminals may involve additional terminal-specific behavior.

### 4.3 The file-to-process chain for supplied Python

```text
Editor ------ save ------> hello.py on filesystem
                                |
User ------ terminal ------ shell   launch command identifies file
                              |  |
                              v  v
                     Operating system starts
                        Python interpreter
                              |
                     reads and executes source
                              |
                    stdout / stderr / status
                              |
                  terminal display / shell state
```

The shell is responsible for shell syntax and command resolution; Python is responsible for the Python source. The interpreter process reads the saved script. The OS supplies the process and filesystem facilities. The terminal presents text. The shell receives termination information. VS Code can coordinate these actions but does not replace the runtime.

A command such as `python3 hello.py` is a conceptual example of a shell invocation. `python3` is the interpreter command name and `hello.py` is a script-path argument. It only works if the shell resolves an appropriate interpreter and the script path is valid. Windows may use another verified command or launcher. Do not run this example in the core exercise; installation and selection are lessons 04–05, and the verified program execution exercise is lesson 14.

### 4.4 VS Code language integration

A language extension adds editor capabilities for a language. Some capabilities depend on additional extensions, language servers or tools. A language server can analyze documents to provide information such as completion or diagnostics; its analysis is not equivalent to running the user's program.

```text
VS Code workbench
  +-- editor and language services --> completion / diagnostics
  +-- Python-related extension(s) --> interpreter selection / run actions
                                           |
                                           v
                                  selected Python executable
                                           |
                                  execution via appropriate
                                  terminal or tool interface
```

The Microsoft Python extension provides Python-specific integration, including interpreter selection and run actions. It is separate from the actual Python interpreter, which must be available independently. Debugging and other tools may involve additional components. The exact implementation and UI can change with extension versions.

For a common Run Python File in Terminal workflow, the extension arranges for the saved Python script to run using the selected interpreter through a terminal. Other launch paths, such as debugging or sending selected lines to an interactive interpreter, may differ. Do not treat every run button as having the same behavior or assume it runs the same file, directory or environment as a manually typed shell command. Lesson 05 verifies interpreter alignment, lesson 09 covers debugger purpose, and lesson 14 verifies actual execution and results.

## 5. Working directory and terminal context

### 5.1 Three independent locations

The workspace folder is the folder opened in the editor. The active file is the document currently being edited. The shell's current working directory (cwd) is the location used as the starting point for ordinary relative filesystem paths. These locations can differ.

Illustrative layout:

```text
learning-workspace/
└── lesson01-demo/
    ├── lesson01-notes.txt
    └── examples/
        └── sample.txt
```

If Explorer shows `lesson01-demo/`, the active file might be `examples/sample.txt` while the shell is in `lesson01-demo/`. Opening `sample.txt` does not automatically move the shell into `examples/`. A relative path such as `examples/sample.txt` can be interpreted from the shell's cwd. Relative-path behavior is developed more fully in lesson 02.

### 5.2 Integrated versus standalone terminal

| Property | VS Code integrated terminal | Standalone terminal |
|---|---|---|
| Interface | Inside the editor workbench | Separate terminal application/window |
| Shell | Selected installed shell/profile | Selected installed shell/profile |
| Working directory | Commonly starts at the opened workspace root in a normal local single-folder workflow | Depends on launcher, profile and starting location |
| Environment | May inherit editor process environment and be affected by editor/extension integration and shell startup | May inherit a different launching process environment and shell startup configuration |
| Permissions | Normally operates within the permissions of its host/user context | Normally operates within the permissions of its host/user context |
| Convenience | Keeps file navigation and command output close together | Independent session useful for comparing behavior |

Two terminals can host separate instances of the same shell. Each session has its own context. A change of cwd in one session does not ordinarily change the other session's cwd. Their environment variables, command resolution, startup scripts and profiles can differ even when both are on the same computer.

A new integrated terminal commonly starts in the workspace root, but terminal configuration, split terminals, previous sessions, shell startup and remote contexts can alter this. Inspect its actual location rather than relying on the default. In PowerShell, `Get-Location` reports the session's current provider location; in this lesson we require a filesystem location, not a registry or other provider location.

## 6. Safe setup and commands

### 6.1 Practical requirements and boundaries

Use an authorized local computer, an existing approved desktop VS Code installation if available, and an ordinary shell. You need permission to create a single small disposable folder and text file within the private learning workspace established in Module 00. No administrator access, additional hardware, GPU, cloud account, paid service, Python interpreter, Git repository or new extension is required for the core practical activity.

If VS Code is unavailable, use an approved plain-text editor and standalone terminal for the saved-file exercise. Use the schematic in Section 3 for conceptual UI practice and mark the live VS Code-specific observations PENDING. If you cannot write files, use the supplied paper scenario and mark live editing and shell verification PENDING. Do not obtain or install tools without permission. When later authorized to acquire VS Code, use the official product entry point `https://code.visualstudio.com/` or an approved organizational distribution channel, and follow the applicable platform guidance. Installation itself is not part of this activity.

Keep Workspace Trust enabled. Restricted Mode can limit terminals, extensions, debugging, tasks and other execution features. It is a protection layer, not a complete sandbox. Never grant trust simply to dismiss an unexpected warning or make an unknown repository run. For a self-created, empty folder containing only your synthetic file, follow the environment owner's trust policy; if the terminal is unavailable, use the approved standalone-terminal alternative and mark the integrated check pending. Do not override security policies, run as administrator, open unrelated folders or change editor-wide settings.

### 6.2 Read-only command reference

Run only commands for the actual shell you identified. Text in the code blocks is the command to type; do not type a displayed prompt such as `$` or `PS>`. Each command assumes that the current shell is in the intended filesystem context; file-read commands assume that the named synthetic file exists in that directory. Stop if the path is unexpected. Do not run commands against unrelated personal or work files.

| Task | PowerShell | Bash/zsh | Windows Command Prompt |
|---|---|---|---|
| Inspect current directory | `Get-Location` | `pwd` | `cd` (no arguments) |
| Read the saved synthetic file | `Get-Content -LiteralPath ./lesson01-notes.txt` | `cat ./lesson01-notes.txt` | `type lesson01-notes.txt` |
| Optional: inspect how the editor CLI resolves | `Get-Command code -All` | `command -v code` | Not required in this lesson |
| Optional: report editor CLI version | `code --version` | `code --version` | `code --version` |

#### PowerShell — inspect location and file

```powershell
Get-Location
Get-Content -LiteralPath ./lesson01-notes.txt
```

- `Get-Location` takes no argument here and reports the current PowerShell location. In the filesystem provider it identifies the current directory. It does not navigate or modify files.
- `Get-Content` reads content. `-LiteralPath` interprets the supplied path literally rather than as a wildcard pattern. `./` means the current directory; `lesson01-notes.txt` identifies the exercise file. This reads text, not executes it.
- Expected: a directory path and the saved synthetic line. Compare the reported path with the editor's folder first, then compare the file contents. If the location differs, use the safe navigation method already learned in Module 11 or open an approved shell directly at the intended folder. If the file is not found, inspect its filename and saved location before retrying.

#### Bash or zsh — inspect location and file

```bash
pwd
cat ./lesson01-notes.txt
```

- `pwd` means print working directory. With no arguments it reports the current directory according to shell rules, which can preserve logical symbolic-link paths. It does not move you to that location.
- `cat` reads the named file and writes its contents to standard output. The argument is the relative path `./lesson01-notes.txt`. No redirection is used, so this does not intentionally overwrite a file. Only read the small known text fixture.
- Expected: a path followed, in the second command, by the saved text. If a path representation differs due to a symbolic link, do not assume the two paths refer to different files; investigate using earlier filesystem knowledge. If the file does not exist or cannot be read, stop and inspect the path/permissions rather than changing permissions or adding elevation.

#### Windows Command Prompt — awareness and alternative

```cmd
cd
type lesson01-notes.txt
```

- `cd` with no arguments in Command Prompt displays the current drive and directory. This is different from Bash's `cd` with no arguments, which normally moves to the home directory. Do not interchange the two commands across shells.
- `type` displays the contents of the named text file. Its argument is a relative filename. It is not the same command as the Bash shell's `type`, which describes how a command name would be interpreted.
- Expected: the current location and saved synthetic text. Check the drive, directory and filename. No write, permission or system configuration change is requested.

### 6.3 Optional editor CLI verification

VS Code's command-line interface (CLI) can provide editor launch and inspection options. The command `code --version` asks the installed CLI to report version information. `--version` is an option, not a filename. It may show additional build and architecture information; do not assume identical output formatting across versions.

If you already have an approved VS Code installation, inspect how the `code` name is resolved before invoking it:

```powershell
Get-Command code -All
```

```bash
command -v code
```

`Get-Command` discovers commands by name; `-All` can show multiple matches. `command -v` reports the shell's resolution of the name, which may be an executable path, alias, function or built-in depending on context. Neither command proves the discovered program is trustworthy. If resolution is unexpected, ambiguous or absent, stop the optional step. Do not edit PATH or run an unknown alias or script. If you can establish that the resolved command is the authorized VS Code CLI, enter:

```text
code --version
```

Use this same command only in the shell where the approved CLI was verified. Expected: installed CLI version information. A command-not-found result indicates the CLI was not resolved in that shell; it does not prove the graphical editor is absent. Check the running application's About information through the UI instead. An approved installation may require reopening a terminal or the editor for environment changes to be reflected. No installation or PATH repair is required in this lesson. A version string alone is not proof of software authenticity or current compatibility.

## 7. Guided practical activity — edit, save and independently inspect

**Purpose:** Demonstrate the roles of the editor, terminal and shell without writing or executing a Python program. This lesson-level activity is not the later guided lab or assessed module project.

### Step 1 — establish a disposable workspace

1. In your authorized private learning workspace, use the file manager to create a new folder named `lesson01-demo`. If that folder exists, choose another clearly labeled unused name; do not overwrite anything. Ensure you are not opening the root of a drive, your whole home directory, an employer repository or an unfamiliar project.
2. Launch the approved VS Code desktop application. Use File > Open Folder and select the new folder. Read any trust notification and apply the safety requirements in Section 6.1. If the editor is not available, use the alternative track.
3. Locate Explorer, editor tabs, Command Palette, Terminal, Output and Problems. Do not execute an action merely because you found it. In the Command Palette, search for a harmless view command and dismiss the palette or use it to show the terminal when permitted.
4. Record the folder name, application and any availability/trust limitations. Keep actual absolute paths private or redact usernames and unrelated directory details before sharing.

### Step 2 — create and save a synthetic text file

Create a new file called `lesson01-notes.txt` using Explorer's new-file action or File > New Text File followed by Save As. Confirm the destination is the new folder and the file does not already exist. Enter exactly:

```text
Editor and shell are different tools.
```

Save using File > Save or the platform-appropriate shortcut. Verify that the file appears in Explorer and the active tab is the intended file. Use the OS file manager to independently confirm its filename and location. Expected folder contents:

```text
lesson01-demo/
└── lesson01-notes.txt
```

The actual editor may create unrelated authorized metadata automatically depending on configuration. Do not delete unexpected files; record them and investigate before proceeding. The example shows only the learner-created file.

### Step 3 — verify the integrated shell

If available and permitted, open View > Terminal. Identify the selected shell using the terminal tab/profile information; if uncertain, do not guess from the prompt alone. Run the location command for that shell from Section 6.2. Compare the reported location with the authorized folder. If they differ, inspect and use only the known safe navigation technique from Module 11 to reach the folder. Recheck before reading.

Then run the appropriate file-read command. Expected saved content:

```text
Editor and shell are different tools.
```

Record the actual result. The command is reading a file as text. No Python process has been requested by this activity. Avoid typing the text of the file at the shell prompt as a command.

### Step 4 — compare saved and unsaved content

In the same synthetic editor tab, replace the line with:

```text
A saved file can be inspected independently.
```

Before explicitly saving, predict what the independent reader will show. If Auto Save or another save action has already saved the file, the new line may already be visible. Without changing Auto Save settings, read the known file again in the authorized shell. Record what actually happened. If the file was not saved, the old line may remain on disk while the editor shows the new line.

Now explicitly save the synthetic document and independently read the file again. Expected final text:

```text
A saved file can be inspected independently.
```

Verify the exact line and correct file location. If the result is different, check the tab, path, save status and any actual save error. Do not assume every discrepancy is an editor bug. This exercise intentionally replaces only the supplied practice line; no unique work should be lost.

### Step 5 — compare a standalone terminal

Open an approved standalone terminal application. Identify its active shell. Run the location command appropriate to that shell without assuming that it starts in your workspace. Compare its location with the integrated terminal's earlier location. They may match or differ; either is plausible.

If necessary, navigate to the same disposable folder using the earlier safe navigation lesson, or open the terminal at that folder using the approved file manager. Verify its cwd, then independently read `lesson01-notes.txt`. The final saved content should match the result from the integrated terminal when both refer to the same file. Do not change global shell startup files or settings to make the contexts match.

### Step 6 — record and interpret the result

| Check | Expected or possible result | Your observed result |
|---|---|---|
| Editor opened authorized folder | Correct new folder | Record after inspection |
| Six UI areas | Located if available | Record names or PENDING |
| Integrated shell type | Actual selected shell identified | Record after inspection |
| Integrated shell cwd | Verified actual path, not assumed | Record redacted path |
| Initial saved content | First supplied line | Record after read |
| Read after edit before explicit save | Old or new line, depending on actual save state | Record actual result |
| Read after explicit save | Second supplied line | Record after read |
| Standalone shell type and cwd | May differ from integrated shell | Record redacted path |
| Same saved file read in both | Same final text after path reconciliation | Record result |

The table contains **EXPECTED** and possible outcomes, not observations. Fill the last column from your own evidence only. If a step is unavailable, mark it PENDING and state the missing capability. If a command failed, record its actual message after redaction and a safe next action.

When finished, save your synthetic file, close idle terminal sessions and leave the exercise folder in the private workspace for review. Closing a terminal can terminate foreground work; close only your known idle practice sessions. No destructive cleanup is required. If later removing the practice folder, confirm its exact path and contents, preserve any needed evidence, and use the previously taught safe file-management procedure only after authorization.

## 8. Engineering applications, best practices and trade-offs

### 8.1 Backend engineering — editing versus running a service

A backend engineer edits a service's source file in the editor, saves it, starts the service through an approved execution command and observes its output. A separate terminal may be used to inspect logs or run another approved tool. The editor window being open does not prove the service is running. If an edit is saved, whether the running service uses the new code depends on its reload/restart behavior. Later backend and DevOps studies establish these mechanisms in depth; this is an illustrative workflow, not a server exercise.

### 8.2 Data engineering and ML engineering — identifying the execution context

A data engineer opens a pipeline file to read its configuration without launching the pipeline. An ML engineer may have two terminals open in the same workspace but use different Python environments. If one terminal finds a library and the other does not, the engineer first compares their actual contexts rather than randomly reinstalling the library. The later interpreter and virtual environment lessons build the tools for this investigation.

### 8.3 Practical engineering decisions

| Decision | Benefit | Limitation and appropriate practice |
|---|---|---|
| Use a minimal editor | Fewer moving parts and simpler troubleshooting | Less automated assistance; add only approved capabilities when needed |
| Use an IDE-like workbench | Convenient navigation and tool integration | Configuration and extension interactions can complicate diagnosis |
| Use an integrated terminal | Keeps commands near project files and messages | Context may differ from a standalone terminal; verify cwd and shell |
| Use an independent terminal | Provides another execution context for comparison | Extra window/session to manage; compare the same file and relevant environment |
| Use explicit commands | Makes the intended action visible and reviewable | Requires understanding shell syntax; avoid copying unknown commands |
| Use editor-provided run actions | Convenient once the environment is verified | Tool may select a different executable or working directory; verify before relying on it |
| Save explicitly before inspection | Makes a deliberate file-state transition | Auto Save may already have saved it; compare actual contents independently |
| Preserve Workspace Trust | Reduces risk from unfamiliar workspace automation | Does not guarantee safety; keep unknown code untrusted and use approved alternatives |

Use the tools already available rather than installing many extensions or purchasing a new computer. Resource use depends on the editor, enabled features, project size and concurrent processes. If the editor becomes slow, inspect resources using the earlier performance module rather than assuming that one product is universally faster than another. Do not introduce AI agents or background automation simply to edit a small file.

## 9. Evidence-based troubleshooting

Use this sequence: **identify the intended action → observe current state → formulate a likely cause → make the smallest safe correction → verify the result → record limitations.** Do not treat a plausible explanation as confirmed until evidence supports it.

| Symptom | First observations | Smallest safe action | Do not conclude or do |
|---|---|---|---|
| File appears in editor but not in file manager | Active tab, destination, saved state | Save the known synthetic document to the intended folder; inspect location | Assume all tabs are saved files |
| Shell displays old file content | Actual cwd, exact filename, save state, Auto Save | Explicitly save the intended synthetic tab; reread the same file | Change global settings or overwrite unrelated files |
| Terminal reports file not found | Actual location, name, extension, saved path | Reconcile path using the known safe navigation procedure | Create a replacement file in an unknown directory |
| Command works outside VS Code but not inside | Shell type, cwd, command lookup, startup context | Compare same shell/context; reopen an idle terminal after approved setup if appropriate | Install duplicate tools or edit system PATH immediately |
| `code --version` cannot be resolved | CLI availability and shell lookup | Inspect the existing GUI's About information | Assume the editor is absent or run a downloaded installer |
| Terminal view is hidden | View layout and workspace trust | Use the View menu; if blocked, use an approved standalone alternative | Disable Restricted Mode for unfamiliar content |
| Terminal is open but commands are not accepted normally | Whether an interactive program is occupying the terminal | Use a new approved shell session if permitted; leave unknown processes alone | Type shell commands into an unknown program prompt |
| Python-specific editor actions are absent | Installed language support, trust, interpreter availability | Record limitation; study lessons 03–05 before changing anything | Install lookalike extensions or assume Python is installed |
| Problems view is empty | Whether appropriate diagnostics are configured and active | Treat as absence of reported diagnostics; verify behavior later | Claim the code is correct |
| Unexpected warning, permission error or unknown file | Exact prompt, authorization, intended folder | Stop, document and consult the environment owner | Elevate privileges, grant unnecessary trust or delete unknown data |

### 9.1 Worked diagnostic scenario

**SUPPLIED evidence:** A learner opens `lesson01-demo/` in VS Code, saves `lesson01-notes.txt`, and sees the correct line in Explorer. A separate terminal reports a file-not-found error when reading the relative filename. Its cwd is the parent learning workspace, not `lesson01-demo/`.

**Reasoning:** The editor and terminal are using different directory contexts. This explains the error without assuming that the file is missing, the editor is broken or permissions have changed.

**Safe correction:** Use the known authorized navigation method to reach `lesson01-demo/` in the standalone shell. Verify the cwd and read the same file again. If it still fails, inspect the actual filename and save destination. Do not replace the file or change system permissions.

**Verification:** A matching cwd and expected saved line support that the correct file was read. They do not establish that Python is installed, that any code was executed or that the overall workstation is ready.

## 10. Independent practice

Complete these tasks without following the guided steps line by line. Use a fresh authorized folder if practical; never overwrite unrelated work. All example text is synthetic.

1. Draw a diagram from user input through a terminal, shell, operating system and external interpreter process, and a separate editing/saving path from editor to file. Label responsibilities and where output returns.
2. Identify the six essential VS Code interface areas from Section 3 using your own installation, or identify them on the illustrative diagram and mark the live check pending. Explain why the Command Palette is not a shell.
3. In a fresh folder, create a new `lesson01-notes.txt` containing `Tool roles must be verified.` Save it and prove the correct saved location and text using a file manager and the shell-specific commands from Section 6. Do not use an existing file.
4. Compare your integrated and standalone shell sessions. Record their shell type and actual cwd. If they differ, explain why that is possible and reconcile their file-read context safely. If they match, explain why that does not prove their entire environments are identical.
5. Explain how an editor could show one line while a separate reader sees another. Consider Auto Save and the possibility that the two paths refer to different files; verify before deciding.
6. Given the supplied `hello.py` example, explain what happens when it is opened, saved and separately executed. Describe the purpose of an installed language extension and the selected interpreter. Do not install or run Python as part of this task.

### 10.1 Evidence record

For each exercise, record the date, tool or learning track, action, prediction, actual result if available, interpretation and remaining limitations. Use these evidence classes consistently with the module README:

| Class | Meaning |
|---|---|
| OBSERVED | Personally executed or inspected with relevant scope and date |
| EXPECTED | Predicted from the described behavior |
| ILLUSTRATIVE | Invented example used to explain a concept |
| SUPPLIED | Given fixture or diagnostic scenario |
| PENDING | Actual observation unavailable |

Keep personal paths and screenshots private. Redact usernames, unrelated filenames and other identifiers before sharing. Do not collect entire environment dumps, credentials or unrelated terminal history. A correctly answered paper exercise is conceptual evidence, not live VS Code or terminal execution evidence.

## 11. Knowledge assessment

Attempt the questions before reading the answers. Explain the reasoning rather than memorizing tool names.

1. What distinguishes a plain-text editor, a source-code editor and an IDE?
2. What is the difference between a terminal emulator and a shell?
3. Is VS Code the Python interpreter? What does a Python extension add?
4. Why does opening a `.py` file not normally run the program?
5. What is the difference between an unsaved document and the saved file on disk? How can Auto Save affect the observation?
6. What does the Command Palette do, and where should `pwd` or `Get-Location` be entered?
7. What is the role of each of Explorer, editor tabs, Command Palette, Terminal, Output and Problems?
8. Can two terminals running the same shell have different current directories? Explain why.
9. In a normal local shell, what do `pwd` and `Get-Location` help establish? What do they not establish?
10. Why might an approved VS Code GUI work even when `code --version` cannot be resolved?
11. A saved text file is shown in the editor, but another shell cannot find it by relative filename. What observations should you make first?
12. What does an empty Problems view establish? Does it prove correctness?
13. What does the operating system contribute when a shell requests an external program?
14. Why should you preserve Workspace Trust and avoid unknown extensions or commands?
15. What is the role of the interpreter in the supplied Hello World example? Where do output and exit status go?

### 11.1 Answer key

1. A plain-text editor reads and changes text. A source-code editor adds programming-oriented editing capabilities. An IDE integrates multiple development capabilities. These categories overlap and available features depend on the tool.
2. The terminal presents interactive text input/output; the shell interprets shell commands and can start external programs.
3. No. VS Code edits and integrates tools. Python-specific extensions add language support and execution interfaces; a Python interpreter runs the source independently.
4. Opening normally reads and displays the source rather than launching it. Separate execution actions or configured automation can initiate execution, which is why workspace trust matters.
5. Unsaved edits may exist only in the editor's document state. The saved file is independently readable. Auto Save can write changes before a manual save, so inspect actual content.
6. The palette searches and invokes editor actions. `pwd` or `Get-Location` belongs in its appropriate shell at a shell prompt.
7. Explorer navigates workspace files; tabs identify documents; the palette invokes editor actions; Terminal hosts interactive processes; Output presents tool/service channels; Problems shows reported diagnostics.
8. Yes. Each shell session has its own working location and may have different startup or navigation history.
9. They help establish current location in the applicable shell, subject to shell/provider/path representation details. They do not establish interpreter identity, security, or full workspace readiness.
10. The CLI may not be discoverable through the shell's command resolution even though the GUI is installed and can launch normally.
11. Check the actual shell, cwd, exact filename and saved path. Reconcile the context and independently read the intended file before considering configuration changes.
12. Only that no diagnostics are currently reported there. It does not establish that the program was run or that it meets its intended behavior.
13. The OS supplies process creation/execution, memory, filesystem and I/O services, and enforces applicable permissions.
14. Unknown workspace settings, extensions or commands can cause code execution or other side effects. Trust controls reduce exposure, but are not a complete security sandbox.
15. A compatible Python runtime executes the supplied source. Output may be displayed through a terminal or other configured stream destination; termination status is returned through the process/shell mechanism and is distinct from output.

## 12. Mastery verification and transition

### 12.1 Conceptual mastery

Without reading this file, explain the six tool roles and identify the six interface areas. Draw the saved-file-to-process chain and explain where the operating system participates. Explain why an editor can display Python code without having a Python interpreter available. Correct any misconception revealed by the knowledge assessment before continuing.

### 12.2 Practical mastery checklist

| Gate | Pass requirement |
|---|---|
| Authorization and safety | Only the intended authorized practice folder and approved tools used; no unsafe configuration change |
| Interface understanding | Correctly identify the six VS Code areas and their roles; actual UI inspection recorded if available |
| Tool-role distinction | Correctly distinguish editor, terminal, shell and interpreter without attributing Python execution to VS Code itself |
| Saved-file verification | Create and save the supplied text; independently confirm its exact intended location and content |
| Shell context | Identify actual shell and cwd; choose the correct inspection command |
| Independent comparison | Compare integrated and standalone contexts; read the same saved file or accurately record why a live comparison is pending |
| Evidence integrity | Correctly label supplied, expected, illustrative and observed information; document any pending checks |

Use PASS for a satisfied gate with appropriate evidence, REMEDIATE for a gap requiring a safe repeat, PENDING when access prevents verification, and STOP if an unsafe or unauthorized action occurs. Conceptual mastery may be assessed through explanations and the diagram when tools are unavailable; practical mastery requires actual evidence for the applicable live activities. Missing VS Code or an unavailable terminal is an access blocker rather than proof of a knowledge deficiency. Do not claim full practical completion while a required live capability remains pending.

For a failed conceptual gate, review the relevant section and explain a new example. For a failed file or shell gate, revisit path and process prerequisites, correct the smallest known cause, and repeat the read-only check. No new installation or system configuration change is necessary to establish the intended conceptual understanding.

### 12.3 Key takeaways

- The editor changes text; the shell interprets commands; the interpreter executes program instructions; the operating system provides the supporting process and file services.
- The terminal is an interaction interface, not the Python runtime.
- An editor's current tab, saved file, workspace folder and shell cwd are related but independent contexts.
- Verify the actual file, shell and directory rather than assuming a visible interface establishes correct execution state.
- Use minimal approved tools and preserve security controls. A successful file read is evidence of that operation only.

### 12.4 Next scheduled file

`02-file-tree-workspaces-and-project-structure.md`

The next lesson extends the current directory and saved-file concepts into file trees, workspace roots and project organization. Interpreter installation, selection and environments will follow in their designated lessons. Complete or explicitly record the current lesson's pending checks before advancing.
