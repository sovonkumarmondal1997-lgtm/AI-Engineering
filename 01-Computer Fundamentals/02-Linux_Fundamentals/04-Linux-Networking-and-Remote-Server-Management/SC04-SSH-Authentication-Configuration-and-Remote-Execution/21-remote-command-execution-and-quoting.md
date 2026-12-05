# Remote command execution and quoting

**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC04-SSH-Authentication-Configuration-and-Remote-Execution/`  
**File:** `21-remote-command-execution-and-quoting.md`  
**Suggested study:** 3–5 hours, followed by authorized private-VM verification. Progress by mastery, not by elapsed study time.

## 1. Purpose, prerequisites and outcomes

SSH is not just a way to open a terminal on another computer. A client can request that a server execute a particular command and return its output. This is useful when an engineer needs to identify the account running a workload, check the size of a dataset, inspect a known service or collect a small reproducible result without interacting with a full terminal. Remote execution adds a second interpretation boundary: the command you type passes through your local shell before a different shell on the server interprets it. A command which works locally can have a different meaning remotely. A mistake in quoting may merely split one argument into two, or it may cause unintended commands to run.

Reuse Module 01 shell quoting, argument arrays, expansion, redirection, pipelines, status capture, here-documents and Bash scripting. Reuse Module 02 permissions, ownership, private files and least privilege; Module 03 text and structured-data validation. Complete Lessons 17–20 first: independently verify the server host key, prepare a dedicated identity, inspect a reviewed static SSH client configuration and verify permitted access to the ordinary test account. Reuse the same known `lab-server` alias and private `lab-ssh.conf`. Do not recreate working access files. The next Lesson 27 develops layered SSH diagnosis; secure file transfer belongs to SC05, long-running work to Lesson 26 and service diagnosis to Lessons 34–35.

After this lesson you should be able to:

- Draw and explain the complete path from local command text to the remote process, including both shell interpretations.
- Predict variable, command-substitution, wildcard and quote behavior at each boundary; explain why local argv does not constitute a guaranteed remote argv.
- Construct fixed reviewed commands and transmit small literal values as data, not shell program text.
- Distinguish remote and local working directories, environment variables, standard streams, redirections, exit statuses and terminal allocation.
- Send a short fixed script through standard input without premature local expansion, and select another channel for arbitrary file content.
- Verify account, results, errors and actual completion; identify uncertainty following transport failure without unsafe retries.
- Design a small bounded read-only remote diagnostic workflow with independent verification, evidence and stop conditions.

**Scope:** ordinary accounts on explicitly authorized disposable Linux VMs on a private isolated network. No remote `sudo`, real credentials, arbitrary command service, daemon changes, broad host probing, public endpoints, destructive operations, production automation or paid resources. Local shell practice is available without SSH or any network. A successful local model is useful preparation, not completion of the live SSH mastery gate.

Study order: first predict examples on paper, then run the two-shell model; only after explaining its limitations and confirming prerequisites, perform the conditional VM exercises. Record a hypothesis before each test and compare the exact result. Complete independent tasks without looking at the guided implementation.

## 2. Mental model: two interpreters and a protected transport

A shell reads program text, interprets syntax and expansions, and launches a program with a list of arguments. This list is often called argv. For instance, the program invocation `printf '%s\n' 'two words'` contains a format argument and one data argument, even though the data contains a space. The quote delimiters are shell syntax and are removed before the program receives the argument. The quotes are not necessarily part of the data itself. This property is essential when understanding SSH.

OpenSSH's remote-command interface accepts a destination and optional command plus arguments. If additional arguments are supplied, the client joins them using spaces into command text before sending the command. This is fundamentally different from invoking a local process through an argv API. The SSH connection protocol carries an exec request with a command string. On a typical OpenSSH server, `sshd` executes the request through the user's configured shell using its `-c` option. Shell restrictions, a forced command, a subsystem or an account policy can change this behavior. The server need not execute exactly what the client requested. The client's shell need not be the same kind of shell as the server's shell.

```text
CLIENT HOST                                SERVER HOST
local shell                               sshd (verified server)
    | parse, expand, remove quotes             |
    v                                          | authenticate and authorize
ssh client argv                                |
    | command and arguments joined as text    |
    +========= protected SSH channel =========>+ exec request (command string)
                                               |
                                               v
                                          account's shell -c
                                               | second interpretation
                                               v
                                          authorized program / builtin
    <============== stdout / stderr ===========+
    <============== exit-status ===============+
```

Before the exec request, SSH typically establishes a network connection, negotiates algorithms and keys, verifies the host identity, authenticates the user and opens a session channel. Reuse Lesson 17 for the transport and trust decisions. The encrypted transport protects the command text in transit; it does not protect you from your own local or remote shell interpreting that text incorrectly. Host authentication answers whether the intended server is at the other end. User authentication answers who can access an account. Authorization limits what operations that account may perform. None of these checks automatically makes arbitrary shell text safe.

A session channel can carry standard input, output and error data, along with requests for a shell, command or terminal. SSH supports multiple logical channels over a connection, but this lesson requests only a bounded ordinary command session. The program's process context is on the server: server UID, groups, filesystem, environment, current directory and process limits. The local `ssh` process is merely the client, not the actual remote program. The local shell's variables and state do not automatically become the server's variables and state. A local `cd` does not change a remote working directory. A remote `cd` usually lasts only for that command session.

A crucial distinction is the boundary between code and data. Code specifies what to do. Data is a value processed by that code. A command template containing uncontrolled user text can convert data into executable code. The safest beginner pattern is to keep the command text fixed and move values through a separate, explicitly defined input channel. A remote shell is not an argument-preserving remote procedure call API.

## 3. Command syntax, admission and operating controls

General form: `ssh [options] destination [command [argument ...]]`. Specify client options before the destination. `ssh lab-server` normally requests a shell; `ssh lab-server 'id -un'` requests execution of a command instead of an interactive login shell. The alias resolves according to the reviewed configuration from Lesson 19, not necessarily DNS. The destination `lab-server` is a placeholder for the already provisioned and independently verified VM, never permission to contact a new host. If the account's configured shell or command restriction is incompatible with these exercises, stop. Do not change it to make an exercise pass.

| Option | What it does | Important boundary |
|---|---|---|
| `-F FILE` | Select an alternate client config | Review static file and trust sources before use; do not evaluate unknown `Match exec` or includes |
| `-p PORT` | Destination port | Use inventory, not guessed ports |
| `-T` | Disable pseudo-terminal allocation | Preferred for machine-readable output and distinct stderr |
| `-t` | Request a pseudo-terminal | Only when a task needs a terminal; may alter streams and signals |
| `-n` | Redirect SSH stdin from `/dev/null` | Incompatible with sending data or scripts over stdin |
| `-o BatchMode=yes` | Disable interactive prompting | Does not by itself establish public-key authentication or authorization |
| `-o ConnectTimeout=3` | Bound connection and initial SSH handshake/key exchange | Not an end-to-end command runtime limit |
| `-o ConnectionAttempts=1` | Limit SSH connection attempts | Not a remote workload retry policy |
| `-o ControlPath=none` | Disable connection sharing through a control socket | Useful for fresh-session verification |
| `-o StrictHostKeyChecking=yes` | Require known trusted host key (or accepted trust policy) | Do not weaken this to bypass an unexpected key change |
| `-o ForwardAgent=no` | Do not forward local agent | Local agent signing may still be used |
| `-o ClearAllForwardings=yes` | Clear configured forwarding requests | Not a grant of new privileges |

Classify a command before running it. `id -un`, `pwd -P`, `command -v printf` and fixed small `printf` operations are observational remote actions, but even a read-only remote command requires authorization, creates processes and can be logged. A command that writes files, installs packages, restarts services, kills processes or alters an account is state-changing. Those actions are outside the live exercises. A local redirection creates a local file, even when the remote command only observes state. Treat output collection as a data-handling operation.

Use existing approved VMs and their verified configuration; ordinary account, exact endpoint, host fingerprint, working access and local test identity. Confirm the account's POSIX-compatible command shell and approved executables from its console or administrator. Verify `ssh -V`, local Bash and GNU `timeout` are available. Review static configuration content before `ssh -G`; it can evaluate executable conditions. Check expected alias mapping, user, port, identity, trust files and lack of extra forwarding or remote commands. If there is a jump host in the configuration, confirm its separately verified identity; for this two-VM exercise use the direct test server. No external targets. Never disclose a private key, passphrase, agent socket, environment dump, production paths or full configuration in evidence.

The conditional VM section uses a small wrapper for a fixed set of read-only examples: one connection at a time, one attempt, three-second connection timeout and twelve-second outer local process limit plus one-second termination grace. It requires already-working noninteractive test authentication, for example a dedicated agent loaded with the approved test key from Lesson 18. If password or keyboard-interactive prompting is required, obtain a reviewed permitted workflow instead of disabling server policy. No installation is needed for the offline exercise. On a primary host, do not install or start `sshd` merely to complete a lesson. Consult your approved lab provider's package instructions if a VM is missing tools. No network call is needed for this local admission check.

**Activity 1 — availability and classification (local):**

```bash
for tool in bash sh python3 timeout ssh ssh-keygen; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s: available\n' "$tool"
    else
        printf '%s: unavailable\n' "$tool"
    fi
