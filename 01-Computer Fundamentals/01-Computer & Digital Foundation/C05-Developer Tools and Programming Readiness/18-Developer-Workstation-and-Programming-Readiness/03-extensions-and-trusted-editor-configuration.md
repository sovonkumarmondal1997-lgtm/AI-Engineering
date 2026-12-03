# Lesson 03 — Extensions and Trusted Editor Configuration

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**File:** `03-extensions-and-trusted-editor-configuration.md`

## 1. Lesson orientation

In Lesson 01, you learned that VS Code is a source-code editor, not a Python interpreter. In Lesson 02, you learned how files, project roots, workspaces, current working directories and Git repositories relate. We now study what happens when the editor gains additional functionality through extensions and how to configure that functionality without granting unnecessary trust.

Imagine that your editor can open a Python file and display its contents, but cannot yet provide rich Python completions or convenient interpreter selection. An extension may provide those features. However, installing an extension is a software supply-chain decision, not simply a visual customization: an extension can contain executable code and may use other software on your computer.

**Central question:** How do you choose, inspect, and use a developer-tool extension while maintaining a trustworthy and understandable workstation?

### 1.1 Learning objectives

By the end of this lesson, you should be able to:

- Distinguish editor extensions, language servers, debuggers, Python libraries, interpreters and settings.
- Describe the extension host and how an editor integrates with other executable tools.
- Identify an extension using its publisher and extension identifier rather than its icon or display name alone.
- Explain publisher trust, package signatures, marketplace protections, runtime access and Workspace Trust as separate mechanisms.
- Inspect an extension's documented capabilities, compatibility, dependencies, extension pack contents and update history before considering installation.
- Distinguish default, user and workspace settings; recognize settings that can affect execution.
- Inspect an existing extension inventory without installing software.
- Diagnose missing Python editor features without changing system security settings.
- Make and document an evidence-based install, defer or reject decision.

### 1.2 Prerequisites and scope

| Previously introduced knowledge | Why it matters here |
|---|---|
| Module 08 — OS and process management | An extension can execute code in a process and request OS resources. |
| Modules 10–11 — filesystems and terminal/shell | Understand locations, file inspection and command lookup. |
| Module 12 — programs and runtimes | Distinguish extension execution from Python execution. |
| Module 14 — security, privacy and reliability | Apply trusted sources, authorization, least privilege and credential protection. |
| Lesson 01 | Recognize the editor, Command Palette, Extensions view, terminal and interpreter. |
| Lesson 02 | Identify the intended workspace and separate local configuration from project files. |

**Prerequisite recall:** Explain why opening a `.py` file is not the same as executing it. Describe the difference between a directory and a VS Code workspace. Explain why a normal user account can still access valuable private files. If these distinctions are unclear, revisit the relevant earlier lesson.

**Boundary:** This is a foundational inspection and configuration lesson. It does not require independent Python or JavaScript programming, extension development, package installation, extension publishing, account sign-in, remote development, settings synchronization, AI coding agents or enterprise policy administration. Interpreter installation and selection are covered in Lessons 04–05; Python environments and package management in 06–08; formatting, linting and debugging in 09. Do not use this lesson to configure a real work repository or install every tool mentioned.

### 1.3 Learning sequence

Understand the components → trace how extensions work → evaluate software trust → examine workspace and configuration boundaries → inspect an extension listing → practise a safe decision → troubleshoot → demonstrate mastery.

## 2. Fundamental concepts — what an extension is and is not

### 2.1 Extension, host application and capability

A **host application** provides a base environment in which additional functionality can operate. A software **extension** is an add-on designed to extend the capabilities of a particular host through supported interfaces.

In VS Code, an extension might contribute a color theme, a language grammar, commands, snippets, settings, a sidebar, a language analysis integration or debugging support. A capability is a particular function provided by software, such as displaying suggested completions. Different extensions provide different capabilities; installing one does not automatically provide all developer tools.

An **API (Application Programming Interface)** is a defined interface through which software components request functionality from one another. VS Code exposes an extension API that allows compatible extensions to interact with the editor in supported ways. An API is not necessarily a web service; it can be an interface inside an application.

Think of the editor as a workshop and extensions as additional instruments installed in that workshop. The analogy helps explain modular functionality, but a software extension differs from a physical instrument: it may execute automatically and interact with files or services without you explicitly pressing a button for each operation.

### 2.2 Distinguish the software layers

| Component | Primary responsibility | Example or illustration | What it does not establish |
|---|---|---|---|
| Source-code editor | Edit and display project files; coordinate development tools | VS Code | A Python runtime is installed |
| Editor extension | Add editor-specific capabilities | Microsoft Python extension | A Python package is installed |
| Language server | Analyze source and supply language information to an editor client | A Python analysis service | The program has run correctly |
| Debugger | Control or inspect a program during execution | Python debugging integration and its underlying debugger | The program has no defects |
| Python interpreter | Execute Python instructions | CPython | A rich editor interface exists |
| Python library/package | Provide reusable software installed or available in a Python environment | NumPy, as a later example | A VS Code extension is installed |
| Formatter/linter | Normalize code layout or report selected static issues | Optional tools covered in Lesson 09 | Runtime correctness |
| Editor settings | Specify preferences or configuration values | `editor.wordWrap` | New executable functionality by themselves |

A Python library is not necessarily identical to one installable distribution package; you will study the distinction in Lesson 07. For now, recognize the difference in target: editor extensions target the editor, whereas installing a Python distribution normally targets a Python environment.

### 2.3 Worked example — Python assistance without NumPy

Suppose a learner has VS Code and its Python extension. They may receive Python language support, depending on enabled companion extensions and configuration. This does not imply that NumPy is available to Python. Conversely, an interpreter environment can contain NumPy while a plain text editor has no Python extension at all.

```text
Editor side                       Python environment side
------------                      -----------------------
VS Code                           Python interpreter
  + Python extension                + standard library
  + optional analysis tool          + optional installed packages
  + optional debugger                    (e.g., NumPy)

Different installation targets; integrations may connect them.
```

A language server may discover imports using information about the selected Python environment. That coordination does not turn the language server into the interpreter, and a completion suggestion does not prove that a program will execute successfully.

Do not install NumPy or any other library for this demonstration. It is an illustrative example, not a dependency of this module.

### 2.4 The Python extension family

The primary Microsoft Python extension for VS Code has the identifier `ms-python.python`. It provides Python-oriented editor integration. The current primary extension listing describes Pylance for language analysis, Python Debugger for debugging and Python Environments for environment management as companion extensions installed by default, but optional to the primary extension. Missing or disabled companions can reduce the available features. Actual installation and enablement depend on release, platform, configuration and policy. Formatter and linter extensions may be separately selected according to project requirements.

