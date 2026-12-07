# Linux Text and Data Processing — Command Recall and Troubleshooting Drills

| Field | Value |
|---|---|
| Parent discipline / stage | `01-Computer Fundamentals/` / `02-Linux_Fundamentals/` |
| Module | `03-Linux-Text-and-Data-Processing/` |
| Destination | `command-recall-and-troubleshooting-drills.md` — 56/59, supporting document 6/9 |
| Version | 1.0 — reviewed candidate, unconditional freeze withheld |
| Review date | 2026-12-06 |

## 1. Purpose and boundaries

This is a retrieval-practice and debugging workbook, not another theoretical lesson or the final mastery examination. You will recall syntax without notes, predict output and status, reproduce the fault in a small authorized fixture, test one repair, and defend the result. A command that returns zero may still produce wrong data. An expected nonzero status may not be an operational error. Your goal is to distinguish these situations using evidence.

The attached `03-Linux-Text-and-Data-Processing(2).md` §8 specifies fifteen mandatory drill scenarios and the diagnostic loop. The original design prompt `Pasted text(20261204-222516).txt` and available `Computer_Fundamentals(20261204-222049).md` agree with that roadmap's 59-file tree. The exact `Computer_Fundamentals(2).md` revision and bodies of Lessons 01–19 are not available locally. Those topics are mapped to their intended owners, the existing labs, the [command cheat sheet](command-cheat-sheet.md), and manuals; this is not a review of the absent bodies.

Read the [module guide](README.md) for prerequisites, the [laboratory guide](Labs/README.md) for safe execution and the [project acceptance criteria](Projects/project-acceptance-criteria.md) for binding project-specific gates. This workbook does not change those requirements. It does not introduce Python programming as a prerequisite: a small supplied CSV reference probe is used only to verify the quoted-field example.

### Entry diagnostic (no notes)

Explain the differences between stdout and stderr, exit code and semantic correctness, bytes and logical records, a path and an argument, and a pipe and an in-memory collection. Recall how to quote a path, select a literal pattern, and check a pipeline's stage statuses. If you cannot explain one, revisit the relevant owner lesson and Lab 01 or Lab 08 before continuing.

| Round | Work | Suggested time |
|---|---|---:|
| A | D01–D04: inspection, scope and encoding | 25 min |
| B | D05–D09: parsing, order, numbers and filenames | 40 min |
| C | D10–D12: structured and compressed data | 25 min |
| D | D13–D15: execution, publication and integrity | 30 min |
| E | Independent challenge, remediation and defense | 30–45 min |
| Total | Excludes prerequisite remediation or optional-tool setup | 150–165 min |

These are author-designed planning estimates; they overlap the module roadmap, not additional compulsory hours. Work in rounds and revisit weak cases after 1, 3 and 7 days (adapt to performance).

## 2. Safety, admission and diagnostic loop

Use a dedicated Bash session under an ordinary user, in an approved writable Linux-native directory. Check `pwd -P`, `id`, utility versions, `df -h .`, `df -i .`, and available memory before starting. Use the synthetic fixtures only, no real logs, secrets, root, network access, installation, permission bypass, uncontrolled recursion, in-place edits, or production output. The examples use C locale and UTC. Reserve 100 MiB scratch and limit each synthetic input to 64 KiB, total synthetic workload to 1 MiB, and each bounded test to 10 seconds. These are planning/admission limits, not whole-process quotas. Use `timeout` on operations with uncertain duration; all supplied inputs are finite. Stop on unexpected output/status, unclear authorization, ambiguous format, unavailable storage, or unclear privacy boundary. Escalate rather than disable controls. Keep evidence only in the private workspace; remove only your own known artifacts according to lab policy.

Diagnostic loop (complete for **each** drill, not just the one you got wrong):

1. Reproduce the minimal input and identify the intended contract.
2. Verify path, permissions, version, locale and authorized scope.
3. Examine bytes and schema; distinguish representation from meaning.
4. Isolate each processing stage; avoid changing multiple variables at once.
5. Capture stdout, stderr and status, including immediate pipeline statuses.
6. Compare predicted and actual output against a manually derived or separately implemented oracle.
7. Fix one cause, stage a candidate, and do not overwrite raw input.
8. Rerun both a positive and a negative test; verify input integrity, document residual limitations and decide whether to publish or stop.

```text
symptom -> reproduce -> identify contract -> inspect -> isolate -> capture
  -> compare -> repair one cause -> positive/negative retest -> decide
                                      |                         |
                                      +--- unresolved: stop <---+
```

Never equate successful execution with validated output. Do not use `grep -q` to hide later access errors when verifying complete input. Do not use `|| true` to conceal unknown failures. Do not insert filename values into shell program text. Do not replace a format-aware parser with delimiter splitting. A trusted digest is only one integrity gate. Publication is an explicit decision, not the default outcome of a command.

### Evidence template (copy into your private notes)

| Field | Learner record |
|---|---|
| Drill / date / attempt | |
| Contract and authorization | |
| Prediction without notes: command, stdout, stderr, status | |
| Exact path, utility version, locale, permissions | |
| Minimal fixture / trusted input digest | |
| Actual command and stdout/stderr/status vector | |
| Independent expected result and comparison | |
| Root cause; one changed variable | |
| Positive and negative retest evidence | |
| Input integrity; publication or rejection decision | |
| Evidence label (actual/documented/illustrative/simulated/pending) | |
| Remaining questions; next review date | |

## 3. Recall prompts — attempt before reading the solutions

Use paper or a private text file. First write the command(s), exact predicted data, status and repair policy without executing. Only then consult the relevant manual, run the supplied fixture, and record discrepancies. Do not paste the answer key into your independent attempt. Each case has a targeted owner, a symptom and a specific deliverable. All 15 are required as learning coverage; D11 native execution is conditional on tool availability. Missing mandatory native evidence remains pending, not a pass.

