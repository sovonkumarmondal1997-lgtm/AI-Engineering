# 12 — locate, updatedb and search-index awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC01-Filesystem-Architecture-and-File-Search/`  
**Original lesson:** 12 | **Design sequence:** 05/70  
**Suggested study time:** 2–3 hours, excluding optional guest setup and remediation.

## 1. Purpose and learning outcomes

Imagine that a training job reports a missing checkpoint. You know part of its filename, but not the directory where it was saved. Searching every directory on a large server may be slow and may place unnecessary load on storage. A filename index can provide candidate paths quickly. The index, however, may still describe yesterday's directory tree. Before trusting its answer, you must verify the current filesystem.

This lesson teaches **indexed filename discovery**, not file-content search, database administration or automatic artifact deletion. It completes the first filesystem subcategory and prepares you for the filesystem inventory lab, access-control lessons and later data-processing workflows.

By the end, you should be able to:

- Explain the different execution paths of `find`, `locate` and `updatedb`.
- Explain why an index can be fast, incomplete, outdated or inaccessible.
- Identify the installed implementation and consult its matching local documentation.
- Use substring and quoted glob searches, basename selection, case handling and explicit private-database selection on a supported implementation.
- Interpret empty results, errors and ambiguous exit statuses rather than assuming absence.
- Explain how update frequency, directory pruning, permissions and namespace boundaries affect coverage.
- Compare an indexed result with a current, bounded filesystem traversal and inspect candidate type and metadata.
- Plan safe index maintenance without privileged global updates or information disclosure.
- Distinguish documented behavior, executable simulation and actual utility execution in your evidence.

## 2. Prerequisites, study method and safety admission

| Prior material | Reuse it here |
|---|---|
| [01 — filesystem hierarchy](01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) | Directory trees, logical paths, mount boundaries |
| [02 — virtual filesystems](02-proc-sys-dev-and-virtual-filesystems.md) | Dynamic kernel interfaces and namespace visibility |
| [03 — inode and link relationships](03-file-types-inodes-links-and-directory-entries.md) | Names versus objects; link resolution and deletion |
| [11 — find](11-find-by-name-type-size-time-owner-and-permissions.md) | Quoting, basename and path tests, bounded traversal, status and NUL output |
| Stage 0 and preceding Linux command-line module | Bash variables, conditionals, permissions overview, command resolution, safe workspace, local manuals |

Entry check: explain why two names can identify one inode; predict `find data -type f -name '*.txt' -print`; explain why a successful command can produce no matches; distinguish stdout from stderr. If any answer is uncertain, revise the relevant prior lesson. Full ownership, mode and privilege mechanisms belong in SC02; only the minimum access concepts are previewed here.

Learning sequence: mental model → query semantics → freshness reasoning → security and compatibility → guided experiment → independent assessment. Predict each result before executing. Keep notes of deviations; never change system settings to force the illustrative result.

### Safety boundary

Use an authorized non-root Bash session and a Linux-native private home or admitted disposable VM. No host shares, customer data, actual credentials, sensitive paths, production services or large directory scans. On WSL, prefer the Linux home rather than Windows-mounted storage. On a container, use a private writable directory only if its isolation and mount scope are approved. In the examples, the lab root must be a newly created directory under your approved home, containing only synthetic data. The private directory is not protection against malicious code or an administrator.

| Class | Activity | Control |
|---|---|---|
| R | Command discovery, help, authorized bounded metadata inspection | Normal user; redact paths; do not query unrelated users' names |
| F | Create and query a tiny private synthetic index or text/NUL snapshot | New private directory, exact root and output file, no links to external targets, cleanup only known files |
| V | Install software or configure system scheduling | Later approved disposable-VM exercise; package trust, snapshot and impact checks; not required here |
| H | Global privileged indexing or modifications to shared index security | Not a learner activity in this lesson; refer to authorized administrators |

**Never run `sudo updatedb`, bare `updatedb`, a global rebuild, or a broad default-database query for this exercise.** Even a non-root bare updater can attempt unexpected work. Do not weaken index permissions, remove global databases, alter `/etc/updatedb.conf`, change timers or install packages on your primary machine. No real personal files are indexed. Stop if identity, scope, target, software provenance, output permissions or environment is uncertain.

## 3. From live traversal to indexed search

### 3.1 Two different sources of truth

A pathname is a route through the directory namespace, not a permanent reference to an object. A search index stores names observed during a previous collection. It is derived data, not the authoritative current directory tree. It neither backs up files nor keeps the file payload alive. Renaming a file changes its name in the live tree even when the inode is retained; an old index can continue to name the old path.

```text
LIVE SEARCH                                 INDEXED SEARCH
find START EXPRESSION                        locate PATTERN
       |                                            |
       v                                            v
walk accessible current entries            open selected database
       |                                            |
read metadata as needed                    match stored pathnames
       |                                            |
apply predicates                           implementation-specific visibility
       |                                    and optional existence checks
       v                                            v
current observed candidates                indexed candidate paths
       |                                            |
       +--------- verify actual path/type ----------+
```

Neither route produces an atomic snapshot of a changing filesystem. The live search observes entries as it traverses; the index may describe different moments of a previous scan. Further changes can occur before the candidate is used.

### 3.2 What each command does

| Command | Input | Main work | Output |
|---|---|---|---|
| `find` | Starting directory and predicates | Enumerate current accessible entries, inspect metadata where needed | Selected paths or other explicit actions |
| `updatedb` | Implementation-specific roots, exclusions, output and policy | Collect pathnames, build or refresh database | Database artifact; status and diagnostics |
| `locate` / `plocate` | Pattern and database selection | Match previously indexed names | Candidate pathnames or counts |

