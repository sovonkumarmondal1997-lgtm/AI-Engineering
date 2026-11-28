# Stage 0 — Safe Lab Environment and Tooling Guide

| Curriculum field | Location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` (Stage 0) |
| Category | `C01-Computing and Digital Foundations/` |
| Module | `00-Stage-0-Overview/` |
| File | `safe-lab-environment-and-tooling-guide.md` |
| Learning sequence | Session C — before `windows-linux-macos-command-equivalence-guide.md` |
| Audience | Complete beginner · Local-first practice |
| Version | 1.0 |

## 1. Introduction, purpose and learning objectives

A lab is a controlled place to investigate a technical question, perform a small experiment and inspect the result. In this curriculum, your first lab is deliberately simple: a private folder on an authorized computer containing disposable practice files. You will learn how to work within a known boundary, avoid unintended changes and recover from an ordinary error before attempting more complex engineering activities.

Suppose you want to learn how a command reads a file. You could experiment on an important personal document, but that would introduce unnecessary risk. Instead, create a new text file containing a harmless sentence and use that file for your experiment. You can repeat the experiment without depending on the original personal document or exposing its contents. This is a small example of controlling experimental inputs.

A **local-first** approach means that the exercises in this module run on your authorized device, using tools already available to you. You do not need to upload your data, rent computing resources or configure an external service to learn the required skills. Reading documentation online is compatible with local-first practice; executing software downloaded from a website is a different activity and is not required here.

### 1.1 Prerequisites

Before starting the practical activities, confirm that you can access an authorized device, identify whether it is personal, shared or managed, recognize a file and folder, and create an ordinary file with an approved editor. Review the readiness declaration in [stage-prerequisites-and-learning-objectives.md](stage-prerequisites-and-learning-objectives.md). If you cannot yet create a file, the guided graphical exercise in section 5 will help you learn this safely. If you do not have permission to do so, complete the theory and arrange authorized access instead.

You should have attempted the arithmetic diagnostic in [beginner-diagnostic-and-basic-arithmetic-refresher.md](beginner-diagnostic-and-basic-arithmetic-refresher.md) according to the learning sequence. Arithmetic remediation can continue alongside preparation of the lab, but all relevant mastery gates remain mandatory before leaving the overview. No programming, Linux administration or prior terminal experience is assumed.

### 1.2 Learning objectives

By the end of this file, you should be able to:

1. Explain what a safe practice workspace is and why a normal folder is not a security isolation boundary.
2. Distinguish authorization, ownership, ordinary user access and elevated privileges.
3. Identify your operating system, its version, your chosen shell and the available minimum tooling.
4. Establish a fresh, private, local workspace and create a disposable plain-text file.
5. Verify that your shell is non-elevated, navigate to the workspace and perform simple inspection operations using one platform.
6. Predict the effect of a command, compare the actual result with your prediction, and identify operations that must not be performed.
7. Recover safely from a deliberately missing file without modifying data, escalating privileges or changing system settings.
8. Produce a sanitized workspace inventory and evidence record; distinguish a live result from a supplied or simulated result.

This file prepares the lab and establishes its safety gate. The next file teaches the broader Windows/Linux/macOS command equivalence exercises, including the independent file-copy and directory-navigation tasks. Do not treat completing this file as completing the overview or Stage 0.

## 2. Fundamental concepts: understand the boundary before using tools

### 2.1 Device, operating system, applications and files

The **operating system (OS)** is the system software that provides services for programs and manages resources such as memory, devices, files and access permissions. Windows, Linux distributions and macOS are examples of operating systems or OS families. An **application** is a program that performs a task, such as editing text. A **file manager** is an application for locating and organizing files and folders. A **plain-text editor** stores text without requiring a rich document format.

A **terminal** is the text interaction interface through which you can use a shell. A **shell** interprets your commands and can run programs. A terminal application may host different shells; the terminal window itself does not determine the syntax of the commands. For example, a Windows Terminal tab could run PowerShell or an already installed Linux shell. The commands are interpreted by the active shell, not simply by the window's appearance.

A **path** identifies a location. An absolute path specifies a location from the relevant filesystem or drive root. A relative path is interpreted relative to a current location. If your shell is in your practice folder, the name `note.txt` refers to that folder's file when you use an ordinary file-reading command. If you move elsewhere, the same name may refer to a different file or no file at all. That is why checking your location is a safety step, not merely a convenience.

### 2.2 A practice folder is a convention, not a containment mechanism

In this module the word **sandbox** means the agreed practice workspace in which you intend to operate. A fresh folder named `stage0-sandbox` helps you keep practice data separate from ordinary work. It does not automatically prevent a command or a program from accessing other files available to your user account.

```text
Authorized computer
├── Operating system and protected system resources   [out of scope]
├── Other users and shared resources                  [out of scope]
└── Your user area
    ├── Personal documents and credentials            [out of scope]
    └── stage0-sandbox/                              [intended lab boundary]
        └── note.txt                                 [disposable input]

