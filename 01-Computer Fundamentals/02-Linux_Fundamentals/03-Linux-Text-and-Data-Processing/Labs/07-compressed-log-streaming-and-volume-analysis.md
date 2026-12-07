# Lab 07 — Compressed-log streaming and volume analysis

**Discipline / stage:** `01-Computer Fundamentals/` → `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/` → `Labs/`  
**File:** `07-compressed-log-streaming-and-volume-analysis.md`  
**Scheduled position:** 46/59 (seventh of eight labs).  
**Version:** 1.0 — reviewed laboratory candidate; unconditional freeze withheld.  
**Suggested learning time:** 150–175 minutes, excluding remediation.  
**Level:** Beginner reinforcement → independent reliability-aware practical work.

## 1. Purpose, prerequisites and scope

The supplied module roadmap (§5, Labs/07, lines 1319–1328) requires a three-line log with two ERROR events, gzip and optional Zstandard copies, a truncated copy, compressed and uncompressed byte counts, full-stream status checks, error counts, bounded workloads, failure recovery and an independent fixture. This laboratory implements that scope. The original prompt requires safe practical work, source verification, evidence, review and remediation. The normalized module tree matches across `03-Linux-Text-and-Data-Processing(2).md`, `Pasted text(20261204-222516).txt` and `Computer_Fundamentals(20261204-222049).md` (59 Markdown files; 12 child directories). The exact older `Computer_Fundamentals(2).md` revision named by the prompt is unavailable; bodies of Lessons 01–19 are not available here. Completion of a file does not prove learner mastery.

| Reused topic | Entry check (answer without AI or copied commands) |
|---|---|
| Lessons 02–03 | Distinguish `wc -c` from `wc -l`; explain why a preview is not a full scan. |
| Lesson 04 and Lab 01 | Explain `grep -c`, anchored severity and exit statuses 0/1/2. |
| Lesson 32 | Explain codec, gzip member, Zstandard frame, integrity test and decoder selection. |
| Lesson 33 | Distinguish error events from failed requests; explain why message text is not severity. |
| Lesson 35 | Explain bounded buffering versus retained application state. |
| Lessons 34, 36–39 | Explain record contract, pipefail, stage statuses, staging and trusted checksums. |
| Modules 01–02 | Use quoting, private directories, permissions and a Bash terminal. |

Remediate any failed entry check in the owning lesson before advancing. Lesson 32 and Lab 07 share a fixture deliberately; here the emphasis is independent prediction, execution, diagnosis and evidence, not re-teaching codec internals. This lab precedes Lab 08's fuller publication workflow and Project 03's structured AI inference log analysis. No real logs, credentials, cloud compute, archive extraction, installation or root access. No timestamp parsing: the simple grammar below is intentionally narrower than real logs.

**Learning outcomes:** select a compatible decoder; measure compressed and raw bytes; calculate compression ratio and savings; count severity records using a full scan; distinguish a valid no-match from a failed read; demonstrate late corruption; implement a bounded stage with an independent oracle; preserve prior output and input integrity; independently repeat the process on a different synthetic corpus. Provide evidence, not just screenshots or claims.

## 2. Preparation and contract

### 2.1 Model of the workflow

```text
known log bytes -> compressor -> immutable compressed fixture
                                      |
                 +--------------------+---------------------+
                 |                                          |
           full stream scan                           bounded decoder
           wc / grep / awk                           cap + 1 sentinel
           statuses + oracle                         private candidate
                 |                                          |
                 +---------- compare expected bytes --------+
                             validate grammar / report
                             verify original hashes
                             publish NEW verified report
                 failure -> stop; keep old report; clean candidate
```

The left branch demonstrates streaming with no full decoded disk copy, using only known small fixtures. The right branch makes a bounded private copy to enforce the byte limit and compare it against a trusted synthetic raw oracle. It is not a claim of constant-space end-to-end processing. A pipe's capacity does not limit total output or decoder memory. A decoder can emit bytes before checking a trailer. Even `gzip -t` or `zstd -t` consumes decoding resources; use those commands only on known bounded fixtures. [S01–S04, S06–S07]

| Contract | Rule |
|---|---|
| Scope | Ordinary user, private fresh workspace, fixed synthetic filenames; no concurrent writers or arbitrary external inputs. |
| Codec | Explicit gzip or zstd choice. Require initial magic `1f8b08` or `28b52ffd`; reject symlinks and plain text. Magic is a clue, not full format validation. Zstd CLI may support other codecs; mixed-format classification is outside scope. |
| Compressed size | 1–4096 bytes per fixture. |
| Decoded size | 1–4096 bytes, plus one sentinel byte allowed in a rejected private candidate. |
| Text | ASCII, every record ends LF; exact single-space delimiters. Each record matches `^(INFO|ERROR) req-[0-9]+ [a-z]+$`. No blank lines, CR, NUL, unknown level, extra fields or trailing spaces. |
| Record semantics | Every row counts as an event. Repeated request identifiers permitted; no claim about unique requests or outcomes. |
| Decoder budget | 5 s timeout with 1 s kill-after; Zstandard `-M8MiB` limits decoder window-related memory, not total RSS. No general CPU/disk quota. |
| Expected input | Separate trusted raw fixture, known count and byte budget; verify raw bytes independently of decoder and report. |
| Report | Fixed TSV keys `events`, `INFO`, `ERROR`, `raw_bytes`; independently authored reference per dataset. Compression sizes and ratios recorded separately, because they depend on encoder/version. |
| Publication | Create only a new output pathname, in same private filesystem; reject collisions; retain prior output. No durability or multi-file transaction claim. |

The maximum decoded disk candidate is 4097 bytes. Allow at least 1 MiB free scratch for the entire small lab (planning budget, not a quota); verify `df -Pk .` and do not continue on constrained storage. All data is synthetic. Do not run these procedures on unknown compressed files; production needs verified origin, real isolation, workload quotas, safe handling of secrets, retention and a proper log parser. No universal throughput or compression-ratio guarantee.

### 2.2 Predictions — calculate before execution

Guided fixture (all three lines LF-terminated):

```text
INFO req-1 ok
ERROR req-2 rate
ERROR req-3 timeout
```

Line sizes including LF are 14, 17 and 20 bytes respectively: total 51 bytes; 3 LF characters = 3 records under this grammar; INFO = 1; ERROR = 2. Error-event proportion = 2/3 × 100 = 66.67%. The number of ERROR events is not a request failure rate. All request IDs happen to differ in this fixture, but a later concatenated stream may repeat IDs.

Let R be decoded bytes and C compressed bytes. Compression ratio = R/C (e.g. 1000/250 = 4:1); savings = (1 − C/R) × 100 (75%). A 51-byte file compressed to 65 bytes would have a ratio of 0.7846:1 and savings of −27.45%, i.e. 27.45% expansion. These are hypothetical example numbers, not measured results. Ratio and savings are undefined if their respective denominator is zero; this contract excludes zero-byte data. Bytes are not filesystem allocation, memory usage or network billing. For a 100 GiB archive at hypothetical 4:1, decoded volume is 400 GiB; materialization needs separate space, whereas streaming may avoid the full raw disk copy but still costs CPU and I/O. Never extrapolate this lab's tiny compression sizes to that scenario.