`locate` does not search file contents, check a file's checksum, or provide the same arbitrary size/time/owner predicates as `find`. A filename ending in `.csv` can be a directory or a symbolic link. A path named `checkpoint.bin` need not contain a valid model checkpoint.

### 3.3 Why indexes can reduce work

A full traversal repeatedly visits directories and may request metadata. An index amortizes that collection effort across subsequent queries. Its representation may compress shared pathname prefixes, or organize candidates so fewer records need to be examined. Different implementations choose different structures.

For example, plocate uses an inverted index of three-byte sequences (trigrams). A posting list associates a sequence with candidate pathname blocks. Consider this simplified ASCII example, using single path records rather than actual internal blocks:

| ID | Stored basename | Relevant trigrams |
|---|---|---|
| 1 | `model-a.bin` | `mod`, `ode`, `del` |
| 2 | `model-b.bin` | `mod`, `ode`, `del` |
| 3 | `module.py` | `mod`, `odu`, `dul` |
| 4 | `notes.txt` | none of those |

Query `model` gives `mod`, `ode`, `del`. Intersect the candidate sets `{1,2,3}`, `{1,2}`, `{1,2}` to obtain `{1,2}`. The query engine still checks the actual pattern against candidates, and applies its visibility policy. This is a teaching model, not the binary database format. Trigrams are byte sequences, not necessarily three Unicode characters. Short patterns and regular-expression searches may require much broader index scanning. Do not infer constant-time searches or universal speed rankings.

## 4. Implementations, availability and package requirements

The executable name does not identify its implementation. On some distributions `locate` points to plocate, on others to GNU locate, mlocate or another variant; minimal installations may include none. `updatedb` must be compatible with the query tool and database format.

| Family | Representative behavior | Caution |
|---|---|---|
| plocate | Posting-list index; supports explicit private database and update root; multiple patterns normally all match | Verify version, pruning policy, environment and visibility configuration |
| mlocate | Merges directory information from earlier index when possible; multiple patterns normally any match unless `-A` | Older installations; not guaranteed compatible with plocate binary database |
| GNU findutils locate | Filename database with its own update options and supported formats | GNU `updatedb` options differ from plocate; do not copy `-U`/`-l` blindly |
| BSD or other locate variants | Implementation-dependent storage, matching and update mechanisms | Local manuals govern; no universal Linux syntax |

Debian 13 has a `plocate` package in its official repository; Fedora also packages plocate. Availability on a particular release, architecture, enterprise mirror or minimal container must be checked locally. Package naming and `locate` alternatives are distribution choices, not Linux kernel requirements. Having GNU `find` installed does not prove that GNU `locate` is installed.

**Read-only discovery (R):**

```bash
for tool in find locate updatedb plocate mlocate; do
    if command -v "$tool"; then
        printf '%s available\n' "$tool"
    else
        printf '%s unavailable in current PATH\n' "$tool"
    fi
done
```

Use `command -v` results as a first check, not proof of package trust or even a particular binary (aliases, functions and wrappers can affect resolution). Inspect `type -a locate updatedb` where available. Consult `man locate`, `man updatedb`, and, if present, `man updatedb.conf`. If a trusted implementation documents `--version`, use it to identify the executable. For the private plocate example below use `plocate --version` and `updatedb --version` after confirming both are the trusted matching utilities. A missing manual is not a missing command; `command -v` checks shell resolution rather than every installed file.

For package discovery on a matching Debian/Ubuntu family, `apt-cache policy plocate` can show installed and candidate versions from available metadata. On an RPM family, `rpm -q plocate` checks installed package state; package repository inquiries can cause metadata refresh or network access, so perform them only with appropriate approval. Offline or stale metadata cannot establish global availability. The package-management lessons 24–26 teach trust and installation properly. If a guest already has the package, no install is needed. Otherwise request an approved guest image or instructor-provisioned package from its signed distribution repository, review dependencies, disk/network use and possible post-install indexing/timer activation before accepting changes. Never install a guessed package, download a random binary, or use a package-install command merely to satisfy this optional lab. The fallback below requires no extra package.

## 5. Query semantics and command reference (plocate track)

The following is **documented syntax** for plocate; `locate` can be substituted only after confirming it invokes a compatible plocate implementation. In each row, `"$DB"` represents an initialized private database from section 10. Do not execute these fragments until that lab is admitted and its variables established. All queries in this section assume `LOCATE_PATH` is unset; with plocate that variable can append other databases even when `-d` is supplied. The guided script uses `env -u LOCATE_PATH` explicitly. Database path parsing supports colon-separated lists and escape characters, so the exercise rejects those characters in the lab path.

| Syntax after `env -u LOCATE_PATH plocate -d "$DB"` | Meaning |
|---|---|
| `checkpoint` | Case-sensitive substring of full stored path |
| `-b checkpoint` | Substring restricted to basename; output still full path |
| `-b '*.bin'` | Basename glob ending in `.bin`; quote the pattern |
| `-i -b 'MODEL-A.BIN'` | Case-insensitive basename substring under locale rules |
| `-b model bin` | Both substrings must match for plocate; not equivalent on all variants |
| `-c -b '*.bin'` | Count matches, not count of distinct inodes or verified payloads |
| `-l 5 -b checkpoint` | Stop at up to five matching entries; not a completeness guarantee |
| `-e -b 'old.bin'` | Filter recorded names using a current existence check |
| `-0 -b '*.bin'` | NUL terminator per pathname, safe framing for compatible consumers |

The `-l` option here means **limit** in the query tool. In plocate's `updatedb` it means **require-visibility flag**. Always interpret the option in its own command context.