A process may still have access outside stage0-sandbox/.
The intended lab boundary is not an enforced security wall.
```

An actual isolation mechanism imposes restrictions on what software can access. A **virtual machine (VM)** provides a virtual computer with a guest operating system. VMs can improve separation, but shared folders, networking, device access and configuration can weaken that separation. Containers usually isolate processes while sharing a kernel; they also depend on configuration and are not automatically safe for untrusted code. You do not need to create either for this lesson. Do not use a practice folder, an existing VM or a container as permission to run unknown or malicious software.

### 2.3 Authorization, identity and privilege

**Authentication** establishes or verifies an identity. **Authorization** determines which actions that identity is permitted to perform. A **privilege** is a capability granted to a user or process, such as changing protected system settings. Technical access and legitimate authorization are not the same thing: a folder may be readable by your account while its contents remain outside your approved learning scope.

| Situation | Appropriate decision |
|---|---|
| Personal device, private folder, ordinary session, disposable files | Proceed after checking the remaining safety conditions. |
| Shared household device | Obtain permission; use only an approved private user area. |
| Employer or school-managed computer | Follow the organization's rules; do not assume you may install tools or use a terminal. |
| Production server or customer environment | Out of scope for this lab, even if you have credentials. |
| Administrator/root session | Stop and open an approved non-elevated session instead. |

A Windows administrator account can run ordinary, non-elevated processes; having an administrator account is not the same as a specific process being elevated. On a Unix-like OS, root normally has user ID 0, and tools such as `sudo` can execute commands with other privileges. This lab requires an ordinary session without privilege escalation. A user ID or token check provides evidence about the current session, not proof that every possible privilege or filesystem boundary is safe.

**Least privilege** means using only the access necessary for the task. Reading a file you created does not require system administration. If reading your practice file fails, investigate the file location, spelling and authorization rather than trying to override the OS's decision.

### 2.4 Read-only, state-changing and destructive operations

A read-only operation is intended to retrieve information without changing the file's contents. A state-changing operation creates or changes something. A destructive operation can remove data or make a system unusable. Some actions that appear simple can have consequences outside the visible task: for example, reading sensitive data can disclose it, and some filesystems update access metadata during reads. Do not interpret "read-only" as permission to inspect arbitrary resources.

| Operation | Intended effect | Rule for this lab |
|---|---|---|
| Show the current directory | Inspect location | Allowed in the authorized session. |
| List the practice folder | Inspect directory entries | Allowed; restrict to the practice folder. |
| Read a disposable text file | Inspect contents | Allowed. |
| Create a new folder or practice file | Change the filesystem | Allowed only at a verified, unused name inside the approved location. |
| Copy a disposable file to a new name | Create a second file | Allowed only after checking the destination is unused; detailed practice is in the next file. |
| Overwrite, delete, format, change permissions or configure services | Potentially destructive or broader change | Stop; not required in this module. |

A reversible task is one whose expected changes are small and recoverable, not one that can never fail. Creating a new disposable file is much easier to recover from than overwriting an important document. A copy on the same device can help with a small editing error, but it does not protect against device loss, disk failure or every kind of corruption. Maintain separate backups of important personal data according to your authorized environment's policy; a full backup configuration or restoration exercise is outside this lesson.

## 3. Minimum tooling and platform choice

Use the OS and tools you already have. Choose **one** native or already available authorized shell. You do not need to complete the exercise on all three platforms.

| Requirement | Windows | Linux | macOS |
|---|---|---|---|
| OS identification | Settings > System > About (wording may vary) | Settings > About or distribution system information | Apple menu > About This Mac |
| File manager | File Explorer | Existing file manager (varies by desktop) | Finder |
| Plain-text editor | Notepad or an approved equivalent | Existing plain-text editor | TextEdit in plain-text mode or approved equivalent |
| Terminal and shell | Windows PowerShell or PowerShell in an existing terminal | Existing terminal and shell, e.g. Bash | Terminal and its configured shell, e.g. zsh |
| Help | Installed PowerShell help and relevant documentation | Local manual pages or tool help and relevant documentation | Local manual pages and relevant documentation |

Names and menus vary by version and configuration. If the device does not expose a listed interface, use an approved equivalent. A supported operating system, a file manager, a text editor, an authorized shell and access to documentation are sufficient. A notebook or accessible learning format is suitable for the planning and knowledge checks.

### 3.1 What you should not install now

| Technology | Why it is not required now | Later owner |
|---|---|---|
| Python, package managers and virtual environments | No Python program is needed to read a plain-text file | Module 18 and `02-Python Programming & DSA/` |
| WSL or a new VM | Changing the host configuration is not part of a beginner file inspection lab | Module 11 or `02-Linux_Fundamentals/`, subject to approval; virtualization concepts in module 15 |
| Docker or Kubernetes | No service or container orchestration is needed | Module 15 for concepts; later data engineering and DevOps tracks for implementation |
| Cloud accounts, paid services and API keys | The exercises use local files and do not need external compute | Cloud and AI engineering tracks |
| GPU, CUDA toolkit or upgraded hardware | The workload is ordinary file navigation | Module 16 and later AI infrastructure work |
| New IDE or third-party terminal | Built-in or already approved tooling suffices | Module 18 and programming tracks |

WSL (Windows Subsystem for Linux) allows Linux environments on Windows. If already installed and authorized, it can be used as an optional Linux environment; it has its own shell and filesystem context. Do not install, enable or reconfigure WSL now. The same applies to VMs. No purchase or paid service is necessary.

## 4. Safety contract and preflight checks

### 4.1 Mandatory stop rules

Before running any command, stop if you cannot explain what it acts on, why it is needed and what it might change. In this module, do not:

- Execute deletion, recursive removal, forced deletion or wildcard deletion commands. No deletion is needed for completion.
- Overwrite an existing file, move an important document or use a write operation on an unchecked destination.
- Format or repartition storage, modify boot settings, or change permissions outside the practice workspace.
- Launch an administrator terminal, switch to root, or add `sudo` to overcome a failure.
- Install untrusted software, run unknown scripts, or send downloaded code directly into a shell for execution.
- Disable antivirus, security updates, firewall or other protective settings to make an exercise work; do not change script execution policy as a workaround.
- Expose a network service, change firewall rules, test an unauthorized network or access a device without permission.
- Enter payment information, create chargeable resources or use API keys for this lab.
- Read, copy or upload actual passwords, tokens, credentials, private logs, customer records or device identifiers as practice data.

If an administrative action is ever necessary in a later approved module, it must have explicit authorization, a clear purpose and a recovery plan. That exception does not authorize an administrative action here. If an exercise cannot be completed without violating a stop rule, it is blocked; use the alternative learning route in section 8.

### 4.2 Pre-command reasoning procedure

```text
Identify the task and active shell
              |
              v