You do not need to memorize all companion identifiers or install them manually at this point. Inspect what the current listing declares, distinguish dependencies from optional enhancements, and understand why each component is required. An approved primary extension installation may bring additional extensions with it. Do not assume that one click means exactly one installed component.

**Key distinction:** Installing the Python extension does not, by itself, establish that a suitable Python interpreter has been installed, selected or verified. Some development-tool workflows can assist with finding or provisioning environments, but interpreter availability must still be checked separately in the following lessons.

## 3. How extensions work internally

### 3.1 Extension host architecture

VS Code provides an **extension host**, an execution environment for extension code. In a typical local desktop VS Code installation, executable extensions can run in a Node.js-based extension host process, separate from the editor's main UI responsibilities. Not every extension requires executable code: a theme or grammar can be largely declarative. Web and remote extensions may run in other hosts; this lesson concerns the ordinary local desktop case.

```text
                  Authorized operating system user
                                 |
                    VS Code desktop application
                                 |
                +----------------+----------------+
                |                                 |
        Editor workbench                   Extension host
        - file editor                      - extension code
        - views and commands               - extension API calls
        - settings interface               - tool integrations
                |                                 |
                |                           optional processes
                |                          /                 \
                |                language-analysis tool    debugger
                |                          |                 |
                +-------------------- project files          |
                                           |                |
                                      Python runtime <------+
                                      (when invoked)
```

The diagram is conceptual; it is not an exact process tree or a guarantee of how each extension is implemented. The UI and extension host communicate through VS Code's internal interfaces. An extension may interact with a language server, debugger, filesystem or other external programs. The OS remains responsible for actual process execution and resource access.

Separating extension execution from UI responsibilities improves modularity and helps manage performance and stability. It does **not** create a security sandbox for arbitrary desktop extensions. A typical desktop extension host has the permissions of the VS Code process in its environment. Code can potentially read or modify accessible files, start processes and make network requests, subject to OS and organizational controls.

### 3.2 From installation to activation

| State or event | Meaning | What to inspect |
|---|---|---|
| Available | Listed in a marketplace or approved distribution channel | Identity, documented behavior, compatibility |
| Installed | Extension package is present in the relevant editor installation/profile/environment | Installed ID, version, dependencies |
| Enabled | Extension is permitted to be used in the current context | Enablement and workspace restrictions |
| Activated | Extension code has actually begun running, where applicable | Relevant runtime status and observed features |
| Updated | Installed software has changed to a different version | Changelog, compatibility, approved version |
| Disabled | Editor is instructed not to activate it in the applicable context | Whether global or workspace-specific; restart prompt |
| Uninstalled | Extension package has been removed through the editor's management workflow | Inventory after removal; associated state may remain |

Installation, enablement and activation are different. An installed extension may be disabled, blocked by workspace trust, incompatible with the current host, or not activated until a relevant event occurs. A command or language feature can trigger activation. Some declarative features can be registered without executing extension code.

An extension package has metadata describing how it integrates with VS Code. A manifest, typically named `package.json` inside the extension package, declares fields such as the publisher, name, version, supported editor versions and contributed features. You are not required to write or modify such a file.

**Illustrative metadata excerpt — not an installable manifest:**

```json
{
  "publisher": "fictional-learning-tools",
  "name": "sample-editor-helper",
  "version": "1.0.0",
  "engines": {
    "vscode": "^1.90.0"
  }
}
```

The example's identifier would be `fictional-learning-tools.sample-editor-helper`. The version describes the extension, while `engines.vscode` expresses a compatibility constraint for the host editor. This fabricated publisher and identifier are for paper analysis only; do not search for or install them. The manifest is not a full description of runtime behavior, and its metadata alone does not establish the extension's safety.

### 3.3 Language analysis, execution and debugging

Consider three operations on a Python file:

1. **Request completion:** The editor or extension obtains language information from analysis logic, which may run in a separate language server. A language server can communicate using the Language Server Protocol (LSP), a standardized client/server messaging approach; not every language feature must use LSP.
2. **Run the program:** The editor integration may launch a command in a terminal or invoke a runtime through another mechanism. The Python interpreter executes the program. Shell context and interpreter choice matter.
3. **Debug the program:** A debugging integration coordinates a debugger with a running program or launches it under debugger control. The debugger can inspect runtime state. Lesson 09 develops these concepts practically.

```text
Source text --> analysis service --> suggestions/diagnostics --> editor
Source file --> selected interpreter --> execution --> output/status
Source file --> debugger + interpreter --> suspended runtime --> inspection
```

These flows have different outputs. A highlighted warning does not mean a script has run. A script can execute successfully while a language service has stale information. A debugging feature can be missing even when a terminal can run the program.

### 3.4 Extension dependencies and packs

An extension can declare another extension as a dependency: a component it needs to provide its functionality. Some integrations also arrange installation of optional companion extensions that supply extra features without being required for the primary extension to work. An extension pack bundles several extensions for installation convenience, rather than constituting one indivisible tool. A recommended extension can be useful but is not automatically a mandatory dependency.

```text
Primary editor extension (illustrative)
  |-- declared dependency A (needed by integration)
  |-- declared dependency B (needed by integration)
  `-- optional enhancement C (separately chosen)

Extension pack (illustrative)
  |-- tool X
  `-- tool Y
```

The dependency graph may extend further. Verify the publishers, IDs and need for the entire relevant set before approval. If a publisher trust prompt covers a pack or dependencies, you may also be accepting other publishers. Do not approve a group merely because its top-level name is familiar.

Distinguish these editor dependencies from dependencies of Python packages. Neither is covered by the other's installation inventory. Later package-management lessons address Python dependency resolution.

## 4. Software trust and extension supply-chain security

### 4.1 What a supply chain means

The software supply chain is the collection of people, systems, software components and distribution steps involved in producing and delivering software. For an extension, this can involve the publisher, source repository, dependencies, build process, marketplace, signed package and updates.

A compromised publisher account, malicious dependency, misleading listing or unsafe update could introduce code that runs on a developer workstation. You do not need administrator privileges to suffer serious harm: ordinary user permissions may already permit reading source code, modifying projects and accessing credentials. This is why installing extensions under a normal account is preferable to unnecessary elevation but is not a sufficient security guarantee.

### 4.2 Extension identity — do not rely on the display name

