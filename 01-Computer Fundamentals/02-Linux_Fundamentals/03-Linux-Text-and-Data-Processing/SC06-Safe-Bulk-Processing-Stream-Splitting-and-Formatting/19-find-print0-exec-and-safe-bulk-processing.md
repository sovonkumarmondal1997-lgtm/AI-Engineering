# 19 — find, -print0, -exec, and Safe Bulk Processing

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/`  
**Learning level:** Foundational to advanced within Linux text and data processing  
**Suggested study time:** 5–7 hours, including independent practice  
**Version:** 1.0

## 1. Purpose, prerequisites, and learning outcomes

File discovery and file processing are separate engineering concerns. Finding every `.txt` file in an authorized dataset tree is not the same problem as calculating a checksum for each file, proving the entire intended selection was processed, or publishing a complete inventory. This lesson connects those concerns without turning a search command into an uncontrolled mutation mechanism. The preceding filesystem administration module introduced ordinary `find` searches; this file extends that knowledge into safe bulk execution. It builds directly on [File 18 — xargs, batching and safe filename handling](18-xargs-batching-null-delimiters-and-safe-filename-handling.md). Revisit [File 01 — text and bytes](../SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md), [File 02 — counts](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md), [File 10 — sorting](../SC03-Field-Extraction-Joins-Sorting-and-Deduplication/10-sort-numeric-human-version-key-and-stable-sorting.md), and [File 07 — ripgrep](../SC02-Search-Pattern-Matching-and-Regular-Expressions/07-ripgrep-rg-and-fast-source-code-search.md) if necessary.

Before starting, be able to navigate a directory using `pwd` and `cd`, distinguish absolute and relative paths, explain a regular file, directory, symbolic link and hard link, interpret basic permissions, quote shell arguments, distinguish standard output from standard error, and capture a process status immediately. Understand that a glob is not a regular expression and that a NUL byte is not a printable zero. If you cannot explain why `"$@"` preserves separate arguments or why unquoted command substitution is dangerous, revisit File 18 before attempting the practical sequence.

After this lesson, you should be able to:

- Translate a file-processing requirement into an explicit root, traversal policy, selection predicate, and action.
- Predict expression evaluation, including implicit AND, OR, parentheses, and directory pruning.
- Produce and verify exact NUL-delimited pathname lists, including awkward names.
- Compare per-file execution, batched `-exec`, `-execdir`, and `-print0` with `xargs -0`.
- Distinguish predicate truth, utility status, output completeness, and semantic correctness.
- Explain process working directories, PATH trust, argument limits, and permission requirements.
- Establish a read-only bulk operation with scoped input, an independent expected selection, preview, checked execution, complete output reconciliation, and source-integrity evidence.
- Recognize which security and reliability guarantees these shell utilities cannot provide.

Study in this order: first draw the tree and predict selection; then reason about expression logic and byte framing; next test invocation modes and failure behavior; finally build and defend a verified checksum workflow. Do not begin by memorizing a long pipeline. The competency is choosing and defending the right operation, not merely reproducing its syntax.

## 2. Mental model: search, select, execute, verify

A filesystem stores directory entries that associate names with file objects. On a typical Linux filesystem, an inode identifies a file within one filesystem; different directory entries can refer to the same inode. A path is a name-resolution instruction, not a permanent object reference. A symbolic link stores another pathname and can resolve to a different object as the tree changes. `find` walks a tree from one or more starting points, obtains the information needed by its tests, and evaluates an expression for each visited pathname. Tests can inspect the name or metadata; actions can emit a pathname, prevent descent, or invoke a process. There is no requirement that regular-file contents be read simply to test their names. Implementations can optimize the order of pure tests and use directory-entry type information to reduce metadata calls. Do not infer one system call per pathname or assume a particular visitation order.

```text
shell parses fixed command and quoting
             |
             v
find: starting point -> traverse entries -> evaluate tests and actions
                                     |                  |
                                     | rejected         | selected
                                     v                  v
                                  no action       pathname/argv batch
                                                        |
                                                  read-only worker
                                                        |
                                         status + staged result stream
                                                        |
                                       independent selection/content checks
                                                        |
                                               accepted report (or reject)