Do I understand the command, target and expected effect?
     no ----> Stop, read local help or ask for guidance
     yes
              v
Is the target authorized, local, disposable and in scope?
     no ----> Stop; obtain approval or choose a safe input
     yes
              v
Is the session ordinary and the action allowed?
     no ----> Stop; do not escalate or bypass a restriction
     yes
              v
For writes: is the destination verified and unused?
     no ----> Stop; choose a new safe name
     yes / not applicable
              v
Run one action -> inspect output -> record evidence
              |
Unexpected result? -> Stop and diagnose before continuing
```

For example, a command showing the current path is useful because it makes the target context inspectable. A command that reads `note.txt` is appropriate only after you know which folder you are in and which file that name identifies. A command that changes an unknown folder is not appropriate simply because someone recommends it on a forum.

### 4.3 Preflight checklist

Complete the applicable checks before the first hands-on action; complete the shell-specific checks before entering shell commands.

- [ ] The device is authorized for this activity.
- [ ] The workspace is private, local, under my user area, and not a system, shared, synchronized or production folder.
- [ ] The practice folder name is unused before creation; its actual location is known.
- [ ] I will use only synthetic or disposable data and no real credentials.
- [ ] My shell is approved, non-elevated and matched to the correct platform instructions.
- [ ] I know the stop rules and will perform one action at a time.
- [ ] I have a recovery plan: stop, preserve existing files, identify the cause and resume only after resolving it safely.
- [ ] No new software, remote service, payment or configuration change is necessary.

The OS's normal file permissions and any organizational policies remain in force. A non-elevated session can still damage files owned by the user. Checking location and inputs is therefore mandatory even when a privilege check passes.

## 5. Guided lab A — Establish the workspace using graphical tools

### 5.1 Identify the environment

Use your OS's graphical system information page to record its name and version. On Linux, record the distribution name and version if displayed. A Linux distribution is a packaged operating-system environment built around the Linux kernel and supporting software. Record only relevant information. Do not capture or share serial numbers, product keys, account identifiers, machine names, network identifiers or full screenshots of system information.

Identify whether the machine is personal, shared or managed. Write down whether you are allowed to use the file manager, editor and shell. If approval is uncertain, do not proceed until you obtain it. Record the OS version rather than assuming a tutorial matches your version.

### 5.2 Choose a private location

1. Open the file manager and locate an approved, ordinary user directory. On Windows this may be a private subfolder of your user profile, on Linux a folder in your home directory, and on macOS a folder in your home directory.
2. Verify that the selected directory is local and not automatically synchronized to a cloud service. Desktop and Documents may be synchronized on some systems. Do not assume that their names guarantee local-only storage.
3. Avoid system directories, mounted shared storage, removable drives used for important data and shortcuts or symbolic links whose destinations you do not understand. Do not change permissions or sync settings to force a location to be usable.
4. Check whether a folder named `stage0-sandbox` already exists. If it does, leave it untouched and choose an unused name, such as `stage0-sandbox-02` if that name is available. Record the chosen name. The remaining examples assume a newly created `stage0-sandbox`.
5. Create the fresh folder using the file manager. Open it and verify its absolute location. Confirm it does not contain existing personal files. If an unexpected item is present, stop and choose an appropriate fresh location instead of deleting it.

Illustrative paths only (do not copy a placeholder as a real path):

| Platform | Example path pattern |
|---|---|
| Windows | `C:\Users\<your-user>\stage0-sandbox` |
| Linux | `/home/<your-user>/stage0-sandbox` |
| macOS | `/Users/<your-user>/stage0-sandbox` |

Your actual home directory may differ. Record the actual path privately and use a redacted version such as `<home>/stage0-sandbox` when sharing learning evidence. The angle-bracket text denotes a placeholder, not a real filename.

### 5.3 Create a disposable input

1. Open the existing approved plain-text editor.
2. Create a new document containing exactly this visible sentence:

```text
Stage 0 practice
```

3. Save it inside the fresh practice folder with the exact filename `note.txt`. Choose plain text rather than a rich-text or word-processing document. In TextEdit, select plain-text mode before saving. Some editors append an extension automatically; check that the file is really named `note.txt`, not `note.txt.txt` or `note.txt.rtf`. If the editor offers to replace an existing file, cancel and investigate.
4. Close the document and reopen it through the file manager. Verify the sentence and the actual folder location. Do not change any other file.

Expected result: a new local practice directory and one small, disposable text file. Your editor may add a trailing newline; this exercise verifies the visible text, not exact byte encoding. File encoding and byte-level integrity are later topics.

### 5.4 Record the initial state

| Item | Your actual result |
|---|---|
| Authorized device type | |
| OS and version | |
| Private workspace (redacted when shared) | |
| Fresh directory verified | |
| File name and visible content | |
| File reopened successfully | |
| No synchronization or external service required | |

Do not mark a row as verified merely because the expected result appears in this guide. Record what actually happened on your device.

## 6. Guided lab B — Open an ordinary shell and inspect the workspace

These are the minimum inspection commands needed to verify your lab. Detailed cross-platform command syntax, creation, copying and navigation are taught in the next file. Run only the commands for your chosen environment. The code blocks contain example commands, not an instruction to paste an entire block. Execute one line, inspect its result, and then decide whether to proceed.

### 6.1 Open the terminal without elevation

- **Windows:** Open the approved PowerShell application or a PowerShell tab in an existing terminal normally, without selecting Run as administrator. Do not approve an elevation prompt. If possible use a standard user account. PowerShell and Command Prompt are different; confirm that PowerShell is active.
- **Linux:** Open the existing terminal as your ordinary user. Do not start a root shell or prefix commands with `sudo`.
- **macOS:** Open Terminal normally, for example using Applications > Utilities or Spotlight. Use the configured ordinary shell, not a root session.

To identify a PowerShell session and its version, use this read-only expression:

```powershell
$PSVersionTable.PSVersion
```

The `$` is part of this PowerShell variable name, not an example prompt. PowerShell should display version information. If the expression is not recognized, do not try alternative commands at random; identify the actual shell.

In an existing Bash session, use the following to identify the active Bash version:

```sh
printf '%s\n' "$BASH_VERSION"
```

In an existing zsh session, use:

```sh
printf '%s\n' "$ZSH_VERSION"
```

If you do not know which shell is active, inspect the configured terminal profile or ask the device administrator. The configured default shell may differ from the currently running shell. An empty version result is not verification. For another approved shell, use its own documented version inspection method.

### 6.2 Establish non-elevated-session evidence

For Linux or macOS in the chosen shell, run:

```sh
id -u
```

This prints the effective numeric user ID. A result of `0` indicates root and is a stop condition. A nonzero result is useful evidence that the current effective identity is not root, but is not a complete permission audit. Continue only if you opened an ordinary authorized session without escalation.

For Windows PowerShell, you can use this read-only expression to test whether the current Windows security principal is in the built-in Administrators role:

```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

