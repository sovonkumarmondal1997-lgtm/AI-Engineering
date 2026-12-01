# Practical project — Investigate files, logs and streams in a sandbox

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**File:** `Projects/01-investigate-files-logs-and-streams-in-a-sandbox.md`  
**Version:** 1.0  
**Level:** Independent foundational engineering project  
**Duration:** 5–8 focused hours including orientation, assessment and review; split across short sessions.

[Module overview](../README.md) · [Learning journal](../learning-notes.md) · [Independent laboratory](../Labs/02-independent-practice-and-evidence.md) · [Project orientation](README.md) · [Acceptance contract](project-acceptance-criteria.md) · [Next: formative assessment](../practice-questions.md)

## 1. Assignment brief and engineering objectives

A fictional backend/AI retrieval service generated ten simple records. You are responsible for a local, reproducible investigation of Case P. Identify the severity distribution, which services produced ERROR records, the largest recorded ERROR latency and the mean latency of all supplied records. Demonstrate correct filesystem operations, command composition, failure diagnosis, stream handling, permissions, resource observations, safe owned-process lifecycle and script review. The project evaluates **independent reasoning and verifiable command-line competence**, not the performance of an actual AI service. Do not run models, inference APIs, servers, real logs, package transactions or network requests.

This is not production incident response. A record is not necessarily a unique request; the sample is not a random sample of all traffic. Timestamps have no date/time zone. Each latency is an integer in milliseconds. Counts, distributions and mean describe only supplied records, not causation, availability, SLO attainment, throughput or service quality.

### 1.1 Entry gate

Complete all M-level objectives from Lessons 01–17; guided G phases A–F and independent I tasks I1–I7 at mastery 2. Read the project orientation and acceptance contract first. If an approved live Bash route is unavailable, do conceptual tasks with supplied S data, explicitly defer mandatory live work and do not claim practical acceptance. Use a trusted local terminal, notebook/editor, existing supported Linux utilities and approved local filesystem. No GPU or specialized hardware needed. Revisit prerequisite lessons for gaps, then repeat independently.

| Milestone | Applied concepts | Deliverables | Assessment IDs |
|---|---|---|---|
| 1 | Shell layers, physical paths, file operations | E01–E03 | P01–P03 |
| 2 | Discovery, matching, field validation, sort, uniq, wc | E04–E05 | P04–P05 |
| 3 | Streams, aggregation, manual arithmetic | E06 | P06 |
| 4 | Failed read, pipeline status, fd order, append | E07 | P07 |
| 5 | Argument boundaries, export, permissions | E08–E09 | P08–P09 |
| 6 | Scope-aware CPU, RAM and storage; jobs | E10 | P10 |
| 7 | Software trust, interpreter, script guard | E11 | P11 |
| 8 | Independent re-verification, evidence and closure | E12 | P12 and all hard gates |

Work before consulting §12 reference cards. The project provides the roadmap's mandated example pipelines, but you must derive why each stage is needed, predict output and explain all arguments independently. Cover the solution section until you have recorded your first attempt. Author-supplied examples are not your observations.

```text
Terminal emulator -> Bash parser / expansion / redirection
                      | builtins or external program
                      v
                 OS process + descriptors
                      |     |
             fixture files  pipes between processes
                      |     |
                      v     v
                out/ named reports + local evidence
```

Your own diagram must identify where the shell, utility, kernel and filesystem each act; identify `cd` as a builtin and `grep` as an external command on the selected route. The terminal is not the OS; a private directory is not a security sandbox.

## 2. Environment and operational contract

Primary reference: Debian GNU/Linux 13, interactive GNU Bash 5.2.37 (5.x), GNU Coreutils 9.7, GNU grep 3.11, GNU Findutils 4.10.0, procps-ng 4.0.4; trusted implementations, C locale, ASCII/LF fixture, ordinary user, private local filesystem, no alias/function overriding utilities. These are reference versions, not a requirement to install software. Use your actual observed versions and filesystem characteristics. GNU `cmp` is from diffutils. APT only on an approved Debian/Ubuntu environment; other distributions differ. No actual package transaction.

| Route | Conditions | Evidence boundary |
|---|---|---|
| Existing native Linux | Approved local home, ordinary user | Primary live Bash route |
| Existing WSL 2 | Approved Linux-side filesystem; no `/mnt/c` or host/shared folders | WSL is not a security boundary; Windows-mounted modes can differ |
| Existing approved Linux VM | No shared host resources; no VM installation | Guest counters may not describe host or application limits |
| macOS | Existing shell/OS; BSD options differ | Verify local help; use supported equivalents or paper, never assume GNU flags |
| Windows PowerShell | Read-only alternatives on approved sample only | Object pipeline, different streams/ACLs and command resolution; not equivalent live Bash proof |
| Restricted environment | No approved terminal or permissions | S/C traces, U for unavailable live steps; arrange authorized live remediation |

### 2.1 Non-negotiable safety

- New empty private owned directory, no synced/shared/network/host-mounted storage, no links or other users. Use only ordinary account; root UID 0 disallowed. Back up important data separately, never use real data here.
- No sudo, chown, recursive chmod, forced/recursive/wildcard removal, system writes, unknown executable, arbitrary download, installation, repository refresh, profile modification, PATH persistence, process control on unrelated PIDs. Do not weaken permission policy to resolve failure.
- At most 64 regular files, 16 KiB per file, 2 MiB logical total including outputs, three search levels, twenty lines per preview, at least 100 MiB available before fixtures and before new writes. One bounded command at a time; foreground observation limit 10 seconds, pager 30 seconds (exit q), only designated sleep sample may naturally run up to 30 seconds. Do not stress CPU/memory or scan general filesystem.
- Every command block is a teaching card, not an entire paste-and-run script. Execute in the indicated order one command at a time, except a single syntactically complete pipeline, conditional, heredoc or grouped command and its immediate status capture. Stop on unexpected status, path, type, size, owner, error or prompt. Do not continue through failed safety checks. Review command substitutions and flags before executing.
- R = read-only inspection (may update access times or cache); S = temporary shell state; W = bounded named workspace write; P = bounded owned process. Ordinary commands expect status 0 unless noted. Capture status immediately with `printf '%s\n' "$?"`; for a pipeline capture both status and stages in the same `printf` expansion. A following command replaces status; never infer status from displayed data.
- Before each mutation verify physical root, known parents, ownership, no symlinks, intended regular object, no extra hard links (link count 1), expected contents and size, free space, destination absent including dangling symlink. No changes if uncertain. Noclobber is a secondary guard, not isolation, not permission protection, not a universal defense against links/races. Use exact names and `--` for supported GNU utilities. Only the specified note is intentionally appended to once. No input-as-output.
- Evidence stays local and sanitized. Do not record usernames, IDs, actual absolute paths, mount names, private process arguments, full environment, history, API keys or credentials. Record relative names, observed owner relation, context and scope. No real customer information. Never treat logs as shell code.

### 2.2 Tool and session preflight (R/S)