```

The discovery cost depends on entries visited, filesystem latency, required metadata, permissions and cache state, not merely the number of matches. An expensive worker may read the contents of all selected files. For a checksum inventory, metadata selection may be cheap compared with reading the selected content. A single command line can contain many filenames even though the operating system launches only one child. The kernel receives an argument vector (`argv`), not a string to split into words again. The utility decides whether an operand is a pathname, an option, or another special value. This is why discovery, framing, option handling, and authorization must be considered independently.

The practical contract for this file is strict: the input tree is a small, single-owner, synthetic tree, no external writers, no real confidential data, and only read-only content operations on source files. A separate evidence directory is used for output. A successful inventory must include every intended path exactly once, no excluded path, a correct content digest for each selected path, and unchanged input content. It does not prove an immutable filesystem snapshot or authorize the same commands on any other tree.

## 3. Select the intended files, not merely matching strings

General GNU syntax: `find [link-policy] starting-point... [global-options] expression`. In this course supply a literal, approved relative root such as `input/tree`. Avoid accidentally defaulting to `.` or broadening the search to `/`. The real options `-P`, `-H`, `-L` precede the starting points; global options such as `-maxdepth` and `-xdev` follow them. The expression contains tests, operators, and actions. `find -P input/tree -type f -name '*.txt' -print0` selects regular files whose final name matches the glob and emits NUL-terminated paths. Single quotes keep `*.txt` from being expanded by the shell in the current working directory. It is `find`, not the shell, that matches this glob against each basename. The glob can match a leading dot in GNU find; do not assume hidden files are excluded as they may be in a shell expansion or ripgrep default search.

| Component | Meaning | Important limitation |
|---|---|---|
| `-type f` | Test regular-file type according to link policy | Not a proof of future identity, readable contents, or file format |
| `-type d` | Test directory type | Does not itself prune or restrict traversal |
| `-type l` | Test symbolic-link type (use `-P` for ordinary link inspection) | Under dereferencing policies, target type may be tested instead |
| `-name '*.txt'` | Glob on basename | Extension does not prove actual content type |
| `-path 'input/tree/skip'` | Match the visited pathname against a glob | Starting-point spelling affects the compared string |
| `-print` | Emit a human-oriented newline-terminated pathname (display may be quoted on a terminal) | Not unambiguous machine framing |
| `-print0` | Emit exact pathname bytes followed by NUL | Not an authorization check or a text-line stream |
| `-maxdepth 2` | Visit root and entries at most two levels below it (GNU extension) | A wide shallow directory may still contain millions of entries |
| `-mindepth 1` | Do not apply tests or actions to root itself (GNU extension) | Still descend into root |
| `-xdev` | Do not descend into directories on a different filesystem | Not a security boundary; same-filesystem bind mounts can remain relevant |
| `-prune` | Stop descent at the current directory, evaluates true | Must be combined correctly with OR; ineffective with depth-first `-depth` |
| `-quit` | Stop the search early (GNU extension) | Not a complete inventory; pending batches and error behavior require care |

The root itself is depth zero. A file immediately under root is depth one; a file under a child directory is depth two. If a root path begins with a hyphen, using `--` alone does not reliably disambiguate GNU find's starting points from its expression. Prefix an approved relative name with `./` or use a known absolute path. Never let unknown names become find expressions. GNU `-files0-from FILE` supports a NUL list of starting points and can be combined with `-maxdepth 0` for inspection of those exact entries; an empty list means no starting points, not the current directory. This is implementation-specific; validate the list before using it, and do not assume duplicate visits or changes to the list during execution have defined semantics.

### 3.1 Expression evaluation and precedence

`find` evaluates an expression using Boolean logic. Adjacency of two tests/actions implies AND (`-a`); AND binds more strongly than OR (`-o`); negation `!` binds more strongly than AND. Parentheses explicitly change grouping. Quote or escape `(`, `)`, and when appropriate `!` at the shell layer. Pure tests may be optimized, but the logical meaning and short-circuit behavior must be preserved. An action also has a truth value and can be skipped by short-circuiting. Explicit actions help make intent unambiguous; do not rely on implicit printing when an execution action is present.

Consider the expression `-type f -name '*.txt' -o -name '*.log' -print0`. It means `(regular AND txt) OR (log AND print0)`. When the first branch is true, OR short-circuits and the print action is not reached. A directory named `something.log` could pass the second branch as well. The intended expression is `-type f \( -name '*.txt' -o -name '*.log' \) -print0`. For each entry:

| Entry | Regular? | txt or log? | Print in corrected expression? |
|---|---|---|---|
| `alpha.txt` regular file | yes | yes | yes |
| `note.log` regular file | yes | yes | yes |
| `link.txt` symbolic link under `-P` | no | yes | no |
| `nested` directory | no | no | no |

A correct filter after traversal is not necessarily a correct traversal policy. To exclude a directory *and everything below it*, use a prune expression: `-path 'input/tree/skip' -prune -o -type f -name '*.txt' -print0`. When the excluded directory is encountered, `-prune` returns true and the right branch is not evaluated; no descent occurs. When another entry is encountered, the left branch is false, and the right branch can select it. Group the left branch with `-type d` when only a directory should be pruned. Merely testing `! -path 'input/tree/skip'` excludes that directory entry, not its descendants. The scope is the root plus all allowed descendants, not the set of paths that happen to have a matching suffix.

## 4. NUL framing and safe filename representation

A Linux filename component can contain bytes other than NUL (`0x00`) and slash (`0x2f`), subject to filesystem-specific restrictions. A pathname uses slash as a component separator. Names can contain a tab, newline, spaces, quote marks, glob metacharacters, a leading hyphen, or bytes not valid in UTF-8. An ordinary text line is therefore not a universal pathname record. A newline-terminated list containing `input/names/line` + LF + `break.txt` is ambiguous: is it one filename containing LF, or two records? No amount of splitting by spaces fixes this. A NUL is prohibited inside a Linux pathname, so an actual NUL byte after each path is an unambiguous record terminator.

```text
name bytes: input/names/a.txt         17 bytes
record:     input/names/a.txt NUL    18 bytes
name bytes: input/names/line LF break.txt  26 bytes
record:     input/names/line LF break.txt NUL  27 bytes
combined list: 45 bytes, 2 NULs, 1 embedded LF
```

`find -print0` sends original bytes; `xargs -0` consumes records literally, without the normal quote and whitespace parser. `find -exec` bypasses serialization entirely and directly constructs argv. Do not pass NUL streams through command substitution: Bash variables cannot preserve embedded NULs. Do not use `for f in $(find ...)`: command substitution removes trailing newlines, shell word splitting changes boundaries, and unquoted results are subject to pathname expansion. Quoting the entire command substitution turns a list into one argument rather than preserving its records. Instead stream through NUL-aware tools or Bash `while IFS= read -r -d '' f; do ...; done < list.nul`. Here `IFS=` prevents trimming, `-r` preserves backslashes, and an empty `-d` means NUL in Bash. The loop should only consume a previously validated list: `read` can return failure for an unterminated final record. Do not silently ignore such a suffix when correctness requires complete framing.

A display and a machine representation serve different purposes. Use Bash `printf '%q\n' "$f"` to produce an escaped human preview of known names; it is not an invitation to evaluate the result with a shell. Use a fixed format, not a filename as the format. Keep raw NUL records in private evidence files, never dump unknown control bytes to a terminal. `wc -l` counts LF bytes, not NUL records. For this deliberately small manifest, `tr -cd '\000' < list.nul | wc -c` counts NULs; verify final framing and exact membership separately. `sort -z` sorts whole NUL-terminated records in GNU Coreutils. Set `LC_ALL=C` for reproducible byte ordering; sorting can normalize an unterminated suffix, so validate the final byte first. Do not use `sort -zu` when repeated paths are a data-quality error; it would hide multiplicity defects.

## 5. Traversal, link policy, permissions and containment

Use explicit `-P` (GNU default) to avoid dereferencing symbolic links during traversal. With `-P`, a directory symlink is itself a link, not an invitation to descend. `-H` follows symbolic links specified as starting points (not links found during descent); `-L` follows links during traversal and changes type tests and possibly the selected path set. Broken links and loops need error-aware handling. The exercises demonstrate `-H` and `-L` only on an explicitly known link within the private tree, never on an uncontrolled root. Link-following can duplicate the same underlying objects under different paths, reach unexpected directories or create loops. Do not use it merely to make a count larger.

A hard link is different: two paths can refer to one inode and both be regular files under `-P`. `-type f` does not deduplicate inodes. For a pathname inventory retain both paths; for an object inventory define a key such as device number plus inode number, within an appropriately stable snapshot. Inode numbers are not globally unique and can be reused. A content digest is yet another notion of identity: identical contents may reside in different inodes, and hashes should be interpreted according to the workflow's threat model. Do not remove a pathname just because another pathname has the same content. A manifest of file hashes does not capture permissions, ownership, link topology, directory membership or timestamps unless those are explicitly recorded and verified too.

Directory traversal generally requires search (execute) permission for access through components, plus read permission to enumerate names. A readable name is not proof the file content is readable. A child runs under its own ordinary process credentials inherited from the caller, subject to OS rules; `find` does not grant additional privileges. Do not use `sudo` to bypass a permission error. The proper response is to stop, investigate which authorized input failed, and obtain a corrected scope or approved access. A file can disappear or change between enumeration and use. Treat errors as completeness failures when constructing inventories. GNU `-ignore_readdir_race` changes reporting for particular disappearance cases; it is inappropriate when exact completeness is mandatory. A zero exit status cannot establish that an omitted directory was intended to be omitted.

`-xdev`, `-maxdepth`, pruning and explicit link policy reduce accidental scope but are not a sandbox. A maximum depth is not a limit on number of entries, bytes read, wall time, or memory. On real filesystems mounts, bind mounts, network storage, container volumes, hard links, external writers and permissions may affect identity and containment. Do not change a mount or permission policy to run the lesson. Restrict the root to a fresh locally owned workspace; apply resource admission and an external policy for larger tasks. Never run a root scan, `-delete`, recursive permission change, file move, destructive child command, or arbitrary user-supplied script in this lesson. All actions on source data are read-only.

## 6. Execute directly: per-file and batched actions

GNU `find -exec COMMAND fixed-arguments '{}' \;` invokes the command once for each pathname for which evaluation reaches the action. The shell must pass a literal semicolon (escape or quote it) instead of treating it as its own command separator. The braces stand for the pathname. In portable usage make `{}` a separate argument. GNU per-file replacement can occur within larger argument strings too, but that behavior is not portable and is not needed here. The child starts in the working directory where find started. It receives the pathname as a distinct argument. If you need one operation per file with unique side effects, per-file execution may fit the semantics, but this lesson restricts all source actions to inspection. The child exit code zero makes the action true; nonzero makes it false. Other actions joined by AND are skipped if it is false. Predicate failure does **not** necessarily cause GNU find's overall exit status to be nonzero.

`find -exec COMMAND fixed-arguments '{}' +` accumulates matched paths and invokes a child with multiple operands. Exactly one `{}` argument is used, immediately before `+`. GNU batches fit its argument-size budgeting and system restrictions; the actual batch size and number of invocations are implementation- and environment-dependent. The action itself is true while evaluating the expression; if a batch child fails, GNU find returns a nonzero exit status. Pending batches may not all execute on certain traversal errors. The overall status is not necessarily the raw child status. Do not use this form for a utility that only accepts one input or where multiple operands change meaning unexpectedly. `wc -c` changes its output when there are multiple operands; `sha256sum` supports one digest per operand, so it is suitable for the lab's explicit output contract. A worker must return nonzero for any failure that invalidates its batch. With a shell loop, returning only the status of the last successful operation can conceal earlier failure; check each operation and fail explicitly.

| Mode | Invocation unit | Working directory | Failure semantics (GNU) |
|---|---|---|---|
| `-exec CMD '{}' \;` | One selected pathname per invocation | Starting cwd | Child nonzero makes predicate false; overall status may still be zero |
| `-exec CMD '{}' +` | One or more selected paths per batch | Starting cwd | Predicate true; failing child batch makes overall status nonzero |
| `-execdir CMD '{}' \;` | One path | Containing directory | Per-file predicate truth as above |
| `-execdir CMD '{}' +` | Paths grouped within one containing directory | Containing directory | Batched failure as above; no cross-directory batches |
| `-print0` plus `xargs -0 -r` | Explicit stream, xargs-managed batches | xargs invocation cwd | Check both discovery and xargs; xargs maps child statuses |

The `+` action does not let you set a specific item-count batch cap the way `xargs -n` does. Neither form implies parallelism. Per-file execution has more process launches; batched execution is often more efficient for tools that accept multiple operands. For 1,000 paths and an illustrative 50-path batch capacity, an idealized batch count is ceil(1000/50) = 20, versus 1,000 launches. At a hypothetical 3 ms launch overhead, the avoided launch work is 980 × 3 = 2,940 ms. This is not a benchmark, and batching can have other memory and I/O costs. The real limit includes argument strings, terminators, fixed arguments, environment and OS constraints; revisit File 18. No command here attempts to exhaust limits. A small lab may fit into one batch, but do not build production correctness on one observed batch size.

### 6.1 `-execdir` and safe command resolution

`-execdir` changes the child's working directory to the directory containing each matched entry; GNU normally passes `./basename` operands. With `+`, one invocation contains paths from the same directory only. This can reduce some intermediate path-resolution race risks because the worker operates relative to a directory find has reached. It does not make the tree immutable or prevent a file from being replaced at the final component. A worker that writes a relative output such as `report.txt` would write in varying locations; this lesson instead prints to stdout and stores output from the outer shell. Use trusted executables and a trusted absolute PATH, not `.` or empty/relative path elements. GNU find rejects insecure PATH configurations for `-execdir`, even if you intended to run an absolute command. Absolute PATH entries also must not be writable by untrusted users. A fixed absolute executable path is preferable when known. The lab explicitly uses `/usr/bin:/bin` on a native GNU Linux environment and checks the required utilities before execution. Do not add a directory merely to silence the diagnostic; verify who controls it. BSD and other implementations can differ in exact syntax, diagnostics and availability.

### 6.2 Arguments are data, not shell code

A filename remains one argv element when passed directly through `-exec` or a correctly framed xargs stream. That does not ensure the child interprets it as a file. Use a supported child option terminator `--` and/or known path prefixes. A file named `-` can still be interpreted as stdin by some utilities after `--`; `./-` identifies a pathname instead. Use fixed output formats. If multiple statements are needed, pass paths as positional parameters to a constant shell program, not as interpolated source text. Example with a fixed Bash program: `find -P input/names -type f -exec bash -c 'for f do printf "%q\n" "$f"; done' worker '{}' +`. The `worker` string is the dummy `$0`; matched paths become `$1`, `$2`, and so on. `for f do` uses the positional parameter list. `"$@"` preserves argument boundaries; unquoted `$@` does not. Never insert `{}` inside a shell program text, use `eval`, source filenames as commands, or turn an AI-generated list into shell code. File 18 covers the analogous xargs boundary. Avoid a shell entirely when the child accepts the required operands directly.

## 7. Choose direct execution or a verified manifest

For a single simple, read-only action on a trusted fixed tree, direct `-exec ... +` avoids an intermediate file and preserves argv boundaries without serialization. A pipeline with `-print0` and `xargs -0 -r` is valuable when explicit batching, bounded concurrency, or an intermediate list is required. A persisted NUL manifest supports preview, independent membership comparison, retry of a controlled input list and provenance. It is not a list of open file descriptors. Re-running find after preview can select a different set; using the checked list ensures that the same pathname bytes are passed, but still does not freeze their targets or contents. For the lab, compare an independent expected set built from the known fixture with the discovered manifest. Then use exactly that accepted manifest, not an unreviewed fresh search, as the xargs input. Separately run the direct form to compare outputs while the private tree is stable. No user-facing operation may be destructive.

A strict bulk result contract has distinct gates:

1. **Discovery scope:** root and policy approved; explicit selection and depth; no unexpected traversal errors.
2. **Framing:** nonempty when required, maximum list size, final NUL, no empty pathname, multiplicity preserved.
3. **Semantic membership:** canonical sorted NUL list equals the independent expected list; excluded directories, symlinks and unexpected suffixes absent.
4. **Preview:** escaped names and count reviewed; no raw control bytes or confidential names; actual execution is read-only.
5. **Execution:** producer status and worker status checked; no hidden pipeline failures; worker receives distinct operands; no accidental stdin read on empty selection.
6. **Result:** exact count, exact filename/digest records and independent expected result, source checksums still match, no unexpected error diagnostics.
7. **Publication:** only a validated staged report can replace an accepted report in the private directory. Failed stages remain diagnostic evidence, not accepted output.

A successful no-match search is usually status 0 with empty output. Whether zero candidates is acceptable is a business rule. For this lab it is not. `xargs -0 -r` avoids running the child on empty input in GNU findutils; it does not prove the producer completed or that a nonempty manifest is valid. With Bash `set -o pipefail`, any nonzero pipeline component yields a nonzero pipeline status (the rightmost nonzero component). Immediately capture `PIPESTATUS` as an array for diagnostic component statuses; another command overwrites it. Without pipefail a successful final consumer can mask a failed producer. SIGPIPE from an early-closing consumer can also produce failure; a preview that intentionally stops is not a complete inventory. Do not blindly suppress any nonzero status. Distinguish a failed per-file predicate from failed traversal, failed worker batch, failed parser, failed write or invalid data contract. These are independent failure modes.

### 7.1 Time-of-check/time-of-use and resource boundaries

Between testing `-type f`, previewing a pathname, and opening it, a different process can replace a file or a parent directory, modify contents, insert a symlink or rename an entry. Neither NUL framing, `--`, a hash of the manifest, `-P`, nor `-execdir` is an immutable-snapshot guarantee. An attacker controlling a writable tree may exploit those gaps. Do not attempt to recreate a hostile race in this lesson. Use isolated or immutable input, trustworthy ownership, read-only snapshots where appropriate, and authorization outside the utility. A production service may need descriptor-relative opening and explicit symlink/containment policy, stable snapshots, per-file identity checks and a purpose-built security design. Simple shell prechecks such as `[[ -f $path && ! -L $path ]]` are useful diagnostics for a stable private tree but not race-proof. A digest describes bytes read, not necessarily a whole file at a single instant if it was modified concurrently. These limitations also apply to agent-generated commands: a generated search must be reviewed and scoped before execution.

Estimate work separately for traversal and content reads. If a tree has 20,000 visited entries and 500 selected files averaging 4 MiB, the selected content is about 2,000 MiB = 1.953125 GiB, even though the manifest may be only tens of KiB. At an assumed sustained 100 MiB/s, the ideal content-read time alone is 20 seconds; metadata latency, caches, hashing CPU, errors and other workloads can dominate. This is a hypothetical estimate. Do not generate that workload here. If the average pathname is 80 bytes, 500 NUL records would require about 40,500 bytes; each GNU zero-terminated SHA-256 text-mode digest record contains 64 hex bytes, two separator/marker bytes, the pathname bytes, and one NUL, yielding roughly 73,500 bytes. Exact sizes depend on actual names. A streaming producer limits intermediate retention but not worker memory, I/O, or number of processes; sorting a manifest may need additional memory and temporary storage. Use admission checks, private storage, and explicit caps. The lab's 4 KiB candidate budget, 8 KiB report budget, small fixed fixture and sequential workers are chosen instructional limits, not hard kernel-enforced resource quotas.

## 8. Compatibility and command selection reference

The guided sequence targets a GNU/Linux Bash environment with GNU findutils and GNU Coreutils. Check the installed versions and local `man find`, `man xargs`, `man sha256sum`, and `help read` before using the syntax elsewhere. POSIX `find -exec ... \;` and `-exec ... +` are established interfaces; NUL-delimited `-print0` and `xargs -0` appear in POSIX.1-2024, but older implementations may not support them. GNU `-execdir`, `-maxdepth`, `-mindepth`, `-files0-from`, `-quit`, `sort -z`, `sha256sum -z`, and Bash `%q`/`read -d` are not universally available as the same interfaces. BSD `find` supports several extensions, but verify your installed tool; BusyBox may have compile-time feature differences. On WSL, prefer a private native Linux filesystem for this exercise because mounted Windows directories may restrict names or differ in permissions, symlinks and metadata. Containers must use a non-root user and a private writable workspace, not an arbitrary host mount. This lesson does not require installing a package, connecting to the cloud, escalating privileges or changing system configuration.

| Requirement | Prefer | Why |
|---|---|---|
| One read-only operation for each file with independent predicate truth | Per-file `-exec` | Exact operand, simple control flow; separately validate failures |
| Same read-only multi-file utility over a stable tree | Batched `-exec` | Direct argv, fewer launches, batch failure status |
| Explicit argument count or checked replayable list | `-print0` then `xargs -0 -r -n N` | Explicit boundaries and batching policy |
| Child must operate relative to parent directory | `-execdir` | Directory-relative argv, trusted PATH required |
| Need line-content search with language/type filtering | ripgrep (File 07) or grep | Different search/ignore policy; choose deliberately |
| Parse CSV, JSON or YAML contents | Format-aware parser (later lessons) | A filename suffix is not schema validation |
| Untrusted changing tree, privileged mutation, transactional recovery | Purpose-built approved workflow | Shell search alone cannot establish these guarantees |

## 9. Guided practical sequence — preparation and admission

Run the following twelve blocks in order in the same fresh Bash session, from an approved user-owned directory on a native Linux filesystem. Each code block is executable; expected stdout is shown immediately after it. Do not paste the expected output. The shell is intentionally not using `set -e`: expected nonzero statuses are captured explicitly and unexpected failures use guards. Start a dedicated shell so `exit 1` terminates only that shell. If a gate fails, stop and investigate instead of continuing. Use a new workspace for a rerun, not an existing data tree. `umask 077` protects newly created evidence; it is not a sandbox. Check available space/inodes manually using the stored resource preflight before continuing beyond setup; the known fixture needs only a few KiB of content but allow at least 10 MiB free and 100 free inodes for all artifacts. The program does not enforce a filesystem quota or a hard memory limit. Inspect system limits only; no stress test. Do not create more than the small fixed fixture. The source tree must remain stable and private throughout all blocks. All names and content are synthetic. A brief non-root permission-denied fixture is created only in the evidence directory, and its mode is restored before checking the result.

### Guided block 01 — Create the known tree and record its initial state

```bash
if [[ $(id -u) -eq 0 ]]; then printf 'Use a non-root shell\n' >&2; exit 1; fi
export PATH=/usr/bin:/bin LC_ALL=C
for u in id find xargs bash wc sha256sum sort tr cmp tail head mktemp mkdir chmod ln stat df cat mv cp awk; do
  command -v "$u" >/dev/null || exit 1
