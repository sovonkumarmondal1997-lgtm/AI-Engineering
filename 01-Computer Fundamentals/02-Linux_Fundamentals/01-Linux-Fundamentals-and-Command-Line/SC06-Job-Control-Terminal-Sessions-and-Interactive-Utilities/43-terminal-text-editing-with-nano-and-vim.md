# 43 — Terminal Text Editing with Nano and Vim

| Curriculum context | Value |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `02-Linux_Fundamentals/` |
| Module | `01-Linux-Fundamentals-and-Command-Line/` |
| Subcategory | `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/` |
| Scheduled position | 30 of 62 (original lesson number 43) |
| Level | Beginner → advanced within foundational terminal editing |
| Suggested effort | 90–120 minutes plus independent practice; adapt to your pace |

## 1. Purpose and outcomes

When you work on a Linux VM, a development container or an authorized server, a graphical editor may not be available. You may need to correct a small configuration file, document an experiment or prepare a shell script without leaving the terminal. Knowing how to change text is not enough: you must know which file is open, whether your changes are saved, how to exit, and how to verify that the saved bytes represent your intention.

GNU Nano and Vim are terminal text editors. Nano is comparatively approachable because ordinary typing inserts text and shortcuts appear on screen. Vim uses modes and composable commands; learning its basic navigation and editing model makes it useful even on a minimal terminal. You do not need to become a Vim power user to be a capable engineer.

By the end of this lesson you should be able to:

- Explain an editor, an editing buffer, a saved file, and the relationship between editor and shell.
- Open or create a known synthetic text file using either editor.
- Navigate, insert, delete, search, undo and redo small edits.
- Recognize Nano's shortcuts and Vim's Normal, Insert, Visual and command-line modes.
- Save explicitly, exit cleanly or discard unsaved changes intentionally.
- Verify the target, resulting contents, exit status and preservation of original files.
- Diagnose common editor errors, permission problems, unexpected modes and terminal problems without escalating privileges.
- Prepare documentation, inert configuration examples and simple shell-script text for the subsequent scripting lessons.

The scope is local, authorized, small text-file editing. Advanced Vim configuration, plugins, macro programming, complex regex replacement, service configuration deployment, remote administration and production change automation belong elsewhere.

## 2. Prerequisites and learning progression

