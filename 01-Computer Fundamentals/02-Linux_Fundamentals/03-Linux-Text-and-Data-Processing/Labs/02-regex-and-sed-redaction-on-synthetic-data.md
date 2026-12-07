# Lab 02 — Regex and sed redaction on synthetic data

**File:** `02-regex-and-sed-redaction-on-synthetic-data.md`  
**Discipline:** `01-Computer Fundamentals/` · **Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/` · **Directory:** `Labs/`  
**Scheduled file:** 41/59 · **Lab:** 02/08 · **Version:** 1.0 — reviewed candidate, freeze conditional.  
**Review date:** 2026-12-06.

## 1. Purpose, prerequisites and scope

Apply lessons 06, 13 and 14 to a privacy-conscious text transformation. You will declare a narrowly supported input grammar, predict positive and negative matches, redact only declared fields using GNU sed, independently verify the result, and refuse publication whenever the policy cannot be established. A clean-looking output or exit status zero is not proof of redaction.

The available module roadmap `03-Linux-Text-and-Data-Processing(2).md` §6 specifies `redact.txt`, synthetic token variants, multiline and quoted fields, `grep -E`, `sed -E`, `cmp`, `sha256sum`, a single space-delimited token grammar, fresh staging output, literal-token absence, preservation of unaffected fields and original hashes, a negative-test report, and a fresh independent corpus. The original attached `Pasted text(20261204-222516).txt` and available `Computer_Fundamentals(20261204-222049).md` have matching normalized module subtrees (59 Markdown files, 12 child directories). The exact named `Computer_Fundamentals(2).md` revision is unavailable. Earlier lessons 01–19 are not present as bodies here; their intended prerequisites are taken from the roadmap, not from a claim of complete review. The expanded fixtures, strict contract, helper, limits, answer keys and scoring are instructional design choices.

| Prerequisite | Admission question |
|---|---|
| Lesson 06 — regular expressions | What is the difference between `a.b` and `a\.b`? What do `^`, `$`, `+` and `(…)` do? |
| Lessons 13–14 — sed | What does `\1` preserve in a replacement? Why is `-i` prohibited here? |
| Lab 01 — search | Distinguish grep statuses 0, 1 and 2; explain why a negative search must distinguish no match from an I/O error. |
| Lessons 01, 23, 25 | Explain ASCII bytes, LF, CRLF and why a multiline record cannot be validated by counting lines alone. |
| Lessons 34, 36–39 (reuse) | Explain schema gates, failure propagation, staging, deterministic output, exact comparison and baseline checksums. |
| Upstream command-line and filesystem modules | Explain single quotes, redirection, permissions, regular files and symlinks. |

Remediate any failed prerequisite before starting. No Python knowledge, cloud resources, real credentials, network or package installation is required. JSON/CSV/YAML redaction requires a format-aware parser; those formats are out of scope, not silently transformed. This lab does not teach a general secret detector, production DLP, irreversible anonymization, encryption or compliance certification.

**Outcomes:** Independently derive an ERE from a field contract; explain capture groups and ordered substitutions; prove safe positive and negative cases; detect leaks and over-redaction; preserve source integrity and prior results; submit independently verified evidence. Suggested duration: 15 minutes admission, 45–60 guided work, 25 failure experiments, 30–45 independent work, 20 review = 135–165 minutes.

## 2. Mental model and policy

```text
Synthetic input + immutable baseline
  -> byte/size/LF checks -> full-record allowlist
  -> sed transformations into private staging
  -> independent expected bytes + line count + literal leak checks
  -> input hash recheck -> publish new name only