### 5.1 Matching a basename versus whole path

Illustrative database contents:

```text
/lab/model-cache/readme.txt
/lab/artifacts/model-v1.bin
/lab/artifacts/Model-v2.bin
/lab/artifacts/old-model.bin.bak
/lab/artifacts/model-dir.bin
```

Assuming all are indexed and visible, a default substring `model` matches the first, second, fourth and fifth paths (case-sensitive). `-b model` removes the first path from that set, because only its parent contains the substring. `-b '*.bin'` matches the second, third and fifth paths. It is a glob, not a regular expression; the `*` allows any prefix before `.bin`. The fifth path might be a directory. `-i -b model` includes the uppercase `Model-v2.bin`. These are illustrative predictions, not observed command outputs.

Always quote wildcards; otherwise the shell can expand them in the current working directory before passing arguments to the tool. A plain string matches a substring; once an unescaped glob metacharacter is present, plocate treats the pattern as a glob. Use explicit `*` on both sides when the desired glob is intended to match a substring. Regular-expression flags exist, but their detailed syntax, implementation differences and advanced processing belong to the next text/data module. Do not equate `-b name` with exact basename equality.

### 5.2 Exit status and output safety

For plocate, 0 ordinarily means at least one match (also successful help/version); 1 can indicate no matches **or an error**. For its updater, 0 indicates successful update and 1 indicates an error. Other implementations may use different conventions. Capture the status immediately and examine stderr. A successful `find` with zero matches can have status 0, unlike plocate. A reported count of zero does not prove that a database was complete or that the file does not exist. A limit makes a count incomplete. Do not pipe queries into deletion, permission changes, shell execution or package actions.

For arbitrary filenames, newline-separated records can be ambiguous. NUL framing preserves spaces and embedded newlines; use a compatible consumer as practiced in lesson 11. Some tools quote terminal output but emit raw pathnames in pipes. A filename may contain control characters: do not display raw untrusted values or paste them into commands. Render safely (e.g. Bash `printf '%q\n' "$path"` for a single known value). Quoting output is not a grant of authority to act on a path. Avoid `eval`, unsafe shell expansion, unquoted variables and automatic execution of a search result.

## 6. How updatedb builds and maintains the database

```text
approved root + traversal policy + identity/namespace
                         |
                         v
                  directory collection
                         |
                exclusions and visibility
                         |
                         v
         encode names / construct search structures
                         |
          previous index may be reused where supported
                         |
                         v
                selected database file
                         |
                 future locate queries
```

`updatedb` does not subscribe to all future filesystem operations. Each run gathers an inventory according to a root, access rights and pruning configuration. Implementations such as plocate can reuse earlier directory information to avoid revisiting unchanged directories; other implementations differ. Directory changes during collection and unsuccessful updates can leave omissions or stale data. Even a successful update is not a promise of a complete, instantaneous, authorized view of every filesystem.

In a conventional plocate installation, the default database is commonly `/var/lib/plocate/plocate.db` and `/etc/updatedb.conf` controls exclusions. The distribution may run a systemd timer; cron or administrator-defined schedules are also possible depending on implementation and packaging. Do not assume a timer exists, is enabled, or has completed successfully. A schedule is intention, while a successful run plus coverage verification is evidence. Database modification time can suggest when a database artifact changed but does not prove that all entries were observed at that time. Clock shifts, copies and directory reuse complicate interpretation.

### 6.1 Exclusion policy (illustrative configuration, not an instruction to apply)

```text
# Example policy fragment for plocate; DO NOT install or source it.
PRUNEFS = "proc sysfs tmpfs"
PRUNENAMES = ".cache"
PRUNEPATHS = "/srv/example-scratch /mnt/example-excluded"
PRUNE_BIND_MOUNTS = "yes"
```

| Setting | Role | Consequence |
|---|---|---|
| `PRUNEFS` | Skip scanning listed filesystem types | A mounted subtree may be omitted, including other mounts below it |
| `PRUNENAMES` | Skip directories of exact listed names | A `.cache` directory at any applicable depth may not be traversed; not a glob list |
| `PRUNEPATHS` | Skip directories at specified paths | Their descendants may be absent even when they exist |
| `PRUNE_BIND_MOUNTS` | Control traversal of bind mounts | Can avoid repeated traversal; some Btrfs subvolume layouts need special care |

With plocate, a pruned directory's name can still be stored even when its descendants are excluded. Do not interpret a hit for the parent as evidence of descendant coverage. The example values are illustrative, not universal defaults. A local policy may intentionally exclude network filesystems, temporary paths, removable media or large dataset trees. `/proc`, `/sys` and many `/dev` entries are dynamic interfaces rather than ordinary durable artifacts; a broad scan is inappropriate. A mounted filesystem that was unavailable during indexing may be absent. Do not change exclusions merely to find a file. Use a bounded live search when authorized.

Plocate uses a specific text configuration syntax; GNU locate's updater can instead use environment variables, local configuration scripts and options. Do not source an unfamiliar configuration file into your shell. Read only authorized configuration; never copy real exclusion lists into public logs, as those lists may reveal infrastructure or sensitive locations. Inspect timer status only on an authorized guest using later service-management knowledge. Do not start or enable timers here.

## 7. Freshness, stale results and verification

Suppose a successful index build observed `data/old.bin` and `data/keep.bin` at 09:00. At 09:15 an application renames `old.bin` to `new.bin`, preserving the underlying object. At 09:30 you search the old index. The logical inventory is:

| Name | Indexed at 09:00 | Present at 09:30 | Classification relative to now |
|---|---|---|---|
| `old.bin` | yes | no | stale positive |
| `new.bin` | no | yes | stale negative |
| `keep.bin` | yes | yes | current name hit |
| `never.bin` | no | no | absent in this known fixture |

A name can also remain unchanged while its inode, contents, type or permissions change; the hit is then not proof of object identity or data integrity. A dangling symlink can remain a valid directory entry even when its target no longer exists. Plocate `-e` checks recorded path existence without following final symlinks, so a dangling link may still be returned. mlocate's default link-following behavior differs. Verify both the link object and the intended target with relevant local commands. `test -e` follows the final symbolic link; `test -L` checks the link itself. `stat` without `-L` inspects the final link object on GNU systems; `stat -L` follows it. Do not follow untrusted links beyond the approved root.

### 7.1 A simple numerical freshness model

If index updates are planned every 6 hours and the most recent successful update completed at 08:00, the database artifact is 3 h 40 min old at 11:40. A file created just after its directory was last scanned might not appear until the next successful scan. Under ideal assumptions (instantaneous regular refresh, all relevant directories included, no failures), the wait for a new entry is between approximately zero and six hours. Real collection durations and delayed or missed jobs can make it longer; an excluded path may never appear at all. Do not treat the schedule as a guaranteed maximum age or infer per-entry age from database mtime.

For the two-name matching set `I = {old.bin, keep.bin}` and current set `L = {new.bin, keep.bin}`:

- Common names: `I ∩ L = {keep.bin}`.
- Stale positives: `I − L = {old.bin}`.
- Missing indexed names: `L − I = {new.bin}`.
- In this deliberately complete synthetic example, precision = 1/2 = 50%; recall = 1/2 = 50%. These are optional reasoning metrics for names, not permissions or content verification. Never compute them using an unknown or incomplete reference inventory.

### 7.2 Independent verification workflow

1. Write down the intended root and exact search objective; confirm authorized access and actual mount context.
2. Identify the implementation, selected database, likely update time and relevant exclusions. Do not widen scope if this information is unavailable.
3. Query a known harmless basename or the private index. Treat returned paths as candidates.
4. Verify candidates through a fresh bounded `find` or direct inspection of an already known safe path. Compare against the independently written fixture list. Inspect type, owner/mode where needed and link behavior; a basename match alone is inadequate.
5. If there is no hit, check query semantics, case, database availability, freshness, visibility and exclusions. Use a current bounded search to check the specific expected location. Record errors and incomplete coverage.
6. For any proposed mutation, revalidate authorization and actual object at time of action; do not automate a mutation from a stale list. Do not perform such mutations in this lesson.

A fresh `find` is preferable for current inventory within a defined accessible root, but it can also miss entries due to permissions, races or boundary choices. A successfully empty bounded search supports only the stated scope and predicate at observation time.

## 8. Security, privacy and access controls

A filename alone can reveal a project, customer, deployment version, experiment, incident or identity even without exposing file contents. Database permissions are therefore part of data protection. Privileged system indexers can observe more paths than ordinary users. Secure packaging must protect the underlying database and enforce visibility in the query path, not merely depend on a setting in a config file.

In typical correctly configured plocate system indexing, the query executable has special group access to a restricted database; the tool checks parent-directory visibility for the calling user before reporting names. This is not a content-read test. A user who can discover a name may not have read permission on the file itself. ACLs, mandatory access control, namespaces and mounted storage can add restrictions. This security design differs across implementations. Never use root to make a learner query succeed; it invalidates the ordinary-user test and may disclose private names.

The private-database example in section 10 deliberately uses the documented `-l 0` **only** on a new, single-user, synthetic subtree. It disables the requirement to enforce visibility for those database entries. The option is not a recommendation for any shared database: every reader of such a database can obtain the indexed names. In plocate, visibility enforcement depends on database ownership/group and access mode as well as the visibility flag; an ordinary user's custom database must not be treated as a secure multi-user index. The example sets a private parent and restricts the database to the owner. Do not change system setgid bits, database ownership or permissions, or share the database for convenience. No real sensitive data is acceptable even in this private exercise.

Other risks and mitigations:

| Risk | Mitigation |
|---|---|
| Indexing secrets or unrelated home directories | Limit root to known synthetic directory; never use broad privileged updater |
| Accidentally querying a default/global database | Explicit `-d`, unset extra database environment; stop on mismatch |
| Database file readable by others | Private parent, restrictive creation mask, check mode/owner, no exports |
| Filename control characters or shell metacharacters | Quoted operands, NUL records, safe rendering, no eval or execution |
| Stale path points to newly replaced object | Recheck type, identity, allowed root and authorization; do not automate changes |
| Indexing load on shared disks | Limit collection and query scope, avoid unnecessary rebuilds, coordinate with owner |

## 9. Guided practical investigation — executable fallback (no locate required)

**Evidence class:** the snapshot-query mechanism below is a simulation (S), while the Bash, `find`, `stat`, move and cleanup results you actually observe are execution evidence (E) for those commands only. The NUL-separated snapshot is not a plocate or mlocate database, has no search optimization or visibility filtering, and must never be passed to `locate`.

**Preparation:** read all blocks. Start a new non-root Bash session. Verify that `$HOME` is an authorized Linux-native private location with no host sharing; stop if not. Check `command -v bash find stat mktemp chmod mkdir mv rm rmdir id`. This experiment uses fewer than ten tiny files and a few hundred bytes of snapshot data, with normal filesystem overhead. No network, package installation or system configuration changes are required. Run the following four blocks in the **same dedicated shell**, one at a time, stopping on any unexpected failure. The `exit 1` guards terminate that shell only. The directory is never shared or concurrently modified. GNU chmod’s explicit five-digit `00700` also clears inherited special mode bits on the newly created directory; verify the resulting mode rather than assuming it. Do not rerun a mutation block in the same fixture.

