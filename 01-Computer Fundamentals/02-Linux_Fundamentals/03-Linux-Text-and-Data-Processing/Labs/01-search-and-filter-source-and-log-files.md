# Lab 01 — Search and filter source and log files

**File:** `01-search-and-filter-source-and-log-files.md`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Directory:** `Labs/` · **Scheduled file:** 40/59 · **Lab:** 01/08  
**Version:** 1.0 — reviewed candidate; unconditional freeze withheld.  
**Review date:** 2026-12-06.

## 1. Purpose, scope and curriculum alignment

This laboratory converts knowledge of `grep`, regular expressions and `rg` into an evidence-based engineering workflow. You will investigate a deliberately small synthetic source tree and log dataset, define which files may be searched, predict results before running commands, compare search semantics and distinguish an empty result from an incomplete or failed search. You must produce a verified search report, not just a screenshot of matching lines.

The authoritative module roadmap, original attached prompt, and available `Computer_Fundamentals(20261204-222049).md` were read; their normalized target subtrees match exactly (59 Markdown files, 12 child directories). The requested original `Computer_Fundamentals(2).md` revision is not available by that name; wider revision equivalence is not established. The roadmap §6 specifies TODO and literal `a.b` source fixtures, two ERROR lines, hidden/ignored files, scope comparisons, GNU grep status 0/1/2 and an independently modified corpus. This lab implements those requirements. Additional fixture names, counts, resource budgets, exact oracles, report format and assessment rubric are author-designed, not purported original source text. No original lesson names or structure are changed. Previously generated lessons 01–19 were not available as bodies for this review; their intended scope is established by the roadmap and tree, not a claim of verified mastery.

### 1.1 Prerequisites and admission check

| Reuse | Knowledge you need | Check before proceeding |
|---|---|---|
| Stage 0 terminal and digital-data foundations | bytes, LF, text vs binary | Explain why a file with no final LF may contain a logical line not counted by `wc -l`. |
| Stage 1 overview | authorized private lab, evidence discipline | Show ordinary-user identity and a dedicated workspace. |
| Module 01 command line | quoting, stdout/stderr, exit status, pipes | Explain `2>` and why an unquoted glob can expand in the shell. |
| Module 02 filesystem | regular files, symlinks, search scopes | Explain why a symlink can lead beyond a directory boundary. |
| Lessons 01–03 | text/locale, counts, preview | Predict the line count of three LF-terminated records. |
| Lessons 04–07 | grep options, BRE/ERE/fixed strings, rg filters | Predict matches for `a.b` as a literal versus a regex. |
| Lessons 18–19 (reuse only) | safe filename arguments and NUL-separated inventories | Explain why a space in a filename must not split it into two arguments. |
| Lessons 34, 36, 37, 39 (reuse only) | result checks, status handling, staged outputs, hashes | Explain why a checksum and successful command alone cannot prove a correct search. |

If a check fails, revisit the corresponding lesson and repeat the diagnostic. No Python programming, Git repository initialization, cloud account or ML training is necessary. Source files below resemble Python comments only; never execute them. This is local text search, not advanced observability, real repository scanning, secret detection, structured log analytics or performance benchmarking. Later Lab 02 owns redaction; Lab 04 owns arbitrary-filename batch operations; Lab 07 owns compressed logs; Lab 08 owns full failed-pipeline publication. Reuse this lab's scope and evidence artifacts in the later labs and inference-log project without treating plain text as JSONL.

### 1.2 Outcomes and proposed study plan

By the end, independently select literal or regex search, interpret case/inversion/line-number options, prove which files were searched, account for ignore policies, preserve filename boundaries, classify no-match and errors, verify matching lines against a separate oracle, and explain the limits of a report. Suggested time: admission and predictions 15 min, guided steps 45–60 min, failure and scope checks 25 min, independent exercise 30–45 min, evidence and review 20 min (135–165 min total; adjust to mastery).

## 2. Engineering model and command reference

```text
Authorized synthetic root
    | inventory regular files; exclude symlinks
    v
Search scope (explicit list OR recursive filtering policy)
    | choose literal / BRE / ERE / rg regex
    v
Selected physical lines --> stdout (candidate evidence)
Search diagnostics -------> stderr (separate evidence)
Command exit status ------> 0 match | 1 no match | error
    | compare scope + exact lines + counts + status
    v
Verified report OR reject; preserve original bytes
```

A search selects lines, not business events, unique requests or necessarily every occurrence. With `LC_ALL=C`, these ASCII fixtures make case and range interpretation predictable. Other locales, encodings, regex engines and binary policies can differ. `grep -c` counts selected lines, while `grep -o` prints nonempty matching pieces (GNU extension); neither proves semantic validity. A `grep` of the string ERROR in a message can match an INFO event. Anchoring to the level field works only for the declared simple grammar. [S1, S2, S3]

| Command or option | Meaning and limitation |
|---|---|
| `grep -n -e PATTERN FILE` | BRE by default; line numbers start at 1 per file. |
| `grep -F -e STRING FILE` | Treat metacharacters literally; a newline in a pattern argument can represent multiple patterns. |
| `grep -E -e REGEX FILE` | ERE; grouping, alternation, quantifiers. |
| `-i`, `-v`, `-x` | Case-insensitive selection, invert selection, whole-line match. |
| `-H`, `-h`, `-l`, `-c` | Filename prefix, suppress prefix, matching filenames, matching-line count; not all GNU output options are portable. |
| `grep -r --include='*.py'` | GNU recursive traversal; includes hidden/ignored files matching the glob, skips symlinks encountered in traversal. Explicit symlink operands can be followed; do not use `-R`. |
| `rg --files` | Candidate path inventory under current traversal filters, not proof every file was read or every binary byte searched. |
| `rg -F`, `rg -nH --no-heading` | Literal search, predictable file/line prefixes. rg default regex differs from POSIX ERE; do not assume interchangeable features. |
| `rg --hidden`, `rg --no-ignore` | Independently relax hidden-path and ignore filtering; do not apply to real trees indiscriminately. |
| `rg --no-config` | Ignore RIPGREP_CONFIG_PATH settings; parent/global ignore policies are separately controlled in this lab. |
| `find -P ROOT -type f -print0` | Physical traversal of regular files; NUL separators preserve spaces and LF in names. Not a security boundary against concurrent mutation. |
| `wc -l < FILE`, `cmp -s A B` | Count LF bytes and compare exact bytes. A count alone misses wrong records. |

GNU grep and rg ordinarily return 0 for a match, 1 for no match, 2 for an error; other grep implementations may use other error codes greater than 1. Avoid `-q` when proving full coverage: a successful early match can hide another file's error. Avoid `-s`/`--no-messages` because they suppress diagnostic evidence. `rg --files` has inventory-specific semantics rather than ordinary match semantics. [S1–S5]

## 3. Environment, authorization and resource policy

Use a disposable Linux VM, native Linux, WSL 2 guest-native filesystem, or authorized unprivileged container. Use ordinary-user permissions and an approved writable parent directory (not a shared attacker-writable tree). No `sudo`, package installs, production paths, external service calls or real credentials. Only fixed synthetic file contents are searched. Do not copy actual logs, run source snippets, broaden recursion to home or `/`, follow links, use `eval`, or print unknown binary/control-byte data. Explicitly passed paths can override ignore rules; ignores are convenience filters, not access control. All output paths are new within a unique private workspace. Stop on unexpected status, mismatch, unsupported option, capacity shortage or scope expansion. Keep the failed evidence private, diagnose, then start a fresh workspace. No destructive cleanup is needed; use authorized lab disposal policy after recording evidence.