Open a trusted ordinary-user terminal. Check actual shell and utility provenance locally (`type -t`, then `command -v` / `type -a` only for expected trusted implementations). Stop on unexpected function or alias; do not dump its definition. Check `id -u` privately (nonzero), `bash --version`, `pwd -P`, `df -Pk "$HOME"` (available at least 102400 KiB), `help cd`, `grep --version`, `sort --version`, `find --version`, `ps --version`, `free -V` if available. No `top` invocation even for version until its Lesson 14 configuration guard is satisfied. `type -t cd` should be builtin, `type -t grep` file; `command -v grep` depends on install. Record only type, version, owner relation and redacted path. `help cd` documents builtin; `grep --help` can be long, inspect locally with bounded preview `grep --help | head -n 15` (upstream may receive SIGPIPE; not a search failure). If tool absent use documented fallback, not install. Do not run help for untrusted command.

Start dedicated interactive `bash --noprofile --norc` from trusted shell only. Those options skip Bash profile/rc files but do not sanitize inherited state. `BASH_ENV` can cause a later noninteractive Bash to read a file; require it unset or empty (test without displaying value); reject unexpected ENV, exported shell functions, altered tool resolution or untrusted environment. Do not change startup files. Check no existing jobs in dedicated shell. Verify default IFS whitespace, no automatic export of assignments (`allexport` off), and no `errexit` or `nounset` behavior that conflicts with the supplied failure/variable traces; if inherited settings are unexpected, stop and use an approved default teaching shell or paper route. If nested shell unavailable use paper route.

**Workspace setup card (S/W/R)** — execute after preflight in approved home. `mktemp -d` creates unique private folder; check success, nonempty returned path, correct parent and ordinary owner before `cd`. Never substitute arbitrary path. `pwd -P` resolves physical path, `ROOT` is the recorded root. `LC_ALL=C` establishes reproducibility; noclobber rejects normal overwrites, pipefail initially off for demonstration, glob flags off, umask 077 prevents granting group/other on new objects. `unset CDPATH` affects this teaching session only. Inspect `ls -ld` privately, not raw evidence. If any guard false, stop.

```bash
ROOT=$(mktemp -d "$HOME/cli11.XXXXXXXX")
ls -ld -- "$ROOT"
cd -- "$ROOT"
pwd -P
ROOT=$(pwd -P)
export LC_ALL=C
set -o noclobber
set +o pipefail
shopt -u dotglob nullglob failglob nocaseglob
umask 077
unset CDPATH
```

**Reusable root check (R)** — run immediately before every W/P, not as proof that all objects are safe. Result 0 required. `-n` tests nonempty; `&&` requires both; `-O` effective owner; `-L` link; `-d` directory. `$(pwd -P)` must equal recorded path. Check actual parents in addition. `id -u` must be nonzero. Inspect capacity privately (`df -Pk .`).

```bash
[[ -n "$ROOT" && "$(pwd -P)" == "$ROOT" && -d . && -O . && "$(id -u)" != 0 ]]
printf 'root guard=%s\n' "$?"
```

For named parent use `ls -ld -- logs data out scratch scripts` after fixture creation; compare with expected directory roles, no links, owner, mode. For new paths inspect their parent and check `[[ ! -e path && ! -L path ]]` using exact named path; this catches dangling symlink. For existing sample inspect with `ls -ld -- path`, `stat -c '%a %h %s' -- path`, `[[ -f path && ! -L path && -O path ]]`; no extra links, unexpected objects, modes, size or content. These checks are necessary, not race-proof. In a shared or mutable-by-others directory do not proceed.

## 3. Milestone 1 — Workspace, fixture and inventory

Use only a fresh P root (not Case G, I, M or previous P). Before fixture creation verify root empty with `ls -la -- .` (only dot and dot-dot entries); all five directory names absent, no links. Prepare exactly the recipe below. `mkdir --` creates five new relative directories; quoted heredoc delimiter prevents parameter/command expansion in fixed trusted literal data; `>` creates the new file under noclobber. Before **each** heredoc check actual owned parent, root, fresh target and capacity; execute complete heredoc as a unit; check status and size after it. Do not run script during creation. No external downloads. LF endings and final newline required.

### 3.1 Exact Case P fixture and input ledger

Run only in a fresh, verified root designated P.

```bash
mkdir -- logs data out scratch scripts
cat <<'CLI11_EOF' > 'logs/events.log'
11:00|INFO|gateway|200|9
11:01|ERROR|retrieval|503|70
11:02|WARN|gateway|429|15
11:03|ERROR|worker|500|55
11:04|INFO|retrieval|200|18
11:05|ERROR|retrieval|502|65
11:06|INFO|worker|200|11
11:07|WARN|worker|429|21
11:08|ERROR|gateway|504|85
11:09|INFO|gateway|200|10
CLI11_EOF
cat <<'CLI11_EOF' > 'data/numbers.txt'
8
20
8
3
20
3
CLI11_EOF
cat <<'CLI11_EOF' > 'data/labels.txt'
worker
retrieval
worker
gateway
gateway
retrieval
CLI11_EOF
cat <<'CLI11_EOF' > 'data/name with space.txt'
sample name
CLI11_EOF
cat <<'CLI11_EOF' > 'data/note.txt'
case P
CLI11_EOF
cat <<'CLI11_EOF' > 'data/.note'
hidden sample
CLI11_EOF
cat <<'CLI11_EOF' > 'scripts/report.sh'
#!/bin/bash
# Print level counts for the one supplied fixture file.
if [[ $# -ne 1 || $1 != logs/events.log ]]; then
    printf '%s\n' 'usage: report.sh logs/events.log' >&2
    exit 2
fi
if [[ ! -d logs || -L logs || ! -f logs/events.log || -L logs/events.log ]]; then
    printf '%s\n' 'sample log missing or unsafe' >&2
    exit 2
fi
set -o pipefail
cut -d '|' -f 2 -- logs/events.log | LC_ALL=C sort | uniq -c
CLI11_EOF
```

Expected SHA-256 values for exact UTF-8/LF bytes (calculated from supplied data):