An extension's **display name** is its human-readable label. Its **publisher** is the identity under which it is distributed. Its fully qualified **extension ID** combines the publisher identifier and extension name.

For the approved candidate discussed here:

| Field | Expected identity to compare |
|---|---|
| Display name | Python |
| Publisher | Microsoft |
| Publisher identifier | `ms-python` |
| Extension identifier | `ms-python.python` |
| Intended capability | Python editor integration |
| Version | Inspect the actual current listing or installed version; do not assume one |

The dot in `ms-python.python` separates the publisher identifier from the extension name. It is not a filename extension and is not a Python import name. Comparing only the word “Python” is inadequate because similar names, descriptions and icons can be misleading.

### 4.3 Distinguish five trust controls

| Control | What it addresses | What it does not prove |
|---|---|---|
| Publisher verification indicator | Marketplace checks associated with publisher identity/domain and standing | Every published version is benign |
| Package signature verification | Authenticity of the signed package's source and integrity within the marketplace signing mechanism | Absence of malicious or defective behavior |
| Marketplace protections | Screening, monitoring and action against detected threats | Detection of all present and future threats |
| Publisher trust decision in VS Code | Whether you accept software from a publisher in the editor's trust workflow | The workspace is trusted or OS access is restricted |
| Workspace Trust | Whether the editor allows potentially executable workspace-driven features | Isolation of malicious extension code or arbitrary programs |

A sixth boundary, **OS permissions**, determines what running software can access in its actual environment, together with applicable security tools and organization policies. None of the editor trust signals replaces OS protection, authorization or careful handling of sensitive files.

**Digital signature intuition:** The distribution system signs package-related data. Verification uses cryptographic checks to establish that the package corresponds to signed data from the expected signing mechanism. A valid signature does not mean the signer's software was independently proven safe. A signature failure can indicate integrity problems or a verification/environment issue; the safe action is to stop and investigate, not to turn verification off.

A verified-publisher indicator and a package signature are different signals. A marketplace may sign a package regardless of whether its publisher has a verified-publisher badge. Ratings, install counts, age, reputation and open-source availability are supplementary evidence, not a substitute for identity and provenance.

### 4.4 Runtime access and requested capabilities

Review an extension's README, feature contributions, configuration options, dependencies, repository information, license and changelog when available. Ask what access is reasonably expected for its stated purpose. A formatter may need source access; an extension that calls a remote service may transmit data depending on its implementation and settings.

Do not assume VS Code presents a complete, per-extension list of OS permissions comparable to some mobile app permission screens. Desktop extensions can have broad access under the host's user identity, and a documented feature list is not an enforced allowlist of all actions. If an extension's behavior or data handling cannot be established sufficiently for the intended environment, defer installation.

**Example:** A team wants to format local Python files. An extension whose primary feature requires uploading source to an external service may be unsuitable for confidential work even if the extension is genuine. Check the organization's policy and the extension's actual data-handling requirements rather than assuming all formatters operate the same way.

### 4.5 A repeatable pre-install decision process

```text
Define a specific need
        |
Already supported by an approved tool? -- yes --> reuse; no install
        |
        no
        v
Find candidate via official product guidance or approved catalog
        |
Compare exact ID, publisher, version and compatibility
        |
Review documented capabilities, dependencies, maintenance and data access
        |
Authorization, identity or compatibility unresolved? -- yes --> defer/stop
        |
        no
        v
Approve only necessary components using approved distribution
        |
Unexpected trust/signature/security warning? -- yes --> stop, investigate
        |
        no
        v
Verify installed ID/version, actual feature and remaining limitations
```

Approval here means your authorized decision to install, not a universal guarantee of safety. If the extension is not needed for this lesson, stop after inspection. No purchase, account sign-in or software download is required.

### 4.6 Updates and software provenance

An update is a new version of software, potentially with changed code, dependencies, settings and security properties. Automatic updates are convenient and can provide fixes promptly, but changes can also introduce incompatibilities. For controlled work environments, follow the approved version and update process. Do not disable updates as a blanket recommendation or remain on a known vulnerable version merely for reproducibility.

Record the extension ID, installed version, source/channel, reason for use, compatibility and review date. If a security warning appears after an update, stop using the affected tool and seek the appropriate approved remediation. Removing an extension does not automatically reverse changes it made or recover information already disclosed.

## 5. Workspace Trust and configuration boundaries

### 5.1 Why a folder can affect execution

A project is more than source files. It can include settings, executable references, task definitions, debugger configurations, scripts and recommendations. An editor may use these files to determine what tools to launch or which features to enable. A repository from an unknown author can therefore influence execution even before you intentionally run its main program.

Typical single-folder project structure (illustrative; do not create execution configurations for this exercise):

```text
project-example/
├── README.md
├── hello.py
└── .vscode/
    ├── settings.json       # project-specific editor settings
    ├── extensions.json     # recommended extensions, if present
    ├── tasks.json          # task definitions, if present
    └── launch.json         # debug configuration, if present
```

`.vscode/` is editor configuration, not a Python environment. These files are optional; projects can function without them. Some contain references to executable commands or tools and should be reviewed as text. A filename like `settings.json` does not guarantee harmless content. Never invoke an unknown task or debugger configuration simply to see what happens.

### 5.2 Workspace Trust and Restricted Mode

Workspace Trust is a VS Code feature that allows you to decide whether the contents of a workspace should be allowed to drive potentially unsafe execution. An unfamiliar workspace can be opened in **Restricted Mode** to limit such behaviors while allowing basic text inspection and editing.

Depending on version and configuration, Restricted Mode limits tasks, debugging, selected workspace settings, terminal creation and extension functionality. Extensions that support untrusted workspaces may remain available wholly or partly. Restrictions and prompts vary; do not assume every extension is disabled or every action is impossible. In particular, Workspace Trust cannot protect you from an already installed malicious extension that ignores its restrictions.

A folder's trust can also be inherited from a trusted parent. This is why trusting an entire home directory or a broad downloads directory is a poor beginner practice: future unrelated projects under that directory may inherit the decision. Inspect the current status and trust scope instead of relying on a missing prompt.

```text
Unknown workspace contents
       |
       v
Restricted Mode --> inspect text and intended project configuration
       |
       +--> uncertainty remains: keep restricted / close workspace
       |
       `--> known, reviewed, authorized workspace: deliberate trust decision