Resource admission: guided fixture corpus < 4 KiB; learner variation <= 64 KiB total and <= 30 regular files; proposed scratch allowance 10 MiB; at least 20 MiB free and sufficient inodes; 10-second timeout for each search in the helper. These are deliberately conservative learning budgets, not hard memory/CPU isolation. Never fill a disk to test failure. Use `df -h .`, `df -i .`, `id -u`, `pwd -P`, and check versions before setup. Reject unexpected inputs, large files, devices, sockets and paths outside the synthetic workspace. All inputs are ASCII, LF-terminated except where explicitly noted. Inputs and output directories are disjoint.

Preferred GNU grep, GNU findutils/coreutils, Bash and ripgrep. For BSD/macOS/BusyBox commands, use an admitted Linux guest or read matching manuals; `sort -z`, `grep -H`, `--include`, `timeout`, and other GNU options may differ. If rg is missing, perform grep tasks and study the rg expected outputs; skip rg blocks using their guards, mark native rg evidence and lab acceptance pending. Do not install automatically; trusted distro packages in an authorized guest are an option only after consent. Local versions are authoritative over generic docs.

## 4. Guided lab — setup and verification harness

Run blocks G01–G10 in order in **one dedicated Bash session**. Open it without startup configuration if possible (`bash --noprofile --norc`), and choose your authorized parent first. The checks intentionally exit the dedicated shell on unexpected errors. Do not paste them into a primary interactive shell. The `expect` helper compares raw stdout with hand-written golden text; expected stderr is checked as empty for normal/no-match cases and nonempty for errors, not matched against version-dependent wording. The helper is supplied infrastructure, not a new shell programming lesson. All commands and case identifiers are fixed by this lab. Never substitute untrusted strings as shell source.

### G01 — Create the workspace and baseline evidence

```bash
# G01
set -euo pipefail
umask 077
export LC_ALL=C
if [[ $(id -u) == 0 ]]; then echo 'Non-root lab required' >&2; exit 1; fi
for tool in grep find sort wc cmp sha256sum timeout mktemp head tail stat df sed cat tr ln readlink id mkdir; do
  command -v "$tool" >/dev/null || exit 1
done
lab=$(mktemp -d ./search-lab.XXXXXX)
cd -- "$lab"
mkdir -p input/source input/logs outside evidence expected output
printf '%s\n' '# TODO fix a.b' '# TODO review axb' '# todo document' '# DONE' > input/source/app.py
printf '%s\n' '# TODO helper' '# note' > 'input/source/helper notes.py'
printf '%s\n' '# TODO hidden' > input/source/.hidden.py
printf '%s\n' '# TODO ignored' > input/source/ignored.py
printf '%s\n' 'ignored.py' > input/source/.ignore
printf '%s\n' 'INFO req-1 ok' 'ERROR req-2 rate' 'ERROR req-3 timeout' > input/logs/log.txt
printf '%s\n' 'INFO req-4 message=ERROR' 'error req-5 retry' 'ERROR req-6 failed' > input/logs/case.txt
printf '%s\n' '# TODO outside' > outside/sentinel.py
ln -s ../../outside/sentinel.py input/source/link.py
# Freeze a baseline of known files; outside/sentinel.py is synthetic but not searchable.
sha256sum -- input/source/app.py 'input/source/helper notes.py' \
  input/source/.hidden.py input/source/ignored.py input/source/.ignore \
  input/logs/log.txt input/logs/case.txt outside/sentinel.py > evidence/input.sha256
printf 'seeded\n' > output/previous-report.txt
sha256sum -- output/previous-report.txt > evidence/previous.sha256
{
  printf 'uid=%s\nlocale=%s\n' "$(id -u)" "$LC_ALL"
  grep --version | sed -n '1p'
  find --version | sed -n '1p'
  sort --version | sed -n '1p'
  printf 'Bash %s\n' "$BASH_VERSION"
  if command -v rg >/dev/null; then rg --version; else printf 'rg unavailable\n'; fi
} > evidence/versions.txt
# rg uses local .ignore; suppress config, parent/global/VCS rules and output variability.
RG=(rg --no-config --no-ignore-parent --no-ignore-global --no-ignore-vcs --color never --sort path --threads 1)
run_case() {
  local tag=$1 wanted=$2 rc=0
  shift 2
  [[ $tag =~ ^[a-z0-9-]+$ ]] || exit 1
  [[ ! -e evidence/$tag.out && ! -L evidence/$tag.out ]] || exit 1
  printf '%q ' "$@" > "evidence/$tag.command"
  printf '\n' >> "evidence/$tag.command"
  if timeout 10s "$@" > "evidence/$tag.out" 2> "evidence/$tag.err"; then rc=0; else rc=$?; fi
  printf '%s\n' "$rc" > "evidence/$tag.status"
  [[ $rc == "$wanted" ]] || { printf 'unexpected status %s: %s\n' "$rc" "$tag" >&2; exit 1; }
  if [[ $wanted == 0 || $wanted == 1 ]]; then
    [[ ! -s evidence/$tag.err ]] || exit 1
  else
    [[ -s evidence/$tag.err ]] || exit 1
  fi
}
expect() {
  cmp -s -- "evidence/$1.out" - || { printf 'output mismatch: %s\n' "$1" >&2; exit 1; }
}
printf 'setup complete: 8 input hashes, one outside-scope symlink\n'
```

Expected summary: `setup complete: 8 input hashes, one outside-scope symlink`. `lab` is a randomly named directory; record its path locally but omit personal paths in shared reports. The symlink points to a controlled sentinel within the lab but outside `input/`. The outside file and `.ignore` are immutable fixture inputs for hash verification. Do not dereference the link. The prior report is a disposable synthetic file, not an existing user's report.

### G02 — Inventory and preview before searching

Predict regular files and distinguish inventory from search scope. Here 7 regular files are under `input/`, including `.ignore`, while the link is not a regular file under physical traversal. Compare to a manually listed NUL oracle. For this fixture only, paths are known ASCII without LF, so a newline display is safe; machine evidence remains NUL-separated. [S6, S7]

```bash
# G02
find -P input -type f -print0 | LC_ALL=C sort -z > evidence/inventory.nul
printf '%s\0' input/logs/case.txt input/logs/log.txt input/source/.hidden.py \
  input/source/.ignore input/source/app.py 'input/source/helper notes.py' input/source/ignored.py > expected/inventory.nul
cmp -s evidence/inventory.nul expected/inventory.nul
while IFS= read -r -d '' path; do printf '%q\n' "$path"; done < evidence/inventory.nul
head -n 1 input/logs/log.txt
tail -n 1 input/logs/log.txt
[[ $(wc -l < input/logs/log.txt) -eq 3 ]]
[[ $(wc -c < input/logs/log.txt) -eq 51 ]]
printf 'log: 3 lines, 51 bytes\n'
```

Expected display:

```text
input/logs/case.txt
input/logs/log.txt
input/source/.hidden.py
input/source/.ignore
input/source/app.py
input/source/helper\ notes.py
input/source/ignored.py
INFO req-1 ok
ERROR req-3 timeout
log: 3 lines, 51 bytes
```