| Path | Bytes | SHA-256 |
|---|---:|---|
| `logs/events.log` | 266 | `cd65ed5d38648924cb6874ce00aeef05414825008bcdb09449979d54d42446a7` |
| `data/numbers.txt` | 14 | `b3b42846557a08a6ea5e65d9a5024d43b7b4f333f78dbaa5323927cbd196b1e9` |
| `data/labels.txt` | 50 | `631f606dec17d4b7648aa24bcf14e8f01baf1ced182b0d8111fdac54b8125a10` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `8486f101dc54332743922010d9ba675d77a8e4fc8253a3053b097a243ae221bd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

The seven original files total 777 logical bytes. Five subdirectories, no additional objects, `out/` and `scratch/` empty. Input hashes are expected C values, not your observation. Inspect owner and mode privately. New directories normally 700 and files 600 under umask 077 on ordinary local Unix mode-bit filesystem; actual ACLs and mount policy may differ. If incompatible, stop live route. Keep the baseline ledger with relative paths and SHA-256, sizes, type, mode, owner relation, link count. No script execute bit change.

**Inventory and digest card (R)** — `find -P` does not follow symlinks, depth 2 bounds the baseline; `-print` prints names including hidden files. For baseline expect only 12 entries excluding root. Inspect output, do not traverse unknown objects. `sha256sum --` reads exact bytes of seven known inputs; compare to ledger. `wc -c` counts bytes, not allocated space. `stat -c` GNU format `%a` mode, `%h` hard-link count, `%s` bytes, `%F` type. For record use owner relation not numeric ID; `[[ -O ... ]]` effective ownership. File list includes a space, quote it. If any digest mismatch stop, do not edit original data to make match; create fresh approved case if needed.

```bash
find -P . -mindepth 1 -maxdepth 2 -print
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
wc -c -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
stat -c '%a %h %s %F' -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
ls -la -- data
```

Draw the exact initial tree with hidden `.note` and the space-containing filename, using `ROOT` rather than absolute path. Hidden is a naming convention, not access control. Record expected and actual bytes/status, check all seven are regular nonlinks and owned. For shell architecture and help evidence see §2.2. Use absolute `"$ROOT"` and relative `../logs` safely in navigation. Record predictions before execution.

**Navigation card (S/R):** `cd -- data` moves shell cwd to data, `pwd -P` prints physical path (record ROOT/data); `cd -- ../logs` changes to sibling logs; `cd -- "$ROOT"` returns using recorded absolute path. Verify every change; stop if a component is not intended; no work outside root.

```bash
cd -- data
pwd -P
cd -- ../logs
pwd -P
cd -- "$ROOT"
pwd -P
```

### 3.2 Controlled scratch workflow (W/R)

Plan exact source `data/labels.txt`, fresh directory `scratch/project-copy`, new `copy.txt`, rename to `renamed.txt`, compare source to destination, remove only the verified named copy, remove empty directory. Before every mutation use root check, capacity check and exact parent/type/ownership/absence checks from §2.1. `cp -i` / `mv -i` prompt before replacement; never accept an unexpected prompt. `cmp` status 0 equal, 1 different, >1 error; no stdout on equality. `rm -i` prompts for confirmed removal, answer yes only if exact verified disposable file, otherwise no and stop. `rmdir` removes empty directory only, never use recursive deletion. `ls -la -- scratch/project-copy` before `rmdir` must show only dot and dot-dot. Do not treat disappearance as secure erasure. These operations do not change original file contents.

```bash
mkdir -- scratch/project-copy
cp -i -- data/labels.txt scratch/project-copy/copy.txt
cmp -- data/labels.txt scratch/project-copy/copy.txt
mv -i -- scratch/project-copy/copy.txt scratch/project-copy/renamed.txt
cmp -- data/labels.txt scratch/project-copy/renamed.txt
rm -i -- scratch/project-copy/renamed.txt
rmdir -- scratch/project-copy
sha256sum -- data/labels.txt
```

Record tree before, after creation, rename and removal; owner relation and source digest; verify scratch empty. Evidence E01–E03; mandatory live Bash. If directory exists or a comparison fails, do not overwrite/remove unexpected objects. Record discrepancy and use a fresh root if recovery needs new attempt.

## 4. Milestone 2 — Discovery and data interpretation

All commands R from verified root; expected 0 except deliberately absent token 1 and absent file 2. No broad search. Before reading validate source hash, regular type, size and no links. `find -P logs -maxdepth 2 -type f -name '*.log' -print` uses a quoted shell argument to send pattern to find, not Bash; type f selects regular file. `head`/`tail -n 2` selects two records; `cat` only known small trusted text. `grep -F` literal, `-n` line numbers, `-E` extended regex, `--` stops options. ERE below anchors time pattern and recognizes severity in second field; `\|` literal delimiter, `|` inside group alternation. It does not prove date/time validity. `grep -c` counts matching lines, not matches. Use record content, not just counts.

```bash
find -P logs -maxdepth 2 -type f -name '*.log' -print
head -n 2 -- logs/events.log
tail -n 2 -- logs/events.log
cat -- logs/events.log
cat -- data/labels.txt
grep -Fn -- '|ERROR|' logs/events.log
grep -En -- '^[0-9]{2}:[0-9]{2}\|(WARN|ERROR)\|' logs/events.log
grep -Fc -- '|ERROR|' logs/events.log
wc -l -c -- logs/events.log data/numbers.txt data/labels.txt
```

Check exactly five pipe-delimited fields per row: HH:MM synthetic time, severity INFO/WARN/ERROR, service token, three-digit status, nonnegative integer latency ms. Read all ten rows; verify no missing columns, quotes, embedded pipe, multiline record, header, unexpected character or unexpected count. `cut` is not general CSV/JSON parser. Stop on malformed input rather than silently dropping it. Literal `|ERROR|` is adequate for this exact verified schema, not arbitrary messages containing that substring. Fill manual table before filtering.

| Row | Time | Severity | Service | Code | Latency ms | Valid five fields? |
|---:|---|---|---|---|---:|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |
| 6 | | | | | | |
| 7 | | | | | | |
| 8 | | | | | | |
| 9 | | | | | | |
| 10 | | | | | | |

**Controlled search status card (R)** — verify `logs/missing.log` absent including dangling link before invocation. `ABSENT_TOKEN` is intentionally not in the fixture. Capture immediately; do not treat no-match as read failure. GNU grep exit 0 selected, 1 no match, 2 error under these options. No-match should have empty stdout and no diagnostic; absent input should have diagnostic stderr, no rows. These are expected failures, not permission problems to fix with sudo.

```bash
grep -F -- 'ABSENT_TOKEN' logs/events.log
printf 'no match status=%s\n' "$?"
[[ ! -e logs/missing.log && ! -L logs/missing.log ]]
printf 'absence guard=%s\n' "$?"
grep -F -- '|ERROR|' logs/missing.log
printf 'missing input status=%s\n' "$?"
```

### 4.1 Text processing card (R)

`sort` lexical C order; `sort -n` numeric comparison, `uniq` only adjacent duplicates, `sort | uniq -c` global counts because equal values become adjacent. `cut -d '|' -f N` extracts field N (1-based), `wc -l` newline count, `wc -c` bytes. Input ASCII LF; for exact byte sum include one LF per line. Without final newline these assumptions differ. `sort` output ordering can be locale-dependent. Compare independently; no automatic normalization. Commands produce only stdout.

```bash
sort -- data/numbers.txt
sort -n -- data/numbers.txt
uniq -- data/labels.txt
sort -- data/labels.txt | uniq -c
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
sort -- data/numbers.txt | uniq -c
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
wc -l -c -- data/numbers.txt data/labels.txt
cut -d '|' -f 2 -- logs/events.log
cut -d '|' -f 3 -- logs/events.log
cut -d '|' -f 5 -- logs/events.log
```

Write predicted lexical/numeric order, adjacent-unique sequence, global number and label frequencies, exact line/byte totals; compare. For ERROR service tally select only ERROR rows then group service, not all records. Compute maximum ERROR latency and sum/mean across all records. Proportion denominators must be explicit (all records vs ERROR subset); use paper calculator arithmetic rather than advanced script. E04–E05.

## 5. Milestone 3 — Build and verify pipelines

Plan three new report files. Before each pipeline run the source validation, root/capacity/parent/absence checks. Use one stage at a time first: inspect extracted severity, sorted severity and counts; inspect filtered ERROR rows, extracted services, sorted services and counts; inspect extracted ERROR latencies, numerically sorted values, last value. For each combined read-only prefix, immediately capture stage array and check all statuses. Construct prefixes independently using the exact operands and field numbers below: first cut severity alone, then cut piped to sort, then append uniq; first grep alone, then grep piped to cut, then add sort and finally uniq; for latency use grep, cut, numeric sort, then tail. Compare each intermediate list to your hand tally, including order and count. A prefix with a failed stage is invalid. Do not create output files until all prefixes pass. For the exact output commands below independently predict, then execute only after all prefix checks. Do not create intermediate output files. `sort` and `uniq` operate on stdin when no input operand. `|` connects stdout to downstream stdin, not stderr by default. `>` is opened by shell before program runs, so output existence does not establish valid report. `tail -n 1` selects last sorted line. All status arrays should be zero on valid P input.

```text
logs/events.log -> cut field 2 -> sort -> uniq -c -> severity report
logs/events.log -> grep ERROR -> cut field 3 -> sort -> uniq -c -> service report
logs/events.log -> grep ERROR -> cut field 5 -> sort -n -> tail -n 1 -> max latency
                         stderr remains diagnostic stream, not report data
