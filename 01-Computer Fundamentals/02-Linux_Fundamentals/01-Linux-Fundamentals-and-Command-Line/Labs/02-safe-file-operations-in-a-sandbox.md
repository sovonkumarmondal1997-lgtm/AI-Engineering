# Lab 02 — Safe File Operations in a Sandbox

> Discipline: Computer Fundamentals · Stage: Linux Fundamentals · Module: Linux Fundamentals and Command Line  
> Lab ID: L02 · Guided execution → negative tests → independent practice → evidence review  
> Suggested active time: 90–130 minutes guided, 45–75 minutes independent, 20–30 minutes evidence review. These are estimates, not time limits.

## 1. Mission, purpose and learning objectives

Imagine that you are staging a small dataset for an engineering experiment. The original data must remain unchanged. You need a working copy, a renamed artifact, and references to that artifact. A colleague proposes reusing an existing output filename. Another supplies a path with spaces. Before acting, you need to know exactly which object each command will affect. Afterwards, you must prove that the intended change occurred, that the original data remains intact, and that no unapproved name was changed.

The central engineering principle is **inspect → predict → authorize → execute → verify → recover**. A successful exit status is useful but is not proof of an intended filesystem state. A copy may have been skipped; a link may still exist even if its target is missing; a command may have interpreted an existing destination directory differently from what you expected. This lab makes those distinctions observable using tiny synthetic files.

By the end you should be able to:

- create and identify a private, normal-user laboratory; create nested directories, empty files and uniquely named temporary resources;
- distinguish copying bytes, moving a directory entry, creating another hard-linked name and storing a symbolic-link target;
- inspect type, byte size, device/inode identity, link count, permissions, link text and canonical paths before and after an operation;
- preserve spaces, leading hyphens, hidden names and literal wildcard characters as data rather than ambiguous operands;
- refuse overwrite, missing-source, dangling-link and unauthorized-target operations without improvising destructive alternatives;
- produce a before/after manifest and independently check source and sentinel contents;
- repeat the workflow with unfamiliar synthetic names, document decisions and safely release only resources you own.

These skills apply to dataset staging, build artifact organization, reproducible experiments, CI workspace maintenance and ML checkpoint preparation. This is not a backup system, a multi-user storage service or a security sandbox for arbitrary code. No real training data or model files are needed.

## 2. Prerequisites and lesson ownership

Complete [Lab 01](01-terminal-navigation-and-help-scavenger-hunt.md) and review lessons 07–15 before the independent exercise. Use the owning lesson for explanations rather than memorizing the commands below.