### A. Establish the private fixture and capture the snapshot

```bash
set -u
[ "$(id -u)" -ne 0 ] || exit 1
cd -P -- "$HOME" || exit 1
# Confirm this physical home is the approved location before proceeding.
HOME_PHYS=$(pwd -P) || exit 1
umask 077
LAB=$(mktemp -d -- "$HOME_PHYS/locate-sim.XXXXXXXX") || exit 1
chmod 00700 -- "$LAB" || exit 1
[ "$(stat -c '%a' "$LAB")" = 700 ] || exit 1
cd -P -- "$LAB" || exit 1
[ "$(pwd -P)" = "$LAB" ] && [ -O . ] || exit 1
LAB_ID=$(stat -c '%d:%i' .) || exit 1
mkdir data || exit 1
printf 'old\n' > data/old.bin || exit 1
printf 'keep\n' > data/keep.bin || exit 1
# Independent planned inventory: old.bin, keep.bin (both regular files).
find data -maxdepth 1 -type f -print0 > snapshot.nul || exit 1
[ -f snapshot.nul ] && [ ! -L snapshot.nul ] && [ -O snapshot.nul ] || exit 1
[ "$(stat -c '%a' snapshot.nul)" = 600 ] || exit 1
stat -c 'snapshot bytes=%s mode=%a' snapshot.nul || exit 1
```

The snapshot uses a relative path root; actual plocate private updates normally store absolute paths. Here the two records have lengths 12 and 13 bytes respectively, plus a NUL byte each, so expected total is 27 bytes. GNU `stat` reports byte length, not disk allocation. The order of `find` results is not prescribed. A mode other than owner-only read/write should be investigated, not blindly corrected on an existing file. This snapshot is newly created; it inherits the restrictive mask, subject to filesystem and ACL behavior.

### B. Define a tiny simulated query and compare initial state

```bash
snapshot_query() {
    local needle=$1 path base count=0
    while IFS= read -r -d '' path; do
        base=${path##*/}
        if [[ "$base" == *"$needle"* ]]; then
            printf '%q\n' "$path"
            count=$((count + 1))
        fi
    done < snapshot.nul || return 2
    printf 'simulated matches=%s\n' "$count"
}
snapshot_query '.bin' || exit 1
find data -maxdepth 1 -type f -name '*.bin' -print || exit 1
```

The function demonstrates a linear scan of stored names: read each NUL record, strip the directory prefix, match a literal substring and display a safely quoted candidate. It does not model plocate's binary index, error statuses, locale handling, glob pattern interface or security checks. The output count is a teaching convenience; it is not `locate -c`. Both views should contain `data/old.bin` and `data/keep.bin` in any order. The expected result comes from your fixture plan, not a second copy of the same search.

### C. Change the live directory, detect stale and missing names

```bash
[ -f data/old.bin ] && [ ! -L data/old.bin ] || exit 1
[ ! -e data/new.bin ] && [ ! -L data/new.bin ] || exit 1
mv -- data/old.bin data/new.bin || exit 1
printf 'Old snapshot:\n'
snapshot_query '.bin' || exit 1
printf 'Live names:\n'
find data -maxdepth 1 -type f -name '*.bin' -print || exit 1
[ ! -e data/old.bin ] && [ ! -L data/old.bin ] || exit 1
[ -f data/new.bin ] && [ ! -L data/new.bin ] || exit 1
stat -c '%n %F %s' data/new.bin data/keep.bin || exit 1
```

Predict and compare: snapshot reports old and keep; live search reports new and keep. `old.bin` is stale; `new.bin` is missing from the snapshot. The rename preserves the synthetic payload; it does not intentionally destroy a file. Check the new path and type directly. Both lists describe a different observation time; the snapshot remains the same because no refresh occurred.

### D. Refresh, verify and clean up

```bash
find data -maxdepth 1 -type f -print0 > snapshot.nul || exit 1
snapshot_query '.bin' || exit 1
find data -maxdepth 1 -type f -name '*.bin' -print || exit 1
# Guard the cleanup by confirming the exact admitted fixture.
[ "$(pwd -P)" = "$LAB" ] && [ -O . ] || exit 1
[ "$(stat -c '%d:%i' .)" = "$LAB_ID" ] || exit 1
[ -d data ] && [ ! -L data ] && [ -O data ] || exit 1
for item in data/new.bin data/keep.bin snapshot.nul; do
    [ -f "$item" ] && [ ! -L "$item" ] && [ -O "$item" ] || exit 1
done
rm -- data/new.bin data/keep.bin snapshot.nul || exit 1
rmdir -- data || exit 1
cd -P -- "$HOME_PHYS" || exit 1
rmdir -- "$LAB" || exit 1
[ ! -e "$LAB" ] && [ ! -L "$LAB" ] || exit 1
printf 'Private simulation cleanup verified\n'
```

Expected after refresh: the two inventories agree; the new path appears, the old path does not. `rmdir` refuses to remove nonempty directories, which helps protect unexpected artifacts. If any check fails, stop, record the condition, leave the private fixture for inspection and do not escalate or use recursive deletion. If you need a preserved evidence record, write observations outside this fixture in your approved notes before cleanup; never copy a private search database. No backup of original user data is needed here because the fixture was created solely for this exercise and contains no original data.

## 10. Optional real private plocate experiment — compatible guest only