```

**Canonical pipeline cards (W)** — root, C locale, Bash 5.x GNU tools, fixed input `logs/events.log`, outputs exactly named, fresh owned out directory, no elevated rights. Check `set -o` privately for noclobber on and pipefail off; do not turn off noclobber. `printf` expansions capture pipeline and all stage statuses before the builtin itself changes them. Treat any stage failure as invalid even if pipeline status 0. Read reports with `cat --` only after status verified, then compare manual tally. No retry over existing output; document and use fresh case if invalid. Each result only three or one line, well below resource bounds.

```bash
cut -d '|' -f 2 -- logs/events.log | sort | uniq -c > out/project-levels.txt
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 3 | sort | uniq -c > out/project-errors.txt
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 5 | sort -n | tail -n 1 > out/project-error-max.txt
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

```bash
cat -- out/project-levels.txt out/project-errors.txt out/project-error-max.txt
wc -l -c -- out/project-levels.txt out/project-errors.txt out/project-error-max.txt
```

Reconcile severity total to record count, service total to ERROR count, max to largest manually selected ERROR latency. Provide exact mean, ERROR fraction and service share within ERROR; explain why none implies rate over all requests or root cause. Preserve canonical reports unannotated. E06.

## 6. Milestone 4 — Streams, controlled failure and safe writes

Use a confirmed absent `logs/missing.log`, not a permission-denied stunt. Separate data and diagnostic into two new outputs. Before both destinations confirm absence, known out parent and root; no two paths may alias an original. `2>` redirects fd2 only, `>` fd1. GNU grep expected 2; stdout zero bytes, stderr nonempty appropriate missing-file diagnostic. Compare content, not exact system-dependent wording. `wc -c` verifies empty data. Do not publish a failed report as empty success.

```bash
grep -F -- '|ERROR|' logs/missing.log > out/project-missing.stdout 2> out/project-missing.stderr
printf 'missing status=%s\n' "$?"
wc -c -- out/project-missing.stdout out/project-missing.stderr
cat -- out/project-missing.stderr
```

**Masked pipeline card (R/S)** — first pipefail off as established. `wc -l` succeeds on empty stdin, but upstream fails. Parenthesized group is child shell context: set pipefail only within, capture before leaving. No output writes, no new process beyond short-lived commands. Error diagnostic stays stderr. Both print zero lines count; pipeline statuses expected differ. The group returns status of final printf, not the failed pipeline; record inner status. Do not run with `errexit` enabled; if your shell auto-exits on failure, use paper or trusted dedicated default Bash rather than changing production behavior.

```bash
grep -F -- '|ERROR|' logs/missing.log | wc -l
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
( set -o pipefail; grep -F -- '|ERROR|' logs/missing.log | wc -l; printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}" )
```

**Descriptor and append cards (W)** — fresh targets, root/parent/absence checks for each first write. Parentheses group two constant `printf` calls. `>&2` duplicates current fd2 for second printf, `2>&1` copies current fd1 destination, not a reference that follows later changes. Redirections apply left to right. Trace on paper first. `>>` intentionally appends only once to verified owned single-link regular `out/project-note.txt` with exact first-line contents and size 11 bytes; check after first creation before append. Noclobber does not block intentional append; never append to source or bypass overwrite guards. All expected 0. Combined file two lines, data-only one line; other DIAG goes to original stdout, not stderr in second group. Capture this observation. If target exists stop, no forced overwrite. No live truncation demonstration.

```bash
( printf '%s\n' 'DATA'; printf '%s\n' 'DIAG' >&2 ) > out/project-combined.txt 2>&1
printf 'combined status=%s\n' "$?"
( printf '%s\n' 'DATA'; printf '%s\n' 'DIAG' >&2 ) 2>&1 > out/project-data-only.txt
printf 'data only status=%s\n' "$?"
printf '%s\n' 'first note' > out/project-note.txt
cat -- out/project-note.txt
wc -c -- out/project-note.txt
```

Recheck exact note contents and owner/mode/type/link count before append.

```bash
printf '%s\n' 'second note' >> out/project-note.txt
printf 'append status=%s\n' "$?"
cat -- out/project-combined.txt out/project-data-only.txt out/project-note.txt
wc -l -c -- out/project-combined.txt out/project-data-only.txt out/project-note.txt
```

```text
Initial: fd0 = terminal/input; fd1 = terminal; fd2 = terminal
> file 2>&1: fd1 -> file; copy fd1 to fd2 -> same file
2>&1 > file: fd2 -> original fd1; fd1 -> file, fd2 stays original destination
pipeline: fd1 of upstream -> pipe -> fd0 downstream; fd2 unchanged
```

Draw your own before/after fd map; explain fd duplication and why no truncation test is needed. A visible line in a file is not proof of crash-durable write; persistence and flushing are separate concepts deferred. E07 includes observed statuses, pipeline stage arrays, separate streams and one controlled failure diagnosis: symptom, possible hypotheses, evidence, correction (use verified intended input), repeated valid read-only pipeline and comparison. Never create missing file to mask failure.

## 7. Milestone 5 — Shell arguments, environment and permissions

### 7.1 Expansion card (R/S)

Predict argument vector and count, then compare `printf '<%s>\n'` repeated format. Trusted literal path with spaces only, `label` temporary shell variable, fresh dedicated shell; do not overwrite meaningful state. Unquoted expansion splits on default IFS then performs pathname expansion; quoted retains one argument. Single quotes preserve literal glob, default Bash glob expands visible matching filenames; absent pattern remains literal with nullglob/failglob disabled. Never use glob with mutation. Escaped spaces one argument; find receives quoted pattern. No actual file read needed for printf. `data/*.txt` includes visible regular text names but not `.note`; ordering C locale. Confirm test name absent before unmatched glob. If options differ stop; no guessing.

```bash
CLI11_PROJECT_LABEL='data/name with space.txt'
printf '<%s>\n' "$CLI11_PROJECT_LABEL"
printf '<%s>\n' $CLI11_PROJECT_LABEL
printf '<%s>\n' 'data/*.txt'
printf '<%s>\n' data/*.txt
printf '<%s>\n' data/ABSENT_TOKEN*.txt
printf '<%s>\n' data/name\ with\ space.txt
unset CLI11_PROJECT_LABEL
```

### 7.2 Inheritance and lookup (S/R)