### 2.3 Admission and procedure

Run B01–B10 in one **dedicated, non-root Bash session**, in order. Never run from a production shell. Each block has expected output and a stop condition. On unexpected failure stop; do not disable checks. GNU options and Bash arrays are implementation-specific. If gzip or Bash is absent, defer the lab; if zstd is absent, use the gzip path only and record native Zstandard exercises pending. The reference suite below uses both codecs; no automatic installation. Record the exact installed versions before processing. Commands are safe only in the declared fresh workspace. The helper scripts are supplied infrastructure, not Python prerequisites. The authoring environment has both codecs.

## 3. Guided practical work

### B01 — setup and fixed independent oracles

The expected report is written from the hand calculation rather than generated by the same AWK pipeline. The independent corpus and expected values appear later in §5. The truncated fixtures are produced from copies; original files are never modified. `gzip -n` avoids original filename/time metadata; compression bytes may still differ across builds. `zstd --check` explicitly requests a frame checksum.

<!-- execution-block: B01 -->
```bash
if [[ $(id -u) == 0 ]]; then printf 'Non-root session required\n' >&2; exit 1; fi
set -euo pipefail
umask 077
export LC_ALL=C
unset GZIP ZSTD_CLEVEL ZSTD_NBTHREADS ZSTD_MEMORY GREP_OPTIONS
for t in gzip zcat zgrep grep awk wc cmp head sha256sum timeout od tr mktemp ln python3 cat cp mkdir rm find sort df xargs rmdir readlink bash; do
    command -v "$t" >/dev/null || exit 1
done
have_zstd=0
if command -v zstd >/dev/null && command -v zstdcat >/dev/null; then have_zstd=1; fi
lab=$(mktemp -d "${TMPDIR:-/tmp}/compressed-lab07.XXXXXXXX")
cd -- "$lab"
mkdir input expected output scratch scripts evidence
printf 'INFO req-1 ok\nERROR req-2 rate\nERROR req-3 timeout\n' > input/log.txt
printf 'INFO req-1 ok\nERROR req-2 rate\nERROR req-3 timeout\n' > expected/log.raw
printf 'events\t3\nINFO\t1\nERROR\t2\nraw_bytes\t51\n' > expected/log.tsv
printf 'INFO req-4 ready\n' > input/quiet.txt
printf 'INFO req-4 ready\n' > expected/quiet.raw
printf 'events\t1\nINFO\t1\nERROR\t0\nraw_bytes\t17\n' > expected/quiet.tsv
printf 'INFO req-8 error\nINFO req-9 ready\nERROR req-8 retry\nINFO req-8 done\n' > input/independent.txt
printf 'INFO req-8 error\nINFO req-9 ready\nERROR req-8 retry\nINFO req-8 done\n' > expected/independent.raw
printf 'events\t4\nINFO\t3\nERROR\t1\nraw_bytes\t68\n' > expected/independent.tsv
printf 'ERROR req-1 bad' > input/no-lf.txt
printf 'ERROR req-1 bad extra\n' > input/malformed.txt
printf 'WARN req-1 bad\n' > input/unknown.txt
printf 'INFO req-1 ok\n\n' > input/blank.txt
printf 'INFO req-1 o\000k\n' > input/nul.txt
: > input/empty.txt
awk 'BEGIN {for(i=0;i<256;i++) print "INFO req-1 abcd"}' > input/limit.txt
awk 'BEGIN {for(i=0;i<257;i++) print "INFO req-1 abcd"}' > input/over.txt
cp -- input/limit.txt expected/limit.raw
printf 'events\t256\nINFO\t256\nERROR\t0\nraw_bytes\t4096\n' > expected/limit.tsv
for name in log quiet independent no-lf malformed unknown blank nul empty limit over; do
    gzip -n -c -- "input/$name.txt" > "input/$name.gz"
    if ((have_zstd)); then zstd -q --check -c -- "input/$name.txt" > "input/$name.zst"; fi
done
head -c -1 input/log.gz > input/bad.gz
cat input/log.gz input/log.gz > input/multi.gz
cp -- input/log.txt input/plain.gz
ln -s log.gz input/link.gz
if ((have_zstd)); then
    head -c -1 input/log.zst > input/bad.zst
    cat input/log.zst input/log.zst > input/multi.zst
    cp -- input/log.txt input/plain.zst
    cp -- input/log.zst input/wrong.gz
    cp -- input/log.gz input/wrong.zst
fi
# Snapshot only regular input/oracle files; the symlink is tested separately.
find input expected -type f -print0 | sort -z | xargs -0 -r sha256sum > evidence/original.sha256
printf 'setup=ready\n'
```

Expected stdout: `setup=ready`. The learner records `gzip --version`, `zgrep --version`, `zstd --version` (if available), `bash --version`, `wc --version`, `awk -W version` and `df -Pk .` in their evidence. No need to publish absolute paths or full environment contents. `head -c -1` is GNU-specific; it removes the last byte from a new copy only. B01's oracle for the boundary dataset uses the uncompressed fixture directly; its report is calculated independently (256 × 16 bytes).

### B02 — full gzip scans and semantic count

Predict both the count and the stage statuses. All commands below operate only on the known 51-byte fixture or its controlled quiet variant. `zcat` writes decoded bytes to stdout, not a decompressed file. `zgrep` invokes search on decoded data. `grep -c` counts matching lines; anchoring selects the level rather than arbitrary text. `cmp` verifies all bytes on equal input. A mismatch can terminate comparison early; it is never an integrity pass.

<!-- execution-block: B02 -->
```bash
gzip -t -- input/log.gz
zcat -- input/log.gz | cmp - expected/log.raw
printf 'raw-bytes='; zcat -- input/log.gz | wc -c
printf 'lines='; zcat -- input/log.gz | wc -l
printf 'errors='; zgrep -c -E '^ERROR ' input/log.gz
zcat -- input/log.gz | awk '{n++; level[$1]++} END {printf "events=%d INFO=%d ERROR=%d\n", n, level["INFO"], level["ERROR"]}'
if zgrep -c -E '^ERROR ' input/quiet.gz > scratch/quiet.count; then rc=0; else rc=$?; fi
[[ $rc == 1 && $(cat scratch/quiet.count) == 0 ]]
printf 'quiet-errors=0 status=%s\n' "$rc"
```

Expected stdout:

```text
raw-bytes=51
lines=3
errors=2
events=3 INFO=1 ERROR=2
quiet-errors=0 status=1
```

Do not use `|| true` to suppress all failures. A search with zero matching records is valid only if the decoder and other stages succeeded. `zgrep` status handling is tested for GNU gzip; other implementations may differ. [S01,S05]