done
bash --version | head -n 1
```

Identify which tool is needed for which path. If `ssh` is absent, complete the model, study the conditional steps but do not attempt them. Record the missing prerequisite rather than inventing command output. If Python is absent, use the paper exercises and shell tracing with an instructor's supplied results; no advanced Python programming is required. Do not confuse availability with permission to use a remote endpoint.

## 4. Local versus remote expansion, quoting and escaping

Reuse the quoting mechanics from Module 01. Here, the difficulty is not a new quote syntax but the location and timing of interpretation. An outer single-quoted shell word normally preserves everything literally for the local shell (a single quote cannot itself appear inside that quoted word). A double-quoted word allows parameter expansion, command substitution and certain backslash escapes, while suppressing ordinary word splitting and pathname expansion of its expanded contents. An unquoted expansion may split and glob. After quote removal the remote shell sees the resulting command text and interprets any remaining syntax again.

Start with the original roadmap example: `ssh -F "$LAB_DIR/lab-ssh.conf" lab-server 'printf "%s\n" "$HOME"'`. `$LAB_DIR` is expanded locally and the quoted config path is one local argument. The outer single quotes around the program text are consumed by the local shell. The inner double quotes around `$HOME` and the format are preserved in the transmitted string. The server's shell expands its own HOME, and the quotes prevent splitting the resulting value. The local comparison is `printf '%s\n' "$HOME"`.

Assume the local home is `/home/client` and the server home is `/home/learner`. These paths are synthetic, not actual account inventories. The following table shows a conceptual shorthand `ssh lab-server` for a connection that has already been safely configured; use the full guarded wrapper in live practice. Examples explicitly marked wrong are for paper reasoning only.

| Text after destination | Received command text (illustrative) | Expected result |
|---|---|---|
| `'printf "%s\n" "$HOME"'` | `printf "%s\n" "$HOME"` | `/home/learner` |
| `"printf '%s\n' '$HOME'"` | `printf '%s\n' '/home/client'` | `/home/client` (illustrative pitfall, not general safe input) |
| `"printf '%s\n' \"\$HOME\""` | `printf '%s\n' "$HOME"` | `/home/learner` |
| `'printf "%s\n" "$(printf remote-marker)"'` | `printf "%s\n" "$(printf remote-marker)"` | `remote-marker` |
| `"printf '%s\n' '$(printf local-marker)'"` | `printf '%s\n' 'local-marker'` | `local-marker` (substitution already happened) |

The double-quoted local example has literal single-quote characters inside its outer double quotes; those characters do not protect `$HOME` from expansion by the local shell. If an expanded value contains quotes or other shell syntax, that resulting text may be unsafe for the second shell. Do not generalize the illustrative path example to arbitrary data. Escaping a dollar inside double quotes can defer expansion, but constructing complex nested quoting by hand is brittle. Prefer a fixed single-quoted command for constants, or a reviewed quoted here-document for a short script. Keep data separate.

Globs also have a location. If the local shell sees an unquoted `*.txt`, it may expand it to local filenames before the SSH program starts. If a fixed outer single-quoted command contains `*.txt`, the remote shell may expand it against the remote working directory. Unmatched globs and shell settings differ. Avoid remote globbing over unknown datasets; inspect a limited known directory or select fixed filenames. Even a pathname selected by local globbing can contain spaces or quotes when joined into command text. For a reviewed binary/file transfer, use the file-transfer protocols in the next subcategory, not a shell glob pretending to be a transport API.

Local substitutions execute before network access. A local `$(...)` may perform local actions even when SSH never connects. Remote substitutions occur only when the remote command is interpreted. Do not place an expensive, side-effecting or untrusted substitution in either place. Command substitution removes trailing newline characters from the captured output; it is not a byte-for-byte file transport. Use the offline model to compare known markers. When tracing expansions, write the local argv, then the joined command string, then the expected remote argv. Do not assume that the first set of quotes is still present after crossing the boundary.

## 5. Argument preservation: do not concatenate data into commands

A local program receives an argument vector. The following conceptual example compares local and remote semantics (no command needs to be executed yet):

```text
Local invocation: printf '<%s>\n' 'two words'
Local argv: [printf, <%s>\n, two words]
Output: <two words>

Conceptual SSH command arguments: [printf '<%s>\n', two words]
Joined command string: printf '<%s>\n' two words
Remote argv: [printf, <%s>\n, two, words]
Output: <two>
        <words>