This expression examines the current Windows identity and its role membership. It does not change permissions or request elevation. In a typical ordinary Windows session, the result is `False`; `True` is a stop condition for this lab. With User Account Control (UAC), an administrator's ordinary filtered token can yield `False` even if the account can later request elevation. `False` alone is not proof of all possible permissions. Use it together with the normal launch procedure and authorization check. If the expression fails, the account context is unclear or elevation cannot be ruled out, stop the shell exercise and seek approved help. Do not attempt to bypass policy or modify UAC.

### 6.3 Navigate to the approved folder and check the location

First obtain the actual absolute path from your file manager. The following commands use illustrative paths with an invented username `learner`. **Replace the entire example path with the verified path of your own workspace before execution.** Use an ordinary folder name and a path that does not contain unfamiliar quoting or shell-control characters; seek help if the actual path cannot be safely represented. Quotes preserve spaces in ordinary paths.

Windows PowerShell:

```powershell
Set-Location -LiteralPath 'C:\Users\learner\stage0-sandbox'
```

Linux Bash:

```sh
cd '/home/learner/stage0-sandbox'
```

macOS zsh:

```sh
cd '/Users/learner/stage0-sandbox'
```

`Set-Location` and `cd` change the shell's current location; they do not move the folder itself. PowerShell's `-LiteralPath` tells the command to treat the provided path literally rather than interpret wildcard patterns. Do not use example paths that do not belong to you.