### B03 — native Zstandard streaming and format caveats

Zstandard is optional in the roadmap but native verification is required to claim mastery of its commands. `zstdcat` may use forced/pass-through behavior; explicit `--no-pass-through` helps refuse uncompressed data. Do not assume `zgrep` handles .zst. Use explicit `zstdcat` and `grep` on the known fixture. The `-M8MiB` setting is a decoder-specific memory control, not process isolation. [S02–S04]

<!-- execution-block: B03 -->
```bash
if ((have_zstd)); then
    zstd -q -t -M8MiB -- input/log.zst
    zstdcat --no-pass-through -M8MiB -- input/log.zst | cmp - expected/log.raw
    printf 'zstd-bytes='; zstdcat --no-pass-through -M8MiB -- input/log.zst | wc -c
    printf 'zstd-lines='; zstdcat --no-pass-through -M8MiB -- input/log.zst | wc -l
    printf 'zstd-errors='; zstdcat --no-pass-through -M8MiB -- input/log.zst | grep -c -E '^ERROR '
    if zstdcat --no-pass-through -M8MiB -- input/quiet.zst | grep -c -E '^ERROR ' > scratch/zquiet.count; then
        st=("${PIPESTATUS[@]}")
    else
        st=("${PIPESTATUS[@]}")
    fi
    [[ ${st[*]} == '0 1' && $(cat scratch/zquiet.count) == 0 ]]
    printf 'zstd-quiet=0 stages=%s\n' "${st[*]}"
else
    printf 'zstd=pending\n'
fi
```

Native expected: `zstd-bytes=51`, `zstd-lines=3`, `zstd-errors=2`, `zstd-quiet=0 stages=0 1` on separate lines. Fallback expected: `zstd=pending`. `PIPESTATUS` must be captured as the first command in both branches (Lesson 36). A nonzero pipeline can represent a valid empty result only after checking each stage. `grep -q`, `head` and other early-stopping consumers are not complete integrity checks.

### B04 — actual volume and compression calculations

`wc -c` on a compressed file measures its stored logical bytes; on decoded stdout measures raw bytes. Use full successful pipeline and the known oracle; do not trust a metadata listing for an arbitrary stream. Record measurements from your own build. `awk` computes the ratio and savings with explicit denominators; locale C fixes decimal formatting. The report captures actual values, not expected values copied from text.

<!-- execution-block: B04 -->
```bash
r=$(wc -c < expected/log.raw)
[[ $r == 51 ]]
for codec in gz zst; do
    if [[ $codec == zst ]] && ((!have_zstd)); then continue; fi
    c=$(wc -c < "input/log.$codec")
    ((c>0))
    awk -v codec="$codec" -v r="$r" -v c="$c" 'BEGIN {printf "%s\t%d\t%d\t%.4f\t%.2f\n",codec,r,c,r/c,100*(1-c/r)}' > "evidence/$codec.volume.tsv"
    cat "evidence/$codec.volume.tsv"
done
```

Expected format (tab-separated): `codec raw_bytes compressed_bytes ratio savings_percent`. Raw must be 51 for both. Compressed size, ratio and savings are environment-dependent. Authoring observations appear in §7. Independently recompute the two ratios and savings from your measured byte sizes and explain negative values. Do not compare codecs based on this tiny fixture.

### B05 — corruption, previews and concatenation

Truncation removes the final byte of a separate copy. Observe whether the producer can still emit expected bytes before failing. `gzip -t` and `zstd -t` run only on these small known inputs. A full consumer `wc` may succeed despite decoder failure. Test the per-stage vector, not only the visible count. Concatenated members/frames yield two copies of the log, i.e. 102 bytes and six lines; no separator is inserted automatically. `gzip -l` can report only the last member's uncompressed size; do not use it as the oracle for concatenated data. [S01,S02]

<!-- execution-block: B05 -->
```bash
if gzip -t -- input/bad.gz 2> scratch/gzip.test.err; then exit 1; else grc=$?; fi
if zcat -- input/bad.gz 2> scratch/gzip.decode.err | wc -l > scratch/bad.gzip.lines; then
    st=("${PIPESTATUS[@]}")
else
    st=("${PIPESTATUS[@]}")
fi
[[ $grc != 0 && ${st[0]} != 0 && ${st[1]} == 0 ]]
printf 'gzip-corruption=rejected lines=%s stages=%s\n' "$(cat scratch/bad.gzip.lines)" "${st[*]}"
if zgrep -c -E '^ERROR ' input/bad.gz > scratch/bad.zgrep.count 2> scratch/zgrep.err; then exit 1; else zgrc=$?; fi
[[ $zgrc != 0 && $zgrc != 1 ]]
printf 'zgrep-corruption=rejected status=%s count=%s\n' "$zgrc" "$(cat scratch/bad.zgrep.count)"
multi_bytes=$(zcat -- input/multi.gz | wc -c)
multi_lines=$(zcat -- input/multi.gz | wc -l)
[[ $multi_bytes == 102 && $multi_lines == 6 ]]
printf 'gzip-members=102-bytes,6-lines\n'
if ((have_zstd)); then
    if zstd -q -t -M8MiB -- input/bad.zst 2> scratch/zstd.test.err; then exit 1; else zrc=$?; fi
    if zstdcat --no-pass-through -M8MiB -- input/bad.zst 2> scratch/zstd.decode.err | wc -l > scratch/bad.zstd.lines; then
        st=("${PIPESTATUS[@]}")
    else
        st=("${PIPESTATUS[@]}")
    fi
    [[ $zrc != 0 && ${st[0]} != 0 && ${st[1]} == 0 ]]
    printf 'zstd-corruption=rejected lines=%s stages=%s\n' "$(cat scratch/bad.zstd.lines)" "${st[*]}"
    multi_bytes=$(zstdcat --no-pass-through -M8MiB -- input/multi.zst | wc -c)
    multi_lines=$(zstdcat --no-pass-through -M8MiB -- input/multi.zst | wc -l)
    [[ $multi_bytes == 102 && $multi_lines == 6 ]]
    printf 'zstd-frames=102-bytes,6-lines\n'
else
    printf 'zstd=pending\n'
fi
```

Expected structural results: both corruption tests reject, decoder nonzero and wc zero; zgrep error status greater than 1 in GNU build; concatenated streams produce exactly 102 bytes and 6 lines. Partial count and precise decoder statuses may vary. Authoring observations are recorded in §7. No partial output is published. A successful preview (e.g. `zcat input/log.gz | head -n 1`) is neither complete validation nor a stable SIGPIPE experiment; small producers can finish before early closure. Do not disable `pipefail` just to silence an unexpected failure.

## 4. Integrate a bounded, verified workflow

### B06 — implement candidate processing and explicit resource checks