This is a documented hands-on procedure, not a requirement to install tools immediately. If `plocate` and its matching `updatedb` are missing, complete section 9 and mark the real utility competency pending. Confirm local manuals support every option below (`-l`, `-U`, `-o` for updatedb; `-d`, `-b`, `-0`, `-e`, `-c` for plocate). Use an admitted non-root disposable Linux VM with trusted matching package and a small Linux-native private home. No network mounts, no host shares, no other user's files. Read current exclusion policy only if authorized; if it excludes the synthetic root, use another approved lab location or defer. Do not override global pruning or visibility. The one private visibility setting described above is restricted to the synthetic root, and the database file must remain private.

**Preflight:** ensure the lab root will not contain `:` or backslash (database list/escape syntax) and there are no bind mounts or external links within it. Confirm the two binaries resolve to the installed trusted utilities, not arbitrary functions or scripts; verify their versions. If the environment is unfamiliar, stop. The procedure uses a small private database; the updater may nevertheless consult local mount/configuration metadata. Do not run it in an environment lacking authorization for those observations.

Run in a new dedicated Bash session, block E then F then G. The helper `query` always specifies the private database and removes extra database paths. The script intentionally treats the positive query failures as stops and captures ambiguous nonzero outcomes for expected misses. It does not treat those outcomes alone as proof of absence.

### E. Build an index of only the synthetic root

```bash
set -u
[ "$(id -u)" -ne 0 ] || exit 1
command -v plocate >/dev/null && command -v updatedb >/dev/null || exit 1
cd -P -- "$HOME" || exit 1
HOME_PHYS=$(pwd -P) || exit 1
case "$HOME_PHYS" in *:*|*\\*) exit 1;; esac
umask 077
LAB=$(mktemp -d -- "$HOME_PHYS/locate-real.XXXXXXXX") || exit 1
chmod 00700 -- "$LAB" || exit 1
[ "$(stat -c '%a' "$LAB")" = 700 ] || exit 1
cd -P -- "$LAB" || exit 1
[ "$(pwd -P)" = "$LAB" ] && [ -O . ] || exit 1
LAB_ID=$(stat -c '%d:%i' .) || exit 1
mkdir data || exit 1
printf 'old\n' > data/old.bin || exit 1
printf 'keep\n' > data/keep.bin || exit 1
DB="$LAB/private.db"
ROOT="$LAB/data"
[ ! -e "$DB" ] && [ ! -L "$DB" ] || exit 1
# Private synthetic database ONLY. Never use this flag for a shared index.
updatedb -l 0 -U "$ROOT" -o "$DB" || exit 1
[ -f "$DB" ] && [ ! -L "$DB" ] && [ -O "$DB" ] || exit 1
chmod 600 -- "$DB" || exit 1
[ "$(stat -c '%a' "$DB")" = 600 ] || exit 1
query() { env -u LOCATE_PATH plocate -d "$DB" "$@"; }
query -b '*.bin' || exit 1
query -c -b '*.bin' || exit 1
find "$ROOT" -maxdepth 1 -type f -name '*.bin' -print || exit 1
```

Expected (documented/illustrative): two basename hits and count 2. Independently verify their exact absolute paths against the two files created. Stop if output includes unrelated paths, if the count differs, or if the updater produces unexpected diagnostics. The database is deliberately outside its scanned subtree to avoid self-indexing. Do not proceed until its owner, mode, scope and intended matching set are verified. The explicit `chmod 600` applies only to the new owner-owned database; the parent remains private even during creation. If ACL policy or the filesystem prevents privacy verification, stop. No global database is selected or overwritten by design.

### F. Verify stale results and refresh

```bash
[ -f data/old.bin ] && [ ! -L data/old.bin ] || exit 1
[ ! -e data/new.bin ] && [ ! -L data/new.bin ] || exit 1
mv -- data/old.bin data/new.bin || exit 1
query -b '*.bin' || exit 1
query -e -b '*.bin' || exit 1
if query -b new.bin; then
    printf 'Unexpected indexed new name; investigate\n' >&2
    exit 1
else
    rc=$?
    printf 'new name query status=%s; inspect stderr too\n' "$rc"
    [ "$rc" -eq 1 ] || exit 1
fi
find "$ROOT" -maxdepth 1 -type f -name '*.bin' -print || exit 1
[ -f data/new.bin ] && [ ! -L data/new.bin ] || exit 1
[ ! -e data/old.bin ] && [ ! -L data/old.bin ] || exit 1
[ -f "$DB" ] && [ ! -L "$DB" ] && [ -O "$DB" ] || exit 1
updatedb -l 0 -U "$ROOT" -o "$DB" || exit 1
[ -f "$DB" ] && [ ! -L "$DB" ] && [ -O "$DB" ] || exit 1
chmod 600 -- "$DB" || exit 1
[ "$(stat -c '%a' "$DB")" = 600 ] || exit 1
query -b '*.bin' || exit 1
query -c -b '*.bin' || exit 1
find "$ROOT" -maxdepth 1 -type f -name '*.bin' -print || exit 1
```

Expected before refresh: default query still includes old and keep; existence-filtered query includes only keep; new is absent from the old index. After refresh, expected names are new and keep. The existence filter cannot discover the new name. Compare exact candidate sets manually and investigate any differences before proceeding. If rapid directory changes and implementation-specific reuse affect results, document actual timestamps, diagnostics and observed outcomes; do not forcibly modify a shared database. The known positive hit and independent live check help interpret status 1, but do not disambiguate every possible error. A real test must capture stderr and evidence of the updater's success. A result is not guaranteed on every guest.

Optional fixture-only NUL demonstration (same fixture before cleanup):