| Drill | Owning lessons / lab | Incident and recall task | Required evidence |
|---|---|---|---|
| D01 | 04–05 / Lab 01 | No matching ERROR in a valid INFO file versus missing file. What status distinguishes the two? | Positive, no-match, missing-file statuses and disposition |
| D02 | 07 / Lab 01 | A TODO in an ignored file is absent from a recursive result. Is that data loss? | Scope inventory, default and explicitly authorized search |
| D03 | 01, 25 / Lab 02 | `^ERROR$` misses a visible ERROR line. Inspect its bytes and normalize a separate candidate. | Hex evidence, exact normalized result, preserved raw bytes |
| D04 | 23, 34 / Lab 05 | UTF-8 input contains a truncated multibyte sequence. Can conversion succeed partially? | Byte evidence, strict conversion failure, valid control |
| D05 | 26–27 / Lab 05 | `cut -d, -f2` returns only part of a quoted name. Recall parser-aware extraction. | Naive output versus parsed value, malformed CSV rejection |
| D06 | 09–10 / Lab 03 | Join input arrives b then a, but the right side is ordered. Predict order-check result. | Failure status, sorted copies, expected pairs |
| D07 | 10–11 / Lab 03 | Input a,b,a survives `uniq`. Explain record versus key identity. | Adjacent/global output counts, explicit policy |
| D08 | 15–17,34 / Lab 03 | Amount `12ms` is coerced to 12. Reject invalid numbers before aggregation. | Naive sum, failed strict gate, zero-valued valid row |
| D09 | 18–19 / Lab 04 | A filename contains LF; a line-based inventory overcounts. Recall NUL-delimited handling. | Exact path inventory, worker arguments and bytes |
| D10 | 28–30,34 / Lab 06 | Ordinary jq accepts a blank JSONL line. Enforce one nonblank value per physical line. | Two parsers' results, partial-output rejection |
| D11 | 31 / Lab 06 extension | `yq eval` syntax was sent to a jq-wrapper implementation. Identify provider and correct syntax. | Version/help evidence, separate provider commands, pending if unavailable |
| D12 | 32–33 / Lab 07 | Truncated gzip emits a readable report. Is the result safe to publish? | Decoder and consumer statuses, intact control |
| D13 | 36 / Lab 08 | Producer writes correct-looking bytes, exits 7; consumer succeeds. What status is masked? | Default vs pipefail vectors, rejection despite equal data |
| D14 | 37 / Lab 08 | Output destination already exists and is not authorized for replacement. How do you avoid overwrite? | Collision failure, old content/inode, successful new destination |
| D15 | 39 / Projects 01–03 | Hash reference matches the report bytes, but count disagrees with independently inspected input. | Trusted hash check, semantic count, tampering boundary |

### Additional retrieval questions (no new execution required)

R01 (01–03,22): For `A`, UTF-8 é and LF, calculate bytes (not display width). How do you preview 16 bytes without treating the result as a full record?

R02 (05–06,12–14): Recall fixed versus ERE matching of `a.b`; why can sed status zero coexist with no substitution? How does a backreference preserve `token=` without retaining a synthetic token? Explain why `tr` is not a regex substitution engine.

R03 (08–11): With two left and three right rows sharing one join key, predict matched rows. Explain stable sort versus key-only uniqueness; contrast `paste` with `join` and `comm`.

R04 (20–21,24–25): Recall `tee`, `split`, `csplit`, `fold`, `column` and `nl` by intent. Which can break logical records? Calculate Base64 length for five bytes without wrapping. Does Base64 protect a secret?

R05 (28–31): Explain missing property, null, false and zero; predict `false // true`; compare jq slurping with incremental reduce and yq provider differences.

R06 (32–33,35,38): A 51-byte log compresses to 58 bytes. Compute ratio and savings. Why does grouping state depend on distinct keys? Why isn't `sort -S 1M` a memory limit? Distinguish event count and unique request count.

R07 (36–39): Explain intentional SIGPIPE during preview versus complete ETL; distinguish atomic visibility, crash durability, idempotency, reproducibility and signed provenance. What would make you refuse publication even if `sha256sum -c` passes?

## 4. Fixture setup — execute only after prediction

The following setup creates a new private directory. Run S00 in a dedicated Bash session, then run each tested solution once in that same directory (each is a separate subshell). Do not continue after any unexpected failure. `python3` is required for the supplied CSV reference probe, `rg` for D02, jq for D10. If an executable is missing, record the drill pending and consult the owning lesson; do not invent an equivalent native pass. For D11, consult the documentation and perform the native track only after authorized provisioning. No package installation here. `set -e` is used in the solution subshells only; expected failures are explicitly handled. The fresh workspace protects against accidentally truncating a prior learner artifact; no input is edited after setup.

**S00 — setup**

```bash
uid=$(id -u) || exit 1
if [ "$uid" -eq 0 ]; then printf 'ordinary user required\n' >&2; exit 1; fi
umask 077
lab=$(mktemp -d ./recall-drills.XXXXXX) || exit 1
cd -- "$lab" || exit 1
export LC_ALL=C TZ=UTC
set -o pipefail
mkdir -p input/scope input/names out || exit 1
printf 'INFO req-1 ok\n' > input/info || exit 1
printf 'ERROR req-2 timeout\n' > input/error || exit 1
printf 'ignored.txt\n' > input/scope/.ignore || exit 1
printf 'TODO visible\n' > input/scope/visible.txt || exit 1
printf 'TODO ignored\n' > input/scope/ignored.txt || exit 1
printf 'ERROR\r\n' > input/crlf || exit 1
printf 'ERROR\n' > input/lf || exit 1
printf 'A\303' > input/bad-utf8 || exit 1
printf 'A\303\251\n' > input/good-utf8 || exit 1
printf 'id,name\n001,"Doe, Jane"\n' > input/quoted.csv || exit 1
printf 'id,name\n002,"unterminated\n' > input/bad.csv || exit 1
printf 'b:20\na:10\n' > input/left || exit 1
printf 'a:east\nb:west\n' > input/right || exit 1
printf 'a\nb\na\n' > input/dups || exit 1
printf 'a 12ms\nb 5\n' > input/bad-amounts || exit 1
printf 'a 0\nb 5\n' > input/amounts || exit 1
printf x > 'input/names/a space.txt' || exit 1
printf yy > $'input/names/line\nbreak.txt' || exit 1
printf '{"id":"r1"}\n\n{"id":"r2"}\n' > input/blank.jsonl || exit 1
printf '{"id":"r1"}\n{"id":"r2"}\n' > input/valid.jsonl || exit 1
printf 'service:\n  port: 8080\n' > input/config.yaml || exit 1
printf 'INFO req-1 ok\nERROR req-2 rate\nERROR req-3 timeout\n' > input/log || exit 1
gzip -n -c -- input/log > input/log.gz || exit 1
size=$(wc -c < input/log.gz) || exit 1
head -c "$((size-4))" input/log.gz > input/truncated.gz || exit 1
printf 'count=2\n' > input/expected-count || exit 1
printf 'count=3\n' > input/wrong-count || exit 1
sha256sum -- input/wrong-count > out/wrong-reference.sha256 || exit 1
find input -type f -print0 | sort -z | xargs -0 -r sha256sum -- > out/input.sha256 || exit 1
printf 'ready\n'
```

Expected stdout: `ready`. Inputs include deliberately invalid files. The hash ledger proves their preservation, not their validity. The wrong-count ledger is intentionally a trusted byte identity for a semantically incorrect synthetic report, not a trusted semantic oracle.

## 5. Solutions and diagnostic retests

Reveal one solution at a time after recording your own attempt. All runnable D-blocks perform exact assertions and emit a short success message only after the indicated checks pass. For your evidence, additionally run the isolated commands on the fixture and record actual stderr/status; redirects below keep the automated output compact. Re-run in a new workspace if a destination has already been used. These scripts are bounded representative checks, not general-purpose validators.

### D01 — Grep: valid empty result or operational failure?

The intended search is severity at the beginning of a synthetic log record. GNU grep normally returns 0 for selected lines, 1 for no selected lines, and 2 for an error. The no-match case is a valid empty result only when the search completed over its authorized inputs. Use the anchor rather than searching the whole message. A missing file is never an empty dataset by default.

