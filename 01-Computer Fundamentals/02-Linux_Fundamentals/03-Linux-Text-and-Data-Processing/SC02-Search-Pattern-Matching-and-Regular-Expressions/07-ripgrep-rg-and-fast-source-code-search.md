# 07 — ripgrep (`rg`) and Fast Source-Code Search

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC02-Search-Pattern-Matching-and-Regular-Expressions/`  
**Scheduled file:** 07/59 — final lesson of SC02  
**Level:** Beginner → intermediate → advanced foundational practice  
**Suggested study time:** 3–5 hours, excluding remediation. This is a study estimate, not a time-based mastery requirement.

## 1. Purpose, prerequisites and learning outcomes

A software repository may contain hundreds of source files, generated outputs, dependencies, configuration files and test fixtures. Searching all of them indiscriminately can be slow, misleading and unsafe. Ripgrep is a command-line search utility designed to find matching text efficiently, especially in directory trees containing source code. Its executable is `rg`; the package is commonly named `ripgrep`. The tool searches text; it does not understand program control flow, resolve imports, or prove that a configuration is active at runtime.

This lesson builds on [text representation and locale](../SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md), [counts and data volume](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md), [bounded previews](../SC01-Text-Data-Fundamentals-and-File-Inspection/03-head-tail-and-streaming-large-file-previews.md), [grep basics](04-grep-pattern-search-case-inversion-and-line-numbers.md), [search modes and recursion](05-grep-extended-regex-fixed-strings-and-recursive-search.md), and [regex construction](06-regular-expressions-anchors-classes-groups-and-quantifiers.md). Reuse shell quoting, permissions, pipes and Bash statuses from earlier Linux modules. Before proceeding, explain why `a.b` matches `axb` as a regex but not as a literal, why `grep` exit 1 is distinct from exit 2, and why searching a symlink may expand the authorized scope. If any answer is uncertain, revise the relevant lesson and test a small fixture first.

After this lesson you should independently be able to:

- Select literal or regex searches, file types, glob filters, case and context options.
- Predict the candidate file set before searching; distinguish selection from matching and output formatting.
- Explain hidden, ignored, binary and symlink behavior, including explicit-path exceptions.
- Compare default Rust regex and optional PCRE2 behavior without confusing them with POSIX BRE/ERE.
- Interpret statuses and partial results; verify a search against an independent expected file set and matching-line oracle.
- Construct a bounded reproducible search for a synthetic engineering investigation; choose ripgrep or grep based on requirements rather than a universal speed claim.

Downstream: Lab 01 integrates grep, regex and ripgrep. Later lessons own field extraction, sed redaction, format-aware parsing, pipeline publication and performance measurement. Do not use a source search as a substitute for those activities.

## 2. What ripgrep does and how it works

Imagine locating all TODO comments about retries in a small application. A human opening each file separately must decide what files belong to the search, read each, and mark matching lines. `rg` automates this task. Without an explicit path, it normally searches the current directory recursively when stdin is a terminal; with redirected/piped stdin it may search that stream instead. Supply an explicit directory or `-` to remove ambiguity.

```text
shell parses quoted arguments
        |
        v
rg resolves options + pattern + explicit roots
        |
        v
walk directory tree --> path filters / ignore rules / symlink policy
        |                        |
        |                        +--> pruned candidates
        v
open candidate files --> read/decode bytes --> binary heuristic
        |
        v
compiled matcher evaluates records (normally LF-separated lines)
        |
        v
selected lines / occurrences / paths / structured search events
        |
        v