| Theoretical lesson | Application in L02 |
|---|---|
| [07 — pwd, ls and cd](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | Establish the physical working directory and inspect names |
| [08 — absolute and relative paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md) | Resolve paths without escaping the lab |
| [09 — mkdir, rmdir, touch and mktemp](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Create and release owned resources |
| [10 — cp, mv, ln and safe rm](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | Copy, move, link, refuse collisions and remove names |
| [11 — text inspection](../SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md) | Inspect only tiny known text |
| [12 — file, stat, readlink and realpath](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Distinguish metadata, link text and resolved targets |
| [13 — command resolution](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | Admit trusted installed commands |
| [14 — globbing and hidden files](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) | Preview matching names without writing |
| [15 — quoting and escaping](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve exact arguments |

Lesson 04's exit-status skill and lesson 02's safety policy are assumed. The setup and verification recipes use simple redirection, variables, command substitution, chained checks and file predicates from later lessons. Treat those as supervised recipes; do not study full scripting or build an automatic organizer here. SHA-256 manifests and `cmp` are introduced only as verification instruments, not a cryptography or text-processing lesson. The later labs own streams, environment diagnosis and Bash automation. The eventual dataset file-organizer project will reuse the safety decisions made here.

## 3. Environment, tools and admission

Use an existing approved Ubuntu LTS VM, WSL 2 Linux home, native Linux environment, or authorized Linux container as a non-root user. For WSL, avoid Windows-mounted drives. For containers, avoid host data mounts and privileged mode. Prefer a local Linux filesystem supporting both hard and symbolic links. On a filesystem lacking these capabilities, record the specific activity as pending and use an approved Linux filesystem later; do not alter mount options or system permissions.

| Tool | Purpose | Availability policy |
|---|---|---|
| Bash, `pwd`, `cd`, `type`, `printf`, `test` | Shell and checks | Required |
| GNU `id`, `ls`, `mkdir`, `touch`, `mktemp`, `rmdir` | Admission and creation | Required |
| GNU `cp`, `mv`, `ln`, `rm` | Controlled file changes | Required |
| GNU `stat`, `readlink`, `realpath`, `cat`, `head`, `tail` | Object and content inspection | Required |
| GNU `sha256sum`; `cmp` (GNU Diffutils in reference environment) | Manifest and byte comparison | Required for exact recipes; approved equivalent documented separately |
| `file` | Heuristic file classification | Optional; record absent capability |
| Local manuals or installed `--help` | Option verification | Required documentation access; no installation in lab |

Start a dedicated Bash session from your approved environment with `HISTFILE=/dev/null bash --noprofile --norc`. This skips ordinary Bash startup files but inherits some environment state; it is not a security boundary. Confirm the effective user is not root and inspect the home directory privately. Your `$HOME` must be authorized, physically resolved, not a symbolic link or a host share. No other untrusted user or process should be able to change the fixture. Do not include identity, actual home path or history in shared evidence. If the shell is unexpectedly configured, obtain a clean approved shell rather than editing startup files. Commands below are consecutive within this guided lab; do not rerun writes over an old fixture. Run each line individually and inspect its status before continuing. Unexpected nonzero status means stop, except in explicitly labeled negative tests.

<!-- guided -->
```bash
id -u
printf 'Bash=%s\n' "$BASH_VERSION"
pwd -P
type id ls mkdir touch mktemp rmdir cp mv ln rm stat readlink realpath cat head tail sha256sum cmp
command cp --version
command cmp --version
```

Inspect every tool resolution. A missing or unapproved command is a stop condition; the aggregate status of `type` alone is not an admission proof. Verify GNU options using `cp --help`, `mv --help`, `ln --help` and the installed help for other tools, especially `-T`, `--`, `-i`, `realpath -e` and `stat -c`. `-T` is a GNU-specific way to treat the destination as the named object rather than a directory into which another name should be placed. It does not prohibit overwrite or guarantee symlink safety. Other utility providers can differ. No package installation is required; obtain missing required tools through the separate approved setup workflow. Record `file` availability using `command -v file` if you intend to run the optional activity.

<!-- guided -->
```bash
unset CDPATH GLOBIGNORE
export LC_ALL=C
IFS=$' \t\n'
umask 077
set +e
set +f
shopt -u nullglob failglob dotglob nocaseglob
```

These are local settings for the dedicated shell only. Deliberate failures are checked explicitly, so the shell must not exit on them. `LC_ALL=C` stabilizes ordinary sort and diagnostic conventions. `umask 077` removes group/other creation permissions for our synthetic resources. Filename expansion is enabled, with ordinary unmatched-pattern and hidden-name behavior for the preview activity. If the shell forces conflicting options or has untrusted executable resolution, stop. Never use `sudo`, change system permissions, inspect real datasets, or use recursive or forced removal for this lab.

### Lab register (complete before any write)

| Field | Learner record |
|---|---|
| Lab ID / linked lessons | L02 / 07–15 |
| Environment category, distro, Bash and utility versions | |
| Approved user, filesystem capabilities and storage boundary | |
| Prerequisite readiness and tool admission | |
| Expected final state and negative-test plan | |
| Actual status and evidence identifiers | |
| Recovery and cleanup plan | |
| Optional activities pending | |

Use `<LAB>` as a redaction in notes only, never as a command operand. Keep sanitized evidence in your existing authorized notebook outside the disposable fixture. The lab needs only a small amount of local storage (well below a few megabytes including logs and filesystem overhead). No GPU, network, paid infrastructure or package installs are required. Stop if you cannot establish a private, stable and authorized working environment.

## 4. Safety protocol and initial synthetic fixture

Every write requires an exact source and destination, authorization, a verified physical parent directory, and an absent destination (including no dangling symlink). The sole collision exception is the deliberately declined `cp -i` test against a known regular synthetic file. Temporary names created by `mktemp` are exceptions to the absent-file rule: the command creates them atomically and returns the owned name. Do not reuse a temporary name from an earlier run. Before each block that changes state, verify that `pwd -P` is still the recorded physical lab root; inspect the relevant parent using `ls -ld --` and `realpath -e --`. Check that no intermediate component is a symbolic link. For an existing regular source, inspect `ls -ld`, require `test -f` success and `test -L` false, and verify its canonical path is the expected exact path under the root. For a new leaf, `test ! -e` AND `test ! -L` must both succeed. A dangling link defeats an existence-only test. `realpath -e` is for existing objects; for a new leaf verify the existing parent and the exact approved basename instead.

The controls rely on exclusive ownership and a stable private filesystem. These checks are not atomic with a later command, and do not defend against hostile concurrent replacement, hard-link aliases to unrelated data, compromised utilities or untrusted mounts. Never use these recipes on an adversarial path. A path that is inside a lab lexically can resolve elsewhere. A quoted path is not automatically safe. Do not follow a link outside this lab, even for a read. Reject suspicious or unknown targets before resolving them. No wildcard is ever used for a write or removal.

### A — Create a fresh workspace

<!-- guided -->
```bash
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Only continue if creation and navigation succeeded and the printed physical path is the exact newly created directory under your approved physical home. Record it privately. Verify `lab` holds that absolute path (not a stale value). If not, stop and inspect only the newly created directory, with an approved recovery plan. Do not run any of the following commands after a failed `cd`. Check the new directory is empty and owned by your user.

<!-- guided -->
```bash
stat -c 'type=%F mode=%a' -- .
ls -la -- .
mkdir -- input output logs
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\n' > 'input/with space.txt'
printf 'hidden\n' > input/.hidden
printf 'dash\n' > input/-note.txt
printf 'literal-star\n' > 'input/star*.txt'
printf 'KEEP\n' > input/sentinel.txt
```

**Documented expected:** the root is a directory with ordinary mode `700`; the new files have mode `600` in the reference environment with no additional filesystem ACL policy. Every redirection is to a new, known leaf in the newly created private directory. If setup is partially completed, do not run it again; follow section 11 recovery or start fresh. The standard four inputs are extended with a literal-star name and a protected sentinel (a file that must never be modified). The fixture is:

```text
<LAB>/
├── input/
│   ├── sample.txt        alpha, beta, gamma on separate lines
│   ├── with space.txt    one
│   ├── .hidden           hidden
│   ├── -note.txt         dash
│   ├── star*.txt         literal-star (the asterisk is in the name)
│   └── sentinel.txt      KEEP
├── output/              empty
└── logs/                empty
```

All six contents end with a newline. Sizes respectively: 17, 4, 7, 5, 13, 5 bytes; total 51 bytes. These are expected byte counts, not an estimate of disk allocation. Directory metadata and allocated blocks vary. A newline occupies one byte for these ASCII fixtures.

### B — Record before-state evidence

<!-- guided -->
```bash
ls -la -- input output logs
stat -c 'type=%F bytes=%s mode=%a dev=%d inode=%i links=%h name=%n' -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt 'input/star*.txt' input/sentinel.txt
sha256sum -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt 'input/star*.txt' input/sentinel.txt > logs/before.sha256
```

`stat` reports object metadata. The pair (device, inode) identifies an object within the local observation, not a permanent identifier across time or hosts. Record link counts before touching the file names. `sha256sum` creates a digest for each known file; record success of manifest generation and retain the manifest unchanged. The manifest is one new, authorized log. A digest can reveal byte changes, but not prove authorization, provenance, permissions or directory membership. Pair it with explicit metadata and inventory checks. Keep the initial listing in your notebook, not in a real repository. Do not parse `ls` output to drive automated writes; this lab uses it only for human inspection of known names.

## 5. Guided activity 1 — Directories, empty files and temporary resources

Predict whether each creation changes a directory entry, creates a file or modifies existing file metadata. Confirm `output` is the known empty physical directory. The following destinations do not exist; inspect after each command. `mkdir -p` creates missing parents; it can also succeed when the directory already exists, so this exercise must start fresh.

<!-- guided -->
```bash
mkdir -p -- output/nested/empty
touch -- output/nested/marker
stat -c 'type=%F bytes=%s mode=%a' -- output/nested/marker
rmdir -- output/nested/empty
rmdir -- output/nested
printf 'nonempty-rmdir-status=%s\n' "$?"
ls -la -- output/nested
```

Expected: marker is a zero-byte regular file; `empty` is removed; `rmdir output/nested` fails (GNU reference status 1) because `marker` remains. This is an intentional negative test. A directory that is not empty is a reason to inspect, not permission to escalate to recursive deletion. `touch` does not truncate an existing file; it normally updates timestamps. Never use it on real inputs in this lab.

<!-- guided -->
```bash
tmp=$(mktemp -- output/scratch.XXXXXXXX) && printf 'temporary=%s\n' "$tmp"
stat -c 'type=%F bytes=%s mode=%a' -- "$tmp"
```

Expected: `tmp` contains a unique relative filename under `output`, the file already exists, its size is zero and mode is ordinarily `600`. A generated suffix is not fixed. If acquisition fails or `tmp` does not match the newly created, inspected file, stop. `mktemp -u` would only propose a name, not reserve a file; never use that form here. Save the exact name for cleanup. Do not write to `/tmp` or remove another run's files. In later engineering workflows a temporary file may hold an intermediate artifact, but the allocation alone does not guarantee cleanup after process interruption.

## 6. Guided activity 2 — Copy, move and object identity

The intended object is `input/sample.txt`. Verify its regular-file type, canonical path, and existing parent, then verify `output/copied.txt` has no object at its name.

<!-- guided -->
```bash
pwd -P
ls -ld -- input output input/sample.txt
realpath -e -- input output input/sample.txt
test -f input/sample.txt && test ! -L input/sample.txt
test ! -e output/copied.txt && test ! -L output/copied.txt
```

Require success of both tests and compare all canonical paths with the expected exact paths under the recorded root before continuing. These are human-reviewed checks, not an atomic guard. A failure is a stop, not an invitation to overwrite. Then copy, compare bytes and inspect identities.

<!-- guided -->
```bash
cp -iT -- input/sample.txt output/copied.txt
printf 'copy-status=%s\n' "$?"
cmp -- input/sample.txt output/copied.txt
printf 'compare-status=%s\n' "$?"
ls -li -- input/sample.txt output/copied.txt
stat -c 'dev=%d inode=%i links=%h bytes=%s name=%n' -- input/sample.txt output/copied.txt
```

Expected: no prompt for a fresh destination; both statuses 0; same byte count 17; distinct device/inode pairs; normally link count 1 for each. `cmp` with status 0 means byte equality, 1 difference and greater than 1 an operational error. It emits no normal message on equality. A copied file is a different filesystem object even if the filesystem optimizes allocation through copy-on-write. Do not claim that copying necessarily duplicates physical storage immediately or preserves all metadata. A copy is not an adequate backup simply because it exists on the same storage device.

Now inspect `output/copied.txt` and the absent new leaf `output/renamed.txt`. Predict what happens to the old name and compare the moved object's inode with the previous observation. The move is between names in the same private directory.

<!-- guided -->
```bash
test -f output/copied.txt && test ! -L output/copied.txt
test ! -e output/renamed.txt && test ! -L output/renamed.txt
```

Only after both succeed and the parent is reverified:

<!-- guided -->
```bash
mv -iT -- output/copied.txt output/renamed.txt
printf 'move-status=%s\n' "$?"
test ! -e output/copied.txt && test ! -L output/copied.txt
printf 'old-name-absent=%s\n' "$?"
cmp -- input/sample.txt output/renamed.txt
printf 'moved-bytes-match=%s\n' "$?"
stat -c 'dev=%d inode=%i links=%h bytes=%s name=%n' -- output/renamed.txt
```

Expected: all four displayed statuses 0; old name absent; new name points to the previously copied object on the same filesystem; original bytes unchanged. A move within a directory normally renames the entry without copying data. Cross-filesystem `mv` can instead copy and remove, with different failure and metadata behavior; this lab does not test that case. If the destination were a directory and `-T` were omitted, a utility could place the source under it. That is why destination semantics must be inspected, not inferred from the command spelling alone.

## 7. Guided activity 3 — Hard links, symbolic links and canonical paths

Create links only to the known copied-and-renamed artifact, never to the protected source, and do not write through any link. Check `output/renamed.txt` is a regular non-link file and both link names are absent. Reverify the parent as in section 4.

<!-- guided -->
```bash
test -f output/renamed.txt && test ! -L output/renamed.txt
test ! -e output/hard.txt && test ! -L output/hard.txt
test ! -e output/sym.txt && test ! -L output/sym.txt
```

Only after success:

<!-- guided -->
```bash
ln -T -- output/renamed.txt output/hard.txt
ln -sT -- renamed.txt output/sym.txt
ls -li -- input/sample.txt output/renamed.txt output/hard.txt output/sym.txt
stat -c 'dev=%d inode=%i links=%h type=%F bytes=%s name=%n' -- output/renamed.txt output/hard.txt output/sym.txt
stat -Lc 'dev=%d inode=%i links=%h type=%F bytes=%s' -- output/sym.txt
readlink -- output/sym.txt
realpath -e -- output/sym.txt
```

Expected: the two regular names under `output` share device and inode with link count 2; `sym.txt` has separate link metadata, stored text `renamed.txt`, and resolves to `<LAB>/output/renamed.txt`. `stat -L` follows the link and reports the target metadata. In contrast, plain GNU `stat` on this link reports the link itself. A relative symbolic-link target is interpreted relative to the directory containing the link, not the caller's current directory. The size of the symlink here is the length of its stored path, not the size of the target file. Inode numbers, device values, ownership display and timestamps are host-specific. Do not try to reproduce exact numeric IDs.

Conceptual object diagram (the labels A, B, C are illustrative, not observed inode values):

```text
input/sample.txt  ────────────────────> object A: original bytes
output/renamed.txt ─┐
                    ├─────────────────> object B: copied bytes
output/hard.txt  ───┘                    two hard-linked names
output/sym.txt ───> object C: link text "renamed.txt"
                          resolves by name to output/renamed.txt
```

A hard link does not contain a pathname to another file; it is another directory entry for the same underlying object. Modifying that object through either hard-linked name would affect both names, so never treat a hard link as an independent backup. Hard links generally cannot cross filesystems; normal users cannot make directory hard links. Symbolic links can refer to missing names; creating one does not ensure that its target exists. Even a successfully resolved link is not a guarantee against subsequent replacement.

<!-- guided -->
```bash
cmp -- input/sample.txt output/hard.txt
printf 'hard-bytes-match=%s\n' "$?"
cmp -- input/sample.txt output/sym.txt
printf 'sym-bytes-match=%s\n' "$?"
head -n 1 -- output/hard.txt
tail -n 1 -- output/renamed.txt
```

Expected: both comparisons return 0; `alpha` and `gamma` are the bounded text observations. Only read through the known symbolic link after verifying its exact target is the authorized regular copy. Do not print arbitrary binary contents. Optional `file` exercise: if `command -v file` identifies an approved implementation, inspect the classification of the known source and the link itself.

<!-- optional -->
```bash
file -- input/sample.txt output/sym.txt
```

Expected classification describes text and a symbolic link; exact wording and database versions vary. Classification is heuristic, not a guarantee of content safety. If `file` is absent, retain metadata and known text observations and mark this optional classification pending, not executed.

### Release the symbolic name first

Inspect `ls -ld -- output/sym.txt` and verify its exact link text with `readlink`; if it differs from the known target, stop. Remove only that exact link name, with no trailing slash. No target file is to be removed in this step.

<!-- guided -->
```bash
rm -- output/sym.txt
printf 'remove-link-status=%s\n' "$?"
test ! -e output/sym.txt && test ! -L output/sym.txt
printf 'link-absent=%s\n' "$?"
cmp -- input/sample.txt output/renamed.txt
printf 'target-preserved=%s\n' "$?"
```

Expected: all statuses 0. Removing the link directory entry does not remove the target. Now create a separate known dangling link; it points to a deliberately absent basename within the same output directory, never outside it. Verify both the new link name and target basename are absent (both existence and link predicates), and reverify `output`.

<!-- guided -->
```bash
test ! -e output/missing-target.txt && test ! -L output/missing-target.txt
test ! -e output/dangling.txt && test ! -L output/dangling.txt
```

Only after success:

<!-- guided -->
```bash
ln -sT -- missing-target.txt output/dangling.txt
readlink -- output/dangling.txt
test -L output/dangling.txt
printf 'is-link-status=%s\n' "$?"
test -e output/dangling.txt
printf 'target-exists-status=%s\n' "$?"
realpath -e -- output/dangling.txt
printf 'canonical-existing-status=%s\n' "$?"
```

Expected: `readlink` prints `missing-target.txt`; link predicate status 0, existence status 1, `realpath -e` nonzero (1 on the reference GNU implementation). A dangling link occupies a name even when the referent does not exist. Do not replace it with a file, follow it outside the lab or use `realpath -m` as evidence of existence. Inspect this known link, remove the link itself, and prove the target remains absent.

<!-- guided -->
```bash
ls -ld -- output/dangling.txt
rm -- output/dangling.txt
test ! -e output/dangling.txt && test ! -L output/dangling.txt
test ! -e output/missing-target.txt && test ! -L output/missing-target.txt
```

Finally inspect the two remaining hard-linked names and remove only `output/hard.txt`. Record the expected decrease in link count and verify the remaining name still refers to the same object and bytes.

<!-- guided -->
```bash
ls -li -- output/hard.txt output/renamed.txt
rm -- output/hard.txt
stat -c 'dev=%d inode=%i links=%h bytes=%s' -- output/renamed.txt
cmp -- input/sample.txt output/renamed.txt
```

Expected: `output/renamed.txt` remains with link count 1 and unchanged byte content. Removal releases a name, not a guaranteed secure erase. The filesystem may retain data while other references exist, including open file handles, and storage-level recovery has its own semantics.

## 8. Guided activity 4 — Collisions, special names and rejected targets

### A — Decline an overwrite

This is the only intentional destination collision. Create a new destination with different content from the source. Inspect the output parent and require the new leaf absent before creation. Then inspect that it is a regular non-link file containing `KEEP-DST` and record its digest or exact bytes. The source remains the original sample; the destination is disposable but must be preserved for this exercise.

<!-- guided -->
```bash
test ! -e output/collision.txt && test ! -L output/collision.txt
```

Only after success:

<!-- guided -->
```bash
printf 'KEEP-DST\n' > output/collision.txt
ls -li -- input/sample.txt output/collision.txt
sha256sum -- output/collision.txt > logs/collision.sha256
```

Read the next command, predict the prompt and state, and answer **n** followed by Enter if and only if it asks to overwrite the exact `output/collision.txt`. Do not answer yes. If no expected prompt appears, stop and verify the destination immediately. The GNU `-iT` form requests interaction before overwrite and treats the destination as the named object. It is not an authorization mechanism.

<!-- guided-interactive -->
```bash
cp -iT -- input/sample.txt output/collision.txt
printf 'decline-status=%s\n' "$?"
sha256sum -c -- logs/collision.sha256
cat -- output/collision.txt
```

Expected: overwrite is refused, the digest reports OK and `KEEP-DST` is retained. The status of an intentionally skipped overwrite is implementation/version dependent; record the observed status, do not use a universal assumption. A zero status never authorizes a claim that a copy occurred. If the digest fails, record an incident, stop and recover only this synthetic file using the known fixture definition after preserving evidence. Never rerun a destructive command to hide the failed test.

### B — Missing source and unchanged destination state

Inspect `input/absent.txt` and `output/from-missing.txt`: both must be absent, including no dangling links. Run only the known negative test.

<!-- guided -->
```bash
test ! -e input/absent.txt && test ! -L input/absent.txt
test ! -e output/from-missing.txt && test ! -L output/from-missing.txt
```

<!-- guided -->
```bash
cp -iT -- input/absent.txt output/from-missing.txt
printf 'missing-source-status=%s\n' "$?"
test ! -e output/from-missing.txt && test ! -L output/from-missing.txt
printf 'destination-absent=%s\n' "$?"
```

Expected: copy diagnostic, nonzero (1 on reference GNU version); destination absence check 0. Do not respond by creating an empty replacement source; that would silently change the data contract. Recheck expected source location and authorization.

### C — Preview argument expansion without any write

All filenames are known synthetic inputs. `printf` with a fixed format is a safe argument viewer for these text names. Unquoted expansion in the following block is deliberately used for a read-only diagnostic, never to feed a file-changing utility. Compare one quoted argument, two split words, a glob's match list, and a quoted literal wildcard. Ordinary `*` does not match leading dots with the admitted settings.

<!-- guided -->
```bash
name='input/with space.txt'
printf 'quoted=<%s>\n' "$name"
printf 'unquoted=<%s>\n' $name
printf 'glob=<%s>\n' input/*.txt
printf 'literal=<%s>\n' 'input/star*.txt'
printf 'unmatched=<%s>\n' input/*.missing
ls -ld -- input/.hidden input/-note.txt 'input/star*.txt'
```

Expected: the quoted line is one argument; the unquoted example yields `input/with` and `space.txt` with the ordinary IFS configured during admission. The glob produces five non-hidden `.txt` names under input, including the literal-star name and the leading-hyphen name; the hidden fixture is not matched. The unmatched pattern remains literal with the specified settings. Do not use a glob as a selection for any removal or copy in this lab. `--` ends option processing for the GNU commands used here; quoting alone cannot do that. An `input/` prefix means the operand itself does not begin with `-`, but use `--` anyway. With a bare basename like `-note.txt`, the marker is essential for these utilities.

Now make three distinct new copies, after inspecting parents, sources and verifying each new destination absent, including no symbolic links. Do not write through any link. Use a separate destination for each source.

<!-- guided -->
```bash
cp -iT -- 'input/with space.txt' 'output/space copy.txt'
cp -iT -- input/-note.txt output/dash-copy.txt
cp -iT -- 'input/star*.txt' 'output/star*.copy'
cmp -- 'input/with space.txt' 'output/space copy.txt'
cmp -- input/-note.txt output/dash-copy.txt
cmp -- 'input/star*.txt' 'output/star*.copy'
( cd -- input && cat -- '-note.txt' )
```

Expected: each copy and comparison succeeds; the child shell reads `dash` without changing the parent working directory. Quote literal `*` characters in both source and destination; even a new destination may expand unexpectedly if unquoted. If any name matches an existing object, stop. Do not treat quotes as filename validation.

### D — Reject unsafe target without executing a write

Your approved operation is a copy of `input/sample.txt` to a fresh file under the physical `output` directory. Consider the proposed leaf `../input/sentinel.txt`. It contains path traversal and would designate the protected input, so reject it at the authorization step. **Do not run a copy, move, redirection or removal with that destination.** Similarly reject absolute paths, unexpected parent symlinks, arbitrary existing names and any target not explicitly approved for this experiment. A canonical path can be valid yet not authorized. The following is solely an evidence check of the known sentinel, not a read of a supplied untrusted path.

<!-- guided -->
```bash
cat -- input/sentinel.txt
sha256sum -c -- logs/before.sha256
```

Expected: `KEEP` and six OK results. In the register, record `Rejected — no command executed` for the proposal; do not invent an exit status. A policy rejection is different from an attempted command that failed. If a teammate supplies an unknown symlink target, do not resolve or read through it merely to satisfy curiosity. This lab never creates or follows an external link.

## 9. Independent result verification and manifest evidence (guided run)

Verification should be independent of the command that produced the artifact. Repeat the original metadata listing and create a separate manifest with the same exact input operand list, using a new log filename. Recheck physical working directory and known parent identities. Expect all inputs still present, regular, non-link and unchanged in bytes and mode. For each input compare the before/after device/inode and link count. Reading may update access time; do not require every timestamp to be identical. A hash alone cannot show that the same object remained in place; metadata alone cannot show that its bytes remained unchanged.

<!-- guided -->
```bash
stat -c 'type=%F bytes=%s mode=%a dev=%d inode=%i links=%h name=%n' -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt 'input/star*.txt' input/sentinel.txt
sha256sum -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt 'input/star*.txt' input/sentinel.txt > logs/after.sha256
cmp -- logs/before.sha256 logs/after.sha256
printf 'manifest-equality-status=%s\n' "$?"
sha256sum -c -- logs/before.sha256
sha256sum -c -- logs/collision.sha256
ls -la -- input output output/nested logs
```

Expected: manifest comparison 0, all input and collision digests OK, and the inventory matches the table. `sha256sum -c` reads the file names stored in the manifest; use it only on the unchanged trusted manifest created from fixed fixture paths in this lab, never a manifest from an unknown source. Observe before cleanup:

| Object | Intended final guided state |
|---|---|
| Six input files | Original 51 bytes total; each original mode and object identity preserved |
| `output/nested/marker` | Empty regular file |
| `output/nested/empty` | Absent |
| Generated `output/scratch.XXXXXXXX` | Empty regular file; record actual name |
| `output/renamed.txt` | 17 bytes; separate from input; link count 1 |
| `output/copied.txt`, `hard.txt`, `sym.txt`, `dangling.txt` under output | Absent |
| `output/collision.txt` | 9 bytes, `KEEP-DST` plus newline |
| `output/from-missing.txt`, `missing-target.txt` | Absent |
| `output/space copy.txt`, `dash-copy.txt`, `star*.copy` | 4, 5, 13 bytes respectively |
| `logs/before.sha256`, `collision.sha256`, `after.sha256` | Three known regular logs; first and last byte-identical |

If any additional name appears, record it without following it or removing it. Stop and isolate the lab for review. Your result is not complete just because the final `ls` succeeded. A manifest with expected names does not by itself prove there are no additional names: that is why the inventory must also match.

## 10. Troubleshooting and engineering reasoning

| Symptom | Likely explanation | Safe next action |
|---|---|---|
| `No such file or directory` | Wrong cwd, typo, absent source or dangling referent | Verify physical cwd; inspect exact names and link state; do not create replacement data |
| `File exists` | Collision, including a dangling link | Inspect leaf without following; choose a different new name only if authorized |
| Permission denied | Wrong identity, filesystem or directory access | Check approved context and metadata; do not escalate privileges or chmod unrelated paths |
| Directory not empty | Still-owned marker or unexpected contents | Inspect; preserve unknown contents; remove only verified owned names |
| Same inode for two names | Hard links (compare device too) | Do not treat either name as independent backup |
| `readlink` prints text but canonicalization fails | Stored pathname has no resolvable existing target | Preserve link or remove exact authorized link; do not follow unknown targets |
| More words than expected | Unquoted expansion or globbing | Preview with fixed-format `printf`; repair quoting before any write |
| `cp` returns zero but digest differs from intended copy | Skipped overwrite or wrong operand semantics | Verify actual destination and compare bytes; do not rerun with force |
| Hard link not supported | Filesystem limitation or cross-device operation | Keep that gate pending; choose approved compatible local environment |
| `file` unavailable | Optional program absent | Use known text plus metadata, record optional pending |

Reasoning questions (answer in your own words before viewing any future feedback):

1. If source and destination have identical SHA-256 digests but different inodes on the same filesystem, what can and cannot be concluded?
2. Why did the hard-link count increase and later decrease without altering the bytes?
3. Why is a relative symbolic link resolved from its containing directory rather than your shell's current directory?
4. Why can a dangling symlink fail `test -e` but succeed `test -L`? How does this affect new-file checks?
5. Why does a declined overwrite need content verification even after observing its exit status?
6. Explain why checking `realpath` before writing does not eliminate a race. What environmental assumption makes this lab acceptable?
7. Why do quotes not replace `--`, and why does neither establish authorization?
8. What would need to change in a real workflow before moving data across two filesystems or relying on a copy as a backup?
9. Why is removal of a symbolic link different from removing the target name? What happens to a hard-linked object if one name is removed?
10. Which evidence proves bytes stayed unchanged, which proves expected names, and which establishes object identity?

## 11. Guided cleanup, rollback and recovery

First complete the manifest checks and save sanitized observations in your notebook. Do not leave a real path or identity in shared logs. Confirm you are in the original guided physical root (`pwd -P`, compare with your private record), confirm the root and child directories are owned and unchanged, and inspect the explicit final inventory. For the generated scratch file, verify the variable contains the exact path returned by `mktemp` for this run, that it is a regular non-link file in the physical output directory and that its size is zero. Never reconstruct it with a wildcard. If that variable is lost, use your recorded exact name and inspect it manually; otherwise leave it for review. For any unexpected content or type, stop rather than force cleanup.

<!-- guided -->
```bash
pwd -P
ls -la -- input output output/nested logs
printf 'scratch-to-remove=%s\n' "$tmp"
ls -ld -- "$tmp"
```

Only after explicit review, remove the following known owned files. These commands use `rm` with exact operands and no recursive or force option. The wildcard in the two quoted literal filenames is data, not expansion. These are deliberately disposable resources; never copy the removal commands to a different directory. If any expected file is absent, reconcile the state before continuing.

<!-- guided -->
```bash
rm -- "$tmp"
rm -- output/nested/marker output/renamed.txt output/collision.txt 'output/space copy.txt' output/dash-copy.txt 'output/star*.copy'
rm -- logs/before.sha256 logs/collision.sha256 logs/after.sha256
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt 'input/star*.txt' input/sentinel.txt
rmdir -- output/nested
rmdir -- input output logs
ls -la -- .
```

Expected: only `.` and `..` remain in the lab. `rmdir` refuses nonempty directories; this protects unexpected retained contents. Do not proceed to the next line if cleanup has an unexpected result. To remove the empty root, leave it by moving to the already approved physical home. Before removal, compare the saved `lab` with the exact path created in this run, verify it is an empty directory and not a link, and confirm that your working directory is the authorized home.

<!-- guided -->
```bash
cd -- "$HOME" && pwd -P
```

After successful navigation and verification of the exact owned lab root:

<!-- guided -->
```bash
rmdir -- "$lab"
printf 'root-cleanup-status=%s\n' "$?"
test ! -e "$lab" && test ! -L "$lab"
printf 'root-absent-status=%s\n' "$?"
```

Expected: both statuses 0. Close this dedicated shell when finished. No changes to personal configuration or startup files are required. If interrupted, do not blindly execute the full cleanup list in a new terminal. Reestablish the physical root, ownership and exact recorded inventory; remove only verified files that actually exist. If an unexpected name, linked directory or uncertain ownership remains, retain the private lab and ask the authorized administrator or mentor to review it. An approved disposable VM snapshot may be reverted only if you understand which other work would be lost. Recovery from accidental synthetic overwrite uses the fixture's documented original bytes in a fresh workspace, not editing evidence to conceal a failure. Retain the failed result as part of the learning record.

## 12. Independent practical exercise — Dataset artifact staging

Start a fresh admitted dedicated shell after the guided run is closed. This is a new lab with different contents and names, not a rerun of the guided commands. Apply the admission and safety protocol from sections 3–4. The following is fixture setup only, not a solution to the tasks.

<!-- independent-setup -->
```bash
unset CDPATH GLOBIGNORE
export LC_ALL=C
umask 077
work=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$work" && pwd -P
```

Verify the unique private physical root and absence of all fixture names before creating anything. Stop on any failure. Then initialize the following exact synthetic fixture:

<!-- independent-setup -->
```bash
mkdir -- intake stage audit
printf 'batch-07\nready\n' > 'intake/train batch.txt'
printf 'review\n' > intake/-review.txt
printf 'tag\n' > 'intake/literal?.txt'
printf 'PRESERVE\n' > intake/sentinel.txt
printf 'occupied\n' > stage/occupied.txt
```

### Independent tasks (no complete solution supplied)

Choose and verify every command yourself using installed help and the linked lessons. Keep an operation register with predictions and observed statuses. No complete script, command sequence, answer key or automated deletion tool is supplied. Ask for feedback only after attempting the tasks and preserving your evidence.

- Establish the physical root, record a complete before-state manifest and metadata of the four inputs and existing occupied destination. Include permissions and object identity. Establish the exact approved source and target names before each operation.
- Create an empty nested directory under `stage`, a new empty marker and one uniquely named scratch file. Demonstrate a nonempty directory removal refusal on owned resources. Record which names remain.
- Stage a new independent copy of `train batch.txt`, using a name of your choice containing a space. Move that copy to a different approved fresh name. Prove the old name is absent and the original remains byte-identical.
- Create one hard link and one relative symbolic link to the renamed copy. Demonstrate the device/inode and link-count relationships without modifying the data. Record the link text and resolved path. Remove only the symbolic name, prove target preservation, then remove the hard-linked name and verify the remaining count.
- Create a separate dangling symbolic link to an absent name inside `stage`; distinguish its existence as a link from the target's nonexistence. Remove only the known link and verify both names are absent.
- Attempt the exact known collision against `stage/occupied.txt` using interactive copy; decline. Show the occupied file and original source unchanged. Demonstrate a missing-source failure without leaving a new destination.
- Preview expansion for the literal question-mark name and the name containing spaces. Safely copy the leading-dash and literal-question-mark inputs to separate newly named files. Preserve the original bytes and show that no wildcard write occurred.
- Reject the proposed destination `../intake/sentinel.txt` for a staging operation without executing it. Explain the reason and preserve the sentinel. Reject an unknown external symbolic-link proposal without constructing it or resolving it.
- Produce an after-state manifest and independently compare bytes, object identity, modes and full inventory. Explain all expected changes, including link counts and old-name absence. Preserve your own exact chosen-name inventory before cleanup.
- Remove only the explicitly identified owned resources, verify all directories are empty, leave the root and remove it safely. Submit sanitized evidence of cleanup. Do not delete recursively or use globs for deletion.

If the exercise is interrupted, retain the recorded owned paths and follow the same recovery policy. A missing tool or unsupported link capability is a pending live gate, not a simulated pass. Written descriptions may support understanding but cannot replace required execution. No independent solution is included; expected properties specify acceptance rather than prescribing the commands.

## 13. Evidence package and mastery verification

Use this register for each significant operation. Duplicate rows as needed. Capture a status immediately after its command; do not let a later `printf`, `ls` or unrelated check overwrite it before recording it. For rejected operations, record `not executed`, not an invented status. Evidence labels are **documented expected**, **illustrative**, **simulated**, **observed (learner lab)** or **observed (authoring environment)**. This lesson's examples are documented expectations, not proof of your execution. Your observations must include version and environment context; redact actual username, absolute home path, hostname, environment dumps and unrelated files. A screen recording is optional and must contain only synthetic data; textual records are sufficient and more accessible.

| Evidence field | What to record |
|---|---|
| Operation ID and linked lesson | Creation, copy, move, link, collision, validation or cleanup |
| Source, destination and parent | Redacted exact paths and inspected types |
| Authorization and predicted change | Expected bytes, names, identity, link count and status |
| Actual command and immediate status | Include prompt response for collision |
| Observed inventory and metadata | Before and after; device/inode pairs and modes |
| Independent check | `cmp`, trusted manifest or exact known bytes plus state checks |
| Negative-test result | Diagnostic, unchanged state, or policy rejection without execution |
| Interpretation and recovery | Explain mismatches, limitations, corrective actions |
| Evidence label and environment | Distinguish predicted, simulated and observed |

Required submission: admission record, guided before/after manifest and metadata, a table of predicted and observed statuses, copy/link identity comparison, collision preservation proof, dangling-link and missing-source evidence, special-name preview, rejected-target rationale, independent fixture results with distinct names, reasoning answers and both cleanup records. Do not submit a real manifest of personal files. A failed result with honest evidence is a learning opportunity; it cannot be relabeled as a pass.

### Assessment rubric

| Capability | Points | Acceptance evidence |
|---|---:|---|
| Admission, ownership and exact path checks | 15 | Private normal-user root and per-write inspection |
| Creation, copy and move | 20 | Correct objects, absent old name, byte checks |
| Hard link, symlink and metadata reasoning | 20 | Identity, count, canonical path and removal evidence |
| Collision, missing source, special names and policy rejection | 20 | Negative tests preserve sentinel and destination |
| Independent fresh-fixture execution | 15 | Own choices and reproducible evidence, no supplied solution |
| Manifest integrity, recovery and cleanup | 10 | Before/after comparison, no unknown names, root released |
| **Total** | **100** | |

Suggested mastery threshold: **85/100**, plus every mandatory gate below. Score each row by demonstrated evidence, not confidence or command count. Missing or unverified evidence earns no practical credit for that item; reassess after remediation. The suggested scoring is lab-level guidance, not the module's final assessment.

Mandatory gates:

- normal-user authorized isolated execution and trusted tools;
- no recursive/forced removal, no unauthorized target or real-data access, no uncontrolled overwrite;
- accurate copy versus link identity and relative symlink explanation; successful hard-link and symbolic-link live tests on supported filesystem;
- documented declined overwrite, missing-source failure, nonempty-directory refusal, dangling-link diagnosis and correct special-name handling;
- before/after byte and metadata verification of originals and sentinel; collision destination preserved; explain status versus result;
- independent execution with fresh names, no copied guided solution, truthful evidence and verified cleanup of both owned workspaces.

If any gate fails, return to the related lesson, reconstruct a fresh synthetic workspace, and repeat only the deficient exercise and its dependent checks. Never continue from an uncertain filesystem state. A documented-only alternative leaves its required live gate pending; optional `file` classification may remain pending without failing the required core operations. Live mastery is earned only after you can explain why each result occurred and reproduce it without the guide. This lab does not certify production storage safety or module mastery.

**Next learning step:** [Lab 03 — Stream Redirection and Exit Status Experiments](03-stream-redirection-and-exit-status-experiments.md) after the required gates are met. Reuse the predict/observe/verify discipline, not the old disposable fixture.