```bash
(
set -eu -o pipefail
if grep -n '^ERROR ' input/info > out/d01-empty; then exit 90; else rc=$?; fi
[ "$rc" -eq 1 ] && [ ! -s out/d01-empty ] || exit 91
if grep -n '^ERROR ' input/not-present > out/d01-error 2> out/d01-stderr; then exit 92; else rc=$?; fi
[ "$rc" -eq 2 ] && [ -s out/d01-stderr ] || exit 93
[ "$(grep -n '^ERROR ' input/error)" = '1:ERROR req-2 timeout' ] || exit 94
printf 'D01: no-match=1 missing=2 match=0\n'
)
```

Expected stdout: `D01: no-match=1 missing=2 match=0`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** Compare the diagnostic files. Why would grep status 2 prohibit publication even if another file produced matches? Repeat with a valid file containing two ERROR lines and independently predict line numbers. See Lab 01.

### D02 — Ripgrep: ignored-file scope

The `.ignore` file defines an intended exclusion in this private synthetic tree. `rg` searches visible, nonignored inputs by default. Inventory first, then explicitly name the authorized ignored file when the contract requires it; do not globally disable ignore rules for an unknown repository. `--no-config` removes user configuration influence for the test.

```bash
(
set -eu -o pipefail
rg --no-config --files input/scope | sort > out/d02-inventory
printf 'input/scope/visible.txt\n' > out/d02-inventory-expected
cmp -s out/d02-inventory-expected out/d02-inventory
rg --no-config --no-heading --no-filename 'TODO' input/scope > out/d02-default
[ "$(cat out/d02-default)" = 'TODO visible' ]
[ "$(rg --no-config --no-heading --no-filename 'TODO' input/scope/ignored.txt)" = 'TODO ignored' ]
rg --no-config --no-ignore --no-heading --no-filename 'TODO' input/scope | sort > out/d02-expanded
printf 'TODO ignored\nTODO visible\n' > out/d02-expanded-expected
cmp -s out/d02-expanded-expected out/d02-expanded
printf 'D02: default=1 explicit=1 authorized-expanded=2\n'
)
```

Expected stdout: `D02: default=1 explicit=1 authorized-expanded=2`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** Document why explicitly selecting an ignored file differs from recursive discovery. Add a hidden fixture in a new tree; predict default and explicit results without assuming that scope should be broadened.

### D03 — CRLF: inspect the bytes

CRLF has carriage return (0d) followed by line feed (0a). An anchored regex on this GNU text stream sees a carriage return before the LF, so the exact pattern does not match. Under the declared CRLF-to-LF contract, remove only a trailing CR. GNU sed is a bounded alternative here; do not claim native dos2unix execution.

```bash
(
set -eu -o pipefail
od -An -tx1 input/crlf > out/d03-hex
[ "$(tr -d ' \n' < out/d03-hex)" = 4552524f520d0a ]
if grep -x 'ERROR' input/crlf > out/d03-miss; then exit 90; else [ "$?" -eq 1 ]; fi
sed 's/\r$//' input/crlf > out/d03-normalized
cmp -s input/lf out/d03-normalized
[ "$(grep -x 'ERROR' out/d03-normalized)" = ERROR ]
[ "$(wc -c < input/crlf)" -eq 7 ] && [ "$(wc -c < out/d03-normalized)" -eq 6 ] || exit 91
printf 'D03: CRLF=7 LF=6 exact-match restored\n'
)
```

Expected stdout: `D03: CRLF=7 LF=6 exact-match restored`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** Explain why stripping every CR with tr may change valid payload data. Negative retest: make a separate synthetic record containing an interior CR; decide whether the input contract rejects it. Native dos2unix/unix2dos remains pending.

### D04 — Invalid UTF-8: fail closed

The byte c3 is a leading UTF-8 byte that requires a continuation. The truncated input must be rejected, not repaired silently. glibc iconv may emit a valid prefix before returning nonzero. For complete Unicode conformance use a separately validated strict decoder; this drill tests one invalid sequence only, not every malformed byte pattern.

```bash
(
set -eu -o pipefail
[ "$(od -An -tx1 input/bad-utf8 | tr -d ' \n')" = 41c3 ]
if iconv -f UTF-8 -t UTF-8 input/bad-utf8 > out/d04-partial 2> out/d04-stderr; then exit 90; else rc=$?; fi
[ "$rc" -ne 0 ] && [ -s out/d04-stderr ] || exit 91
iconv -f UTF-8 -t UTF-8 input/good-utf8 > out/d04-good
cmp -s input/good-utf8 out/d04-good
printf 'D04: truncated UTF-8 rejected; valid bytes preserved\n'
)
```

Expected stdout: `D04: truncated UTF-8 rejected; valid bytes preserved`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** Do not use iconv `-c` or ignore errors as a fix; both can lose bytes. Record the actual prefix and stderr. Explain why decoding with a guessed source encoding is not valid unless provenance establishes that encoding.

### D05 — Quoted CSV: delimiter splitting is not parsing

The second field is the complete string `Doe, Jane`. The comma belongs to a quoted field. `cut` does not implement CSV quoting. The provided CPython csv probe is a reference for the two supplied cases only. It is not an exhaustive CSV validator. Native csvkit or Miller execution and learner mastery are still required under Lab 05.

```bash
(
set -eu -o pipefail
cut -d, -f2 input/quoted.csv > out/d05-naive
printf 'name\n"Doe\n' > out/d05-naive-expected
cmp -s out/d05-naive-expected out/d05-naive
python3 - <<'PYCSV'
import csv
with open('input/quoted.csv', encoding='utf-8', newline='') as f:
    assert list(csv.reader(f, strict=True)) == [['id','name'],['001','Doe, Jane']]
try:
    with open('input/bad.csv', encoding='utf-8', newline='') as f:
        list(csv.reader(f, strict=True))
except csv.Error:
    pass
else:
    raise AssertionError('unterminated quote accepted')
PYCSV
printf 'D05: cut incorrect; parsed name and ID preserved; bad CSV rejected\n'
)
```

Expected stdout: `D05: cut incorrect; parsed name and ID preserved; bad CSV rejected`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** After identifying an installed implementation, use `csvcut -c name input/quoted.csv` or Miller `mlr --csv --infer-none cut -o -f name input/quoted.csv` under the owner lesson contract. These commands are documentation-only here. Verify row width, unique header and exact parsed values, not simply parser exit status. No silent substitution of the reference probe for native mastery.

### D06 — Unsorted join input

Both files must be sorted by the same join key and comparison rules. Here the delimiter is colon and the key is field one. GNU join `--check-order` refuses unsorted input; partial output is possible. Sorting a separate copy repairs the order, not key uniqueness. Check duplicate-key cardinality separately.

```bash
(
set -eu -o pipefail
if join --check-order -t : input/left input/right > out/d06-partial 2> out/d06-stderr; then exit 90; else rc=$?; fi
[ "$rc" -ne 0 ] && [ -s out/d06-stderr ] || exit 91
sort -t : -k1,1 input/left > out/d06-left
sort -t : -k1,1 input/right > out/d06-right
join --check-order -t : out/d06-left out/d06-right > out/d06-joined
printf 'a:10:east\nb:20:west\n' > out/d06-expected
cmp -s out/d06-expected out/d06-joined
printf 'D06: unsorted rejected; 2 exact joined rows\n'
)
```