Any failed gate -> reject candidate; keep prior output and input unchanged
```

Redaction replaces a value with an approved placeholder. Masking may expose a portion of the value; hashing maps data to a digest; pseudonymization replaces identifiers with surrogates. None automatically makes a dataset anonymous. Removing a secret after logging does not invalidate copies already collected. Prevent logging secrets at the source, minimize fields and enforce access/retention controls. If a real credential is discovered, follow authorized incident response, including revocation/rotation as appropriate; never copy it into this lab. [S1]

### 2.1 Supported grammar (explicitly narrow)

Each input is a regular non-symlink file in our private workspace, 1–4096 bytes, 1–50 LF-terminated physical records, ASCII printable bytes plus LF only, no empty records. Each line is one record with exactly one ASCII space between fields, fixed field order, lowercase keys, no quoting or escaping. Only these forms are accepted:

```text
user=demo token=LABTOKEN_ALPHA
user=guest token=LABTOKEN_B7 req=req-42 level=INFO
```

Formal ERE for whole records (used with `grep -Ex`):

```text
user=(demo|guest) token=LABTOKEN_[A-Z0-9]{1,24}( req=req-[0-9]{1,6} level=(INFO|ERROR))?
```

The prefix `LABTOKEN_` is an intentionally artificial marker, not a real credential format. The optional request/severity pair must appear together. Repeated token values across records are allowed; multiple token fields in one record are not. `user=demo` is deliberately normalized to `user=synthetic` per roadmap; `user=guest`, request IDs, level, record order and exact spacing must remain unchanged. Every token value becomes `[REDACTED]`. This is a one-way input/output contract: already-redacted records are rejected as new raw inputs. Identical raw inputs yield identical output bytes, but output collision is rejected rather than overwritten.

| Case | Policy |
|---|---|
| `user=demo token=LABTOKEN_A` | Accept, normalize demo and redact token. |
| `user=guest token=LABTOKEN_Z9 req=req-12 level=ERROR` | Accept; preserve guest, request and level. |
| Uppercase `TOKEN=`, lowercase token suffix | Reject unsupported case. |
| Quoted, escaped, empty, repeated or reordered fields | Reject; do not guess value boundaries. |
| Unknown key, arbitrary free-text message, email or non-lab token | Reject rather than assume non-sensitive. |
| Multiline continuation, CRLF, tab, NUL, non-ASCII, missing final LF | Reject under this explicit byte contract. |
| Empty input, blank line, oversize or excessive records | Reject. |

A regex allowlist is not a proof that arbitrary text is safe. Even a syntactically allowed ID could carry sensitive semantics in a real system; here the only source is deliberately generated fixtures. A record can be syntactically valid but semantically prohibited. The narrow allowlist avoids unknowable token boundaries; production needs independently designed field classification, structured parsing, data minimization and adversarial testing.

### 2.2 Mechanism and command recall

GNU sed normally reads a line into pattern space, removes its terminating LF from that space, executes commands in order, and prints the resulting pattern space unless automatic printing is suppressed. `-E` selects ERE; parentheses capture subexpressions, `+` means one or more, `{m,n}` bounds repetitions, `?` makes a group optional. Single quotes protect regex and replacement backslashes from the shell. A replacement `\1` expands the first captured group; `&` expands the complete matched text and can inadvertently restore the secret. `g` replaces all non-overlapping matches in the current pattern space, not every conceivable occurrence in every encoding. `-e` adds an ordered command; `-i` is not used. A successful sed run can perform zero substitutions. [S2–S5]

| Command | Purpose / pitfall |
|---|---|
| `grep -Ex -e "$grammar" -- "$file"` | Whole-line ERE selection; a positive result means at least one line, not every line. |
| `grep -Evx -e "$grammar" -- "$file"` | Select nonconforming lines. Require status 1 (no invalid lines) after proving nonempty input; reject errors. |
| `sed -E -e 's/(token=)LABTOKEN_[A-Z0-9]{1,24}/\1[REDACTED]/g' -e 's/^user=demo /user=synthetic /'` | Applied only after validation, captures key and preserves other fields. |
| `grep -F -f "$canaries" -- "$candidate"` | Search fixed strings from a private nonempty list of original synthetic values; status 1 required. Never report matches. |
| `wc -l`, `wc -c` | LF count and byte count; this contract requires LF termination. |
| `cmp -s -- A B` | Exact byte comparison: 0 equal, 1 different, 2 trouble in GNU cmp. |
| `sha256sum --check --strict` | Recheck baseline bytes; not a guarantee of privacy or authenticity. |
| `mktemp -d`, `ln -T -- source destination` | Private candidate directory and no-overwrite publication by hard link in one local filesystem. |

Never concatenate untrusted data into sed code or evaluate it as shell source. BRE and ERE syntax differ; GNU and BSD `sed -i` differ; all lab commands are for the admitted GNU/Linux environment. GNU grep `-q` may hide a later error after a match, so do not use it for full verification. [S3–S8]

## 3. Safety and environment

Use an ordinary-user Linux VM, WSL2 guest-native filesystem or private authorized container. No sudo, real logs, credentials, personal data, broad filesystem scans, network calls, `set -x`, destructive commands against user files or in-place editing. Only fixed synthetic inputs in the new lab root. Use a private trusted parent directory; do not introduce other writers, mount changes or concurrent mutations. The shell harness is not hardened for hostile paths/TOCTOU. Output names are controlled by this exercise; never point them at production. Keep canary lists and candidate evidence private, and submit statuses/counts/hashes of synthetic fixtures only. Do not use a checksum of a low-entropy real secret as shareable evidence.

Budget: 4096 bytes per admitted input, <=50 records, 1–24 suffix chars; allow 10 MiB scratch and at least 20 MiB available before setup. Check `df -h .`, `df -i .` and `id -u`. Use a 5-second timeout around each full transform, 60 seconds for the full test suite in author review. These are learning limits, not OS memory limits or storage quotas. If a required tool is missing, stop and use an authorized GNU/Linux environment; do not install it automatically. No real disk filling, process killing or privilege changes. On failure stop, preserve raw files and old result, diagnose inside workspace, and rerun in a fresh workspace. Cleanup only the known temporary names the helper created. An abrupt kill may leave a private candidate; do not publish it without fresh verification. [S1, S8]

## 4. Guided laboratory (G01–G10)

Run in order in one dedicated Bash session (`bash --noprofile --norc`) opened in your approved parent. Do not paste into a primary interactive shell: unexpected assertions deliberately exit this dedicated shell. Predict each expected result before execution. `set -euo pipefail` is defense in depth, not an error-policy substitute. Capture expected nonzero statuses immediately and explicitly. The supplied helper infrastructure reuses earlier shell lessons; you do not need to develop the helper before learning the redaction rule.

### G01 — Prepare fixtures, oracle and immutable baseline

```bash
# G01
set -euo pipefail
umask 077
export LC_ALL=C
[[ $(id -u) != 0 ]] || { echo 'non-root required' >&2; exit 1; }
for tool in grep sed cmp sha256sum mktemp ln tr wc tail stat timeout bash cat mkdir rm rmdir id; do
  command -v "$tool" >/dev/null || exit 1
done
lab=$(mktemp -d ./redaction-lab.XXXXXX)
cd -- "$lab"
mkdir input expected evidence output
cat > input/redact.txt <<'EOF'
user=demo token=LABTOKEN_ALPHA
user=guest token=LABTOKEN_B7 req=req-42 level=INFO
user=demo token=LABTOKEN_ALPHA req=req-43 level=ERROR
EOF
cat > expected/redact.txt <<'EOF'
user=synthetic token=[REDACTED]
user=guest token=[REDACTED] req=req-42 level=INFO
user=synthetic token=[REDACTED] req=req-43 level=ERROR
EOF
printf '%s\n' 'known-good prior result' > output/previous.txt
sha256sum -- input/redact.txt > evidence/baseline.sha256
sha256sum -- output/previous.txt > evidence/previous.sha256
sha256sum -- expected/redact.txt > evidence/oracle.sha256
{ sed --version | sed -n '1p'; grep --version | sed -n '1p';
  cmp --version | sed -n '1p'; sha256sum --version | sed -n '1p';
  printf 'Bash %s\n' "$BASH_VERSION"; } > evidence/versions.txt
printf 'workspace ready; raw records=%s\n' "$(wc -l < input/redact.txt)"
```

Expected stdout:

```text
workspace ready; raw records=3
```

The oracle is written by hand from the declared policy, not by running the tested sed expression twice. Three records, three redaction operations and two distinct token values. Two demo users change; one guest stays. SHA-256 baseline files contain synthetic paths and hashes only. Protect the oracle from accidental regeneration.

### G02 — Predict matches and negative controls

```bash
# G02
grammar='user=(demo|guest) token=LABTOKEN_[A-Z0-9]{1,24}( req=req-[0-9]{1,6} level=(INFO|ERROR))?'
[[ $(grep -Ec -x -e "$grammar" -- input/redact.txt) == 3 ]]
rc=0
grep -Evx -e "$grammar" -- input/redact.txt >/dev/null || rc=$?
[[ $rc == 1 ]]
# The positive search alone would accept a mixed corpus.
printf '%s\n' 'user=demo token=LABTOKEN_Z' 'user=demo TOKEN=LABTOKEN_Z' > input/mixed.txt
[[ $(grep -Ec -x -e "$grammar" -- input/mixed.txt) == 1 ]]
[[ $(grep -Evc -x -e "$grammar" -- input/mixed.txt) == 1 ]]
printf 'valid=3; invalid=0; mixed valid=1 invalid=1\n'
```

Expected stdout:

```text
valid=3; invalid=0; mixed valid=1 invalid=1
```

Explain why a single positive match cannot authorize the whole dataset. `grep -c` counts lines, not capture groups or occurrences. The negative search status is checked without suppressing errors. On a zero-byte file it also returns 1, so existence, size and count gates must precede it.

### G03 — Capture groups, ampersand and ordered replacements

```bash
# G03
printf '%s\n' 'user=demo token=LABTOKEN_A' | \
  sed -E -e 's/(token=)LABTOKEN_[A-Z0-9]+/\1[REDACTED]/g' \
         -e 's/^user=demo /user=synthetic /' > evidence/one.txt