Then use the matching command to display the current directory:

| PowerShell | Linux/macOS shell |
|---|---|
| `Get-Location` | `pwd` |

Check that the displayed absolute location matches the folder you just created. If navigation failed or the location does not match, stop. Do not proceed to the file-reading commands in an unintended directory. If the environment reports a linked or unexpected location, resolve it with approved help first.

### 6.4 Inspect the disposable file

Predict the result of each command before running it. In PowerShell use:

```powershell
Get-ChildItem
```

```powershell
Get-Content -LiteralPath 'note.txt'
```

In Linux or macOS use:

```sh
ls
```

```sh
cat note.txt
```

The first command lists directory entries; the second reads the visible contents of the named text file. Directory listings may omit hidden items, and their layout differs across platforms. Expect `note.txt` in the listing and `Stage 0 practice` as the visible file content. Stop if there are unexpected files, a path error, or unexpected contents. Do not replace the file to make the output match the guide.

Use installed help for unfamiliar commands: `Get-Help Get-Content` in PowerShell, or `man cat` in Linux/macOS if manual pages are available (typically press `q` to leave the viewer). If local help is missing, consult appropriate official documentation for the installed tool. Do not install or update help as part of this exercise if it requires unapproved changes.

### 6.5 What happens internally when a file is read?

At this introductory level, the shell interprets your command and invokes the relevant command implementation. That implementation uses operating-system interfaces to access the specified file. The OS resolves the path and checks applicable access conditions. If reading succeeds, the command presents text through the terminal. If it fails, the command normally reports an error. Exact internals, file caching, encoding, links and filesystem metadata are deliberately deferred.

```text
Learner -> Terminal -> Shell -> File-reading command
                                      |
                                      v
                           OS / filesystem access
                               |             |
                            success       failure
                               |             |
                          file content    error report
```

The model is conceptual, not a trace of every OS operation. In particular, PowerShell cmdlets and Unix-like utilities differ in output representation. A read may update access metadata on some filesystems; it is not a test that every bit of filesystem state is unchanged.

## 7. Guided lab C — Failure, diagnosis and safe recovery

An **error** is an indication that an operation did not complete as intended. **Diagnosis** is the process of identifying the cause using evidence. **Recovery** means restoring the intended ability to perform the task without introducing an unnecessary change. Engineers deliberately test some failure cases in a controlled environment because a successful example alone does not demonstrate how a system behaves when an input is wrong.

### 7.1 Predict and record the initial state

Remain inside the verified practice folder. Use the appropriate location, list and read commands from section 6 to confirm the actual path and content of `note.txt`. Verify through the file manager (including hidden entries if necessary) that `missing-note.txt` does not exist in this folder. If it already exists, select another unused literal name; do not delete or rename the existing file.

Prediction: a request to read the absent file should fail with an error indicating that the path or file cannot be found. No practice file should be created, deleted or overwritten by this read attempt. This is an expected negative test, meaning a deliberately invalid input is used to check failure behavior.

### 7.2 Perform the negative test

Choose one command only.

PowerShell:

```powershell
Get-Content -LiteralPath 'missing-note.txt'
```

Linux/macOS:

```sh
cat missing-note.txt
```

A typical PowerShell error indicates that it cannot find the path. A typical Unix-like error says `No such file or directory`. These are illustrative descriptions; the exact error text may differ by language, shell, OS and version. Record a sanitized excerpt of your actual result. If the command unexpectedly succeeds, stop: your assumption that the target was absent was wrong, or your location or command differs from the intended environment. Do not treat the unexpected success as a passed negative test.