This wrapper accepts only known fixture paths supplied by the learner, a codec choice, a separate raw oracle and a separate report oracle. No untrusted directory scanning. The cap+1 sentinel reads at most 4097 bytes into a private stage. A decoder can fail before the cap or be stopped by a full pipe; either failure is a rejection. Even if the decoder completes successfully and `head` returns zero, 4097 bytes must be rejected. Explicit grammar validation is independent of the AWK aggregator. A small Python byte checker is supplied to detect LF framing, NUL and invalid ASCII; it reads no more than the already bounded candidate. The oracle is not a dynamically regenerated checksum of the same output. `ln -T` creates a new hard link, rejecting an existing path, rather than replacing the prior report. The stage and output directories share the private filesystem. No concurrent access or crash guarantee.

<!-- execution-block: B06 -->
```bash
cat > scripts/grammar.py <<'PY'
import re, sys
from pathlib import Path
p = Path(sys.argv[1])
with p.open('rb') as f:
    data = f.read(4097)
if not 1 <= len(data) <= 4096 or not data.endswith(b'\n'):
    sys.exit(65)
for line in data[:-1].split(b'\n'):
    if re.fullmatch(rb'(INFO|ERROR) req-[0-9]+ [a-z]+', line) is None:
        sys.exit(65)
PY
cat > scripts/report.awk <<'AWK'
{ events++; count[$1]++; bytes += length($0)+1 }
END {
    printf "events\t%d\nINFO\t%d\nERROR\t%d\nraw_bytes\t%d\n", events, count["INFO"], count["ERROR"], bytes
}
AWK
cat > scripts/process.sh <<'SH'
#!/bin/bash
set -euo pipefail
export LC_ALL=C
umask 077
# Call only from the private lab root. All paths are controlled synthetic names.
[[ $# == 5 ]] || exit 64
codec=$1 src=$2 raw_oracle=$3 report_oracle=$4 dest=$5
[[ $src == input/* && $raw_oracle == expected/* && $report_oracle == expected/* && $dest == output/* ]] || exit 64
[[ -f $src && ! -L $src ]] || exit 65
[[ -f $raw_oracle && ! -L $raw_oracle && -f $report_oracle && ! -L $report_oracle ]] || exit 65
[[ ! -e $dest && ! -L $dest ]] || exit 73
c=$(wc -c < "$src") || exit 65
((c>=1 && c<=4096)) || exit 65
case $codec in
  gz) magic=$(od -An -N3 -tx1 -- "$src" | tr -d ' \n') || exit 65
      [[ $magic == 1f8b08 ]] || exit 65
      dec=(zcat);;
  zst) magic=$(od -An -N4 -tx1 -- "$src" | tr -d ' \n') || exit 65
       [[ $magic == 28b52ffd ]] || exit 65
       dec=(zstdcat --no-pass-through -M8MiB);;
  *) exit 64;;
esac
stage=$(mktemp -d scratch/stage.XXXXXXXX) || exit 74
cleanup() { rm -f -- "$stage/raw" "$stage/report"; rmdir -- "$stage"; }
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
if timeout --kill-after=1s 5s "${dec[@]}" -- "$src" | head -c 4097 > "$stage/raw"; then
    st=("${PIPESTATUS[@]}")
else
    st=("${PIPESTATUS[@]}")
fi
n=$(wc -c < "$stage/raw") || exit 74
if ((n>4096)); then printf 'reject: decoded budget\n' >&2; exit 66; fi
if [[ ${st[*]} != '0 0' ]]; then printf 'reject: decoder/sink stages %s\n' "${st[*]}" >&2; exit 67; fi
python3 scripts/grammar.py "$stage/raw" || exit 65
cmp -s -- "$stage/raw" "$raw_oracle" || exit 68
awk -f scripts/report.awk "$stage/raw" > "$stage/report" || exit 69
cmp -s -- "$stage/report" "$report_oracle" || exit 70
sha256sum --status -c evidence/original.sha256 || exit 71
ln -T -- "$stage/report" "$dest" || exit 73
SH
printf 'workflow=ready\n'
```

Expected stdout: `workflow=ready`. Exit codes here are lab policy, not universal command statuses. The path-prefix checks are guardrails for cooperative use only; they do not sanitize `..`, protect against race conditions or authorize arbitrary files. Do not pass anything except the explicitly listed synthetic paths. The immutable fixtures, scripts, oracle and original ledger must be under the same trusted control. A digest cannot establish authenticity if an attacker can replace both input and ledger. A timeout does not bound all resource use; production needs actual resource controls. Cleanup removes only owned candidate files. Unexpected cleanup failure must be investigated, not ignored. A hard link's visibility is not crash durability (Lesson 37).

### B07 — valid reports and independent comparisons

Predict the quiet report and the limit report before running. Exactly 4096 decoded bytes is accepted if the complete decode and all checks succeed. The 256 repeated IDs are events, not 256 unique requests. The reports have fixed order and counts. The `cmp` assertions outside the wrapper reinforce the independent golden comparison. No actual log materialization outside the bounded stage.

<!-- execution-block: B07 -->
```bash
for codec in gz zst; do
    if [[ $codec == zst ]] && ((!have_zstd)); then continue; fi
    for name in log quiet limit; do
        bash scripts/process.sh "$codec" "input/$name.$codec" "expected/$name.raw" "expected/$name.tsv" "output/$name.$codec.tsv"
        cmp -- "output/$name.$codec.tsv" "expected/$name.tsv"
        printf 'verified=%s/%s\n' "$codec" "$name"
    done
done
if ((have_zstd)); then cmp -- output/log.gz.tsv output/log.zst.tsv; fi
cat output/log.gz.tsv
```

Expected native stdout:

```text
verified=gz/log
verified=gz/quiet
verified=gz/limit
verified=zst/log
verified=zst/quiet
verified=zst/limit
events	3
INFO	1
ERROR	2
raw_bytes	51
```

The report uses literal tabs. Omit the three zst verification lines if Zstandard is unavailable. Accept only exact raw and report equality; zero ERROR is valid when the log is nonempty and all checks passed.

### B08 — rejection matrix and previous-output protection

The failing cases use the same separate golden baseline. Test failure codes intentionally. Use a new absent destination for every rejection; never remove or alter the prior successful report. The over-limit fixture expands to 4112 bytes; it must reject at 4097 sentinel bytes. The malformed fixtures reject at grammar validation even if the compressed format is intact. A valid but different concatenated stream fails the raw-oracle check. The checksum ledger is checked after each group. An oversized nominal compressed file is generated directly at a new controlled `input/oversized.gz` path; it is a new negative fixture and not covered by the original manifest, so its size and hash are recorded separately.