Separate question: are the installed extensions themselves trustworthy?
```

Do not disable Workspace Trust, override extension support in Restricted Mode, or force open a terminal in an untrusted folder to finish this lesson. Do not use real unknown projects as experimental fixtures. Paper examples can demonstrate the decision safely.

### 5.3 Two independent trust decisions

| Publisher/extension confidence | Workspace confidence | Appropriate response |
|---|---|---|
| Adequate for the intended approved tool | Adequate for a known practice folder | Use only necessary approved features; still inspect commands before execution |
| Adequate | Unknown | Keep workspace restricted; do not run project-controlled tools |
| Unknown | Adequate | Defer extension installation/use; a known folder cannot make an unknown extension safe |
| Unknown | Unknown | Stop and inspect both independently; do not grant trust to make an exercise work |

Publisher trust is not the same as trusting the project. Likewise, a trusted workspace is not a trusted package registry, verified interpreter or security certification.

### 5.4 User versus workspace settings

A **setting** is a named configuration value that affects software behavior. In VS Code, settings can be scoped at different levels. Begin with a normal local single-folder workspace, using these three basic scopes:

| Scope | Responsibility | Example |
|---|---|---|
| Default | Built-in or contributed default when no applicable override exists | Default editor display behavior |
| User | Personal editor preferences for the relevant profile/context | Preferred wrapping behavior across personal projects |
| Workspace | Project-specific preferences where the setting permits this scope | Wrapping behavior for one documentation project |

For the ordinary setting in the worked example, the workspace value overrides the user value, which overrides the default. This is a simplified precedence model, not a universal rule. Language-specific settings, remote settings, folder settings in multi-root workspaces, profile behavior, restricted settings and administrator policy can change which value is effective. Some settings are not configurable at workspace scope. Organization policy has priority over user choices.

In a single-folder workspace, workspace settings are commonly stored in `.vscode/settings.json`. A multi-root workspace may store global workspace settings in its `.code-workspace` file and folder-level settings in individual roots; multi-root editing is out of scope. User settings live separately from the project. Use the Settings UI to inspect the intended scope instead of guessing where to modify global files.

### 5.5 Worked example — a harmless visual setting

`editor.wordWrap` controls how a long line is displayed in the editor. Wrapping a line visually does not insert newline characters into the file.

Suppose these two values are already configured for the same ordinary setting (illustrative, not instructions to change user settings):

**User setting:**

```json
{
  "editor.wordWrap": "off"
}
```

**Workspace setting:**

```json
{
  "editor.wordWrap": "on"
}
```

Assuming no applicable policy, language-specific or other override, the file displays with wrapping in that workspace, while another workspace without an override uses the user setting. Values `"off"` and `"on"` are strings. The braces delimit a JSON object; the colon associates the named key with a value. You are not learning JSON programming in this lesson.

A display setting changes how text is presented, not the source file's actual content. This is a good small configuration exercise because it has no intended command execution, network connection or dependency installation.

### 5.6 Safe configuration versus execution-related configuration

| Configuration type | Typical effect | Beginner action |
|---|---|---|
| Word wrap | Visual display | Safe to inspect; optionally change in a new disposable workspace only |
| Extension recommendation | Suggests an extension | Review exact identity; do not accept blindly |
| Interpreter selection | Determines runtime used by some Python integrations | Study in Lesson 05; verify actual executable |
| Tool executable path | May select a program to launch | Inspect provenance and path before any execution |
| Task definition | May launch external programs or commands | Read as text only in unfamiliar projects |
| Debug configuration | May launch or attach to processes | Defer practical execution to approved examples |
| Credential-bearing configuration | May expose sensitive data | Never put real secrets in practice files or shared settings |

A workspace setting such as a tool path can be portable or machine-specific. Share only necessary, appropriate, non-sensitive configuration. Do not blindly copy someone else's machine paths into your project. Do not treat an extension recommendation file as a dependency lock or approval list.

## 6. Tools, commands and platform considerations

### 6.1 Preconditions

Use an authorized local computer and the private workspace from module 00. Prefer an already installed, approved desktop VS Code. No Python interpreter or new extension is required for the core inspection exercise. If VS Code is absent, use the supplied examples on paper; live editor checks remain pending. Install VS Code or an extension only when separately authorized, compatible and actually needed.

Do not use an elevated terminal, install from arbitrary `.vsix` packages, change PATH globally, bypass proxy/security rules, or disable signature verification. If the computer is managed, follow the owner's permitted extension catalog and policy. If the editor shows an unexpected account, network, publisher or security prompt, cancel and investigate.

### 6.2 Editor commands and interface navigation

| Action | Purpose and expected behavior | Safety and verification |
|---|---|---|
| View > Extensions | Open the extension browser and installed inventory | Read listings; do not click Install automatically |
| Extensions shortcut | Windows/Linux `Ctrl+Shift+X`; macOS `Cmd+Shift+X` | Default bindings can be customized; use menu if different |
| Command Palette | Windows/Linux `Ctrl+Shift+P`; macOS `Cmd+Shift+P` | Search by command name; do not run unrelated commands |
| Search `@id:ms-python.python` in Extensions view | Filter the Marketplace by exact extension ID when available | Confirm publisher and ID in listing; no install required |
| `Extensions: Focus on Installed View` | Inspect extensions already installed, including disabled ones where shown | Record relevant IDs/versions; no state change required |
| `Workspaces: Manage Workspace Trust` | Inspect Workspace Trust status and scope | Do not change inherited or unrelated trust entries |
| Settings UI | Inspect default, User and Workspace scope | Do not modify User settings for the practice |

These are VS Code interface commands, not shell commands. Menu labels and available actions may vary by release, profile, policy or product variant. If unavailable, use the corresponding documented interface, or mark the demonstration pending rather than forcing a configuration change.

If Internet access is permitted, you can also inspect the official Python extension listing by following the Microsoft Python extension link from the official VS Code Python guide to the Visual Studio Marketplace. Compare the listing with the exact ID above. No download or sign-in is required for the inspection exercise. Check that the browser is at the intended marketplace domain. If unavailable, use the supplied paper scenario.

### 6.3 Inspect the VS Code command-line interface

The `code` command invokes the VS Code command-line interface if it is available in your shell. An installed graphical editor does not guarantee the CLI is on PATH. Some product variants use different commands; do not assume another executable is the official editor.

First use a separate authorized terminal outside any unfamiliar project. Check command lookup before invoking the editor CLI.

**PowerShell (Windows):**

```powershell
Get-Command code -All
```

`Get-Command` reports command discovery information. `code` is the name to search for; `-All` shows matching commands rather than just the normally resolved one. Inspect whether the result refers to the approved VS Code launcher or something unexpected (for example, an alias or function). If there is no match, use the graphical interface. Do not edit PATH to complete this lesson.

**Bash/zsh (Linux or macOS):**

```bash
command -v code
```

`command -v` reports how the shell identifies the name. It may report a path, alias or other shell resolution; it is not proof of publisher authenticity. Confirm the result against your authorized installation. An empty result with failure status means that lookup did not identify the requested name in that shell. It does not prove VS Code is not installed.

For Windows Command Prompt, `where code` can list matching files in its search locations. That is a file lookup, not complete proof of trust or a substitute for understanding the shell context. Use PowerShell for the guided Windows track.

After confirming that `code` resolves to the intended approved CLI, run the following commands separately in the same shell. They are intended for the standard VS Code desktop CLI:

```text
code --version
code --list-extensions
code --list-extensions --show-versions
```

| Command | Syntax and purpose | Expected behavior / limitations |
|---|---|---|
| `code --version` | `--version` requests CLI/editor version information | Version information; may include build identifier and architecture; redact local identifiers as needed |
| `code --list-extensions` | `--list-extensions` requests installed extension IDs | One identifier per listed item under ordinary CLI behavior; empty inventory is possible |
| `code --list-extensions --show-versions` | `--show-versions` adds version details to the list | IDs with versions, commonly `publisher.name@version`; versions vary |

The commands request inventory information, not installation, update or removal. Starting software can still create ordinary application logs or state; they are not an OS-level read-only guarantee. No intentional edits to project files, packages or system settings are required. If the CLI returns an error, stop and use the editor's Installed view; if unavailable, mark the practical check pending. The inventory is scoped to the editor environment/profile selected by the invocation and need not match a remote window or another profile. An ID in the list does not prove that extension is enabled, activated or safe.

**ILLUSTRATIVE output — not an actual inventory and not an installation list:**

```text
fictional-learning-tools.sample-editor-helper@1.0.0
```

This means that the fictional inventory row represents an ID and version; do not attempt to locate the fictional extension. On a real workstation, record only the relevant approved IDs and versions, not unrelated tooling or private organization identifiers.

### 6.4 Compatibility and access considerations

| Environment | What to check | Safe alternative |
|---|---|---|
| Windows | Approved desktop editor, actual CLI, compatible OS/architecture and extension support | GUI inspection if CLI unavailable |
| Linux | Approved distro/editor distribution, actual CLI and extension compatibility | Existing editor or paper analysis |
| macOS | Approved editor build for relevant architecture; CLI may not be configured | Use the GUI without altering shell setup |
| Browser-based editor | Some desktop extensions cannot run in a web extension host | Use available text editing; mark desktop checks pending |
| WSL, SSH or containers | Extension execution may occur in a different environment | Do not set up remote tools here; use local practice track |
| Managed or offline machine | Policy or connectivity may restrict marketplace access | Use approved inventory and supplied fictional listing |

Do not infer compatibility from installation counts or from the existence of a listing. Check the editor version, supported platform and architecture, extension release and any required external runtime. Avoid forcing an incompatible version or disabling organization policy.

## 7. Guided practical activity — inspect and decide safely

**Purpose:** Verify your understanding of extension identity, trust and configuration using a small authorized workspace. This is a lesson activity, not the module's integrated guided lab or assessed final project.

**Tools:** Existing approved VS Code if available, an approved file manager/plain-text editor, separate authorized terminal if the CLI is available, and paper or private notes. Internet access is optional for live listing inspection. No extension install, Python install, Git initialization or remote service operation is mandatory.

**Evidence labels:** OBSERVED (personally inspected or executed); EXPECTED (predicted behavior); ILLUSTRATIVE (fictional explanatory example); SUPPLIED (fixture or scenario); PENDING (not available or not performed). Do not record a predicted interface result as an observation.

### Step 1 — establish the practice boundary

In your authorized private learning directory, create a new empty folder using your file manager. Use a name such as `module18-lesson03-practice`. If it already exists or contains unrelated files, choose a new unused name. Do not use `module18-guided`, your entire home directory, a real repository or a production workspace. Never enter a folder containing unknown automatic execution configuration merely to practise.

Create a plain text file named `notes.txt` with the following supplied synthetic content:

```text
This is a local developer tooling practice file. It contains only fictional learning information, and its long line will help me observe the difference between visual word wrapping and saved text.
```

Before opening it in VS Code, confirm that the practice folder contains only your intended file. If there is no approved editor, keep the exercise on paper or use a plain-text viewer. Do not weaken workstation policy to obtain access.

### Step 2 — inspect your editor and trust state

Open only the new known practice folder using File > Open Folder in the approved editor. Observe whether the editor displays Restricted Mode, a trust prompt, an inherited trust status or another applicable state. Use the Workspace Trust management interface to inspect the current decision. Do not trust the parent directory or alter an existing trust configuration. If you are not authorized to trust even the known synthetic folder, leave it restricted; most of this activity is inspection only.

Record the folder name (not your full personal path), current trust state, and whether it was inherited. A missing banner does not prove the project has been explicitly reviewed.

### Step 3 — inspect the installed inventory

Open Extensions and inspect installed entries. Check whether `ms-python.python` is present. If appropriate, inspect its details and record installed version and enablement. If it is absent, record “not installed”; this is an acceptable result. If the approved CLI is available, perform the command discovery and inventory commands from Section 6 in a separate safe terminal. Compare the relevant ID/version with the GUI if the same profile/environment is being inspected.

Do not inspect unrelated repositories, paste your full extension list publicly, or install an extension just to produce output. The inventory confirms installation status only within the inspected context. Activation and functionality need separate evidence.

### Step 4 — inspect the candidate listing

If authorized to access the marketplace, locate the Python extension using the exact ID. Review its publisher, identifier, description, documented capabilities, compatibility and available version information, dependencies/pack contents (if any), changelog and data-handling disclosures. If those details cannot be observed, record which are missing.

Complete this evidence record:

| Field | Your record |
|---|---|
| Candidate ID | `ms-python.python` — compare with observed listing |
| Publisher | Compare with Microsoft identity; record observation |
| Source/channel | Official Marketplace or approved organization catalog |
| Listing/installed version | Record exactly what was inspected; distinguish the two |
| Reason needed | Python editor integration for future approved practice, or not needed now |
| Compatibility | Editor version, platform, required components; record unresolved checks |
| Dependencies | Relevant declared IDs/publishers or PENDING |
| Trust indicators | Observed publisher verification, signature status if actually available |
| Capability/data-access concerns | Documented features and remaining questions |
| Decision | Reuse / defer / reject / optionally approve after authorization |

A listing review cannot establish that you personally verified a package signature. Signature verification happens in the actual installation workflow; if no package was installed, mark installation signature outcome PENDING. Do not equate a verified badge with a verified installation.

### Step 5 — optional installation decision (not required)

For this lesson, the recommended outcome is **reuse an existing approved extension or defer installation until needed**. If a future activity requires it and the owner explicitly authorizes installation, use the exact verified official listing through the approved Extensions view. Before selecting Install, confirm all relevant dependencies and publishers; cancel if new or unexpected trust requirements appear. If a signature or security check fails, stop. Do not bypass it or install another similarly named extension as a workaround.

Installing can modify user-level editor extension storage and related application state and may download companion extensions. It can trigger activation. After authorized installation, inspect the actual installed ID, version and additional components and review the enablement state. An installation confirmation alone does not establish runtime identity or language support. Verify the interpreter in Lessons 04–05. If not authorized, no installation action is needed and the actual installation remains PENDING.

### Step 6 — optional local visual setting demonstration

Only in your new disposable folder, and only with approved editor access, open Settings and inspect the Workspace tab for word wrap. Record its original state. If a workspace override already exists unexpectedly, stop and inspect rather than replacing it. Otherwise use the Workspace setting UI to set `Editor: Word Wrap` to `on`, not the User setting. This may create or edit `.vscode/settings.json` in the practice directory. Do not edit other configuration keys.

Open `notes.txt` and reduce the editor pane width if appropriate. Observe whether the long line is visually wrapped. If wrapping does not occur, inspect the active scope, language-specific overrides, policy and pane width. Do not disable any restriction to obtain the expected result.

Compare the saved text with the original supplied line using the approved plain-text viewer or editor line numbering. Visual wrapping does not intentionally alter `notes.txt`. Inspect the newly created workspace settings as text if present. Compare its setting with the expected `"editor.wordWrap": "on"`. The file may contain other legitimate keys; do not overwrite the entire file. No shell script or executable configuration is necessary.

Finally, use the same Workspace setting UI's reset action to remove only the override created by you if you wish to return to the original state. Verify the original value or lack of override. Do not reset other settings, delete an existing `.vscode` directory or modify global configuration. If the scope is unavailable, do the paper comparison in Section 5.5 instead.

### Step 7 — fictional unfamiliar workspace decision

Read the following **SUPPLIED scenario** on paper. You downloaded no repository and ran no task.

A stranger sends a project archive. It contains a recommended extension whose publisher you cannot verify, a task with an unexplained external executable, and a README asking you to trust the whole Downloads folder. The extension claims it improves Python debugging.

**Your decision:** Keep the workspace untrusted, inspect only appropriate text through an authorized safe workflow, do not run the task, do not install the suggested extension, and do not trust the broad parent folder. Request credible provenance and explanation before considering any execution. If you lack the environment or expertise to inspect it safely, close it and ask for assistance. Debugging convenience does not override authorization or supply-chain safety.

### Step 8 — record outcome and clean up responsibly

| Evidence item | Expected check |
|---|---|
| Workspace boundary | Only the intended new practice folder was used |
| Extension identity | Correct publisher and exact ID explained |
| Inventory | Actual inspected IDs/versions or PENDING |
| Trust | Actual status or PENDING; no broad trust change |
| Configuration | Local visual-setting result or paper exercise, correctly labelled |
| Decision | Justified reuse, defer or reject; no unsupported safety claim |
| Limitations | Any missing CLI, network, GUI, permission or compatibility evidence recorded |

Close the practice workspace and terminal when finished. Retain only sanitized notes in the private learning area. If a temporary practice folder is no longer needed, confirm its exact identity and contents, preserve any wanted work, and remove it through the approved file manager only if you intend to discard those synthetic files. Do not delete extension storage or existing settings. If an installation was separately authorized, follow the approved extension-management workflow; do not assume uninstall reverses all effects.

## 8. Engineering applications, best practices and trade-offs

### 8.1 Real-world applications

| Discipline | Why extension configuration matters | Foundational practice here |
|---|---|---|
| Software/backend engineering | Consistent language tooling, reduced setup errors and safe source access | Verify the extension identity and target runtime separately |
| Data engineering | Pipeline configuration and data files may include private paths or credentials | Review tools' access and data handling; keep private values out of shared settings |
| DevOps/SRE | Infrastructure repositories can contain commands capable of changing real systems | Inspect workspace-driven execution; respect organization policy |
| ML engineering/MLOps | Model projects may use different Python environments and large dependencies | Keep editor integration separate from runtime dependency installation |
| AI engineering | Extensions may communicate with external services and process source context | Review necessity, authorization and data-transfer risks |

These are examples of later industry usage, not requirements to install or configure specialized tools now.

### 8.2 Trade-offs

| Choice | Benefit | Risk or limitation | Appropriate beginner practice |
|---|---|---|---|
| Minimal approved extension set | Fewer moving parts and review obligations | Some convenience features absent | Add only for a demonstrated learning need |
| Many feature-rich extensions | More editor integrations | Overlapping features, resource use, additional trust decisions | Avoid unnecessary packs and duplicate tools |
| Automatic updates | Timely improvements and security fixes | Compatibility or behavior may change | Follow approved update policy; review meaningful changes |
| Workspace settings | Project consistency and portability when designed well | Shared configuration can influence execution | Inspect and share only appropriate non-sensitive keys |
| User settings | Consistent personal preferences | Global changes may affect unrelated projects | Prefer local practice changes for the lesson |
| Restricted Mode | Reduces workspace-triggered execution risk | Some integrations unavailable | Keep unfamiliar workspaces restricted |
| Approved version constraints | More predictable tooling across a team | Maintenance and security patching still necessary | Record actual versions; defer enterprise policy design |

An engineer should choose tools by purpose, compatibility, security, maintainability and observed value, not by popularity alone. An idle extension may have low overhead; an active analyzer or other process can consume CPU, memory and storage. If performance suffers, investigate rather than assuming every extension contributes equally. No paid extension or external service is needed for this module's core objectives.

## 9. Evidence-based troubleshooting

### 9.1 Diagnostic method

Begin by stating the intended feature and what you actually observed. Identify the workspace and active editor context. Inspect extension identity, version, enablement, trust and applicable configuration. Then check the relevant external tool, such as interpreter availability, if the feature requires one. Form a hypothesis; choose the smallest safe corrective action; verify the result. Record uncertainty when evidence is incomplete.

```text
Feature missing or unexpected behavior
           |
           v