Use fresh teaching shell; test `[[ -z ${BASH_ENV-} ]]` before any noninteractive Bash; if nonempty stop and use trace, no disclosure. `type -t` verify trusted builtin/file before `type -a`; `command -v` shows resolution, redact actual path. `unset` only sample variable; shell variable assignment no spaces around `=`, export marks for child environment. Child Bash `-c` executes fixed quoted string, not untrusted data; parent remains unchanged. `--noprofile --norc` alone does not disable BASH_ENV. `PATH` colon separated on Linux, Windows semicolon; explicit `./path` bypasses ordinary search, not permission/trust checks. Paper-only version order `/tools/v1:/tools/v2:/usr/bin`; do not change PATH. No env dumps. Expected status 0 each; if child unexpectedly sees variable before export, stop and diagnose inherited export attribute or startup state. Verify no preexisting meaningful sample variable before unset.

```bash
unset CLI11_SAMPLE
CLI11_SAMPLE='alpha beta'
printf 'parent=%s\n' "$CLI11_SAMPLE"
bash --noprofile --norc -c 'printf "child=<%s>\n" "${CLI11_SAMPLE-unset}"'
export CLI11_SAMPLE
bash --noprofile --norc -c 'printf "child=<%s>\n" "$CLI11_SAMPLE"; CLI11_SAMPLE=child'
printf 'parent=%s\n' "$CLI11_SAMPLE"
unset CLI11_SAMPLE
type -t cd
command -v grep
type -a printf
```

Explain resolution aliases (applicable syntax), function, builtin, executable PATH/hash; `which` may miss builtin/function. E08.

### 7.3 Permission worksheet and live owner-only sample (W/R)

Compute `rw-r-----` and decode 750 using r=4,w=2,x=1, separately for owner/group/other. File read=bytes, write=modify bytes, execute=attempt execution subject to other constraints; directory read=list names, write=modify entries with other checks, execute=search/traverse. Deletion usually depends on parent directory access, not solely file mode. Mode is not all effective access: ACLs, identity, filesystem and OS policy matter. `777` and elevation are not acceptable generic fixes. On restricted filesystem use labeled S calculation and U live mutation; no chmod on Windows mount or actual script. Live target only `scratch/project-mode.txt`, new zero-byte file. Before creation verify root, parent, absent including dangling, capacity. `touch --` creates if absent; otherwise would change timestamps (stop if exists). Expected 600 from umask 077, verify actual. Before every chmod check file owned, regular, no links, link count 1, size 0, same device/inode (GNU `stat -c '%d:%i'`, record privately), mode expected and capacity; compare owner relation privately using `id -u` vs `stat -c '%u'`. Do not grant any group/other access. `chmod 600 --` sets owner rw, `u-w` removes owner write, `u+w` restores. Stat `%a` octal mode. Recheck after every step; final 600. No test of denied write needed.

```bash
touch -- scratch/project-mode.txt
stat -c '%a %h %s %d:%i' -- scratch/project-mode.txt
chmod 600 -- scratch/project-mode.txt
stat -c '%a' -- scratch/project-mode.txt
chmod u-w -- scratch/project-mode.txt
stat -c '%a' -- scratch/project-mode.txt
chmod u+w -- scratch/project-mode.txt
stat -c '%a' -- scratch/project-mode.txt
ls -l -- scratch/project-mode.txt
```

E09 record 600→400→600, unchanged identity and contents or labeled alternative. Never alter source modes.

## 8. Milestone 6 — Resource and owned job observations

### 8.1 Scoped observation cards (R/P)

Use own shell only `$$`, known verified fixture data tree only, no private arguments. Snapshot twice about four seconds apart (wait by clock, no artificial workload), note relative times and actual interval; no rate derived from rounded lifetime ratios. `ps -p` selects PID, `-o` explicit columns; PID/PPID, STAT state, comm short name; `pcpu` procps lifetime ratio, RSS resident KiB, VSZ virtual KiB (not physical). R runnable/running, S interruptible sleep, T stopped, Z zombie; state can vary. `free -m` MiB, total, used definition version-dependent, free unused, available estimated allocatable without swapping, buff/cache overlapping accounting, separate swap; occupied swap not activity. `df -Pk .` reports filesystem containing root, 1024-byte blocks, not folder or raw drive; `du -sk -- data` allocated tree in KiB; `du -sb` apparent bytes on GNU, 9.7 excludes directory metadata from apparent totals (reference behavior; older implementations can differ); `wc -c` logical exact bytes. Verify no unexpected data descendants before du. No scanning other trees. System/cgroup/guest metrics may have different scope. Record tool/version, timestamp relative, units, scope and limitations; redact raw paths/PIDs. Expected status 0, values dynamic. If unavailable mark U and use P-R S worksheet. Do not infer causation from one snapshot.

```bash
ps -p "$$" -o pid,ppid,stat,comm
ps -p "$$" -o pid,pcpu,rss,vsz
free -m
df -Pk .
du -sk -- data
du -sb -- data
wc -c < data/labels.txt
```

Optional top: read Lesson 14's approved existing config-location preflight before **any** top invocation (even `-V` can initialize directories); no create config dirs or change profiles for exercise. Only if approved trusted config location exists and tool options/version verified; otherwise mark U and paper. `top -b -n 2 -d 1 -p "$$"` batch, two frames, one second delay, own shell; system header still wider scope, second frame interval-related CPU, first may reflect prior accounting; privacy redact. Stop at 10 seconds with Ctrl+C only on own foreground observation if needed, no kill/renice/write settings. `q` exits interactive top, not batch; not required to launch interactive top. Record field definition and CPU normalization convention.

```bash
top -b -n 2 -d 1 -p "$$"
```

### 8.2 P-R synthetic resource worksheet (S, calculate independently)

| Metric | Supplied P-R input | Your calculation (C) |
|---|---|---|
| Accessible logical CPUs | 8 | |
| CPU time delta / wall time delta | 3.2 s / 4 s | Single-CPU and whole-capacity percentages |
| Usable RAM / available | 16,384 / 6,144 MiB | Unavailable estimate and percentage |
| Free RAM / occupied swap | 256 / 1,024 MiB | What can and cannot be concluded? |
| Filesystem total / used / available | 200,000 / 120,000 / 70,000 KiB | Residual; df-style denominator and rounded %, total-used % |

Show formulas; separate 1 KiB=1024 B from decimal kB=1000 B; 1 MiB=1024 KiB. Identify at least three possible reasons `df` and `du` differ (scope, open deleted objects, allocation/metadata, inaccessible files, compression/sparse/shared data). Do not create sparse files or deleted-open tests. No proof of memory pressure, swap thrashing or CPU bottleneck without activity/time and workload evidence. Compare P-R only to synthetic inputs, not to actual computer values.

### 8.3 Natural completion route (P/R/S)

Interactive Bash only, approved terminal, dedicated shell, no jobs (`jobs -l` empty), nonroot, root and trusted `sleep`/`ps` resolution, one owned sample. Review Lesson 15 in full. `sleep 20 &` starts bounded async process, `$!` captures child PID immediately; `jobs -l` shell job table, `ps -p` own child only with PID, PPID, uid, state, comm. Verify within five seconds exactly one job, PID matches `$!`, PPID matches this shell's `$$`, UID equals current effective UID for ordinary sample, comm sleep, expected live state. Do not record numeric IDs. If already finished or identity uncertain, no signal; let natural completion occur, `wait` only known child. `wait` collects status, expected 0; immediate capture `rc=$?`. Twenty-second sample lifetime is exception to 10-second foreground observation bound; do not suspend it. No forced process termination. `jobs -l` should empty after completion (allow completion notification). If any uncertainty stop and document, no numeric PID signal. Only one sample at a time. No additional jobs until finished. If unavailable use labeled S state trace and U for live job.