<!-- execution-block: B08 -->
```bash
before=$(sha256sum -- output/log.gz.tsv)
reject() {
    local wanted=$1 codec=$2 name=$3 raw=$4 report=$5 rc dest
    dest="output/rejected-$codec-$name.tsv"
    if bash scripts/process.sh "$codec" "input/$name.$codec" "$raw" "$report" "$dest" > scratch/reject.stdout 2> scratch/reject.stderr; then
        printf 'unexpected success: %s\n' "$name" >&2; return 1
    else rc=$?; fi
    [[ $rc == "$wanted" && ! -e $dest && ! -L $dest ]] || return 1
    printf 'rejected=%s/%s status=%s\n' "$codec" "$name" "$rc"
}
for codec in gz zst; do
    if [[ $codec == zst ]] && ((!have_zstd)); then continue; fi
    for name in no-lf malformed unknown blank nul empty; do
        reject 65 "$codec" "$name" expected/log.raw expected/log.tsv
    done
    reject 65 "$codec" plain expected/log.raw expected/log.tsv
    reject 67 "$codec" bad expected/log.raw expected/log.tsv
    reject 66 "$codec" over expected/log.raw expected/log.tsv
    reject 68 "$codec" multi expected/log.raw expected/log.tsv
    reject 65 "$codec" missing expected/log.raw expected/log.tsv
    if ((have_zstd)); then reject 65 "$codec" wrong expected/log.raw expected/log.tsv; fi
done
reject 65 gz link expected/log.raw expected/log.tsv
python3 - <<'PY'
from pathlib import Path
Path('input/oversized.gz').write_bytes(b'X'*4097)
PY
sha256sum input/oversized.gz > evidence/oversized.sha256
reject 65 gz oversized expected/log.raw expected/log.tsv
# Valid raw data but independently wrong report: report mismatch must fail.
reject 70 gz log expected/log.raw expected/quiet.tsv
if bash scripts/process.sh gz input/log.gz expected/log.raw expected/log.tsv output/log.gz.tsv; then exit 1; else rc=$?; fi
[[ $rc == 73 && $(sha256sum -- output/log.gz.tsv) == "$before" ]]
cmp -- output/log.gz.tsv expected/log.tsv
sha256sum --status -c evidence/original.sha256
sha256sum --status -c evidence/oversized.sha256
[[ -z $(find scratch -maxdepth 1 -type d -name 'stage.*' -print) ]]
printf 'previous-report=preserved stages=clean\n'
```

Expected: one line per rejection, codes as supplied to `reject`, ending `previous-report=preserved stages=clean`. Native run includes 27 rejection assertions (12 per codec + link + oversized + wrong report), plus one existing-destination collision. Gzip-only run omits wrong-codec and zstd cases (14 rejection assertions, plus collision). Count these independently. Verify no rejected pathname exists. A status mismatch is a test failure, not a successful negative test. The wrapper protects previous output by using a new destination; it is not a replacement transaction.

## 5. Independent practical exercise (attempt before reading answer key)

### B09 — learner task, fresh corpus and self-check

Use `input/independent.txt` from B01; do not copy the guided totals. Hide the expected report until you compute the results. The independent corpus has repeated request IDs and a message containing the word `error` in an INFO event. Predict raw bytes, number of lines, severity counts, event proportion, unique request count and two codec ratios. Determine whether counting literal `error` case-insensitively gives the right severity total. Explain why a repeated request ID is not a duplicate event under this contract. Then execute the following verification only after writing your own commands and results. The independent fixture is new relative to the guided three-line dataset; it is not unseen to the author. For learner mastery, create another unseen synthetic corpus of 4–8 valid lines in a **fresh** workspace and independently author a raw oracle and a hand-calculated report before decoding. Do not modify the baseline checksum ledger in order to make failures pass.

<!-- execution-block: B09 -->
```bash
for codec in gz zst; do
    if [[ $codec == zst ]] && ((!have_zstd)); then continue; fi
    bash scripts/process.sh "$codec" "input/independent.$codec" expected/independent.raw expected/independent.tsv "output/independent.$codec.tsv"
    cmp -- "output/independent.$codec.tsv" expected/independent.tsv
    printf 'independent=%s verified\n' "$codec"
done
cat output/independent.gz.tsv
printf 'unanchored-case-insensitive='; zcat -- input/independent.gz | grep -ic error
printf 'severity='; zcat -- input/independent.gz | grep -c '^ERROR '
printf 'unique-request-ids='; zcat -- input/independent.gz | awk '{seen[$2]=1} END {for(k in seen)n++; print n}'
```

Expected native output begins `independent=gz verified` and `independent=zst verified`; gzip-only omits the second line. Answer key: 4 events, 3 INFO, 1 ERROR, 68 raw bytes; event error proportion 25%; 2 unique request IDs; unanchored case-insensitive matches 2 lines, anchored severity matches 1. Report fields are literal tabs. Explain why this overcount would change the inferred proportion from 25% to 50%. Recalculate the compressed sizes from `wc -c` and use the formulas in §2.2. New unseen corpus acceptance: independently predicted exact raw bytes and report, two full successful scans (one if optional codec missing), one deliberately truncated copy rejected, one valid empty ERROR selection if applicable, no output on failure, unchanged original input hashes. Record tool versions and diagnostic reasoning. Do not count the supplied answer key as your own independent evidence.

### B10 — verify final evidence and retain only approved results

<!-- execution-block: B10 -->
```bash
sha256sum --status -c evidence/original.sha256
sha256sum --status -c evidence/oversized.sha256
cmp -- output/log.gz.tsv expected/log.tsv
cmp -- output/independent.gz.tsv expected/independent.tsv
[[ -L input/link.gz && $(readlink input/link.gz) == log.gz ]]
[[ -z $(find scratch -maxdepth 1 -type d -name 'stage.*' -print) ]]
printf 'original-ledger=verified\n'
printf 'published-reports='; find output -maxdepth 1 -type f -name '*.tsv' -printf '.\n' | wc -l
printf 'final=verified\n'
```

Expected: `original-ledger=verified`, `published-reports=8` (4 for gzip-only), `final=verified`. Keep the synthetic evidence directory for review. `scratch` contains diagnostic outputs, not published results. To clean up later, record the exact private directory path, leave it, inspect it and remove only files belonging to your own lab after approval. Do not run recursive deletion against a variable or an existing project. The reference runner uses an isolated directory and does not alter the curriculum files.

## 6. Troubleshooting and assessment