Expected stdout: `D06: unsorted rejected; 2 exact joined rows`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** Independently predict a two-by-three duplicate-key join (six matched pairs). Is that expansion permitted by the business contract? Do not deduplicate merely to make a count look right.

### D07 — Nonadjacent duplicates

Raw `uniq` compares adjacent records, not every prior record. Global exact-line deduplication via sort changes ordering; first-seen AWK preserves first occurrence but retains state proportional to distinct records. The contract for this tiny fixture permits global exact-line deduplication and C-locale order. Key-only uniqueness is a separate, potentially lossy policy.

```bash
(
set -eu -o pipefail
uniq input/dups > out/d07-adjacent
cmp -s input/dups out/d07-adjacent
sort -u input/dups > out/d07-global
printf 'a\nb\n' > out/d07-expected
cmp -s out/d07-expected out/d07-global
[ "$(wc -l < out/d07-adjacent)" -eq 3 ] && [ "$(wc -l < out/d07-global)" -eq 2 ] || exit 91
printf 'D07: adjacent=3 global=2\n'
)
```

Expected stdout: `D07: adjacent=3 global=2`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** Test `b,a,b` independently: global sort yields a,b but first-seen yields b,a. If two records share an ID with different payload, reject or apply a declared conflict rule; do not silently discard a payload.

### D08 — AWK numerical coercion

AWK arithmetic converts numeric prefixes and nonnumeric strings under its conversion rules. `12ms` therefore looks like 12 in arithmetic. The declared grammar allows two fields, alphabetic key and nonnegative integer of at most six digits; no suffixes, missing values or signs. This tiny check rejects malformed rows before any sum is released; owner lessons include stronger cardinality, byte and resource validation.

```bash
(
set -eu -o pipefail
[ "$(awk '{s+=$2} END{print s}' input/bad-amounts)" = 17 ]
validate_sum() {
  awk 'NF!=2 || $1 !~ /^[a-z]+$/ || $2 !~ /^[0-9]+$/ || length($2)>6 {bad=1; next}
       {s+=$2; n++} END{if(bad || !n) exit 2; printf "%d\n",s}' "$1"
}
if validate_sum input/bad-amounts > out/d08-bad; then exit 90; else [ "$?" -eq 2 ]; fi
[ ! -s out/d08-bad ]
[ "$(validate_sum input/amounts)" = 5 ]
printf 'D08: naive=17; malformed rejected; valid sum=5\n'
)
```

Expected stdout: `D08: naive=17; malformed rejected; valid sum=5`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** Zero is valid; missing fields are not zero. Predict and test input `a 0` alone and `a nope` in a separate fixture. For money use integer minor units and explicitly bounded totals, not unconstrained floating-point aggregation.

### D09 — Newline filename: preserve argument boundaries

Spaces and LF are permitted in Linux filename components; NUL is not. A line count of the textual `find -print` inventory overcounts paths. Use NUL framing, quoted arguments, and direct argument passing. In this controlled tree no symlinks are followed; this is not protection against malicious concurrent filesystem changes.

```bash
(
set -eu -o pipefail
find -P input/names -type f -print > out/d09-lines
[ "$(wc -l < out/d09-lines)" -eq 3 ]
find -P input/names -type f -print0 | sort -z > out/d09-nul
printf '%s\0' 'input/names/a space.txt' $'input/names/line\nbreak.txt' > out/d09-expected
cmp -s out/d09-expected out/d09-nul
xargs -0 -r -n 1 bash -c 'wc -c < "$1"' _ < out/d09-nul > out/d09-counts
printf '1\n2\n' > out/d09-counts-expected
cmp -s out/d09-counts-expected out/d09-counts
printf 'D09: LF inventory=3 actual paths=2 bytes=3\n'
)
```

Expected stdout: `D09: LF inventory=3 actual paths=2 bytes=3`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** The dummy `_` becomes `$0`; the filename is `$1`, not executable shell text. Explain why `for f in $(find ...)` fails; do not execute that unsafe pattern. Independently test an empty selection with `xargs -0 -r` and a leading-dash filename under a private path.

### D10 — Blank JSONL record: parser versus framing

Ordinary jq parses whitespace-separated JSON values, so a blank line can disappear without error. Reading physical lines using `-R` and parsing each with `fromjson` detects the blank line. A line parser may emit successful records despite an error. In jq 1.7, per-input `jq -Rc 'fromjson'` even returns zero if the last input succeeds after an earlier runtime error. Run a single filter invocation with `-n` and `inputs`, so an uncaught parsing error aborts that invocation. Stage all output, reject nonzero status, then validate schema/duplicates/encoding with the owning contract. This is not a general strict JSON validator.

```bash
(
set -eu -o pipefail
jq -c . input/blank.jsonl > out/d10-naive
cmp -s input/valid.jsonl out/d10-naive
jq -Rc 'fromjson' input/blank.jsonl > out/d10-per-input 2> out/d10-masked-stderr
[ -s out/d10-masked-stderr ]
cmp -s input/valid.jsonl out/d10-per-input
if jq -Rnc 'inputs | fromjson' input/blank.jsonl > out/d10-partial 2> out/d10-stderr; then exit 90; else rc=$?; fi
[ "$rc" -ne 0 ] && [ -s out/d10-stderr ] || exit 91
jq -Rnc 'inputs | fromjson' input/valid.jsonl > out/d10-valid
cmp -s input/valid.jsonl out/d10-valid
printf 'D10: per-input error masked; single-invocation parser rejects blank\n'
)
```

Expected stdout: `D10: per-input error masked; single-invocation parser rejects blank`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** Try a synthetic line containing two JSON objects and another with a duplicate object member. Explain why a one-value-per-line check cannot alone prove object-member uniqueness. Preserve false/null/zero distinctions and refer to Lab 06.

### D11 — yq: resolve implementation mismatch

The executable name `yq` is ambiguous. Mike Farah v4 provides a standalone YAML processor with `eval` and jq-like syntax; Kislyuk yq transcodes YAML to JSON and delegates filtering to jq. Do not guess which provider is installed. Inspect `command -v yq`, `yq --version`, `yq --help` and the installed package origin. On the declared tiny single-document config, Mike Farah v4 uses `yq eval '.service.port' input/config.yaml`; Kislyuk uses `yq '.service.port' input/config.yaml`. Both intend the scalar 8080, but default serialization and type inspection differ (Mike Farah `tag`, Kislyuk jq `type`). Kislyuk `-y` emits YAML; `-Y` can add round-trip metadata that changes filter assumptions. Both commands are **documented, not executed**; neither provider is installed. An unsupported option is a diagnostic hypothesis, not proof of malformed YAML.

**Retest and defend:** Record provider, version, output mode and actual scalar type when authorized tooling is available. For the negative retest, try a string-valued port and a second document under the owner validation contract; reject wrong types or document count. Never use in-place update or substitute JSON syntax checking for YAML validation. Pending until native execution.

### D12 — Truncated gzip: readable data before failure

gzip stores integrity information at the end of a member. Removing trailer bytes can leave all decompressed bytes readable while failing integrity checks. The consumer counting lines can exit zero even if the decoder fails. The full-stream contract rejects any decoder failure. The tiny fixtures are generated locally; for untrusted inputs use the bounded decoder from Lab 07, not this unbounded decoding pattern.

