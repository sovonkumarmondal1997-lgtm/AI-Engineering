# 23 — `cmp`, `diff` and file integrity comparison

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC04-Archives-Compression-and-Integrity-Verification/`  
**Scheduled file:** 23/70 | **Original lesson:** 23  
**Study allocation:** approximately 3–4 hours, including practice and review; progress depends on demonstrated mastery rather than time spent.  
**Evidence notation:** D = documented behavior; I = illustrative example; S = simulation; E = personally observed execution; P = pending verification. Command outputs described as predictions are not learner evidence.

## 1. Purpose and learning outcomes

In Lesson 22 you learned how to compare candidate bytes against an expected digest. This lesson asks a complementary question: when both files are available, how do you determine whether their content is identical, and if not, describe the difference accurately? For example, a restored ML model checkpoint must agree byte-for-byte with its trusted source, while reviewing a service configuration requires understanding which settings changed. These questions demand different tools and acceptance policies.

By the end, you should be able to:

- Explain the distinction between byte equality, line-oriented differences, normalized equivalence, metadata equality and application-level correctness.
- Select `cmp` for exact binary or text-byte comparison and `diff` for text-change investigation.
- Interpret the first differing byte, EOF/prefix diagnostics, octal byte values, normal diff operations, context and unified hunks, and side-by-side output.
- Capture and distinguish GNU status 0 (equal under selected comparison), 1 (different), and 2 (trouble), even under shell error handling.
- Recognize limited comparisons and whitespace/case/line-ending normalization as deliberate reductions of scope, not proof of byte identity.
- Construct an admitted directory comparison from a bounded expected inventory, identify additions/removals/changes, and avoid unsafe traversal.
- Compare an original and restored object using content, digest, identity, expected metadata and application acceptance as separate gates.
- Investigate configuration drift and reproducibility without exposing sensitive output or modifying the active service configuration.
- Independently validate a comparison using expected byte values, line counts, trusted digests and a complete evidence record.

Scope: GNU/Linux foundational administration. Git history, patch application, three-way merge, language-specific parsers, secure descriptor-based filesystem traversal, large-scale distributed comparison and production deployment belong to later modules. Do not use a diff as an automatic authorization to edit, delete or deploy anything.

## 2. Prerequisites, progression and safe admission

| Prerequisite | Reuse in this lesson |
|---|---|
| Stage 1 overview and Module 01 command-line lessons | Shell argument parsing, quoting, exit codes, conditional commands, redirection and pipelines |
| [Lesson 03 — file types, inodes and links](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Path is not identity; inode and metadata are distinct from content |
| [Lesson 11 — scoped file search](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Inventory names and types before comparing a tree |
| [Lesson 06 — ownership and permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Read authorization; inspect mode, owner and group separately |
| [Lesson 07 — modes and umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Keep synthetic data and evidence private |
| [Lesson 10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Never escalate just to make a comparison succeed |
| [Lesson 13 — capacity](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Logical file sizes versus allocated blocks; space for reports |
| [Lesson 18 — durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Readable restored data does not demonstrate crash durability |
| [Lesson 19 — tar](19-tar-archive-creation-listing-and-safe-extraction.md), [Lesson 21 — ZIP](21-zip-unzip-and-archive-integrity.md) | Compare restored members, not just archive container bytes |
| [Lesson 22 — SHA-2 checksums](22-sha256sum-sha512sum-and-checksum-verification.md) | Trusted reference and exact inventory; provenance limitations |

Begin with §§3–5. Predict the worked examples on paper, then inspect local `man cmp`, `man diff` or their `--help` output; verify your implementation's options and status contract. Study the safety contract and admission gate before running §9. Finish with §11 independently and defend your conclusions without relying on command output alone.

**Safety classes:** R = bounded read-only inspection; F = changes only to newly created private synthetic fixtures; V = explicitly authorized disposable VM; H = high-impact/unapproved operations excluded. This lesson's executable block uses R/F only. The commands are not an invitation to compare an arbitrary live directory, a secret, a device, a FIFO, `/proc`, an active database, a customer dataset or an untrusted attachment. Do not operate on real system configurations or use `sudo` to defeat a denial. Do not send raw diffs, paths or digests of sensitive files to a shared terminal, ticket, remote logging service, chat or external AI system.

Admission for §9: ordinary trusted GNU/Linux Bash and GNU Diffutils/Coreutils, system Python 3 standard library (supplied helper, no programming prerequisite), non-root real/effective UID, zero effective/permitted capabilities, independently authorized local learner-owned home, no competing writers or inherited ACL policy that violates isolation. The private directory is not an isolation boundary against the same UID or administrators. The script checks space (16 MiB) and free inodes (100); limits individual output file size to 1 MiB, process virtual memory to 256 MiB, and individual comparison/helper time to 10 seconds. These are illustrative per-process guards, not aggregate quotas or a hostile-input sandbox. If a required utility or safety condition is unavailable, record P and use the paper exercises or an admitted VM. Never install packages or change your real home permissions just to force a pass. No VM-specific state change is required for this lesson.

## 3. Comparison fundamentals: decide what equality means

### 3.1 Five different comparison contracts

| Contract | Question | Suitable evidence | Not established |
|---|---|---|---|
| Exact content | Are the observed byte sequences identical? | Full unfiltered `cmp`, direct byte equality | Metadata, origin, future immutability |
| Text change | Which lines were inserted, deleted or changed? | `diff -u` on admitted text | Semantic correctness or unique edit history |
| Normalized content | Do inputs agree under an explicit normalization? | E.g. `diff --strip-trailing-cr` for an authorized CRLF policy | Byte identity |
| Object/tree equivalence | Are names, types, permissions, content and required topology correct? | Exact inventory, per-file comparison, separate metadata/link checks | Application health or independent recovery |
| Artifact provenance/application acceptance | Is this the approved artifact, suitable for the workload? | Trusted reference, signature/version policy, domain-specific validation | Universal safety or absence of future failures |

A file is a sequence of bytes reached through a pathname. Two names can refer to the same inode via hard links. Two distinct inodes can contain the same bytes. A symlink may resolve to a different object. `cmp` ordinarily compares the byte streams it opens, not the text of the names, the link target strings or the inode metadata. An empty result does not say whether you chose the correct versions. A sparse hole reads as zero bytes; equality does not imply identical allocated blocks or extents. A file's execute bit can change without changing any bytes, potentially changing behavior. A service config with matching bytes but different access policy can fail at startup.

```text
    authorized reference                 candidate
           |                                 |
      identity + scope                  identity + scope
           |                                 |
      admitted stable byte stream       admitted stable byte stream
           +------------------+--------------+
                              |
                    comparator + options
                              |
                 status + bounded evidence
                  /           |           \
             equal         different      trouble
                |             |             |
          remaining      investigate     stop / fix
          policy gates   disagreement    read scope