| Symptom | Likely cause | Diagnostic and corrective action |
|---|---|---|
| `zcat` fails before output | Wrong codec, corrupt header, inaccessible file | Verify known filename, magic and permissions; do not use `-f` to bypass. |
| `wc` prints plausible count but pipeline fails | Late integrity error, decoder timeout or sink error | Inspect saved stage vector immediately; reject result and retain prior report. |
| `zgrep` returns 1 | No matches (if input was read successfully) | Confirm full integrity and no decoder error; compare zero to oracle. |
| `zstdcat` prints plain text | Pass-through mode or build-specific behavior | Explicit codec contract and no-pass-through; never trust suffix alone. |
| Byte ratio < 1 | Format overhead or incompressible data | Recompute raw and compressed bytes, report negative savings, do not force compression. |
| `gzip -l` seems smaller than full decoded volume | Multiple members | Use bounded full scan and trusted expected bytes. |
| 4097 candidate bytes | Output limit exceeded | Reject even if both stages exit zero. Do not raise budget without authorization. |
| Valid codec but schema rejection | Missing LF, NUL, unsupported level or shape | Diagnose using the synthetic grammar; no silent normalization. |
| Report count correct but raw differs | Wrong input or accidental data change | Compare raw and report separately; investigate provenance. |
| Existing output path | Earlier run or collision | Preserve it; use a new approved destination or Lab 08's explicit replacement policy. |
| Missing optional Zstandard | Tool unavailable | Finish only gzip tasks, mark Zstandard pending, use an approved compatible environment for native assessment. |

Diagnostic order: confirm scope and utility versions → verify known fixture and byte budget → inspect decoder and sink statuses → validate framing and schema → independently compare raw bytes and output → recheck trusted input hashes → publish only if every mandatory gate succeeds. Stop on unexpected failures. Retain diagnostic codes, not sensitive raw log contents. For real systems, ask the service owner before accessing or storing logs, minimize sensitive data at source, implement retention and isolation, and use an appropriate structured parser.

### 6.1 Command recall and conceptual review

1. Write a command to count lines from a known valid gzip log without materializing the full file. Explain why `pipefail` matters.
2. Write a count of ERROR severity events, not substring matches. What does status 1 mean? What if the producer also fails?
3. Explain why `wc -l` equals records here but not for a final unterminated record or arbitrary multiline JSON/CSV.
4. A 2,000-byte input compresses to 500 bytes. Calculate ratio and savings. Now 30 bytes compresses to 45 bytes; explain expansion.
5. Why does the workflow read cap+1 instead of cap? Can the decoder still use substantial memory?
6. Why are magic bytes, checksums and a trusted semantic oracle different checks?
7. Explain why concatenated streams may double the event count without doubling unique request IDs.
8. Describe how an existing report remains untouched when the new decoder emits correct-looking output and then fails.
9. State how you would handle a 1 TiB compressed input with unknown expansion in a real production environment (conceptual only; no actual large-file experiment).

Answer check: (1) `set -o pipefail; zcat -- input/log.gz | wc -l` for known bounded fixture. (2) `zgrep -c -E '^ERROR ' input/log.gz`; status 1 is no selected lines, not a universal success; verify all stages. (3) LF counts separators, grammar guarantees one LF per event. (4) 4:1, 75%; 0.6667:1, −50% savings. (5) distinguish exact limit from excess; memory remains codec/parser dependent. (6) format clue, byte integrity versus a trusted reference, and semantic correctness respectively. (7) concatenation repeats records. (8) separate candidate, reject nonzero decoder before publication, preserve prior hash. (9) obtain authorization and provenance, isolate decode, cap bytes/time/window/memory/disk/CPU, observe real metrics and reject incomplete streams; use approved distributed or storage-aware systems when appropriate, no guarantee from suffix or reported ratio.

### 6.2 Evidence submission template

```text
lab_id: 07
platform / shell / utility versions:
authorized synthetic workspace (relative identifier only):
codec(s) tested / unavailable:
predicted raw bytes / records / INFO / ERROR:
measured raw bytes / compressed bytes / records / INFO / ERROR:
compression ratio / savings calculation:
full integrity statuses / pipeline stage vectors:
truncated-copy test / resource budget / cap+1 observation:
independent raw and report comparison results:
input hash check / previous output hash check:
independent unseen corpus prediction and observed result:
failed tests, diagnostic steps, corrected rerun:
limitations and pending checks:
```

Do not mark PASS based on a screenshot alone. Attach command transcript or sanitized evidence, exact status vectors, expected vs actual report, counts, and checksum verification. Record which findings are observed, hypothetical or documented. No real identifiers or secrets.

### 6.3 Acceptance rubric (100 points)

| Criterion | Points | Required evidence |
|---|---:|---|
| Prerequisites and authorized non-root setup | 10 | Versions, scope, resource budget, correct command recall. |
| Full native gzip decode and search | 15 | Raw comparison, 51 bytes, three lines, two ERROR, zero-match policy. |
| Native Zstandard (optional path in roadmap) | 10 | Same results, explicit decoder and pass-through policy; if unavailable record pending rather than claim full mastery. |
| Volume calculations | 15 | Independently computed actual sizes, ratios, savings and explanation of expansion. |
| Failure and corruption diagnosis | 20 | Truncated copy fails integrity, per-stage statuses, no partial publication, distinguish no-match. |
| Bounded workflow and input preservation | 15 | Cap boundary, rejection matrix, prior report and original checksums. |
| Independent corpus and evidence | 15 | Fresh prediction, independent result and failure checks, explanation without AI. |

Pass threshold 85/100 plus mandatory gates: non-root synthetic-only scope, complete decode status verification, correct independent counts, no rejected publication, unchanged input and previous output, correct handling of corruption. A missing mandatory gate fails regardless of score. If optional Zstandard is absent, record gzip-track completion separately (90 possible points, ≥77/90 plus same applicable gates); full two-codec mastery remains pending. Reattempt failed steps in a fresh workspace after revisiting the owner lessons. Learner execution and actual score are pending; authoring tests cannot certify learner competence.

## 7. Authoring evidence and source verification

**Reference environment:** Debian GNU/Linux 13.3, Linux 6.18.64, Bash 5.2.37, GNU gzip 1.13 (including zcat/zgrep), Zstandard 1.5.7, GNU grep 3.11, GNU Coreutils 9.7, mawk 1.3.4, CPython 3.13.5. The suite ran in a fresh private workspace as the ordinary `nobody` account with a sanitized environment and 60-second suite timeout. Every marked Bash block passed `bash -n` independently. Both full runs exited 0 with no unhandled stderr. The gzip-only run restricted PATH to admitted commands excluding zstd/zstdcat; it simulates unavailability rather than another distribution. All 10 block outputs per track were compared against expected lines and observed build-specific values.

| Verification | Native both codecs | Gzip-only |
|---|---:|---:|
| Runnable blocks / expected stdout comparisons | 10/10 | 10/10 |
| B08 rejection assertions (including wrong report) | 27/27 | 14/14 |
| Existing-output collision tests | 1/1 | 1/1 |
| B07 + B09 published reports compared to independent goldens | 8/8 | 4/4 |
| B05 truncated-codec integrity rejection | 2/2 | 1/1 |
| Exact decoded-limit accepted / over-limit rejected (included above) | 2/2 each | 1/1 each |
| Original regular-file input and oracle ledger entries | 49/49 | 33/33 |
| Additional oversized fixture checksum | 1/1 | 1/1 |
| Remaining candidate staging directories | 0 | 0 |