Count derivation: 14 + 17 + 20 = 51 bytes including LF. Preview omits the middle record; it is not a full scan or validation. The `find | sort` pipeline uses `pipefail` from G01, so traversal failure cannot be treated as a valid inventory. `%q` displays shell-escaped names; do not run the output as code.

### G03 — Literal vs regex and line numbers

Predict which lines in app.py contain the exact string `a.b`, and which match the regex `a.b` (dot = a matching character under this ASCII fixture). Then test a dash-leading literal using `-e`, avoiding option ambiguity.

```bash
# G03
run_case literal 0 grep -Fn -e 'a.b' -- input/source/app.py
expect literal <<'EOF'
1:# TODO fix a.b
EOF
run_case regex 0 grep -En -e 'a.b' -- input/source/app.py
expect regex <<'EOF'
1:# TODO fix a.b
2:# TODO review axb
EOF
run_case escaped 0 grep -En -e 'a\.b' -- input/source/app.py
cmp -s evidence/escaped.out evidence/literal.out
run_case dash 1 grep -Fn -e '-TODO' -- input/source/app.py
[[ ! -s evidence/dash.out ]]
cat evidence/literal.out evidence/regex.out
```

Expected stdout:

```text
1:# TODO fix a.b
1:# TODO fix a.b
2:# TODO review axb
```

Literal: one line. Regex: two. Escaped regex: one. Dash-leading pattern: no match, not an invalid option. Quote patterns; shell globbing is not regex. [S1, S2]

### G04 — Case, inverse, anchors, groups and occurrences

```bash
# G04
run_case case-sensitive 0 grep -Fn -e TODO -- input/source/app.py
expect case-sensitive <<'EOF'
1:# TODO fix a.b
2:# TODO review axb
EOF
run_case case-fold 0 grep -Fin -e TODO -- input/source/app.py
expect case-fold <<'EOF'
1:# TODO fix a.b
2:# TODO review axb
3:# todo document
EOF
run_case inverse 0 grep -Finv -e TODO -- input/source/app.py
expect inverse <<'EOF'
4:# DONE
EOF
run_case anchored 0 grep -En -e '^ERROR req-[0-9]+ ' -- input/logs/log.txt
expect anchored <<'EOF'
2:ERROR req-2 rate
3:ERROR req-3 timeout
EOF
run_case grouped 0 grep -En -e '^(INFO|ERROR) req-[0-9]+ ' -- input/logs/log.txt
expect grouped <<'EOF'
1:INFO req-1 ok
2:ERROR req-2 rate
3:ERROR req-3 timeout
EOF
run_case whole-line 0 grep -Fx -e 'ERROR req-2 rate' -- input/logs/log.txt
expect whole-line <<'EOF'
ERROR req-2 rate
EOF
run_case line-count 0 grep -Fc -e TODO -- input/source/app.py
expect line-count <<'EOF'
2
EOF
printf 'TODO TODO\nDONE\n' > expected/occurrence.txt
run_case repeated-line 0 grep -Fc -e TODO -- expected/occurrence.txt
expect repeated-line <<'EOF'
1
EOF
run_case occurrences 0 grep -Fo -e TODO -- expected/occurrence.txt
expect occurrences <<'EOF'
TODO
TODO
EOF
printf 'case-sensitive=2 case-insensitive=3 inverse=1 errors=2 occurrences=2\n'
```

Expected summary: `case-sensitive=2 case-insensitive=3 inverse=1 errors=2 occurrences=2`. Case folding and inversion partition the four lines into 3 + 1. One line containing TODO twice contributes one to `-c`, two to `-o` for this nonempty pattern. The ERE `^ERROR req-[0-9]+ ` requires a level at the beginning and an ASCII numeric request suffix followed by a space. It is only a selection predicate, not a complete schema validator. [S1–S3]

### G05 — Distinguish severity from text and classify statuses

```bash
# G05
run_case substring 0 grep -Fn -e ERROR -- input/logs/case.txt
expect substring <<'EOF'
1:INFO req-4 message=ERROR
3:ERROR req-6 failed
EOF
run_case severity 0 grep -En -e '^ERROR ' -- input/logs/case.txt
expect severity <<'EOF'
3:ERROR req-6 failed
EOF
run_case severity-fold 0 grep -Ein -e '^ERROR ' -- input/logs/case.txt
expect severity-fold <<'EOF'
2:error req-5 retry
3:ERROR req-6 failed
EOF
run_case no-match 1 grep -Fn -e WARN -- input/logs/log.txt
[[ ! -s evidence/no-match.out ]]
run_case missing 2 grep -Fn -e ERROR -- input/logs/missing.txt
[[ ! -s evidence/missing.out ]]
run_case invalid-regex 2 grep -En -e '[' -- input/logs/log.txt
[[ ! -s evidence/invalid-regex.out ]]
run_case partial 2 grep -HnF -e ERROR -- input/logs/log.txt input/logs/missing.txt
expect partial <<'EOF'
input/logs/log.txt:2:ERROR req-2 rate
input/logs/log.txt:3:ERROR req-3 timeout
EOF
printf 'substring=2 strict-level=1 case-folded-level=2\n'
for tag in anchored no-match missing invalid-regex partial; do
  printf '%s=%s\n' "$tag" "$(cat "evidence/$tag.status")"
done
```

Expected stdout:

```text
substring=2 strict-level=1 case-folded-level=2
anchored=0
no-match=1
missing=2
invalid-regex=2
partial=2
```

`partial` is the important counterexample: two correct matches and an error coexist. Do not publish it as a complete search. Error details remain in `.err` files; exact diagnostic wording is environment-specific. A lower-case level is accepted only if the data contract permits case normalization. In real logs, use a format-aware parser for structured fields (lessons 28–33), not a raw regex over arbitrary JSON. [S1–S3]

### G06 — Recursive grep and exact explicit file set

The allowlist for the normal source review is only `app.py` and `helper notes.py`. Compare it with a recursive diagnostic across the entire synthetic source directory. This is intentionally a different scope. GNU grep's recursive `--include` does not consult `.ignore`; the hidden and ignored Python files are within this diagnostic boundary. Do not follow `link.py`.

```bash
# G06
run_case explicit 0 grep -HnF -e TODO -- input/source/app.py 'input/source/helper notes.py'
expect explicit <<'EOF'
input/source/app.py:1:# TODO fix a.b
input/source/app.py:2:# TODO review axb
input/source/helper notes.py:1:# TODO helper
EOF
run_case recursive 0 grep -rHnF --include='*.py' -e TODO -- input/source
LC_ALL=C sort evidence/recursive.out > evidence/recursive.sorted
cat > expected/recursive.sorted <<'EOF'
input/source/.hidden.py:1:# TODO hidden
input/source/app.py:1:# TODO fix a.b
input/source/app.py:2:# TODO review axb
input/source/helper notes.py:1:# TODO helper
input/source/ignored.py:1:# TODO ignored
EOF
cmp -s evidence/recursive.sorted expected/recursive.sorted
printf 'explicit=%s recursive=%s\n' "$(wc -l < evidence/explicit.out)" "$(wc -l < evidence/recursive.out)"
```

Expected: `explicit=3 recursive=5`. Sorting comparison evidence compensates for unspecified traversal order, not for a missing file. The quoted space-containing filename is one argument. The symlink target is not scanned by recursive GNU grep under these conditions. Explicit symlink operands are a different case; do not use them here. [S1, S6]