stdout; diagnostics on stderr; exit status reports outcome
```

The diagram is conceptual: filters may interleave with directory traversal, binary detection may occur during searching, and output can appear before another file fails. An explicit filename can bypass automatic filtering; therefore the set of candidate paths is not necessarily the set of fully scanned files. Search is not a snapshot: files can change while being read.

### 2.1 Why performance can be good

Ripgrep is implemented in Rust. A directory walker applies ignore and path rules so unnecessary subtrees may be skipped. A default regex engine compiles patterns to efficient automata-based search strategies; literal detection and byte-oriented/SIMD optimizations can reduce work. File reading may use buffered I/O or memory mapping when appropriate. Parallel traversal/search can exploit several CPU cores. These are implementation choices, not a promise that every file is mapped, every pattern is vectorized, or every search uses many threads. A search can still be limited by disk I/O, network-mounted storage, huge lines, many matches, expensive patterns, terminal rendering, CPU or memory.

Think of total cost as directory enumeration + pattern compilation + bytes read/matching + output serialization. Reducing the selected file set can matter more than switching utilities. `rg` and GNU grep may both be highly optimized. On a small single file their startup overhead may dominate; on a broad repository different defaults can produce incomparable workloads.

## 3. Environment, admission and safe setup

Use an authorized Linux VM, native Linux, WSL guest filesystem or unprivileged container. The examples require Bash, ripgrep 14.1.x-compatible features, GNU grep, coreutils and findutils; Git is used only for a synthetic repository. Verify installed versions using `rg --version`, `grep --version`, `bash --version`, `git --version`, and `rg --help` or `man rg`. PCRE2 is optional; `rg --pcre2-version` checks that build. Debian/Ubuntu package name is `ripgrep`; Fedora generally uses the same name. Use trusted distribution repositories and explicit administrator consent if installation is needed. Do not install packages or run as root merely for this lesson. Official installation guidance: https://github.com/BurntSushi/ripgrep#installation . If missing, study the examples but mark live rg mastery pending; grep is not an exact behavioral substitute.

Use a dedicated, ordinary-user Bash session in an approved writable private location. Read the commands before execution. Never use real source trees, credentials or system configurations in the guided lab. All fixtures are invented. Suggested limits: 1 MiB total input, 10 MiB free scratch minimum, ten seconds per search with one-second kill grace, one search thread for deterministic demonstrations. Check space and permissions first; lower limits in constrained environments. `timeout` bounds normal elapsed execution but is not a full sandbox or resource quota. Do not expose private environment variables, real `.env` files, or secret-bearing context lines. Do not execute repository content, use `--pre` on untrusted inputs, or follow arbitrary symlinks. The only symlink in the setup points within the synthetic tree.

Run the following blocks in order in the same dedicated Bash shell. The `r` function invokes `rg` with reproducible output preferences, ignores external config, and bounds runtime. It does **not** disable all ignore rules: it disables parent and global ignore rules, and retains local rules. The `--sort path` option chooses deterministic path ordering (and disables parallel search in this mode). The `-j 1` flag limits threads for the lab. `--no-heading --color never` avoids terminal-dependent grouping and ANSI escape sequences. Use `-n -H` when explicit line numbers and filenames are needed. Each expected output below is a teaching expectation, not evidence that you ran it.

### Guided block 01 — Create the fixture

```bash
# Run in Bash, in an approved writable location. Fresh workspace only.
if [ "$(id -u)" -eq 0 ]; then printf 'Non-root lab required\n' >&2; exit 1; fi
umask 077
for tool in rg grep git env id timeout mktemp mkdir ln printf sort find sha256sum xargs cmp od wc df; do
  command -v "$tool" >/dev/null || { printf 'Missing tool: %s\n' "$tool" >&2; exit 1; }