```bash
query -0 -b '*.bin' > matches.nul || exit 1
while IFS= read -r -d '' path; do
    printf 'candidate=%q\n' "$path"
done < matches.nul
```

If you run it, verify the current directory is the admitted lab (physical path, owner and saved device/inode identity as in G), and verify `matches.nul` is a regular, owned non-link there. Remove only this file before G (`rm -- matches.nul` after verification). This output is a list of candidate names, not verified content. Never feed it into automated mutations.

### G. Guarded cleanup

```bash
[ "$(pwd -P)" = "$LAB" ] && [ -O . ] || exit 1
[ "$(stat -c '%d:%i' .)" = "$LAB_ID" ] || exit 1
[ -d data ] && [ ! -L data ] && [ -O data ] || exit 1
for item in data/new.bin data/keep.bin "$DB"; do
    [ -f "$item" ] && [ ! -L "$item" ] && [ -O "$item" ] || exit 1
done
rm -- data/new.bin data/keep.bin "$DB" || exit 1
rmdir -- data || exit 1
cd -P -- "$HOME_PHYS" || exit 1
rmdir -- "$LAB" || exit 1
[ ! -e "$LAB" ] && [ ! -L "$LAB" ] || exit 1
printf 'Private index cleanup verified\n'
```

If any step fails, keep the new private fixture protected for inspection, do not broaden permissions, do not recursively delete, and never remove a global database or updater lock. A guest snapshot can be restored according to the prior stage's recovery contract if a separately approved installation occurred; package removal is not necessarily a complete rollback. The procedure itself requires no package change. Document a real test separately from the fallback. If only section 9 was executed, mark section 10 P (pending).

## 11. Performance, troubleshooting and engineering judgment

### 11.1 Amortized work — illustrative calculation

Assume one bounded live scan costs 2 s, one index build costs 12 s and one indexed query costs 0.05 s. These are invented teaching inputs, not a measured benchmark. Ignore existence checks, filesystem cache, visibility checks, disk space and freshness for this simplified calculation.

For Q searches per one update interval:

```text
Live traversal cost = 2Q seconds
Indexed total cost  = 12 + 0.05Q seconds
Break-even: 2Q > 12 + 0.05Q
            1.95Q > 12
            Q > 6.1538...
```

At Q=6, live=12 s and indexed=12.30 s; at Q=7, live=14 s and indexed=12.35 s. Seven searches is the smallest integer for which the modeled index work is lower. At Q=20, live=40 s and indexed=13 s, a 27 s reduction (67.5% of modeled work). This is not a production latency prediction. Updating in the background may move cost away from query latency while still consuming system resources. If workload freshness requires an update before every query, this model may no longer favor indexing. Short queries, regexes, a large database, cold caches, disk contention or existence filtering change results.

A meaningful comparison uses the same authorized directory coverage, same expected result set and matching semantics, explicit freshness policy, same hardware and cache conditions, measured build/query time and resource use. Do not benchmark a global system scan or artificially create millions of files. A tiny lab primarily demonstrates semantics, not throughput. This lesson does not measure index build performance because the actual tool may be unavailable. Detailed performance profiling belongs in Module 05.

### 11.2 Troubleshooting decision table

| Observation | Likely hypotheses | Safe verification and next action |
|---|---|---|
| `locate` not found | Missing binary, PATH issue | `command -v`, trusted package inventory, local docs; use fallback |
| Query tool exists but updater does not | Split package, incompatible install, PATH | Identify both implementations; no update until verified |
| Database cannot be opened | Missing/wrong path, permission, wrong format, unbuilt index | Check intended private path, owner, mode, version; inspect stderr; don't sudo or chmod global index |
| `locate` reports zero or status 1 | No match, error, stale DB, exclusion or invisible path | Review stderr and known positive query; compare bounded live search |
| File was renamed but old path is reported | Stale indexed pathname | Verify old/new names independently; private refresh if authorized |
| `-e` still misses new file | Existence filter does not add entries | Live search or authorized refresh |
| `-e` returns dangling link | Implementation checks final link object | Inspect link/target separately within boundary; don't follow external path |
| Basename query misses parent name | `-b` removes directory portion from matching | Use intended full-path pattern on private DB |
| `locate` and `find` disagree on counts | Different roots, time, type predicate, links, visibility or limit | Align search definition; compare actual sets, not just counts |
| Query searches unrelated DB | `LOCATE_PATH`, wrong `-d`, wrong tool/alias | Stop, clear extra database selection, confirm trusted implementation |
| Excluded parent appears but children absent | Pruning stores directory name but not contents | Inspect applicable policy; use bounded live search; do not edit shared config |
| DB file timestamp is recent but results incomplete | Partial coverage, changed tree, reused data, failed/limited scan | Verify update evidence and scope; do not equate mtime with completeness |
| Slow lookup or rebuild | Broad pattern, large DB, storage load, visibility/existence work | Narrow query, coordinate refresh, inspect workload budget; no uncontrolled scan |

### 11.3 Environment compatibility

- **Native Linux/full VM:** availability and policy are release-specific. A disposable VM with the matching plocate package is the preferred optional real exercise. A primary Linux host permits only authorized non-root read-only or private fixture work, not package/timer/index changes outside the fixture.
- **WSL 2:** use Linux-native storage and verify mount context. A Windows-mounted drive can expose different permission/metadata behavior; do not index it. Scheduling depends on environment and configuration; do not assume systemd or an active timer.
- **Containers:** often lack index tools and persistent global databases. Mount namespace and container volume lifetime constrain observations; a container index is not a host inventory. Do not add capabilities, privileged containers or host mounts for this lesson.
- **Remote/network filesystems:** exclusion rules, connectivity, server access and caching can change coverage or observed state. Do not mount or scan network shares in this lesson; Module 02 SC12 and Module 04 address those foundations.
- **Non-GNU or older implementations:** query options, status codes, locale, database formats and updater flags can differ. Follow local documentation and mark unsupported activities pending rather than translating options by guesswork.