```

### 3.2 Byte alignment versus line alignment

Consider A = `alpha\nbeta\n` and B = `\nalpha\nbeta\n`. B adds one leading LF. A position-by-position comparison finds a difference immediately at byte 1; most subsequent offsets shift. The line comparison can retain `alpha` and `beta` as common lines and explain the change as one inserted blank line. `cmp -l` does not infer a move or insertion: it reports mismatched positions in the aligned byte streams plus EOF information where applicable. `diff` groups related changes into hunks based on matching lines. Duplicate lines can admit multiple valid alignments, so the edit description is not a historical account of exactly what a developer did. A minimal edit script is not necessarily the most useful explanation. GNU `diff --minimal` tries harder to find a smaller set of changes and can cost more time; no specific implementation algorithm or memory bound is assumed here.

**Worked example 1 (I):** A has 11 bytes (`alpha` = 5, LF = 1, `beta` = 4, LF = 1). B has 12. First unequal position is 1, not 0. Line difference can show a single addition; this does not mean only one offset differs. The byte comparison answers whether exact bytes agree, while text comparison explains one valid transformation.

### 3.3 Stable inputs and the meaning of a result

`cmp` and `diff` are not snapshot, locking, authentication or transaction APIs. Concurrent modification can invalidate a result, even if inode and timestamp checks happen to agree. For live systems obtain a versioned immutable artifact, a correctly quiesced snapshot or a protected working copy. Copying a live, changing multi-file database is not automatically a consistent snapshot. Reuse Lesson 18's publication and durability concepts. If the reference itself is compromised, byte equality merely establishes agreement with that compromised reference. Never change the expected baseline simply to pass verification.

## 4. `cmp` — byte-level comparison

### 4.1 Mechanism and observable behavior

For admitted ordinary files, compare matching offsets of the two logical streams. Implementations may use buffered reads, size/identity shortcuts or optimized memory comparisons rather than a literal byte-at-a-time loop. A full unfiltered match requires equal streams; a mismatching byte or unequal length is sufficient to disprove equality. When the shorter stream is a prefix of the longer, the first unmatched position is at the next byte after EOF; a diagnostic may report the shorter file rather than a pair of differing byte values. Line numbering in ordinary default diagnostic counts LF boundaries; it is not a Unicode character index. GNU versions can label the byte position `char` or `byte`; use the meaning, not a universal string match. For multibyte encodings one byte position may be inside a character.

| GNU form (D) | Purpose and limits |
|---|---|
| `cmp -- A B` | Default first mismatch or prefix report; no normal output on equality |
| `cmp -s -- A B` | Quiet decision; inspect status immediately, including trouble |
| `cmp -l -- A B` | List differing aligned byte positions in decimal and values in octal; prefix/EOF remains separately diagnosed |
| `cmp -b -- A B` | Include differing byte representations in diagnostic; potential content disclosure |
| `cmp -n LIMIT -- A B` | Compare at most LIMIT bytes, not necessarily the entire files |
| `cmp -i SKIP -- A B` | Ignore the initial SKIP bytes of both inputs |
| `cmp -i SKIP1:SKIP2 -- A B` | Different initial skips, useful for explicitly defined payload comparisons |
| `cmp -- A -` | Compare against stdin; only an admitted bounded stream and explicitly verified producer status |

Here A and B are placeholders, not commands to run on arbitrary paths. GNU `--` ends option parsing; quote actual paths and prefer explicit paths for a filename literally `-` (for example `./-`). `-l` can produce enormous output and expose byte values. Use it only with tiny safe examples. `-s` can hide diagnostics; status 2 still means trouble. A limit of zero, an identical prefix, or ignored initial bytes can yield a match while the full files differ. Do not use these options to certify complete restore equality. `cmp -v` prints version, not verbose differences; use `-l` for that. Short-option meanings are tool-specific: `cmp -i` skips bytes while `diff -i` ignores case; `cmp -s` is silent while `diff -s` reports equal files.

### 4.2 Worked example 2 — binary bytes and octal output (I)

```text
Position       1       2       3
Input A       00      41      0A   (hexadecimal)
Input B       00      42      0A
               =       !=      =
```

0x41 = 65 decimal = 1×64 + 0×8 + 1 = 101 octal. 0x42 = 66 = 102 octal. Thus `cmp -l` is predicted to show a row with fields `2 101 102` (spacing may vary). The first different byte is position 2 on line 1; NUL is a byte, not a terminator for a file. The Hamming distance between the two byte values is two bits (`0x41 XOR 0x42 = 0x03`), while exactly one byte position differs. Do not conflate a byte mismatch count with a bit distance. If both have length three and a third file has the same three bytes followed by `X`, the first file is a prefix, not equal. A comparison limited to one byte or skipping two bytes can accept the differing A and B; neither proves full equality.

### 4.3 Performance reasoning

For stable independent regular files of length N, a straightforward worst-case exact comparison must observe up to 2N input bytes if the streams agree or differ only near the end; this is an input-volume estimate, not a syscall count or time measurement. A first mismatch near the beginning can permit early exit. The tool may avoid some reads when metadata already suffices to prove a difference or both inputs are the same object. A streamed digest can be checked against a small trusted manifest when the original is elsewhere; generating a digest reads the candidate and uses CPU, but reuse of a previously trusted digest avoids retrieving the full original. For one local pair, full `cmp` does not require a separate digest calculation. Choose based on available reference, policy and I/O cost, not unsupported claims that one method is always fastest.

**Worked example 3 (I):** Two 8 GiB independent files contain up to 16 GiB of combined logical input. At a hypothetical aggregate read rate of 256 MiB/s, 16×1024/256 = 64 seconds of idealized read time. A previously trusted SHA-256 manifest requires reading only the 8 GiB candidate (32 seconds under the same rate), plus hashing and verification overhead. This excludes cache effects, storage concurrency, CPU and network time. Do not benchmark real large files in this lesson.

## 5. `diff` — textual comparison and output formats

### 5.1 Line-oriented mechanism

A text comparison recognizes line boundaries (LF on the GNU/Linux input stream), matches common sequences and describes insertions, removals and replacement groups in the requested format. The first operand is the baseline/from-file, the second is the candidate/to-file. Reverse the operands and the interpretation of additions/removals reverses. A modified line is commonly represented as a deletion followed by an insertion; there is no distinct universal `modified` marker in unified output. Repeated lines can be matched differently without changing the underlying correctness. For apparent binary inputs GNU `diff` normally emits a difference summary rather than detailed text hunks; do not rely on filename extensions to detect text. `diff -a` forces text treatment, potentially exposing raw control bytes or producing giant lines. Use `cmp` for binary identity rather than forcing arbitrary binary into terminal output.

| GNU form (D) | Use |
|---|---|
| `diff -- A B` | Normal output with `a`, `c`, `d` edit commands |
| `diff -u -- A B` | Unified format, default three context lines |
| `diff -U0 -- A B` | No surrounding unchanged context; can omit useful review context |
| `diff -c -- A B` | Separate old/new context sections |
| `diff -y -W 80 -- A B` | Side-by-side display with width limit; may truncate visual content |
| `diff -y --suppress-common-lines -- A B` | Focus display on differing lines |
| `diff -q -- A B` | Brief report of differences (not fully silent) |
| `diff -s -- A B` | Explicitly report equality |
| `diff -u --label BASELINE --label CANDIDATE -- A B` | Stable output labels without full paths/timestamps in headers; not content redaction |
| `diff -r -- DIR1 DIR2` | Recurse through corresponding names, only after bounded tree admission |
| `diff -qr --no-dereference -- DIR1 DIR2` | Brief recursive comparison without following symlinks as specified by GNU; not a security sandbox |

Normal format describes `old-range operation new-range`: `a` inserts after a location in the old file, `d` deletes old lines, `c` changes old lines into new lines. `<` marks old content; `>` marks new. Context output has separate old and new ranges and `!` for changed groups. Unified output is generally easier to review because it interleaves old/new and common context. Side-by-side markers commonly include `|` for differing paired lines, `<` for old-only, `>` for new-only; incomplete lines and width constraints can affect representation. A textual diff is a report, not an executable script to feed to a shell. Generating an edit script or applying `patch` is outside scope.

### 5.2 Worked example 4 — configuration drift and unified hunk (I)

Baseline (four lines):

```ini
mode=cpu
workers=2
legacy=yes
log=info
```

Candidate (four lines):

```ini
mode=cpu
workers=4
log=info
cache=on
```

Illustrative unified output (matches the known fixture in §9):

```diff
--- BASELINE
+++ CANDIDATE
@@ -1,4 +1,4 @@
 mode=cpu