```bash
(
set -eu -o pipefail
gzip -t input/log.gz
gzip -dc -- input/log.gz > out/d12-valid
cmp -s input/log out/d12-valid
set +e
gzip -dc -- input/truncated.gz 2> out/d12-stderr | wc -l > out/d12-count
snapshot=("$?" "${PIPESTATUS[@]}")
set -e
[ "${snapshot[0]}" -ne 0 ] && [ "${snapshot[1]}" -ne 0 ] && [ "${snapshot[2]}" -eq 0 ] || exit 90
[ "$(cat out/d12-count)" -eq 3 ]
if gzip -t input/truncated.gz 2> out/d12-integrity; then exit 91; fi
printf 'D12: 3 readable lines; decoder failed; reject\n'
)
```

Expected stdout: `D12: 3 readable lines; decoder failed; reject`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** Record the stage vector and integrity-test error. In a separate disposable copy, change a compressed byte rather than truncating it; predict rejection without assuming the exact amount of partial output. Do not append bytes to repair a broken archive.

### D13 — Failed producer, correct output

Without pipefail, Bash reports the last command status; with pipefail it reports the rightmost nonzero stage, or zero if all pass. Capture overall status and PIPESTATUS in a single assignment immediately, before any other command. Even a byte-identical result must be rejected when the producer exits 7 under this full-processing contract.

```bash
(
set -eu -o pipefail
produce() { printf 'count=2\n'; return 7; }
set +e
set +o pipefail
produce | cat > out/d13-default
s1=("$?" "${PIPESTATUS[@]}")
set -o pipefail
produce | cat > out/d13-pipefail
s2=("$?" "${PIPESTATUS[@]}")
set -e
[ "${s1[*]}" = '0 7 0' ] && [ "${s2[*]}" = '7 7 0' ] || exit 90
cmp -s input/expected-count out/d13-default
cmp -s input/expected-count out/d13-pipefail
printf 'count=2\n' | cat > out/d13-positive
s3=("$?" "${PIPESTATUS[@]}")
[ "${s3[*]}" = '0 0 0' ]
cmp -s input/expected-count out/d13-positive
printf 'D13: default=0 pipefail=7 oracle matches; failed run rejected\n'
)
```

Expected stdout: `D13: default=0 pipefail=7 oracle matches; failed run rejected`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** Predict `9,3,0` with pipefail (3). Why is status 141 sometimes expected in a preview but not accepted in complete ETL? Do not blanket-whitelist nonzero status or treat `set -e` as a replacement for explicit checks.

### D14 — Destination collision: protect prior output

Here the policy is create-new-only, not replacement. Stage a verified candidate in the destination directory and use GNU `ln -T` to publish a regular-file hard link only when the destination does not exist. It fails on an existing destination without replacing it. The stage and destination are in one private filesystem; remove the temporary stage only after commit. This is a bounded single-writer example, not a general adversarial filesystem defense. Authorized replacement under Lesson 37 uses a separately verified same-filesystem rename.

```bash
(
set -eu -o pipefail
printf 'count=99\n' > out/d14-existing
old_inode=$(stat -c %i out/d14-existing)
sha256sum -- out/d14-existing > out/d14-old.sha256
stage=$(mktemp out/.d14.XXXXXX)
trap 'rm -f -- "$stage"' EXIT
cat input/expected-count > "$stage"
cmp -s input/expected-count "$stage"
if ln -T -- "$stage" out/d14-existing 2> out/d14-stderr; then exit 90; fi
sha256sum -c --strict out/d14-old.sha256 > /dev/null
[ "$(stat -c %i out/d14-existing)" = "$old_inode" ]
ln -T -- "$stage" out/d14-new
cmp -s input/expected-count out/d14-new
printf 'D14: collision rejected; prior inode preserved; new output verified\n'
)
```

Expected stdout: `D14: collision rejected; prior inode preserved; new output verified`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** Explain why `mv -n` may not report a skipped replacement as a failure in some implementations. Test a separately created directory and symlink destination in your own new workspace. Never remove an existing destination to force acceptance. Atomic publication does not establish durability.

### D15 — Correct digest, incorrect count

The supplied reference digest matches the wrong-count report bytes exactly. That ledger establishes byte identity only. The independent semantic oracle is two logical JSONL records, calculated from the fixture and cross-checked by the parser. The expected report is `count=2`, not `count=3`. A new checksum generated after tampering is not authentication. A digest can match while business data is wrong.

```bash
(
set -eu -o pipefail
sha256sum -c --strict out/wrong-reference.sha256 > /dev/null
[ "$(jq -s 'length' input/valid.jsonl)" -eq 2 ]
if cmp -s input/expected-count input/wrong-count; then exit 90; else [ "$?" -eq 1 ]; fi
printf 'count=2\n' > out/d15-candidate
cmp -s input/expected-count out/d15-candidate
sha256sum -- out/d15-candidate > out/d15-candidate.sha256
sha256sum -c --strict out/d15-candidate.sha256 > /dev/null
printf 'count=9\n' > out/d15-tampered
# Same byte length, but use a digest of the original bytes under the new path.
read -r expected_digest rest < out/d15-candidate.sha256
printf '%s  %s\n' "$expected_digest" out/d15-tampered > out/d15-trusted.sha256
if sha256sum -c --strict out/d15-trusted.sha256 > out/d15-trusted-check 2>&1; then exit 91; fi
sha256sum -- out/d15-tampered > out/d15-regenerated.sha256
sha256sum -c --strict out/d15-regenerated.sha256 > /dev/null
if cmp -s input/expected-count out/d15-tampered; then exit 92; else [ "$?" -eq 1 ]; fi
printf 'D15: matching digest does not establish correct count\n'
)
```

Expected stdout: `D15: matching digest does not establish correct count`. All assertions must succeed; diagnostic output retained under `out/` where shown.

**Retest and defend:** Retain the trusted digest separately from the candidate. Explain why a valid manifest without trusted provenance is insufficient, and why independent record reconciliation is necessary even when a checksum matches.

### S16 — final original-input integrity check

```bash
(
set -eu -o pipefail
sha256sum -c --strict out/input.sha256 > out/integrity-results
[ "$(wc -l < out/integrity-results)" -eq 26 ]
printf 'S16: 26 original file checks passed\n'
)
```

Expected stdout: `S16: 26 original file checks passed`. GNU sha256sum escapes filenames containing LF; the ledger can verify them without using a line-split filename loop. A checksum ledger does not report newly added unlisted files; additionally reconcile the exact inventory if a complete tree contract requires it. Author tests also compare independent pre/post digests.

## 6. Additional recall answer cues