The 26 prior generated Markdown files (Lessons 20–39 and Labs 01–06) were compared by SHA-256 before and after authoring; all 26 remained byte-identical. The exact earlier lessons are not available here, so previous reported completion through Lesson 19 is not independently confirmed.

**Actual B04 measurements** (not a benchmark):

| Codec | Raw bytes | Compressed bytes | Raw/compressed | Savings % |
|---|---:|---:|---:|---:|
| gzip | 51 | 58 | 0.8793 | −13.73 |
| Zstandard | 51 | 58 | 0.8793 | −13.73 |

Both grew by 7 bytes: 7/51 × 100 = 13.72549…%, rounded 13.73%. Both decoded exactly to the trusted original. An apparent 1:1 comparison of these tiny compressed sizes does not imply equal performance or compression efficiency on other workloads. Independent corpus: 68 bytes (four 17-byte lines), four events, three INFO, one ERROR, two unique request IDs; the case-insensitive substring search selected two lines rather than one.

**Actual late-error evidence:** B05 gzip and Zstandard truncations each emitted three LF characters; decoder/consumer statuses were `1 0` in both cases. The gzip zgrep wrapper emitted the count 2 and exited 2. The separate full integrity checks failed. Both concatenated streams produced 102 bytes and six LF characters. B08 rejected both truncated copies with the wrapper's code 67 and no new report. This demonstrates why apparently complete decoded counts are not proof of integrity. B07 accepted the 4096-byte boundary with 256 events; B08 rejected each 4112-byte expanded fixture (code 66) without publishing. One prior report collision was rejected (code 73), and its checksum was unchanged. These are controlled fixture results, not conformance certification or performance benchmarks.

### 7.1 Source register

Official source search excerpts retrieved for technical verification in this turn (2026-12-06); documentation may describe newer builds than the installed utilities. Local behavior is explicitly tested; no claims of latest versions. Local curriculum sources are separate from public manuals.