### G07 — ripgrep scope inventory: hidden and ignored paths

Before executing, fill a four-row prediction matrix. The local `.ignore` rule contains `ignored.py`; `.hidden.py` is a hidden path. `.ignore` itself is also hidden. No Git initialization is needed. Use the same directory and fixed RG options from G01, without a `-g` whitelist (a glob override can change ignore decisions). [S4, S5]

```bash
# G07
if command -v rg >/dev/null; then
  run_case rg-default-files 0 "${RG[@]}" --files input/source
  expect rg-default-files <<'EOF'
input/source/app.py
input/source/helper notes.py
EOF
  run_case rg-hidden-files 0 "${RG[@]}" --hidden --files input/source
  expect rg-hidden-files <<'EOF'
input/source/.hidden.py
input/source/.ignore
input/source/app.py
input/source/helper notes.py
EOF
  run_case rg-noignore-files 0 "${RG[@]}" --no-ignore --files input/source
  expect rg-noignore-files <<'EOF'
input/source/app.py
input/source/helper notes.py
input/source/ignored.py
EOF
  run_case rg-both-files 0 "${RG[@]}" --hidden --no-ignore --files input/source
  expect rg-both-files <<'EOF'
input/source/.hidden.py
input/source/.ignore
input/source/app.py
input/source/helper notes.py
input/source/ignored.py
EOF
  printf 'rg candidate files: default=2 hidden=4 no-ignore=3 both=5\n'
else
  printf 'PENDING: native rg unavailable\n'
fi
```

Expected on admitted rg: `rg candidate files: default=2 hidden=4 no-ignore=3 both=5`. `--hidden` does not cancel ignore rules; `--no-ignore` does not automatically reveal hidden paths. The file list includes `.ignore` when hidden paths are included; that file has no TODO line. A listed candidate can still be unreadable, binary, changed or empty; do not infer all matches from the list. These results rely on the explicitly controlled parent/global/VCS/config flags and local `.ignore`, not every possible user environment.

### G08 — ripgrep results, same-scope comparison and errors

```bash
# G08
if command -v rg >/dev/null; then
  run_case rg-normal 0 "${RG[@]}" -nHF --no-heading -e TODO -- input/source
  cmp -s evidence/rg-normal.out evidence/explicit.out
  run_case rg-hidden 0 "${RG[@]}" --hidden -nHF --no-heading -e TODO -- input/source
  expect rg-hidden <<'EOF'
input/source/.hidden.py:1:# TODO hidden
input/source/app.py:1:# TODO fix a.b
input/source/app.py:2:# TODO review axb
input/source/helper notes.py:1:# TODO helper
EOF
  run_case rg-noignore 0 "${RG[@]}" --no-ignore -nHF --no-heading -e TODO -- input/source
  expect rg-noignore <<'EOF'
input/source/app.py:1:# TODO fix a.b
input/source/app.py:2:# TODO review axb
input/source/helper notes.py:1:# TODO helper
input/source/ignored.py:1:# TODO ignored
EOF
  run_case rg-both 0 "${RG[@]}" --hidden --no-ignore -nHF --no-heading -e TODO -- input/source
  cmp -s evidence/rg-both.out expected/recursive.sorted
  run_case rg-explicit-hidden 0 "${RG[@]}" -nHF --no-heading -e TODO -- input/source/.hidden.py
  expect rg-explicit-hidden <<'EOF'
input/source/.hidden.py:1:# TODO hidden
EOF
  run_case rg-explicit-ignored 0 "${RG[@]}" -nHF --no-heading -e TODO -- input/source/ignored.py
  expect rg-explicit-ignored <<'EOF'
input/source/ignored.py:1:# TODO ignored
EOF
  run_case rg-empty 1 "${RG[@]}" -nF -e WARN -- input/logs/log.txt
  [[ ! -s evidence/rg-empty.out ]]
  run_case rg-missing 2 "${RG[@]}" -nF -e ERROR -- input/logs/missing.txt
  [[ ! -s evidence/rg-missing.out ]]
  run_case rg-invalid 2 "${RG[@]}" -n -e '[' -- input/logs/log.txt
  [[ ! -s evidence/rg-invalid.out ]]
  printf 'rg matches: default=3 hidden=4 no-ignore=4 both=5\n'
else
  printf 'PENDING: native rg unavailable\n'
fi
```

Expected on admitted rg: `rg matches: default=3 hidden=4 no-ignore=4 both=5`. Matching normal explicit and recursive-relaxed results across tools under these carefully aligned fixtures does not establish identical regex engines, binary handling, speed or portability. Explicit hidden and ignored files are searched; ignore rules cannot enforce confidentiality. Never use `-uuu`, `--follow`, `--text` or `--pre` on an unknown tree for this exercise. [S4, S5]

### G09 — Build and verify the report; preserve prior results

The report uses the normal explicit scope and the main log only. It includes the independent scope manifest, separate statuses and exact outputs. The optional rg coverage is explicitly recorded. Work in the fresh `evidence/` candidate; publish only a verified report to a new fixed path. This is a single-writer private directory; the final `ln` creates a new hard link without overwriting an existing destination. No claim of crash durability, multi-file atomicity, concurrent safety or complete report authenticity is made. The prior report is never a destination. If native rg is absent, the limited grep-only report remains useful, but the separate coverage ledger records `PENDING`; distribute the report and ledger together and do not claim mastery.

```bash
# G09
# Verify key evidence a second time against the independently enumerated report.
cat > expected/report.txt <<'EOF'
SEARCH-REPORT-v1
scope: input/source/app.py; input/source/helper notes.py; input/logs/log.txt
source TODO lines: 3
input/source/app.py:1:# TODO fix a.b
input/source/app.py:2:# TODO review axb
input/source/helper notes.py:1:# TODO helper
log ERROR lines: 2
2:ERROR req-2 rate
3:ERROR req-3 timeout
EOF
{
  printf 'SEARCH-REPORT-v1\n'
  printf 'scope: input/source/app.py; input/source/helper notes.py; input/logs/log.txt\n'
  printf 'source TODO lines: %s\n' "$(wc -l < evidence/explicit.out)"
  cat evidence/explicit.out
  printf 'log ERROR lines: %s\n' "$(wc -l < evidence/anchored.out)"
  cat evidence/anchored.out
} > evidence/report.candidate
cmp -s evidence/report.candidate expected/report.txt
sha256sum -c --status evidence/input.sha256
sha256sum -c --status evidence/previous.sha256
if command -v rg >/dev/null; then
  cmp -s evidence/rg-normal.out evidence/explicit.out
  printf 'native rg: verified\n' > evidence/rg-coverage.txt
else
  printf 'native rg: PENDING\n' > evidence/rg-coverage.txt
fi
ln -T -- evidence/report.candidate output/search-report.txt
# Do not change candidate bytes after hard-link publication.
# Negative test: refuse a collision using a distinct synthetic file.
printf 'wrong report\n' > evidence/wrong.candidate
if cmp -s evidence/wrong.candidate expected/report.txt; then exit 1; fi
[[ $(cat evidence/partial.status) == 2 ]]
if ln -T -- evidence/wrong.candidate output/search-report.txt 2> evidence/collision.err; then exit 1; fi
[[ -s evidence/collision.err ]]
cmp -s output/search-report.txt expected/report.txt
sha256sum -c --status evidence/previous.sha256
printf 'verified report: 3 source lines, 2 log lines; prior report preserved\n'
```