| Prompt | Answer cue / owner |
|---|---|
| R01 | 1+2+1=4 bytes; `head -c 16` or `od -An -tx1 -N16`; may split UTF-8 or record. 01–03,22. |
| R02 | `grep -F 'a.b'` literal versus ERE wildcard; sed status zero can mean no match; use `sed -E 's/(token=)LABTOKEN_[A-Z0-9]+/\1[REDACTED]/g'` only under the validated synthetic grammar in Lab 02; tr maps/deletes/squeezes characters, not regex matches. |
| R03 | 2×3=6 pairs. Stable sorting retains equal-key relative order; key-only uniqueness can discard distinct payload. Paste aligns by row position, join by key, comm compares sorted lines. |
| R04 | tee copies stream; split chunks by selected count/size; csplit by context; fold wraps; column displays; nl numbers lines. Arbitrary chunks or formatting can break records; encoded length 4×ceil(5/3)=8 characters excluding LF/wrapping. No encryption. |
| R05 | Missing differs from present null via `has`; false and null trigger `//`, so `false // true` is true; zero remains zero. Slurp retains all values; reducer state can grow. Verify yq provider. |
| R06 | 51/58≈0.8793:1; savings (1−58/51)×100≈−13.73%. Group state grows with cardinality; sort buffer is not total RSS. Events and request IDs have different denominators; error-event rate does not establish request failure rate. |
| R07 | Preview may intentionally close the pipe; full scan rejects lost bytes. Rename controls namespace visibility, not crash durability. Idempotency prevents repeated compounding effects; reproducibility depends on inputs/code/settings; signatures require trust and keys. A failed semantic, authorization, privacy or execution gate vetoes publication. |

## 7. Independent incident challenge — do not copy the guided solutions

Fictional service team receives a small TSV transaction export and an associated JSONL log. Required contract: exact TSV header `id<TAB>region<TAB>amount`, two valid data records (`t10 east 12`, `t11 west 0`); fields separated by literal TAB, unique IDs, region east/west, nonnegative integer amount of at most six digits. LF-terminated records, no CR or NUL, ASCII subset. JSONL records each contain only `id` and `level`; valid IDs match the transaction IDs; allowed levels INFO/ERROR; unique event IDs in this small exercise are defined as the `id` field (one event per ID). Strict UTF-8, one object per nonblank line, exact fields and unique member names. These are educational restrictions, not universal business rules.

Create new fixtures independently, using only synthetic values. The valid input has expected count 2, total amount 12, east count 1 and sum 12, west count 1 and sum 0. Log records are `{"id":"t10","level":"INFO"}` and `{"id":"t11","level":"ERROR"}`; expected events 2, unique IDs 2, errors 1. Create separate variants: truncated UTF-8, malformed TSV amount, blank JSONL line, missing `level`, a repeated ID, failed producer after complete valid emission, wrong report with regenerated hash and a destination conflict. Add one filename with an embedded space and LF for inventory verification. Do not change a fixture after hashing it. If native csvkit/Miller or yq is absent, this TSV/JSONL challenge remains feasible, but it does not satisfy their separate native mastery requirements.

Deliverables:

- A private workspace inventory and trusted input hash ledger; exact tool versions and locale.
- A handwritten oracle, independent of the candidate implementation, for every valid output and failure disposition.
- An implementation using appropriate Bash, AWK and jq commands; where strict member uniqueness/encoding is needed reuse the supplied validation helpers from Lab 06 or Project 03 rather than pretending jq alone is strict. Declare limits before execution.
- A table of eight injected faults with exact expected/observed status vectors, rejection reasons and prior-output evidence. No partial publication. A correct candidate may be atomically published under a documented authorization policy; test an identical rerun and verify the bytes.
- A review of the discrepancy between record count and LF count, semantic correctness and trusted digests, and the remaining risks. Defend the workflow without AI-generated answers or the guided scripts. Manuals are permitted after the initial prediction.

**Answer boundaries for independent review:** Valid report totals are specified above; every named malformed or failed case must reject the entire run, not silently drop a record. A regenerated digest can pass byte verification and still fail semantic verification. Existing unauthorized destination remains byte-identical. An implementation with zero process status and wrong totals fails the correctness gate. This challenge is not executed as a new reference implementation in this turn; the learner must construct and verify it. Do not treat answer boundaries as evidence of execution.

## 8. Scoring, remediation and transfer

This formative workbook proposes the following 100-point rubric; it does not replace the original laboratory/project scores or the module mastery assessment.

| Category | Points | Evidence |
|---|---:|---|
| No-reference command choice and prediction | 25 | Correct tool, syntax, expected stdout/status; identify assumptions |
| Minimal reproduction and diagnostic reasoning | 25 | Path/version/locale, bytes/schema, isolated stage and cause |
| Positive and negative retests | 25 | Exact independent comparisons and status capture |
| Safety, integrity and independent defense | 25 | Preserved inputs, protected output, scope, documented limitations |
| Total | 100 | Suggested formative target 85/100, at least 70% per category |

Grade by evidence, not memorized flags. Missing D11 native execution is recorded pending for that track, not assigned a fictional passing score. All mandatory correctness, privacy, safety, loss and publication gates must pass; a high score cannot compensate for a veto. If any failure is unclear, classify pending and repeat after remediation. Log every attempt separately; never erase failed evidence. Complete the owner labs and project acceptance gates before claiming readiness. The scheduled `mastery-assessment.md` will define module-level evaluation without altering existing owner rubrics.

| Symptom category | Remediation owner | Independent transfer task |
|---|---|---|
| Scope/pattern mismatch | SC02 / Lab 01 | Search authorized corpus with explicit allowlist |
| Encoding/framing mismatch | SC07–SC08 / Labs 05–06 | Inspect bytes, validate dialect and record boundaries |
| Count/order/coercion mismatch | SC03–SC05 / Lab 03 | Reconcile duplicate policy and exact integer totals |
| Filename/batch failure | SC06 / Lab 04 | Compare NUL inventory and processed path map |
| Compressed/log failure | SC09 / Lab 07 | Reject late decoder error, preserve complete valid input |
| Pipeline/publication/integrity failure | SC10 / Lab 08 and Projects 01–03 | Prove statuses, oracle, protected output and reproducibility |

## 9. Coverage and source verification

All 15 roadmap troubleshooting cases and seven supplementary retrieval questions are mapped. R01–R07 revisit the remaining command families without repeating theoretical lessons or requiring a new executable block for every flag. Use the [cheat sheet](command-cheat-sheet.md) for exact variants. Refer to [Lab 01](Labs/01-search-and-filter-source-and-log-files.md), [Lab 03](Labs/03-awk-aggregation-and-sort-deduplication.md), [Lab 04](Labs/04-safe-batch-processing-with-spaces-in-filenames.md), [Lab 05](Labs/05-csv-validation-and-quoted-field-correctness.md), [Lab 06](Labs/06-json-and-jsonl-transformation-with-jq.md), [Lab 07](Labs/07-compressed-log-streaming-and-volume-analysis.md), and [Lab 08](Labs/08-failed-pipeline-detection-and-safe-output-publication.md) for full execution contracts. Lab 02 owns safe redaction. Downstream projects reuse the same verification gates, not the toy input schema.

Targeted current verification, 2026-12-06 (indexed extracts or opened documentation; not full manuals read line-by-line). Local execution checks use the installed versions, not necessarily the current documentation version.