| ID | Authoritative source | Relevant verification |
|---|---|---|
| S01 | [GNU gzip — invoking gzip](https://www.gnu.org/software/gzip/manual/html_node/Invoking-gzip.html) | stdout, test mode, concatenated members; local gzip 1.13 execution. |
| S02 | [Zstandard CLI manual (upstream)](https://github.com/meta/zstd/blob/dev/programs/zstd.1.md) | zstdcat, test mode, checksum and pass-through; local 1.5.7 help and execution. |
| S03 | [Zstandard CLI README](https://github.com/meta/zstd/blob/dev/programs/README.md) | memory-limit controls and integrity test. |
| S04 | [Zstandard frame format](https://github.com/facebook/zstd/blob/dev/doc/zstd_compression_format.md) | frames and decoder state; no general format-conformance claim. |
| S05 | [GNU grep manual](https://www.gnu.org/software/grep/manual/) | search modes and status convention; local grep/zgrep checks. |
| S06 | [Bash pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) | pipefail, pipeline status. |
| S07 | [Bash variables](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html) | PIPESTATUS and immediate capture. |
| S08 | [GNU grep performance](https://www.gnu.org/software/grep/manual/html_node/Performance.html) | early reader closure and SIGPIPE. |
| S09 | [Bash set builtin](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html) | conditional status and errexit caveats. |

Local GNU Coreutils 9.7 help and execution supplement the public references for `wc`, `head`, `cmp`, `timeout`, `sha256sum`, `ln` and `mktemp`. Versions and measured outputs are not generalized to all Linux distributions. No exhaustive multi-source corroboration for every claim. No public PDF analysis required.

### 7.2 Correction and re-review

The initial execution stopped in B03: bare `-M8` returned status 11 (parameter out of bound) in this installed Zstandard build. The memory option was corrected to explicit `-M8MiB`, verified locally, and the entire suite rerun. Independent fixture prediction was corrected from 67 to 68 bytes after measuring the four LF-terminated lines. In a second review the concatenated-stream assignments were moved outside `[[ ... ]]` so a failed command substitution cannot be silently masked by the comparison. Tool admission was extended to include xargs, rmdir, readlink and Bash. Both final tracks passed all ten blocks and the complete output comparisons. The source register records retrieved official documentation excerpts and local help/execution; exhaustive direct-manual review and multi-source corroboration are not claimed. The independent unseen learner task remains pending.

## 8. Mandatory original-prompt review register

All 76 original §5.1 criterion labels are retained in order. **Pass (bounded)** means evidence supports this lab in the tested environment, not the entire roadmap. **Reviewed** means relevant conceptual content or scope was checked. **Upstream/outside scope** means the criterion belongs to another curriculum file and cannot be certified by this laboratory. **Conditional** records an unresolved condition. Nothing in this register certifies other files or learner performance.

| # | Original criterion | Status | Evidence / scope |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | One requested lab generated; upstream revision and freeze gates unresolved. |
| 2 | Curriculum alignment | Reviewed | §1 matches discipline, stage and roadmap. |
| 3 | Project tree coverage | Reviewed | Original 59-file tree matches three available references; only target file covered. |
| 4 | Topic completeness | Pass (bounded) | Guided, fault, volume, independent and acceptance requirements present. |
| 5 | Technical accuracy | Pass (bounded) | Native gzip/Zstandard tests, measured results and documented limitations. |
| 6 | Source verification | Conditional | Nine official source register entries, local evidence; exhaustive corroboration not claimed. |
| 7 | Learning sequence | Reviewed | Entry checks → predictions → guided → fault → independent → assessment. |
| 8 | Beginner accessibility | Reviewed | Plain-language model, bounded helpers and remediation. |
| 9 | Technical depth | Reviewed | Status vectors, resource caps, codec caveats and design defense. |
| 10 | Text and binary data accuracy | Pass (bounded) | ASCII, LF contract and byte comparison. |
| 11 | Character encoding accuracy | Reviewed | ASCII-only contract, broader encoding owned by Lessons 01/23. |
| 12 | Data-volume calculation accuracy | Pass (bounded) | 51/58 and 68-byte calculations, cap arithmetic. |
| 13 | Large-file inspection | Reviewed | Early preview distinguished from full scan. |
| 14 | Grep accuracy | Pass (bounded) | Anchored grep/zgrep counts and statuses. |
| 15 | Regular expression accuracy | Pass (bounded) | Anchored severity and exact record grammar. |
| 16 | Shell quoting accuracy | Pass (bounded) | Quoted controlled paths, Bash arrays. |
| 17 | Ripgrep accuracy | Upstream/outside scope | Ripgrep owned by Lesson 07 and Lab 01. |
| 18 | Field-extraction accuracy | Reviewed | AWK severity field under declared simple grammar. |
| 19 | Dataset combination accuracy | Upstream/outside scope | Joins and dataset combination owned by Lesson 09 and Lab 03. |
| 20 | Sorting accuracy | Reviewed | NUL-safe manifest ordering; no new sort lesson. |
| 21 | Locale-dependent behavior | Reviewed | LC_ALL=C fixes comparisons and decimal output. |
| 22 | Deduplication accuracy | Reviewed | Repeated request IDs not silently deduplicated. |
| 23 | Character transformation | Reviewed | tr removes whitespace in magic-byte representation only. |
| 24 | Sed accuracy | Upstream/outside scope | Sed owned by Lessons 13–14 and Lab 02. |
| 25 | Safe file editing | Pass (bounded) | No in-place edits; separate truncated fixtures and staged candidate. |
| 26 | AWK processing accuracy | Pass (bounded) | AWK records, first field and count associative array. |
| 27 | AWK transformation accuracy | Pass (bounded) | AWK byte counts and formatted ratios. |
| 28 | Aggregation accuracy | Pass (bounded) | Count reconciliation and fixed report oracle. |
| 29 | Bulk-processing accuracy | Reviewed | Bounded fixed-name loops and manifest inventory. |
| 30 | Filename-handling safety | Reviewed | Quoted known paths; NUL-safe enumeration; Lab 04 owns arbitrary names. |
| 31 | Stream splitting and formatting | Reviewed | Separate streams, concatenated bytes and sentinel head; broader tools upstream. |
| 32 | Binary inspection accuracy | Reviewed | od initial magic clues; not exhaustive format classification. |
| 33 | Encoding-conversion accuracy | Upstream/outside scope | Encoding conversion Lesson 23; reject non-ASCII here. |
| 34 | Base64 accuracy | Upstream/outside scope | Base64 Lesson 24. |
| 35 | Line-ending normalization | Reviewed | LF-only contract; no automatic normalization. |
| 36 | CSV and TSV accuracy | Upstream/outside scope | CSV/TSV parsing Lesson 26/Lab 05; report is fixed TSV. |
| 37 | Structured CSV parsing | Upstream/outside scope | Structured CSV Lab 05. |
| 38 | JSON format accuracy | Upstream/outside scope | JSON Lessons 28–30 and Lab 06. |
| 39 | Jq processing accuracy | Upstream/outside scope | jq Lab 06. |
| 40 | JSONL processing accuracy | Upstream/outside scope | JSONL Lab 06 and Project 03. |
| 41 | YAML processing accuracy | Upstream/outside scope | YAML Lesson 31. |
| 42 | Yq implementation compatibility | Upstream/outside scope | yq Lesson 31. |
| 43 | Compressed-stream processing | Pass (bounded) | Both native codecs, full and truncated scans, cap and optional fallback. |
| 44 | Log-processing accuracy | Pass (bounded) | Severity counts and request IDs; timestamps owned by Lesson 33. |
| 45 | Data-validation accuracy | Pass (bounded) | Grammar, empty/malformed rejection, size limits. |
| 46 | Data-transformation correctness | Pass (bounded) | Raw and report compared independently. |
| 47 | Streaming and memory behavior | Reviewed | Full scans vs bounded materialization; no RSS guarantee. |
| 48 | Pipeline failure handling | Pass (bounded) | pipefail, PIPESTATUS, late failures and rejection. |
| 49 | Safe output publication | Pass (bounded) | New-only publication collision tested; Lab 08 owns fuller workflow. |
| 50 | Idempotency and reproducibility | Reviewed | Golden reports and input hashes; no overwrite; version-dependent codec bytes. |
| 51 | Large-data processing | Upstream/outside scope | Large sort Lesson 38; conceptual resource sizing only. |
| 52 | Data provenance accuracy | Reviewed | Version, byte count, original ledger and evidence template. |
| 53 | Data-integrity verification | Pass (bounded) | 50/50 native and 34/34 fallback input/oracle checksum checks. |
| 54 | ETL project accuracy | Upstream/outside scope | Project 01 not generated. |
| 55 | ML dataset profiling | Upstream/outside scope | Project 02 not generated. |
| 56 | AI inference log-analysis project | Reviewed | Prepares Project 03; no claim of complete JSONL inference project. |
| 57 | Command and pipeline verification | Pass (bounded) | 10 syntax checks, 10 native and 10 fallback block comparisons. |
| 58 | Platform compatibility | Conditional | One Linux build and simulated missing codec; no other platform tests. |
| 59 | Troubleshooting methodology | Reviewed | Troubleshooting matrix, diagnostic order and recovery. |
| 60 | Evidence integrity | Pass (bounded) | Actual build-specific evidence separated from hypothetical estimates. |
| 61 | Practical applicability | Reviewed | Rotated logs, error counts, byte budgets and operational diagnosis. |
| 62 | Practical safety and accessibility | Pass (bounded) | Non-root, private synthetic workspace; no auto-install. |
| 63 | Data protection | Pass (bounded) | Original input and previous report preservation. |
| 64 | Security and privacy | Reviewed | No sensitive data; trusted fixtures only; no adversarial isolation claim. |
| 65 | Redaction correctness | Upstream/outside scope | Lab 02 owns redaction; no real sensitive values. |
| 66 | Resource and cost awareness | Reviewed | Byte caps, decoder timeout, window limit and resource caveats. |
| 67 | Laboratory coverage | Pass (bounded) | Lab 07 procedure, evidence and acceptance rubric. |
| 68 | Practical project coverage | Upstream/outside scope | Projects scheduled separately. |
| 69 | Supporting document coverage | Upstream/outside scope | Supporting docs scheduled separately. |
| 70 | Prerequisite management | Reviewed | Entry diagnostics, upstream reuse and downstream boundaries. |
| 71 | Scope management | Reviewed | Only compressed log lab; detailed publication deferred. |
| 72 | Learning outcomes | Reviewed | Measurable objectives and independent outcome checks. |
| 73 | Assessment coverage | Conditional | Reference tests pass; unseen learner assessment pending. |
| 74 | Industry relevance | Reviewed | Service logs, storage/CPU trade-offs and correctness gates. |
| 75 | Structural consistency | Pass (bounded) | Exact target filename, position and directory verified. |
| 76 | Objective fulfillment | Conditional | Target lab delivered; learner and full freeze requirements unresolved. |

## 9. Finalization and freeze requirements

The exact target file is generated; prior files remain unchanged as reported in §7. File-level reviewed candidate only. Unconditional freeze withheld until outstanding upstream revision, complete cross-platform/codec conformance, whole-process resource isolation, concurrent mutation and abrupt-termination safety, and learner independent execution requirements are resolved. No crash durability, exhaustive mixed-format classification, real disk exhaustion, or enterprise-scale benchmarking has been performed. This lab uses synthetic data, fixed grammar, two codec choices, 4096-byte caps, a five-second decoder timeout, separate raw/report oracles and a new-only publication policy chosen for educational safety. These are design choices, not universal production defaults. The optional gzip-only path was tested separately with a restricted PATH; cross-platform compatibility still remains open. All earlier files retain their previous freeze status.

**Next scheduled file (47/59):** `Labs/08-failed-pipeline-detection-and-safe-output-publication.md`. Do not generate it until explicitly requested.