```

The remote shell sees two words instead of one because the local quote delimiters have disappeared. This is the argument-preservation trap. Quoting a local variable as `"$value"` is necessary for preserving it as one local argument, but not sufficient for keeping it one remote argument. A shell array provides local boundary protection, not a remote argv protocol. Python `subprocess.run([...], shell=False)` likewise avoids a local shell but cannot change how the SSH client encodes a remote command. A fixed remote command can contain quotes that are intended for the remote shell; this works for reviewed constant values, not uncontrolled interpolation.

**Never execute the following anti-pattern:** `ssh lab-server "printf '%s\\n' '$value'"`. It assumes the value cannot contain a single quote and syntax meaningful to a remote shell. If this assumption fails, code and data are mixed. Also avoid `eval`, concatenating a command from a filename, taking command fragments from issue comments or agent output, and expanding arbitrary values as options. A command string constructed through an allowlist of known fixed operations is different from treating an arbitrary string as a command. If there are two approved operations, explicitly choose one of two fixed reviewed commands. Unknown requests must be rejected. A syntactically valid command can still be unauthorized.

For this lesson's one-line input protocol use a fixed program and a separately bounded synthetic value on stdin. The remote code is `IFS= read -r line || exit 2; printf "%s\n" "$line"`. The local `printf '%s\n' "$value"` uses a constant format rather than treating the value as a format string. `IFS=` avoids trimming leading/trailing field whitespace in this read; `-r` preserves backslashes; `|| exit 2` refuses missing/unterminated input for this protocol. Quoting `"$line"` prevents splitting and pathname expansion. The shell does not automatically reinterpret a semicolon or dollar sign that appears in a properly quoted expanded variable as shell code. That statement ceases to be useful if you feed the result to `eval` or another shell interpreter. Never do so.

This is a deliberately limited protocol for one short newline-terminated text value. Empty lines are valid only if the receiver permits them. Additional lines are not read by this single-read receiver; do not claim it rejects extra records. NUL bytes and arbitrary binary data are not valid shell-variable payloads. A receiver reading data from an untrusted or unbounded producer needs a byte limit, a schema and a framing policy before accepting it; `read` alone is not a robust length limit. Here the sender creates a small fixed value and sends at most one line. Do not repurpose this echo exercise to feed unknown input to a privileged or general-purpose command runner.

For larger data, use a reviewed length-bounded structured parser (e.g. JSON with explicit schema from Module 03), or SFTP for files. A trusted parser can still have vulnerabilities and dangerous options. Treat fields as values, not executable commands. If a field represents a path, independently restrict it to the authorized directory; shell quoting does not enforce path authorization. For data beginning with `-`, use a fixed format for `printf`, or a tool-specific `--` operand separator when supported. Do not assume every command accepts `--` or that option safety alone ensures remote safety.

## 6. Standard streams and redirection across the boundary

The client has its own stdin (descriptor 0), stdout (1) and stderr (2). In a non-PTY command session the server program's stdin is carried from the client through the channel; ordinary output and extended data (commonly stderr) are returned to the client. SSH itself can also write diagnostics to local stderr. Thus the local stderr file can contain both SSH client diagnostics and remote command diagnostics; it is not an authenticated classification of every error's origin. Shell startup messages or wrappers can contaminate a supposedly machine-readable stdout. Verify the complete output against a contract, not just a successful status or a substring.

```text
LOCAL SHELL                     SSH CHANNEL               REMOTE PROGRAM
fixed data -> local stdin -----> channel data ----------> fd 0 (stdin)
local capture <---------------- channel data <----------- fd 1 (stdout)
local diagnostic capture <----- extended data <---------- fd 2 (stderr)
                  ssh client diagnostics also on local stderr
```

The local shell interprets pipe and redirection operators outside the remote quoted command. The remote shell interprets operators that survive inside the transmitted text. This is as important as quoting variables. For example `ssh lab-server 'printf "%s\n" ok' > local.txt` directs SSH output to a local file. `ssh lab-server 'printf "%s\n" ok > remote.txt'` requests a remote write, subject to the server account's permissions. The latter is intentionally not executed in the live lab. A filename can refer to two completely different files on two machines. Redirections can create or truncate a file before a command starts, so failure to connect does not protect a valuable local destination from being truncated. Use a new private filename, no-clobber policy, and do not publish a result before validation. For remote writes outside this lesson, use a separate authorized staging and recovery plan.

| Construct (conceptual) | Interpreter | Result |
|---|---|---|
| `ssh lab-server 'printf "%s\n" ok' > new.txt` | Local | Creates/truncates local destination |
| `ssh lab-server 'printf "%s\n" ok > new.txt'` | Remote | Requests remote write |
| `ssh lab-server 'producer' | consumer` | Local pipeline | Consumer runs locally |
| `ssh lab-server 'producer | consumer'` | Remote pipeline | Both programs run remotely |
| `ssh lab-server 'cmd' 2> diagnostic.txt` | Local | Local and remote diagnostics may share the file |
| `ssh lab-server 'cmd 2>&1'` | Remote | Remote stderr redirected to remote stdout |

These names are conceptual, not commands to run. `-n` prevents reading client stdin, useful for fixed read-only commands in scripts where SSH might otherwise consume loop input. Use `</dev/null` equivalently in the live examples that send no data. Never combine `-n` with the stdin echo or script examples. For protocols that need all data, ensure EOF is handled correctly. Sending a file or script as stdin consumes that channel; if the script also expects additional input on stdin, you must define an unambiguous separate protocol or use a reviewed file transfer. Avoid relying on a script read from stdin to consume unrelated following data.

## 7. Environment, directories and pseudo-terminals

An SSH command normally runs in the server account context, often beginning in its home directory after server session setup, but forced commands, chroot, shell startup or service policy may alter the context. An interactive login, an interactive non-login shell and a noninteractive command shell can source different startup files. Bash may process startup files specially for noninteractive remote invocation; do not rely on the absence or presence of any single initialization file without checking actual shell behavior. The same account may see different PATH, locale, aliases, functions, virtual environment, shell options and umask depending on the session. Your local `export PATH=...` does not ensure the server receives it. SSH environment forwarding via `SendEnv`, `SetEnv` and server acceptance (`AcceptEnv`) depends on configuration; the server also initializes session variables. TERM can be passed with a PTY. Do not use environment forwarding as a casual credential channel.

When diagnosing an authorized command, observe a few nonsecret values: `id -un`, `pwd -P`, `command -v printf` and, privately, the specific PATH relevant to the approved command. Avoid `env`, `set`, `printenv` with no restriction and `set -x` in credential-bearing contexts. A startup file could print secrets or escape sequences; never post raw logs. Use an independently confirmed absolute command path where appropriate, or set a minimal approved PATH within the fixed script after checking installed utilities. A local executable path has no necessary meaning on the server. An alias defined in an interactive shell may not exist in a noninteractive remote session. A remote `cd` in one invocation does not persist into the next one. If an operation needs a specific approved directory, use a single fixed command such as `cd "$HOME" && pwd -P` (ordinary account and reviewed HOME); stop if `cd` fails. Avoid `cd DIR; cmd`, which may run the command from an unintended directory when changing directory fails.

Pseudo-terminals (PTYs) provide terminal-like behavior to programs that expect a terminal device. A PTY is not equivalent to a pair of transparent byte pipes. With terminal allocation, stdout and stderr can become merged in the terminal output, input can be echoed or transformed by terminal line discipline, programs may switch to interactive behavior, and terminal signals can be delivered differently. For exact structured output, binary streams or unattended commands, prefer `-T`. Without a PTY, a program requiring a terminal may fail; use `-t` only for an approved interactive requirement. Forcing multiple `-t` options can request a PTY even without a local terminal; this is not necessary in this lesson. A PTY is not a guarantee of durable process execution, and absence of a PTY is not a guarantee that a process ends when the SSH connection is closed. Persistent sessions and job recovery belong to Lesson 26.

Check `test -t 0`, `test -t 1`, or program-specific output mode to understand whether a descriptor refers to a terminal. A simple yes/no observation is not proof of a working interactive environment. If output differs between manual and automation runs, compare terminal flags, account, command path, startup files and specific relevant environment values. Do not fix the symptom by granting privilege or changing security policy. Do not launch a real interactive editor, shell or long-running program merely to test whether PTY allocation works.

## 8. Activity 2 — controlled local two-shell model

The supplied program below creates two private synthetic directories on the same machine, starts a clean local Bash, joins its arguments with spaces in a fixed helper, and starts a separate POSIX-style `/bin/sh` with a minimal environment and different working directory. It verifies actual shell behavior, not SSH packet exchange, remote account policy, shell startup behavior, network failure or remote process cancellation. The two directories are not a security sandbox; only the reviewed constant command strings in this program are admitted. Do not extend the helper into a service that evaluates caller-provided commands. No actual SSH config, keys, user home files or network access are needed.

Save the complete following block as `quote-model.py` in a newly created private lab directory from the module setup. Inspect the code before running it. The program needs only Python's standard library, Bash, POSIX sh, GNU timeout, cat and sleep. It uses a fresh temporary workspace and removes only its owned temporary files. Each subprocess has a four-second Python deadline; the whole model is also bounded by the outer deadline. All output is small, synthetic and selected. Running it on an ordinary account is enough; no elevated privileges. If a dependency is missing, skip the model and retain the result as pending. Do not use an existing real path as the model directory.

```python
"""Two local shells; no SSH, network access, or actual remote execution."""
import os
from pathlib import Path
import subprocess
import tempfile

