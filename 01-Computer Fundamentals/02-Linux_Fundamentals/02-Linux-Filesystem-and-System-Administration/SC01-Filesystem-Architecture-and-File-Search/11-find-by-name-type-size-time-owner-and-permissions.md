# 11 — Find by Name, Type, Size, Time, Owner and Permissions

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC01-Filesystem-Architecture-and-File-Search/`  
**Scheduled file:** 04/70 (lesson number 11 is intentionally unchanged)  
**Version:** 1.0 — reviewed candidate; release status in separate review report  
**Safety scope:** R — authorized, bounded observation; F — private synthetic fixture changes only. No administrative privileges, global scans, destructive search actions, or production changes.

## 1. Purpose and learning outcomes

Suppose a training pipeline creates thousands of checkpoints, JSON metadata files and logs. You need to identify regular checkpoints that exceed a size threshold, were modified before a retention cutoff, and have unexpected permissions. Opening every directory manually is impractical. Linux `find` lets you specify where to look and what properties an entry must have. It is a discovery tool, not an authorization mechanism or a safe deletion policy by itself.

This lesson develops current filesystem traversal and selection skills from the hierarchy, metadata and link concepts studied earlier. After practising, you should independently:

- Choose a precise starting path and a defensible traversal boundary.
- Distinguish shell pathname expansion from `find` pattern matching.
- Select by basename, pathname, file type, apparent size, modification/access/status-change time, owner, group and mode bits.
- Predict numeric rounding and permission-mask results before running a query.
- Combine conditions correctly using AND, OR, NOT and grouping.
- Restrict depth, exclude a subtree from traversal and reason about links and filesystem boundaries.
- Inspect results without reading sensitive contents, automatically altering files or misinterpreting unusual filenames.
- Distinguish a successful empty result from a failed or incomplete scan, and independently verify the selected set.
- Apply these skills to bounded dataset, model-artifact and configuration inventories.

## 2. Prerequisites, progression and admission

Read [Lesson 01 — hierarchy](01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md), [Lesson 02 — virtual filesystems](02-proc-sys-dev-and-virtual-filesystems.md), and [Lesson 03 — file types and inodes](03-file-types-inodes-links-and-directory-entries.md). Reuse Module 01 quoting, globbing, relative paths, shell exit status and streams. Recall Stage 0 filesystem and storage concepts. Follow the Stage 1 admission and safe execution policies. Lesson numbers 04–10 come later in the subcategory sequence: the focused identity and permission primer below is sufficient for this file; detailed administration is deferred.

Entry diagnostic: explain a directory entry versus an inode; distinguish a symlink from a hard link; predict what Bash does with an unquoted `*.txt`; explain stdout versus stderr and how to save `$?`. If you cannot answer, revisit upstream topics before continuing.

Study order: mental model → elementary selection → size/time/mode calculations → composition → boundary control → guided execution → independent exercises. Suggested study time: 3–4 active hours (a proposed estimate, not a curriculum requirement). No paid resources or added packages are required on the primary GNU/Linux track.

## 3. How `find` works

### 3.1 Search is traversal plus expression evaluation

Unlike a search engine using a precomputed index, `find` examines directory entries accessible during the run. A starting path may be a file, a directory, or more than one explicitly supplied path. A directory starting point is itself a candidate (depth zero). By default, GNU `find` descends through subdirectories and does not follow symbolic links. It evaluates a Boolean expression for each visited entry and performs the relevant actions. It need not open the contents of ordinary files to test their names or metadata. It can obtain type information from directory entries when available and fetch additional metadata as necessary. The actual implementation may optimize evaluation; do not assume a fixed system-call sequence per file.

```text
Shell parses and quotes arguments
             |
             v
  find receives starting path + expression
             |
       enumerate entries
             |
   +---------+---------+
   | directory entry   |--> basename/path tests
   +---------+---------+
             | metadata as needed
             v
       inode attributes --> type, size, time, uid, gid, mode
             |
      Boolean expression
         /          \
      true          false
       |              |
  selected action     no print for this expression
       |
  continue traversal subject to boundary controls
```

A false `-name` test on a directory does not ordinarily prevent descending into it. Use an actual traversal control such as `-prune` for that purpose. Search results are names/paths, not a deduplicated set of inodes. Two hard links can both be listed. The search is not an atomic filesystem snapshot: entries may change, appear or disappear during traversal.

### 3.2 Command structure (GNU Linux)

```text
find [link-handling-option] START_PATH... [expression]
                                     |
                           options, tests, operators, actions