-workers=2
-legacy=yes
+workers=4
 log=info
+cache=on
```

Read from top to bottom:

| Element | Meaning |
|---|---|
| `--- BASELINE` | Old file header (not a removed content line) |
| `+++ CANDIDATE` | New file header (not an added content line) |
| `@@ -1,4 +1,4 @@` | Old range starts at line 1, count 4; new range starts at line 1, count 4 |
| Leading space | Unchanged context line, counted in both ranges |
| `-workers=2` / `+workers=4` | Old/new values of a setting |
| `-legacy=yes` | Removal from baseline |
| `+cache=on` | Addition to candidate |

Old hunk count = common 2 + removed 2 = 4. New hunk count = common 2 + added 2 = 4. Net line-count change = 2−2=0, even though configuration changed. Do not count the two file headers as changed lines. A hunk with one line omits `,1`; for an empty range a zero count is shown (e.g. `@@ -0,0 +1 @@` for insertion into an empty file, where old position 0 denotes before the first line). Counts include context, not just changed lines. Incomplete final lines can be accompanied by a `\ No newline at end of file` diagnostic marker; that marker is not literal file content. A normal diff for the example may combine worker replacement and legacy removal into `2,3c2`, and append the cache setting with `4a4`. The exact grouping depends on matching and formatting options. The supplied helper reconstructs both known full-hunk byte sequences in memory and checks them against the source files; it does not apply a patch or claim to parse arbitrary diff syntax.

Configuration review requires understanding semantic impact. `workers=4` may increase CPU/RAM use; removing a legacy setting could change fallback behavior; enabling a cache could alter consistency or data retention. A line diff cannot establish that the receiving parser accepts the file, that repeated keys resolve correctly, that included files are unchanged or that actual running service configuration has changed. A later controlled deployment needs schema/config validation, authorization, backup, test, monitoring and rollback. Never reload a real service during this exercise.

### 5.3 Exact versus relaxed comparison

| Option | Difference that can be suppressed | Risk |
|---|---|---|
| `-i` | Letter case according to applicable locale | Case-sensitive keys or values may differ semantically |
| `-b` | Changes in amount of whitespace, including trailing whitespace | Distinct field separation or indentation may matter |
| `-w` | Whitespace within lines (not arbitrary insertion/removal of LF boundaries) | Can hide meaningful spaces in strings and code |
| `-Z` | Trailing whitespace | Trailing spaces can be data |
| `-B` | Changes consisting entirely of blank lines | Empty records or formatting can matter |
| `--strip-trailing-cr` | Trailing carriage return at line endings | LF and CRLF bytes are not equal |
| `-I REGEXP` | Changes in which every changed line in the relevant group matches | May hide important changes if policy is too broad |
| `-N` | Interpret an absent input as empty | Missing and present-but-empty may be treated alike; never substitute for exact inventory |
| `-x PATTERN`, `-X FILE` | Exclude matching directory entries | Coverage is narrower than the full tree |

Treat these as explicit equivalence-policy choices. Do not use `diff -w` to certify source code with significant indentation, CSV fields, secrets, shell scripts or binary artifacts. For example, `x = 1\n` and `x=1\n` compare equal with `-w` but differ under full `cmp`. `ready\r\n` has 7 bytes and `ready\n` has 6; `--strip-trailing-cr` can produce status zero despite differing bytes. `ready` without LF has 5 bytes and is not byte-identical to `ready\n`. UTF-8 normalization, BOM, invalid sequences, CRLF, tabs and locale can all affect rendering or interpretation. `LC_ALL=C` makes the synthetic examples' locale predictable, not every text file valid ASCII. Do not silently normalize data. If equivalence is wanted, specify exact transformation and compare raw originals as a separate audit; preserve unchanged trusted references.

**Worked example 5 (I):** A file has `x = 1\n` (6 bytes); B has `x=1\n` (4 bytes). Two spaces are removed. Full comparison returns different, whitespace-ignoring comparison may return equal. A release gate requiring byte fidelity must reject B; a documented formatting review might accept it. Neither result establishes that a programming language interprets the settings identically.

## 6. Status handling and shell integration

### 6.1 Three outcomes, not Boolean success/failure

| GNU `cmp` and `diff` status | Meaning | Engineering action |
|---:|---|---|
| 0 | No difference under selected comparison semantics | Continue remaining policy checks |
| 1 | Difference detected | Expected for drift investigation, reject if exact match required |
| 2 | Comparison trouble | No reliable equality verdict; preserve evidence, diagnose |

For portability, verify the installed implementation; other implementations may use a broader `>1` error contract. A wrapper such as GNU `timeout` can introduce additional exit statuses (e.g. 124 timeout). Shell failures can include 126/127 for execution failure or missing command, and signal-based codes. Treat all unexpected statuses as indeterminate, not ordinary mismatch. Missing operand, read permission failure, I/O error or unsupported comparison type is not the same as confirmed differing bytes. A known differing input can yield status 1 before every byte is read; that does not validate unread regions.

### 6.2 Safe conditional pattern

The following is an illustrative fragment for two already admitted files A and B. It avoids `set -e` terminating an expected difference and captures the real status in the `else` branch. For executable examples, use the complete admitted §9 script.

```bash
if cmp -s -- "$A" "$B"; then
  result=0