checks = 0

def check(label, condition):
    global checks
    if not condition:
        raise AssertionError(label)
    checks += 1
    print('PASS:', label)

# Only fixed, reviewed code is passed to this function. Never expose it as
# a remote-command service or accept command text from a user or file.
PRELUDE = r'''
model() (
    IFS=' '
    cd "$MODEL_REMOTE" || exit 2
    env -i PATH=/usr/bin:/bin HOME="$MODEL_REMOTE" LC_ALL=C \
        /bin/sh -c "$*"
)
'''

with tempfile.TemporaryDirectory(prefix='quote-model-') as temp:
    root = Path(temp)
    local = root / 'local'
    remote = root / 'remote'
    local.mkdir(mode=0o700)
    remote.mkdir(mode=0o700)
    (local / 'local.txt').write_text('local\n', encoding='ascii')
    (remote / 'remote.txt').write_text('remote\n', encoding='ascii')
    env = {'PATH': '/local-model/bin:/usr/bin:/bin', 'LC_ALL': 'C',
           'HOME': str(local), 'MODEL_REMOTE': str(remote),
           'LOCAL_ONLY': 'local-marker'}

    def run(code, data=b''):
        return subprocess.run(
            ['/bin/bash', '--noprofile', '--norc', '-c', PRELUDE + code],
            cwd=local, env=env, input=data, capture_output=True,
            timeout=4, check=False)

    def output(label, code, expected, data=b''):
        result = run(code, data)
        check(label, (result.returncode, result.stdout, result.stderr)
              == (0, expected, b''))

    output('local HOME', r'''printf '%s\n' "$HOME"''',
           (str(local) + '\n').encode())
    output('remote HOME with single-quoted command',
           r'''model 'printf "%s\n" "$HOME"' ''',
           (str(remote) + '\n').encode())
    # Safe here: synthetic mkdtemp path has no shell metacharacters.
    output('local expansion in double-quoted command',
           r'''model "printf '%s\n' '$HOME'"''',
           (str(local) + '\n').encode())
    output('escaped dollar defers expansion',
           r'''model "printf '%s\n' \"\$HOME\""''',
           (str(remote) + '\n').encode())
    output('local command substitution',
           r'''model "printf '%s\n' '$(printf local-marker)'"''',
           b'local-marker\n')
    output('remote command substitution',
           r'''model 'printf "%s\n" "$(printf remote-marker)"' ''',
           b'remote-marker\n')
    output('local argv preserves quoted spaces',
           r'''printf '<%s>\n' 'two words' ''', b'<two words>\n')
    output('joined command loses argv boundary',
           r'''model "printf '<%s>\\n'" 'two words' ''',
           b'<two>\n<words>\n')
    output('fixed remote quoting preserves one argument',
           r'''model 'printf "<%s>\n" "two words"' ''', b'<two words>\n')
    output('unquoted glob expands locally',
           r'''model "printf '%s\\n'" *.txt''', b'local.txt\n')
    output('quoted remote glob expands in remote model cwd',
           r'''model 'printf "%s\n" *.txt' ''', b'remote.txt\n')
    output('local cwd preserved across remote-model cd',
           r'''model 'pwd -P'; pwd -P''',
           (str(remote) + '\n' + str(local) + '\n').encode())
    output('independent PATH and environment',
           r'''model 'printf "%s|%s\n" "$PATH" "${LOCAL_ONLY-unset}"' ''',
           b'/usr/bin:/bin|unset\n')
    payload = b'  value with spaces; literal \\ $HOME %s * "quote"  \n'
    output('literal input survives read and printf',
           r'''model 'IFS= read -r line || exit 2; printf "%s\n" "$line"' ''',
           payload, payload)
    result = run(r'''model 'IFS= read -r line || exit 2; printf "%s\n" "$line"' ''',
                 b'no-final-newline')
    check('unterminated line rejected', result.returncode == 2
          and result.stdout == b'')
    output('binary data uses a byte stream, not read',
           r'''model 'cat' ''', b'A\x00B\xff\n', b'A\x00B\xff\n')
    result = run(r'''model 'printf "out\n"; printf "err\n" >&2; exit 7' ''')
    check('separate stdout stderr and status 7',
          (result.returncode, result.stdout, result.stderr) == (7,b'out\n',b'err\n'))
    check('remote-model command can return 255', run("model 'exit 255'").returncode == 255)
    output('immediate status capture', r'''model 'exit 7'; rc=$?; printf '%s\n' "$rc"''', b'7\n')
    check('last successful command masks earlier failure',
          run("model 'false; true'").returncode == 0)
    check('AND-list preserves failure', run("model 'false && true'").returncode == 1)
    check('local pipeline masks status without pipefail',
          run("model 'exit 7' | cat").returncode == 0)
    check('local pipefail exposes status 7',
          run("set -o pipefail; model 'exit 7' | cat").returncode == 7)
    output('capture pipeline component statuses immediately',
           r'''model 'exit 7' | cat; statuses=("${PIPESTATUS[@]}"); printf '%s\n' "${statuses[@]}"''',
           b'7\n0\n')
    output('quoted here-document expands HOME in receiving shell',
           '''model '/bin/sh -s' <<'SCRIPT'\nprintf '%s\\n' "$HOME"\nSCRIPT\n''',
           (str(remote) + '\n').encode())
    output('unquoted here-document expands HOME in local shell',
           '''model '/bin/sh -s' <<SCRIPT\nprintf '%s\\n' "$HOME"\nSCRIPT\n''',
           (str(local) + '\n').encode())
    result = run(r'''model 'printf "%s\n" remote-data' > local-result''')
    check('outside redirection creates local file', result.returncode == 0
          and (local/'local-result').read_bytes() == b'remote-data\n'
          and not (remote/'local-result').exists())
    result = run(r'''model 'printf "%s\n" remote-data > remote-result' ''')
    check('inside redirection creates remote-model file', result.returncode == 0
          and (remote/'remote-result').read_bytes() == b'remote-data\n'
          and not (local/'remote-result').exists())
    output('pipe input is not a terminal', r'''model 'if test -t 0; then printf "tty\n"; else printf "no-tty\n"; fi' ''', b'no-tty\n')
    check('local timeout wrapper expires on own sleep',
          run('timeout -k 1s 0.2s sleep 2').returncode == 124)
    check('ordinary process can also return 124',
          run("timeout -k 1s 2s /bin/sh -c 'exit 124'").returncode == 124)
    check('all files are in private workspace',
          root.stat().st_mode & 0o777 == 0o700
          and sorted(p.name for p in local.iterdir()) == ['local-result','local.txt']
          and sorted(p.name for p in remote.iterdir()) == ['remote-result','remote.txt'])