### 11.4 Real-world engineering use cases

| Situation | Appropriate search strategy | Verification before relying on result |
|---|---|---|
| Developer remembers part of a config filename | Authorized index for initial discovery | Current path and config owner; service actually using it |
| Data engineer needs current batch files | `find` in the specific authorized dataset partition | Expected file inventory, types and pipeline completeness |
| ML engineer investigates missing model checkpoint | Index for historical candidate path; live search in known model directory | Registry/run ID, actual file, integrity and intended model version |
| SRE investigates service log path | Known service configuration plus bounded live search; index may assist discovery | Log writer, rotation and current service state |
| AI infrastructure engineer estimates artifact storage | Live scoped inventory, later capacity measurement | Allocated space, links, active users and mount capacity; no inference from index counts |
| Agentic workflow suggests a path | Treat agent output as untrusted candidate | Verify with scoped tools, redact path evidence and require approval for any mutation |

Indexed filenames are not a substitute for a model registry, dataset catalog, authorization decision, backup manifest, checksum or observability system. Use them where the intended task is discovery rather than a guarantee of current state. Prefer the least-cost method that satisfies freshness, correctness and security requirements.

## 12. Independent practice, evidence and mastery gate

Attempt these after completing the guided work. Recreate a fresh tiny synthetic fixture under the same admission rules. Do not copy guided solutions or change global database policy. Use a paper or executable snapshot simulation where the real utility is missing, but record the live index competency as pending. Complete solutions are intentionally withheld.

| Exercise | Independent task | Evidence/oracle |
|---|---|---|
| 1 | Draw the live-search and indexed-search architecture, showing where metadata and filtering occur | Explain each stage in your own words |
| 2 | Identify installed query/updater implementation and any missing utilities | Local resolution, version/manual evidence; no installation |
| 3 | Prepare paths with parent-name and basename collisions; predict whole-path substring versus basename glob | Handwritten list; verify in private index if available |
| 4 | Compare a case-sensitive match with case-insensitive matching on ASCII synthetic names | Positive and negative expected cases |
| 5 | Capture a snapshot, rename one file and add another; classify current hits, stale hits and missing names | Independent live inventory and direct type checks |
| 6 | Explain what an existence filter can and cannot repair; reason about a dangling link | Truth table for name/target existence; no external link traversal |
| 7 | Given a policy excluding a directory name, filesystem type and path, predict which descendants may be omitted and why a parent might still match | Annotated tree and local documentation; do not edit policy |
| 8 | Propose a secure private synthetic index; explain database read access, visibility flag and why shared indexing is different | Design review, restrictive boundary and cleanup plan |
| 9 | Calculate refresh delay and break-even query count for a different hypothetical update frequency and query cost | Show assumptions, units and arithmetic |
| 10 | Distinguish a successful empty `find` from plocate status 1; design checks for database error versus no hit | Exit status and diagnostics, known positive oracle, current bounded search |
| 11 | If tools are available, build private index, compare default and existence-filtered queries, refresh and verify; use a harmless filename containing a space | Actual observed sets, status, database permission check, cleanup; otherwise P |
| 12 | Diagnose a missing checkpoint path without touching real model artifacts or broadening privileges | Decision tree, evidence boundaries, escalation and safe handoff |

### Evidence record

Use D (documented), I (illustrative), S (simulated), E (observed), P (pending). For each activity record: lesson path; authorized environment and identity class (not real account name); Bash/find/query/updater versions; root and namespace boundary; chosen database (redacted); exclusion/visibility assumptions; safety class; expected name set; exact command; immediate status; relevant stdout/stderr with redaction; actual observed result; independent live oracle and type check; discrepancy and remediation; cleanup; evidence classification. Document unperformed actions separately. Never publish a raw database, actual host inventory, secret-bearing filenames or unrelated access policy. A simulation is not evidence of real updater or query execution.

### Mastery criteria (proposed lesson-level gate)

- Without AI or notes, explain the index lifecycle, why name discovery differs from metadata/content verification, and the two stale-result categories.
- Independently choose live versus indexed search for at least three realistic cases; justify freshness, cost and access constraints.
- Predict matching and exclusion behavior; distinguish basename, whole pathname, substring and glob, and implementation-specific multiple-pattern semantics.
- Correctly reason through the freshness and cost calculations and identify their assumptions.
- Demonstrate an independently verified stale-name and missing-name case in a safe fixture, and correctly interpret an ambiguous no-match/error status.
- Demonstrate real private index creation, query, refresh, existence-filter comparison and cleanup in a compatible admitted environment before marking that practical competency demonstrated. Without it, record a conceptual/simulation pass only, with live mastery pending.
- Pass all safety checks, protect index metadata and refrain from global rebuilding, unauthorized discovery or automatic mutations. Any unsafe action or missing independent evidence requires remediation and reassessment.

Repeat failed activities using a different fixture. Complete this lesson's conceptual review before moving to the next subcategory; document any pending live competency for later completion before claiming module mastery. Lab 01 will combine hierarchy, virtual filesystems, inodes, `find` and indexed-search reasoning. The next scheduled lesson is [04 — users, groups, UIDs, GIDs, id, groups and getent](../SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md). It develops the identity foundation required to understand access-control and privilege decisions. Detailed package installation, scheduler configuration, advanced text processing, network filesystems and performance profiling remain with their designated lessons and modules.