else
  result=$?
fi
case "$result" in
  0) printf 'Equal under requested comparison\n' ;;
  1) printf 'Different\n' ;;
  2) printf 'Comparison trouble; investigate scope/access\n' ;;
  *) printf 'Unexpected status %s; no verdict\n' "$result" ;;
esac
```

This reports the outcome; an actual admission wrapper must separately return the policy-appropriate failure code to its caller. If comparing for change detection, status 1 is a useful result; if verifying a backup, status 1 is a rejection. Do not use `cmp ... || true` or `diff ... || true` indiscriminately. `if ! cmp ...; then rc=$?` captures the status of the negation (zero in that branch), not the comparator's original nonzero value. An intervening `echo`/`printf` overwrites `$?`. Avoid pipelines such as `diff A B | head` for verification: last-stage status can hide the comparator status; early pipe closure can terminate the producer. `pipefail` helps expose failures but does not itself distinguish expected difference from trouble. If a pipeline is required, preserve Bash `PIPESTATUS` immediately and verify every stage; prefer bounded output files and explicit status capture. Redirections themselves can fail; check wrapper status, output completeness and diagnostic channel. Never infer equality merely from empty stdout.

## 7. Bounded directory comparison and independent integrity

### 7.1 Directory scope

`diff` with directory operands compares corresponding names; without `-r` common subdirectories are not recursively compared. When one operand is a directory and one a file, GNU `diff` selects a corresponding basename in that directory; avoid that ambiguity by using two explicit files or two admitted directories. Recursive comparison can identify names present on only one side and differing file contents, but is not a complete filesystem-object equivalence checker. By default some links may be followed; `--no-dereference` changes GNU `diff` link handling, not the behavior of other tools, all pathname components or mount crossings. It does not turn a hostile directory into a safe input. Do not compare an arbitrary root recursively; device nodes, FIFOs, huge trees, mount boundaries, link cycles, access errors and races can cause danger or incomplete coverage. No `sudo`, no traversal outside an approved root. `cmp` is for file streams, not directory serialization.

Prefer a declared bounded manifest: relative names, expected types, size limits, depth, unique coverage and metadata policy. Validate both roots and each path component without following arbitrary links; reject unexpected types and paths, and preserve stable inputs. Use sorted fixed-name inventories for known ASCII fixture names, not newline-delimited parsing of arbitrary filenames. For general filenames, use an approved NUL-aware or structured representation and a reviewed parser; do not use `ls` as a manifest generator. In production use descriptor-relative race-resistant opens or immutable isolated snapshots; check mounts, ownership and authorization. `stat` before opening, `realpath` checks, `find -xdev` and `--no-dereference` are individually insufficient against hostile concurrent changes or all mount aliases. The supplied helper only admits exact synthetic names and sizes in an exclusive private directory.

### 7.2 Worked example 6 — explicit inventory comparison (I)

```text
before/                         after/
  service.conf                    service.conf (changed)
  removed.txt                     added.txt
  nested/                         nested/
    common.txt                      common.txt (equal)
```

For this declared inventory, old regular files = 3, new regular files = 3. The intersection has 2 regular names, of which 1 changed and 1 agrees. Old-only regular names = 1; new-only regular names = 1. Union = 4 distinct regular paths. The directories are separate inventory entries, so total unique relative entries including `nested/` = 5. A name-only comparison detects the added and removed names but cannot find the modification to `service.conf`. The full `diff -qr --no-dereference` comparison is useful only after admission of the exact trees; the independent helper separately calculates all three change sets from admitted regular bytes and names. A rename is typically reported as removal plus addition, not a proof of historical rename. A matching payload under a different name does not satisfy a name-bound restore policy.

### 7.3 Original versus restored data

```text
Trusted original or immutable release reference
   -> validate expected unique inventory and authorized paths
   -> compare full bytes (cmp) OR verify trusted digests (Lesson 22)
   -> verify required type, UID/GID, mode, ACL/xattr policy, link topology
   -> validate application format/meaning, freshness and release policy
   -> verify durability and independent recoverability where required
   -> approve only if all applicable gates pass