check('owned workspace removed', not root.exists())
print(f'{checks} checks passed; local shell model only')
```

Run only the exact saved program from the private directory:

```bash
timeout -k 1s 20s python3 quote-model.py
```

Expected final line on a compatible environment: `33 checks passed; local shell model only`. An assertion failure or timeout is not a success. Read its label; check the available utilities, file context and shell behavior. Do not remove assertions to obtain a passing result. The runtime can vary. The model deliberately shows that the exact same status 124 can arise from a managed process returning 124 or from the local wrapper reaching a time limit. It does not infer what a remote process does after disconnection. Inspect the payloads and predict why the local versus remote path, glob and substitution tests differ. In the literal-input test, explain why the semicolon, percent sign and backslash survive without being executed. Then compare the fixed remote quoting test with the joined-argument failure. Record one exact successful output and one failure that is expected by design. The cleanup assertion confirms removal of the model-owned temporary workspace only.

## 9. Activities 3 and 4 — prepare the live exercise and compare expansions (conditional)

Proceed only after an approved isolated client/server VM pair exists, the direct alias is configured, server host key independently verified, normal authentication established with an ordinary lab user, and a dedicated identity available without interactive prompting. Confirm the account shell is POSIX-compatible, the home and command paths are the expected ones, and you have a known-good session or independent console. This is not a provisioning exercise; do not change authorized keys, config or permissions to pass. Never test an unfamiliar endpoint. If OpenSSH, the verified server, or trusted config is missing, stop here and label all live evidence pending.

In a dedicated Bash shell on the client, with `LAB_DIR` from the approved private workspace and its reviewed static config, define this narrow helper. It is for the fixed examples below only, not for arbitrary user input. Exit the dedicated shell if a guard fails. Review actual local manual support before the first connection.

```bash
: "${LAB_DIR:?Use the existing approved private laboratory directory}"
[[ -d "$LAB_DIR" && -O "$LAB_DIR" && ! -L "$LAB_DIR" && -f "$LAB_DIR/lab-ssh.conf" && -O "$LAB_DIR/lab-ssh.conf" && ! -L "$LAB_DIR/lab-ssh.conf" ]] || exit 2
[[ $(stat -c '%a' -- "$LAB_DIR") == 700 && $(stat -c '%a' -- "$LAB_DIR/lab-ssh.conf") == 600 ]] || exit 2
command -v ssh >/dev/null && command -v timeout >/dev/null || exit 2
# Precondition: static, trusted, manually reviewed config; expected direct alias,
# independently verified host and working intended identity.
run_lab() {
    timeout -k 1s 12s ssh -F "$LAB_DIR/lab-ssh.conf" -T \
        -o StrictHostKeyChecking=yes -o BatchMode=yes \
        -o ForwardAgent=no -o ClearAllForwardings=yes \
        -o PermitLocalCommand=no -o ControlPath=none \
        -o ConnectTimeout=3 -o ConnectionAttempts=1 \
        lab-server "$@"
}
```

The helper does not make arbitrary arguments safe: `"$@"` preserves local boundaries only, and SSH still constructs remote command text. The config must have no unreviewed `ProxyCommand`, `ProxyJump`, `Match exec`, `Include`, `RemoteCommand`, or other hidden execution; trust source and actual permissions must have been independently established in earlier lessons. These guards check only basic local path conditions, not authorization or full security. Do not modify your normal SSH config. Keep the recovery console. For actual verification, the original roadmap's conceptual command is `ssh -F "$LAB_DIR/lab-ssh.conf" lab-server 'printf "%s\n" "$HOME"'`; use the bounded wrapper below rather than repeating an unbounded command.

```bash
printf 'local HOME: %s\n' "$HOME"
if run_lab 'printf "%s\n" "$HOME"' </dev/null; then
    printf '%s\n' 'remote HOME command completed'
else
    rc=$?
    printf 'stop: status %s\n' "$rc" >&2
    exit "$rc"
fi
```

Expected: local HOME and server HOME are printed. They may have the same text on two separate machines; equal names do not establish locality. Compare actual values privately against the independent VM console. Do not share real user or directory identifiers. Explain which shell expanded `$LAB_DIR` and which expanded `$HOME`. Use the offline model to compare the double-quote pitfall; do not interpolate unknown local paths into remote program text. If the command returns unexpected output, verify identity and startup behavior before any further command. Never weaken host verification or repeat a failed authentication automatically.

Activity 4 also includes a bounded context check. Compare account, current directory and command discovery to the approved console baseline. These values may reveal identifying data; record only match/mismatch in submitted evidence. Use the expected account from the authorized inventory, not from the response itself. 

```bash
if run_lab 'id -un && pwd -P && command -v printf' </dev/null; then
    printf '%s\n' 'compare all three lines with the approved console baseline'
else
    rc=$?
    printf 'context check failed: %s\n' "$rc" >&2
    exit "$rc"
fi
```

Do not infer the account solely from the alias. If an account shell has a restricted command policy or an unexpected PATH, stop, inspect the policy with the administrator and avoid attempts to bypass it. A context check returning 0 still needs independent value comparison.

## 10. Activity 5 — transmit literal input and a fixed script (conditional)

This is the central remote-data exercise. The source example uses the fixed value `value with spaces; literal`, which is a single line. The semicolon is data, not a separator in a remotely interpreted command. The source receiver is `IFS= read -r line; printf "%s\n" "$line"`; the guarded variant below additionally refuses an incomplete first line and records both pipeline component statuses. Use one known nonsecret line no longer than 128 ASCII bytes including its newline. Do not replace it with arbitrary external content. No real files or secrets are transferred.

```bash
value='value with spaces; literal'
# In Bash, capture PIPESTATUS immediately, even when a component fails.
# Run in the dedicated exercise shell; avoid inherited errexit behavior.
if printf '%s\n' "$value" | run_lab 'IFS= read -r line || exit 2; printf "%s\n" "$line"'; then
    statuses=("${PIPESTATUS[@]}")