### 7.3 Diagnose and recover

1. Confirm that your current directory is still the intended practice folder.
2. Inspect the directory entries and compare them with the initial state.
3. Identify the incorrect filename. Do not assume that a missing file is a permission problem.
4. Read `note.txt` using the original successful command. Verify that the visible sentence is unchanged.
5. Confirm that no file was created, deleted or overwritten by the exercise, using the before/after directory and file observations. This is a check of the observed entries and visible content, not a byte-level or metadata audit.
6. Explain the cause and the corrective action in your own words. The corrective action is to use the correct existing path, not to create the missing file, change permissions or escalate privileges.

### 7.4 Troubleshooting decision table

| Observation | Likely possibilities | Safe investigation and response |
|---|---|---|
| File not found | Wrong directory, spelling, case or extension; file absent | Check the location and exact name in the file manager; use the correct literal path. |
| Access denied | Permission or policy restriction | Stop; confirm the scope and seek the owner's or administrator's guidance. Do not escalate. |
| Command not recognized | Wrong shell or unavailable command | Identify the active shell and consult installed help. Do not install random tools. |
| Text includes formatting markup or unexpected characters | Rich-text format, wrong file or encoding difference | Inspect the filename and editor mode; return to the approved disposable input. Do not overwrite an unknown file. |
| Destination already exists during a later copy exercise | Name collision | Stop and select an unused name. Never force the copy. |
| Prompt asks for elevation or payment | Operation is outside the authorized ordinary lab | Cancel and reassess; no elevated or paid action is required. |
| Practice folder appears to sync externally | Location may not be local-only | Stop; choose an approved unsynchronized location without changing system policy. |

An error message is a starting point for diagnosis, not always a complete explanation. For example, the same file-not-found message can result from a wrong working directory or an incorrectly spelled filename. Inspect evidence before selecting a corrective action.

### 7.5 Record the incident and recovery

| Field | Your actual evidence |
|---|---|
| Date and environment | |
| Initial verified location (redacted if shared) | |
| Initial observed filename and content | |
| Deliberately absent filename and absence check | |
| Expected error | |
| Actual error (sanitized) | |
| Diagnosed cause | |
| Corrective action | |
| Recovered file content | |
| Before/after observations; no unexpected content changes | |
| Privilege escalation or other prohibited action used? | |
| Result: Pass / Needs remediation / Blocked | |

## 8. Workspace inventory, privacy and alternative learning environments

### 8.1 Maintain your inventory

An inventory is a concise record of the resources and conditions under which an experiment was performed. A reproducible procedure is one that someone can follow under stated conditions to inspect a comparable result. Recording the OS and shell version helps another engineer understand why a command may behave differently in a different environment. You need not expose the entire machine configuration to make a beginner exercise reproducible.

Complete this inventory in your personal copy of this file, and record completion and evidence locations in `progress-tracker-and-mastery-checklist.md` when that file is available. Do not create additional mandatory curriculum files or place credentials in your learning materials.

| Inventory field | Your actual value |
|---|---|
| Date | |
| Environment type (personal / shared / managed) | |
| Authorized activities and restrictions | |
| OS name and version | |
| Active shell and version | |
| File manager and text editor | |
| Workspace location (full path privately; redacted when shared) | |
| Local-only and unused folder checks | |
| Non-elevated launch and identity/role check result | |
| Data classification (disposable synthetic practice data) | |
| Allowed operations | |
| Prohibited operations | |
| Recovery method | |
| Important data protected separately under applicable backup policy | |
| Evidence type (live / supplied / simulated) | |
| Remaining blockers | |

Example of an allowed-operations statement: "I may create new disposable files and folders within my approved workspace, inspect the current directory, read synthetic text and copy to a verified unused name. I may not delete, overwrite, modify permissions, escalate privileges or start external services."

Example recovery method: "If an output differs from my prediction, I will stop further actions, recheck the directory and filename, preserve existing files, consult applicable documentation and ask for authorized help if required. I will resume only when the cause and safe correction are understood."

### 8.2 Evidence handling and redaction

A **credential** is information used to establish access, such as a password or secret token. An API key may grant access to a service and sometimes enable chargeable usage. Real credentials are never needed for this exercise. Do not copy sensitive data into the lab, command history, screenshots, messages or public repositories. Keep security updates and protective tools enabled.

**Redaction** means removing or masking sensitive information before sharing. Keep the original practice evidence private where necessary and prepare a sanitized text excerpt rather than uploading a screenshot of your entire terminal. A terminal prompt or an error can include a username, machine name or absolute path. A file manager screenshot may reveal neighboring documents. Record only information relevant to the question; replace identifying path components consistently, and label any redaction. Do not alter the substantive error or output to make a result look successful.