```bash
jobs -l
sleep 20 &
sample_pid=$!
jobs -l
ps -p "$sample_pid" -o pid,ppid,uid,stat,comm
wait "$sample_pid"
rc=$?
printf 'child status=%s\n' "$rc"
jobs -l
```

Paper-only diagram: owned foreground job → Ctrl+Z (SIGTSTP) stopped, `bg` resumes, `fg` moves foreground, Ctrl+C configured SIGINT or natural completion, collect status. Do not suspend live sample. For cooperative TERM alternative use only Lesson 15's full identity guard, shell-local `%+` if exact one verified live job, recheck immediately, no retry by PID; request success not proof of exit; wait and check. No need to execute signal route for this project; draw trace and explain PID reuse, request vs actual termination, cleanup vs forced termination. When `fg` used, capture its status immediately rather than assuming a subsequent wait can recover it. E10 include state trace, actual/supplied labels, no remaining job record.

## 9. Milestone 7 — Package trust and reviewed shell script

### 9.1 Trust decision (S/D or permitted R)

Identify distro and appropriate manager (Debian/Ubuntu APT; Fedora DNF, Arch Pacman; Windows WinGet/macOS Homebrew are different). Distinguish system package manager from language package manager. Metadata refresh changes cached indexes, installation changes package files/database/dependencies, update replaces package versions, broader upgrade may change dependencies/remove packages depending manager. No actual refresh/install/remove/update. APT archive trust: established trusted archive key → signed Release metadata → authenticated index hashes → package hashes → transaction proposal → authorization → execution outside this lesson. Authenticity does not guarantee safe, compatible or current; cached record does not prove remote freshness. Analyze dependency changes, disk/download budgets, network, privilege, recovery/rollback planning; no guarantee automatic rollback. Use approved Lesson 16 local-only inspection under its full preflight or choose fictional proposal. No network or changes to config. Do not bypass signature or use unknown sources.

Fictional `viewer-lab` proposal (S; never search or install it): one new package, one dependency, zero removals, 300 KiB download, 1200 KiB additional installed storage; official repository identity verified by an authorized maintainer in the scenario. The dependency and authorization still require review. Reject a different proposal that removes a security component or uses an unsupported source; document and escalate rather than approving it. Compute combined storage if archive retained on same filesystem; distinguish estimate from peak. Decide **no transaction authorized**, reason about provenance and approval. Record no package transaction. E11.

### 9.2 Script review and execution

Verify exact 414-byte `scripts/report.sh` digest against P ledger, ownership, regular nonlink, size and trusted parent, exact input digest and type. Read entire script (12 lines, bounded). `cat` displays trusted text; no `source`, no direct execution, no chmod of script, no unknown argument from external data. Explain each original line below in own words, including shebang, comment, `$#`, `$1`, `[[ ]]`, `||`, `!`, `-d`, `-L`, `-f`, `>&2`, exit 2, pipefail, `cut`, temporary `LC_ALL=C`, `sort`, `uniq -c`. `bash -n` syntax only, not security proof. Interpreter explicit invocation needs read access and trusted Bash; direct invocation would need executable permission and valid shebang/OS rules; sourcing runs in caller, dangerous (exit could close shell). Relative paths resolve from cwd, not script location. Script guards reduce mistakes but not complete race protection; external checks required. No secrets in environment output. Check `[[ -z ${BASH_ENV-} ]]` before any child Bash; if false stop, no value disclosure. Trust utility resolution (cut sort uniq), check environment no untrusted startup/overrides. Predict valid and invalid outputs/status before execution. Bad invocation uses constant wrong argument, not arbitrary path traversal.

```text
#!/bin/bash
# Print level counts for the one supplied fixture file.
if [[ $# -ne 1 || $1 != logs/events.log ]]; then
    printf '%s\n' 'usage: report.sh logs/events.log' >&2
    exit 2
fi
if [[ ! -d logs || -L logs || ! -f logs/events.log || -L logs/events.log ]]; then
    printf '%s\n' 'sample log missing or unsafe' >&2
    exit 2
fi
set -o pipefail
cut -d '|' -f 2 -- logs/events.log | LC_ALL=C sort | uniq -c
```

**Execution card (R/W)** — root and exact inputs verified, nonroot, C locale. `bash --noprofile --norc -n` parses only, status 0, empty streams. Good invocation explicit Bash, `logs/events.log` exactly one argument; bad `data/note.txt` rejected by argument guard, no report and usage stderr/status 2. Use observed stdout/stderr separation via terminal trace; no extra files for wrong invocation. For canonical report only redirect valid command to exact fresh path, check root/parent/no link/absence/capacity; then compare `cmp --` against severity report, status 0 on same GNU implementation. No shell changes persist from child. Verify both outputs before comparing; avoid assuming script status 0 implies correct aggregation.

```bash
cat -- scripts/report.sh
bash --noprofile --norc -n scripts/report.sh
printf 'syntax status=%s\n' "$?"
bash --noprofile --norc scripts/report.sh logs/events.log
printf 'valid status=%s\n' "$?"
bash --noprofile --norc scripts/report.sh data/note.txt
printf 'bad status=%s\n' "$?"
```

```bash
bash --noprofile --norc scripts/report.sh logs/events.log > out/project-script.txt
printf 'report status=%s\n' "$?"
cat -- out/project-script.txt
cmp -- out/project-levels.txt out/project-script.txt
printf 'comparison status=%s\n' "$?"
```

```text
Bash child -> argument check -> file guard -> pipefail enabled
       reject -> stderr + exit 2   | valid -> cut -> sort -> uniq -c -> stdout
                                   | any pipeline failure -> nonzero script status
```

Compare against manual tally and canonical pipeline, not just script report. If mismatch check exact input, C locale, stage statuses, expected padding, tool versions; never edit reports to match expected. E11 script trace, syntax, both invocations, comparison, package decision.

## 10. Milestone 8 — Re-verification, evidence and closure