else
    statuses=("${PIPESTATUS[@]}")
fi
printf 'sender=%s receiver=%s\n' "${statuses[0]}" "${statuses[1]}"
[[ ${statuses[0]} == 0 && ${statuses[1]} == 0 ]] || exit 2
```

Expected output: `value with spaces; literal` followed by `sender=0 receiver=0`. Compare the actual line and both statuses. Sender success establishes writing to its local stream, not independent server receipt. Receiver success alone is also insufficient without the literal output. Note that this is Bash's `PIPESTATUS`, not a POSIX sh variable; the remote program is POSIX-compatible. Reuse the offline model for extra spaces, backslashes and missing-newline negatives. Do not send malicious executable text as an experiment. Practice safe handling of metacharacters as synthetic data only.

A fixed script of several lines can be sent to a known interpreter via stdin. A single-quoted here-document delimiter prevents local parameter, command and arithmetic expansions in the document; the remote script interpreter expands variables when it runs the received program. Without the quoted delimiter, the local shell would expand the here-document first. This is independent of quoting the SSH destination or command. The script is trusted code that you have reviewed; stdin being a separate channel does not make executable script text from an unknown source safe. Never pipe downloaded or AI-generated code directly to an SSH interpreter. Do not use `sh -s` to treat arbitrary application data as shell commands.

```bash
if run_lab '/bin/sh -s' <<'LAB_SCRIPT'
set -eu
printf 'account='; id -un
printf 'cwd='; pwd -P
printf 'home=%s\n' "$HOME"
printf '%s\n' 'lab-script-complete'
LAB_SCRIPT
then
    printf '%s\n' 'compare script output and completion marker with baseline'
else
    rc=$?
    printf 'script failed: %s\n' "$rc" >&2
    exit "$rc"
fi
```

Confirm `/bin/sh` exists and is authorized on the target. `set -eu` is only an aid: errexit has exceptions for conditionals and pipelines, and unset-variable errors are not application validation. The script consists of small read-only operations and explicit expected markers. The marker alone is not a success proof if earlier outputs are wrong. A fixed `&&` chain or explicit `if` checks are often clearer when you need each operation to succeed. If the script needs positional arguments, remember that SSH joins remote command text; the safest beginner procedure is to keep the script fixed and carry variable data using a defined input protocol or transferred verified data file, rather than concatenate data into `sh -c` or `sh -s` arguments. File transfer belongs to SC05.

## 11. Activities 6–8 — exit status, stream evidence and terminal awareness

An ordinary remote program reports its status to its parent. The server can return an SSH exit-status channel request. OpenSSH generally exits with the remote command's status or 255 on an SSH error. That means a remote command can legitimately return 255 as well; the number alone does not classify the cause. Signal termination, missing status and wrapper behavior require further evidence. A remote program may return 0 while producing invalid data, as learned with curl. Independent output validation is mandatory. Immediately save the exit status before `printf`, `echo`, another test or any other command overwrites `$?`. In Bash, a pipeline normally has its last command's status unless `pipefail` is enabled; then the rightmost failed component status is returned. Capturing `PIPESTATUS` immediately gives each component's status, but the components may also include timeout or SSH client error results. It does not prove remote side effects.

Activity 6 follows the original `exit 7` workflow with an explicit guard for nonzero status. Run once in the approved lab; no actual failure of infrastructure is intended.

```bash
if run_lab 'exit 7' </dev/null; then
    rc=0
else
    rc=$?
fi
printf '%s\n' "$rc"
[[ "$rc" == 7 ]] || { printf '%s\n' 'unexpected result; investigate' >&2; exit 2; }
```

Expected: `7`. This is remote command status propagation only if independent evidence confirms that the intended server executed the requested command and no wrapper intervened. If `255` occurs, stop and distinguish host trust, authentication, connection, session errors and an actual remote 255. Do not send repeated requests to induce failure. For 124, check the local deadline and logs; a process may deliberately return 124. GNU `timeout` normally reports 124 when the time expires without `--preserve-status`, but if the managed program itself returns that number it can be indistinguishable from the status alone. 137 may indicate SIGKILL (also a possible ordinary return code); do not assume a particular cause solely from the number. 126 and 127 often mean unable to execute or command not found in shell contexts, yet wrappers or applications may choose those codes too. Capture the diagnostic context rather than assigning a root cause automatically.

Activity 7 captures exact stdout, stderr and status separately using a new local private directory. This operation creates local files only; the remote command writes two tiny synthetic lines, not remote files. The local file size cap is a Bash-specific limit for this subshell and ordinary file writes, not a complete SSH traffic cap. Do not use it to justify arbitrary remote output. The wrapper's deadline applies in addition. If startup messages, client diagnostics or unexpected output appear, reject the contract and inspect privately. Keep the capture for authorized review only until the lesson is done.

```bash
(
    umask 077
    : "${LAB_DIR:?Use the approved private directory}"
    capture=$(mktemp -d "$LAB_DIR/quote-capture.XXXXXXXX") || exit 2
    [[ -d "$capture" && -O "$capture" && $(stat -c '%a' -- "$capture") == 700 ]] || exit 2
    # Bash file-size limit in 1024-byte blocks in normal Bash mode;
    # even a smaller implementation-specific cap is sufficient for this fixture.
    ulimit -f 64 || exit 2
    if run_lab 'printf "out\n"; printf "err\n" >&2; exit 7' </dev/null \
            > "$capture/stdout" 2> "$capture/stderr"; then
        rc=0
    else
        rc=$?
    fi
    printf 'out\n' > "$capture/expected-out"
    printf 'err\n' > "$capture/expected-err"
    if [[ "$rc" == 7 ]] && cmp -s "$capture/expected-out" "$capture/stdout" \
        && cmp -s "$capture/expected-err" "$capture/stderr"; then
        printf '%s\n' 'exact synthetic stream and status contract matched'
        rm -- "$capture/stdout" "$capture/stderr" "$capture/expected-out" "$capture/expected-err" && rmdir -- "$capture"
    else
        printf 'stop: inspect private capture %s; do not publish raw output\n' "$capture" >&2
        exit 2
    fi
)
```

The success branch verifies exact bytes, not a substring. Because SSH client diagnostics also go to stderr, an extra legitimate warning can cause this strict fixture to fail; that is an opportunity to diagnose rather than silently discard evidence. If a capture is retained, use the exact owned directory from the current run, privately inspect the known four files and remove only those after recording sanitized results. Never recursively delete an uncertain path. If an interrupted local capture creates incomplete files, do not publish them. The remote program contains no file mutation. With a real workload that produces side effects, local timeout or disconnection does not prove remote cancellation. A disconnected session might terminate a child or leave it running depending on process, signal, terminal and supervisor behavior. Stop, consult the independent console/approved logs or job record, and reconcile state before retrying.

Activity 8 verifies non-PTY behavior without requesting a real terminal, and contrasts this observation with the conceptual use of `-t`. Run only with the established wrapper.

```bash
if run_lab 'if test -t 0; then printf "tty\n"; else printf "no-tty\n"; fi' </dev/null; then
    printf '%s\n' 'compare expected no-tty observation'