```

**Worked example 7 (I):** A backup policy expects 24 model shards, all with unique names and trusted expected digests. A report shows that 23 present files match. Coverage is 23/24 × 100 = 95.8333%, not 100%. A valid matching subset is insufficient, even if every `cmp` invocation returned zero. An archive's compressed bytes can differ because of timestamps or order while decoded members agree; conversely a valid archive can contain the wrong member set. Separate encoded container verification from restored content and metadata, including hard links or symlink targets only when the policy explicitly permits them. The lab makes a separate ordinary-file copy and tests a metadata discrepancy; it is not an independent backup, disaster recovery exercise, or physical durability test.

## 8. Security, troubleshooting and production judgment

### 8.1 Sensitive output and evidence design

A diff is often more sensitive than the input: it can reveal removed secrets, obsolete passwords, endpoint names, internal paths and the neighboring unchanged context. `-U0` reduces context but still exposes changed data; labels replace header names, not payload. `cmp -l` and byte representations can disclose contents, and even a digest of a secret may permit guessing or reveal equality. A status-only check is preferable when an authorized owner only needs match/no match/trouble. Status, timestamps, filenames and counts can themselves be sensitive. Keep evidence private, record minimal redacted facts, authorize any sharing and comply with retention. Redaction must occur on a separately approved copy; don't modify the trusted originals or interpret a sanitized diff as complete verification. Never print untrusted control sequences directly to a terminal. No shell `eval`, no executing generated differences, no arbitrary path arguments from a manifest. Use an exact authorized read scope and limit resources. No hostile-input processing in the beginner lab.

| Symptom | Evidence to collect | Safe response |
|---|---|---|
| No output but status 1 | Options, quiet mode and actual status | Treat as difference; use approved limited detail if needed |
| No output but status 2 | Local tool/version, stderr if safe, file type and access | Stop; don't assume match or escalate automatically |
| File missing | Expected inventory and current working directory | Reacquire the authorized version, not arbitrary similarly named file |
| Prefix/EOF report | Expected length and transfer status | Investigate truncation or extra bytes; do not assume corruption cause |
| Text looks equal but cmp differs | LF/CRLF, final newline, BOM, encoding, byte values on synthetic data | Establish explicit normalization policy or preserve exact bytes |
| Recursive scan stalls | Scope, type, expected bounds, mounted paths, process status | Stop your own bounded task; do not traverse/probe more widely |
| Unexpected config drift | Trusted baseline version, candidate and application validation | Reject or review; no automatic patch/reload |
| Equal content but restore unusable | Metadata, access controls, format and application checks | Diagnose specific policy mismatch, not blanket permission change |
| Many changes after generated update | Serialization order, version, nondeterminism, timestamps | Identify scope; compare stable versioned artifacts; do not ignore real differences |

### 8.2 Production trade-offs and boundaries

Large binary comparisons can be I/O intensive; text diff can consume substantial memory, CPU and output on large divergent inputs or long lines. Short-circuit decisions and cached trusted digests may reduce work; benchmark in a representative authorized test environment. A compare job competing with model serving can hurt latency; schedule/limit it under approved policy, measure actual I/O, avoid broad scans. A distributed store may have object/version APIs and checksums with semantics different from local file hashes; do not assume a cloud ETag is SHA-256 or a local filesystem guarantee. Keep output atomically published where required (Lesson 18), and record status, exact source version, options, locale and relevant limitations. Reuse later resource-limit and backup lessons rather than implement an enterprise diff service here.

### 8.3 Environment compatibility and remediation

| Environment | Check before accepting a result |
|---|---|
| GNU/Linux on a local filesystem or an admitted VM | Record `cmp --version`, `diff --version`, locale and filesystem; verify the actual options and status meanings. A VM is useful for isolation, not a guarantee of crash durability. |
| Minimal distribution or BusyBox-based container | Applets may omit GNU options such as `--label`, `--no-dereference` or particular formatting modes; consult local help and record omitted tests P. Do not replace a missing option with unsafe traversal. |
| Container / overlay filesystem | Only the current namespace and authorized visible objects are compared; matching bytes do not establish underlying device identity or persistent storage. No host mount probing. |
| WSL or cross-platform workflows | Keep this lab on an authorized Linux-native workspace where the required permission model is supported. Windows-mounted paths can differ in permission enforcement, case sensitivity and text line endings. Verify rather than assume `chmod 000` produces denial. |
| Network filesystem / cloud workspace | Server policy, caching, mount boundaries and changing remote objects can affect observation; use an authorized immutable generation or local fixture. Do not launch wide scans or incur unexpected network/egress costs. |
| Non-GNU Unix / macOS | Consult the installed manuals; short options and error codes can differ. The GNU-specific Bash script is not a portable certification test. Use the admitted Linux environment or mark unexecuted parts P. |

If exit-status capture is unfamiliar, revisit Module 01's shell conditions before CP2; if octal values or mode checks are unclear, revisit Lesson 07. If path/type or trusted-inventory reasoning is unclear, revisit Lessons 03, 11 and 22 before CP7. Repeat the relevant small example and explain it without notes rather than skipping a missing prerequisite.

## 9. Guided practical investigation — synthetic data only

### 9.1 Predict before execution

The fixture is private and newly created. `data/a.txt` is `alpha` LF `beta` LF, exactly 11 bytes. `same.txt` is a copy and `changed.txt` is `changed` LF. Binary samples contain NUL, A/B, LF and a longer prefix case. The two known configuration files and two small trees model drift; no actual service or configuration is read. A deliberately unreadable private file tests real permission denial, then its original owner restores mode 0600. The two comparison trees contain only the exact known directories and ordinary files, no symlinks. The independent Python helper is provided: `lstat` identifies a final object without following a link; `read_bytes` reads the admitted file; set differences calculate added/removed names; SHA-256 recomputes expected digest from an explicit literal; hunk prefixes reconstruct the two known text inputs. These are intentionally narrow checks, not a general directory validator or diff parser.

Predict each CP and the expected error status. Inspect your local `cmp --help` and `diff --help` first, then execute the full Bash block in a fresh ordinary Bash session in the admitted local environment. The subshell confines working directory, shell options, umask and limits. Do not source an unknown script or copy this procedure into a privileged shell. Negative tests are intentional and limited to the fixture. The wrapper captures stdout and stderr in fixed private files, prints actual status, and checks expected statuses; it does not display arbitrary data. The directory root identity and exact cleanup inventory are checked before deletion. Failure intentionally preserves the fixture for inspection; do not blindly rerun or issue broad deletion. The fresh private directory path is printed for recovery. All actual observations must be collected by the learner.

### 9.2 Exact guided block

```bash
(
set -euo pipefail
umask 077
export LC_ALL=C PATH=/usr/bin:/bin
unset CDPATH BASH_ENV ENV
fail() { printf 'STOP: %s\n' "$*" >&2; exit 1; }
[ "$(id -u)" -ne 0 ] && [ "$(id -ru)" = "$(id -u)" ] || fail 'ordinary identity required'
awk '/^Cap(Eff|Prm):/ {n++; if ($2 !~ /^0+$/) bad=1} END {exit !(n==2 && !bad)}' /proc/self/status || fail 'capability admission failed'
for cmd in cmp diff stat cp chmod mkdir mktemp df awk timeout rm rmdir sha256sum cat grep sort find id; do command -v "$cmd" >/dev/null || fail "missing $cmd"; done
[ -x /usr/bin/python3 ] || fail 'system Python required for independent helper'
cd -P -- "$HOME"
[ "$(stat -c %u .)" = "$(id -u)" ] || fail 'home ownership mismatch'
# Require independently authorized local home, no other writers.
df -Pk . | awk 'NR==2 && $4 ~ /^[0-9]+$/ && $4>=16384 {ok=1} END {exit !(NR==2 && ok)}' || fail 'space unknown or insufficient'
df -Pi . | awk 'NR==2 && $4 ~ /^[0-9]+$/ && $4>=100 {ok=1} END {exit !(NR==2 && ok)}' || fail 'inodes unknown or insufficient'
ulimit -c 0; ulimit -f 1024; ulimit -v 262144
lab=$(mktemp -d -- "$PWD/compare23.XXXXXXXX")
chmod 00700 -- "$lab"
cd -P -- "$lab"
lab_id=$(stat -c '%d:%i' .)
[ "$(stat -c '%a:%u' .)" = "700:$(id -u)" ] || fail 'private mode/owner check'
printf 'Private fixture: %s identity=%s\n' "$lab" "$lab_id"
# Run only fixed commands with admitted, self-created operands.
# Capture the real status immediately and require the exact predicted value.
expect() {
  local expected=$1 rc; shift
  if timeout 10s "$@" > result.out 2> result.err; then rc=0; else rc=$?; fi
  printf 'status=%s expected=%s command=%s\n' "$rc" "$expected" "$1"
  [ "$rc" -eq "$expected" ] || { cat result.err >&2; fail 'unexpected comparison status'; }
}
mkdir -- data before after before/nested after/nested restored
for d in data before after before/nested after/nested restored; do chmod 00700 -- "$d"; done
printf 'alpha\nbeta\n' > data/a.txt
printf 'mode=cpu\nworkers=2\nlegacy=yes\nlog=info\n' > before/service.conf
printf 'mode=cpu\nworkers=4\nlog=info\ncache=on\n' > after/service.conf
cp -- data/a.txt same.txt
printf 'changed\n' > changed.txt
printf 'CP1 PASS admission and source preparation\n'
# Full equality and expected difference, following the roadmap example.
expect 0 cmp -- data/a.txt same.txt
[ ! -s result.out ] && [ ! -s result.err ] || fail 'unexpected equality output'
expect 0 diff -u -- data/a.txt same.txt
[ ! -s result.out ] || fail 'unexpected equal diff'
expect 1 diff -u --label ORIGINAL --label CHANGED -- data/a.txt changed.txt
cat result.out
expect 1 cmp -s -- data/a.txt changed.txt
expect 0 cmp -s -- data/a.txt same.txt
printf 'CP2 PASS equality and difference\n'
# Fixed equal-length binary fixtures: NUL, A/B, LF.
printf '\000A\n' > bytes-a.bin
printf '\000B\n' > bytes-b.bin
printf '\000A\nX' > bytes-long.bin
expect 1 cmp -- bytes-a.bin bytes-b.bin
cat result.out
grep -Eq '(byte|char) 2, line 1$' result.out || fail 'unexpected first mismatch position'
expect 1 cmp -l -- bytes-a.bin bytes-b.bin
cat result.out
awk 'NR==1 && $1==2 && $2==101 && $3==102 {ok=1} END {exit !(NR==1 && ok)}' result.out || fail 'unexpected octal mismatch'
expect 0 cmp -s -n 1 -- bytes-a.bin bytes-b.bin
expect 0 cmp -s -i 2 -- bytes-a.bin bytes-b.bin
expect 1 cmp -- bytes-a.bin bytes-long.bin
cat result.err
grep -q EOF result.err || fail 'expected prefix diagnostic missing'
expect 1 diff -- bytes-a.bin bytes-b.bin
cat result.out
grep -q 'Binary files' result.out || fail 'expected binary summary'
printf 'CP3 PASS binary, prefix and restricted comparisons\n'
# Genuine missing operand and permission denial; no privilege changes.
expect 2 cmp -s -- data/a.txt absent.txt
expect 2 diff -u -- data/a.txt absent.txt
cat result.err
cp -- data/a.txt unreadable.txt
chmod 000 -- unreadable.txt
expect 2 cmp -- data/a.txt unreadable.txt
cat result.err
grep -q 'Permission denied' result.err || fail 'permission diagnostic missing'
expect 2 diff -- data/a.txt unreadable.txt
chmod 600 -- unreadable.txt
printf 'CP4 PASS operational trouble classification\n'
# Deterministic labels remove timestamps from the synthetic unified output.
expect 1 diff -u --label BASELINE --label CANDIDATE -- before/service.conf after/service.conf
cat result.out
cp -- result.out config.diff
expect 1 diff -- before/service.conf after/service.conf
cat result.out
expect 1 diff -c --label BASELINE --label CANDIDATE -- before/service.conf after/service.conf
expect 1 diff -y -W 80 --suppress-common-lines -- before/service.conf after/service.conf
cat result.out
# Nonzero context-free ranges for an insertion into an empty file.
: > empty.txt
printf 'first\n' > one.txt
expect 1 diff -U0 --label EMPTY --label ONE -- empty.txt one.txt
cat result.out
grep -Fxq '@@ -0,0 +1 @@' result.out || fail 'unexpected empty range'
printf 'CP5 PASS text formats and hunk interpretation\n'
# Relaxed equivalence is not full equality.
printf 'x = 1\n' > space-a.txt
printf 'x=1\n' > space-b.txt
expect 1 cmp -s -- space-a.txt space-b.txt
expect 1 diff -- space-a.txt space-b.txt
expect 0 diff -w -- space-a.txt space-b.txt
printf 'ready\r\n' > crlf.txt
printf 'ready\n' > lf.txt
expect 1 cmp -s -- crlf.txt lf.txt
expect 0 diff --strip-trailing-cr -- crlf.txt lf.txt
printf 'ready' > no-lf.txt
expect 1 diff -u --label LF --label NO_LF -- lf.txt no-lf.txt
cat result.out
grep -Fxq '\ No newline at end of file' result.out || fail 'missing incomplete-line marker'
printf 'CP6 PASS whitespace, CRLF and final newline\n'
# Fixed bounded directories; inventory is admitted BEFORE recursive comparison.
printf 'retired\n' > before/removed.txt
printf 'added\n' > after/added.txt
printf 'stable\n' > before/nested/common.txt
cp -- before/nested/common.txt after/nested/common.txt
# Independent helper: exact names/types, no links, sizes and expected differences.
timeout 10s /usr/bin/python3 -I - <<'PY'
from pathlib import Path
import stat, os
expected = {'before': {'nested':'d','nested/common.txt':'f','removed.txt':'f','service.conf':'f'},
            'after': {'added.txt':'f','nested':'d','nested/common.txt':'f','service.conf':'f'}}
for root, manifest in expected.items():
    base = Path(root)
    if not stat.S_ISDIR(base.lstat().st_mode): raise SystemExit('bad root')
    actual = {}
    def scan(p):
        for x in p.iterdir():
            s=x.lstat(); name=x.relative_to(base).as_posix()
            kind='d' if stat.S_ISDIR(s.st_mode) else 'f' if stat.S_ISREG(s.st_mode) else '?'
            if name not in manifest or kind != manifest[name] or s.st_dev != base.lstat().st_dev: raise SystemExit('unexpected path/type/device')
            if kind=='f' and (s.st_size>128 or s.st_nlink!=1): raise SystemExit('unexpected size/link count')
            actual[name]=kind
            if kind=='d': scan(x)
    scan(base)
    if actual != manifest: raise SystemExit('inventory mismatch')
    print(root, sorted(actual.items()))
a,b=expected['before'],expected['after']
removed=sorted(a.keys()-b.keys()); added=sorted(b.keys()-a.keys())
changed=[k for k in sorted(a.keys() & b.keys()) if a[k]=='f' and (Path('before')/k).read_bytes()!=(Path('after')/k).read_bytes()]
if (removed,added,changed)!= (['removed.txt'],['added.txt'],['service.conf']): raise SystemExit('change-set mismatch')
print('independent changes:',removed,added,changed)
PY
expect 1 diff -qr --no-dereference -- before after
cat result.out
# Derive and compare explicit bounded name inventories; no arbitrary tree walk.
printf '%s\n' nested nested/common.txt removed.txt service.conf > before.names
printf '%s\n' added.txt nested nested/common.txt service.conf > after.names
expect 1 diff -u --label BEFORE_NAMES --label AFTER_NAMES -- before.names after.names
cat result.out
printf 'CP7 PASS admitted directory comparison\n'
# Reuse trusted checksums; content equality does not imply metadata equality.
sha256sum -- data/a.txt > baseline.sha256
cp -- data/a.txt restored/a.txt
chmod 400 -- restored/a.txt
expect 0 cmp -s -- data/a.txt restored/a.txt
expect 0 diff -u -- data/a.txt restored/a.txt
[ "$(stat -c %a data/a.txt)" = 600 ] && [ "$(stat -c %a restored/a.txt)" = 400 ] || fail 'mode evidence mismatch'
[ "$(stat -c '%d:%i' data/a.txt)" != "$(stat -c '%d:%i' restored/a.txt)" ] || fail 'not distinct objects'
timeout 10s /usr/bin/python3 -I - <<'PY'
from pathlib import Path
import hashlib
old=b'alpha\nbeta\n'; p=Path('data/a.txt'); r=Path('restored/a.txt')
if p.read_bytes()!=old or r.read_bytes()!=old: raise SystemExit('unexpected payload')
expected=hashlib.sha256(old).hexdigest()+'  data/a.txt\n'
if Path('baseline.sha256').read_text(encoding='ascii')!=expected: raise SystemExit('baseline mismatch')
for name in ('before/service.conf','after/service.conf'):
    if len(Path(name).read_bytes().splitlines())!=4: raise SystemExit('unexpected line count')
# Independently apply the small known hunk in memory, never to a real file.
lines=Path('config.diff').read_text(encoding='ascii').splitlines(keepends=True)
if lines[:3]!=['--- BASELINE\n','+++ CANDIDATE\n','@@ -1,4 +1,4 @@\n']: raise SystemExit('unexpected unified header')
old_side=''.join(x[1:] for x in lines[3:] if x[0] in ' -').encode('ascii')
new_side=''.join(x[1:] for x in lines[3:] if x[0] in ' +').encode('ascii')
if old_side!=Path('before/service.conf').read_bytes() or new_side!=Path('after/service.conf').read_bytes(): raise SystemExit('hunk reconstruction mismatch')
if (sum(x.startswith('-') for x in lines[3:]),sum(x.startswith('+') for x in lines[3:]))!=(2,2): raise SystemExit('unexpected hunk counts')
print('independent exact payload, digest and hunk checks passed')
PY
sha256sum --check --strict baseline.sha256
printf 'source mode=%s restored mode=%s\n' "$(stat -c %a data/a.txt)" "$(stat -c %a restored/a.txt)"
printf 'CP8 PASS restoration content, metadata and independent hunk verification\n'
# No recursive delete. Confirm fixed inventory and root identity before removal.
files=(data/a.txt same.txt changed.txt bytes-a.bin bytes-b.bin bytes-long.bin unreadable.txt config.diff empty.txt one.txt space-a.txt space-b.txt crlf.txt lf.txt no-lf.txt before/service.conf after/service.conf before/removed.txt after/added.txt before/nested/common.txt after/nested/common.txt before.names after.names baseline.sha256 restored/a.txt result.out result.err)
dirs=(before/nested after/nested before after data restored)
[ "$(stat -c '%d:%i' .)" = "$lab_id" ] && [ "$PWD" = "$lab" ] || fail 'fixture identity changed'
for f in "${files[@]}"; do [ -f "$f" ] && [ ! -L "$f" ] && [ "$(stat -c %u "$f")" = "$(id -u)" ] || fail 'unexpected cleanup object'; done
for d in "${dirs[@]}"; do [ -d "$d" ] && [ ! -L "$d" ] && [ "$(stat -c %u "$d")" = "$(id -u)" ] || fail 'unexpected cleanup directory'; done
# Exact count plus each expected path above; fixed names only, no competing writers.
count=$(find -P . -xdev -mindepth 1 -printf '.\n' | awk 'END {print NR}')
[ "$count" -eq "$(( ${#files[@]} + ${#dirs[@]} ))" ] || fail 'unexpected inventory; preserve fixture'
rm -- "${files[@]}"
rmdir -- "${dirs[@]}"
cd -P -- "$HOME"
[ ! -L "$lab" ] && [ "$(stat -c '%d:%i' "$lab")" = "$lab_id" ] || fail 'cleanup identity changed'
rmdir -- "$lab"
[ ! -e "$lab" ] && [ ! -L "$lab" ] || fail 'cleanup incomplete'
printf 'CP9 PASS guarded cleanup\n'
)
```

### 9.3 Expected observations and interpretation (D/I, not learner evidence)

| Checkpoint | Expected result | Mechanism to explain |
|---|---|---|
| CP1 | Private root 0700, non-root, source files and known tree roots created | Scope and admission precede work |
| CP2 | Exact copies status 0; changed file status 1; unified hunk | Full equality and ordinary difference are separate |
| CP3 | First mismatch byte 2; octal 101 versus 102; prefix/EOF status 1; limited/skip status 0; binary diff summary | Byte offset versus line alignment and limited coverage |
| CP4 | Missing operand status 2; owner read denial status 2; mode restored | Trouble is not a difference verdict |
| CP5 | Unified hunk `-1,4 +1,4`; two minus and two plus content lines; normal/context/side-by-side status 1; empty old range | Counts include context; old/new order matters |
| CP6 | Strict whitespace diff 1, `-w` 0; CRLF byte difference 1, CR-stripping diff 0; missing LF report | Equality depends on selected semantics |
| CP7 | Added/removed/modified independently identified; name-only inventory misses content change | Scope and complete object coverage |
| CP8 | Copied payload matches exact bytes and trusted synthetic reference, distinct inode, 0600 versus 0400; hunk reconstruction succeeds | Content, identity and metadata are distinct |
| CP9 | Root and fixed inventory verified; explicit files removed; all known directories removed; absence confirmed | Safe cleanup without broad recursive removal |

If local implementation prints `char` rather than `byte`, both refer to byte position in this GNU diagnostic. If statuses, output, option support, UID/GID, filesystem behavior or locale differ, record actual results and stop at unexpected assertions; investigate before editing the exercise. Do not label an environment incompatibility as a verified result. If `cmp -s` reports trouble, run an authorized diagnostic comparison only on the same admitted files; never redirect a whole secret file to the console.

### 9.4 Interrupted execution and evidence preservation

If admission fails before `mktemp`, there may be no fixture. After creation use the printed exact path and recorded device/inode/UID; inspect only that path from your ordinary identity. If the printout is missing or identity cannot be established, stop and ask the authorized environment owner. The complete inventory is defined by the script and may be only partially created. Verify the root is not a symlink, has expected owner/mode and identity, every parent component is as expected, and each surviving object is one of the script's exact paths with expected type and no unexpected mounts or writers. If the unreadable fixture remains mode 000, restoring its read permission is allowed only after identifying it as that specific owned regular fixture; otherwise preserve it. Save only permitted synthetic evidence. Explicitly remove individually verified regular fixture files and empty known directories from deepest to shallowest; use `rmdir` on the verified root, and record absence. Never run `rm -rf`, wildcard deletion, or cleanup an unknown directory. An unexpected object or inability to verify identity blocks cleanup. The main script does not restore active config because it never edits one. Do not use the lab to claim backup recoverability.

If Python or GNU-specific options are unavailable: perform CP2 and CP4 in a separate freshly admitted private fixture with locally verified compatible commands; calculate the byte and line examples on paper, and record all omitted helper/recursive tests P. This is a partial pathway, not an equivalent completion; do not mark the practical mastery gate complete on that basis.

## 10. Engineering applications and trade-offs

| Engineering discipline | Realistic comparison use | Additional acceptance evidence |
|---|---|---|
| Software engineering | Review candidate configuration/source differences; detect unexpected generated-code changes | Code review, parser/build/test results and trusted revision |
| Data engineering | Validate transferred immutable dataset partitions and detect schema/config drift | Exact partition inventory, schema, record counts, semantic validation |
| DevOps / SRE | Review proposed service-unit and policy changes before controlled deployment | Owner approval, syntax check, maintenance, service readiness and rollback |
| MLOps / ML platform | Validate model files and shard manifests against trusted releases | Format, version, tensor/shard metadata, runtime load and evaluation |
| AI infrastructure | Verify checkpoints across storage migrations and compare configuration snapshots | Stable generation, resource bounds, durable publication, restore test |
| Generative AI / agents | Review proposed prompt/config/tool-policy changes and generated artifacts | Provenance, independent policy/security checks and evaluation; do not feed secrets into external tools |
| Backend/distributed systems | Compare exported configs and immutable serialized records | Transaction/version consistency, protocol semantics, application tests |

Use exact equality when the intended representation must be unchanged; use a textual diff to explain drift; use a documented domain-specific comparator where logical equality differs from serialization. A semantic comparison must define precisely what may differ (e.g. ordering, tolerances), not dismiss differences arbitrarily. A production model weights comparison typically needs exact version/digest verification; floating-point model output reproducibility may require a separate numerical/evaluation policy. This lesson teaches foundational file comparison only. It does not authorize applying diffs, changing packages, replacing production models or declaring restored applications healthy.

## 11. Independent exercises — attempt without provided solutions

Use only newly created private synthetic fixtures under the same admission contract. Do not copy the guided answers or use real secrets. Predict outcomes, run suitable bounded commands, explain evidence. Independent solutions are intentionally withheld.

1. Create two distinct regular files with the same content and a third with one extra byte. Predict all three pairwise full `cmp -s` results. Record statuses and inode identities.
2. Design a four-byte binary pair with two unequal positions. Calculate expected decimal positions and octal byte values before running bounded `cmp -l`. Explain byte versus bit difference.
3. Create a pair that agrees for its first four bytes but differs later. Compare with a limit, then without it. Explain why the limited result cannot accept a restored file.
4. Build a text baseline with six lines and candidate with one inserted line and one removed line. Read unified output, count context, additions and removals, and reconcile total line counts.
5. Produce a text example with an incomplete final line. Compare exact bytes and diff output, explaining the diagnostic marker.
6. Create a safe synthetic whitespace/case difference whose meaning matters to a hypothetical parser. Compare under exact and relaxed options; state which policy is appropriate and why.
7. Write a small Bash decision fragment for equal/different/trouble, test all three states using known fixtures, and ensure it works under `set -e` without suppressing an error. Explain why a negated command loses the original status.
8. Construct two admitted trees with one changed file, one missing file, one new file and one shared identical file. Define a name/type manifest and classify each change. Do not introduce links or special files. Explain what a name-only comparison cannot show.
9. On paper, design a safe response to a received directory containing an unexpected symlink, device node and oversized file. Specify where admission stops; do not create those special objects or execute traversal.
10. Compare a synthetic restored copy with the trusted original, then change only candidate mode. Explain the content check versus metadata acceptance; restore original fixture mode if necessary before guarded cleanup.
11. Calculate the idealized input-volume and elapsed-read estimate for two 12 GiB copies at 384 MiB/s aggregate throughput and for verification against a previously trusted digest. Identify omitted factors. No large files need be created.
12. Draft a minimal redacted configuration-drift report for a synthetic service where changed values are classified sensitive. Include scope, status, version, metadata policy and next action without revealing payload.
13. Design an artifact admission checklist for an immutable 16-shard model release where one file is missing and a checksum subset passes. Explain the required additional evidence and whether to approve. No real artifact processing.

## 12. Evidence, mastery verification and handoff

### 12.1 Evidence template

Use one record per experiment; record only authorized details, anonymize paths if evidence leaves the lab. Keep raw synthetic output private. Do not fabricate observed statuses or mark an omitted experiment E.

```text
Experiment ID / date:
Safety class and authorized environment:
Tool implementations/versions, Bash, locale, filesystem type:
Exact expected inventory and source/candidate version:
Predicted result (0 / 1 / 2 / other), rationale:
Actual command/options and status captured immediately:
Bounded approved stdout/stderr summary:
Independent byte/line/manifest or metadata evidence:
Agreement with prediction and explanation:
Remaining checks / blockers / P evidence:
Admission decision and reason (different from command status):
Cleanup/recovery record and absence confirmation:
```

### 12.2 Mastery gate (proposed 20 points)

| Competency | Points | Required evidence |
|---|---:|---|
| Explain exact versus normalized, text and metadata comparison | 4 | Mechanism explanation and independent examples |
| Execute and interpret byte/text differences and output formats | 4 | Correct offsets, octal values, hunk counts and option rationale |
| Distinguish all three comparison outcomes safely | 4 | Positive, expected mismatch and genuine trouble, correct shell status capture |
| Verify directory/restore coverage and separate metadata | 4 | Exact bounded inventory, changes, byte/digest checks, metadata evidence |
| Security, troubleshooting and engineering judgment | 4 | Safe admission, redacted reporting, reasoned rejection/approval and cleanup |

Proposed pass threshold: 16/20 plus mandatory safety/evidence gates (no unauthorized reads or writes, no privileged comparisons, all three states independently demonstrated, complete required inventory, independent content check, correct metadata limitation, safe cleanup). Score does not compensate for a safety failure or missing mandatory evidence. For each row use 0 = absent/incorrect, 1 = fragmentary, 2 = partial with gaps, 3 = correct with minor gaps, 4 = correct and independently defended. If a required tool/permission/environment is unavailable, record P and demonstrate the missing competency later; a simulated result is not E. Explain the mechanism without notes before advancing; do not claim learner mastery simply because the guided script is authored or passes on another system.

### 12.3 Subcategory integration and next lesson

SC04 connects archive creation, compression, ZIP, SHA-2 and direct comparison: choose the correct representation boundary; establish trusted references; admit exact inventory; restore in isolation; verify byte content, metadata and application acceptance; preserve evidence and reject failures. Reuse these skills in [Lab 04 — archive, checksum and restore verification](../Labs/04-archive-checksum-and-restore-verification.md), [Lesson 38 — backup, copy, rotation, restore and verification](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md), [Lesson 39 — rsync](../SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md), and [Project 03 — verified dataset backup and disaster recovery drill](../Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md). These downstream paths describe planned curriculum, not proof they have been completed or reviewed.

Next scheduled technical lesson: [Lesson 24 — APT, apt-cache, dpkg and Debian package management](../SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md). Carry forward trustworthy artifact handling, least privilege, exact status interpretation and independent verification. Do not perform package installations until the applicable lesson and admission requirements are satisfied.