done
[[ $(find --version) == *'GNU findutils'* && $(xargs --version) == *'GNU findutils'* && $(sort --version) == *'GNU coreutils'* ]] || exit 1
umask 077
set -o pipefail
lab=$(mktemp -d ./find-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir -p input/names input/tree/nested/deep input/tree/skip evidence || exit 1
{ df -Pk . && df -Pi .; } > evidence/resources.txt || exit 1
{ find --version; xargs --version; bash --version; sha256sum --version; } > evidence/environment.txt || exit 1
printf A > input/names/a.txt || exit 1
printf B > 'input/names/line
break.txt' || exit 1
printf 'aaa\n' > input/tree/alpha.txt || exit 1
printf 'd\n' > input/tree/-dash.txt || exit 1
printf 'two\n' > 'input/tree/two words.txt' || exit 1
printf 'line\n' > 'input/tree/line
break.txt' || exit 1
printf 'q\n' > "input/tree/quote'\".txt" || exit 1
printf 'b\n' > 'input/tree/back\slash.txt' || exit 1
printf 'h\n' > input/tree/.hidden.txt || exit 1
printf 'log\n' > input/tree/note.log || exit 1
printf 'bb\n' > input/tree/nested/beta.txt || exit 1
: > input/tree/nested/empty.txt || exit 1
printf 'g\n' > input/tree/nested/deep/gamma.txt || exit 1
printf 'p\n' > input/tree/skip/private.txt || exit 1
ln -- input/tree/alpha.txt input/tree/alias.txt || exit 1
ln -s -- alpha.txt input/tree/link.txt || exit 1
ln -s -- nested input/tree/dirlink || exit 1
ln -s -- absent input/tree/broken.txt || exit 1
find -P input -type f -exec sha256sum -- '{}' + > evidence/input.sha256 || exit 1
sha256sum -c --status evidence/input.sha256 || exit 1
printf 'regular paths=%s\n' "$(wc -l < evidence/input.sha256)"
printf 'setup ready\n'
```

Expected stdout:

```text
regular paths=15
setup ready
```

The manifest uses GNU checksum escaping for LF and backslash in filenames; `sha256sum -c` understands its own normal output format. Do not parse the normal manifest with a casual whitespace splitter. The line count here is a count of GNU checksum records, not arbitrary filenames; each escaped record occupies one line. Regular path count includes the hard link twice as two names. The resource and version files are evidence, not expected portable numeric output. Review `evidence/resources.txt` now. Draw this tree on paper: `input/names` has two one-byte files; `input/tree` has eight immediate `.txt` regular paths, one `.log`, two `.txt` paths in `nested`, one in `nested/deep`, and one in `skip`. It also has two link-to-existing-target entries and one broken link. Note which objects are hard links and which are symbolic links. No input is modified in subsequent exercises.

### Guided block 02 — Preserve the exact two-name NUL list and reproduce the roadmap demonstration

```bash
find -P input/names -type f -name '*.txt' -print0 > evidence/two.raw || exit 1
printf '%s\0' input/names/a.txt $'input/names/line\nbreak.txt' > evidence/two.expected || exit 1
sort -z evidence/two.raw > evidence/two.sorted || exit 1
cmp -s evidence/two.expected evidence/two.sorted || exit 1
printf 'NUL records=%s bytes=%s\n' "$(tr -cd '\000' < evidence/two.raw | wc -c)" "$(wc -c < evidence/two.raw)"
find -P input/names -type f -name '*.txt' -exec wc -c -- '{}' + | tail -n 1 || exit 1
xargs -0 -r -n 1 bash -c 'printf "%q\n" "$1"' worker < evidence/two.sorted || exit 1
```

Expected stdout:

```text
NUL records=2 bytes=45
2 total
input/names/a.txt
$'input/names/line\nbreak.txt'
```

The `wc -c` total is the original roadmap's small two-one-byte-file demonstration. This GNU build can fit the two short operands in one invocation; the `tail` result is not a general multi-batch protocol. On an environment that splits the invocation or formats `wc` differently, inspect actual output and use per-operand validation instead of assuming a universal total line. `tail` consumes the stream; the pipeline is checked with pipefail. Use `-print0` for the machine list and `%q` for display. Change the name of a new synthetic copy in the independent exercise and predict the byte count before running it.

### Guided block 03 — Verify operator precedence with explicit actions

```bash
find -P input/tree -maxdepth 1 -type f -name '*.txt' -o -name '*.log' -print0 > evidence/wrong.nul || exit 1
find -P input/tree -maxdepth 1 -type f \( -name '*.txt' -o -name '*.log' \) -print0 > evidence/right.nul || exit 1
printf 'ungrouped=%s grouped=%s\n' "$(tr -cd '\000' < evidence/wrong.nul | wc -c)" "$(tr -cd '\000' < evidence/right.nul | wc -c)"
xargs -0 -r printf '%s\n' < evidence/wrong.nul || exit 1
```

Expected stdout:

```text
ungrouped=1 grouped=9
input/tree/note.log
```

The intentionally incorrect expression runs only a read-only print action. The output is a counterexample to the assumption that OR automatically applies the final action to both branches. The corrected expression applies both the regular-file test and print action to either extension. The nine paths include a hidden regular file and a hard link; symlinks are excluded. The lone wrong-list record is known to be a simple name, so the fixed printf display is safe for this exact example only. Do not use newline output as a general path serialization.

### Guided block 04 — Bound depth, prune the excluded branch, and compare counts

```bash
find -P input/tree -type f -name '*.txt' -print0 > evidence/all.nul || exit 1
find -P input/tree -maxdepth 1 -type f -name '*.txt' -print0 > evidence/shallow.nul || exit 1
find -P input/tree -xdev -maxdepth 2 \( -type d -path 'input/tree/skip' -prune \) -o \( -type f -name '*.txt' -print0 \) > evidence/bounded.raw || exit 1
find -P input/tree -mindepth 2 -maxdepth 2 \( -type d -path 'input/tree/skip' -prune \) -o \( -type f -name '*.txt' -print0 \) > evidence/mindepth.nul || exit 1
# mindepth prevents the prune at depth 1; skip/private.txt can appear.
for kind in all shallow bounded.raw mindepth; do
  case $kind in bounded.raw) file=evidence/bounded.raw;; *) file=evidence/$kind.nul;; esac
  count=$(tr -cd '\000' < "$file" | wc -c) || exit 1
  printf '%s=%s\n' "$kind" "$count"