else
    rc=$?
    printf 'stop: status %s\n' "$rc" >&2
    exit "$rc"
fi
```

Expected `no-tty` for an ordinary non-PTY session. The result confirms this descriptor's observation only. Explain why allocation of a terminal may change output processing and why it is inappropriate for this exact stream test. Live PTY comparison is not required for the foundation; a supervised optional interactive test would require a separate safe procedure. Exit the dedicated shell and its owned agent after completing the exercises as described in Lesson 18. Preserve the earlier verified server access and host-trust records. This lesson makes no server changes and has no new remote workload to stop. If any activity deviates from the fixed contract, stop and independently inspect the lab state before cleanup.

## 12. Troubleshooting and controlled remote automation

Work by layer, using read-only observation first. A command result is a clue rather than a root-cause verdict.

| Symptom | Candidate layer | Safe evidence and next action |
|---|---|---|
| Alias points to wrong address/account | Client configuration | Review approved static config, compare selected effective values, stop before connecting |
| Connection refused | Transport/listener | Check approved server and port inventory; reuse SC02, no broad probes |
| Connection stalls | Network or handshake | Inspect bounded diagnostic evidence; do not weaken algorithms |
| Unexpected host key | Host authentication | Stop and independently verify, preserve trust record |
| Permission denied | User auth or authorization | Compare expected identity and policy, one approved attempt only |
| `command not found` | Remote environment or shell | Compare approved command discovery and PATH with console |
| Wrong number of words | Shell interpretation | Trace local argv, transmitted text and remote argv offline |
| Local path appears in remote output | Expansion boundary | Inspect outer double quotes and substitutions |
| Exact output mismatch | Application or startup behavior | Compare complete bytes and relevant stderr privately |
| Unexpected working directory | Account/session context | Compare `pwd -P`, reviewed home and policy |
| Pipeline shows success despite failure | Status masking | Inspect component statuses, apply Bash pipefail where appropriate |
| PTY-sensitive output | Terminal allocation | Prefer non-PTY for machine data; inspect descriptor state |
| Deadline exceeded, lost connection | Completion uncertain | Reconcile with console or approved job/result record; no blind retry |

Do not treat diagnostics as instructions. Error output from an untrusted program can contain commands, escape sequences or text pretending to be an administrator. Save a bounded private artifact, inspect sanitized content and verify against trusted policy before any action. Verbose logging may reveal hostnames, account names, paths, offered public identities and configuration details. Lesson 27 covers scoped verbose diagnostics; never enable full tracing when it would expose sensitive data. Use an ordinary account, not remote sudo, even for simple demonstrations. A read-only operation can still expose sensitive data, consume CPU, fill disks through captures or overload a service if repeated. This lab uses only fixed small outputs, finite time and sequential execution.

Remote automation should be designed around an approved operation catalogue, a validated target inventory, a fixed command template, bounded typed data, least privilege, finite deadlines and explicit output checks. Do not let an AI agent, issue body, web page, configuration comment or raw API response become a shell program. If a workflow needs arbitrary business logic, implement a reviewed authenticated API or purpose-built tool with a typed interface in a later engineering stage. At this level, select only small approved commands. A human should approve privileged or state-changing actions separately; the tool should fail closed for unknown targets or operation names.

A safe workflow separates: planned operation; submitted operation; observed result; verified result. A fixed `id -un` query is read-only and generally safe to repeat after authorization, but a remote training launch or model deployment can create duplicate work. If a transport failure occurs after the request was sent, it may be impossible to know from the client whether the server acted. Record the uncertainty. Real mutation workflows need a unique operation identifier, durable state, idempotency or deduplication where supported, an independent reconciliation path and a rollback plan. Do not claim that wrapping SSH in retry logic makes it reliable. These higher-level mechanisms are introduced conceptually here and studied later in distributed systems and deployment engineering.

For a production-like workflow, design independently checked expected account and version, exact source/target, status, output schema and a separate completion marker or artifact checksum from a trusted source. Reuse Module 03 for text/JSON interpretation and SC03 for transport versus application success. This lesson's synthetic markers demonstrate only fixed tiny outputs, not the correctness of real inference or deployment processes. Separate evidence from secrets: record a test identifier, operation category, redacted context, start/end observation, expected/actual status, verification result and unresolved limitation. Keep original data protected and share only approved evidence.

## 13. Engineering trade-offs, worked reasoning and portability

**Worked example 1 — argument count.** A local data value `two words` contains nine ASCII bytes: three letters + one space + five letters. The local quoted argument has one boundary, and one printf output line. When incorrectly joined into a remote command with no surviving quote around the data, it becomes two arguments (`two`, `words`). A format `'<%s>\n'` repeats for remaining arguments, giving two lines. Expected correct output `<two words>\n` has 9 + 2 angle brackets + 1 newline = 12 bytes. Incorrect output `<two>\n<words>\n` has (3 + 2 + 1) + (5 + 2 + 1) = 14 bytes. Compare both actual bytes and logical record count; a length difference alone is not a general integrity check.

**Worked example 2 — input framing.** The source literal `value with spaces; literal` contains 26 ASCII bytes. Adding one newline gives 27 bytes. The agreed maximum is 128 bytes including the newline; 101 bytes remain unused. The sender supplies exactly one fixed line. The receiver reads it and emits exactly one line. `read` removes the terminating newline, and `printf` adds one back. A missing newline is a protocol failure in the guarded receiver even though some characters might already have been read. Binary data `A`, NUL, `B`, `0xff`, newline is five bytes, forty bits. That payload cannot be treated as a shell string with reliable binary preservation; use a binary-aware tool in the correct transport context. The local model verifies `cat` with this fixed byte stream only; for arbitrary files, use SFTP and verify integrity.

**Worked example 3 — bounded execution.** A local wrapper configured for 12 seconds plus one second grace gives a nominal 13-second deadline until a forced termination would be requested for the managed local process. The three-second connection timeout is inside the wrapper's interval; do not add it to 13. Four sequential invocations with each full nominal budget would be 4 × 13 = 52 seconds of wrapper intervals, ignoring startup and manual time. This is not a strict network or remote process lifetime bound; process scheduling, signals, children and cleanup affect actual time. If four requests are issued concurrently the number of active operations may be four rather than one, so the same time estimate does not bound aggregate CPU/network usage. This lab uses sequential execution and no automatic retries. In a separate hypothetical example, ten operations with at most one retry each can initiate up to twenty attempts; that is not a recommended configuration for mutation. Actual duplication and provider costs depend on server acceptance and billing policy.

**Worked example 4 — independent status and output gates.** Consider four approved read-only test calls: three return exit zero, two of those satisfy the exact output contract, and the fourth has nonzero status. Command success proportion is 3/4 = 75%; verified functional success is 2/4 = 50%. There is one extra nominal success that cannot be counted. If two gates are required (correct status AND correct output), four Boolean combinations exist; just one passes both. In a real workflow, host identity, account and authorization are additional gates. A reported status of 0 must not hide failed verification.

| Engineering application | Lesson contribution | Later study boundary |
|---|---|---|
| Software/backend engineering | Check a known process context and command result | Service API design and deployment orchestration |
| Data engineering | Read verified artifact metadata without changing it | Distributed processing, file transfer and durable ingestion |
| DevOps/platform/SRE | Bounded diagnostic commands and verifiable evidence | Fleet orchestration, audited access, recovery and observability |
| ML/MLOps/AI infrastructure | Check approved workload context before running training jobs | GPU scheduling, checkpoint recovery and inference operations |
| GenAI and agent engineering | Separate tool inputs from executable commands, validate results | Tool schemas, sandboxing, policy enforcement, agent evaluation |
| Cloud and distributed systems | Recognize incomplete outcome knowledge after network failure | Idempotent operations, durable transactions and reconciliation |

A manual SSH command has low setup overhead for a small lab and is easy to inspect. Repeated ad hoc command strings have increasing maintenance and error cost. A small reviewed fixed script can reduce duplicate shell fragments, but its provenance and expected interpreter must be established. A dedicated automation system can improve repeatability and policy enforcement, yet adds dependencies and an operational control plane. For this foundational lesson prefer the simplest bounded approach that preserves identity, data separation and evidence. Reuse an existing approved VM rather than pay for an external service or cloud instance. No GPU, API key, paid service or additional hardware is required.

Compatibility: Linux distributions and accounts can use different default shells, GNU versus BusyBox tools, versions of OpenSSH and session startup behavior. `/bin/sh` on Debian often resolves to dash, whereas other systems may use Bash or another POSIX-style shell. Bash-only arrays, `PIPESTATUS`, `[[ ... ]]` and `pipefail` must not be assumed in an arbitrary remote sh. The local wrapper assumes Bash and GNU coreutils; check `timeout`, `stat`, `mktemp` and actual version. Use a reviewed equivalent if unavailable; do not silently substitute incompatible flags. WSL and containers may lack sshd, systemd, an agent or a full login environment; namespace and filesystem differences affect paths and visibility. A container is not automatically an isolated security sandbox. Use two disposable VMs for actual independent network and account context. For remote non-Linux or restricted shells, do not use these examples without adaptation by the owner. The offline model requires no networking and is an appropriate alternative for limited hardware, but cannot certify the live gate. Consult installed `man ssh`, `man ssh_config`, `man sshd` and the appropriate shell help for exact versions.

## 14. Independent practice — no complete solutions

Attempt these using your own explanation and small synthetic values. Never construct a command from arbitrary untrusted text or execute the incorrect examples. For actual remote work reuse the admission checks and fixed approved command set; do not add new remote writes or privileged operations. Paper reasoning and the local model are the default when any live prerequisite is absent.

1. Draw the shell, argv, command string, channel, server shell and output boundaries for a fixed read-only `printf` invocation.
2. Predict expansion of `$HOME` in three different reviewed quote patterns. Explain quote removal at each boundary, without running the unsafe patterns remotely.
3. Compare the local argv and remote text for a harmless literal containing two spaces. Identify the incorrect argument count and design a safe input protocol.
4. Design a one-line text input case with leading whitespace, quotes, backslashes and a percent sign; predict exact received bytes and status before testing locally.
5. Explain why a variable containing a newline does not satisfy the one-line protocol. Define validation for a bounded producer; do not implement a general-purpose command executor.
6. Trace two fixed marker substitutions, one local and one remote. Describe what happens when a substitution is evaluated before a failed connection.
7. Explain where each of two hypothetical output redirections occurs; propose a no-overwrite local capture procedure with independent verification.
8. Show how a local pipeline can hide a command failure. Predict component statuses and use Bash's documented status mechanisms in the offline model.
9. Diagnose a reported 255 without assuming a single cause. List evidence needed to distinguish remote status from host-trust or authentication failure.
10. Compare a quoted here-document with an unquoted one using a fixed harmless script; explain how input framing changes if the script expects additional data.
11. Given an interactive command that works but a noninteractive command that fails, propose a minimal read-only observation sequence for the approved account and shell.
12. Explain why a terminal can change machine-readable output, and propose a non-PTY verification contract for stdout, stderr and status.
13. Calculate ideal remaining local wrapper budget for a four-call sequence under provided nominal limits; explain what the number cannot guarantee about remote workloads.
14. Design an approved read-only diagnostic catalogue for a synthetic ML workstation, including independent expected-account and output checks, authorization, time bounds and redaction.
15. Describe how to handle a lost SSH connection immediately after an authorized deployment request. Explain uncertainty, independent reconciliation, retry safety and escalation without performing a deployment.

## 15. Mastery gate, evidence, cleanup and navigation

Use the following suggested 20-point file-level rubric. It supplements the module mastery criteria, not a replacement. Award points only when the learner independently explains the behavior and produces appropriate evidence. No automatic credit for reading, copying examples or an author-side test. A score of at least 16/20 (80%) is a suggested threshold, with mandatory safety gates: no unknown-host acceptance, no untrusted interpolation, no privilege escalation, no unapproved targets, and no false success claim after uncertain completion. A failure of any safety gate blocks advancement even with a high numerical score.

| Dimension | Points | Required evidence |
|---|---:|---|
| Two-shell trace and argument preservation | 4 | Correct local argv, joined text and remote interpretation for two new examples |
| Literal data and script safety | 4 | Fixed code, bounded line input, correct literal output and a reviewed quoted script explanation |
| Streams, directory and environment | 4 | Independently explain contexts, redirection and non-PTY output |
| Status and failure diagnosis | 4 | Exact remote exit 7 plus separate outputs; pipeline reasoning and uncertain completion response |
| Authorization, independent verification and cleanup | 4 | Verified target/account, preserved controls, evidence, no unintended state change |

Record evidence in a new private lesson note: date/time, synthetic operation label, environment and actual versions, prerequisites, expected output/status, observed sanitized result, comparison, uncertainty and next action. For the local model explicitly write **local two-shell model, not SSH**. For the live exercise compare account and home/cwd from an independently approved console, demonstrate literal data and remote status 7, check the exact stream contract and explain any PATH or shell differences. If a VM or SSH tool is absent, mark the live portion **pending**, not pass; do not claim full practical mastery. A correct answer to an offline exercise earns only its applicable conceptual/model credit. Do not manufacture server output or reuse author-side proof as learner evidence. Retain only nonsecret approved observations. Remove owned temporary files after inspection, terminate the dedicated test agent/session as in Lesson 18, and confirm no unplanned remote state changes occurred. In the event of disconnection or ambiguous output, stop and verify from a trusted independent channel. No blanket process kill, automatic retries or deletion of actual SSH configuration.

If you cannot trace which interpreter handles a particular expansion, revisit Module 01 and redo the local model. If credentials or host verification are unclear, return to Lessons 17–20. If environment or connectivity differs, record what is known and use the next file, `27-ssh-connectivity-authentication-and-verbose-debugging.md`, to develop systematic diagnosis; it follows this file in the scheduled sequence. Then proceed to SC05 secure transfers only after satisfying the relevant mastery gates. Lab 04 and Project 01 integrate SSH identity, authentication, command execution and evidence into a complete private-VM workflow. Do not start the next exercise merely because this document has been read.