done
export LC_ALL=C
set -o pipefail
# Read available storage/inodes before creating the lab; stop if insufficient.
df -h . >&2 && df -i . >&2 || exit 1
lab=$(mktemp -d ./rg-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir -p repo/src repo/build repo/scratch outside output || exit 1
# Empty template, no hooks copied; isolated synthetic Git repository.
env -i PATH="$PATH" HOME="$PWD/output" LC_ALL=C GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null git init --quiet --template= repo || exit 1
printf 'build/\n' > repo/.gitignore || exit 1
printf 'scratch/\n' > repo/.ignore || exit 1
printf 'override.py\n' > repo/.rgignore || exit 1
printf 'def retry():\n    # TODO retry a.b\n    return "axb"\n# FIXME timeout\n' > repo/app.py || exit 1
printf 'def helper():\n    # todo retry\n    return 1\n' > repo/src/util.py || exit 1
printf 'service: demo\n# TODO config\n' > repo/config.yaml || exit 1
printf '# Demo\nTODO docs\n' > repo/README.md || exit 1
printf '# TODO generated\n' > repo/build/generated.py || exit 1
printf '# TODO scratch\n' > repo/scratch/temp.py || exit 1
printf '# TODO override\n' > repo/override.py || exit 1
printf '# TODO hidden synthetic\n' > repo/.hidden.py || exit 1
printf '\000TODO binary\n' > repo/data.bin || exit 1
printf 'TODO unusual name\n' > 'repo/space name.txt' || exit 1
printf 'TODO outside\n' > outside/out.txt || exit 1
printf 'a.b\naxb\n' > outside/pattern.txt || exit 1
printf '123\n\331\241\331\242\nabc\n' > outside/digits.txt || exit 1
printf 'keep TODO\n' > outside/visible.txt || exit 1
printf 'visible.txt\n' > outside/.gitignore || exit 1
ln -s app.py repo/link.py || exit 1
# Capture only known data/ignore fixtures; do not hash Git metadata.
find repo outside -type f ! -path 'repo/.git/*' -print0 | sort -z | xargs -0 -r sha256sum > output/input.sha256 || exit 1
r() { timeout -k 1s 10s rg --no-config --no-ignore-parent --no-ignore-global --color never --no-heading --sort path -j 1 "$@"; }
printf 'fixture ready\n'
```

Expected: `fixture ready`. The working directory is a unique private directory under your approved location. The preflight reports storage and inode availability on stderr; inspect it before proceeding with any larger exercise. The clean Git environment avoids inherited repository-location or config variables. Use a trusted PATH and a fresh ordinary-user shell. If setup fails, stop; do not reuse partially initialized fixtures. The manifest is a byte-integrity check for regular files (including local ignore rules), not proof of all path identities or source authenticity. Record the link target independently if needed. No input is edited by the search blocks.

## 4. Basic syntax, case, context and counting

General grammar: `rg [OPTIONS] -e PATTERN [PATH ...]`. `-e` explicitly supplies a pattern, including one beginning with a dash. `--` ends option processing before path operands. An ordinary `rg 'pattern' path` also works when the pattern is not ambiguous. Quoting protects the pattern from shell expansions; regex interpretation then takes place inside rg. `-F` treats patterns literally, not as complete lines; combine with `-x` for whole-line literal matches. Multiple `-e` options are alternatives, not an AND. `-i` ignores case, `-s` requests case sensitivity, `-S` uses smart case (case-insensitive when the pattern has no uppercase literal according to the engine's rules; test complicated patterns). Do not use GNU grep `-E` to request ERE in rg: `-E` means encoding in rg. Its default syntax is already regex, not POSIX BRE.

| Option | Meaning | Caveat |
|---|---|---|
| `-n` / `-N` | show / suppress line numbers | force for reproducibility |
| `-H` / `-I` | show / suppress filenames | unlike grep, `-I` here is no filename, not binary skip |
| `-F` | fixed string | regex metacharacters are ordinary text |
| `-i`, `-s`, `-S` | case policies | smart case is convenient, not a stable business policy |
| `-w`, `-x` | word / whole-line match | Unicode word semantics may differ from grep |
| `-v` | invert selected lines | not inverse file selection |
| `-A N`, `-B N`, `-C N` | after, before, both contexts | context lines are not matches; may disclose adjacent content |
| `-l` | filenames containing matches | can stop reading a file early |
| `-c` | count selected lines per file | may omit zero-match files; use `--include-zero` when needed |
| `--count-matches` | count occurrences | distinct from selected-line count |
| `-o` | nonempty matching substrings | output records need not equal input records |
| `--max-count N` | limit matching lines per file | not a total global cap; context may add output |

### Guided block 02 — Literal, regex and case

```bash
r -n -F -e 'a.b' -- outside/pattern.txt
r -n -e 'a.b' -- outside/pattern.txt
r -n -H -F -e 'TODO' -- repo/app.py repo/src/util.py
r -n -H -i -F -e 'TODO' -- repo/app.py repo/src/util.py
```

Expected:

```text
1:a.b
1:a.b
2:axb
repo/app.py:2:    # TODO retry a.b
repo/app.py:2:    # TODO retry a.b
repo/src/util.py:2:    # todo retry
```

The first search selects only the dotted text; the second also matches `axb`. The third respects case; the fourth selects both source files. These results are independent of ignored directories because the two files are explicit operands. The single-file outputs lack filenames by default when not requested; use `-H` to make the contract explicit.

### Guided block 03 — Context, smart case and count semantics

```bash
r -n -C 1 -e 'TODO' -- repo/app.py
r -n -S -e 'todo' -- repo/app.py
r -n -S -e 'TODO' -- repo/src/util.py; printf 'smart-case status=%s\n' "$?"
printf 'TODO TODO\nnone\nTODO\n' | r -c -F -e TODO -
printf 'TODO TODO\nnone\nTODO\n' | r --count-matches -F -e TODO -
printf 'TODO TODO\nnone\nTODO\n' | r -n -o -F -e TODO -
```

Expected:

```text
1-def retry():
2:    # TODO retry a.b
3-    return "axb"
2:    # TODO retry a.b
smart-case status=1
2
3
1:TODO
1:TODO
3:TODO
```

Context uses a hyphen delimiter rather than colon for nonmatching lines in this output format. Three occurrences occupy two selected lines. A count is not a count of unique tasks, defects or requests. Context can reveal secrets adjacent to a matching line; use only the minimum necessary context in an authorized workflow.

## 5. Scope first: file types, globs and inventories

`rg --files ROOT` lists eligible candidate paths without matching file content. It does not prove readability or that a file contains text (binary detection normally requires reading bytes). File types are extension/name glob collections, not syntax parsers. Inspect `rg --type-list` to learn the installed definitions. `-t py` selects Python-type candidates; `-T py` excludes them. Type selection has lower precedence than CLI glob rules and ignore-file rules; a positive type match can also admit a hidden file (see the tested example below). Do not assume a type filter is always a subset of the default inventory. A custom type can be added with `--type-add 'demo:*.demo' -t demo` for a specific run. If a type is not known the command can fail; do not assume aliases across versions.

`-g 'PATTERN'` applies path glob rules. Quote them so Bash passes the glob unchanged. `-g '!build/**'` excludes matches to that glob. A positive CLI glob can override ignore rules and can include normally hidden matching paths, so it is not merely a harmless intersection with defaults. If multiple CLI globs match, later matching globs take precedence. A filter targeting an excluded directory's descendants may not reopen a pruned parent; test exact path sets rather than memorizing simplified precedence. Glob syntax differs from regex (`*.py` means file-name wildcard + literal suffix, not a valid equivalent regex). Use both explicit roots and exclusions for authorization; path filters are not security sandboxes.

### Guided block 04 — Inventory and type filter

```bash
r --files repo
r --files -t py repo
r -n -H -t py -i -F -e TODO -- repo
```

Expected:

```text
repo/README.md
repo/app.py
repo/config.yaml
repo/data.bin
repo/space name.txt
repo/src/util.py
repo/.hidden.py
repo/app.py
repo/src/util.py
repo/.hidden.py:1:# TODO hidden synthetic
repo/app.py:2:    # TODO retry a.b
repo/src/util.py:2:    # todo retry
```

The first list includes `data.bin` because inventory does not inspect contents. In this build, the positive Python type filter selects three paths, including the hidden Python fixture. The default inventory omits hidden, ignored and symlink entries; the type-filtered inventory demonstrates a hidden-file override. Explicitly exclude the hidden fixture when the intended contract permits only the two ordinary Python files. Compare the inventory to the setup before searching. A path containing a space is one filename, not two arguments.

### Guided block 05 — Explicit glob precedence

```bash
r --files -g '*.py' -g '!build/**' -g '!scratch/**' -g '!override.py' -g '!.hidden.py' repo
r --files -g '*.py' -g '!build/**' -g '!scratch/**' -g '!override.py' -g '!.hidden.py' -g 'override.py' repo
r -n -H -g '*.yaml' -e '^service:' -- repo
```

Expected:

```text
repo/app.py
repo/src/util.py
repo/app.py
repo/override.py
repo/src/util.py
repo/config.yaml:1:service: demo
```

The second inventory intentionally re-includes the known synthetic file `override.py` by a later positive glob. Never apply broad positive overrides to a real repository without inspecting scope. YAML text matching is useful for discovery, but this line does not prove the effective runtime configuration or YAML semantics.

## 6. Ignore behavior: why default search is not exhaustive

A Git ignore rule describes paths Git should generally ignore when considering untracked files. Ripgrep uses ignore rules for search filtering, not Git's tracked-file database. It can skip an ignored file even if that file is tracked. Common local sources are `.gitignore`, `.ignore` and `.rgignore`. Ripgrep also recognizes repository-specific excludes and global Git ignore configuration, and may consult parents of the search root. Typically `.ignore` has higher precedence than `.gitignore`, and `.rgignore` higher than `.ignore`; nearer matching rules within the same category can override earlier ancestors. Gitignore-style negation uses `!`, but pruning excluded directories affects which nested rules can be reached. Use `--debug` and `--files` on a tiny approved tree to diagnose a discrepancy, not as proof that every file was read.

By default VCS ignore rules generally require repository detection. `.ignore` and `.rgignore` can work outside Git. `--no-require-git` permits Git-style ignore rules without a detected repository. `--no-ignore-vcs` disables VCS ignore rules but retains `.ignore`/`.rgignore`; `--no-ignore` disables automatic ignore sources but not explicitly supplied `--ignore-file` rules. The latter have their own `--no-ignore-files` override. `--no-ignore-parent` and `--no-ignore-global` make the exercise less sensitive to external settings. `--no-config` ignores the optional ripgrep config file designated by `RIPGREP_CONFIG_PATH`; it does not disable ignore files.

Hidden means a dot-prefixed path component on Linux. It does not mean encrypted or confidential. Hidden paths are usually skipped; an explicit hidden operand or a positive selection rule may override that behavior. `--hidden` enables hidden candidates, not necessarily ignored ones. `-u` disables automatic ignore rules; `-uu` also searches hidden paths; `-uuu` also enables binary searching (not arbitrary binary output). Symlink traversal is still separate. **Do not use these broad switches on an unreviewed real repository, home directory or filesystem root.**

### Guided block 06 — Compare scopes

```bash
r -l -F -e TODO -- repo
r -l --no-ignore -F -e TODO -- repo
r -l --hidden -g '!.git/**' -F -e TODO -- repo
r -l -F -e TODO -- repo/.hidden.py repo/build/generated.py
r --files outside
r --files --no-require-git outside
```

Expected:

```text
repo/README.md
repo/app.py
repo/config.yaml
repo/space name.txt
repo/README.md
repo/app.py
repo/build/generated.py
repo/config.yaml
repo/override.py
repo/scratch/temp.py
repo/space name.txt
repo/.hidden.py
repo/README.md
repo/app.py
repo/config.yaml
repo/space name.txt
repo/.hidden.py
repo/build/generated.py
outside/digits.txt
outside/out.txt
outside/pattern.txt
outside/visible.txt
outside/digits.txt
outside/out.txt
outside/pattern.txt
```

Read the groups separately: default four uppercase-matching paths, no-ignore seven, hidden five, explicit two, outside inventory four then three. Lowercase `todo` in `src/util.py` does not match. A missing path from the first result is not necessarily a missing occurrence in the repository. The `outside/.gitignore` is not applied by default outside a repository; relaxing that requirement excludes `visible.txt`. Other real workspaces may have different ignore rules or metadata. Do not interpret a result from this lab as the behavior of an arbitrary repository.

## 7. Symlink and binary-file behavior

A symlink is a pathname that refers to another pathname. Recursive ripgrep normally skips symlinks. `-L`/`--follow` can traverse them, possibly escaping the approved root or returning duplicate path aliases. An explicitly passed link can be read without enabling broad follow; do not treat default recursion as a security boundary. Symlink cycles and concurrent changes can produce errors or unexpected results. Inspect the authorized root and target before any explicit link search. The fixture link stays inside the lab; no external links are allowed.

Binary detection is heuristic: ripgrep generally treats encountering a NUL byte as evidence of binary data. A binary file without NUL may still appear as text; a text format containing NUL may be classified binary. A recursively discovered file with NUL is normally stopped/skipped; explicit file paths receive different treatment. `--binary` enables binary search with binary-aware reporting, while `-a`/`--text` disables the heuristic and may print control bytes. Avoid `-a` on unknown files; raw binary can contain terminal escape sequences. Use `-l` on the known synthetic binary and `od` for byte inspection. Searching for plaintext bytes in a model checkpoint or executable is not a reliable structured inspection method.

### Guided block 07 — Known binary and link

```bash
od -An -tx1 repo/data.bin
r -l -F -e TODO -- repo; printf 'default status=%s\n' "$?"
r -l --binary -F -e TODO -- repo
r -l -F -e TODO -- repo/data.bin
r -l -F -e TODO -- repo/link.py
r -l --follow -F -e TODO -- repo
```

Expected:

```text
 00 54 4f 44 4f 20 62 69 6e 61 72 79 0a
repo/README.md
repo/app.py
repo/config.yaml
repo/space name.txt
default status=0
repo/README.md
repo/app.py
repo/config.yaml
repo/data.bin
repo/space name.txt
repo/data.bin
repo/link.py
repo/README.md
repo/app.py
repo/config.yaml
repo/link.py
repo/space name.txt
```

`data.bin` starts with NUL and contains ASCII `TODO`. The binary-enabled recursive result adds the binary path; listing an explicit binary match also returns its filename without dumping bytes. `link.py` and `app.py` can describe the same underlying content; path counts are not unique inode or entity counts. A successful search is not proof every candidate was completely scanned.

## 8. Regex engines and Unicode

The default ripgrep regex syntax supports literals, classes, anchors, repetition, groups, alternation, and Unicode-aware matching. It is not GNU BRE, POSIX ERE, or Python regex syntax in full. Look-around and backreferences are unsupported by the default engine. Use `-P` or `--engine pcre2` only when the installed build supports PCRE2 and the use case requires its semantics. `--engine auto` chooses one engine for all supplied patterns depending on required features; use explicit engine choice for reproducibility. Avoid unbounded PCRE searches with nested ambiguous repetition, especially on untrusted input. The default Rust regex crate uses algorithms with a documented O(m*n) worst-case bound for individual searches (m expanded pattern size, n haystack bytes); with fixed pattern size this is linear in n. This is not a guarantee for the whole CLI workload or all-match iteration: repeated searches can cost more, and large patterns, traversal, output and I/O still matter.

Unicode awareness is normally enabled even under `LC_ALL=C` in rg. `\d` can match Unicode decimal digits; `[0-9]` deliberately restricts ASCII. `--no-unicode` changes character-class and other semantics; it is not a universal encoding repair switch. Input decoding can depend on encoding/BOM handling and flags such as `--encoding`; do not assume byte offsets in transcoded text identify the original bytes. Ripgrep's regex default ordered alternation can differ from POSIX leftmost-longest matching. Whole-word semantics depend on the engine and Unicode word-character definition. Reuse the previous lesson's positive/negative tests rather than assuming cross-engine equivalence.

### Guided block 08 — Unicode, dialect and optional PCRE

```bash
r -n -x -e '\d+' -- outside/digits.txt
r -n -x -e '[0-9]+' -- outside/digits.txt
r -n -x --no-unicode -e '\d+' -- outside/digits.txt
printf 'ab\n' | r -o -e 'a|ab' -
printf 'ab\n' | LC_ALL=C grep -E -o -e 'a|ab'
r -o -e '(?<=TODO )retry' -- repo/app.py > output/unsupported.txt 2> output/unsupported.err
printf 'default lookbehind status=%s\n' "$?"
if rg --pcre2-version >/dev/null 2>&1; then
  r -P -o -e '(?<=TODO )retry' -- repo/app.py
else
  printf 'PCRE2 unavailable: optional test pending\n'
fi
```

Expected on the reference PCRE2-enabled build:

```text
1:123
2:١٢
1:123
1:123
a
ab
default lookbehind status=2
retry
```

`١٢` is Arabic-Indic digits one and two. The default engine chooses the first ordered alternative `a`, whereas GNU grep ERE selects `ab` in this example. The invalid default-engine lookbehind must report error, not no match. PCRE2 extracts `retry` only after the `TODO ` prefix. If unavailable, the optional PCRE2 test remains pending, and a supported fixed-string or regex with explicit extraction logic is preferable for this case. Never switch engines blindly to make an error disappear.

## 9. Exit statuses, diagnostics and independent verification

For ordinary search, ripgrep returns 0 when at least one match is found and no error prevents success, 1 when no match is found and no error occurs, and 2 for errors (including pattern compilation or input-read failures). With `-q`, finding a match can override errors; it may terminate before other files are read. `--files` uses status 0 for candidate files and 1 when none are found (errors still matter). GNU `timeout` can produce its own codes, e.g. 124 when time limit is reached, and 137 if killed with SIGKILL; distinguish wrapper failures from rg statuses. Output can be partial even when an error is detected. `--no-messages` hides some diagnostics, not their underlying meaning; do not suppress diagnostics in evidence collection. Capture status immediately, before another command resets `$?`.

### Guided block 09 — Match, no match, invalid pattern and missing input

```bash
for pattern in TODO NOT_PRESENT '['; do
  r -n -e "$pattern" -- repo/app.py > output/status.out 2> output/status.err
  rc=$?
  printf 'pattern=%s status=%s\n' "$pattern" "$rc"
done
r -n -H -F -e TODO -- repo/app.py repo/missing.py > output/partial.out 2> output/partial.err
rc=$?
printf 'mixed input status=%s\n' "$rc"
wc -l < output/partial.out
if [ -s output/partial.err ]; then printf 'diagnostic present\n'; fi
```

Expected:

```text
pattern=TODO status=0
pattern=NOT_PRESENT status=1
pattern=[ status=2
mixed input status=2
1
diagnostic present
```

The last command can emit a valid line from the existing file while failing another operand. Do not publish it as a complete inventory. This loop is an educational diagnostic: real automation must propagate unexpected failures, keep stderr separate and make a deliberate policy for zero matches. A failed command may leave old, empty or partial outputs depending on redirection and stage. Do not overwrite important result files directly; the detailed safe publication protocol is lesson 37.

## 10. Machine-readable evidence and reproducible search

Human-readable output has prefixes, context separators, color and path characters. Do not split `path:line:text` blindly: paths may contain colons/newlines, and text can contain delimiters. `--files -0` and `-l -0` NUL-terminate path records; they are safe framing for filenames, not a general JSON protocol. Never store NUL-delimited bytes in Bash command substitution (NUL cannot be stored in shell variables); pass streams directly to compatible utilities. `--json` emits a stream of JSON objects describing search events (e.g. begin, match, end, summary, context). Path/line values can be represented as text or Base64-encoded bytes; use a real JSON parser later, not `cut` or grep as a parser. Byte offsets and line numbers have different meanings. JSON output itself may include sensitive matching content. `--stats` reports search statistics for diagnostics; not a substitute for a measured controlled benchmark or independent verification.

### Guided block 10 — Independent path-set oracle

```bash
# Expected paths derived by hand from the fixture and its rules.
printf '%s\n' repo/app.py repo/src/util.py > output/expected.paths
if r -l -t py -g '!.hidden.py' -i -F -e TODO -- repo > output/actual.paths 2> output/search.err; then
  if cmp -s output/expected.paths output/actual.paths; then
    printf 'exact path set verified\n'
  else
    printf 'path set mismatch\n' >&2; exit 1
  fi
else
  printf 'search failed or no matches; inspect search.err\n' >&2; exit 1
fi
r -l -0 -F -e TODO -- 'repo/space name.txt' | od -An -tx1
```

Expected:

```text
exact path set verified
 72 65 70 6f 2f 73 70 61 63 65 20 6e 61 6d 65 2e
 74 78 74 00
```

The explicit negative glob excludes the hidden Python fixture, making this scope consistent with the two-path contract. The oracle is an independently declared expected list, not a second run of the same search. The path ends with `00` (NUL) rather than LF. The oracle uses newline lists only because these two known names have no newlines. For arbitrary pathnames use NUL framing and `sort -z`/`cmp`; the detailed bulk-processing workflow belongs to lessons 18–19. An independent oracle must also check line numbers and text when those are requirements, not only file names.

### Guided block 11 — Compare grep and rg on the same files

```bash
# Same explicit ASCII input set, same fixed string, same case and prefixes.
LC_ALL=C grep -nH -iF -e TODO -- repo/app.py repo/src/util.py > output/grep.matches || exit 1
r -n -H -i -F -e TODO -- repo/app.py repo/src/util.py > output/rg.matches || exit 1
printf 'repo/app.py:2:    # TODO retry a.b\nrepo/src/util.py:2:    # todo retry\n' > output/expected.matches || exit 1
cmp -s output/expected.matches output/grep.matches || exit 1
cmp -s output/expected.matches output/rg.matches || exit 1
printf 'both tools match independent oracle\n'
wc -l < output/rg.matches
```

Expected:

```text
both tools match independent oracle
2
```

This establishes equivalence for this particular ASCII fixed-string search only. It does not establish performance superiority or regex compatibility. Recursive `grep -r` generally does not respect Git ignore files and includes hidden files under a directory operand; compare only explicitly identical input sets, or specify exact exclusions for each tool. GNU grep `-R` and ripgrep `-L` follow symlinks differently in option naming; grep `-P` and rg `-P` both require supporting builds but details differ. POSIX grep is commonly available in minimal environments; rg may need installation. Use grep for portable scripts and well-defined line filters; use rg for developer repository exploration when its selection defaults are desired and verified.

## 11. Resource planning and measurement

A million files can impose metadata and open-call overhead even if they are tiny. A few enormous files can impose read bandwidth and huge-line memory pressure. A large result stream can dominate time and storage. `--max-depth N` limits traversal depth relative to each root, `--max-filesize SIZE` excludes larger files, `-j N` controls search threads, `--max-count N` limits matching lines per file, and `--max-columns N` can limit display of long lines. These controls change search scope or output and therefore cannot prove exhaustive search. `--sort path` gives deterministic path order and disables parallel searching in this mode. `--files` may help estimate candidate count but itself performs traversal. Never pipe a required complete search to `head` and call it a full result; the consumer may close early and the producer may fail. Use status-aware bounded results with explicit limits.

Worked example (hypothetical, not benchmark): a repository contains 2,000 source files averaging 8 KiB each. Source payload = 2,000 × 8 × 1,024 = 16,384,000 bytes = 16.384 MB = 15.625 MiB. If 600 ignored generated files average 100 KiB, excluding them avoids considering up to 61,440,000 bytes = 58.59375 MiB of additional payload under this model. This does not mean that every byte would have been read or that time savings equal byte savings. If a hypothetical device sustained 80 MiB/s for sequential reading, 15.625/80 ≈ 0.195 s is an idealized payload-only time; metadata, CPU, cache, parallelism and output invalidate a prediction of observed wall time. If 50,000 matching lines each serialize to 160 bytes including prefixes/newline, output is 8,000,000 bytes ≈ 7.629 MiB. Minimize output and plan space before scanning.

For a controlled comparison, use the same explicit regular files and same pattern/flags, verify equal semantic output first, run a small number of trials, record tool versions, filesystem, input bytes, match count, locale, engine, thread count, cache limitations and wall time. Report measured values, not invented numbers. Do not flush system caches or saturate disks/CPU to benchmark. If timing resolution is poor for tiny files, report that limitation. Detailed system profiling is module 05.

### Guided block 12 — Final verification and evidence

```bash
sha256sum -c output/input.sha256 || exit 1
printf 'all declared input hashes verified\n'
printf 'candidate Python files (hidden fixture excluded): '
r --files -t py -g '!.hidden.py' repo | wc -l || exit 1
printf 'selected lines: '
wc -l < output/rg.matches
```

Expected: one `OK` line per regular input in the original manifest, followed by:

```text
all declared input hashes verified
candidate Python files (hidden fixture excluded): 2
selected lines: 2
```

The pipeline has `pipefail` from setup. This bounded inventory contains ordinary line-safe paths; use NUL framing for arbitrary names. A matching checksum confirms byte equality against this original manifest, not complete search semantics. Preserve the evidence and the path manifest. If removing the lab, first return to the approved parent and inspect the exact workspace path; remove only your own synthetic workspace using the earlier module's safe deletion policy. Do not delete the original inputs or use broad globs. If a test fails, keep diagnostics, stop any publication, inspect scope/status, restore a fresh fixture if needed, and rerun after correcting the cause. No administrator privileges, paid compute or production endpoints are needed.

## 12. Engineering applications and trade-offs

| Scenario | Appropriate scoped search | Interpretation boundary |
|---|---|---|
| Software engineering | find TODO comments in authorized source files using `-t py` | comments may be stale; not proof of a bug |
| DevOps/SRE | locate a known synthetic error identifier in an admitted log subset | count of matching lines is not incident count |
| Data engineering | locate configuration declarations in test pipeline code | YAML/JSON must be parsed and validated separately |
| ML/MLOps | identify references to a dataset version in scripts and configs | not proof of training provenance |
| GenAI/Agent engineering | locate references to a synthetic model alias or tool name | not proof the model/tool is currently invoked |
| Backend/distributed systems | find call sites of a retry function or request identifier | static text cannot establish runtime causation |
| AI infrastructure | locate inference timeout or resource settings in local synthetic configs | effective settings and performance require independent measurement |

Use exact scopes and minimal output, especially for investigations involving sensitive repository content. Never paste real credentials, proprietary code or confidential logs into external tools. A secret-looking match should be handled through authorized incident procedures; do not expose adjacent lines or change/delete original records just to hide evidence. Ignore rules are convenience filters, not access control. `--hidden`/`-uuu`, explicit paths and symlink following can bypass expected filtering. Treat repository-supplied configuration and executable preprocessors as untrusted. This course uses `--no-config`, no `--pre`, and known fixtures only.

## 13. Troubleshooting decision guide

| Symptom | Likely causes | Investigation / corrective action |
|---|---|---|
| Zero matches | Wrong case, pattern, scope, ignored path | capture status; compare `--files` and independent expected paths; use `-F` for literal text |
| Status 2 | Invalid pattern, inaccessible input, bad option | inspect stderr; check local help/version; do not report zero incidents |
| File missing from default results | Hidden, ignored, symlink, binary | inspect path inventory and local rules; test explicit approved fixture, not broad overrides |
| `rg -E` behaves unexpectedly | `-E` is encoding, not ERE | use default regex or `-F`, check local help |
| Unexpected case matches | `-i`, `-S`, inline modifiers or config | pin explicit case behavior and use `--no-config` |
| More paths than expected | positive glob override, explicit operands, `-L` | narrow root and test globs in order; compare path sets |
| Different counts from grep | Different file sets, dialect, Unicode, line vs occurrence counts | align input/engine/pattern/output semantics and independent oracle |
| Strange output in terminal | binary or control characters, color | stop displaying; use bounded byte inspection on synthetic files |
| Inconsistent order | parallel search or terminal headings | use explicit formatting and `--sort path` for evidence |
| Very slow search | broad traversal, large line, many matches, expensive engine, I/O | reduce authorized scope, choose literal when possible, use limits; measure separately |
| No stdin results | wrong path or stdin auto-detection | pass `-` for stdin or a root explicitly |
| JSON events not plain matches | `--json` emits multiple event types | use a format-aware parser and select event type later |

## 14. Independent practice (attempt before any solution)

Use fresh synthetic fixtures within an approved directory, not the guided outputs as an oracle. Predict exact selected paths, lines and statuses, then execute and compare. Do not use an AI-generated answer as the only correctness check.

1. Create three small source files containing `error.code`, `errorXcode` and mixed case. Choose literal and regex searches with different expected sets.
2. Create a local ignore rule for a generated file, a hidden file and an ordinary file. Predict the exact default, hidden-only and no-ignore inventories. Explain the explicit-file exception.
3. Use two contradictory glob rules in both orders on known fixture files. Predict which is eligible; show why this is not an access control boundary.
4. Make two source files and one non-source file with the same token. Compare `-t` and `-g` selections, including an intentionally ignored source file.
5. Build a repeated-token corpus and calculate matching-line and occurrence counts independently. Verify `-c` and `--count-matches` and explain the difference.
6. Construct a two-line log fixture with ASCII and Unicode digits. Decide whether the identifier contract allows only ASCII; compare `[0-9]` and `\d`.
7. Reproduce status 0, 1 and 2 with a valid match, no match and invalid pattern or missing operand. Capture stdout/stderr separately. Demonstrate why partial output cannot be trusted.
8. In a private fixture tree, create a symlink pointing to a known regular file within the same tree. Predict default recursion, explicit operand and follow-mode results. Do not create outside links or loops.
9. Create a known NUL-containing binary fixture and inspect bytes without displaying raw data. Compare default recursive search versus explicit path with `-l`.
10. Build a small authorized source investigation with a precise search contract. Compare GNU grep and rg on the same explicit files. Provide a manual matching-line oracle and justify your tool choice.
11. Create a newline-containing filename in a fresh sandbox; verify `--files -0` using `od` or NUL-safe comparison. Do not parse it using shell word splitting.
12. Optional: if PCRE2 is supported, build a minimal positive/negative look-around corpus; verify default engine rejection and explain how a simpler supported regex might solve the same search. No stress tests.

## 15. Technical reasoning questions

Answer in your own words before reviewing the relevant sections. Explain mechanisms, not just options.

1. Why can `rg --files` include a binary file that ordinary recursive search skips?
2. Why does `rg -F 'a.b'` differ from `rg 'a.b'`?
3. Why is `rg -E` not an ERE switch?
4. Why is no output not equivalent to exit status 1?
5. How can `rg -q` return success while a different input failed?
6. Why might a positive `-g` pattern expand the search instead of narrowing it?
7. Compare `.gitignore`, `.ignore`, `.rgignore` and hidden-path rules.
8. Why does an explicit ignored file sometimes produce a match?
9. Distinguish a type filter from a parser of that file type.
10. Explain why `-l` does not prove every byte was scanned.
11. Compare Unicode `\d` with `[0-9]` for an ASCII request ID.
12. Why does the default engine omit backreferences and look-around? What changes with PCRE2?
13. Explain why matching-path count is not unique-file count in a symlink tree.
14. Explain why a benchmark with different ignore settings is invalid as a fair engine comparison.
15. How could `--json` help structured result consumption, and why must it be parsed?
16. Calculate payload size in MiB for 5,000 files averaging 4 KiB, and explain why this does not predict peak memory.
17. Why is a matched config line not proof of an effective setting?
18. Describe how to distinguish a zero-result search from incomplete or inaccessible input without exposing sensitive content.

## 16. Mastery gate and evidence checklist

The following proposed file-level gate supplements the module roadmap; it does not override later project/assessment contracts. Completion requires independent execution and explanation, not just reading. Record the environment (distribution, Bash, rg build/version, locale, engine, threads, output flags, time and scope limits), admission and exact input manifest, predicted candidate paths and matching lines, commands, actual stdout/stderr/status, expected-versus-actual comparisons and negative test outcomes. Record exclusions and unsupported features. Redact evidence only with a declared policy; use synthetic data to avoid disclosure. Keep expected output separate from observed output. Missing optional PCRE2 can be documented; it does not block default-engine mastery, but PCRE-specific live competence remains pending. Missing rg prevents practical mastery.

Mandatory checks for this lesson:

| Capability | Independent acceptance evidence |
|---|---|
| Pattern-mode choice | literal and regex produce independently predicted different matches |
| Case/context/count semantics | selected-line and occurrence counts reconciled, context identified as nonmatching |
| File-scope prediction | default, type, glob, hidden and ignore variant inventories checked against known paths |
| Boundary safety | no unauthorized roots, no external symlinks, no binary/secret dumping, no unsafe commands |
| Engine awareness | explain Unicode and default-engine limitations; optional PCRE2 capability recorded |
| Error handling | distinguish 0/1/2, capture stderr and reject incomplete output |
| Independent correctness | same-scope grep comparison and manually computed oracle both agree |
| Integrity and reproducibility | declared original fixture hashes unchanged, versions and scope recorded |
| Technical reasoning | explain at least one failed prediction, correction and retest without relying on copied answers |

If a check fails, revisit its section, modify only a fresh synthetic fixture, predict the new result, rerun and document the correction. Do not proceed to Lab 01 mastery until the SC02 concepts can be combined independently. Next scheduled lesson: `../SC03-Field-Extraction-Joins-Sorting-and-Deduplication/08-cut-delimiters-fields-and-character-ranges.md` (not yet authored at this point). It introduces selecting fields from simple delimited records; search and field extraction are separate operations.