```

`find data -type f -name '*.txt' -print` means: walk `data`, select regular files with names matching the pattern, and output their paths. The shell strips the quotes, passing the pattern as a single argument; `find` performs the pattern match. `-type` and `-name` are tests, their adjacency is implicit AND, `-print` is an action. GNU `find` normally supplies a print action if no action other than certain traversal controls is present; explicit `-print` is clearer. Not every true expression prints when actions are explicit.

Use `./-name-like-directory` or an authorized absolute path for names beginning with `-`; do not rely on `--` to disambiguate arbitrary starting paths from expressions in GNU find. Use a named directory rather than implicit `.`. `find --version`, `find --help` and `man find` are useful on GNU systems; other implementations need their own help/manual. The package is usually `findutils` on Debian/Ubuntu and Fedora/RHEL; do not install or replace host tools just for this lesson.

## 4. Filename, pathname and file-type selection

### 4.1 Pattern matching

| Test | Meaning | Example fragment |
|---|---|---|
| `-name PATTERN` | Match final component, case-sensitive | `-name '*.txt'` |
| `-iname PATTERN` | Case-insensitive GNU match | `-iname '*.txt'` |
| `-path PATTERN` | Match the traversed pathname including starting-path spelling | `-path 'data/archive/*'` |
| `-ipath PATTERN` | Case-insensitive path match | `-ipath 'data/archive/*'` |
| `-lname PATTERN` | Under physical traversal, match symbolic-link target text | `-lname 'archive'` |

Shell-style glob patterns: `*` matches zero or more characters, `?` one character, `[abc]` one of a set. GNU `find` patterns can match a leading dot; for `-path`, `*` can match `/` too. These are not regular expressions. Braces such as `{csv,txt}` are not a find glob alternation. Use OR for alternatives. Locale can affect case and character ranges; use `LC_ALL=C` per command when byte-oriented, reproducible ASCII matching is required, not as a global locale change.

Examples (use the fixture in section 10): `-name 'a.txt'` matches that basename anywhere; `-path 'data/archive/a.txt'` only matches that traversal spelling. Starting from `./data` changes the prefix to `./data/...`; an absolute pattern will not match a relative output pathname. `-path` is not a realpath canonicalization operation. A pattern containing a directory separator generally belongs with `-path`, not `-name`.

### 4.2 File type codes

| Code | Kernel-visible type | Typical purpose |
|---|---|---|
| `f` | Regular file | Dataset, executable, config, checkpoint |
| `d` | Directory | Namespace of entries |
| `l` | Symbolic link | Path indirection |
| `b` | Block device | Storage interface |
| `c` | Character device | Device interface |
| `p` | FIFO (named pipe) | Interprocess stream |
| `s` | Socket | IPC endpoint |

A suffix does not establish a type. `-type f -name '*.csv'` selects regular files with that suffix, not necessarily valid CSV. A directory called `fake.csv` is excluded. Device and IPC entries should only be identified as metadata, never opened by a generic search workflow. Do not scan `/dev`, `/proc`, or `/sys` for practice. `-empty` selects empty regular files or directories; pair with `-type f` when looking for zero-length regular files.

## 5. File-size selection and storage reasoning

GNU `-size` tests apparent length (`st_size`), not allocated physical space. For non-regular objects size may have a different meaning. Restrict data-size queries to regular files.

| Suffix | Unit in bytes |
|---|---:|
| none or `b` | 512 |
| `c` | 1 |
| `w` | 2 |
| `k` | 1,024 (KiB) |
| `M` | 1,048,576 (MiB) |
| `G` | 1,073,741,824 (GiB) |

For size S and unit U, tested count = ceil(S/U), with zero mapping to zero. `n` means count equals n; `+n` means greater than n; `-n` means smaller than n. The prefix is a comparison, not a sign on the file size. The suffix is case-sensitive. Example: 1025 bytes / 1024 = 1.0009765625, rounded up to 2; `-size 2k` matches, `-size 1k` does not.

| Bytes | Rounded KiB | `-size 1k` | `-size +1k` | `-size -1k` |
|---:|---:|---|---|---|
| 0 | 0 | No | No | Yes |
| 1 | 1 | Yes | No | No |
| 1,024 | 1 | Yes | No | No |
| 1,025 | 2 | No | Yes | No |
| 2,048 | 2 | No | Yes | No |
| 2,049 | 3 | No | Yes | No |

For an exact byte threshold use `c`: less than 1 KiB = `-size -1024c`; at least 1 KiB = `-size +1023c`; 1–1024 inclusive = `-size +0c -size -1025c`. A 1 MiB boundary is 1024 × 1024 = 1,048,576 bytes. `-size -1M` selects only empty files; `-size -1048576c` includes all nonnegative sizes below 1 MiB. If a requirement is decimal 1 MB, use 1,000,000 bytes rather than `1M`.

Sparse files can have large apparent size but much smaller allocation. `stat -c '%s %b %B' FILE` displays logical bytes, allocated block count and bytes per reported block respectively; multiply the last two for a reported allocation estimate. Hard links, compression, reflinks, snapshots and metadata complicate aggregate capacity. Do not sum names or apparent sizes and call it physical free space. Detailed `df`/`du` and inode diagnosis belong in Lesson 13.

## 6. Time-based search

### 6.1 Three separate clocks in file metadata

| Field | Meaning | Day test | Minute test |
|---|---|---|---|
| mtime | Last data modification | `-mtime` | `-mmin` |
| atime | Last recorded access | `-atime` | `-amin` |
| ctime | Last inode status change (also changes on data updates) | `-ctime` | `-cmin` |

`ctime` is not creation time. Birth time is a separate optional attribute; support differs. `touch` can set atime or mtime, but doing so changes ctime to the current status-change time. Reading file data may update atime; mount policy (`relatime`, `noatime`, etc.), cache and filesystem semantics affect whether a read is recorded. Consequently atime is not a reliable audit trail or proof of abandonment. A filename's date is not necessarily a metadata timestamp.

### 6.2 Completed intervals, not calendar dates

For a normal past timestamp, age = search reference time minus timestamp. GNU day tests compare completed 24-hour units (fractional part discarded). Do not assume the same rounding rule for exact minute tests: on GNU findutils 4.10.0, a file about 30 seconds old matches `-mmin 1`, not `-mmin 0`, and one about 90 seconds old matches `-mmin 2`. Exact minute tests effectively round ordinary positive ages up; the inequality tests use the minute cutoff (`-mmin -1` matches the 30-second file, while `-mmin +1` matches the 90-second file). Avoid exact-boundary assumptions; check your implementation and use a timestamp reference when precise comparisons matter. For example, 50 hours / 24 = 2.083..., so two completed days. `-mtime 2` matches, `-mtime +2` does not. `-mtime +2` requires at least three complete 24-hour periods. `-mtime -2` selects ages below 48 hours for ordinary past timestamps. Future-dated files may produce surprising matches; inspect clocks and actual timestamps rather than assuming all times are past.

| Past age | Completed days | `-mtime 0` | `-mtime +1` | `-mtime -2` |
|---|---:|---|---|---|
| 30 minutes | 0 | Yes | No | Yes |
| 23 h 59 min | 0 | Yes | No | Yes |
| 24 h | 1 | No | No | Yes |
| 47 h 59 min | 1 | No | No | Yes |
| 48 h | 2 | No | Yes | No |
| 84 h | 3 | No | Yes | No |

`-mmin -60` selects normal past modification times less than an hour old; `-mtime 0` spans the previous 24 hours. An exact boundary can move between runs. `-daystart` changes the reference for following age tests to the beginning of the local day; position matters. Timezone and daylight-saving changes affect calendar interpretations. Prefer an explicit cutoff for a policy expressed in calendar dates. GNU `-newermt '2026-01-01 00:00:00 UTC'` compares mtime strictly later than the parsed cutoff. `-newer REFERENCE` compares current mtime with reference mtime; `-anewer`/`-cnewer` compare current access/status-change time with reference mtime. `! -newer REFERENCE` includes equality, not just earlier times. Record the timestamp and timezone used, and avoid ambiguous calendar strings. These examples are documentary; the guided lab uses relative times well away from boundaries and a fixture reference file.

### 6.3 Why timing matters in engineering

A newly copied artifact may have preserved mtime; a restored dataset may look old even though it was restored today. A recent permission change updates ctime without necessarily modifying content. A clock error may make files appear future-dated. Retention eligibility requires business rules, active-consumer checks and recovery policy, not just a time predicate. In this lesson produce an inventory only.

## 7. Ownership and permission selection

### 7.1 Focused identity primer

Linux file metadata records numeric user ID (UID) and group ID (GID). Display names are resolved via configured identity services. A process may belong to multiple groups; the file has one owning group. The owner is not necessarily the creator. A group ownership match does not mean you are a member of the group or that group members can read the file. Reuse basic `id -u`, `id -un`, `id -g`, `id -gn` from the command line module; detailed NSS, account administration and access control follow in SC02.

| Test | Meaning |
|---|---|
| `-user NAME` / `-uid N` | Match owner name (or numeric ID for `-user`) / numeric UID |
| `-group NAME` / `-gid N` | Match owning group name (or numeric ID for `-group`) / numeric GID |
| `-nouser` / `-nogroup` | No corresponding identity resolved by configured name service |

Names can resolve differently across hosts, containers and network mounts. For numeric evidence use `stat -c '%u %g'` and compare numeric IDs in the same environment. Name lookup failure is not proof an account never existed; escalate before any ownership change. An inherited setgid directory may give a new file a group other than your primary group. Inspect the actual group rather than assuming it.

### 7.2 Focused mode-bit primer

Read/write/execute have values 4/2/1 in each of three classes: owner, group, others. `0640` means owner `rw-` (4+2=6), group `r--` (4), others `---` (0). Leading fourth digit represents special bits (setuid 4, setgid 2, sticky 1); full explanations and access decisions belong to Lessons 06–09. For directories execute means search/traverse; read allows listing; write plus search can permit entry creation/removal subject to other controls. Mode bits alone are not effective access.

Let M be the actual mode's permission and special bits, B the requested bits:

| Syntax | Boolean rule | Example |
|---|---|---|
| `-perm B` | M = B | `-perm 0640` exact |
| `-perm -B` | (M & B) = B | `-perm -0060` requires group read and write |
| `-perm /B` (GNU) | (M & B) != 0 for nonzero B | `-perm /0022` any group/other write bit |

Example: mode 0660, mask 0022. Owner digit not requested; group 6 (binary 110) & 2 (010) = 2; others 0 & 2 = 0. Result 0020 is nonzero: any-bit matches, all-bit does not. Exact 0022 also does not match. For 0666, AND with 0022 produces 0022, so both all and any match. GNU `/000` is a special case matching every file, as does `-000`; don't use empty masks for an access audit. The deprecated historical `+MODE` is not the GNU any-bit syntax.

| Actual mode | Exact 0640 | All `-0040` | All `-0022` | Any `/0022` |
|---|---|---|---|---|
| 0600 | No | No | No | No |
| 0640 | Yes | Yes | No | No |
| 0660 | No | Yes | No | Yes |
| 0602 | No | No | No | Yes |
| 0666 | No | Yes | Yes | Yes |

`-perm -u=r` asks whether the owner-read bit is set. `-perm -g=w` asks for group-write; `-perm /g=w,o=w` asks whether either group-write or others-write is set. The latter is a mode-policy candidate, not a verdict that the file is insecure: parent directories and policy may restrict access. `-readable`, `-writable` and `-executable` check access for the invoking identity using system access checks; ACLs and other controls can matter, and NFS UID mapping may limit accuracy. They do not guarantee that a later open, write or execution succeeds. Never test security policy with root or indiscriminately change permissions to make a search pass.

## 8. Combining predicates correctly

The expression evaluates to true or false for each entry, with side effects only where actions are evaluated. Parentheses group; `!` or `-not` negates; `-a` or adjacency is AND; `-o` is OR. GNU comma expressions evaluate both operands and return the second operand's result; not required for this lesson. Precedence (highest to lowest): parentheses, NOT, AND, OR, comma. AND and OR short-circuit; `find` may reorder safe tests for optimization. Quote or escape shell-sensitive operators: `\(` and `\)` or `'('` and `')'`; use quoted `'!'` in interactive shells if needed.

| A | B | A AND B | A OR B | NOT A |
|---|---|---|---|---|
| false | false | false | false | true |
| false | true | false | true | true |
| true | false | false | true | false |
| true | true | true | true | false |

Suppose A = regular file, B = name ends `.txt`, C = name ends `.csv`. Required selection A AND (B OR C). The ungrouped `-type f -name '*.txt' -o -name '*.csv' -print` parses as `(A AND B) OR (C AND print)`. A matching text file can satisfy the first branch without printing, while a CSV-named directory can print. The corrected version is `find data -type f \( -name '*.txt' -o -name '*.csv' \) -print`. Put one print at the end of the intended grouped expression. `find data -type f ! -name '*.txt' -print` negates only the filename test. To negate an entire group, use `! \( ... \)`.

Before typing a complex query, write a plain-language requirement, map it into Boolean conditions and decide exactly which branch should produce output. Evaluate sample matches and counterexamples on paper. A correct AND/OR expression is essential in automation and access audits.

## 9. Traversal scope, link policy and operational safety

### 9.1 Depth and subtree exclusion

Depth counts edges from each starting path: `data` at 0, `data/a.txt` at 1, `data/archive/old.txt` at 2. `-maxdepth 1` prevents descending below one level; `-mindepth 1` excludes the starting path from tests/actions but does not stop traversal. `-depth` processes contents before their directory; it does not bound depth. GNU options should appear after starting paths before tests where possible. `-prune` stops descent at a selected directory (with normal pre-order traversal). Pair it with OR to skip that branch: `find data -path 'data/archive' -prune -o -type f -print`. On the pruned entry, the first branch is true, so the print branch is skipped; contents are not visited. Do not combine `-depth` with an expectation that `-prune` prevents descent. Filtering with `! -path 'data/archive/*'` merely excludes matching outputs, not traversal.

### 9.2 Symlinks

| Option before starting paths | Traversal |
|---|---|
| `-P` (default) | Do not dereference symlinks encountered as entries |
| `-H` | Dereference symlinks supplied as starting paths, not those encountered below |
| `-L` | Follow resolvable symlinks throughout traversal |

With `-P`, `-type l` selects link objects; with `-L`, resolvable links are tested using the target type, broken links may still match `-type l`. `-xtype` tests the other type in the usual resolvable link case; a broken link behaves like `-type`. Link-following can escape an intended subtree, revisit the same target under different paths or produce loop errors. `-P` is not a sandbox: intermediate symlinks in a starting path can already be resolved by pathname lookup, and a trailing slash can force directory resolution. Verify the real starting path and avoid following unknown links. The practical exercise follows only a known internal link in a private fixture.

### 9.3 Filesystem boundaries

The unified directory tree may cross into other mounts. `-xdev` (GNU alias `-mount`) prevents descent into directories on another device as identified by the filesystem device ID. It can still examine a mount-point entry; it does not exclude all mount points, same-device bind mounts or every network/virtual boundary. `findmnt --target` can identify the containing mount; identify allowed roots separately. This is not a security confinement mechanism. No mounts are created for this lesson. Remote filesystem latency, automount triggers and stale mounts may make even observational searches expensive or affect availability.

### 9.4 Safe output and exit status

Pathnames may contain spaces, tabs, newlines, wildcard characters, leading hyphens or terminal control characters; a Linux pathname component cannot contain NUL or `/`. Human output with `-print` is not an unambiguous machine record format. GNU `-print0` terminates each pathname with NUL; a compatible consumer must preserve that delimiter. Bash variables cannot hold NUL bytes. Do not put NUL output in command substitution, split `$(find ...)` on whitespace, parse `ls` output, or use raw output from unknown filenames as shell commands. For this lesson write NUL records to a private file, check find's exit status, then read them with Bash `IFS= read -r -d ''` and display with `printf '%q'`. Advanced bulk actions are reserved for Module 03. A safe filename delimiter does not prevent path replacement or other time-of-check/time-of-use races. Do not use the search list as a trusted deletion or modification plan.

GNU find status 0 means the search completed without a reported error, including no matches. Nonzero means a reported error; some results may already exist. Capture status immediately, keep stderr separate, and do not hide permission errors. A successful scan can still be incomplete relative to your goal due to an incorrect root, a pruned directory, restrictive options or a concurrent change. No automatic actions on found paths: in this lesson use `-print`, `-print0`, read-only checks, and bounded private fixture setup/cleanup only. Never attach destructive actions to a query, even after an apparently correct preview.

### 9.5 Performance and cost

Work is driven by visited directory entries, metadata fetches, filesystem latency and expression costs; a traversal over N entries is broadly proportional to N in a stable uncomplicated tree, but not a guaranteed O(N) wall-time bound (links, caches, remote I/O and concurrent changes matter). Choose the smallest correct root, limit depth if appropriate, avoid unrelated mounts, prune irrelevant subtrees, and avoid reading payloads. Name-only tests can often use existing directory-entry information, whereas size, timestamp, permissions and ownership may require metadata calls; GNU optimization can reduce work. A fast empty result from a wrong root is not a good optimization. On large shared training volumes agree on scan budget, schedule and owner. Index-based discovery is the topic of the next lesson; it trades freshness for lookup speed.

## 10. Guided practical investigation (GNU findutils + Bash)

### Admission and fixture contract

Run blocks G1–G9 in order in **one dedicated non-root Bash shell**, on an authorized Linux-native private home (not a host share, Windows-mounted path, customer directory, or shared writable tree). Confirm `pwd -P` is an approved home before creating anything. Do not use a root shell or sudo. Commands use only tiny files and a private directory; approximate logical data under 16 KiB. An inherited setgid directory bit is allowed; the directory's group/other permission bits must be zero. All expected results below are documented/illustrative expectations, not your observed evidence. Predict the matching set, run, compare with the explicit fixture inventory, record actual exit status and stop on unexpected errors. Run each query individually if diagnosing. Output order is not specified; compare sets. For cleanup do not reuse a stale `LAB` variable in another shell; if identity checks fail, leave the fixture and investigate safely. No new packages or system configuration changes are required.

### G1 — Admission and known synthetic inventory (R/F)

```bash
# G1
 test "$(id -u)" -ne 0 || exit 1
 cd -- "$HOME" || exit 1
 pwd -P
 # Stop here and confirm this is the authorized Linux-native home.
 find --version || exit 1
 umask 077
 LAB=$(mktemp -d -- "$HOME/find-lesson.XXXXXXXX") || exit 1
 cd -- "$LAB" || exit 1
 test "$(pwd -P)" = "$LAB" || exit 1
 test -O . && test ! -L "$LAB" || exit 1
 mode=$(stat -c '%a' -- .) || exit 1
 (( (8#$mode & 077) == 0 )) || exit 1
 mkdir -- data data/archive data/fake.csv data/blocked || exit 1
 printf 'alpha\n' > data/a.txt || exit 1
 printf 'id,value\n1,10\n' > data/b.csv || exit 1
 printf 'hidden\n' > data/.hidden.txt || exit 1
 printf 'upper\n' > data/UPPER.TXT || exit 1
 printf 'old\n' > data/archive/old.txt || exit 1
 printf 'private\n' > data/blocked/inside.txt || exit 1
 : > data/zero.bin || exit 1
 truncate -s 1024 -- data/exact.bin || exit 1
 truncate -s 1025 -- data/over.bin || exit 1
 printf 'space\n' > 'data/space name.txt' || exit 1
 printf 'newline\n' > $'data/line\nbreak.txt' || exit 1
 printf 'dash\n' > data/-leading.txt || exit 1
 chmod 640 -- data/a.txt || exit 1
 chmod 660 -- data/b.csv || exit 1
 chmod 600 -- data/zero.bin || exit 1
 touch -m -d '84 hours ago' -- data/archive/old.txt || exit 1
 touch -a -d '60 hours ago' -- data/archive/old.txt || exit 1
 touch -m -d '48 hours ago' -- cutoff.ref || exit 1
 ln -- data/a.txt data/hard.txt || exit 1
 ln -s -- a.txt data/sym.txt || exit 1
 ln -s -- archive data/alias || exit 1
 stat -c '%a %s %n' -- data/a.txt data/b.csv data/exact.bin data/over.bin
```

Read commands before executing: `mktemp` creates a unique directory, `umask` bounds ordinary new file modes, `mkdir` creates only fixture paths, `truncate` sets tiny apparent lengths (may create sparse files), `touch` sets only synthetic timestamps, and `ln` creates internal links. This is not a modification recipe for real data. Note that hard.txt inherits mode 640 because it names the same inode as a.txt. `cutoff.ref` is outside the search root `data`. The private parent keeps the intentionally group-readable/writable fixture files inaccessible to unrelated ordinary users. The fixture contains 13 regular-file names (including hard.txt), three child directories and two symlinks; one regular file is inside `blocked` and will only be made inaccessible in G8. Total entry count below data is 18, plus the root itself. Verify by hand from setup rather than trusting find alone.

### G2 — Basename, path, type and case (R)

```bash
# G2
find -P data -type f -name 'a.txt' -print
find data -type f -iname 'upper.txt' -print
find data -type f -path 'data/archive/*' -print
find data -type d -name '*.csv' -print
find data -type l -print
find data -type f -name '*.txt' -print
```

Expect first five sets: a.txt; UPPER.TXT; archive/old.txt; fake.csv; sym.txt and alias (all paths prefixed `data/`). Last query includes hidden names, nested entries, hard.txt and names with spaces/newlines; it excludes UPPER.TXT and sym.txt. Its raw `-print` output is for human observation only (the controlled newline filename can occupy two lines). Compare with inventory and use G7 for robust records. `-name 'data/a.txt'` is the wrong selector because the basename has no slash; use `-path` instead.

### G3 — Size boundaries (R)

```bash
# G3
find data -maxdepth 1 -type f -name '*.bin' -size 1k -print
find data -maxdepth 1 -type f -name '*.bin' -size +1k -print
find data -maxdepth 1 -type f -name '*.bin' -size -1k -print
find data -maxdepth 1 -type f -name '*.bin' -size +0c -size -1025c -print
stat -c '%s %b %B %n' -- data/zero.bin data/exact.bin data/over.bin
```

Expected sets respectively: exact.bin; over.bin; zero.bin; exact.bin. Independently use stat lengths 0, 1024, 1025. Allocated blocks may vary; do not assert zero allocation or infer actual storage usage solely from truncate. Calculate rounding and inclusive threshold using section 5.

### G4 — Time and reference comparisons (R)

```bash
# G4
stat -c 'mtime=%y atime=%x ctime=%z %n' -- data/archive/old.txt
find data -type f -name 'old.txt' -mtime 3 -print
find data -type f -name 'old.txt' -atime 2 -print
find data -type f -name 'old.txt' -cmin -60 -print
find data -type f -name 'old.txt' -mtime 0 -print
find data -type f -name 'old.txt' -mmin -60 -print
find data -type f -name 'old.txt' ! -newer cutoff.ref -print
find data -type f -name 'a.txt' -newer cutoff.ref -print
find data -type f -name 'a.txt' -mtime 0 -print
find data -type f -name 'a.txt' -mmin -60 -print
```

Immediately after setup, with a stable clock, old.txt matches the first three find queries, neither recent modification query, and the NOT-newer query; a.txt is newer than cutoff.ref. ctime is recent because metadata was set now. Do not open old.txt's contents before the access-time check. If a study break exceeds an hour, recent ctime might no longer match; inspect metadata instead of altering evidence. Actual atime behavior depends on filesystem, and timestamps may be quantized. The final two queries both select a.txt immediately after setup; predict how they differ for a synthetic file aged 12 hours.

### G5 — Owner/group and mode-bit tests (R)

```bash
# G5
uid_now=$(id -u) || exit 1
owner_now=$(id -un) || exit 1
gid_a=$(stat -c '%g' -- data/a.txt) || exit 1
group_a=$(stat -c '%G' -- data/a.txt) || exit 1
find data -type f -name 'a.txt' -user "$owner_now" -uid "$uid_now" -print
find data -type f -name 'a.txt' -gid "$gid_a" -print
if test "$group_a" != UNKNOWN; then
    find data -type f -name 'a.txt' -group "$group_a" -print
else
    printf 'Group name unresolved; numeric check retained.\n'
fi
find data -maxdepth 1 -type f -perm 0640 -print
find data -maxdepth 1 -type f -perm -0040 -print
find data -maxdepth 1 -type f -perm /0022 -print
find data -maxdepth 1 -type f -perm -0022 -print
find data -type f -size +0c -user "$owner_now" -perm -u=r -name 'a.txt' -print
stat -c '%u %g %a %n' -- data/a.txt data/hard.txt data/b.csv
```

Expected first three: a.txt, assuming identity names resolve (if group shows `UNKNOWN`, skip name lookup and retain numeric check). Exact 0640: a.txt and hard.txt; all 0040: those plus b.csv; any 0022: b.csv; all 0022: no matches. Final query: a.txt. These expectations assume the admitted native Linux fixture and normal creation modes; inherited default ACLs can alter newly created modes. If unexpected modes occur, inspect parent ACL and actual stat results; do not change home or security policy. Hard links share metadata. Identity and mode output is local-only; redact real identifiers from shared evidence.

### G6 — Expression precedence, depth, prune and link policy (R)

```bash
# G6
find data -type f -name 'a.txt' -o -name 'fake.csv' -print
find data -type f \( -name 'a.txt' -o -name 'fake.csv' \) -print
find data -type f \( -name 'a.txt' -o -name 'b.csv' \) -print
find data -maxdepth 0 -print
find data -mindepth 1 -maxdepth 1 -type d -print
find data -path 'data/archive' -prune -o -type f -name 'old.txt' -print
find -P data/alias -type f -print
find -H data/alias -type f -print
find -L data -type f -name 'old.txt' -print
find -P data -xdev -type f -name 'old.txt' -print
```

First query is an intentionally incorrect selection expression but safe read-only output: fake.csv directory prints, a.txt does not. Second prints a.txt only; third a.txt and b.csv. Depth-zero prints data; depth-one directories: archive, fake.csv, blocked. Pruned old.txt query is empty. Under -P a starting alias is a link, not a regular file; under -H its contents include alias/old.txt. Under -L, old.txt appears via archive and alias. Under -P with -xdev, archive/old.txt appears once; no separate mount is created, so actual cross-device exclusion is not demonstrated. Do not generalize -L to other directories. The known symlink is internal to this fixture and has no cycle.

### G7 — Unambiguous path records (R/F)

```bash
# G7
find -P data -maxdepth 1 -type f \( -name 'space name.txt' -o -name 'line*break.txt' -o -name '-leading.txt' \) -print0 > matches.nul
search_status=$?
printf 'find status=%s\n' "$search_status"
test "$search_status" -eq 0 || exit 1
count=0
while IFS= read -r -d '' path; do
    printf 'path=%q\n' "$path"
    count=$((count + 1))
done < matches.nul
printf 'records=%s\n' "$count"
test "$count" -eq 3 || exit 1
```

Only fixture output file is created; no found path is executed or altered. Expect three records, not necessarily in a particular order. `%q` makes the newline and space visible as escaped shell representations, not commands to execute. The `-name` pattern is quoted, including the leading dash operand. File names that look like options can be represented by their directory prefix and passed to utilities with `--` where supported. The output is bounded by this known fixture. Never use this loop to process unbounded untrusted search results without resource and security review.

### G8 — Empty result versus incomplete search (R/F)

```bash
# G8
find data -type f -name 'absent.fixture' -print
empty_status=$?
printf 'empty status=%s\n' "$empty_status"
test "$empty_status" -eq 0 || exit 1
# Restrict only the owned synthetic directory temporarily.
test "$(pwd -P)" = "$LAB" || exit 1
test -d data && test ! -L data && test -O data || exit 1
test -d data/blocked && test ! -L data/blocked && test -O data/blocked || exit 1
chmod 000 -- data/blocked || exit 1
find data/blocked -type f -print > denied.out 2> denied.err
error_status=$?
# Restore immediately, regardless of find result.
chmod 700 -- data/blocked || exit 1
printf 'restricted scan status=%s\n' "$error_status"
cat -- denied.err
find data/blocked -type f -print
```

On ordinary non-root Linux DAC, expect status zero for empty search, nonzero for restricted-directory traversal and a permission error. If ACLs, capabilities or filesystem semantics differ, record the actual result and do not elevate privileges to force the expected result. After restoring directory permissions, inside.txt is visible. If interrupted before restoration, re-check fixture identity and ownership, then restore only its blocked directory mode; otherwise leave it for an authorized reviewer. This deliberately bounded test does not modify real access policy. A mode check alone does not prove effective permission.

### G9 — Guarded cleanup (F)

Verify all practice evidence locally before cleanup, without exporting real home paths or IDs. Review exact fixture names; do not substitute a search-driven removal command. If unexpected entries, changed paths or ownership are detected, stop and investigate rather than broadening cleanup. Only the synthetic files listed in G1, G7 and G8 may be removed. Deletion is intentional here and limited to known disposable artifacts; no backup of synthetic fixture is required. Save redacted evidence separately first if desired.

```bash
# G9
 test "$(id -u)" -ne 0 || exit 1
 test -n "${LAB:-}" && test "$(pwd -P)" = "$LAB" || exit 1
 case "$LAB" in "$HOME"/find-lesson.????????) ;; *) exit 1 ;; esac
 test -O . && test ! -L "$LAB" || exit 1
 for d in data data/archive data/fake.csv data/blocked; do
     test -d "$d" && test ! -L "$d" && test -O "$d" || exit 1
 done
 for f in data/a.txt data/b.csv data/.hidden.txt data/UPPER.TXT data/archive/old.txt data/blocked/inside.txt data/zero.bin data/exact.bin data/over.bin 'data/space name.txt' $'data/line\nbreak.txt' data/-leading.txt data/hard.txt cutoff.ref matches.nul denied.out denied.err; do
     test -f "$f" && test ! -L "$f" && test -O "$f" || exit 1
 done
 test -L data/sym.txt && test -L data/alias || exit 1
 test "$(readlink -- data/sym.txt)" = a.txt || exit 1
 test "$(readlink -- data/alias)" = archive || exit 1
 rm -- data/a.txt data/b.csv data/.hidden.txt data/UPPER.TXT data/archive/old.txt data/blocked/inside.txt data/zero.bin data/exact.bin data/over.bin 'data/space name.txt' $'data/line\nbreak.txt' data/-leading.txt data/hard.txt data/sym.txt data/alias cutoff.ref matches.nul denied.out denied.err || exit 1
 rmdir -- data/archive data/fake.csv data/blocked data || exit 1
 cd -- "$HOME" || exit 1
 rmdir -- "$LAB" || exit 1
 test ! -e "$LAB" && test ! -L "$LAB" || exit 1
 unset LAB
 printf 'Fixture removed.\n'
```

These guards reduce accidental cleanup mistakes; they are not an adversarial race-proof cleanup mechanism. They assume the directory is private, no other process changes it, and no nested mounts were added. If interrupted, use the exact known remaining entries only after revalidating the boundary. Do not use recursive removal to compensate for a failed `rmdir`.

## 11. Troubleshooting, compatibility and engineering applications

| Symptom | Evidence-based diagnosis | Correct approach |
|---|---|---|
| Too many arguments or unexpected names | Shell expanded unquoted glob before find | Quote patterns; inspect argument structure |
| `-name` with slash finds nothing | Basename vs pathname confusion | Use correct `-path` prefix |
| Missing text files in OR query | Print only in one branch | Group alternatives, explicit print |
| Unexpected directory matching suffix | Extension isn't type | Add `-type f` |
| Zero matches but status 0 | Valid empty result or incorrect search definition | Verify root, fixture, exact criteria and boundaries |
| Permission denied | Directory listing/search restriction, ACL/MAC or mount issues | Inspect parent metadata within authorization; stop/escalate rather than sudo |
| Sizes near cutoff unexpected | Unit rounding, decimal vs binary units | Use byte predicates and stat |
| Old mtime but recent ctime | Metadata change or preserved data time | Examine all three timestamp fields |
| Missing link targets | Physical traversal or dangling link | Inspect link object and target separately; do not enable -L blindly |
| Slow scan | Too broad, remote mount, excessive metadata or many entries | Narrow root, prune, bound depth, agree operational budget |
| More lines than filenames | Embedded newlines | Use NUL framing with compatible consumer |
| Repeated paths to same data | Hard links or followed symlinks | Distinguish pathname count from inode identity |

Native Linux and full VMs normally provide the GNU implementation on mainstream distributions; capabilities, ACLs and mount policies vary. Containers may include BusyBox or another reduced implementation; check local help for `-printf`, `-maxdepth`, `-mmin`, `-iname`, `-perm /MODE`, `-print0`, and time parsing. BSD/macOS `find` and POSIX subsets have differences: do not assume GNU extensions or `stat -c` syntax. WSL 2 Linux-home storage is preferable for this lab; Windows-mounted directories can have different mode, identity and timestamp behavior. NFS or overlay results can vary with namespaces, cache, ID mapping and layer identity. On an unsupported environment use an approved GNU Linux VM or paper simulation; the simulation does not satisfy the live mastery requirement. The lab uses no actual cross-device mount or loop creation, and no external identity service. Report these limitations instead of inventing results.

Engineering applications (inventory only):

| Context | Search task | Additional evidence needed before action |
|---|---|---|
| Data engineering | Find unexpectedly empty batch files or recent partition artifacts | Dataset manifest, schema/row counts and pipeline status |
| ML/MLOps | Identify large or old checkpoints | Model registry lineage, active consumers, retention and recovery policy |
| Backend/SRE | Inspect log or config candidates under authorized application directory | Service owner, log rotation, open handles and service health |
| AI infrastructure | Inventory artifact sizes and mode-policy candidates | Mount capacity, allocation, access policy and cost measurement |
| Agentic workflows | Provide bounded, redacted read-only search evidence | Human approval for mutations, untrusted filename handling, independently checked execution |

Do not treat a search as a backup, malware detector, access audit, content validation, storage accounting, or authorization system. Separate discovering candidates from deciding whether any operational change is appropriate.

## 12. Independent practice and mastery gate

Recreate a new private fixture using the admission rules. Use a small directory inventory written on paper first. Do not reuse real data. Do these without copying guided answers; no complete solutions are supplied. Consult local documentation only after a first attempt, record discrepancies, and explain the final query. These are formative exercises, not evidence that you have already achieved mastery.

| Exercise | Task | Required independent oracle |
|---|---|---|
| 1 | Select regular files with a case-insensitive text suffix; include a hidden name and exclude a suffix-named directory | Hand-written fixture list and type checks |
| 2 | Select one basename at two depths, then restrict to exactly one of its paths | Expected path sets and directory map |
| 3 | Create tiny 0, 1023, 1024, 1025-byte files; select nonempty files strictly below 1024 | Calculation and stat sizes |
| 4 | Explain `-size 1k`, `-size -1k` and `-size -1024c` using the same fixture | Rounding truth table |
| 5 | Create three files with mtimes about 30 min, 12 h and 60 h ago; distinguish last hour, last 24 h and age greater than one completed day | Timestamp arithmetic and stat |
| 6 | Set a synthetic atime older than mtime; reason about ctime and reading effects | Observed fields and clock/FS caveats |
| 7 | Select a regular file using its actual numeric UID and GID, then name-based equivalents if available | id/stat comparison |
| 8 | Predict exact, all and any-bit matches for four privately contained regular files with differing modes | Bitwise worksheet and stat modes |
| 9 | Combine name alternatives, type, nonempty size and a negated condition; explain why ungrouped OR is wrong | Positive and negative truth table |
| 10 | Exclude an entire nested subtree, compare with filtering its paths; draw which directories are actually visited | Tree and documented prune semantics |
| 11 | Build one internal symbolic link to a directory; compare physical traversal with deliberate start-link following; explain why `-xdev` isn't confinement | Link target and traversal map; no new mounts |
| 12 | Use three unusual filenames and NUL output; distinguish success with no matches from a permission error in a private test directory | Exact record count, exit status, stderr, restored permissions |
| 13 | Design a safe stale-checkpoint inventory with size, time, owner and mode criteria; explain what remains to be verified before any deletion | Requirements matrix, independent positive/negative cases, no deletion |

### Evidence template

Record: lesson path; authorized environment and versions; boundary and link policy; safety class R/F; fixture inventory; plain-language query; predicted matching set; exact command; actual exit status and redacted stdout/stderr; independent type/size/time/mode oracle; mismatch and remediation; cleanup result; evidence classification (D documented, I illustrative, S simulated, E observed, P pending). Keep actual filenames/IDs private outside synthetic fixtures. No raw host inventory or secret-bearing logs. A printed path is not evidence that its contents were verified.

### Mastery acceptance (proposed lesson-level gate)

- Explain traversal, starting paths and Boolean evaluation without AI or notes, including why a false name test does not prune.
- Independently construct and verify three distinct queries: type/name, size/time, owner/mode. Correctly predict both positive and negative cases.
- Solve the size and timestamp boundary exercises and distinguish mtime, atime and ctime. Explain why a mode match is not proof of effective access.
- Demonstrate correct grouping, explicit print, physical traversal, depth control and pruning; explain the limits of link and device boundaries. Produce NUL-delimited evidence for unusual names.
- Show an empty successful result and a controlled unsuccessful scan, recover private fixture permissions, and remove only known synthetic artifacts.
- Pass all safety conditions; any unsafe boundary, hidden error or missing independent verification requires remediation. Live requirements without suitable tools stay pending, not passed. These criteria supplement rather than replace the module mastery assessment.

Review missed questions using the relevant section and repeat with a different fixture. Do not advance merely because guided commands executed. The next lesson, [12 — locate, updatedb and search-index awareness](12-locate-updatedb-and-search-index-awareness.md), will contrast live traversal with indexed filename discovery. Lab 01 later integrates filesystem map, inode and search evidence. Advanced content-processing pipelines belong in `03-Linux-Text-and-Data-Processing/`; user and group administration belongs in SC02; deeper storage and performance diagnosis are deferred to their assigned lessons/modules.