Check correct editor / workspace / file type / profile
           |
           v
Check installed ID/version, enablement and Workspace Trust
           |
           v
Check documented dependencies, compatibility and applicable setting scope
           |
           v
Check required external runtime/tool identity (when appropriate)
           |
           v
Known safe cause? -- no --> document evidence; seek authorized help
           |
           yes
           v
Apply smallest approved correction --> verify feature and document limits
```

### 9.2 Troubleshooting cases

| Symptom | First observations | Safe action | Incorrect conclusion to avoid |
|---|---|---|---|
| Python completions missing | File type, exact extension ID, enablement, trust, relevant language tool status | Inspect approved configuration and dependencies; defer runtime changes to following lessons | Install all extensions named Python |
| Python extension present, interpreter unavailable | Actual interpreter availability and editor selection | Record pending and follow Lesson 04/05 | Extension must have installed Python |
| `code` command not found | Actual shell lookup, known GUI availability | Use approved GUI; no global PATH edits | VS Code cannot be installed |
| Extension listed but commands absent | Profile, enablement, activation conditions and Restricted Mode | Inspect status; retain restrictions for unknown workspaces | Marketplace listing guarantees running features |
| Wrong settings take effect | User/workspace scope, language override, policy, current workspace | Compare effective value; reset only a known practice override | Global settings should be deleted |
| Signature verification fails | Exact ID, version, source and sanitized error | Stop; consult approved support or administrator | Disable signature checking and retry |
| Unknown publisher/dependency prompt | Candidate ID and entire relevant dependency set | Cancel until identity and need are verified | Top-level familiar name proves all dependencies safe |
| Installation blocked by compatibility/policy | Editor version, OS, architecture, approved allowlist | Use permitted compatible tooling or mark pending | Force-install or bypass policy |
| Editor slows after tool change | Timing, relevant extension activity, workspace size, CPU/memory observations | Follow authorized diagnostic workflow; isolate only a known unnecessary extension in a disposable context | All extensions are inherently slow |
| Unexpected network access or file changes | Activity, timestamps, exact affected component if known | Stop using affected tool and seek approved incident response; preserve sanitized evidence | Uninstall alone reverses any damage |

### 9.3 Worked diagnostic reasoning

**Scenario A (SUPPLIED):** The Python extension is installed, but no Python interpreter is shown. The learner proposes installing a second extension with a similar name. Instead, identify the actual installed extension, verify it is enabled in the intended workspace, and investigate interpreter availability. A missing interpreter and a missing editor feature are different failure classes. Until the interpreter is verified, Python execution readiness remains pending.

**Scenario B (SUPPLIED):** An unfamiliar project is in Restricted Mode and a debug command is unavailable. That observation is consistent with a safety restriction, not necessarily a defective debugger. Do not grant workspace trust just to see if the command works. Use an approved known fixture or leave the live step pending.

**Scenario C (SUPPLIED):** A verified-publisher badge is visible, but package verification fails. These facts are not contradictory. The badge addresses publisher verification, whereas package verification addresses the artifact's signature and integrity/source checks. Stop and report the exact sanitized error. A valid identity indicator does not justify overriding a failed package check.

If actual credential exposure, unauthorized software execution or unexpected changes are suspected, stop experimenting. Notify the environment owner or security team promptly, preserve appropriate evidence without exposing secrets and follow authorized remediation. Do not attempt improvised incident cleanup on a real workstation.

## 10. Independent practice and evidence

Attempt the following tasks without consulting the worked explanations. No new extension installation is required. Use the private notes format established in the module README.

### Task A — classify the layers

Classify each item as an editor, extension, interpreter, library, settings, language-analysis tool or debugging tool: VS Code, `ms-python.python`, CPython, NumPy, `editor.wordWrap`, a service that provides completions, a tool that pauses a running Python process. Explain why each category has its own responsibility.

### Task B — assess two fictional listings

The following listings are fabricated for reasoning. Do not search for their IDs or install them.

| Field | Candidate A | Candidate B |
|---|---|---|
| ID | `fictional-review-team.language-helper` | `fictional-unknown-team.fast-helper` |
| Purpose | Local source assistance, documented | Vague promise to accelerate all Python development |
| Publisher | Matches a hypothetical approved organization catalog | Identity not established |
| Dependencies | Documented in listing | Unclear |
| Compatibility | Compatible with a hypothetical approved editor version | Not specified |
| Security state | No warning reported in supplied listing | Requests bypass of a signature failure |

Answer: Which is suitable for further review? Which should be rejected or deferred? What evidence is still needed before approving A? Why would neither table entry prove that an actual package was verified? State one reason to install neither.

### Task C — resolve settings on paper

Assume an ordinary local setting `editor.wordWrap` is `off` at User scope and `on` at Workspace scope, with no other applicable override. Predict the effective value in that workspace and in another workspace without an override. Then explain how you would investigate a different observed value without resetting unrelated configuration.

### Task D — investigate your own inventory

If the approved editor is available, use the installed view and, where available, the verified CLI to inspect the primary Python extension. Record its exact ID, version, enablement, source if known and why it is needed or not needed. Compare the GUI and CLI contexts. If either tool is missing, label that evidence PENDING; do not simulate a successful command. You can complete the conceptual inventory exercise with the supplied fictional listing instead.

### Task E — teach back the security model

Draw a diagram that includes the editor, extension host, OS permissions, workspace files, optional language tool and interpreter. Explain where publisher verification, signature verification and Workspace Trust apply. Identify which mechanism, if any, would guarantee that an extension cannot read your accessible files. Explain why a normal user account is not equivalent to a security sandbox.

### Evidence template

| Field | What to record |
|---|---|
| Task and date | Identifier and date of practice |
| Environment | Approved editor/version, platform and shell if used; redact private path |
| Prediction | Expected behavior or decision before inspection |
| Action | Exact safe command or interface action |
| Result | Actual sanitized output, or supplied/illustrative result explicitly labelled |
| Interpretation | What the result proves and does not prove |
| Safety | No unauthorized change, installation or disclosure |
| Status | PASS / REMEDIATE / PENDING and next safe action |

**Independent success:** Correctly classify the components, justify both fictional decisions, explain the effective settings scope, and record honest evidence for the tools available. No actual security warning needs to be triggered for this exercise.

## 11. Knowledge assessment

Answer before reading the key. Use your own words and explain the mechanism, not just the term.

| # | Question |
|---:|---|
| 1 | What is an editor extension, and what is the host application? |
| 2 | Why does installing `ms-python.python` not prove that Python is ready to execute code? |
| 3 | Does installing NumPy into a Python environment install a VS Code extension? Explain. |
| 4 | What distinguishes language analysis, interpretation and debugging? |
| 5 | What is the role of the extension host in typical desktop VS Code? |
| 6 | Why is a separate extension host process not necessarily a security sandbox? |
| 7 | How do you identify the official Microsoft Python extension without relying on its display name? |
| 8 | What is the difference between an extension dependency and an extension pack? |
| 9 | What does a verified-publisher indicator establish, and what does it not establish? |
| 10 | How does package signature verification differ from a publisher badge? |
| 11 | What should you do if signature verification fails? |
| 12 | What is Workspace Trust intended to reduce, and what is Restricted Mode? |
| 13 | Can Workspace Trust prevent an already malicious extension from ignoring restrictions? |
| 14 | Why should you avoid trusting a broad parent folder containing unrelated downloads? |
| 15 | For an ordinary setting with no other overrides, how do User and Workspace scope interact? |
| 16 | Why can workspace configuration be an execution trust boundary even if it is not application source code? |
| 17 | What do `code --list-extensions` and `--show-versions` tell you, and what can they not tell you? |
| 18 | What should you inspect if Python editor features are missing despite an installed extension? |
| 19 | What evidence would support an extension installation decision, and why are install counts insufficient? |
| 20 | If no approved VS Code access is available, can a paper exercise prove live extension installation or enablement? |

### Answer key

1. An extension adds host-specific capabilities through supported integration interfaces. VS Code is the host editor in this lesson.
2. The extension coordinates Python-related editor functionality. Interpreter installation, selection, compatibility and execution need separate verification.
3. No. NumPy is a Python library; its distribution is installed into a Python environment. VS Code extensions have a separate installation mechanism and target.
4. Analysis supplies information such as completions and diagnostics; an interpreter executes Python code; debugging controls or inspects running program state.
5. It provides an execution environment for extension code and separates extension responsibilities from the editor UI; integrations can interact with files, APIs and external tools.
6. Typical desktop extension code can operate with the editor's user-level permissions. Process separation improves architecture but does not itself enforce comprehensive resource isolation.
7. Compare the exact ID `ms-python.python`, the Microsoft publisher identity and the listing linked through official or approved guidance; check the relevant version and other provenance signals.
8. A required dependency is another extension needed by the primary integration; an optional dependency supplies additional features, and a pack bundles extensions for convenient installation. Review the actual component list and publishers in either case.
9. It is evidence of marketplace publisher verification, including domain identity/standing under the applicable verification process. It does not prove every package version is safe.
10. Package signature verification checks the distributed signed artifact's integrity and source in the signing mechanism. The badge concerns publisher verification. Neither proves harmless behavior.
11. Stop the installation, record the sanitized error and inspect approved support guidance or contact the environment owner. Do not bypass signature verification.
12. It reduces risk from workspace-driven execution. Restricted Mode limits selected features, settings and extensions while allowing basic inspection/editing; behavior depends on version and configuration.
13. No. A malicious extension can ignore these restrictions; publisher and extension trust must be considered separately.
14. Descendant folders may inherit trust. Unknown future project content could receive trust without a separate deliberate review.
15. Workspace overrides User for the stated ordinary setting when supported and no other override applies. Language-specific settings, policy and other scopes can change effective behavior.
16. Configuration may direct tools to executable paths, launch tasks or debug sessions, or influence extension behavior. Review it as text before allowing execution.
17. They request installed IDs and optionally versions in the relevant CLI context. They do not prove activation, workspace trust, actual signature verification, security or runtime compatibility.
18. Inspect the current workspace, file type, exact extension ID, version, enablement, trust, declared dependencies, interpreter selection and relevant external tool availability. Apply only the smallest authorized correction.
19. Exact identity, approved source, compatibility, documented capabilities/data access, dependencies, maintenance, authorization and package checks as applicable. Install counts indicate adoption, not integrity or safe behavior.
20. No. It supports conceptual learning; unavailable practical evidence remains PENDING.

**Formative target:** At least 17 of 20 correct, including questions 6, 10, 11, 13, 14, 16 and 20. This lesson-level target helps identify revision needs; it does not replace the module's project rubric or formal mastery gate. If a critical trust/safety distinction is wrong, revisit the relevant section and answer an equivalent scenario independently before advancing.

## 12. Mastery verification and transition

### 12.1 Readiness checklist

| Capability | Evidence required |
|---|---|
| Explain extension vs interpreter vs library | Correct classification and execution diagram |
| Explain editor integrations | Describe extension host, language-analysis and debugging roles |
| Identify an extension | Correct exact ID, publisher, source and version if available |
| Explain trust controls | Separate signature, publisher, OS access and workspace trust; state their limits |
| Make a safe decision | Fictional listing reasoning, including rejection/defer conditions |
| Explain configuration scopes | Predict ordinary precedence and describe overrides/limitations |
| Inspect real editor state | Installed ID/version or actual absence, enablement and trust status, if tools available |
| Verify a harmless configuration | Observed scoped wrap behavior or documented reason live exercise is pending |
| Troubleshoot responsibly | Correctly choose bounded inspection instead of bypassing security |
| Document evidence | Distinguish actual observation, supplied examples and unresolved limitations |

**Status definitions:** PASS means the relevant knowledge and required actual demonstration have been established. REMEDIATE means a specific learning or practical error needs correction and reassessment. PENDING means required access, tool or authorization is unavailable. STOP means a security or authorization concern requires appropriate resolution before proceeding. A conceptual pass does not establish live workstation configuration. Actual extension installation is optional in this lesson; absence of an unnecessary extension is not a failure. Missing evidence for an intended live inspection should remain pending.

### 12.2 Final teach-back

Explain the following without looking at your notes:

> The editor is a host for development tools. An extension can integrate with language services and interpreters, but its presence does not prove that those external tools are installed or correctly configured. An extension can run with broad user-level access. Publisher identity and package integrity checks are important but do not prove harmless behavior. Workspace Trust reduces risks caused by project contents; it is not isolation from malicious extensions. I should use the minimum approved tools, inspect exact identity and scope, and verify outcomes independently.

Use your own wording and one example from the practice exercises. If you cannot explain why the workspace and publisher trust decisions are separate, revise Section 5 before continuing. Keep your sanitized evidence for the later health check and project.

### 12.3 Next scheduled file

`04-install-and-verify-python-interpreter-from-trusted-source.md`

Having established the roles of editor integrations and trusted configuration, the next lesson focuses on the actual Python interpreter: choosing an authorized compatible source, inspecting an existing installation, and verifying the executable and version. Do not start installing additional packages or configuring advanced tools in preparation.

**End of Lesson 03.**