done
```

Expected stdout:

```text
all=12
shallow=8
bounded.raw=10
mindepth=3
```

The fourth command is deliberately a **counterexample**, not the accepted policy. With `-mindepth 2`, the prune action is not evaluated at the shallower excluded directory; its file can be visited. This is why testing a correct-looking expression with the wrong global options matters. The actual accepted policy is the third expression: explicit root, `-P`, same-filesystem descent, maximum depth two, prune `skip`, regular `.txt` paths only. No external filesystem is mounted for this test; `-xdev` is configured but no cross-device experiment is performed. Validate exact set, not just count, in block 09.

### Guided block 05 — Distinguish symlink traversal from hard-link identity

```bash
find -P input/tree/dirlink -type f -print0 > evidence/p.nul || exit 1
find -H input/tree/dirlink -type f -print0 > evidence/h.nul || exit 1
find -L input/tree/dirlink -type f -print0 > evidence/l.nul || exit 1
find -P input/tree -maxdepth 1 -type l -print0 > evidence/links.nul || exit 1
for kind in p h l links; do
  count=$(tr -cd '\000' < "evidence/$kind.nul" | wc -c) || exit 1
  printf '%s=%s\n' "$kind" "$count"
done
left=$(stat -c '%d:%i' input/tree/alpha.txt) || exit 1
right=$(stat -c '%d:%i' input/tree/alias.txt) || exit 1
[[ $left == "$right" ]] || exit 1
printf 'hard links: distinct paths, same device and inode\n'
```

Expected stdout:

```text
p=0
h=3
l=3
links=3
hard links: distinct paths, same device and inode
```

`-H` and `-L` are limited here to a known starting-point link with an entirely controlled target. Its three files include the deeper gamma file. The equal result does not imply equivalent policies in a general tree; the independent exercise creates a nested symlink to demonstrate the difference. The broken link is included in the `-P -type l` list, not dereferenced. The inode comparison is exact in this private fixture; do not assume a hard link can cross devices.

### Guided block 06 — Compare per-file and grouped direct argv construction

```bash
find -P input/names -type f -exec bash -c 'printf "%s\n" "$#"' worker '{}' \; > evidence/per.calls || exit 1
find -P input/names -type f -exec bash -c 'printf "%s\n" "$#"' worker '{}' + > evidence/batch.calls || exit 1
printf 'per-file launches=%s items=%s\n' "$(wc -l < evidence/per.calls)" "$(awk '{n+=$1} END{print n+0}' evidence/per.calls)"
printf 'grouped launches=%s items=%s\n' "$(wc -l < evidence/batch.calls)" "$(awk '{n+=$1} END{print n+0}' evidence/batch.calls)"
find -P input/names -type f -exec bash -c 'printf "%s\0" "$@"' worker '{}' + | sort -z > evidence/direct.nul || exit 1
cmp -s evidence/direct.nul evidence/two.expected || exit 1
printf 'direct argv matches independent list\n'
```

Expected stdout:

```text
per-file launches=2 items=2
grouped launches=1 items=2
direct argv matches independent list
```

The fixed Bash program prints its positional-argument count, not OS `argc`. The one grouped launch is an observed small-fixture behavior; the correctness requirement is two received paths in total, preserving boundaries, regardless of actual batch count. The AWK sum is a reuse of File 17, not a new aggregation lesson. No path is evaluated as program text. The direct stream sorted at the end proves the same exact path bytes were passed by the `+` form.

### Guided block 07 — Observe execdir's working-directory and PATH rules

```bash
PATH=/usr/bin:/bin find -P input/tree -maxdepth 2 \( -type d -path 'input/tree/skip' -prune \) -o \( -type f -name '*.txt' -execdir /bin/bash -c '
  for f do [[ $f == ./* && -f $f && ! -L $f ]] || exit 8; done
  printf "%s:%s\n" "${PWD##*/}" "$#"
' worker '{}' + \) > evidence/execdir.calls || exit 1
awk -F: '{n[$1]+=$2} END {for (d in n) printf "%s:%d\n",d,n[d]}' evidence/execdir.calls | sort || exit 1
if PATH=.:/usr/bin:/bin find -P input/names -type f -execdir /bin/bash -c 'printf unexpected' worker '{}' + > evidence/unsafe-path.out 2> evidence/unsafe-path.err; then
  exit 1
else
  bad_path_rc=$?
fi
[[ $bad_path_rc -ne 0 && ! -s evidence/unsafe-path.out && -s evidence/unsafe-path.err ]] || exit 1
printf 'relative PATH rejected\n'
```

Expected stdout:

```text
nested:2
tree:8
relative PATH rejected
```

The helper runs only fixed read-only tests and stdout output. Each batch is local to its containing directory and each operand is `./`-prefixed. The output sums items by containing-directory name and sorts the totals because directory visitation, batch boundaries and flush order are not a contract. Inspect `evidence/execdir.calls` for actual batches; even in a tiny tree, traversal between directories can flush a pending batch. The totals are fixed for this fixture, not the number of invocations. The invalid PATH test is a controlled admission failure: the absolute child is fixed and the private tree contains no executables that would be chosen; no attack command is executed. The nonzero status and lack of child stdout are checked; inspect the private diagnostic. Do not weaken PATH restrictions.

### Guided block 08 — Distinguish predicate failure, batch failure, and a valid empty selection

```bash
if find -P input/names -type f -exec /bin/bash -c 'exit 7' worker '{}' \; -print0 > evidence/false.nul; then per_rc=0; else per_rc=$?; fi
if find -P input/names -type f -exec /bin/bash -c 'exit 7' worker '{}' + > evidence/badbatch.out; then batch_rc=0; else batch_rc=$?; fi
if find -P input/names -type f -name '*.absent' -print0 > evidence/none.nul; then none_rc=0; else none_rc=$?; fi
[[ $per_rc -eq 0 && $batch_rc -ne 0 && $none_rc -eq 0 && ! -s evidence/false.nul && ! -s evidence/none.nul ]] || exit 1
printf 'per-file false: find=%s selected-after-action=0\n' "$per_rc"
printf 'batch failure: find=%s\n' "$batch_rc"
printf 'no match: find=%s records=0\n' "$none_rc"
xargs -0 -r bash -c 'printf unexpected' worker < evidence/none.nul > evidence/no-worker.out || exit 1
[[ ! -s evidence/no-worker.out ]] || exit 1
printf 'empty xargs input: no child\n'
```

Expected stdout:

```text
per-file false: find=0 selected-after-action=0
batch failure: find=1
no match: find=0 records=0
empty xargs input: no child
```

The child exits 7 in both failure demonstrations. Per-file predicate false skips the subsequent print action, but find can still report a successful traversal. Batch failure changes find's overall status, and the exact nonzero code is an observation of GNU 4.10.0. Do not assume the child's exit code is passed through. A no-match result also yields zero status, but the business contract for the final inventory requires ten paths. Using xargs `-r` on empty input suppresses the child; it cannot decide whether no matches were acceptable. The intentional failures perform no file mutation.

## 10. Guided practical sequence — exact discovery and checked checksum report

We will now use the accepted boundary expression from block 04. The independent specification is ten explicit pathname strings: the eight immediate regular `.txt` paths including the hard link and hidden file, plus `nested/beta.txt` and `nested/empty.txt`. Neither `skip/private.txt` nor `nested/deep/gamma.txt` belongs to this scope. No symlinks or `.log` files qualify. The empty file is valid and must not disappear merely because its size is zero. There are 28 content bytes across the ten selected pathname operands (the hard-linked content is read under both names). The list contains 10 NUL terminators. Two selected filenames contain LF or backslash, which need escaping in GNU ordinary checksum records; quotes and spaces also matter to other parsers. The digest of an empty file is valid. Validate the selection before opening files for the checksum report. Output is intentionally GNU zero-terminated SHA-256 records, not an assumed CSV table or newline-separated list.

### Guided block 09 — Validate framing, exact membership, and preview

```bash
expected=(input/tree/alpha.txt input/tree/-dash.txt 'input/tree/two words.txt' $'input/tree/line\nbreak.txt' "input/tree/quote'\".txt" 'input/tree/back\slash.txt' input/tree/.hidden.txt input/tree/alias.txt input/tree/nested/beta.txt input/tree/nested/empty.txt)
printf '%s\0' "${expected[@]}" | sort -z > evidence/expected.nul || exit 1
find -P input/tree -xdev -maxdepth 2 \( -type d -path 'input/tree/skip' -prune \) -o \( -type f -name '*.txt' -print0 \) > evidence/candidates.raw 2> evidence/discovery.err || exit 1
[[ -s evidence/candidates.raw && ! -s evidence/discovery.err ]] || exit 1
raw_bytes=$(wc -c < evidence/candidates.raw) || exit 1
[[ $raw_bytes -le 4096 ]] || exit 1
printf '\0' > evidence/nul-byte || exit 1
tail -c 1 evidence/candidates.raw > evidence/last-byte || exit 1
cmp -s evidence/last-byte evidence/nul-byte || exit 1
sort -z evidence/candidates.raw > evidence/candidates.nul || exit 1
cmp -s evidence/candidates.nul evidence/expected.nul || exit 1
count=$(tr -cd '\000' < evidence/candidates.nul | wc -c) || exit 1
[[ $count -eq 10 ]] || exit 1
while IFS= read -r -d '' f; do
  [[ -n $f && $f == input/tree/* && -f $f && ! -L $f && -r $f ]] || exit 1
  printf '%q\n' "$f" || exit 1
done < evidence/candidates.nul > evidence/preview.txt
[[ $(wc -l < evidence/preview.txt) -eq 10 ]] || exit 1
printf 'validated candidates=%s bytes=%s\n' "$count" "$raw_bytes"
cat evidence/preview.txt || exit 1
```

Expected stdout:

```text
validated candidates=10 bytes=241
input/tree/-dash.txt
input/tree/.hidden.txt
input/tree/alias.txt
input/tree/alpha.txt
input/tree/back\\slash.txt
$'input/tree/line\nbreak.txt'
input/tree/nested/beta.txt
input/tree/nested/empty.txt
input/tree/quote\'\".txt
input/tree/two\ words.txt
```

The expected array is a specification from the fixture, not generated from the same find output. Canonical sorting permits comparison without relying on visitation order; duplicates remain and fail exact comparison. The final-byte gate prevents sorting from concealing a missing final NUL. The explicit list also rejects empty records, wrong paths and extra paths. The per-path test is an additional diagnostic for the stable private tree, not race protection. Read the preview and confirm all ten names manually before continuing. The preview remains escaped text; do not replay it as code. The actual subsequent command consumes `evidence/candidates.nul` directly. Note that the byte count is the sum of pathname lengths plus one NUL for each, not the sum of content bytes. The count check and byte check are separate.

### Guided block 10 — Execute both batching methods and compare exact digest records

```bash
stage=$(mktemp evidence/report.stage.XXXXXX) || exit 1
# Batch count is at most three path operands, sequential workers.
xargs -0 -r -n 3 sha256sum -z -- < evidence/candidates.nul | sort -z > "$stage" || exit 1
find -P input/tree -xdev -maxdepth 2 \( -type d -path 'input/tree/skip' -prune \) -o \( -type f -name '*.txt' -exec sha256sum -z -- '{}' + \) | sort -z > evidence/direct-report.nul || exit 1
sha256sum -z -- "${expected[@]}" | sort -z > evidence/expected-report.nul || exit 1
cmp -s "$stage" evidence/expected-report.nul || exit 1
cmp -s "$stage" evidence/direct-report.nul || exit 1
report_count=$(tr -cd '\000' < "$stage" | wc -c) || exit 1
report_bytes=$(wc -c < "$stage") || exit 1
[[ $report_count -eq 10 && $report_bytes -le 8192 ]] || exit 1
sha256sum -c --status evidence/input.sha256 || exit 1
printf 'digest records=%s bytes=%s\n' "$report_count" "$report_bytes"
printf 'manifest replay and direct batch agree\n'
```

Expected stdout:

```text
digest records=10 bytes=901
manifest replay and direct batch agree
```

`sha256sum -z` writes an unescaped filename and NUL terminator, even for a newline-containing pathname. Each record consists of 64 hex characters, a space and mode marker (space in this GNU default), pathname and NUL. Sorting complete digest records gives deterministic ordering by digest then pathname, not by pathname alone. Do not pass this binary-framed report to `sha256sum -c` expecting the ordinary escaped line-oriented protocol; it is a distinct format. The `expected-report` uses the explicit known path list and a trusted utility to verify membership and worker equivalence, not an independent cryptographic implementation. An independent verifier can compute SHA-256 from the known fixture content bytes and compare the complete binary records; that is an independent task below. The identical checksums for `alias.txt` and `alpha.txt` are expected; their two pathname records must remain. `xargs -n 3` ideally launches four batches (3,3,3,1); argument-size limits may reduce batch sizes. The two execution forms agree only under the lab's stable-tree assumption. The report is still staged and not published yet.

### Guided block 11 — Detect incomplete discovery and permission errors

```bash
# First root is real and second root deliberately does not exist.
find -P input/names input/no-such-root -type f -print0 2> evidence/missing-root.err | xargs -0 -r sha256sum -z -- | sort -z > evidence/partial.nul
parts=("${PIPESTATUS[@]}")
[[ ${parts[0]} -ne 0 && ${parts[1]} -eq 0 && ${parts[2]} -eq 0 && -s evidence/partial.nul && -s evidence/missing-root.err ]] || exit 1
printf 'failed discovery pipeline=%s,%s,%s partial-records=%s\n' "${parts[0]}" "${parts[1]}" "${parts[2]}" "$(tr -cd '\000' < evidence/partial.nul | wc -c)"
mkdir evidence/denied || exit 1
printf 'synthetic\n' > evidence/denied/only.txt || exit 1
chmod 000 evidence/denied || exit 1
if find -P evidence/denied -type f -print0 > evidence/denied.nul 2> evidence/denied.err; then denied_rc=0; else denied_rc=$?; fi
chmod 700 evidence/denied || exit 1
[[ $denied_rc -ne 0 && -s evidence/denied.err ]] || exit 1
printf 'permission error: find=%s; mode restored\n' "$denied_rc"
```

Expected stdout:

```text
failed discovery pipeline=1,0,0 partial-records=2
permission error: find=1; mode restored
```

The first root yielded two digest records, then discovery of the missing root failed. Downstream workers succeeded, so relying only on the final command's status would falsely accept the incomplete report. `PIPESTATUS` is captured immediately after the pipeline. Do not use a known-failing pipeline without explicitly handling it, as this exercise does. The diagnostic files contain only known synthetic names. The permission demonstration must run non-root and restores its private directory mode before asserting the expected error. If the filesystem or credentials do not enforce the expected mode, stop and investigate; never change real file permissions. A successful consumer cannot repair an incomplete producer. A partial file is not necessarily empty; never publish by merely testing `-s`.

### Guided block 12 — Publish only the accepted report and preserve it on rejection

```bash
# Recheck the staged artifact immediately before publication.
cmp -s "$stage" evidence/expected-report.nul || exit 1
[[ $(tr -cd '\000' < "$stage" | wc -c) -eq 10 ]] || exit 1
sha256sum -c --status evidence/input.sha256 || exit 1
[[ ! -e evidence/report.nul && ! -L evidence/report.nul ]] || exit 1
mv -T -- "$stage" evidence/report.nul || exit 1
sha256sum -- evidence/report.nul > evidence/accepted.sha256 || exit 1
# A second proposed result is deliberately incomplete; do not publish it.
failed_stage=$(mktemp evidence/rejected.stage.XXXXXX) || exit 1
cp -- evidence/partial.nul "$failed_stage" || exit 1
if cmp -s "$failed_stage" evidence/expected-report.nul; then exit 1; fi
sha256sum -c --status evidence/accepted.sha256 || exit 1
sha256sum -c --status evidence/input.sha256 || exit 1
printf 'accepted records=%s\n' "$(tr -cd '\000' < evidence/report.nul | wc -c)"
printf 'rejected partial report; accepted hash unchanged\n'
printf 'original content hashes verified\n'
```

Expected stdout:

```text
accepted records=10
rejected partial report; accepted hash unchanged
original content hashes verified
```

The temporary output and final output are in the same private directory. On a normal same-filesystem Linux rename this gives atomic name publication, not a guarantee of crash durability or transactional consistency with a separate checksum file. `mv -T` is GNU-specific and treats the destination as a file path rather than an implicit directory target. The precheck refuses an existing or dangling destination, but is not race-proof; the directory is single-owner and stable. Do not adapt this to a shared directory or claim no-clobber atomicity under concurrency. The rejected partial stage remains diagnostic evidence, not an accepted result. The accepted checksum verifies that the old result was preserved, and the original fixture manifest verifies original content at the time of checking; neither proves no temporary changes occurred in between. We introduce this small staging pattern here for bulk processing; full atomic publication, recovery and idempotency belong to File 37.

## 11. Interpret the result and independently verify the calculations

A pathname inventory is a multiset of pathname records with an intended uniqueness contract: ten selected names, all distinct, each with exactly one digest. The source has fifteen regular path entries (including the two separate roadmap demo files), three symlinks and the directory structure described earlier. The selected set excludes five regular paths: the two files under `input/names`, `note.log`, `nested/deep/gamma.txt` and `skip/private.txt`. A hard-link alias is intentionally included. A naive unique-content count would be smaller than the pathname count and would violate the contract.

The following table computes the selected manifest size by bytes, not display characters. Each path begins with `input/tree/` (11 bytes), and all fixture name characters are ASCII including the literal newline, backslash and quote characters. The NUL adds one byte per record. Use `printf '%s' "$path" | wc -c` to validate length for each known path if your prediction differs. Do not infer length from `%q` display.

| Relative suffix | Suffix bytes | Full path bytes | Content bytes |
|---|---:|---:|---:|
| `alpha.txt` | 9 | 20 | 4 |
| `-dash.txt` | 9 | 20 | 2 |
| `two words.txt` | 13 | 24 | 4 |
| `line` + LF + `break.txt` | 14 | 25 | 5 |
| `quote` + single quote + double quote + `.txt` | 11 | 22 | 2 |
| `back` + backslash + `slash.txt` | 14 | 25 | 2 |
| `.hidden.txt` | 11 | 22 | 2 |
| `alias.txt` | 9 | 20 | 4 |
| `nested/beta.txt` | 15 | 26 | 3 |
| `nested/empty.txt` | 16 | 27 | 0 |
| Total | 121 | 231 | 28 |

The manifest length is 231 + 10 = 241 bytes. A GNU zero-terminated digest record adds 64 hex bytes and two separator/marker bytes to each original NUL record; thus the total report size is 241 + 660 = 901 bytes. Compare your independent result to the actual `wc -c` from blocks 09 and 10. A mismatch is a defect to investigate, not a reason to force the arithmetic to match. Note that the total data read may count the hard-linked file twice; physical allocation on disk is another metric entirely. The source's empty file contributes zero content bytes but a nonzero pathname record and a full checksum record. A report of 10 records alone does not prove all ten correct names or hashes; two wrong records could compensate for missing ones. Compare exact bytes and verify independently.

### 11.1 Evidence and reproducibility contract

Keep the fixed source-generation procedure, tool versions, C locale, traversal policy and exact manifest together. Save `resources.txt`, `environment.txt`, `input.sha256`, `expected.nul`, `candidates.nul`, escaped `preview.txt`, `report.nul`, `accepted.sha256`, and diagnostics under `evidence/`. Inspect only known text evidence directly; a NUL report requires a byte-aware viewer or parser. To re-create the report, start a fresh workspace and repeat the exact fixture and policy. The relative root spelling, locale, tool syntax and content must agree; inode numbers and traversal order may change across workspaces. Compare the canonical manifests and reports, not absolute temporary paths or timestamps. Record producer and worker exit statuses in a real workflow, and never mark a failed-stage output as valid. Normal source checksum files describe content only; add explicit metadata and link policy evidence if your application needs those properties. Do not attach raw names or contents from confidential environments to a public log or send them to an external service.

## 12. Engineering applications and trade-offs

**Software engineering:** identify an explicit authorized set of source fixtures, compare file checksums or inspect license headers using the correct parser. Repository tools such as ripgrep can obey ignore rules that find does not automatically consult. An inventory policy must say whether hidden files, ignored paths and generated outputs are included. Do not treat all files under a repository as trusted executables.

**Data engineering:** a partitioned data delivery often has a known manifest from an upstream producer. Discover only the expected partition root, compare exact names, inspect sizes and verify content checksums before ingestion. A path that ends in `.csv` may still have a malformed schema or quoting; use a format-aware reader later. The shell inventory proves file-level scope and content-read results, not row-level data correctness.

**DevOps, SRE and platform engineering:** compare deployed artifacts with an approved manifest in a controlled, read-only directory. A live log tree may rotate during traversal, so a changing tree can invalidate completeness. Use the appropriate log ingestion or snapshot mechanism rather than silently ignoring disappearance. Limit process launches, memory and I/O, and preserve structured diagnostics. Never scan all host mounts or perform broad changes to ownership or permissions to make a report succeed.

**ML and MLOps:** build a dataset artifact manifest or identify missing shards and duplicate-content candidates without deleting them. Distinct dataset paths with equal digests can be intentional; label conflict and leakage checks require semantic analysis, not just inode or hash comparison. Validate training/evaluation split membership explicitly. Large models and datasets require I/O and storage planning; avoid launching a separate expensive process per shard when a multi-operand worker is appropriate.

**Generative AI, agentic systems, backend and AI infrastructure:** a model-generated tool request might propose a root, filename pattern, or worker. Treat those as untrusted data. Validate an allowlisted root and fixed read-only executable outside the model, enforce a resource budget and approval policy, and retain the actual execution evidence. `find` is not a sandbox, a permissions broker, a distributed inventory service or an agent authorization layer. Never feed model output directly to a shell. A cloud job may read from an object store rather than a local filesystem; use object-store inventory and consistency guarantees appropriate to that environment instead of assuming Unix pathname semantics. No cloud service, API, or paid compute is required for these exercises.

The main trade-offs are number of processes versus per-batch resource usage; live traversal convenience versus manifest reviewability; speed versus exact verification; relative-directory execution versus predictable output paths; portability versus GNU extensions; and coarse scope controls versus true containment. Use the simplest mode that fulfills a declared contract. If a utility's multiple-operand behavior differs, change the worker or choose per-file execution with explicit status collection. A bigger batch is not automatically better. Measure on authorized representative data only after correctness and failure handling are established.

## 13. Troubleshooting and common mistakes

| Symptom | Likely cause | Diagnostic and correction |
|---|---|---|
| `paths must precede expression` | Shell expanded glob or a starting point looks like an expression | Quote the glob; use fixed root or `./` prefix; inspect argv |
| Missing `.txt` names when adding OR | Implicit AND binds more tightly; action short-circuited | Group alternative predicates before the action; reproduce with block 03 |
| Excluded directory's files still appear | Filter excluded only the directory, or `-mindepth`/`-depth` prevented prune | Inspect depth and logical branch; use correct explicit prune expression |
| Search reaches linked subtree unexpectedly | `-L` or a symlink starting point with `-H` | Use explicit `-P` and approved root; inspect links without dereference |
| Filename splits or loses quotes | Newline list or ordinary xargs parsing | Use direct argv or actual NUL records; avoid command substitution |
| `wc -l` gives wrong number of paths | Counts LF not NUL | Validate framing then count NULs |
| An operand looks like an option | Leading hyphen or child-specific grammar | Use supported `--` and trusted path prefix; inspect child contract |
| `-exec` syntax error | Missing literal terminator or misplaced `{}` | Pass quoted braces and literal `\;`, or exactly one `{}` before `+` |
| File-by-file command failure but find status 0 | False predicate is not a traversal error | Use a worker/result contract and suitable batch form; verify all results |
| `-execdir` refuses PATH | Relative, empty or dot PATH element | Use vetted absolute PATH directories, never weaken the safety check |
| Child cannot open relative report path | `-execdir` changes cwd | Keep output via outer-shell redirection; use explicit approved paths |
| Report exists after error | Partial output from producer, worker or write | Check components and validate before publication; retain diagnostic stage |
| Empty output with status 0 | Legitimate no match, false action or no worker on empty list | Compare expected selection, not just status; apply business emptiness rule |
| Checksums match but input set changed | Content digest or path subset is not whole-tree metadata evidence | Compare exact manifest and required metadata; use stable source/snapshot |
| Too many launches or long runtime | Per-file worker overhead, broad traversal, slow storage | Bound root/depth, use appropriate batching, measure safely; don't increase privilege |

When diagnosing, first preserve original evidence. Check exact root, current directory, implementation/version, link policy, expression grouping, stderr and status. Reproduce on the smallest synthetic tree that exhibits the problem. Confirm expected records independently before changing a command. If a tool behaves differently on your OS, document the mismatch rather than forcing the expected output. A permission error is not an instruction to elevate. No destructive remediation or uncontrolled recursion is authorized by this lesson.

## 14. Independent exercises (no complete solutions)

Create a new private synthetic workspace and produce an evidence bundle; use the same non-root, no-network and no-destructive-work constraints. For each exercise write your prediction before running the command, preserve the command and exact status, and compare the result with a separately constructed expectation. Keep total additional files below 50 and content below 64 KiB. Use read-only workers and sequential batches; do not introduce extra concurrency, special device files, real mount experiments or adversarial filesystem races. Use new named fixture directories instead of deleting the existing ones. The exercises intentionally leave implementation choices to you.

| ID | Task | Acceptance evidence |
|---|---|---|
| I01 | Re-create the two-one-byte-file example with a different newline-containing filename and one containing a tab. Predict exact NUL-list bytes and distinguish LF counts from file counts. | Independent byte calculation, exact sorted NUL list, correct content total, escaped preview |
| I02 | Create a small tree with `.txt`, `.log`, a directory ending `.log`, hidden file and nonmatching file. Compare ungrouped and grouped Boolean expressions. | Per-entry truth table and exact selected names; explain the incorrect branch |
| I03 | Add a nested excluded branch at depth one and a deeper included path. Compare depth-only restriction, directory filtering and pruning; demonstrate the `-mindepth` trap. | Exact path sets for each policy and a written explanation of why the excluded subtree is not visited under the chosen policy |
| I04 | Create a known symlink to a directory with a nested symlink pointing to another private directory. Avoid loops. Compare `-P`, `-H`, and `-L` on an explicit approved starting point. | Predicted and actual NUL path sets, explain where `-H` and `-L` diverge; no external path reached |
| I05 | Add a hard-link alias and a separately created file with equal content. Define pathname, inode and content-identity contracts. | Correct counts for three notions of identity; preserve all names in the pathname report |
| I06 | Compare per-file `-exec`, batched `-exec`, and `xargs -n 2` using a fixed harmless worker. Include a leading-hyphen name, literal quotes and a backslash. | Exact reconstructed argv records, per-launch item counts, no option injection or shell evaluation |
| I07 | Use `-execdir` with two directories and compare its cwd and operands to direct `-exec`. Test an insecure PATH only with a fixed absolute harmless child in the private directory. | Local batch grouping, escaped operands, rejected PATH status and no child output on rejection |
| I08 | Produce both a deliberately false per-file predicate and failed batch worker. Include no-match success and an invalid starting root. | Separate status/output table for all four cases; no failed result accepted |
| I09 | Build a checked NUL manifest and test five altered copies: missing record, duplicate record, extra wrong path, empty record, missing final NUL. | All five rejected before worker invocation; original manifest unchanged; no silent deduplication |
| I10 | Build a complete read-only digest inventory for a new small tree. Independently predict all path bytes and digest records from the known synthetic bytes (use a trusted independent hashing implementation if available, or explicitly distinguish known-input manual verification from tool equivalence). Inject a missing-root producer failure and preserve the accepted report. | Exact set, framing, counts, byte size, content-integrity checks, component statuses, verified prior report hash, explicit limitations |

For I10, design your own selection policy (root, depth, extension, excluded directory, link policy and expected count). Do not reuse the guided expected path array as a solution to your new fixture. If using a separate implementation such as Python's standard hashing library, treat that as an optional verifier only; Python programming is not a prerequisite here. Verify at least a few known file contents individually using a trusted independent method. Explain why using the same `find` expression twice is not an independent selection oracle. If you cannot perform an independent cryptographic calculation, state the limitation rather than claiming one. Your evidence must be enough for another engineer to reproduce the report and understand why failed output was rejected.

## 15. Knowledge consolidation and mastery gate

Answer these without AI or copying the commands. Use a scratchpad and the local manual only after attempting your own explanation. Explain the mechanism in your own words and defend the safety decisions; command memorization alone does not demonstrate mastery.

1. What is the difference between an entry visited by find, a selected pathname, and an actual opened file object?
2. Why must a glob such as `*.txt` be quoted in a find expression? How is it different from a regex?
3. Draw the Boolean parse of `-type f -name '*.txt' -o -name '*.log' -print0`. Which entries actually reach the action?
4. Explain how `-prune` and OR work together, and why `-mindepth` can interfere.
5. Explain the meaning of depth zero, depth one, `-xdev`, and why none establishes containment by itself.
6. Contrast `-P`, `-H`, and `-L`, including a symbolic link supplied as the starting point.
7. Why can two regular paths have the same device/inode pair? Why might two other files have the same digest but different inodes?
8. Why cannot a newline-separated list uniquely encode every legal Linux pathname? Why is NUL suitable?
9. Why is `for f in $(find ...)` not correct? Why does quoting the whole substitution not solve the problem?
10. Explain both parsers' roles in the sequence `find ... -print0` and `xargs -0 ... --`. What risks remain?
11. Contrast per-file `-exec ... \;` and batched `-exec ... +`. What happens when a worker returns nonzero?
12. Why does a `-execdir` batch contain only same-directory files? What can a relative PATH element cause?
13. Why must a constant shell program take paths through positional parameters rather than incorporating them into program text?
14. If 700 paths fit an idealized 35 per launch, how many launches are predicted? What could invalidate the prediction?
15. Suppose a manifest contains 120 NUL-terminated path records with 6,000 pathname bytes total. What is the manifest size and the size of the GNU zero-terminated checksum report?
16. In a three-command pipeline, component statuses are 1, 0, 0 and the report has records. Why is the report not accepted?
17. Why check the raw final NUL before sorting, and why avoid `sort -zu` for exact inventory validation?
18. Explain the time-of-check/time-of-use gap after a successful preview. What stronger guarantees would a production workflow need?

Self-check after answering: Q14 idealized result is 20 launches, subject to size limits and command semantics. Q15 is 6,120 manifest bytes and 14,040 report bytes (add 120 × 66); Q16 fails discovery even though consumers succeeded. For conceptual questions, compare your explanation against the relevant lesson sections, not against a memorized one-liner. If you cannot explain the distinction between action truth and process status, redo blocks 08 and 11 before proceeding. If you cannot preserve exact pathname bytes, redo blocks 02, 06 and 09. If your prune result is wrong, draw the evaluation of each directory and check global depth settings before modifying the command.

**Proposed file-level mastery criteria:** correctly explain at least 15 of the 18 reasoning questions, complete all ten independent tasks, and pass every mandatory safety and correctness gate: exact NUL framing and membership, no out-of-scope file, no unsafe shell interpolation or destructive command, explicit worker and discovery error handling, independent count/content validation, preserved source and accepted report on failure. In an unseen small private tree, demonstrate the full read-only batch workflow without AI-generated commands, then explain why it is not a security sandbox. If a safety or correctness gate fails, repeat the relevant exercise and recheck before advancing regardless of the knowledge score. This is a learning recommendation, not the module's final assessment or a claim that mastery has occurred.

## 16. Cleanup, boundaries and next lesson

Retain the small private workspace and evidence until you have completed the independent review. Identify its exact location using `pwd -P`, inspect your evidence and compare hashes. When no longer needed, use your normal approved user-level file-management procedure after individually confirming the dedicated lab directory and its contents. No bulk deletion, recursive permission operation, or live-tree cleanup is part of this lesson. Do not run commands on a path derived from an untrusted manifest. If a permission test was interrupted, restore only the specifically created `evidence/denied` directory after verifying you are in the correct private lab; do not change other directories. The goal is safe, bounded, repeatable inspection and verification, not destructive automation.

This lesson does not replace the preceding filesystem administration module's treatment of search tests, ownership, access control or filesystem architecture. File 18 owns detailed xargs tokenization, size limits and parallel execution. Later File 20 develops stream duplication and file chunking; Files 34–39 cover data validation, buffering, SIGPIPE, atomic publication, large sorting and reproducible manifests more deeply. Do not treat this lab's synthetic checksum workflow as a production storage or security architecture.

**Next scheduled lesson (planned):** [20 — tee, split and csplit for streams and file chunks](20-tee-split-and-csplit-for-streams-and-file-chunks.md). Proceed only after completing the mastery gate.