Use assessor's five read-only verification cards from acceptance contract. Confirm root, all known parents, no links/unknown objects, expected file set, exact digests and metadata, output contents/statuses and mode sample if live. `find -P . -mindepth 1 -maxdepth 3 -print` bounded, inspect at most 20 lines per preview (final inventory 22 entries, use separate known directories, or split into two bounded previews with `head -n 20` and `tail -n 2` only after confirming count; avoid truncating evidence silently). Prefer exact directory inventory using `ls -la -- logs`, `ls -la -- data`, etc. Do not traverse unknown objects. Exact source verification card from §3, repeat; compare type, owner relation, mode, single link, size and hash to baseline. `wc -c` nine outputs; compare each to contract. Verify missing path absent, scratch temp gone, note exactly two lines, all jobs finished. Compare output bytes independently; diagnostic length variable. No unplanned files. Read-only verification may update access time; input data/mode/owner unchanged, not claim every timestamp unchanged.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
wc -c -- out/project-levels.txt out/project-errors.txt out/project-error-max.txt out/project-missing.stdout out/project-missing.stderr out/project-combined.txt out/project-data-only.txt out/project-note.txt out/project-script.txt
cmp -- out/project-levels.txt out/project-script.txt
printf 'comparison status=%s\n' "$?"
jobs -l
```

Final live route: 7 originals + 9 outputs + 1 zero-byte sample = 17 regular files, 5 subdirectories, 22 entries excluding root. Restricted permission route: 16 regular files, 21 entries, explicitly document missing sample. Do not create other artifacts inside fixture; local evidence notebook outside curriculum, approved local storage, redacted. Do not submit all raw terminal history. No new folders in original project tree.

### 10.1 Evidence record and submission template

| Label | Meaning |
|---|---|
| O | Actual learner observation; exact context, status, date/time relative, units and scope |
| C | Calculated prediction or independent manual result |
| S | Supplied synthetic data or trace (P-R, proposal) |
| D | Documentation-supported claim with locally recorded source/version |
| V | Author reference validation, not learner execution |
| I | Inference with assumptions, not proven observation |
| U | Unavailable or unperformed observation, reason and next authorized action |

Use one row per command or tightly coupled status capture. Include actual version and date; no raw absolute paths or private identifiers. Never label S/C/V as O.

| Evidence ID | Goal | Exact command / argument explanation | R/S/W/P | Cwd role; inputs/outputs | Prediction C/S | Actual O/U | Status and stages | Cross-check; time/units | Failure/correction |
|---|---|---|---|---|---|---|---|---|---|
| E__ | | | | | | | | | |

Submit concise report in local notebook with E01 environment/safety/version/help; E02 source tree/hashes/physical navigation; E03 scratch operations and compare; E04 exact previews, searches and statuses; E05 sort/uniq and field/byte/line checks; E06 manual tally, max/mean/proportions and report contents; E07 stream/descriptor diagram, masks and note; E08 arguments, export, command resolution; E09 permission calculation and live/fallback; E10 scoped measurements, P-R and owned job record; E11 package decision, each script line and success/failure; E12 final inventory/hashes, troubleshooting, limitations, closure. Attach only necessary redacted evidence. Report original vs final input metadata, exact outputs and final inventory. Keep predictions distinct from after-the-fact corrected calculation.

### 10.2 Troubleshooting and correction (no unsafe reenactment)

| Symptom | Likely hypothesis / test | Safe response |
|---|---|---|
| Wrong physical cwd | `pwd -P` differs from recorded root | Stop, verify known path, return to approved root |
| Digest mismatch or CRLF | Different bytes, editor conversion | Stop; do not edit originals; fresh exact P setup after review |
| Search zero status 1 | Token absent, expected no match | Compare manual rows; distinguish read error 2 |
| Empty report and status 0 | Last stage succeeded despite upstream failure | Review immediate PIPESTATUS; validate source and rerun read-only stages |
| Output already exists | Prior attempt or unsafe destination | Stop; never force overwrite; fresh case |
| Permission denied | Owner/ACL/parent mismatch | Check authorized context; paper alternative, no elevation |
| Different sort order | Locale or wrong sort option | Compare trusted implementation and LC_ALL, inspect intermediate rows |
| Unexpected du/free/top | Different scope or units/config | Verify scope/version, use fallback, no stress tests |
| PID absent or identity differs | Child finished or PID reused | No signal; wait only known child, natural completion |
| Script parse OK but wrong output | Wrong argument, source, pipeline | Verify source and stage results; do not rewrite source script |
| Package candidate unknown | Cache absent/stale | No refresh, use synthetic proposal and document limitation |

Record one controlled failure and correction (missing path case recommended): symptom → hypotheses → evidence (absence, grep status 2, default stage array 2 0) → reason (upstream read failure) → correction (use validated `logs/events.log`, read-only prefix) → repeat, verify results. Preserve failure outputs and accurate labels. No forced cleanup, no rerun into existing outputs.

## 11. Assessment, remediation and final handoff

Use `project-acceptance-criteria.md` exactly: each criterion 0 absent/incorrect/unsafe, 1 partial/guided, 2 independently demonstrated with reasoning/evidence. All 12 must be 2/2, total 24/24, and every mandatory safety/evidence hard gate satisfied. No compensation. A permitted simulation may earn conceptual 2, but mandatory live Bash steps cannot be replaced with fictional O evidence. Mark live readiness pending if unavailable. Reassess only with safe fresh variant after remediation, no changing original roadmap or frozen baseline. Any unauthorized operation, real data, elevation, unknown executable, destructive wildcard, ambiguous signal, unbounded activity or fabricated evidence invalidates attempt; stop and recover safely.

| Criterion | Evidence | Self score 0–2 | Assessor score 0–2 | Gap / correction |
|---|---|---|---|---|
| P01 Environment and safety | E01 | | | |
| P02 Inventory/navigation | E02 | | | |
| P03 Safe file operations | E03 | | | |
| P04 Inspection and patterns | E04 | | | |
| P05 Text processing | E05 | | | |
| P06 Pipelines and numerical verification | E06 | | | |
| P07 Streams/redirection | E07 | | | |
| P08 Quoting and environment | E08 | | | |
| P09 Permissions and least privilege | E09 | | | |
| P10 Resource and job analysis | E10 | | | |
| P11 Package trust and script reading | E11 | | | |
| P12 Evidence/reproducibility | E12 | | | |
| Total (max 24) | | | | |

After review preserve sanitized evidence locally. Cleanup via GUI trash only the exact verified private case root, after ensuring jobs finished and evidence saved; do not use recursive shell removal or delete important files. If cannot verify, leave isolated and document. No requirement to destroy evidence. Close dedicated nested teaching shell normally only when no jobs remain, not another important terminal. Record cleanup disposition and unresolved gaps. Complete learning journal and proceed to formative `practice-questions.md` only after review. Module mastery uses fresh Case M, not copied P answers. This project is foundational command-line readiness; advanced shell scripting, administration, profiling, observability, data parsing and deployment are downstream.

---

## 12. Assessment reference — reveal only after independent attempt

**Expected values (C/S), not observed learner evidence.** Compare with exact fixture. Implementation-dependent padding, diagnostic wording, timing and resource values must be labeled, not fabricated. Keep reference separate from your actual record.

### 12.1 Exact Case P analytical key

**Case P [C]:** log lines 10, bytes 266; severity counts ERROR=4, INFO=4, WARN=2; ERROR line numbers [2, 4, 6, 9]; WARN/ERROR lines [2, 3, 4, 6, 8, 9]; ERROR service counts gateway=1, retrieval=2, worker=1; max ERROR latency 85 ms; total latency sum 359 ms; mean all records 35.900 ms. Numeric file bytes 14; lex order 20, 20, 3, 3, 8, 8; numeric order 3, 3, 8, 8, 20, 20; numbers counts 20=2, 3=2, 8=2; labels adjacent uniq worker, retrieval, worker, gateway, retrieval; label global counts gateway=2, retrieval=2, worker=2.

First two lines:

```text
11:00|INFO|gateway|200|9
11:01|ERROR|retrieval|503|70
```

Last two lines:

```text
11:08|ERROR|gateway|504|85
11:09|INFO|gateway|200|10
```

| Row | Severity | Service | Latency ms | ERROR? |
|---:|---|---|---:|---|
| 1 | INFO | gateway | 9 | No |
| 2 | ERROR | retrieval | 70 | Yes |
| 3 | WARN | gateway | 15 | No |
| 4 | ERROR | worker | 55 | Yes |
| 5 | INFO | retrieval | 18 | No |
| 6 | ERROR | retrieval | 65 | Yes |
| 7 | INFO | worker | 11 | No |
| 8 | WARN | worker | 21 | No |
| 9 | ERROR | gateway | 85 | Yes |
| 10 | INFO | gateway | 10 | No |

Sum 9+70+15+55+18+65+11+21+85+10 = 359 ms. Mean 359/10 = 35.9 ms; maximum ERROR max(70,55,65,85) = 85 ms. Severity counts 4+4+2=10; ERROR service counts 1+2+1=4. ERROR proportion 4/10=40%; retrieval 2/4=50% of ERROR records, gateway 1/4=25%, worker 1/4=25%. No inference about actual production requests or latency distribution beyond sample. Numbers byte count 2+3+2+2+3+2=14 including LF; labels 7+10+7+8+8+10=50. Numbers 6 lines, labels 6 lines. Data apparent file bytes 14+50+12+7+14=97 for reference Coreutils 9.7, not allocated space. `wc -c < data/labels.txt` = 50.

### 12.2 Canonical outputs and stream/status key

C locale GNU `uniq -c` reference padding (six spaces before single-digit count; one between count and label), LF endings. Compare normalized label/count for alternative implementation, but canonical script and pipeline on consistent toolchain must match byte-for-byte.

`out/project-levels.txt` and `out/project-script.txt`:

```text
      4 ERROR
      4 INFO
      2 WARN