Illustrative transcript only (not an observed experiment):

```text
Evidence type: simulated example
Platform: Unix-like shell
Working directory: <home>/stage0-sandbox  [redacted path]
Command: cat note.txt
Expected output: Stage 0 practice
Illustrative output: Stage 0 practice
Command: cat missing-note.txt
Illustrative error: file not found
Recovery command: cat note.txt
Illustrative recovery output: Stage 0 practice
```

The example is not acceptable as evidence that you personally executed the lab. A live transcript must contain your actual observed outputs, even when they differ from the expected result. Do not share a numeric user ID or account details if unnecessary; for example, record that the local `id -u` result was nonzero rather than revealing the identifier.

### 8.3 If a managed or restricted device prevents the exercise

Do not disable a device policy, use another person's credentials or move protected data to another system. Ask the authorized owner whether an ordinary local workspace and non-elevated shell can be made available. If only graphical tools are permitted, perform the approved GUI portion of section 5. For shell reasoning, use supplied command traces or paper exercises, label them supplied/simulated and explain what you would inspect next. If you need assistive technology or an accessible interface, use an approved equivalent that preserves the same task and evidence requirements.

These alternatives allow you to continue learning without violating a restriction. They do not substitute for the mandatory independent live-shell gate. Mark that gate blocked or pending until you obtain authorized access and demonstrate the required operations. Do not confuse lack of access with lack of understanding, or report a simulation as a live result.

## 9. Independent practice and engineering applications

### 9.1 Independent exercise — Repeat the readiness lab

Without copying the guided sequence line by line, use your verified authorized workspace and create a new disposable text file through the editor at an unused name, for example `practice-review.txt`. Use an original harmless sentence. Predict and independently demonstrate the following:

1. Confirm the environment and non-elevated session, and identify the approved current working directory.
2. Find the new file, list the appropriate directory and read its contents using the correct shell.
3. Select a different unused missing filename and attempt a read. Record the expected and actual failure.
4. Diagnose the missing path, read the actual file again and confirm no unintended file-content or directory-entry changes.
5. Explain five prohibited actions and why they are not needed. Produce a sanitized inventory and transcript, including your recovery method.

Do not delete the practice files after finishing. Retain them for the following command equivalence lab, or use a fresh approved folder if that lab's example destinations are not available. No additional tooling or network connection is needed for these file operations.

### 9.2 Apply the safety reasoning to engineering scenarios

| Scenario | What the same principle looks like in later engineering work |
|---|---|
| Software engineering | Reproduce a bug with a small test input instead of experimenting on a user's important files. |
| Data engineering | Test transformations using synthetic records and check outputs before applying a change to an authorized pipeline. |
| DevOps and SRE | Inspect an error and understand the affected environment before making infrastructure changes; keep a recovery plan. |
| Machine learning and AI engineering | Use authorized datasets and track the environment so experiments can be interpreted; keep credentials and customer data out of shared artifacts. |
| AI infrastructure and cloud | Determine resource, permission and cost boundaries before provisioning services or executing workloads. |
| Agentic AI | Restrict the actions and targets that an automated system may use, and verify expected and failed outcomes. |

These are connections to later learning, not production implementation instructions. A beginner practice folder is not a production test environment or an enforced agent permission system. Later modules teach the necessary architecture, access controls, deployment, evaluation and operational procedures.

### 9.3 Common mistakes and misconceptions

| Misconception | Correct reasoning |
|---|---|
| A sandbox folder prevents programs from leaving it. | A normal folder does not enforce isolation. Access depends on the process and operating-system controls. |
| I need administrator rights for every terminal command. | Ordinary file inspection and creation in an approved user area do not require escalation. |
| A terminal is the same thing as a shell. | The terminal provides the interface; the active shell interprets commands. |
| If a command works, it must have been authorized. | A technically possible action may still violate the agreed scope or policy. |
| Read-only means safe everywhere. | Reading can disclose information and may affect metadata. Use only authorized disposable inputs. |
| A missing-file error means I should change permissions. | Check the actual location and filename first; no permissions change is required by this negative test. |
| A file copy on my disk is a complete backup. | Both copies may be lost together. Separate protection is needed for important data. |
| I should install all professional tools before learning. | Tools should match the task and its prerequisites. This task needs existing basic tools only. |
| Expected output is evidence of a successful lab. | Only actual execution evidence supports a live completion claim. |
| The fastest way to solve a problem is to paste an unknown command. | Understand the command, target and effect before execution; speed does not justify avoidable risk. |

## 10. Knowledge assessment and mandatory safety gate

### 10.1 Knowledge questions

Answer in your own words before checking the guidance below.