| Prerequisite | What to reuse |
|---|---|
| Stage 0 filesystem, operating systems, runtime and terminal foundations | File bytes, processes, storage and interactive input |
| Stage 1 overview | Lab admission, least privilege, safe-command policy and evidence requirements |
| [03 — Terminal, shell, console and TTY](../SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | Terminal emulator versus shell |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Local manuals and help |
| [07 — Navigation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md), [08 — Paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md), [09 — Workspace creation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Known working directory, safe temporary directories |
| [10 — Copy and move](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md), [11 — Text inspection](../SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md), [12 — Metadata and paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Preserve originals, inspect bytes and resolve paths |
| [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve filenames as one argument |
| [28 — Terminal input](28-printf-echo-read-and-terminal-input.md), [29 — Terminal recovery](29-clear-reset-stty-and-terminal-recovery.md) | Keyboard input, display behavior, recovery |

Before starting, explain why a relative path depends on the working directory, how to view a small known text file, and why a terminal can run a program other than Bash. Revisit any missing prerequisite. The learning order is conceptual model → Nano → Vim → verification → controlled engineering edits → independent practice. Lesson 43 is intentionally positioned before [30 — Bash scripts](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md), not after lesson 42.

## 3. How terminal editors work

### 3.1 Editor versus terminal versus shell

A text editor changes text. A terminal displays characters and receives keyboard input. A shell interprets commands and launches programs. When you run `vim output/note.txt`, Bash parses the command, resolves the executable and passes the filename as an argument. The editor then reads the file (if it exists), maintains an editable representation and presents a view of that representation through the terminal.

```text
Keyboard / terminal emulator
          |
          v
      TTY or PTY <------> terminal display
          |
          v
  Foreground editor process
          |
          +--- editable buffer (unsaved changes may exist here)
          |
          +--- read / write through kernel filesystem interfaces
                         |
                         v
                 authorized file on disk

Bash normally waits for foreground editor to finish, then resumes its prompt.
```

This is a conceptual diagram, not a trace of every system call. Editors can temporarily change terminal input modes so they receive individual keystrokes and interpret navigation and control sequences. They normally restore terminal settings when exiting. The shell does not interpret ordinary editor keystrokes while the editor owns the foreground terminal. In particular, `:wq` is a Vim command, not a Bash command.

### 3.2 Buffer, window, file and persistence

| Term | Meaning |
|---|---|
| File | Named filesystem object containing saved bytes |
| Buffer | Editor's working representation of text; can exist before a file is created |
| Cursor | Current editing or navigation position |
| Window/view | Portion of a buffer visible on screen |
| Modified/dirty buffer | Text changed since its saved state, or new unsaved text |
| Write/save | Operation that attempts to persist buffer text to the chosen file |
| Undo | Reverses a change within the editor's available undo history |

Consider this state transition for a single new text file:

| Action | Buffer | Saved file |
|---|---|---|
| Open unused path | Empty | Does not yet exist |
| Type `hello` | `hello` | Still absent |
| Save successfully | `hello` | Contains `hello` and the editor's chosen line ending |
| Add ` draft` | `hello draft` | Still contains `hello` |
| Discard unsaved edit and exit | Closed | Still contains `hello` |

Saving is not a guarantee of crash-proof durability, correct application syntax, backup creation or successful service reload. Editors differ in how they perform writes and preserve metadata. A successful editor exit can also mean that you intentionally discarded changes. Verify the saved file independently.

### 3.3 Plain text and line endings

A Markdown file, shell script or simple configuration commonly consists of text encoded as UTF-8. An editor may display long lines across several screen rows without inserting newline characters (soft wrapping). Hard wrapping actually changes the text. A Linux line ending is normally LF; Windows text can contain CRLF. Unexpected CR characters in a shell script's interpreter line can cause execution errors. A missing final newline can affect text utilities. Do not assume visual alignment proves identical bytes: tabs, spaces and invisible characters may matter. For this lesson, use short ASCII lines, Linux LF and no actual credentials. Unicode, complex encodings and binary editing are not required.

## 4. Safe lab setup and tool discovery

### 4.1 Admission

Use an already admitted Ubuntu/Linux VM, WSL Linux home, or an authorized normal-user Linux terminal. No paid compute, GPU, remote host, root shell or package installation is required. A private directory is a convention for safe practice, not a security boundary against malicious programs. Do not use a shared directory, host-mounted drive, actual dotfiles, system files or project credentials. Keep each exercise small (a few lines, under 4 KiB) and interactive in a dedicated terminal with no unrelated jobs.

Run these at a Bash prompt, individually:

```bash
id -u
tty
printf 'TERM=%s\n' "$TERM"
command -v nano
command -v vim
```

Stop if user ID is 0 or if the terminal or environment is not authorized. `tty` must report a terminal device for the interactive exercises; a non-TTY runner is not a substitute. The command-discovery outputs are environment-dependent; absence of a tool is not a reason to install arbitrary software. If available, inspect the exact command implementation and version:

```bash
type -a nano
nano --version
```

```bash
type -a vim
vim --version
```

Run each block only for the installed editor. If either is missing, use the available editor for live practice and local or official documentation for the missing one. Mark the corresponding live skill pending. Consult the stage overview for separately authorized installations; no installation command is needed here. Vim and `vi` are not necessarily the same program on a given distribution.

### 4.2 Workspace

After confirming that `$HOME` is an authorized Linux home, create a fresh private workspace as in the module roadmap. Do not run later steps if any setup command fails. Do not reuse a previous run's output directory.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-editor.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Check that the displayed physical path is the new lab, then:

```bash
mkdir -- input output logs
printf 'alpha\nbeta\n' > input/reference.txt
printf 'mode=demo\nretries=2\n' > input/config.example
ls -la -- input output
```

Expected: two known fixtures under `input/`; an empty `output/` and `logs/`. The source fixtures are read-only by lab policy, even though your account may technically have write permission. Every editor demonstration below uses a new output file or a specifically designated disposable copy. Do not open a pre-existing path unexpectedly; stop if a destination is a symlink, a directory, a device, a FIFO or an existing unrelated file. Use the inspection skills from lessons 10–12. Check physical location and ownership before writing. Do not follow untrusted symlinks or share the workspace with concurrent writers.

### 4.3 Predictable startup

Ordinary syntax is `nano FILE` or `vim FILE`. This lesson uses these explicit variants to reduce differences from customized settings:

| Invocation | Purpose and limit |
|---|---|
| `nano -I output/nano-note.txt` | Ignore Nano system and user rc files; use the normal default bindings for that release. |
| `vim -N -u NONE -i NONE output/vim-note.txt` | Select non-compatible Vim behavior, skip vimrc and plugin loading during ordinary startup, and suppress viminfo reads/writes. |

Both are documented editor options, not security sandboxes. Vim can still create swap files, and either editor can use filesystem resources. Do not open untrusted repositories, malicious editor configuration or sensitive content. Do not disable swap recovery to avoid learning how to handle a warning. Verify options using `man nano`, `man vim`, or the installed editor's help. A stripped-down build may have fewer features.

**Notation:** shell command blocks are typed at a Bash prompt; editor key sequences in tables and steps are pressed *inside* the editor. `Ctrl+O` means hold Ctrl and press the letter O, not zero. `Esc` and `Enter` are keys; do not type their names into the buffer. Never paste a complete series of interactive recovery commands blindly.

## 5. GNU Nano: first editing workflow

### 5.1 What the interface shows

Nano is primarily modeless for ordinary editing: letters insert text without an explicit Insert mode. It still has contextual menus for searching, saving, help and confirmation. In an illustrative layout, the title area shows the filename and possibly a modification indicator; the main area contains the text; the status area shows results or prompts; shortcut rows identify currently available commands. Layout, labels and bindings vary by version and options. `^` means Ctrl; `M-` means Meta, often Alt. If a terminal intercepts Alt, consult the editor help for an alternative (often Esc followed by the key).

### 5.2 Guided activity A — create, save and exit

At the shell prompt in the fresh lab:

```bash
nano -I output/nano-note.txt
```

Inside Nano:

1. Confirm the filename shown corresponds to the intended new file.
2. Type `hello` (one line).
3. Press Ctrl+O (Write Out). Inspect the proposed filename. If it is not `output/nano-note.txt`, cancel the prompt rather than guessing.
4. Press Enter to confirm that exact destination. Check the write confirmation; if an error appears, do not exit assuming it saved.
5. Press Ctrl+X to exit. If a save question appears, assess whether the buffer actually contains additional intended changes.

Back at Bash, immediately capture the editor status, then inspect:

```bash
rc=$?
printf 'editor status=%s\n' "$rc"
cat -- output/nano-note.txt
stat -- output/nano-note.txt
```

**Expected (not a transcript):** `hello`, usually followed by LF with the default settings; a regular file, with environment-dependent metadata. Status 0 usually means normal editor exit, not necessarily a successful write. The actual file must exist and contain the intended text. If Nano is absent, do not create a substitute file and label it Nano evidence.

### 5.3 Navigation, editing and search

These are common default GNU Nano bindings; verify the shortcut legend and Ctrl+G help on your installed release. In particular, newer releases may display Ctrl+F for forward search rather than Ctrl+W, and customized or modern bindings may change exit and save keys.

| Action | Common default key | Notes |
|---|---|---|
| Move cursor | Arrow keys | Move without changing text |
| Start/end of line | Home / End | Terminal mapping may vary |
| Move by page | Page Up / Page Down | Scroll the view |
| Insert line | Enter | Changes buffer |
| Delete | Backspace / Delete | Before/at cursor respectively, depending on mapping |
| Cut a line | Ctrl+K | Default cuts current line when no selection is active |
| Paste cut text | Ctrl+U | Nano cutbuffer, not guaranteed system clipboard |
| Undo / redo | Alt+U / Alt+E | Use local help if unavailable |
| Search forward | Ctrl+W (Where Is), or Ctrl+F if shown as Search | Enter the literal search word and confirm |
| Help | Ctrl+G | Exit help using displayed control |
| Save | Ctrl+O then Enter | Check filename first |
| Exit | Ctrl+X | Respond intentionally to any modified-buffer question |

Searching moves the cursor; it does not replace the match. Undo/redo normally changes the buffer, not the on-disk file until you save again. Never confuse terminal paste with the editor's cutbuffer.

### 5.4 Guided activity B — edit a copy

In Bash, copy the known fixture to a new destination, checking the directory and absence first:

```bash
cp -i -- input/reference.txt output/nano-edit.txt
nano -I output/nano-edit.txt
```

Stop on copy failure or any collision; do not open an existing destination after declining an overwrite. Inside Nano, move to the end of the first line and add ` ready`. Search for `beta` using the displayed Search/Where Is shortcut. On that line, cut it with Ctrl+K. Undo the cut with Alt+U, check that `beta` returns, redo with Alt+E, then undo again so both intended lines remain. Save and exit explicitly. Expected saved content:

```text
alpha ready
beta
```

Back at Bash, inspect both the edited copy and original separately:

```bash
cat -- output/nano-edit.txt
cat -- input/reference.txt
```

The original should still contain `alpha` and `beta` on separate lines. If a shortcut is different, consult local help and record the actual binding, rather than pressing other commands randomly.

### 5.5 Guided activity C — intentionally discard an unsaved draft

Reopen `output/nano-note.txt` (the known file from A) using `nano -I output/nano-note.txt`. Add the word `draft` without saving. Press the default exit key Ctrl+X. When asked whether to save the modified buffer, choose the displayed No option (commonly N), only because this exercise explicitly discards the new synthetic draft. If the prompt or keybindings differ, inspect the screen first. Return to Bash and run `cat -- output/nano-note.txt`. Expect the original saved `hello` rather than your draft. This proves that quitting and writing are different operations. It does not imply Nano can recover a previously overwritten version.

## 6. Vim: the modal editing model

### 6.1 Why modes matter

Vim distinguishes editing commands from literal text. In Normal mode, typing `i` begins insertion; typing `dd` deletes a line. In Insert mode, typing `dd` inserts the two letters. The same keys have different meanings depending on mode. This design allows concise combinations of actions and navigation.

```text
                  i / a / o
     Normal --------------------> Insert
       ^                            |
       |            Esc             |
       +----------------------------+
       |
       +---- v ----> Visual ---- Esc back to Normal
       |
       +---- : ----> command-line ---- Enter executes / Esc cancels
       |
       +---- / ----> search prompt ---- Enter searches / Esc cancels
```

This diagram shows common transitions for a single-buffer workflow; Vim has additional modes and submodes. Normal mode is the usual starting point for the controlled invocation. Insert mode may be indicated by `-- INSERT --`; absence of that text alone is not proof of mode, because settings may hide it. Press Esc to return from ordinary Insert/Visual/command-line input to Normal mode; if a prompt or error is active, inspect it rather than assuming Esc resolves every possible dialog.

### 6.2 Guided activity D — create and save

At the Bash prompt:

```bash
vim -N -u NONE -i NONE output/vim-note.txt
```

Inside Vim:

1. Verify the intended new filename. Lines beginning with `~` below the file content are display markers, not text to copy.
2. Press `i` to enter Insert mode.
3. Type `hello`.
4. Press Esc to return to Normal mode.
5. Type `:wq` and press Enter. The colon opens Vim's command line; `w` writes and `q` quits. A failed write may keep you in the editor; read the error rather than forcing it.

At the shell prompt:

```bash
rc=$?
printf 'editor status=%s\n' "$rc"
cat -- output/vim-note.txt
```

Expected: `hello` on a line; the controlled Vim defaults normally write a final LF. Capture actual results in your lab, not the example output.

### 6.3 Essential commands by mode

All commands in the next table are in Normal mode unless the result changes mode. Counts and operators can affect more text than expected; use them only on a disposable fixture.

| Command | Effect |
|---|---|
| `h` `j` `k` `l` | Left, down, up, right |
| `w` / `b` | Next word start / previous word start |
| `0` / `$` | Beginning / end of current line |
| `gg` / `G` | First / last line |
| `3G` | Go to line 3 if present |
| `i` / `a` | Insert before / after cursor |
| `I` / `A` | Insert at first nonblank / append at end of line |
| `o` / `O` | Open a line below / above and enter Insert mode |
| `x` | Delete character under cursor |
| `dd` | Delete current line into a register |
| `yy` / `p` | Copy current line / put register contents after cursor or line, depending on register type |
| `u` / Ctrl+R | Undo / redo changes |
| `v` | Enter characterwise Visual mode; move to select text, Esc to cancel |
| `/beta` + Enter | Search forward for pattern `beta` |
| `n` / `N` | Repeat search in same / opposite direction |

Vim search uses patterns, not necessarily literal strings. For this lesson use simple words such as `beta`. Advanced regular expressions belong to the text-processing module. A numeric prefix repeats or extends commands: `3j` moves down three lines if possible, while `3dd` deletes three lines when available. Start with one line and verify cursor position before a destructive buffer command.

Command-line mode (start with Esc, then type the command, then Enter):

| Command | Effect and caution |
|---|---|
| `:w` | Write current buffer to its file; stay in Vim |
| `:q` | Quit current window; refuses in the simple single-buffer case if unsaved modifications would be lost |
| `:wq` | Write then quit; write failure needs diagnosis |
| `:q!` | Force quit current window; in this lesson's single-buffer workflow discards unsaved changes, not previously saved changes |
| `:help` | Open help in a window; `:q` from that help window closes it |
| `:set number` / `:set nonumber` | Show / hide line numbers for current view; not file text |
| `:set fileformat?` | Inspect buffer line-ending setting (not proof of all original bytes) |

Do not use `:w!`, `:e!`, external shell commands or broad substitutions to bypass warnings during this lesson. Understand the difference between changing text and changing the view. A Vim command beginning with a colon is not entered in Bash.

### 6.4 Guided activity E — search, delete, undo and redo

Create a fresh file:

```bash
vim -N -u NONE -i NONE output/vim-edit.txt
```

Inside Vim, press `i` and type these three lines with Enter between them (do not add an extra blank line):

```text
alpha
temporary
beta
```

Press Esc, then perform one command at a time:

1. `gg` moves to the first line.
2. Type `/temporary`, press Enter. Confirm the cursor is on the middle line.
3. Press `dd`. The middle line is removed; the buffer should show `alpha` and `beta`.
4. Press `u`. The middle line returns.
5. Press Ctrl+R. The middle line disappears again.
6. Type `:wq`, press Enter.

Verify from the shell:

```bash
cat -- output/vim-edit.txt
```

Expected two lines: `alpha` and `beta`. The delete operation affected only the buffer until save. This demonstrates search, deletion, undo, redo and persistence, not all Vim editing features.

### 6.5 Guided activity F — refusal and discard

Open the known saved note from D using `vim -N -u NONE -i NONE output/vim-note.txt`. In Normal mode press `A`, type ` draft`, then Esc. Try `:q` followed by Enter. Vim should refuse to abandon the modified single buffer, commonly displaying E37. Read the message. Now, because the task is deliberately to discard this unsaved synthetic edit, enter `:q!` and press Enter. Verify `cat -- output/vim-note.txt` still shows `hello`. Do not use this sequence to discard valuable work.

### 6.6 Guided activity G — help without a write

Open a new, unused `output/vim-help.txt` path using `vim -N -u NONE -i NONE output/vim-help.txt`. Do not enter Insert mode. Type `:help` and Enter. Read a short help section, then `:q` and Enter from the help window. You should return to the original buffer. Quit it with `:q` and Enter without saving. Verify in Bash with `ls -la -- output`: no `vim-help.txt` should have been created. If the installed build lacks help files, record that limitation and leave the live help task pending. `vimtutor` is optional if provided by the distribution; use it in an admitted environment only and follow its local instructions. Do not modify installed documentation.

## 7. Engineering practice: edit safely, verify independently

### 7.1 Configuration edit on a disposable copy

Configuration files may be parsed or executed by other programs. A small typo may invalidate a setting; an edit to a live file can affect every subsequent program that reads it. You will work only with an inert example, not source it, reload services or change real profiles.

Before editing, inspect the input and confirm that `output/config.example` does not already exist. Then copy it:

```bash
cat -- input/config.example
cp -i -- input/config.example output/config.example
```

Stop on errors/collision. Use one installed editor to open the copy and change only `retries=2` to `retries=3`. Preserve the other line, save, quit and inspect the file. These two expected outputs are illustrative:

| Original | Edited copy |
|---|---|
| `mode=demo` | `mode=demo` |
| `retries=2` | `retries=3` |

```bash
cat -- input/config.example
cat -- output/config.example
stat -- output/config.example
```

Check the precise target, unchanged original, expected values, regular-file type and no extra unrelated output. Never infer that this made-up configuration was loaded by a real program. In a future production workflow, a reviewed change, backup, application-specific validation, approval and rollback plan would be necessary before deployment. Do not test production config edits here.

### 7.2 Prepare a shell-script file (text editing only)

Use an installed editor to create a new file `output/hello.sh` containing exactly:

```text
#!/usr/bin/env bash
# Synthetic learning example
printf '%s\n' 'hello from the editor'
```

Save, quit and inspect with:

```bash
cat -- output/hello.sh
file -- output/hello.sh
```

Run `file` only if installed. Classification is heuristic; it does not establish script correctness. The interpreter line, comment and command are preview material from the next lesson. Do **not** execute the script, source it or change permissions in this exercise. Lesson 30 owns script execution and interpreter selection. When studying engineering code later, syntax checks and functional tests are separate from editor verification.

### 7.3 Documentation and filenames with spaces

Create a new note named `output/learning note.md` using a quoted shell argument. For example, choose one:

```bash
nano -I 'output/learning note.md'
```

```bash
vim -N -u NONE -i NONE 'output/learning note.md'
```

Write a heading and two lines recording your editor selection and how you confirmed your save. Save to the exact same path, then verify:

```bash
cat -- 'output/learning note.md'
```

Quotes are interpreted by the shell before the editor starts. They keep the filename together; they are not part of the filename. Avoid writing to unintended locations using an editor's internal file browser, alternate save path or path expansion. Inspect every write prompt.

## 8. Troubleshooting and recovery

| Symptom | Likely explanation | Safe next step |
|---|---|---|
| Command not found | Editor absent or PATH mismatch | `command -v`, `type -a`, version-matched help; use installed alternative |
| Vim letters become commands | Normal mode | Esc, then `i` to insert, verify mode |
| Vim `:wq` appears as text | Typed in Insert mode | Esc, undo only the unintended insertion, inspect, then correct command |
| Vim refuses `:q` | Unsaved changes would be lost | Decide whether to save or deliberately discard; do not reflexively force |
| Nano shortcut not recognized | Different version/bindings or terminal interception | Inspect displayed shortcut and local help |
| No such file or directory on save | Missing parent or incorrect path | Keep buffer; verify authorized path from a separate shell; do not create arbitrary parents |
| Permission denied / read-only warning | File or directory access restrictions, read-only mount, or editor option | Preserve intended changes if possible; stop, inspect authorized copy and permissions; do not use sudo or force write |
| File changed since opened / swap warning | Concurrent edit, crash recovery data or stale state | Stop writes; identify ownership and active editor with authorized assistance; preserve recovery data; do not delete swap files blindly |
| Editor exit but file unchanged | Discarded buffer, wrong target or failed write | Inspect path, contents and error evidence; recover from own known copy |
| Terminal display garbled | Terminal mismatch or state issue | First identify the foreground editor and preserve unsaved changes; use lesson 29 recovery only at a confirmed shell |
| No TTY / narrow display | Noninteractive environment or limited terminal size | Use authorized interactive terminal, resize if appropriate, or document pending live practice |

If the editor is active, avoid typing shell commands into its buffer. In particular, Ctrl+C is not a universal editor exit or safe process termination. If a terminal becomes unusable, open a separate authorized terminal for read-only diagnosis. Do not reset terminal settings underneath an active editor, close a session containing unsaved work without assessing the loss, or kill unrelated processes. A new terminal does not automatically recover a lost buffer. Use the previous lesson's decision tree when the shell prompt has actually returned.

### 8.1 Security, recovery and compatibility

- Use an admitted non-root account and known files. Never open passwords, API keys, actual `.bashrc`, `/etc` files or customer data for practice. Swap, undo, backup files, registers, terminal logs and scrollback can preserve text. `clear` does not securely erase these.
- A copy is a useful rollback point for this private lab; do not mistake a symlink or hard link for an independent backup. Do not assume Vim or Nano has enabled persistent backups. Recovery files are not guaranteed; protect and verify them, not automatically delete them.
- For an approved future real edit, use the organization's change procedure, ownership/permission checks, tested backups, reviewed diff and application-specific validation. Do not source an unfamiliar config file to test it.
- Nano and Vim installations, builds, `TERM`, locale, terminal keyboard mappings and editor configurations vary. Native Linux, VM and WSL can provide ordinary PTYs, but WSL Windows-mounted paths may differ in semantics. Containers may lack a TTY, terminfo or editors. Use the Linux home in the authorized environment; no host changes.
- A terminal editor can be convenient for a tiny change, but is not an automated, reproducible deployment method. For repeated changes prefer a versioned, validated process in later engineering stages. Do not edit huge datasets or binary files in this lesson.

## 9. Editor choice and engineering applications

| Consideration | Nano | Vim |
|---|---|---|
| First-time use | Simple direct typing and visible shortcuts | Requires understanding modes |
| Repeated precise edits | Adequate for small changes | Composable navigation and editing can be efficient after practice |
| Availability | Distribution-dependent | Vim or a different vi implementation may be present; verify |
| Configuration | Optional customization | Powerful customization, also introduces dependency and trust concerns |
| Cost and resources | Local, no license or cloud expense for GNU Nano | Local, no paid compute required for Vim |

Choose based on availability, task and confidence, not prestige. For a one-line lab note Nano may reduce error risk for a beginner; Vim is valuable when a known Vim environment is available and you are comfortable with modes. Neither editor guarantees safe changes, syntax correctness, concurrency control or reproducibility.

| Engineering discipline | Application at this lesson's level |
|---|---|
| Software/backend/full-stack engineering | Prepare a README, inspect and edit a small script or sample configuration |
| Data engineering | Correct a synthetic dataset manifest without changing raw data |
| DevOps/SRE/platform/cloud | Make a reviewed change to a disposable config copy; distinguish editing from applying it |
| ML/MLOps and AI infrastructure | Record experiment settings, run notes and small launch-script changes without touching training data |
| GenAI and agentic engineering | Review generated shell-script text and keep secrets out of files and histories |
| Distributed systems and solution delivery | Document a bounded procedure and reproduce intended changes before wider rollout |

These are future applications, not requirements to access a production cluster or know advanced ML. Use the same small-file, evidence-first method across domains.

## 10. Independent activities (attempt before requesting solutions)

Use fresh synthetic output names, not the guided files. Work without a step-by-step key sequence. Local help is allowed. No complete answer key is supplied here.

| Task | Acceptance evidence |
|---|---|
| I1 — Nano create/edit | Create a two-line note, change one word, search for a known term, undo/redo a change, save and inspect both lines. Record the actual keys used. |
| I2 — Vim create/edit | Create a three-line file, navigate to the middle line, remove it, undo then redo, save. Verify the final two lines and explain the modes used. |
| I3 — Discard challenge | For each available editor, change a saved synthetic file, discard the unsaved change and prove saved bytes did not change. |
| I4 — Config copy | Copy a new inert fixture, alter exactly one value, verify original and copy separately. Explain why live configuration was not touched. |
| I5 — Diagnosis | On paper, distinguish a wrong path, permission failure, unsaved buffer and terminal-display issue. For each, choose the smallest authorized intervention. Do not deliberately damage terminal state. |
| I6 — Documentation | Find editor help for one unfamiliar navigation command and explain how its behavior depends on mode or context. |

If an editor is unavailable, study its documented key model and perform a paper state trace, but leave that live activity pending. Do not label a paper exercise an execution test. Repeat with different text and filenames; the objective is command selection and independent verification, not memorizing the exact fixture.

### Reasoning questions

1. Why does a new file path not necessarily exist immediately after opening it in an editor?
2. What changes when Vim transitions from Normal to Insert mode? What does `dd` mean in each?
3. If the editor returned status zero, what additional evidence proves the change was saved?
4. Why can `:q!` preserve an earlier saved version but not undo a previous successful write?
5. What is the difference between soft wrapping and inserting newline characters?
6. Why is a swap warning not authorization to delete the swap file?
7. Why is a private lab directory not a security sandbox? Why should configuration plugins be treated as executable dependencies?
8. When would an editor be inappropriate compared with a tested automated change mechanism?

## 11. Evidence, cleanup and mastery gate

### 11.1 Record actual evidence

For each task, keep a sanitized record containing the editor/version, environment type, authorized fixture name, expected before/after content, observed before/after content, whether a save or discard was intended, immediate exit status if available, verification result, discrepancy and correction. Label documented behavior, illustrative outputs, observed learner results and pending tasks separately. Do not capture personal history, usernames, home paths or secrets. Use only short synthetic evidence. A screen capture is optional and never replaces file-content verification.

### 11.2 Cleanup and rollback

Close owned editor sessions normally after explicitly saving or discarding intended changes. Confirm the shell returned; if necessary inspect `jobs -l` in that dedicated shell and verify no owned editor remains suspended. Do not terminate unknown jobs. Inspect `ls -la -- input output logs` in the verified lab. Keep a sanitized evidence copy where authorized, or remove only explicitly identified synthetic files when finished. For example, after confirming `output/vim-note.txt` is your own disposable regular file and evidence is retained, `rm -- output/vim-note.txt` removes that name; repeat manually for each known generated file if cleanup is desired. Use `rmdir` only on verified empty directories. No recursive deletion, wildcard removal or deletion of unknown recovery artifacts. If any unexplained file remains, preserve and investigate it or use the admitted disposable VM's authorized rollback procedure. Do not remove the original source curriculum files.

### 11.3 Mastery criteria

The following lesson-level checklist operationalizes the roadmap; it is not a new module-wide numerical pass threshold. Mark each as demonstrated, pending, or requires remediation:

- [ ] Explain terminal, shell, editor, buffer, saved file and the role of modes without notes.
- [ ] Independently create, edit, search, undo and save a known synthetic file in Nano (live evidence).
- [ ] Independently create, edit, search, undo and save a known synthetic file in Vim (live evidence).
- [ ] Intentionally discard an unsaved draft in each installed editor and verify the last saved content.
- [ ] Perform the config-copy exercise without modifying the source.
- [ ] Verify actual file content and distinguish normal exit from successful persistence.
- [ ] Diagnose a wrong mode, refused quit and unsafe target without force or privilege escalation.
- [ ] Use local help and explain version-dependent shortcuts.
- [ ] Leave no unaccounted-for active lab sessions or unrelated filesystem changes.

A missing editor or insufficient evidence remains pending. Resolve gaps using the relevant guided activity, then repeat on a fresh fixture without instructions. Reading the lesson does not demonstrate practical mastery. Do not confuse file-generation progress with your learning progress.

## 12. Curriculum handoff

This is the last theoretical lesson in SC06. Reuse the editing, terminal inspection and session skills in [Lab 05](../Labs/05-persistent-terminal-session-and-background-job-lab.md). Lab 05 integrates job control, terminal sessions, a small edited note and terminal recovery; it is not replaced by this lesson. After completing the prerequisites and addressing the lesson-level readiness gaps, proceed in the original scheduled sequence to [30 — Bash scripts, shebang, execution and arguments](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md). Later lessons teach control flow, reliable scripting and security. Advanced Linux administration, text processing, remote access and performance troubleshooting remain assigned to their separate modules.