Expected: `verified report: 3 source lines, 2 log lines; prior report preserved`. No candidate or final report should include outside-scope matches or raw error diagnostics. Input SHA-256 proves byte consistency relative to the initial trusted fixture ledger, not correct search semantics; `cmp` against the manual oracle verifies actual selected records. The candidate and published name refer to the same inode after `ln`; treat both as immutable. The full publication protocol and durability boundaries are taught in lesson 37.

### G10 — Confirm evidence completeness and input preservation

```bash
# G10
sha256sum -c evidence/input.sha256
sha256sum -c evidence/previous.sha256
[[ $(readlink input/source/link.py) == ../../outside/sentinel.py ]]
cmp -s output/search-report.txt expected/report.txt
find -P input -type f -print0 | LC_ALL=C sort -z > evidence/final-inventory.nul
cmp -s evidence/final-inventory.nul expected/inventory.nul
# Inspect only generated synthetic diagnostic files, never host logs.
for tag in missing invalid-regex partial; do [[ -s evidence/$tag.err ]]; done
printf 'case evidence files: '
find -P evidence -maxdepth 1 -type f -name '*.status' -print0 | tr -cd '\000' | wc -c
printf 'final input inventory and previous report verified\n'
```

Expected: eight `OK` checksum lines for the original inputs, one `OK` for the previous report, then `case evidence files: 35` with rg available (or 22 without rg), and `final input inventory and previous report verified`. The count is a count of test-case status files, not a count of tests passed by the learner merely from reading the document. Do not edit input files to make a comparison pass. Record any failed checks and preserve the failed workspace for diagnosis; use a new sandbox for another attempt. Retain only sanitized evidence.

## 5. Results analysis and reconciliation

| Scope | Files considered | Selected TODO lines | Why |
|---|---:|---:|---|
| Explicit normal source allowlist | 2 | 3 | App 2 + helper 1 |
| rg default traversal with controlled options | 2 | 3 | Same normal scope |
| rg hidden | 4 | 4 | Includes hidden Python and `.ignore`; latter has zero TODO |
| rg no-ignore | 3 | 4 | Includes ignored Python |
| rg hidden + no-ignore | 5 | 5 | All five regular source files, including `.ignore` |
| grep recursive `*.py` | 4 | 5 | Four Python files, excludes `.ignore` and traversal symlink |

A report of 3 TODO lines is correct for the normal scope but incomplete for the broader synthetic diagnostic. A report of 5 is wrong for the normal scope, even if every selected line exists. The coverage fraction of the normal Python scope is 2/4 = 50% of synthetic Python files, not 50% of all real source code. The main log has 2 error lines among 3 records: 2/3 × 100 ≈ 66.67% under its exact three-line grammar. That is an error-line proportion, not request failure rate, model quality or SLA. Do not compare tool performance without matching scope, output modes, cache state and workload; this lab is about correctness, not benchmarking.

| Status case | Expected GNU grep | Expected rg | Publication decision |
|---|---:|---:|---|
| Match | 0 | 0 | Candidate only; verify scope and content |
| Valid no match | 1 | 1 | Accept empty only when contract permits and all intended files were read |
| Missing file | 2 | 2 | Reject |
| Bad regex | 2 | 2 | Reject |
| Match plus missing file | 2 | 2 (documented; direct mixed rg case not in guided blocks) | Reject even with visible matches |
| Timeout (wrapper) | 124 normally | 124 normally | Reject; not a grep/rg status |

`set -e` alone is not a failure policy: a valid no-match status is nonzero. `pipefail` is enabled for inventories, but a pipeline can still yield partial data or a misleading scalar status. Capture command status immediately, retain stderr and verify per-stage outcomes where applicable. [S8, S9]

## 6. Independent practice — new corpus, no copied solution

Complete this section after G01–G10. In a **new** private workspace, create a separate synthetic source tree with an `.ignore` rule excluding `cache.py`, and these LF-terminated files (do not execute any contents):

```text
main.py:
# TODO x.y
# TODO xay
# todo x.y
# DONE

helper notes.py:
# TODO TODO

.hidden.py:
# TODO hidden

cache.py:
# TODO cached

.ignore:
cache.py
```

Create a separate `log.txt` with five lines:

```text
INFO req-11 started
WARN req-11 slow
ERROR req-12 retry
INFO req-12 message=ERROR
ERROR req-13 failed
```

Independent requirements (write the commands yourself using manuals, not the guided solution verbatim):

1. Document an explicit source allowlist (`main.py` and `helper notes.py`) and log path. Inventory with a NUL-separated manifest; calculate expected counts and line numbers before execution. Preserve baseline hashes.
2. Find literal `x.y` and regex `x.y` in main.py; demonstrate case-sensitive and insensitive TODO and inverse selection. Compare selected-line count with occurrence count in helper.
3. Compare rg's controlled default, hidden, no-ignore, and both scopes; verify candidates independently. Use explicit paths when comparing tools on the same file set. Make clear which result is permitted for the normal report.
4. Search the log by literal ERROR and anchored severity. Use ERE to select WARN or ERROR at the start; extract request IDs using an appropriate bounded expression or record field approach. Explain why repeated IDs are not unique events.
5. Test no match, missing file, malformed regex and one match-plus-missing-file case. Verify stderr and exact status. Simulate an incomplete report by omitting a known selected line; a mere count or successful search must not approve it. Retain the previous report when any failure occurs.
6. Construct a new verified report and separate evidence ledger. Compare actual lines with a manually written golden result, check all hashes, then record the command syntax, versions, locale, scopes and statuses. Do not claim the native rg gate if rg is unavailable.
7. Change one fixture independently in another fresh workspace, predict the delta and rerun. Example variations: a new ignored file with TODO, an empty file, or a line without terminal LF. Explain the new boundary conditions. Do not use real logs or repositories.

### Independent answer key — read only after completing your predictions

- In main.py, literal `x.y` selects 1 and 3; regex `x.y` selects 1, 2 and 3; case-sensitive TODO selects 1 and 2; case-insensitive TODO selects 1, 2 and 3; inverse case-insensitive selects 4.
- Helper has one selected line and two TODO occurrences. Normal source scope has 3 case-sensitive TODO lines, not 4 occurrences. For controlled rg default, hidden, no-ignore, both: match-line totals 3, 4, 4, 5; candidate-file totals 2, 4, 3, 5 (hidden includes `.ignore`).
- Literal ERROR in log selects lines 3, 4 and 5. Anchored severity selects lines 3 and 5; WARN or ERROR selects lines 2, 3 and 5. Those three events contain request IDs req-11, req-12 and req-13, respectively. Across all five log lines there are three distinct request IDs. Do not infer request failure from an ERROR message.
- Expected statuses: 0, 1, 2, 2, 2 for a successful match, no match, missing input, invalid regex and mixed successful/error search (GNU grep / rg without quiet mode). Verify actual diagnostics locally. All expected data above are a hand-derived oracle; the learner's independent run is pending, not performed by the author on their machine.

## 7. Troubleshooting and safe recovery