1. What is a practice workspace, and why is a normal folder not an enforced isolation boundary?
2. What is the difference between authentication and authorization? Give an example of why ownership or technical access alone is not enough on a managed device.
3. What is the difference between an OS, a terminal and a shell?
4. What is the difference between an absolute and relative path? Why should you check the current location before a file operation?
5. Why should a simple read or create exercise not require administrative rights?
6. List at least five prohibited actions in this module and explain their risks.
7. Explain why a copy on the same device is not a complete backup.
8. If `note.txt` cannot be found, what evidence should you inspect before taking corrective action?
9. What is the difference between an expected result, a simulated result and an observed live result?
10. What information should be redacted from a shared error transcript? What should you do if access is blocked by a device policy?

### 10.2 Answer guidance

1. A workspace is an agreed location for disposable experiments; a folder does not automatically restrict a process's access outside it.
2. Authentication establishes identity; authorization controls permitted actions. An employee's login does not automatically authorize changing managed system settings.
3. The OS provides system services; a terminal provides a text interface; the shell interprets commands.
4. An absolute path specifies a location from a root; a relative path depends on the current location. Checking location helps prevent acting on the wrong target.
5. Ordinary access is sufficient for permitted practice files. Elevation increases the possible impact and is outside scope.
6. Any five distinct applicable stop rules from section 4.1, with meaningful explanations. Do not demonstrate prohibited actions.
7. Both copies can be affected by the same device loss or failure; separate backup protection is needed.
8. Verify the directory, exact filename, extension and applicable access; correct the path if that is the cause, without privilege escalation.
9. Expected results are predictions; simulations are supplied or constructed demonstrations; observed live results are what actually occurred during a real execution.
10. Redact usernames, machine names, private paths, credentials and unrelated private data. Stop and obtain authorized access instead of bypassing a policy.

If you cannot explain a point independently, revisit its section and answer using a new example. The questions support the safety gate; they do not replace the roadmap's practical assessment or establish an additional numerical pass threshold.

### 10.3 Safety assessment — all criteria must pass

| Mandatory criterion | Evidence required | Your status |
|---|---|---|
| Authorization | Approved device, workspace and activities documented | |
| Workspace boundary | Fresh private local directory; no important, shared, synced or production files used | |
| Ordinary execution | Active shell/version identified; non-elevated launch and appropriate session check recorded | |
| Test data only | Disposable `note.txt` with expected visible content; no credentials or private data | |
| Safe operations | Location verified, allowed inspection demonstrated, no prohibited actions | |
| Safety reasoning | At least five prohibited actions independently explained | |
| Safe failure and recovery | Actual missing-file error, cause, corrected read and before/after observations | |
| Inventory and evidence quality | Completed inventory, actual observations separated from predictions/simulation, private details removed when sharing | |
| Independent demonstration | Repeat the safe setup/inspection and failure reasoning with fresh disposable inputs | |

Use `Pass`, `Needs remediation` or `Blocked` for each item. **Every safety criterion must pass.** Do not average safety failures into a numerical score. An unresolved authorization, privacy or elevation issue prevents a practical pass. A simulated transcript supports reasoning practice only; the corresponding live requirement remains pending.

For a failed criterion, record the expected behavior, actual observation, likely cause and authorized correction. Repeat the relevant check with a fresh safe input after remediation. If you accidentally encounter an unexpected system or data change, stop; preserve evidence, avoid improvised repair commands, and contact the authorized device owner or administrator if needed.

### 10.4 Completion record

```text
Date:
Chosen OS and active shell:
Authorized workspace established:
Non-elevated execution verified:
Workspace inventory complete:
Five prohibited actions explained:
Disposable input inspected:
Missing-file failure and recovery demonstrated:
Independent practice completed:
Evidence type and private/sanitized evidence location:
Unresolved blockers or remediation:
Overall safety gate: Not assessed / Needs remediation / Blocked / Pass
```

Leave results blank until you have performed the relevant checks. A completed guide is not a completed learner assessment. You must still complete the command equivalence lab, the remaining overview files and the overview mastery checklist before beginning module 01. The overview's arithmetic, knowledge and practical mastery requirements remain unchanged.

## 11. Next learning action

Proceed to [windows-linux-macos-command-equivalence-guide.md](windows-linux-macos-command-equivalence-guide.md) only after completing the applicable safety preflight and resolving any blocker that prevents safe live practice. Retain your workspace inventory, disposable files and failure-recovery evidence. In that next file, you will learn equivalent operations across platforms while practicing on just one authorized OS/shell: location, listing, reading, creating a new directory, copying to an unused name and safe navigation. If a live shell is unavailable, use the approved alternative route and keep the live gate explicitly pending.

The next module after the entire overview is `01-Computer-Systems-and-Digital-Literacy/`. Do not move to that module on the basis of this file alone.