| Reference | Scope / evidence |
|---|---|
| [GNU grep manual via man7](https://man7.org/linux/man-pages/man1/grep.1.html) | D01 exit status, D03 anchored search; retrieved extract |
| [ripgrep upstream guide](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md) | D02 ignore and scope; retrieved extract |
| [GNU Bash pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) | D12/D13 default and pipefail status; retrieved extract |
| [GNU Bash reference manual](https://www.gnu.org/software/bash/manual/bash.html) | PIPESTATUS, Bash shell semantics; retrieved extract and local test |
| [GNU Coreutils FAQ](https://www.gnu.org/software/coreutils/faq/coreutils-faq.html) | D06 compatible join and sorting keys; retrieved extract |
| [jq 1.7 manual](https://jqlang.org/manual/v1.7/) | D10 raw and ordinary input, JSON filters; opened versioned docs |
| [CPython CSV documentation](https://docs.python.org/3/library/csv.html) | D05 format-aware parsing and newline handling; opened newer docs, local Python 3.13 test |
| [Mike Farah yq evaluate](https://mikefarah.gitbook.io/yq/commands/evaluate) | D11 v4 syntax; retrieved extract; execution pending |
| [Kislyuk yq CLI documentation](https://github.com/kislyuk/yq/blob/main/docs/cli-doc.txt) | D11 wrapper, -y and -Y; retrieved extract; execution pending |
| [GNU gzip invocation](https://www.gnu.org/software/gzip/manual/html_node/Invoking-gzip.html) | D12 integrity testing; retrieved extract plus local test |
| [Linux rename(2)](https://man7.org/linux/man-pages/man2/rename.2.html) | D14 replacement versus create-new policy; opened documentation |

Four direct GNU documentation URLs (join options, uniq, SHA-2 utilities, safe filename handling) could not be retrieved. Relevant local installed help, bounded tests and the inherited source register in the cheat sheet are used; no claim of fresh retrieval for the failed URLs. Other owner references (GNU sed/AWK/Findutils/Coreutils, iconv, RFC 4648/8259, YAML 1.2.2 and JSON Lines) are inherited, not independently re-read in full. Exhaustive multi-source corroboration and cross-platform testing remain pending. No native optional-tool claim follows from a documented command.

## 10. Author execution and review evidence

Reference environment: Debian GNU/Linux 13.3, Bash 5.2.37, GNU Coreutils 9.7, jq 1.7, ripgrep 14.1.1, gzip 1.13, mawk 1.3.4 and CPython 3.13.5. Author ran the extracted exact Markdown blocks in a fresh private directory as `nobody`, with clean PATH `/usr/bin:/bin`, LC_ALL=C, TZ=UTC, no profiles and a 10-second external timeout per block. Setup and each solution ran in the generated lab directory as appropriate, preserving common input files; the setup root-refusal probe exited 1 before creating a fixture. All sixteen final Bash syntax checks and execution blocks passed, with expected stdout and zero final status; solution assertions checked the expected failures and independent comparisons. The original 26 file digests and exact inventory were also compared independently before and after the solution run. All 11 unique local Markdown link targets resolve. All 36 prior local Markdown files remain unchanged. No earlier suite was rerun. D11 and the two optional CSV commands remain documented only; independent learner retests, additional recall questions and the independent incident challenge were not executed as a new suite.

**Correction and re-review:** D10 initially failed because the tested jq 1.7 per-input `jq -Rc 'fromjson'` emitted a runtime error on the blank line but returned zero after the final valid line. The revised demonstration explicitly checks that masked failure and uses `jq -Rnc 'inputs | fromjson'` as a single invocation, which emitted a valid prefix then returned 5 on the invalid fixture. The full sixteen-block suite was rerun successfully. A separate authoring count check reconciled 26 fixture files (not an initial draft estimate of 24). No input changes or earlier lesson changes were made. This evidence does not establish arbitrary JSON conformance.

| Block | Observed final stdout | Status |
|---|---|---|
| S00 | `ready` | 0 / pass |
| D01 | `D01: no-match=1 missing=2 match=0` | 0 / pass |
| D02 | `D02: default=1 explicit=1 authorized-expanded=2` | 0 / pass |
| D03 | `D03: CRLF=7 LF=6 exact-match restored` | 0 / pass |
| D04 | `D04: truncated UTF-8 rejected; valid bytes preserved` | 0 / pass |
| D05 | `D05: cut incorrect; parsed name and ID preserved; bad CSV rejected` | 0 / pass |
| D06 | `D06: unsorted rejected; 2 exact joined rows` | 0 / pass |
| D07 | `D07: adjacent=3 global=2` | 0 / pass |
| D08 | `D08: naive=17; malformed rejected; valid sum=5` | 0 / pass |
| D09 | `D09: LF inventory=3 actual paths=2 bytes=3` | 0 / pass |
| D10 | `D10: per-input error masked; single-invocation parser rejects blank` | 0 / pass |
| D12 | `D12: 3 readable lines; decoder failed; reject` | 0 / pass |
| D13 | `D13: default=0 pipefail=7 oracle matches; failed run rejected` | 0 / pass |
| D14 | `D14: collision rejected; prior inode preserved; new output verified` | 0 / pass |
| D15 | `D15: matching digest does not establish correct count` | 0 / pass |
| S16 | `S16: 26 original file checks passed` | 0 / pass |
| D11 | Not executed — both yq providers unavailable | Pending |


## 11. Mandatory review register

Adapted from the original 76 roadmap review criteria. `Bounded pass` means a representative tested drill, not exhaustive conformance. `Mapped` means topic or owner cross-reference, not independent rerun. `Reviewed` refers to written explanation. `Conditional` records a blocker. All original criterion labels retained; out-of-scope module-wide verification cannot be approved by this supporting file.

| # | Review criterion | Disposition | Evidence / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Exact requested file; freeze conditions remain in §12 |
| 2 | Curriculum alignment | Mapped | §1 parent stage and roadmap, §3 owning lessons |
| 3 | Project tree coverage | Mapped | Three matching trees, 59 intended files; earlier 19 bodies unavailable |
| 4 | Topic completeness | Reviewed | All 15 required scenarios, R01–R07 additional retrieval |
| 5 | Technical accuracy | Bounded pass | 16 runnable blocks; D10 corrected and rerun |
| 6 | Source verification | Conditional | §9 current sources and inherited references; four retrieval failures |
| 7 | Learning sequence | Reviewed | Four progressive rounds then independent challenge |
| 8 | Beginner accessibility | Reviewed | Entry diagnostic, small fixtures, solutions separated |
| 9 | Technical depth | Reviewed | Status, semantic, scope and resource tradeoffs; owner depth |
| 10 | Text and binary data accuracy | Bounded pass | D03 D04 D09 byte/record distinction; R01 |
| 11 | Character encoding accuracy | Bounded pass | D04 truncated UTF-8; no exhaustive decoder tests |
| 12 | Data-volume calculation accuracy | Bounded pass | D03 7→6 bytes; D09 2 paths/3 bytes; R01 R04 R06 calculations |
| 13 | Large-file inspection | Reviewed | R01 preview limitations; no new large-file benchmark |
| 14 | Grep accuracy | Bounded pass | D01 match/no match/missing; D03 anchor |
| 15 | Regular expression accuracy | Reviewed | D03 anchored matching, D08 validation, R02 BRE/ERE intent and owner cheat sheet |
| 16 | Shell quoting accuracy | Bounded pass | D09 quoted arguments, D13 status snapshot |
| 17 | Ripgrep accuracy | Bounded pass | D02 scope default/explicit/authorized expansion |
| 18 | Field-extraction accuracy | Bounded pass | D05 incorrect cut on quoted CSV |
| 19 | Dataset combination accuracy | Bounded pass | D06 sorted join, R03 paste/comm and pair cardinality |
| 20 | Sorting accuracy | Bounded pass | D06 join-key sorting, D07 global exact-line sort |
| 21 | Locale-dependent behavior | Reviewed | C locale fixed; Unicode and other locales not newly tested |
| 22 | Deduplication accuracy | Bounded pass | D07 adjacent versus global exact-line behavior |
| 23 | Character transformation | Reviewed | R02 tr and D03 interior-CR caution; owner lessons |
| 24 | Sed accuracy | Bounded pass | D03 GNU sed trailing CR removal; R02 substitution cue |
| 25 | Safe file editing | Bounded pass | D03 separate candidate, D14 protected publication |
| 26 | AWK processing accuracy | Bounded pass | D08 field grammar and sum |
| 27 | AWK transformation accuracy | Bounded pass | D08 numeric coercion; formatting controlled |
| 28 | Aggregation accuracy | Bounded pass | D08 17 versus 5; R03 and challenge totals |
| 29 | Bulk-processing accuracy | Bounded pass | D09 NUL xargs, read-only worker |
| 30 | Filename-handling safety | Bounded pass | D09 LF/space filenames; no arbitrary-byte conformance |
| 31 | Stream splitting and formatting | Reviewed | R04 split/context/display; column unavailable; no new split execution |
| 32 | Binary inspection accuracy | Bounded pass | D03 D04 od; xxd/hexdump remain unavailable |
| 33 | Encoding-conversion accuracy | Bounded pass | D04 invalid UTF-8 and exact valid bytes; charset scope limited |
| 34 | Base64 accuracy | Reviewed | R04 5 bytes → 8 characters; no new Base64 execution |
| 35 | Line-ending normalization | Conditional | D03 GNU sed alternative tested; native dos2unix/unix2dos absent |
| 36 | CSV and TSV accuracy | Bounded pass | D05 quoted CSV; independent challenge TSV contract |
| 37 | Structured CSV parsing | Conditional | D05 reference probe passed; native CSV utilities pending |
| 38 | JSON format accuracy | Bounded pass | D10 valid JSON values; R05 missing/null distinction; conformance pending |
| 39 | Jq processing accuracy | Bounded pass | D10 observed status masking and single-invocation repair |
| 40 | JSONL processing accuracy | Bounded pass | D10 blank-line rejection; strict schema owned by Lab 06 |
| 41 | YAML processing accuracy | Conditional | D11 documentation-only YAML; native execution pending |
| 42 | Yq implementation compatibility | Conditional | D11 separate providers; both absent |
| 43 | Compressed-stream processing | Bounded pass | D12 gzip round-trip and truncated member; zstd owner not rerun |
| 44 | Log-processing accuracy | Bounded pass | D01 severity anchor; D12 volume; R06 event/request grain |
| 45 | Data-validation accuracy | Bounded pass | D04 D05 D08 D10 rejection cases; full validation owner mapped |
| 46 | Data-transformation correctness | Bounded pass | D03 D05–D10, D13–D15 comparisons |
| 47 | Streaming and memory behavior | Reviewed | R05–R06 retained state and bounded pipe distinction |
| 48 | Pipeline failure handling | Bounded pass | D12 decoder failure and D13 status vectors |
| 49 | Safe output publication | Bounded pass | D14 create-new-only hard-link commit; rename owner mapped |
| 50 | Idempotency and reproducibility | Reviewed | R07 and independent rerun requirement; no new rename/idempotency suite |
| 51 | Large-data processing | Reviewed | R06 sort buffer/cardinality; no new benchmark |
| 52 | Data provenance accuracy | Reviewed | D15 trusted reference distinction, R07 provenance |
| 53 | Data-integrity verification | Bounded pass | D15 semantic versus digest tests; S16 26 hashes |
| 54 | ETL project accuracy | Mapped | Project 01 transfer challenge; not rerun |
| 55 | ML dataset profiling | Mapped | Project 02 semantic/integrity transfer; not rerun |
| 56 | AI inference log-analysis project | Mapped | Project 03 log metrics and strict schema; not rerun |
| 57 | Command and pipeline verification | Bounded pass | 16 syntax/execution blocks; one native scenario pending |
| 58 | Platform compatibility | Conditional | GNU/Linux only; implementation-specific examples labeled |
| 59 | Troubleshooting methodology | Reviewed | §2 eight-step loop; all required scenarios |
| 60 | Evidence integrity | Bounded pass | Exact stdout/exit checks, original fixture digest verification, limitations |
| 61 | Practical applicability | Mapped | Service-team incident challenge and owner labs/projects |
| 62 | Practical safety and accessibility | Bounded pass | Private non-root workspace and root refusal; resource quotas not comprehensive |
| 63 | Data protection | Bounded pass | 26 original inputs preserved and D14 prior inode/hash |
| 64 | Security and privacy | Reviewed | §2 synthetic-only authorization, escalation; no real secrets |
| 65 | Redaction correctness | Mapped | R02 narrow synthetic token grammar and Lab 02; no new redaction suite |
| 66 | Resource and cost awareness | Reviewed | §2 bounded budget and R06 memory/scratch concepts |
| 67 | Laboratory coverage | Mapped | All eight labs referenced or identified by owner |
| 68 | Practical project coverage | Mapped | All three project contexts; no new project execution |
| 69 | Supporting document coverage | Mapped | Module README, cheat sheet, owner assessment guides, scheduled remaining docs |
| 70 | Prerequisite management | Reviewed | Entry diagnostics and owner references |
| 71 | Scope management | Reviewed | Recall/troubleshooting workbook, no unrelated topics |
| 72 | Learning outcomes | Reviewed | §1 prediction, diagnosis, verification and defense objectives |
| 73 | Assessment coverage | Reviewed | §7 independent challenge and §8 formative scoring; learner pending |
| 74 | Industry relevance | Reviewed | Service data quality, ML and AI logs; synthetic scope |
| 75 | Structural consistency | Bounded pass | Exact path, tree check, relative links and prior-file hashes |
| 76 | Objective fulfillment | Conditional | Requested workbook complete; outstanding freeze requirements remain |

## 12. Finalization and freeze requirements

Reviewed supporting-document candidate. Restore and inspect Lessons 01–19; obtain the exact original upstream reference revision; complete native missing-tool tracks (including yq and CSV utilities); resolve portability, comprehensive resource isolation, concurrent-writer and crash-durability limitations; complete exhaustive source corroboration, learner execution and independent review. The fourteen executable drill solutions and one documentation-only scenario cover the requested troubleshooting cases, not every failure mode. The additional recall questions, synthetic fixtures, formative rubric, challenge and evidence template are author-designed, not changes to original contracts. Previous lesson, laboratory and project suites were not rerun. No unconditional freeze approval. Record defects, correct one cause and rerun affected tests before changing any status. Next scheduled file: `learning-notes.md` (57/59); not generated here.