| Symptom | Investigate | Recovery |
|---|---|---|
| Literal search matches `axb` | Forgot `-F` or regex escaping | Use fixed-string option and verify exact lines. |
| No results from rg but grep finds TODO | Compare inventory, hidden/ignore flags, case and explicit paths | Change scope only with authorization; record differences. |
| Source match contains outside sentinel | A symlink was followed or explicit path was wrong | Reject; do not scan further; restart fixed scope. |
| Filename split at a space | Shell unquoted argument / unsafe command substitution | Pass quoted explicit paths; use NUL inventory, not `for f in $(find ...)`. |
| Count 0 but error on stderr | Missing file, permission or invalid pattern | Treat as failure, not absence of incidents. |
| Correct-looking output with status 2 | Partial successful search | Reject candidate and preserve prior report. |
| More ERROR matches than expected | Message contains ERROR, case policy changed | Anchor to declared field; use parser for structured logs. |
| Different output order | Recursive traversal, threads, locale | Normalize comparison only where order immaterial; do not hide missing rows. |
| Unexpected status 124/126/127 | Timeout or unavailable/unexecutable command | Stop, check environment/version/admission; no privilege escalation. |
| `cmp` reports mismatch | Wrong scope, pattern, order or record content | Inspect small fixture and independent oracle; correct one cause and retest all negative cases. |
| Output already exists | Rerun in old workspace or destination collision | Do not overwrite; create a fresh authorized workspace. |
| Hash mismatch | Input changed since baseline | Reject, establish new explicitly authorized fixture; never regenerate baseline to conceal a change. |

Diagnostic sequence: reproduce with the smallest known synthetic input → inspect path and type → check command/version/locale → list intended scope → predict matches → run one command with stderr separate → capture status → compare exact expected output → rerun negative cases. A good search report is a decision supported by evidence, not just output formatting.

## 8. Deliverables, acceptance criteria and evidence

Retain `evidence/versions.txt`, `input.sha256`, `previous.sha256`, NUL inventories, each `.command`, `.status`, `.out`, `.err`, `rg-coverage.txt`, manual expected outputs and verified `output/search-report.txt`; also retain the independent exercise evidence in its separate workspace. Add a short learner-authored explanation with the following template (no real tokens or personal paths).

```text
Lab / attempt ID:
Purpose and authorized scope:
Environment, shell, utility versions, locale:
Input file inventory and hashes:
Search policy and pattern choice:
Predicted scope / match lines / counts / status:
Actual stdout / stderr / exit status (relative evidence paths):
Differences and diagnosis:
Independent golden output and comparison result:
Original input and previous report hash checks:
Resource and cleanup boundary:
Native rg execution status:
Independent variation and result:
Remaining limitations, remediation and next attempt:
Learner acceptance: pending / pass / fail (justify each gate)
```

| Mandatory gate | Evidence required | Disposition if missing |
|---|---|---|
| Authorization and scope | non-root, private path, explicit allowed files, no link traversal | Stop; safety veto |
| Prediction and selection | exact line identities, literal/regex distinction, case/inversion/anchors | Revisit lessons 04–06 |
| Scope reconciliation | rg inventory matrix and matching result comparisons | Missing rg = pending, not pass |
| Status classification | normal/no-match/missing/bad regex/mixed error; stderr separate | Reject incomplete report |
| Correctness | exact manual oracle and count reconciliation | Reject incorrect or incomplete output |
| Integrity and output safety | unchanged input hashes, prior report unchanged, no overwrite | Safety veto |
| Independent transfer | fresh corpus, new commands and one changed fixture | Pending until independently executed |
| Documentation | versions, commands, observed results, failures, limits | Remediate before acceptance |

Proposed score: conceptual reasoning 20%, command selection 20%, scope and status diagnosis 25%, correctness/integrity evidence 25%, independent explanation 10%. Suggested threshold >= 80%, at least 70% in each category, and all mandatory gates. No score compensates for unauthorized search, leaked data, hidden errors, incorrect output or untested required native rg skills. Author execution verifies bounded examples only. Learner acceptance remains pending until actual guided and independent work is reviewed.

### Mastery questions

Answer without commands first, then verify on the independent fixtures. Why can a matching regex select a different set than a literal search? Why does `grep -v` invert line selection, not individual words? Why is `grep -c` not occurrence count? Why can rg default scope omit relevant files? Why is `.ignore` not a security boundary? How does a missing file change the interpretation of a visible match? What does a passing hash prove and not prove? When is an empty report valid? Why must a log message containing ERROR not automatically count as an error event? What exactly changes when the search root or locale changes?

## 9. Industry relevance and downstream handoff

Software engineers use bounded literal and regex searches for TODOs, deprecations and diagnostics; DevOps/SRE engineers triage authorized logs with explicit time and severity semantics; data engineers verify extract scope and distinguish empty data from failed acquisition; MLOps and AI infrastructure engineers correlate sanitized inference errors and preserve evidence without dumping prompts or credentials. An efficient search is useful only if its scope, input format and result completeness are known. Production systems add access control, structured parsers, indexing, telemetry and audit requirements beyond this lab.

Carry the search report, scope matrix, status matrix and independent fixture evidence to Lab 02 (synthetic redaction), Lab 04 (safe bulk search), Lab 07 (compressed logs), Lab 08 (failure evidence), and the final inference-log project. Do not reuse a plain-text severity regex for JSONL without a format-aware parser. Do not proceed solely because the reference checks passed; close your own mastery gates.

## 10. Technical source register

Research consulted 2026-12-06. Source links are provided for independent checking. Use installed-version help/man pages first; retrieved online pages may describe a newer release. Claims are limited to relevant concepts and local execution; this is targeted corroboration, not full source audit.