printf '%s\n' 'user=synthetic token=[REDACTED]' > expected/one.txt
cmp -s -- expected/one.txt evidence/one.txt
# Negative controls use artificial strings only; keep their raw output private.
printf '%s\n' 'token=LABTOKEN_A token=LABTOKEN_B' | \
  sed -E 's/(token=)LABTOKEN_[A-Z0-9]+/\1[REDACTED]/' > evidence/first-only.txt
printf '%s\n' 'token=[REDACTED] token=LABTOKEN_B' > expected/first-only.txt
cmp -s -- expected/first-only.txt evidence/first-only.txt
printf '%s\n' 'token=LABTOKEN_A token=LABTOKEN_B' | \
  sed -E 's/(token=)LABTOKEN_[A-Z0-9]+/\1[REDACTED]/g' > evidence/global.txt
printf '%s\n' 'token=[REDACTED] token=[REDACTED]' > expected/global.txt
cmp -s -- expected/global.txt evidence/global.txt
printf '%s\n' 'token=LABTOKEN_A' | sed -E 's/token=LABTOKEN_[A-Z0-9]+/&[REDACTED]/' > evidence/ampersand.txt
printf '%s\n' 'token=LABTOKEN_A[REDACTED]' > expected/ampersand.txt
cmp -s -- expected/ampersand.txt evidence/ampersand.txt
printf 'capture=pass; first/global/ampersand oracles=pass\n'
```

Expected stdout:

```text
capture=pass; first/global/ampersand oracles=pass
```

`&` retains the entire match, so merely adding a marker is not redaction. Even if `g` handles both tokens in this micro-example, two token fields are not admitted by our actual contract. Never use the permissive demonstration as the publication pipeline.

### G04 — Show why a naive pattern leaks or changes the wrong field

```bash
# G04
cat > input/naive.txt <<'EOF'
user=demo TOKEN=LABTOKEN_A
user=demo token="LABTOKEN_A LABTOKEN_B"
user=demo token=LABTOKEN_A
LABTOKEN_B
user=demo not_token=LABTOKEN_A
EOF
sed -E 's/(token=)[^ ]+/\1[REDACTED]/g' input/naive.txt > evidence/naive.txt
cat > expected/naive.txt <<'EOF'
user=demo TOKEN=LABTOKEN_A
user=demo token=[REDACTED] LABTOKEN_B"
user=demo token=[REDACTED]
LABTOKEN_B
user=demo not_token=[REDACTED]
EOF
cmp -s -- expected/naive.txt evidence/naive.txt
[[ $(grep -Fc -e 'LABTOKEN_' -- evidence/naive.txt) == 3 ]]
# A zero-status sed result can have made no replacements.
printf '%s\n' 'TOKEN=LABTOKEN_Z' > input/no-match.txt
sed -E 's/(token=)[^ ]+/\1[REDACTED]/g' input/no-match.txt > evidence/no-match.txt
cmp -s -- input/no-match.txt evidence/no-match.txt
printf 'naive leakage lines=3; no-match sed status=0\n'
```

Expected stdout:

```text
naive leakage lines=3; no-match sed status=0
```

The quoted value is truncated, uppercase is untouched, a continuation line leaks and the `not_token` field is modified even though it is a different key. These are concrete reasons to reject unsupported formats before transformation. A real parser must establish field boundaries and semantics before redaction. Do not add arbitrary case-insensitive switches or broad `.*` to conceal a contract violation.

### G05 — Install the bounded, fail-closed reference helper

The script accepts exactly four arguments: source, separately written expected output, source checksum ledger and a **new controlled destination under `output/`**. Use only these fixed lab paths; not a general-purpose public CLI. Failure codes: 10 admission, 11 invalid grammar, 12 processing error, 13 candidate mismatch/count/leak, 14 changed source, 15 publication failure. Unexpected system errors also fail nonzero. It never emits raw matching records, and stderr uses generic descriptions. All commands are static. GNU `ln -T` publishes a new name without overwriting; use only a same-filesystem local private workspace. No crash-durability or concurrent-writer guarantee.

```bash
# G05
cat > redact.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
umask 077
export LC_ALL=C
fail() { printf 'rejected: %s\n' "$2" >&2; exit "$1"; }
[[ $# == 4 ]] || fail 10 arguments
src=$1 oracle=$2 baseline=$3 dest=$4
[[ $src == input/* && $oracle == expected/* && $baseline == evidence/* && $dest == output/* ]] || fail 10 scope
# Paths and directories are author-controlled; no hostile/concurrent path changes.
for p in "$src" "$oracle" "$baseline"; do
  [[ -f $p && ! -L $p ]] || fail 10 regular-file-required
done
size=$(stat -c '%s' -- "$src") || fail 10 stat
(( size >= 1 && size <= 4096 )) || fail 10 size
scratch=$(mktemp -d output/.redact.XXXXXX) || fail 12 staging
cleanup() {
  rm -f -- "$scratch/ascii" "$scratch/last" "$scratch/lf" "$scratch/candidate" "$scratch/canaries" "$scratch/source.sha256"
  rmdir -- "$scratch"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
# Bind the trusted ledger to this exact source path and byte digest.
sha256sum -- "$src" > "$scratch/source.sha256" || fail 12 hash
cmp -s -- "$baseline" "$scratch/source.sha256" || fail 14 baseline
tr -cd '\012\040-\176' < "$src" > "$scratch/ascii" || fail 12 byte-filter
cmp -s -- "$src" "$scratch/ascii" || fail 10 bytes
tail -c 1 -- "$src" > "$scratch/last" || fail 12 last-byte
printf '\n' > "$scratch/lf" || fail 12 newline
cmp -s -- "$scratch/last" "$scratch/lf" || fail 10 final-LF
n=$(wc -l < "$src") || fail 12 count
(( n >= 1 && n <= 50 )) || fail 10 records
grammar='user=(demo|guest) token=LABTOKEN_[A-Z0-9]{1,24}( req=req-[0-9]{1,6} level=(INFO|ERROR))?'
rc=0
grep -Evx -e "$grammar" -- "$src" >/dev/null || rc=$?
case $rc in 1) ;; 0) fail 11 grammar ;; *) fail 12 grep-error ;; esac
# Extract known synthetic canaries independently using field splitting after admission.
while IFS=' ' read -r user token rest; do
  printf '%s\n' "${token#token=}" || fail 12 canaries
done < "$src" > "$scratch/canaries" || fail 12 canaries
[[ -s $scratch/canaries ]] || fail 13 empty-canaries
sed -E -e 's/(token=)LABTOKEN_[A-Z0-9]{1,24}/\1[REDACTED]/g' \
       -e 's/^user=demo /user=synthetic /' -- "$src" > "$scratch/candidate" || fail 12 sed
out_n=$(wc -l < "$scratch/candidate") || fail 12 count
[[ $out_n == "$n" ]] || fail 13 count-mismatch
rc=0
grep -F -f "$scratch/canaries" -- "$scratch/candidate" >/dev/null || rc=$?
[[ $rc == 1 ]] || fail 13 canary-match-or-search-error
rc=0
grep -F -e 'LABTOKEN_' -- "$scratch/candidate" >/dev/null || rc=$?
[[ $rc == 1 ]] || fail 13 prefix-match-or-search-error
outgrammar='user=(synthetic|guest) token=\[REDACTED\]( req=req-[0-9]{1,6} level=(INFO|ERROR))?'
rc=0
grep -Evx -e "$outgrammar" -- "$scratch/candidate" >/dev/null || rc=$?
[[ $rc == 1 ]] || fail 13 output-schema
cmp -s -- "$oracle" "$scratch/candidate" || fail 13 oracle-mismatch
sha256sum --check --strict --status -- "$baseline" || fail 14 changed-source
ln -T -- "$scratch/candidate" "$dest" 2>/dev/null || fail 15 publication
printf 'published records=%s\n' "$n"
EOF
bash -n redact.sh
printf 'reference helper syntax valid\n'
```

Expected stdout:

```text
reference helper syntax valid
```

The independent oracle is a critical correctness gate: output shape and no canary do not detect a wrong request ID or changed severity. The ledger is a trusted, manually prepared one-file ledger in this exercise. Exact comparison to a freshly generated ledger binds it to the specified source path and digest; this is not a signature or authenticity proof. The script is deliberately scoped to known fixtures, not a hostile-input API. `trap` cleans only its own named files; an abrupt kill may leave private scratch. Hard-link publication is not a substitute for `fsync`, transactions or a concurrent-writer protocol. Reuse lesson 37 for details.

### G06 — Run the valid workflow and reconcile evidence

```bash
# G06
timeout 5s bash redact.sh input/redact.txt expected/redact.txt evidence/baseline.sha256 output/redact.txt
cmp -s -- expected/redact.txt output/redact.txt
sha256sum --check --strict --status -- evidence/baseline.sha256
sha256sum --check --strict --status -- evidence/oracle.sha256
[[ $(grep -Fc -e '[REDACTED]' -- output/redact.txt) == 3 ]]
[[ $(grep -Ec '^user=synthetic ' -- output/redact.txt) == 2 ]]
[[ $(grep -Ec '^user=guest ' -- output/redact.txt) == 1 ]]
sha256sum -- output/redact.txt > evidence/published.sha256
printf 'exact oracle and input integrity=pass\n'
```

Expected stdout:

```text
published records=3
exact oracle and input integrity=pass
```

Expected published file:

```text
user=synthetic token=[REDACTED]
user=guest token=[REDACTED] req=req-42 level=INFO
user=synthetic token=[REDACTED] req=req-43 level=ERROR
```

By hand, 3/3 token fields were replaced, 2/3 user fields normalized, and 2/2 request IDs and severity levels preserved. These ratios are coverage of a known tiny corpus, not a measured recall of all sensitive information. The output may be longer or shorter than input: compare exact bytes to the oracle rather than requiring equal byte count.

### G07 — Generate malformed and boundary fixtures

```bash
# G07
printf '%s\n' 'user=demo TOKEN=LABTOKEN_A' > input/case.txt
printf '%s\n' 'user=demo token="LABTOKEN_A LABTOKEN_B"' > input/quoted.txt
printf '%s\n' 'user=demo token=LABTOKEN_A' 'LABTOKEN_B' > input/multiline.txt
printf '%s\n' 'user=demo token=LABTOKEN_A\B' > input/escaped.txt
printf '%s\n' 'user=demo token=' > input/empty-value.txt
printf '%s\n' 'user=demo token=LABTOKEN_A token=LABTOKEN_B' > input/duplicate.txt
printf '%s\n' 'token=LABTOKEN_A user=demo' > input/reordered.txt
printf '%s\n' 'user=demo not_token=LABTOKEN_A' > input/wrong-key.txt
printf '%s\n' 'user=demo token=LABTOKEN_a' > input/lowercase.txt
printf '%s\n' 'user=demo token=LABTOKEN_AAAAAAAAAAAAAAAAAAAAAAAAA' > input/long-token.txt
printf '%s\n' 'user=demo token=LABTOKEN_A req=req-1' > input/partial-fields.txt
printf '%s\n' 'user=demo token=LABTOKEN_A req=req-1 level=WARN' > input/level.txt
printf '%s\n' 'user=demo token=LABTOKEN_A extra=LABTOKEN_B' > input/extra.txt
printf '%s\n' 'user=demo  token=LABTOKEN_A' > input/double-space.txt
printf '%s\n' 'user=demo token=NOT_A_LAB_VALUE' > input/foreign.txt
printf '%s\n\n' 'user=demo token=LABTOKEN_A' > input/blank-line.txt
printf '%s\r\n' 'user=demo token=LABTOKEN_A' > input/crlf.txt
printf 'user=demo\ttoken=LABTOKEN_A\n' > input/tab.txt
printf 'user=demo token=LABTOKEN_A\000\n' > input/nul.txt
printf 'user=demo token=LABTOKEN_A\303\251\n' > input/nonascii.txt
printf '%s' 'user=demo token=LABTOKEN_A' > input/no-lf.txt
: > input/empty-file.txt
for ((i=0;i<51;i++)); do printf '%s\n' 'user=demo token=LABTOKEN_A'; done > input/too-many.txt
for ((i=0;i<200;i++)); do printf '%s\n' 'user=demo token=LABTOKEN_A'; done > input/too-big.txt
# Test a minimal valid length and a maximum valid suffix and request ID.
cat > input/boundary.txt <<'EOF'
user=demo token=LABTOKEN_Z
user=guest token=LABTOKEN_ABCDEFGHIJKLMNOPQRSTUVWX req=req-999999 level=ERROR
EOF
cat > expected/boundary.txt <<'EOF'
user=synthetic token=[REDACTED]
user=guest token=[REDACTED] req=req-999999 level=ERROR
EOF
ln -s -- redact.txt input/link.txt
# Freeze all generated regular fixture bytes before the rejection runs.
sha256sum -- input/{redact,mixed,naive,no-match,case,quoted,multiline,escaped,empty-value,duplicate,reordered,wrong-key,lowercase,long-token,partial-fields,level,extra,double-space,foreign,blank-line,crlf,tab,nul,nonascii,no-lf,empty-file,too-many,too-big,boundary}.txt > evidence/all-input.sha256
printf 'negative fixtures=24; valid boundary fixtures=1\n'
```

Expected stdout:

```text
negative fixtures=24; valid boundary fixtures=1
```

The 25-character suffix is rejected, 24 accepted. `too-many` remains below the byte cap; `too-big` exceeds it. CR, tab, NUL and non-ASCII are refused by the byte filter before grep. Final LF is a separate gate. No binary input is displayed.

### G08 — Prove each rejection, baseline preservation and successful boundaries

```bash
# G08
: > evidence/rejections.tsv
reject() {
  local name=$1 wanted=$2 rc=0 src="input/$1.txt" dest="output/reject-$1.txt"
  sha256sum -- "$src" > "evidence/$name.sha256"
  timeout 5s bash redact.sh "$src" expected/redact.txt "evidence/$name.sha256" "$dest" \
    > "evidence/$name.stdout" 2> "evidence/$name.stderr" || rc=$?
  [[ $rc == "$wanted" && ! -e $dest && ! -L $dest && ! -s evidence/$name.stdout && -s evidence/$name.stderr ]] || exit 1
  printf '%s\t%s\n' "$name" "$rc" >> evidence/rejections.tsv
}
for name in case quoted multiline escaped empty-value duplicate reordered wrong-key lowercase long-token partial-fields level extra double-space foreign blank-line; do reject "$name" 11; done
for name in crlf tab nul nonascii no-lf empty-file too-many too-big; do reject "$name" 10; done
[[ $(wc -l < evidence/rejections.tsv) == 24 ]]
sha256sum -- input/boundary.txt > evidence/boundary.sha256
timeout 5s bash redact.sh input/boundary.txt expected/boundary.txt evidence/boundary.sha256 output/boundary.txt
cmp -s -- expected/boundary.txt output/boundary.txt
sha256sum --check --strict --status -- evidence/all-input.sha256
printf 'rejected=24; boundary comparison=pass\n'
```

Expected stdout:

```text
published records=2
rejected=24; boundary comparison=pass
```

Record negative outcomes by case ID and status, not by exposing offending text. Failure includes an unexpected status, a newly created destination, output on stdout or a missing diagnostic. A malformed record anywhere invalidates the whole batch; do not publish the subset that happened to match.

### G09 — Fault injection: wrong oracle, changed source and destination collisions

```bash
# G09
# Simulate a plausible-looking but semantically incorrect output oracle.
sed 's/req-42/req-99/' expected/redact.txt > expected/wrong.txt
rc=0
timeout 5s bash redact.sh input/redact.txt expected/wrong.txt evidence/baseline.sha256 output/wrong.txt > evidence/wrong.stdout 2> evidence/wrong.stderr || rc=$?
[[ $rc == 13 && ! -e output/wrong.txt && ! -L output/wrong.txt && ! -s evidence/wrong.stdout ]]
# Disposable changed copy; never change the original fixture.
cat input/redact.txt > input/changed.txt
sha256sum -- input/changed.txt > evidence/changed.sha256
printf '%s\n' 'user=demo token=LABTOKEN_NEW' >> input/changed.txt
rc=0
timeout 5s bash redact.sh input/changed.txt expected/redact.txt evidence/changed.sha256 output/changed.txt > evidence/changed.stdout 2> evidence/changed.stderr || rc=$?
[[ $rc == 14 && ! -e output/changed.txt && ! -s evidence/changed.stdout ]]
rc=0
timeout 5s bash redact.sh input/link.txt expected/redact.txt evidence/baseline.sha256 output/link.txt > evidence/link.stdout 2> evidence/link.stderr || rc=$?
[[ $rc == 10 && ! -e output/link.txt && ! -s evidence/link.stdout ]]
mkdir output/directory
ln -s -- previous.txt output/symlink.txt
ln -s -- absent.txt output/dangling.txt
for dest in previous.txt redact.txt directory symlink.txt dangling.txt; do
  rc=0
  timeout 5s bash redact.sh input/redact.txt expected/redact.txt evidence/baseline.sha256 "output/$dest" > "evidence/collision-$dest.stdout" 2> "evidence/collision-$dest.stderr" || rc=$?
  [[ $rc == 15 && ! -s evidence/collision-$dest.stdout ]]
done
[[ -d output/directory && -L output/symlink.txt && -L output/dangling.txt && ! -e output/absent.txt ]]
sha256sum --check --strict --status -- evidence/previous.sha256
sha256sum --check --strict --status -- evidence/published.sha256
# No private staging directory should remain after ordinary handled exits.
shopt -s nullglob
left=(output/.redact.*)
[[ ${#left[@]} == 0 ]]
shopt -u nullglob
printf 'fault rejections=3; collision rejections=5; prior output intact\n'
```

Expected stdout:

```text
fault rejections=3; collision rejections=5; prior output intact
```

The deliberately wrong oracle tests mismatch detection, not the ability of the pipeline to discover the intended business policy independently. The independent hand-written correct oracle in G01 establishes that policy for the guided corpus. Detecting a corrupted baseline does not prove the baseline was authentic in the first place. The changed copy is intentionally excluded from immutable input checks.

### G10 — Rerun and finalize the guided evidence

```bash
# G10
timeout 5s bash redact.sh input/redact.txt expected/redact.txt evidence/baseline.sha256 output/repeat.txt
cmp -s -- output/redact.txt output/repeat.txt
sha256sum --check --strict --status -- evidence/all-input.sha256
sha256sum --check --strict --status -- evidence/oracle.sha256
sha256sum --check --strict --status -- evidence/previous.sha256
sha256sum --check --strict --status -- evidence/published.sha256
printf 'reproducible bytes=pass; 29 frozen input hashes=pass\n'
```

Expected stdout:

```text
published records=3
reproducible bytes=pass; 29 frozen input hashes=pass
```

Repeat processing into a distinct new name yields the same bytes. Attempting to publish to the same name is rejected. This is deterministic output with an explicit no-overwrite policy, not a claim of exactly-once processing. Preserve the evidence in the lab workspace; do not commit the intentionally leaky intermediate files to a repository.

## 5. Results and calculations

| Item | Expected |
|---|---:|
| Guided valid records | 3 |
| Distinct synthetic token values | 2 |
| Redacted token fields | 3 |
| Demo-to-synthetic changes | 2 |
| Unchanged guest fields | 1 |
| Request/severity pairs preserved | 2 |
| Naive leakage lines | 3 |
| Invalid grammar fixtures | 16 |
| Invalid admission fixtures | 8 |
| Fault injections | 3 |
| Destination collision checks | 5 |
| Frozen regular input files (excludes link and deliberate changed copy) | 29 |

Coverage = 3 / 3 × 100 = 100% of known token fields in the positive corpus. Normalization ratio = 2 / 3 × 100 ≈ 66.67%. Invalid corpus rejection = 24 / 24 × 100 = 100% of the specified negative cases, not a privacy guarantee. Resource bound 4096 bytes = 4 KiB. 50-record cap is independent of byte cap. A one-record input can exceed the byte cap; a small input may exceed the record cap. Record count, exact output, original digest and negative search status measure different properties; none should replace another.

## 6. Independent exercise — new synthetic dataset

Complete without copying the reference transformation or answer key. Use a new private workspace, same declared grammar and new paths. You may reuse the supplied helper only after writing and explaining your own validation and transformation commands and then comparing your result. Write a hand-calculated oracle first. Create this fresh fixture exactly:

```text
user=guest token=LABTOKEN_Q9 req=req-7 level=ERROR
user=demo token=LABTOKEN_REPEAT
user=demo token=LABTOKEN_REPEAT req=req-8 level=INFO
user=guest token=LABTOKEN_X
```

**Tasks:** (1) predict record count, distinct canaries, replacements and normalized users; (2) write anchored whole-line ERE and explain optional pair; (3) generate a new negative corpus with uppercase key, quoted token, split-line continuation, extra field, CRLF and missing LF, plus one mixed valid/invalid batch; (4) prove each rejected with no new output; (5) write an independent sed rule preserving request/level and exact order; (6) compare to manual oracle and count, scan canaries as fixed strings with status 1, preserve original digest; (7) demonstrate that a fully redacted but wrong request ID is rejected by exact comparison; (8) repeat to a new filename, attempt an existing name and show old bytes intact; (9) record tools, commands, predictions and observations. Use only the synthetic grammar and admitted limits. No new production formats or tools.

### Answer key — consult after attempting

Expected four records, three distinct values (`Q9`, `REPEAT`, `X` suffixes), four replacements, two normalizations, two unchanged guest users and two request/severity pairs. Expected output:

```text
user=guest token=[REDACTED] req=req-7 level=ERROR
user=synthetic token=[REDACTED]
user=synthetic token=[REDACTED] req=req-8 level=INFO
user=guest token=[REDACTED]
```

Case/quote/continuation/extra/mixed are grammar failures; CRLF and no-final-LF are admission failures. A wrong ID can have the right shape and no canary while failing byte comparison. Learner must derive actual statuses and evidence using their own implementation. Reference answer execution in §11 tests the supplied helper on this fresh corpus; it does not certify the learner's solution.

## 7. Troubleshooting and recovery

| Symptom | Diagnostic / cause | Recovery |
|---|---|---|
| Sed status 0 but leak remains | No match or wrong boundaries; check known canary and exact comparison | Reject, examine contract with synthetic values, fix rule and rerun |
| `[REDACTED]` appears but secret remains | `&` retained the entire match or only first match changed | Use correct capture and replacement, verify all tokens |
| All rows rejected | Case, spacing, quote, CRLF, unsupported locale or wrong anchors | Check byte and grammar admission with synthetic corpus; never weaken policy just to pass |
| Grep -v returns 1 | No invalid rows, or empty file | Require nonempty admitted input and explicit error checks |
| Grep returns 2 | Invalid expression/I/O error | Stop; do not interpret as absence of leaks |
| Count matches but result differs | Wrong ID, level, user or row order | Compare to independently predicted oracle; correct semantic rule |
| Hash mismatch | Fixture was modified or wrong baseline | Preserve evidence, restore authorized synthetic copy in new workspace; never regenerate baseline to hide change |
| Status 15 | Existing destination or link failure | Preserve prior result; choose a new authorized name, never force overwrite |
| Timeout 124 or interrupted process | Incomplete operation possible | Reject candidate; inspect only own private scratch and retry fresh |

Use a diagnostic sequence: reproduce on smallest synthetic fixture → inspect version and status → identify failed gate → predict corrected output → rerun positive and negative tests → confirm original hash and prior result. Do not widen regex, suppress stderr, or add `|| true` to obtain a green result. Do not print raw failure candidates in a shareable log.

## 8. Assessment, acceptance and evidence

| Criterion | Points |
|---|---:|
| Explicit grammar, prerequisites and safety scope | 15 |
| Regex predictions and explanation of sed mechanics | 15 |
| Exact correct transformation and unaffected fields | 20 |
| Complete negative tests and error/no-match classification | 20 |
| Independent leak and semantic verification | 15 |
| Input/prior output integrity, repeatability and publication | 10 |
| Evidence and limitations explanation | 5 |
| **Total** | **100** |

Pass: >=85/100 **and** every safety gate passes (synthetic-only, no in-place edit, no leaked canaries, no incorrect or unsupported publication, unchanged input/prior output, independently completed fresh corpus). Any mandatory failure requires remediation and re-test even if numeric score passes. No credit for screenshots alone or copied expected outputs. Author testing is not learner mastery.

Evidence template (fill with actual observations; no real secrets):

```text
Lab / date / learner workspace ID:
OS, shell, sed, grep, cmp, coreutils versions:
Authorization and prerequisites:
Declared input grammar and byte/size/count limits:
Predicted positive/negative results (before run):
Case ID | command | expected status | actual status | exact comparison | pass/fail
Input baseline verification status:
Independent oracle and candidate comparison status:
Canary search status (1 required; error not accepted):
Record count / preserved IDs and levels:
Prior result verification / collision outcome:
Fresh independent corpus and explanation:
Failure investigation and correction:
Known limitations and remediation:
Score / safety gates / assessor decision:
```

Knowledge check: Why is `grep -E` alone insufficient? Explain `\1` versus `&`; why `g` does not solve quoted fields; what status 1 means for leak scanning; why a count match or checksum cannot establish semantic correctness; why redaction is not anonymization; why source-level minimization is preferred. Practical viva: derive the rule without AI, predict a new negative test, defend the independent oracle, and explain what would change for JSONL, without implementing a parser here.

## 9. Industry transfer and downstream integration

For software, data and AI engineering, logs can contain credentials, prompts, customer identifiers and diagnostic text. Apply an explicit schema and minimize sensitive content before it is collected. Prefer structured field-aware redaction with test corpora and audit controls; restrict access to raw data, separate safe summaries and raw storage, avoid accidental disclosure through errors, and follow incident response when a real credential escapes. [S1] Reuse this lab's acceptance and negative-testing discipline in Lab 05 (CSV parser boundaries), Lab 06 (JSON/JSONL), Lab 07 (compressed logs), Lab 08 (failed publication), and the inference-log project. Lab 03 next owns AWK aggregation and deduplication; do not conflate removing sensitive values with dropping repeated records.

## 10. Technical source register

Retrieved 2026-12-06; source titles and URLs are recorded for reproducibility. Online documentation describes utilities; the version-specific behavior of the actual lab is established by §11. No claim of exhaustive independent corroboration.

| ID | Authority and URL | Use |
|---|---|---|
| S1 | OWASP Logging Cheat Sheet — https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html | Sensitive-data exclusion, access control, sanitization |
| S2 | GNU sed, Regular Expressions — https://www.gnu.org/software/sed/manual/html_node/Regular-Expressions.html | Regex and pattern space |
| S3 | GNU sed, Back-references and Subexpressions — https://www.gnu.org/software/sed/manual/html_node/Back_002dreferences-and-Subexpressions.html | Capture and replacement |
| S4 | Debian trixie sed(1) — https://manpages.debian.org/trixie/sed/sed.1.en.html | ERE, command execution, options |
| S5 | OpenBSD sed(1) — https://man.openbsd.org/sed | Replacement semantics and portability comparison |
| S6 | GNU grep manual page — https://man7.org/linux/man-pages/man1/grep.1.html | Fixed strings, ERE, statuses |
| S7 | GNU Diffutils manual — https://www.gnu.org/software/diffutils/manual/html_mono/diff.html | Exact comparison |
| S8 | Debian trixie mktemp(1) — https://manpages.debian.org/trixie/coreutils/mktemp.1.en.html | Private temporary path |
| S9 | Local installed `sed --help`, `grep --help`, `sha256sum --help`, `ln --help`, `cmp --help`, `timeout --help` | Version-specific options; execution evidence |

Direct GNU substitution, grep exit-status, SHA2 and ln pages returned retrieval errors. Alternative authoritative manual excerpts and local checks support the bounded examples; full source access and wider corroboration remain outstanding. No PDF source was used. The four direct pages were not counted as verified references.

## 11. Author execution and corrections

Environment: Debian GNU/Linux 13.3, Bash 5.2.37, GNU sed 4.9, GNU grep 3.11, GNU Coreutils 9.7, GNU Diffutils 3.10. Tests used an isolated private workspace, effective uid 65534 (`nobody`), sanitized PATH and `LC_ALL=C`; the outer test harness ran under the authoring environment's administrative account only to launch ordinary-user execution. No privileges were requested of the learner. No installations or real secrets.

| Verification | Observed outcome |
|---|---|
| Extracted actual guided blocks G01–G10 | 10/10 syntax checks and 10/10 execution blocks; predicted stdout matched, no unexpected stderr |
| Grammar and byte-admission rejection cases | 24/24 (16 grammar, 8 admission) |
| Valid boundary corpus | Exact golden comparison, 1- and 24-character suffixes and 6-digit request ID accepted |
| Wrong oracle, changed copy, source symlink | 3/3 rejected with stated statuses |
| Destination collision cases | 5/5 rejected: prior result, published result, directory, symlink, dangling symlink |
| Frozen regular fixture hashes | 29/29 independently recomputed; prior output and oracle also checked |
| Independent corpus reference check | 4-record exact golden comparison, five count/field/leak assertions, seven negative cases, wrong oracle rejection, repeated bytes, collision and two integrity checks passed |
| Additional mutation checks | 2/2 deliberately faulty private copies of helper rejected: retained token caught by canary gate; changed request ID caught by oracle gate; neither published |
| Guided input/output bytes | 136 bytes and 137 bytes respectively; 3 LF records each |
| Existing Markdown files | 21/21 SHA-256 hashes unchanged (topic files 20–39 and Lab 01) |

Review/correction cycle: first executed all ten actual blocks and independent corpus with manually authored expected output, then strengthened ledger binding by comparing the exact source path/digest with the provided one-file ledger before processing, and made per-canary writes explicitly checked. Re-executed all ten blocks, independent corpus and both mutation tests after the correction; all passed. The mutation checks are author-only tests of disposable script variants, not new requirements to execute intentionally defective code outside the sandbox. Counts verified independently from the fixture ledger and rejection table. The author reference uses the supplied helper on the independent corpus, not a claim that the learner has written an independent solution. The same local filesystem and trusted single-writer path assumptions apply. The predicted time range is an estimate, not observed learner time. No module-wide or production-grade acceptance is inferred.

## 12. Mandatory review register and freeze requirements

All 76 original module-level criteria are enumerated, scoped to this lab. **Bounded pass** is selected execution evidence only; **Addressed** is reviewed guidance; **Verified** is an exact structural check; **Conditional** indicates outstanding gates; **Outside** is another lesson's scope, not a module-wide pass.

| # | Original review criterion | Lab review status | Basis / scope |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Exact upstream revision and full review outstanding |
| 2 | Curriculum alignment | Conditional | §1 tree alignment; original upstream revision and earlier bodies absent |
| 3 | Project tree coverage | Verified | Exact 59-file subtree match; one lab created |
| 4 | Topic completeness | Addressed | §§2–8 narrow policy, guided and independent exercises |
| 5 | Technical accuracy | Conditional | §§2–11 bounded native execution only |
| 6 | Source verification | Conditional | §10 four direct pages inaccessible; corroboration incomplete |
| 7 | Learning sequence | Addressed | §§1,4,6 sequence |
| 8 | Beginner accessibility | Addressed | §§1–4 examples and explanations |
| 9 | Technical depth | Addressed | §§2–8 validation and failure depth |
| 10 | Text and binary data accuracy | Addressed | §2 ASCII, records and LF |
| 11 | Character encoding accuracy | Addressed | §2 ASCII-only boundary; Unicode elsewhere |
| 12 | Data-volume calculation accuracy | Bounded pass | G06/G07/G10 and §11 counts, 136/137 bytes |
| 13 | Large-file inspection | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 14 | Grep accuracy | Bounded pass | G02/G04/G06–G08, fixed-string and status checks |
| 15 | Regular expression accuracy | Bounded pass | G02–G08 positive/negative regex controls |
| 16 | Shell quoting accuracy | Bounded pass | G03–G05 quoted expressions and path arguments |
| 17 | Ripgrep accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 18 | Field-extraction accuracy | Addressed | G05 field splitting after admission; cut lesson owns depth |
| 19 | Dataset combination accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 20 | Sorting accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 21 | Locale-dependent behavior | Addressed | LC_ALL=C fixed fixture locale |
| 22 | Deduplication accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 23 | Character transformation | Bounded pass | G05 ASCII whitelist filter |
| 24 | Sed accuracy | Bounded pass | G03–G06 ordered sed and replacement controls |
| 25 | Safe file editing | Bounded pass | G05–G10 no in-place editing and staged publication |
| 26 | AWK processing accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 27 | AWK transformation accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 28 | Aggregation accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 29 | Bulk-processing accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 30 | Filename-handling safety | Addressed | G05 quoted fixed paths; arbitrary filenames owned by Lab 04 |
| 31 | Stream splitting and formatting | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 32 | Binary inspection accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 33 | Encoding-conversion accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 34 | Base64 accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 35 | Line-ending normalization | Bounded pass | G07–G08 CRLF and missing LF rejection only |
| 36 | CSV and TSV accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 37 | Structured CSV parsing | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 38 | JSON format accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 39 | Jq processing accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 40 | JSONL processing accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 41 | YAML processing accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 42 | Yq implementation compatibility | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 43 | Compressed-stream processing | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 44 | Log-processing accuracy | Addressed | §§1–2 simple synthetic fields; no log-wide analysis |
| 45 | Data-validation accuracy | Bounded pass | G07–G08 24 negative fixtures |
| 46 | Data-transformation correctness | Bounded pass | G06/G08 and mutation tests, exact golden comparisons |
| 47 | Streaming and memory behavior | Addressed | §§2–3 line-oriented sed; memory profiling elsewhere |
| 48 | Pipeline failure handling | Bounded pass | G03–G09 pipefail and explicit status checks; full pipeline lab elsewhere |
| 49 | Safe output publication | Bounded pass | G09 five destination collisions and cleanup |
| 50 | Idempotency and reproducibility | Bounded pass | G10 byte-identical repeated result; not crash recovery |
| 51 | Large-data processing | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 52 | Data provenance accuracy | Addressed | G01/G10 baseline ledger and tool versions |
| 53 | Data-integrity verification | Bounded pass | G10 29 hashes, prior output and exact comparison |
| 54 | ETL project accuracy | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 55 | ML dataset profiling | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 56 | AI inference log-analysis project | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 57 | Command and pipeline verification | Bounded pass | §11 10 Bash blocks and helper checks |
| 58 | Platform compatibility | Conditional | §3 GNU/Linux only |
| 59 | Troubleshooting methodology | Addressed | §7 diagnosis and recovery |
| 60 | Evidence integrity | Addressed | §§8,11 distinct learner and author evidence |
| 61 | Practical applicability | Addressed | §§6,9 independent practice and transfer |
| 62 | Practical safety and accessibility | Conditional | §3 non-root and bounded; no comprehensive isolation |
| 63 | Data protection | Bounded pass | G08–G10 unchanged inputs and previous output |
| 64 | Security and privacy | Addressed | §§2–3 synthetic-only, OWASP exclusions, no privacy certification |
| 65 | Redaction correctness | Bounded pass | G03/G04/G06–G10; two injected faulty transforms rejected; no general privacy guarantee |
| 66 | Resource and cost awareness | Addressed | §3 4 KiB/50 records, time and scratch limits |
| 67 | Laboratory coverage | Addressed | Guided and independent Lab 02 only |
| 68 | Practical project coverage | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 69 | Supporting document coverage | Outside | Owned by other scheduled lessons/labs/projects; not verified here |
| 70 | Prerequisite management | Conditional | §1 learner admission not executed |
| 71 | Scope management | Addressed | §1 explicit upstream and downstream boundaries |
| 72 | Learning outcomes | Addressed | §1 outcomes |
| 73 | Assessment coverage | Addressed | §8 rubric and gates |
| 74 | Industry relevance | Addressed | §9 application context |
| 75 | Structural consistency | Verified | Exact target path and 21 prior-file hashes |
| 76 | Objective fulfillment | Conditional | §12 learner and freeze requirements pending |

**Freeze decision:** Reviewed candidate only. Exact upstream revision and earlier lesson bodies are unavailable; exhaustive cross-platform, broader regex/format conformance, full resource isolation, adversarial filesystem/concurrent-writer behavior, abrupt-termination recovery and comprehensive source corroboration are not established. No production privacy guarantee, real-data tests or learner mastery is claimed. Resolve these within the applicable curriculum scope before unconditional freeze. Author-designed synthetic data, grammar, helper, limits, evidence format and rubric are explicit choices. Only this target Markdown file is generated; prior files remain untouched.

**Next scheduled file (42/59):** `Labs/03-awk-aggregation-and-sort-deduplication.md` — subject to outstanding freeze requirements.