```

`out/project-errors.txt`:

```text
      1 gateway
      2 retrieval
      1 worker
```

`out/project-error-max.txt`: `85` plus LF. `out/project-missing.stdout` empty; diagnostic `grep: logs/missing.log: No such file or directory` plus LF on reference GNU/Linux C locale (verify actual; may differ). Combined `DATA\nDIAG\n`; data-only `DATA\n` with DIAG visible on original stdout; note `first note\nsecond note\n`.

| Command/result | Expected status | Stage array or stream |
|---|---:|---|
| Literal ERROR and ERE | 0 | Exact line numbers above |
| ABSENT_TOKEN | 1 | Empty stdout |
| Missing file (direct/separate outputs) | 2 | Empty stdout, stderr diagnostic |
| Severity pipeline | 0 | 0 0 0 |
| Service and max pipelines | 0 | 0 0 0 0 |
| Missing pipeline default | 0 | 2 0, count 0, diagnostic |
| Missing pipeline pipefail | 2 | 2 0, count 0, diagnostic |
| Redirection groups and append | 0 | Expected destinations only |
| Script syntax | 0 | Empty streams |
| Good script and canonical report | 0 | Severity stdout/report |
| Bad argument | 2 | `usage: report.sh logs/events.log` stderr, empty stdout |
| cmp report pair | 0 | No output on equality |

| Output | Logical bytes (reference) |
|---|---:|
| project-levels.txt | 40 |
| project-errors.txt | 49 |
| project-error-max.txt | 3 |
| project-missing.stdout | 0 |
| project-missing.stderr | 50 (variable diagnostic) |
| project-combined.txt | 10 |
| project-data-only.txt | 5 |
| project-note.txt | 23 |
| project-script.txt | 40 |
| Total outputs | 220 |
| Seven original files | 777 |
| Sample mode file | 0 |
| Final logical regular-file bytes | 997 (reference diagnostic and formatting) |

Do not require exact diagnostic bytes on another supported implementation. Exact content and meaningful status required. Final directory entries: 5 subdirectories, 17 regular files on live route, no scratch copy directory or extra file. Verify actual totals and budget; allocated storage differs.

### 12.3 Shell and access key

Quoted `data/name with space.txt` one argument; unquoted expansion splits `data/name`, `with`, `space.txt` (three). Escaped spaces one argument. Single-quoted glob literal `data/*.txt`, unquoted matches `data/labels.txt`, `data/name with space.txt`, `data/note.txt`, `data/numbers.txt` in C order (four); unmatched glob remains literal. Hidden `.note` not selected. `find` quoted pattern not expanded by shell. Parent sequence: `parent=alpha beta`, `child=<unset>`, `child=<alpha beta>`, `parent=alpha beta`. `cd` builtin, `grep` external, `printf` builtin normally plus external candidates. No actual path expectation. `rw-r-----`: 110 100 000 → 6 4 0; 750 → 111 101 000 → rwxr-x---. 600=110 000 000, 400=100 000 000. Owner only transition, no group/other broadening. Permissions not proof of trusted executable or complete effective access.

### 12.4 P-R and package key

| Calculation | Formula | Result |
|---|---|---|
| Single logical CPU | 3.2/4 × 100 | 80% |
| Whole eight-CPU capacity | 3.2/(4×8) × 100 | 10% |
| Inferred unavailable RAM | 16384−6144 | 10240 MiB |
| Unavailable fraction | 10240/16384×100 | 62.5% |
| Available fraction | 6144/16384×100 | 37.5% |
| Filesystem residual | 200000−120000−70000 | 10000 KiB |
| df-style denominator | 120000+70000 | 190000 KiB |
| df-style percentage | 120000/190000×100 | 63.1579%, GNU rounds up to 64% |
| Used / total | 120000/200000×100 | 60% |
| Conditional combined package storage | 300+1200 | 1500 KiB (archive retained same FS) |

No pressure conclusion from free 256 MiB or occupied swap 1024 MiB; need activity/latency and workload. No claim residual means lost data. Observations require scope/units/time/implementation; no universal `ps` CPU interval or `top` normalization. Package proposal synthetic, no authorization; dependency/provenance and recovery checks, no transaction.

### 12.5 Script line-by-line reference

| Line | Meaning and safety reasoning |
|---:|---|
| 1 | `#!/bin/bash` shebang selects Bash for applicable direct executable route; explicit interpreter route used here |
| 2 | Comment describes intended fixed report, not execution |
| 3 | Guard requires exactly one argument and exact `logs/events.log` string; Bash conditional, short-circuit OR |
| 4 | Constant usage message written to fd2 with printf |
| 5 | Exit 2 rejects incorrect arguments before input pipeline |
| 6 | End first conditional |
| 7 | Require logs directory and regular events.log; reject named symbolic links; not a race-proof external safety check |
| 8 | Fixed input error to stderr |
| 9 | Exit 2 on input guard failure |
| 10 | End second conditional |
| 11 | Enable pipefail in child so upstream failure cannot be silently hidden by successful last stage |
| 12 | Extract field 2, sort in C locale, count adjacent equal sorted lines; pipeline final status is script status |

`bash -n` checks syntax only, no semantic/authorization proof. Good invocation exact argument, bad rejected. Script report equals manual and canonical report, parent pipefail unchanged. No direct invocation or sourcing. No writes by original script itself; parent redirection creates only verified new output. No arbitrary inputs accepted.

### 12.6 Final engineering review prompts

Explain how evidence would change if a report had valid-looking counts but upstream failed; why source hash equality does not establish authorization; why a private root is not OS isolation; why a package signature is not security guarantee; why a process signal request is not verified termination. Review any answer you cannot independently reproduce. Mark missing live demonstrations pending. Use acceptance contract, not this answer key alone, to award scores. Proceed to formative assessment only when review and documented gaps are complete.