| ID | Reference | Coverage / retrieval |
|---|---|---|
| S1 | [GNU grep Linux manual](https://man7.org/linux/man-pages/man1/grep.1.html) | Opened: selection options, recursion, exit status, quiet-mode caveat. |
| S2 | [POSIX grep manual mirror](https://www.man7.org/linux/man-pages/man1/grep.1p.html) | Opened: portable selection semantics, pattern arguments and status conventions. |
| S3 | [GNU grep manual: Exit Status](https://www.gnu.org/software/grep/manual/html_node/Exit-Status.html) and [Matching Control](https://www.gnu.org/software/grep/manual/html_node/Matching-Control.html) | Direct retrieval failed; S1/S2 and installed grep tests support the relevant claims. Not counted as retrieved verification. |
| S4 | [Debian trixie ripgrep manual](https://manpages.debian.org/trixie/ripgrep/rg.1.en.html) | Opened: explicit paths, `--files`, ignore rules, glob overrides, regex and exit status. |
| S5 | [Upstream ripgrep guide](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md) | Opened: automatic filtering, hidden files, `.ignore`, binary and symlink caveats. Current upstream guide, not pinned to 14.1.1. |
| S6 | [Debian trixie findutils manual](https://manpages.debian.org/trixie/findutils/find.1.en.html) | Opened: physical traversal, NUL paths, shell glob quoting. |
| S7 | [GNU Findutils unusual characters](https://www.gnu.org/software/findutils/manual/html_node/find_html/Unusual-Characters-in-File-Names.html) | Search extract: NUL-delimited filenames. |
| S8 | [Debian trixie Bash manual](https://manpages.debian.org/trixie/bash/bash.1.en.html) | Search extract: pipeline status and pipefail; confirmed using Bash execution. Direct GNU pipeline chapter failed retrieval. |
| S9 | [Debian trixie wc manual](https://manpages.debian.org/trixie/coreutils/wc.1.en.html) | Search extract: newline, word and byte counts. |

| S10 | [Debian trixie cmp manual](https://manpages.debian.org/trixie/diffutils/cmp.1.en.html) | Search extract: byte comparison and status. |
| S11 | [Debian trixie timeout manual](https://manpages.debian.org/trixie/coreutils/timeout.1.en.html) | Search extract: wrapper status. |
| S12 | [Debian trixie ln manual](https://dyn.manpages.debian.org/trixie/coreutils/ln.1.en.html) | Search extract: target directory option; collision behavior tested locally. |
| S13 | [Debian bullseye sha256sum manual](https://manpages.debian.org/bullseye/coreutils/sha256sum.1.en.html) | Search extract: digest utility; version-specific check behavior tested with 9.7. |

Corroboration pairs: GNU grep vs POSIX for common options; version-relevant Debian rg manual vs upstream guide; find manual vs GNU filename guidance; Bash documentation plus local status tests. Local `--help` / version checks supplement source evidence. No new software was installed. GNU `ln -T`, `sha256sum --status`, `cmp` and timeout are reused upstream commands; check local help before executing. GNU cmp returns 0 for equality, 1 for differing bytes, 2 for trouble [S10–S13]. No full portability or standards conformance audit was conducted.

## 11. Authoring execution evidence and correction review

Reference environment: Debian GNU/Linux 13, Bash 5.2.37, GNU grep 3.11, ripgrep 14.1.1, GNU findutils 4.10.0 and GNU Coreutils 9.7. The author extracted the ten actual Markdown Bash blocks, syntax-checked each, and executed them in sequence in a temporary directory owned by UID 65534, with restricted PATH, fresh HOME, LC_ALL=C, no shell startup files, and a 40-second outer harness timeout. No package installation, production paths or external network access occurred during execution. All eight regular fixture inputs total 245 bytes, including the outside-scope sentinel. All ten blocks exited successfully; each contained explicit assertions. Expected stdout summaries were compared to the recorded results; individual search outputs were independently checked by `cmp` or expected-empty predicates. No unexpected stderr escaped the harness; the deliberate errors were captured separately by the blocks.

| Block | Actual bounded result | Review |
|---|---|---|
| G01 | Workspace created; 8 hashes and one synthetic symlink | Pass |
| G02 | Seven regular paths matched NUL oracle; main log 3 LF, 51 bytes | Pass |
| G03 | Literal 1, regex 2, escaped 1, dash-leading no match | Pass |
| G04 | TODO 2/3 case-sensitive/insensitive; inverse 1; log ERROR 2; repeated-line vs occurrences 1/2 | Pass |
| G05 | Substring 2, strict-level 1, folded level 2; expected statuses 0/1/2/2/2 | Pass |
| G06 | Explicit 3 and recursive 5 matches; exact outputs and symlink excluded | Pass |
| G07 | Candidate counts 2/4/3/5; exact paths matched | Pass |
| G08 | TODO counts 3/4/4/5; explicit hidden/ignored matches; no-match/missing/invalid regex | Pass |
| G09 | Manual golden report matched; wrong candidate rejected; destination collision refused; previous report unchanged | Pass |
| G10 | 8/8 input hashes; previous report hash, symlink and inventory verified; 35 status files | Pass |

### Actual per-command status register

| Case | Observed exit status | Stdout/stderr gate |
|---|---:|---|
| `anchored` | 0 | Expected output and diagnostic-presence checks passed |
| `case-fold` | 0 | Expected output and diagnostic-presence checks passed |
| `case-sensitive` | 0 | Expected output and diagnostic-presence checks passed |
| `dash` | 1 | Expected output and diagnostic-presence checks passed |
| `escaped` | 0 | Expected output and diagnostic-presence checks passed |
| `explicit` | 0 | Expected output and diagnostic-presence checks passed |
| `grouped` | 0 | Expected output and diagnostic-presence checks passed |
| `invalid-regex` | 2 | Expected output and diagnostic-presence checks passed |
| `inverse` | 0 | Expected output and diagnostic-presence checks passed |
| `line-count` | 0 | Expected output and diagnostic-presence checks passed |
| `literal` | 0 | Expected output and diagnostic-presence checks passed |
| `missing` | 2 | Expected output and diagnostic-presence checks passed |
| `no-match` | 1 | Expected output and diagnostic-presence checks passed |
| `occurrences` | 0 | Expected output and diagnostic-presence checks passed |
| `partial` | 2 | Expected output and diagnostic-presence checks passed |
| `recursive` | 0 | Expected output and diagnostic-presence checks passed |
| `regex` | 0 | Expected output and diagnostic-presence checks passed |
| `repeated-line` | 0 | Expected output and diagnostic-presence checks passed |
| `rg-both` | 0 | Expected output and diagnostic-presence checks passed |
| `rg-both-files` | 0 | Expected output and diagnostic-presence checks passed |
| `rg-default-files` | 0 | Expected output and diagnostic-presence checks passed |
| `rg-empty` | 1 | Expected output and diagnostic-presence checks passed |
| `rg-explicit-hidden` | 0 | Expected output and diagnostic-presence checks passed |
| `rg-explicit-ignored` | 0 | Expected output and diagnostic-presence checks passed |
| `rg-hidden` | 0 | Expected output and diagnostic-presence checks passed |
| `rg-hidden-files` | 0 | Expected output and diagnostic-presence checks passed |
| `rg-invalid` | 2 | Expected output and diagnostic-presence checks passed |
| `rg-missing` | 2 | Expected output and diagnostic-presence checks passed |
| `rg-noignore` | 0 | Expected output and diagnostic-presence checks passed |
| `rg-noignore-files` | 0 | Expected output and diagnostic-presence checks passed |
| `rg-normal` | 0 | Expected output and diagnostic-presence checks passed |
| `severity` | 0 | Expected output and diagnostic-presence checks passed |
| `severity-fold` | 0 | Expected output and diagnostic-presence checks passed |
| `substring` | 0 | Expected output and diagnostic-presence checks passed |
| `whole-line` | 0 | Expected output and diagnostic-presence checks passed |

Totals: 35/35 search/inventory case checks (27 status-0, 3 status-1, 5 status-2); 10/10 syntax checks and 10/10 guided blocks passed in the native-tool environment. Counts are nested evidence categories, not additive independent test totals. No-match and errors were intentional cases with expected statuses. The separate no-rg simulation used an allowlisted PATH excluding rg, without uninstalling anything: all ten blocks completed, 22 GNU grep cases passed, both native rg exercise blocks printed pending and the coverage ledger recorded `native rg: PENDING`. This is not a native rg mastery pass in that simulation.

An independently written non-root reference harness checked the independent exercise's answer key in a new private workspace: 23 assertions passed (seven main/helper selections, eight scope-count checks, five log/ID checks, two mixed-error checks for grep and rg, and one unterminated-line check). This validates the proposed answer key, not the learner's independent implementation. The mixed rg search actually emitted three lines and returned 2; the table in §5 labels that case documented for the guided blocks, and it is additionally observed here. The no-final-LF test confirmed `wc -l` = 0 while `grep -c` = 1. No real permission denial, timeout, binary scanning, races or large-scale performance tests were conducted. The timeout is a wrapper and not a complete resource sandbox.

### Correction and re-review

The initial run exposed an incorrect predicted number of case-evidence files (36 rather than 35, and 23 rather than 22 for no-rg). Reconciled by enumerating all case IDs; corrected G10, expanded the admission command list and added an explicit wrong-candidate comparison and partial-search status check before collision testing. Re-ran the ten actual blocks, syntax checks, no-rg fallback and independent oracle; all passed. Verified arithmetic independently: 14+17+20=51 bytes, 3+1=4 lines, 2/4=50%, 2/3≈66.67%, and the proposed time range 135–165 minutes. The 20 already-present lesson files (20–39) were hashed before creation and checked after; 20/20 unchanged. No evidence of earlier lesson-body content or learner performance is invented. Author checks are bounded; acceptance and unconditional freeze remain conditional.


## 12. Mandatory review register and freeze status

All 76 criteria from the attached module-level prompt are enumerated below, adapted to the single-lab scope. **Verified** means a specific structural comparison; **Bounded pass** means selected author checks passed; **Addressed** means reviewed guidance, not exhaustive validation; **Conditional** means unresolved verification; **Outside** means owned by another file and not approved here. Module-wide coverage is not inferred from one lab. Learner mastery is separately pending.

| # | Original review criterion | Lab review status | Basis / scope |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | §§1–12; exact upstream revision and exhaustive checks outstanding |
| 2 | Curriculum alignment | Conditional | §1 exact target tree; earlier bodies unavailable |
| 3 | Project tree coverage | Verified | §1 exact 59-file target subtree; one lab generated |
| 4 | Topic completeness | Addressed | §§2–8; bounded lab scope |
| 5 | Technical accuracy | Conditional | §§2–11; selected behaviors tested, not exhaustive |
| 6 | Source verification | Conditional | §10; direct pages unavailable and targeted corroboration only |
| 7 | Learning sequence | Addressed | §§1,4,6 progressive practice |
| 8 | Beginner accessibility | Addressed | §§1–4 beginner explanations and predictions |
| 9 | Technical depth | Addressed | §§2–7 applied scope/status depth |
| 10 | Text and binary data accuracy | Addressed | §§2–3 ASCII/LF and binary boundary |
| 11 | Character encoding accuracy | Addressed | §§2–3 ASCII fixture; Unicode depth elsewhere |
| 12 | Data-volume calculation accuracy | Bounded pass | G02 and §11 calculations |
| 13 | Large-file inspection | Bounded pass | G02 preview; no large-file benchmark |
| 14 | Grep accuracy | Bounded pass | G03–G06 and §11 |
| 15 | Regular expression accuracy | Bounded pass | G03–G05 fixed ERE corpus; not engine conformance |
| 16 | Shell quoting accuracy | Bounded pass | G03/G06 quoted pattern and path |
| 17 | Ripgrep accuracy | Bounded pass | G07–G08 native rg |
| 18 | Field-extraction accuracy | Addressed | §6 request field extraction; lesson 08 owns depth |
| 19 | Dataset combination accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 20 | Sorting accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 21 | Locale-dependent behavior | Addressed | §§2–3 LC_ALL=C; no locale matrix |
| 22 | Deduplication accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 23 | Character transformation | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 24 | Sed accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 25 | Safe file editing | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 26 | AWK processing accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 27 | AWK transformation accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 28 | Aggregation accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 29 | Bulk-processing accuracy | Addressed | G02 inventory; bulk processing elsewhere |
| 30 | Filename-handling safety | Bounded pass | G02/G06 space-safe path and NUL inventory |
| 31 | Stream splitting and formatting | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 32 | Binary inspection accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 33 | Encoding-conversion accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 34 | Base64 accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 35 | Line-ending normalization | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 36 | CSV and TSV accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 37 | Structured CSV parsing | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 38 | JSON format accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 39 | Jq processing accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 40 | JSONL processing accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 41 | YAML processing accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 42 | Yq implementation compatibility | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 43 | Compressed-stream processing | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 44 | Log-processing accuracy | Bounded pass | G04/G05 and §6 simple severity/ID grammar |
| 45 | Data-validation accuracy | Bounded pass | G05/G09 output and input contract |
| 46 | Data-transformation correctness | Bounded pass | G09 golden report; no general transformation |
| 47 | Streaming and memory behavior | Addressed | §2 bounded fixture; lesson 35 owns memory |
| 48 | Pipeline failure handling | Bounded pass | G05 partial results/status; full pipeline lessons 36 and Lab 08 |
| 49 | Safe output publication | Bounded pass | G09 non-overwriting publication; no crash durability |
| 50 | Idempotency and reproducibility | Addressed | §§4,8 reproducible evidence; lessons 37–39 deeper guarantees |
| 51 | Large-data processing | Outside | Large-data sorting and resource benchmarking belong to lesson 38 |
| 52 | Data provenance accuracy | Addressed | G01/G10 provenance baseline and evidence; lesson 39 depth |
| 53 | Data-integrity verification | Bounded pass | G09/G10 exact output and input hashes |
| 54 | ETL project accuracy | Outside | ETL project separately scheduled |
| 55 | ML dataset profiling | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 56 | AI inference log-analysis project | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 57 | Command and pipeline verification | Bounded pass | §11 extracted blocks and independent corpus |
| 58 | Platform compatibility | Conditional | §3 compatibility limits; only one native environment |
| 59 | Troubleshooting methodology | Addressed | §7 diagnostic workflow |
| 60 | Evidence integrity | Addressed | §§4,6,11 author vs learner evidence |
| 61 | Practical applicability | Addressed | §§4,6,9 practical relevance |
| 62 | Practical safety and accessibility | Conditional | §3 non-root limits; isolation not exhaustive |
| 63 | Data protection | Bounded pass | G09–G10 integrity and collision |
| 64 | Security and privacy | Addressed | §3 synthetic scope, no credentials |
| 65 | Redaction correctness | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 66 | Resource and cost awareness | Addressed | §3 conservative resource budget; no profiling |
| 67 | Laboratory coverage | Addressed | This lab only; other labs separately scheduled |
| 68 | Practical project coverage | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 69 | Supporting document coverage | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 70 | Prerequisite management | Conditional | §1 admission; learner prerequisites not assessed |
| 71 | Scope management | Addressed | §1 scope boundaries |
| 72 | Learning outcomes | Addressed | §1.2 outcomes |
| 73 | Assessment coverage | Addressed | §§6,8 independent exercise and mastery rubric |
| 74 | Industry relevance | Addressed | §9 applications and limits |
| 75 | Structural consistency | Verified | §1 exact path/tree and prior-file hashes |
| 76 | Objective fulfillment | Conditional | §12 learner acceptance and freeze blockers |

**Final status:** reviewed laboratory candidate, not unconditionally frozen. The exact named upstream `(2)` revision, earlier lesson bodies, exhaustive multi-source corroboration, cross-platform behavior, comprehensive resource isolation and learner execution remain unresolved. Direct GNU grep and Bash chapter retrieval failed; other authoritative manuals and local results support bounded examples. Missing native rg on the learner's machine is an additional gate, even though the author reference environment has rg. No actual production repository, secret, log or cloud environment was accessed. The synthetic fixture corpus, test helper, resource budgets, report contract and scoring rubric were selected by the author. Reconcile source revisions and complete remaining checks before unconditional approval; no unauthorized changes to earlier files. Proceed to Lab 02 only after the learner's required gates are satisfied.

**Next scheduled file (41/59):** `Labs/02-regex-and-sed-redaction-on-synthetic-data.md` (subject to outstanding freeze requirements).
