# 14 — Shell Expansion, Globbing, and Hidden Files

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC03-Command-Resolution-Expansion-and-Quoting/`

## 1. Purpose and learning objectives

An engineer wants to inspect every text file in a dataset directory. Typing `input/*.txt` looks like passing a single pathname, but Bash may replace that word with several actual pathnames before a utility runs. An empty directory, hidden file, unexpected filename, or changed shell option can silently alter the argument list. Understanding this transformation is essential before automating filesystem operations.

After this lesson, you should be able to:

- Explain why shell expansion is different from command resolution and utility-specific option parsing.
- Trace the order of Bash's main expansions, including quote removal.
- Predict filename matches using `*`, `?`, bracket expressions and explicit directory components.
- Explain hidden-file rules, including the special names `.` and `..`.
- Compare default unmatched patterns, `nullglob` and `failglob`, and inspect relevant Bash options.
- Distinguish glob patterns from regular expressions, brace expansion and literal filenames.
- Preview exact argument boundaries, including names containing spaces and leading dashes.
- Use controlled, read-only batch selection, verify the actual matches and recognize when to stop.

The scope is foundational Bash pathname expansion. Full quoting rules follow in lesson 15; variable and arithmetic expansion, arrays, scripting control flow and advanced text processing have their own lessons. The small examples here are supervised recipes, not substitutes for those lessons.

## 2. Prerequisites and learning method

| Prior lesson | Reuse here |
|---|---|
| [04 — Command syntax](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Arguments and statuses |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Builtin help and version-specific manuals |
| [07 — Navigation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | Working directory and hidden entries |
| [08 — Paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md) | Path components and home expansion |
| [09 — Temporary resources](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private fixture creation |
| [10 — File operations](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | Exact operands and safe removal |
| [11 — File inspection](../SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md) | Bounded previews |
| [12 — Metadata](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Link and path validation |
| [13 — Command resolution](13-which-type-command-whereis-and-path.md) | Shell interpretation and executable discovery |

Reuse the Stage 0 wildcard, text and filesystem foundations and the authorization policy in `00-Stage-1-Overview/`. Consult [lesson 02](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) before practical work. If you cannot explain a relative path or safely handle an existing destination, revisit lessons 08–10 first.

For each experiment: predict the exact arguments and their count; consult the manual; run the read-only preview; compare; explain any difference; then record evidence. All outputs below are expected, not claims about your machine.

## 3. The shell expansion model

### 3.1 From typed text to arguments

Expansion transforms parts of a parsed command into values. It is not simply text replacement performed by the Linux kernel. Bash interprets syntax and produces the command's arguments. An external program normally receives an argument vector, not the original command line. A builtin receives the resulting arguments within Bash itself.

```text
Command text: printf '<%s>\n' input/*.txt
                       |
              Parse words and quoting
                       |
              Expand eligible words
                       |
              Search directory entries for matches
                       |
              printf + format + one argument per match
                       |
              Print arguments (no file content read)
```

If the shell is Bash and filename expansion is enabled, the utility does not need to implement `*` for this example. In contrast, quoting a pattern allows a program to receive the pattern literally and interpret it using its own rules, if it supports patterns. This distinction matters later for tools such as `find` and `grep`.

### 3.2 Main expansion stages

For ordinary Bash command arguments, the simplified order is:

| Order | Mechanism | Example | Effect |
|---|---|---|---|
| 1 | Brace expansion | `run{1,2}` | Generates two strings, whether files exist or not |
| 2 | Tilde expansion | `~/lab` | Substitutes a home-directory prefix |
| 2 | Parameter expansion | `$name` | Substitutes a parameter value |
| 2 | Arithmetic expansion | `$((2+3))` | Produces `5` |
| 2 | Command substitution | `$(printf alpha)` | Captures output (trailing newlines removed) |
| 2 | Process substitution (when supported) | `<(printf alpha)` | Supplies a pathname-like interface to a process's output |
| 3 | Word splitting | unquoted `$name` with spaces | May split expansion results into multiple fields |
| 4 | Filename expansion | `input/*.txt` | Replaces eligible patterns with matching pathnames |
| 5 | Quote removal | `'input/*.txt'` | Removes syntactic quoting while preserving protected data |

The operations in group 2 are performed in the relevant left-to-right order, not as a rigid sequence of separate passes for every possible word. Process substitution is platform-dependent. Assignment words, conditional expressions, redirections and other special contexts follow additional rules; the table describes ordinary argument words. Quoting information is retained throughout the expansion process, even though syntactic quote characters are removed at the end.

Example: brace expansion of `input/{sample,-note}.txt` produces two literal pathnames. It does not check existence. Filename expansion of `input/*.txt` depends on current directory entries. A quoted `"input/*.txt"` is one literal argument. Quotes from a variable's value are ordinary data, not new shell syntax. Bash does not normally reparse expanded data as a new command line.

### 3.3 Argument boundaries and word splitting

Unquoted expansion of a variable containing `input/with space.txt` can produce two arguments under normal `IFS` settings. Quoting the variable preserves one. By contrast, globbing occurs after splitting: a pathname generated by a glob remains one argument even if its name contains spaces. Do not confuse these mechanisms or use unquoted variables as a general filename-list representation.

## 4. Filename expansion and pattern syntax

A glob is a pattern matched against names. A wildcard is a pattern character with a special matching rule. Bash enumerates matching directory entries, subject to search permissions, locale and options. It can match directories, links and other objects as well as regular files; the suffix alone is not a type check. Each ordinary match is delivered as a separate argument.

| Pattern | Meaning | Example matches | Example nonmatches |
|---|---|---|---|
| `*` | Zero or more characters within one component | `a.txt`, `alpha.txt` | A name in a deeper directory without another component |
| `?` | Exactly one character | `run1.txt` for `run?.txt` | `run10.txt` |
| `[abc]` | One character from the set | `runa.txt`, `runb.txt` for `run[ab].txt` | `runc.txt` |
| `[0-9]` | One character in a range | `run2.txt` | `run12.txt` |
| `[!0-9]` | One character outside the range | `runa.txt` | `run2.txt` |
| `[[:digit:]]` | One character in the named digit class | `run1.txt` in C locale | `runa.txt` |

Ranges and character classes can depend on locale. The examples use `LC_ALL=C` for deterministic ASCII fixtures; this is not a recommendation to disable Unicode processing in actual applications. Bash's `globasciiranges` can change range comparisons. Check the current shell and installed documentation instead of assuming the same ordering or match set everywhere.

Patterns normally match a complete path component rather than an arbitrary substring. `input/*.txt` contains the literal directory `input`, then a pattern for one name in it. Ordinary `*` does not consume `/`. `input/*/*.txt` selects one additional directory level, not arbitrary depth. With Bash `globstar` enabled, an appropriate `**/` pattern can traverse multiple levels; do not enable it for this lesson's bounded selection tasks. Large recursive expansions can be costly, and matching a pathname does not prove it is authorized or safe to follow.

### Worked example: predict one-character matches

For names `run1.txt`, `run2.txt`, `run10.txt`, `runa.txt`:

- `run?.txt` selects `run1.txt`, `run2.txt`, `runa.txt` (three).
- `run[12].txt` selects the first two (two).
- `run*.txt` selects all four (four), because `*` permits any length, including zero.
- `run[!0-9].txt` selects `runa.txt` (one).

Do not infer that these names represent valid datasets. Pattern selection is only a name-based filter.

## 5. Hidden files and directory boundaries

A leading dot makes a name conventionally hidden from ordinary listings and globbing, not encrypted or protected by permissions. Hidden files can contain sensitive configuration, so explicitly limit selection to synthetic input.

| Expression | Normal Bash behavior with `dotglob` off |
|---|---|
| `input/*` | Matches non-dot names directly inside input |
| `input/*.txt` | Matches visible names ending in `.txt` |
| `input/.*` | Selects dot names; handling of `.` and `..` depends on Bash version/options |
| `input/.[!.]*` | Selects names starting with a dot followed by a non-dot character |
| `input/..?*` | Selects names beginning with two dots followed by at least one character |

The last two patterns can be used together to describe ordinary hidden names while excluding `.` and `..`; each can remain literal if unmatched. Never use them for deletion here. The kernel interprets `.` as the current directory and `..` as a parent path component. These names are not ordinary data files.

Bash 5.2 introduced `globskipdots`, enabled by default, which excludes `.` and `..` from pathname expansion. Earlier Bash versions may include these names in explicit dot patterns. Enabling `dotglob` lets ordinary wildcard patterns include leading-dot names but does not by itself make `*` select `.` and `..`. Check `globskipdots` separately when supported.

A hidden directory at an intermediate component also needs appropriate matching. Explicitly naming `input/.cache/` can reach that directory even when dotglob is off. Matching a directory name does not inspect its contents automatically.

## 6. Unmatched patterns and shell options

Suppose `input/*.missing` matches no entries. The behavior is a policy of the shell, not of the utility being invoked.

| Policy | Argument result | Consequence |
|---|---|---|
| Default (`nullglob`, `failglob` off) | Literal `input/*.missing` | A utility may try to access that exact name |
| `nullglob` | Zero arguments contributed by that word | A command may receive fewer operands than expected |
| `failglob` | Expansion error | The affected command is not executed |
| Both enabled | `failglob` takes precedence on no match | Treat as expansion failure |
| `set -f` | Filename expansion disabled | Pattern stays literal even if matching files exist |

`nullglob` is not automatically safe: a utility invoked without a filename might read standard input, list the current directory or perform a default operation. `printf '<%s>\n'` with no value arguments still prints `<>` in Bash; it does not prove that one empty match exists. Count the matches explicitly.

### 6.1 Option controls

Use `help shopt`, `help set`, and `man bash` if installed. Check local Bash version with `bash --version`. Do not change your actual startup configuration for these experiments.

| Setting | Purpose |
|---|---|
| `shopt -s nullglob` / `shopt -u nullglob` | Enable / disable removing unmatched pattern words |
| `shopt -s failglob` / `shopt -u failglob` | Enable / disable expansion error on no match |
| `shopt -s dotglob` | Include leading-dot names in eligible patterns |
| `shopt -s nocaseglob` | Ignore case in filename pattern matching |
| `shopt -s globskipdots` (if supported) | Exclude the special dot entries |
| `shopt -s globstar` | Enable recursive `**` matching; keep off here |
| `set -f` / `set +f` | Disable / re-enable filename expansion |
| `shopt -p NAME` | Print a reusable representation of an option's state |

`shopt -q NAME` tests whether an option is enabled; a disabled option returns nonzero, and an invalid name is also an error. Check the diagnostic and version before treating the result as a capability test. `GLOBIGNORE` can exclude matching names; a nonempty value can also turn on dotglob. Clear it only in your dedicated practice shell. `extglob` adds other pattern constructs but is beyond this lesson; keep it off. In Bash releases supporting `GLOBSORT`, ordering can be configured; do not assume that option exists on Bash 5.2.

Use parentheses around temporary demonstrations to execute them in a subshell environment. Setting options there does not change the parent shell. A failglob error can abort more than one command in a noninteractive shell, so isolate the failure in a child/subshell, not in the main lab setup. The examples assume ordinary Bash, not POSIX `sh`.

## 7. Globs versus regular expressions and literal text

| Question | Bash filename glob | Extended regular expression (preview only) |
|---|---|---|
| Any sequence | `*` | `.*` |
| One character | `?` | `.` |
| Repetition | `*` stands on its own | `*` repeats the preceding expression |
| Example suffix | `*.txt` | `\.txt$` |
| Input domain | Directory entry names in pathname expansion | Text supplied to a regex engine |

A glob's `.` is ordinarily a literal dot; in a regular expression, unescaped `.` usually matches a character. Regex searching can match substrings, depending on the API; a glob matches its component. Neither is interchangeable with brace expansion, which generates strings independent of existing files. Advanced grep and regex syntax are deferred to `03-Linux-Text-and-Data-Processing/`.

Quoting or escaping wildcard characters prevents shell expansion. Use `printf '%s\n' 'input/*.txt'` to pass a literal pattern. Use a quoted variable when it holds a single literal pathname. A mixed expression such as `"$dir"/*.txt` protects the directory value but intentionally leaves the suffix pattern active. The directory value must still be authorized; quotes do not stop traversal or symlink escapes.

## 8. Laboratory admission and fixture

Use only a normal-user approved Linux/Bash lab with a private Linux-home directory (not a Windows share, host mount, shared writable directory or production filesystem). Verify the home directory, user ID, command provenance and recovery plan under the overview safe-execution policy. A private directory is a convention, not a sandbox for executing malicious code. Stop on any unexpected result; do not elevate privileges. No downloads, installations, network access or recursive operations are needed.

Each experiment starts with a fresh fixture. Open a dedicated clean Bash from the admitted terminal (not a privileged account): `env -u BASH_ENV bash --noprofile --norc`. This prevents typical profile and BASH_ENV loading, but is not a security boundary or a full environment reset. Use the trusted inherited PATH and check that the tools resolve as expected. Do not run untrusted startup files. Within this child shell check that `id -u` is nonzero, `$HOME` is the approved physical home, and the tools are available. Set locale/options only inside this child shell. The setup uses normal Bash/GNU commands and limited synthetic writes.

Run this setup as one block after admission; if it fails, stop and inspect the explicitly created artifacts. Do not run any later experiment on a partially initialized fixture. `exit` here closes the dedicated lab shell, not your host system.

```bash
umask 077
export LC_ALL=C
unset GLOBIGNORE
unset GLOBSORT
set +f
set +e
set +u
set +o pipefail
set +o posix
set -B
shopt -u nullglob failglob dotglob nocaseglob globstar extglob
# globskipdots exists in Bash 5.2 and later; enable only when supported.
if shopt -s globskipdots 2>/dev/null; then :; fi
IFS=$' \t\n'
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
pwd -P
mkdir -- input output logs || exit 1
printf 'alpha\nbeta\ngamma\n' > input/sample.txt || exit 1
printf 'one\n' > 'input/with space.txt' || exit 1
printf 'hidden\n' > input/.hidden || exit 1
printf 'dash\n' > input/-note.txt || exit 1
mkdir -- input/patterns input/patterns/sub input/patterns/.cache || exit 1
printf 'one\n' > input/patterns/run1.txt || exit 1
printf 'two\n' > input/patterns/run2.txt || exit 1
printf 'ten\n' > input/patterns/run10.txt || exit 1
printf 'letter\n' > input/patterns/runa.txt || exit 1
printf 'upper\n' > input/patterns/UPPER.TXT || exit 1
printf 'secret-free\n' > input/patterns/.hidden.txt || exit 1
printf 'double-dot\n' > input/patterns/..note || exit 1
printf 'nested\n' > input/patterns/sub/nested.txt || exit 1
printf 'cache\n' > input/patterns/.cache/item.txt || exit 1
printf 'literal\n' > 'input/patterns/star*.txt' || exit 1
```

`lab` stores the exact created path. Record a redacted label, not your real home. Verify the physical location and expected inventory before running each experiment. Only fresh synthetic ASCII data are used. The extra patterns subdirectory extends the roadmap's standard fixture without changing its original four files or requiring any additional curriculum file.

## 9. Guided practical experiments

Use a separate fresh fixture per experiment. All experiments below are read-only except the controlled shell-state changes inside subshells; no file is changed by the example itself. Write down your predicted output before running each block. Use the exact cleanup procedure in section 13 between experiments. `printf` is a builtin in the intended Bash environment. `%s` prints data as a string; `%q` is a Bash-specific representation useful for inspecting argument boundaries (not necessarily a human filename format).

### Experiment 1 — Expansion versus string generation

```bash
printf '<%s>\n' input/{sample,-note,absent}.txt
printf '<%s>\n' input/*.txt
printf '<%s>\n' 'input/*.txt'
```

Expected: the first command emits three generated names in brace order, including nonexistent `absent.txt`. The second emits `input/-note.txt`, `input/sample.txt`, `input/with space.txt` in C-locale order. The third emits the literal pattern. Explain why the first command does not prove all three files exist.

### Experiment 2 — One-character, set and range patterns

```bash
printf '<%s>\n' input/patterns/run?.txt
printf '<%s>\n' input/patterns/run[12].txt
printf '<%s>\n' input/patterns/run[0-9].txt
printf '<%s>\n' input/patterns/run[!0-9].txt
printf '<%s>\n' input/patterns/run[[:digit:]].txt
```

Expected counts: 3, 2, 2, 1, 2. `run10.txt` is absent from all these selections because it has two digits. `run[!0-9].txt` selects only `runa.txt` under the fixture's C locale. Compare with the worked example, and explain why a bracket expression is not a whole string.

### Experiment 3 — Directory components and nested data

```bash
printf '<%s>\n' input/patterns/*.txt
printf '<%s>\n' input/patterns/*/*.txt
printf '<%s>\n' input/patterns/.cache/*.txt
```

Expected first list: `run1.txt`, `run10.txt`, `run2.txt`, `runa.txt`, `star*.txt`, each with the same directory prefix. Expected second: `input/patterns/sub/nested.txt`; third: `input/patterns/.cache/item.txt`. The `*` in the actual name `star*.txt` is data after matching; it is not expanded again. Verify that the first list does not recursively descend or select uppercase `.TXT`.

### Experiment 4 — Hidden files and explicit dot patterns

```bash
printf '<%s>\n' input/.*
printf '<%s>\n' input/patterns/.[!.]* input/patterns/..?*
( shopt -s dotglob; printf '<%s>\n' input/*.txt )
( shopt -s dotglob; printf '<%s>\n' input/patterns/*.txt )
```

Expected first: `.hidden` with the input prefix on Bash 5.2+ with globskipdots on; earlier Bash may also list `.` and `..`. The second prints `.cache`, `.hidden.txt`, `..note` with the patterns prefix. The third remains the three visible `.txt` names because `.hidden` lacks that suffix. The fourth includes `.hidden.txt` plus the five visible `.txt` names. The parent shell still has dotglob disabled. Do not access or delete hidden personal files.

### Experiment 5 — Default unmatched behavior

```bash
printf '<%s>\n' input/*.missing
printf 'status=%s\n' "$?"
cat -- input/*.missing
printf 'status=%s\n' "$?"
```

Expected: literal pattern and `status=0`, then a diagnostic for the nonexistent literal filename and a nonzero status. GNU cat typically returns 1. The failure is a utility-level open failure, not a Bash glob error. No data changes.

### Experiment 6 — nullglob and accurate match counts

```bash
(
  shopt -s nullglob
  matches=(input/*.missing)
  printf 'count=%s\n' "${#matches[@]}"
  printf '<%s>\n' "${matches[@]}"
  matches=(input/*.txt)
  printf 'count=%s\n' "${#matches[@]}"
  printf '<%s>\n' "${matches[@]}"
)
printf '<%s>\n' input/*.missing
```

Expected: count 0, then `<>` (printf's missing-value behavior), count 3 and the three visible text pathnames. Last output is the literal unmatched pattern, proving the option change did not escape the subshell. `matches=(...)` collects words in an indexed array; `${#matches[@]}` counts elements, while `"${matches[@]}"` passes each element independently. Formal array study is lesson 36. Do not treat an empty match list as permission to execute another command.

### Experiment 7 — failglob aborts the affected command

```bash
( shopt -s failglob; printf 'UNEXPECTED <%s>\n' input/*.missing )
printf 'subshell-status=%s\n' "$?"
( shopt -s nullglob failglob; printf 'UNEXPECTED <%s>\n' input/*.missing )
printf 'subshell-status=%s\n' "$?"
```

Expected: expansion diagnostic for each subshell, nonzero status (typically 1 in tested Bash), and no `UNEXPECTED` output. Bash performs expansion before executing printf; the child fails and the parent can report its status. This is not a syntax error or a failed file-open attempt. Do not enable failglob in your ordinary shell simply to try the experiment.

### Experiment 8 — Case sensitivity and disabling expansion

```bash
printf '<%s>\n' input/patterns/*.TXT
( shopt -s nocaseglob; printf '<%s>\n' input/patterns/*.TXT )
( set -f; printf '<%s>\n' input/*.txt )
printf '<%s>\n' input/*.txt
```

Expected: first one uppercase file; second six visible files (the five lowercase suffixes and the uppercase one); third literal pattern; fourth three visible files. The options do not rename or modify data. Case-insensitive glob matching is not a claim about filesystem case sensitivity.

### Experiment 9 — Spaces, literal metacharacters and argument boundaries

```bash
name='input/with space.txt'
printf '<%s>\n' "$name"
printf '<%s>\n' $name
printf '<%s>\n' input/*.txt
printf '<%s>\n' 'input/patterns/star*.txt'
printf '<%s>\n' input/patterns/star\*.txt
printf 'escaped=<%q>\n' input/*.txt
```

Expected: one quoted argument, two unquoted arguments (`input/with`, `space.txt`), three intact glob-generated arguments, then two identical literal star pathnames. The final representation makes the space visible as escaped syntax; exact `%q` representation can differ. The unquoted variable here is a deliberate read-only diagnostic, not a pattern for writing or processing files. The leading-dash basename has the safe `input/` prefix; when passing a bare dash-leading name to a supporting utility, use an explicit path or `--`.

### Experiment 10 — Integrated safe dataset preview

```bash
(
  shopt -s nullglob
  matches=(input/*.txt)
  printf 'count=%s\n' "${#matches[@]}"
  printf 'candidate=<%q>\n' "${matches[@]}"
  if [ "${#matches[@]}" -eq 0 ]; then
    printf 'No candidates; stop.\n' >&2
    exit 1
  fi
  for path in "${matches[@]}"; do
    if [ -L "$path" ] || [ ! -f "$path" ]; then
      printf 'Refusing unexpected object: %q\n' "$path" >&2
      exit 1
    fi
    printf 'file=<%s>\n' "$path"
    head -n 1 -- "$path" || exit 1
  done
)
printf 'preview-status=%s\n' "$?"
```

Expected count 3, followed by the candidate list; then each path and first line: dash, alpha, one (in that order). Status 0. The loop is a supervised preview recipe; conditional and loop design are taught later. The fixture is private and single-user, no malicious or concurrent writers. A filename pattern alone is not proof of a regular file. These checks are not race-proof, and do not prove every parent component is trusted. For an unfamiliar workspace, stop and validate its authorized physical boundary before any action. Never turn this preview into wildcard removal, movement or overwriting. Preview does not establish full dataset quality, completeness or schema validity.

## 10. Safe pattern selection and troubleshooting

### 10.1 Decision process

```text
Define intended data scope (approved physical directory)
  -> Verify shell, working directory, locale and relevant options
  -> Choose narrow pattern and explicit directory prefix
  -> Predict match set and zero-match policy
  -> Preview arguments with fixed printf format / count
  -> Check each target's type, path, authorization and expected contents
  -> Unexpected or empty selection? Stop; investigate; do not mutate
  -> Only perform the separately authorized bounded operation
  -> Verify resulting state and record sanitized evidence
```

For this lesson, the last operation is read-only inspection. Do not run a deletion, overwrite, recursive operation, broad wildcard across a home directory, or a pattern built from untrusted user text. Do not use `eval` to make a variable expand as shell syntax. Passing expanded operands through quotes or `--` protects argument interpretation, not authorization or filesystem races. Many entries may also exceed the OS argument-size limit for external programs; bounded selection is preferable to loading an entire tree into a single command. Large-scale traversal and NUL-safe streaming are deferred to later modules.

| Symptom | Likely cause | Safe investigation |
|---|---|---|
| Pattern printed literally | Quoted or escaped, no matches, or `set -f` | Check original syntax, exact directory and shell options |
| Missing dot files | `dotglob` off or dot prefix not explicit | Inspect known synthetic names and option state |
| Too many files | Broad wildcard, dotglob/nocaseglob, nested pattern, changed directory | Stop, inspect argument count, narrow scope |
| Whitespace filename split | Unquoted variable or parsed command output | Quote single filename or use array of exact arguments |
| No operands unexpectedly | `nullglob` removed unmatched word | Check array count before any command |
| Expansion failure | `failglob` and no match | Inspect child-shell diagnostic; choose explicit zero-match handling |
| Order unexpected | Locale, shell release/settings | Compare sets and use explicit sorting policy when needed |
| Path matched but not readable | Permissions, broken symlink or wrong type | Use lesson 12 metadata inspection, not privilege escalation |

### 10.2 Compatibility and engineering trade-offs

Bash versions differ, especially around dot entries and newer options. POSIX-style shells share basic glob syntax but do not necessarily provide Bash `shopt`, arrays, brace expansion or `%q`; do not copy Bash recipes into `/bin/sh`. Other shells may error on unmatched patterns by default. Native Linux, VM, WSL and containers can expose different filesystem case behavior, encoding, permission semantics and tool versions. Use trusted Linux-home data and record actual environment. The experiments require no optional utilities beyond admitted Bash and GNU coreutils; if a tool is missing, use documentation and mark the live activity pending.

Globs are concise for predictable small directory batches, but hide assumptions about membership, order and empty inputs. Explicit manifests are better for exact reproducible ML training inputs. A recursive glob may create many arguments and traverse unwanted directories; a controlled manifest or streaming traversal is often preferable. Do not confuse a sorted filename list with numeric or chronological order: `run10.txt` may sort before `run2.txt`.

## 11. Real-world engineering applications

| Discipline | Example | Engineering judgment |
|---|---|---|
| Software engineering | Select source or test fixtures | Do not accidentally include generated artifacts or omit hidden config |
| Data engineering | Preview staged daily input files | Check count, file type and manifest; do not assume suffix means valid format |
| DevOps/SRE | Inspect a bounded set of synthetic service logs | Use precise prefixes, no accidental production traversal |
| ML/MLOps | Select experiment artifacts | Record exact names and deterministic ordering for reproducibility |
| AI infrastructure | Inspect generated job reports | Avoid huge expansions and unintended shared mounts |
| Backend/cloud engineering | Diagnose environment-specific batch behavior | Check shell implementation, locale and path scope rather than guessing |

This skill supports later filesystem administration, text/data processing, deployment and performance diagnosis. No live datasets, remote servers, APIs, GPUs or paid resources are required.

## 12. Independent practice (attempt before requesting solutions)

Use a fresh fixture per task and only read-only previews unless explicitly creating a new synthetic file under the admitted lab. Do not copy the guided command without predicting its result. No complete answer key is supplied.

1. Predict and verify the exact argument vector for `input/*.txt`, including the whitespace name. Record the count and explain why the shell, not printf, performs matching.
2. Select exactly `run2.txt` and `runa.txt` with one bracket expression, excluding `run1.txt` and `run10.txt`. Predict the full list before running it.
3. Select every visible run name whose final character before `.txt` is a digit, including the two-digit name. Compare with a one-character suffix pattern. Explain how locale could matter for a more complex range.
4. Select only `.hidden.txt` among the pattern directory's hidden names without enabling dotglob. Explain why `..note` should not match your pattern.
5. Show both explicit hidden patterns and ordinary wildcard expansion in an isolated dotglob subshell; inspect whether the special dot entries are excluded in your Bash.
6. Compare default, nullglob and failglob for a new nonmatching suffix. Record both argument count and execution status. Explain why a successful printf does not prove a file existed.
7. Show how to print the literal name containing `*` without expanding it. Contrast it with a wildcard that could match it and other names.
8. Demonstrate the difference between quoted and unquoted expansion of a variable storing a single filename with spaces. Do not use the broken form for file operations.
9. Design two bounded previews: one for visible nested `.txt` files and another for the explicitly named hidden nested directory. Compare membership and explain why the first excludes the second. Do not use recursive globbing.
10. Write a short engineering decision record: a training job expects precisely two input shards; why is a successful `*.txt` preview insufficient? Describe the exact manifest, zero-match policy, type checks and stop conditions you would require.

Verification: compare predicted and actual matches, test the negative case, preserve the fixture and show no additional artifacts. If a tool or option is unavailable, record that portion pending. Ask for graduated hints only after an independent attempt.

## 13. Evidence, explicit cleanup and mastery gate

### Evidence worksheet

| Field | Your evidence |
|---|---|
| Environment / Bash version / locale | Redacted values |
| Experiment ID / working directory label | Authorized synthetic location |
| Pattern and option state | Exact syntax, relevant settings |
| Predicted argument count and members | List with boundaries |
| Actual argument count and members | Sanitized observation |
| Exit status and diagnostic | Capture immediately after target command |
| State check / unexpected results | Confirm no file changes, explain discrepancies |
| Cleanup / remaining limitation | Verified or pending |

Label each entry documented expected, illustrative, observed in your lab, or pending. Never publish unrelated directory names, personal paths, secrets or full environment output.

### Cleanup

If the lab is a disposable VM, reverting an authorized snapshot is an alternative. Otherwise, in the same dedicated shell, manually inspect the physical working directory and verify it is the exact new lab created above, not a symlink or a host share. Inspect known entries and check that there are no extra files or unexpected object types. Confirm these are the synthetic files you created and that no other process uses them. If any check fails or you added independent-practice artifacts, stop and account for every artifact separately. Run only after verifying the exact paths. No globbing in cleanup, including hidden names. The `|| exit 1` guard closes only the dedicated lab shell if an operation fails; it is not a rollback of earlier removals.

```bash
cd -- "$lab" || exit 1
pwd -P
# Stop here and inspect before executing the following removals.
```

```bash
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt || exit 1
rm -- input/patterns/run1.txt input/patterns/run2.txt input/patterns/run10.txt input/patterns/runa.txt || exit 1
rm -- input/patterns/UPPER.TXT input/patterns/.hidden.txt input/patterns/..note 'input/patterns/star*.txt' || exit 1
rm -- input/patterns/sub/nested.txt input/patterns/.cache/item.txt || exit 1
rmdir -- input/patterns/sub input/patterns/.cache input/patterns input output logs || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$lab" || exit 1
```

Check that the original lab path is absent (`[ ! -e "$lab" ] && [ ! -L "$lab" ]` returns success if both checks hold in this private context). If `rmdir` refuses, do not escalate to recursive deletion; inspect the remaining exact entries. Exit the dedicated shell when finished. The home directory and its unrelated files must remain intact.

### Mastery gate

| Required competency | Demonstration |
|---|---|
| Expansion model | Explain stages and brace-versus-filename expansion without memorized command output |
| Wildcard syntax | Correctly predict `*`, `?`, set, range and complement matches |
| Hidden entries | Explain dotglob and version-dependent dot-entry handling |
| Unmatched behavior | Independently reproduce default, nullglob and failglob cases |
| Argument boundaries | Distinguish a glob-generated whitespace name from unquoted variable splitting |
| Safe workflow | Preview exact matches; reject unknown targets, empty unexpected selections and unsafe broad patterns |
| Independent reasoning | Complete all ten exercises with evidence and explain discrepancies |

This is a proposed lesson checkpoint derived from the roadmap, not a new numerical curriculum pass threshold. Any unsafe action or unresolved core misunderstanding requires remediation and a fresh independent attempt. Live activity is pending if your environment cannot execute it. Reading this lesson or following a guided recipe is not demonstrated mastery.

## 14. Key takeaways and next lesson

- Expansion is a shell transformation, not a general filesystem operation by the utility.
- Ordinary filename expansion follows word splitting; each generated pathname remains an argument.
- Globs match names; regex engines match text according to different rules.
- Dot names, no-match policies, options and locale are part of the execution contract.
- Preview and count first; never apply an unchecked broad pattern to a destructive command.

Use [Lab 02 — Safe file operations](../Labs/02-safe-file-operations-in-a-sandbox.md) after completing lesson 15, and revisit this topic when studying [Bash arrays](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md) and [secure scripting](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md). The next lesson is [15 — Single quotes, double quotes, escaping and whitespace](15-single-double-quotes-escaping-and-whitespace.md). It explains quoting in greater depth; do not proceed until you can independently predict argument boundaries here.
