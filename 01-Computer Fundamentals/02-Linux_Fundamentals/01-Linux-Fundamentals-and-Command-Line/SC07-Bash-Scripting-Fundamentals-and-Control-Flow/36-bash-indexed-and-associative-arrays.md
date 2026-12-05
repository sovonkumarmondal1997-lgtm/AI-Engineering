# 36 — Bash Indexed and Associative Arrays

| Curriculum context | Value |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `02-Linux_Fundamentals/` |
| Module | `01-Linux-Fundamentals-and-Command-Line/` |
| Subcategory | `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/` |
| Scheduled position | 37 of 62 (original lesson 36) |
| Level | Beginner to advanced within foundational Bash array handling |
| Suggested effort | 100–140 minutes plus independent practice |

## 1. Purpose and learning outcomes

Suppose you need to launch a command that receives three dataset names: `sample.txt`, `with space.txt` and `-note.txt`. Storing all three names in one space-separated string makes it difficult to know where one name ends and the next begins. Storing each name separately in an array preserves that information. A second collection might map `train` to `ready` and `test` to `pending`. In this case a meaningful key is more useful than a numeric position.

Bash arrays help organize small collections of strings and construct reliable command invocations. Their most important engineering use in this module is preserving **argument boundaries**: the exact number of arguments and the exact contents of each argument, including an empty argument. An array is not a database, a serialized object or a security sandbox. A correctly quoted array can still contain an unauthorized path or an unsafe option.

After completing this lesson you should be able to:

- Declare, initialize, access, update, append to and remove elements of an indexed array.
- Explain zero-based indexes, sparse indexes, element counts and missing versus empty elements.
- Declare and use an associative array with known, nonempty string keys.
- Enumerate indexes or keys and values without accidentally splitting or globbing them.
- Predict the difference between `"${arr[@]}"` and `"${arr[*]}"`, including an empty collection.
- Construct and execute a fixed-command argument vector without rebuilding shell source code.
- Use arrays in functions while understanding local state, process boundaries and return statuses.
- Validate array-related input, select compatible Bash features and verify a small read-only batch CLI.

## 2. Prerequisites and scope

| Reuse | Required ability |
|---|---|
| [09 — workspace creation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) and [10 — safe file operations](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | Create and clean up only a private synthetic fixture. |
| [14 — expansion](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) and [15 — quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Predict word splitting, filename expansion and literal strings. |
| [19 — status](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Capture immediate status; distinguish success from correctness. |
| [20 — variables](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md) and [24 — substitution](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Understand scalar variables, inheritance and integer expressions. |
| [30 — scripts](30-bash-scripts-shebang-execution-and-arguments.md) and [31 — parameters](31-bash-parameters-positional-arguments-and-shift.md) | Execute a reviewed script; preserve `"$@"`; distinguish absent and empty arguments. |
| [32 — tests](32-bash-test-brackets-comparisons-and-exit-codes.md), [33 — decisions](33-bash-if-elif-else-and-case.md), [34 — loops](34-bash-for-while-until-and-loop-control.md), [35 — functions](35-bash-functions-local-variables-and-return-status.md) | Validate bounded data, loop safely, write reusable local-state helpers and propagate status. |

Entry check: explain why `"$@"` preserves two arguments when they are `two words` and an empty string. Explain why `for f in $(ls)` is unsafe. Explain why a function can print a string and return status 7 at the same time. Revisit the corresponding lessons if any answer is unclear.

Learning sequence: model the collection on paper, predict expansions, inspect the receiver's argument count, practice iteration, add a configuration map, compose an argument vector, test success and failure, and repeat independently. This lesson does not teach general-purpose data structures, hashing algorithms, advanced Bash nameref programming, structured data parsers or large-scale batching. Detailed option parsing belongs to [37](37-bash-getopts-and-script-help.md); strict-mode exceptions and security belong to [38](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) and [41](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md). Use the stage overview's admission and safe-command policies before execution.

## 3. Admission and synthetic fixture

Use a fresh, authorized, normal-user maintained Bash 5.x environment for the complete guided sequence (Bash 4+ supports associative arrays, but older releases may need feature-specific adaptations). Native Linux, an Ubuntu guest VM, WSL 2 Linux home or an authorized non-root container is sufficient. The examples require no GPU, cloud account, internet access, package installation, system configuration or administrator privileges. Use an admitted Linux home, not a Windows host share, production repository or a shared writable directory. A private lab is not an isolation mechanism against hostile code or concurrent same-user writers.

All fenced `bash` blocks below constitute one ordered guided session. Parenthesized blocks are intentionally isolated; they do not export their variable changes into the next example. The setup, integrated CLI creation and cleanup run in the dedicated parent shell. Outputs in this lesson are **documented expected results**, not observations of your machine. Never paste expected output or command prompt characters. Stop after an unexpected setup error rather than executing later steps blindly.

Check `id -u` (must not be 0), `HOME` (must be the approved physical Linux home), trusted `PATH`, and installed commands. Start with a clean Bash as in lesson 22; avoid untrusted startup code, exported functions and `BASH_ENV`. The demonstrations assume standard Bash semantics rather than a customized interactive shell.

```bash
id -u
printf 'Bash=%s\n' "$BASH_VERSION"
command -v bash mktemp mkdir pwd head cat cmp rm rmdir ln chmod readlink
help declare
```

If the version is below 5, verify each required feature against that release, especially negative indexing and associative subscripts; skip any unsupported example. If the version is below 4 or a required utility is missing, do not install software simply to complete this exercise. Study the applicable concepts and record the live gate as pending; an approved maintained Bash environment can be used later. Optional `sh` or ShellCheck need not be installed. Record only relevant tool versions, not full environment or private paths.

In the dedicated lab shell only, run the following. `set +e +u` permits controlled negative examples; lesson 38 addresses error handling and unset variables in detail. `umask 077` protects new files from other users under ordinary permission rules. Stop if directory creation or navigation fails, and verify the printed path is the newly created private directory before any subsequent write.

```bash
set +e +u
set +o pipefail
set +f
unset GLOBIGNORE
shopt -u nullglob failglob dotglob nocaseglob nocasematch
export LC_ALL=C
umask 077
lab=$(mktemp -d -- "$HOME/bash-arrays.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Create exactly these synthetic objects in the new root. The filenames exercise spaces, leading hyphens, no-match handling, symbolic-link detection and unreadability. No contents are sensitive; there are no real training datasets.

```bash
mkdir -- input output empty
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\ntwo\n' > 'input/with space.txt'
printf 'dash\n' > input/-note.txt
printf 'do not change\n' > input/sentinel.keep
mkdir -- input/folder.txt
ln -s -- sample.txt input/link.txt
printf 'restricted\n' > input/unreadable.txt
chmod u-r -- input/unreadable.txt
```

The last permission change affects only the new fixture; restore it during cleanup. If `[ -r input/unreadable.txt ]` succeeds (for example due to an unusual filesystem or permissions), mark that negative case unsupported. Do not escalate privileges or modify a different file to force a failure. Check each write and the link before moving on. Keep the directory private throughout.

## 4. Mental model: scalar versus collection

A scalar shell variable stores one string. An indexed array stores separate strings associated with integer indexes; an associative array stores separate strings associated with string keys. Both are one-dimensional Bash variables. Bash is not a statically typed array language: a value such as `12` is normally text unless explicitly used in a numeric context. An array's type describes its indexing, not a requirement that all values be integers.

```text
Scalar:  label = "two words"

Indexed array: items
  index 0  -> "alpha"
  index 1  -> "two words"
  index 2  -> "*"
  index 3  -> ""         (an assigned empty string)

Associative array: labels
  key train -> "ready"
  key test  -> "pending"
```

Think of the indexed collection as labeled slots, not necessarily consecutive memory addresses. An integer index is a logical label. Bash supports holes: indexes 0 and 20 can exist while index 1 does not. You do not need to allocate 21 values first. An associative array is a mapping from names to values; do not depend on its enumeration order. These are conceptual models of the language, not claims about a particular internal memory layout or a complexity guarantee.

The shell retains collection state in its execution environment. When a command is invoked, Bash expands array elements into individual words, and uses those words for the command's argument list. An external program receives arguments, not a Bash array object. This is why the expansion at the invocation boundary matters.

## 5. Indexed arrays: declare, initialize, access and update

### 5.1 Declaration and first assignment

Use `declare -a name` to explicitly designate an indexed array. A compound assignment `name=(value1 value2 ...)` can create one directly in a clean shell. Do not put spaces around `=`. A quoted value containing spaces is one element; a quoted wildcard is literal text. A value can be empty. Subscripts start at zero, whereas script arguments start at `$1` (with `$0` identifying the script or shell).

```bash
(
    declare -a items=('alpha' 'two words' '*')
    printf 'count=%s\n' "${#items[@]}"
    printf '<%s>\n' "${items[@]}"
    printf 'first=%s second=%s\n' "${items[0]}" "${items[1]}"
    printf 'second-length=%s\n' "${#items[1]}"
    items[1]='updated value'
    items+=('')
    printf 'updated=%s count=%s\n' "${items[1]}" "${#items[@]}"
    declare -p items
)
```

Expected lines before `declare -p`:

```text
count=3
<alpha>
<two words>
<*>
first=alpha second=two words
second-length=9
updated=updated value count=4
```

`declare -p items` shows the variable's array attribute and assigned indexes/values in shell representation. Its formatting is version-dependent. Only inspect synthetic variables; do not evaluate printed declarations as code. The second value originally contains three letters, one space and five letters, so its character count is 9. Character count can depend on locale for non-ASCII text. `${#items[@]}` counts elements, not bytes or characters. `items+=('')` appends one empty value, so the element count increases from 3 to 4. Without braces, `$items[1]` expands `$items` and adds literal text `[1]` (which might participate in pathname expansion in an unquoted context). Use braces around an element reference and quote the expansion.

### 5.2 Sparse arrays and deletion

Assign directly to trusted literal indexes. Deleting a slot does not renumber the others. Appending with `+=` to an indexed array uses the next index after its current largest index. A negative reference such as `-1` in supported Bash versions is relative to one beyond the largest index; it is not computed from the element count. Avoid negative-index writes for beginner portability.

```bash
(
    declare -a slots=([0]=zero [3]=three [8]=eight)
    printf 'count=%s\n' "${#slots[@]}"
    printf 'index=%s\n' "${!slots[@]}"
    printf 'hole=%s\n' "${slots[1]-MISSING}"
    printf 'last=%s\n' "${slots[-1]}"
    unset 'slots[3]'
    slots+=('nine')
    for i in "${!slots[@]}"; do
        printf '%s=<%s>\n' "$i" "${slots[i]}"
    done
    unset slots
)
```

Expected:

```text
count=3
index=0
index=3
index=8
hole=MISSING
last=eight
0=<zero>
8=<eight>
9=<nine>
```

`unset 'slots[3]'` is a builtin operation on a shell variable, not a file removal. The quotes prevent the argument's brackets from being interpreted as a glob. `unset slots` removes the whole variable. Notice the 3-element collection contains index 9: its largest index is not 2. Computing `count - 1` would give 2, not 9. A numeric loop from 0 through `count - 1` would miss assigned slots. Iterate actual indexes, or iterate values if indexes are irrelevant. Use the index produced by the array itself, not arbitrary text from a user.

### 5.3 Missing versus assigned empty

`${arr[i]-fallback}` substitutes the fallback only if that element is unset. `${arr[i]:-fallback}` also substitutes it for an assigned empty value. `${arr[i]+present}` provides a presence marker even for an empty value. This reuses parameter expansion from lesson 31. A missing element normally expands to an empty string with nounset off, but that does not mean it exists. An empty array has no assigned elements.

```bash
(
    declare -a labels=([0]='' [2]='ready')
    printf 'zero-presence=%s zero-value=<%s>\n' "${labels[0]+present}" "${labels[0]-fallback}"
    printf 'one-presence=<%s> one-value=%s\n' "${labels[1]+present}" "${labels[1]-fallback}"
    printf 'zero-empty-default=%s\n' "${labels[0]:-fallback}"
    printf 'count=%s\n' "${#labels[@]}"
)
```

Expected `zero-presence=present zero-value=<>`, `one-presence=<> one-value=fallback`, `zero-empty-default=fallback`, `count=2`. The count includes the empty element but excludes the hole. Prefer an explicit presence contract; using `-n` alone cannot distinguish absent from assigned empty. Under nounset, an unguarded unset-element reference may fail. Keep the examples in the admitted default lab shell; do not rely on version-specific empty-array behavior with older Bash strict modes.

## 6. Array expansion: preserve boundaries, not just characters

### 6.1 Four common forms

| Expansion in ordinary command argument position | Effect |
|---|---|
| `"${arr[@]}"` | Expands to one argument per assigned element, preserving spaces, empty strings and literal patterns. |
| `"${arr[*]}"` | Expands to one joined word; the delimiter is the first character of `IFS`, a space if unset, no delimiter if empty. |
| `${arr[@]}` | Unquoted; expansion can undergo word splitting and filename expansion; empty elements can disappear. |
| `${arr[*]}` | Unquoted; not a reliable argument forwarding representation, for similar reasons. |
| `"$arr"` | Refers to element with subscript 0 rather than to the entire collection. |

Use the quoted at-sign expansion as a standalone word. In a larger quoted word such as `"prefix${arr[@]}suffix"`, surrounding text attaches to the first and last expanded elements. That is not transparent forwarding. The rules above describe ordinary argument positions; Bash has other expansion rules in assignment and conditional contexts.

An array with no assigned elements expands to zero arguments with the quoted at-sign form. The quoted asterisk form supplies a single empty string. A single assigned empty element expands to one argument under the quoted at-sign form. A print command with a missing `%s` operand may print an empty field anyway; therefore, do not use visible blank lines as proof of argument count. Inspect the receiver's count.

### 6.2 Guided receiver experiment

Use a local function that prints the actual count followed by each argument. It accepts only synthetic values here. The unquoted example is intentionally wrong but harmless: only a printing function receives the expanded data. Never reuse it for an operation that writes, removes or executes a user-selected target.

```bash
(
    inspect_args() {
        local arg
        printf 'argc=%s\n' "$#"
        for arg in "$@"; do printf '<%s>\n' "$arg"; done
    }
    arr=('two words' '' 'input/*.txt')
    printf 'quoted at:\n'
    inspect_args "${arr[@]}"
    printf 'quoted star:\n'
    inspect_args "${arr[*]}"
    printf 'unquoted at:\n'
    inspect_args ${arr[@]}
    printf 'unquoted star:\n'
    inspect_args ${arr[*]}
    arr=()
    printf 'empty array:\n'
    inspect_args "${arr[@]}"
    inspect_args "${arr[*]}"
    arr=('')
    printf 'one empty value:\n'
    inspect_args "${arr[@]}"
)
```

Expected summary (with the fresh fixture and C locale):

| Receiver call | Count | Argument values |
|---|---:|---|
| Quoted at | 3 | `two words`, empty, `input/*.txt` literally |
| Quoted star | 1 | `two words  input/*.txt` (two spaces before `input`) |
| Unquoted at | 8 | `two`, `words`, `input/-note.txt`, `input/folder.txt`, `input/link.txt`, `input/sample.txt`, `input/unreadable.txt`, `input/with space.txt` |
| Unquoted star | 8 | Same in this controlled experiment; not a general equivalence across all contexts |
| Empty array quoted at | 0 | No values |
| Empty array quoted star | 1 | Empty string |
| One empty value quoted at | 1 | Empty string |

Splitting happens before pathname expansion. Consequently the path with a space generated by the glob is itself still one pathname word, unlike the original unquoted `two words`. A glob does not filter by file type. It includes our directory and symbolic link even though they end in `.txt`. No read is performed by this inspector. Compare actual arguments, not just a joined display.

### 6.3 Joining is not reversible

Two arrays `('a b' 'c')` and `('a' 'b c')` produce identical joined strings under the default separator. No generic space-splitting operation can recover which original argument vector was intended. This is information loss, not a failure of `read`. Use an array or a defined serialization format instead of flattening a list and splitting it later.

```bash
(
    a=('a b' c '')
    IFS=:
    printf 'joined=<%s>\n' "${a[*]}"
    for value in "${a[@]}"; do printf 'separate=<%s>\n' "$value"; done
    IFS=
    printf 'no-delimiter=<%s>\n' "${a[*]}"
)
```

Expected `joined=<a b:c:>`, `separate=<a b>`, `separate=<c>`, `separate=<>`, `no-delimiter=<a bc>`. The trailing delimiter in the first line represents the third empty value, not an accidental extra element. Changes to `IFS` are isolated in this subshell.

## 7. Iteration, copying and collecting values

Use `for value in "${arr[@]}"` when only values matter. Use `for i in "${!arr[@]}"` when each index and its value are required. An indexed array's assigned indexes are enumerated in numeric order in the supported Bash behavior used here; associative iteration order is not an ordering contract. Do not use arithmetic iteration over the element count for sparse arrays. If you need dense indexes, explicitly construct a new array from the values. Copying values this way does not preserve sparse indexes or associative keys.

```bash
(
    declare -a original=([2]='two words' [7]='' [12]='*')
    copy=("${original[@]}")
    for i in "${!copy[@]}"; do printf '%s=<%s>\n' "$i" "${copy[i]}"; done
    copy[0]=changed
    printf 'original=<%s> copy=<%s>\n' "${original[2]}" "${copy[0]}"
)
```

Expected indexes 0, 1, 2 with values `two words`, empty and `*`; final line `original=<two words> copy=<changed>`. This is a copy of strings, not an alias to the original variable. It deliberately changes indexes. To copy an indexed mapping with holes, iterate existing indexes and assign each into a new indexed array using those trusted numeric indexes. Do not reconstruct it by executing the output of `declare -p`.

### 7.1 From positional arguments to arrays

`args=("$@")` copies the current argument list into a dense array. `"${args[@]}"` later forwards that list. You can build a new list without mutating the original positional parameters. A function can accept an array's values by expansion; this passes individual strings, not the variable name or a reference to the array. The receiver cannot know original sparse indexes unless you explicitly communicate them.

```bash
(
    add_prefix() {
        local -a words=("$@")
        local word
        words=('job' "${words[@]}")
        printf 'count=%s\n' "${#words[@]}"
        for word in "${words[@]}"; do printf '<%s>\n' "$word"; done
    }
    source_args=('two words' '' '*')
    add_prefix "${source_args[@]}"
    printf 'caller-count=%s\n' "${#source_args[@]}"
)
```

Expected count 4 and four values `job`, `two words`, empty, `*`; `caller-count=3`. `local -a` sets the indexed-array attribute within the function's dynamic scope (lesson 35); avoid accidentally mutating a same-named caller variable by declaring your own local. For associative locals, use `local -A`. `declare -a` and `declare -A` inside a function normally also declare local variables; avoid `declare -g` unless intentionally designing shared state. A subshell changes its own array state only. Ordinary environment export transmits strings, not a Bash array as an array; do not rely on `export arr` to deliver a collection to another program. Use arguments for small lists or a documented data format for more complex input.

### 7.2 From controlled globs or records

A trusted unquoted glob can populate an array of names, while later expansions remain quoted. `nullglob` is useful for an empty collection. A glob may match directories, links or unreadable files; filters must be explicit. Globbing itself materializes the full match list, so this technique is for bounded private collections, not millions of paths. Do not assume limiting a subsequent loop also limits glob memory consumption.

```bash
(
    shopt -s nullglob
    candidates=(input/*.txt)
    selected=()
    for path in "${candidates[@]}"; do
        if [[ ! -L "$path" && -f "$path" && -r "$path" ]]; then
            selected+=("$path")
        fi
    done
    printf 'candidates=%s selected=%s\n' "${#candidates[@]}" "${#selected[@]}"
    printf 'path=<%s>\n' "${selected[@]}"
    none=(empty/*.txt)
    printf 'empty-match-count=%s\n' "${#none[@]}"
)
```

Expected `candidates=6 selected=3`, paths `input/-note.txt`, `input/sample.txt`, `input/with space.txt`, then `empty-match-count=0`. If your environment can read the restricted fixture, selected count is 4; record the limitation. This demonstration does not read or modify any matched path. The next example demonstrates two intentional input formats. `read -a` splits one record into words using IFS (not a general-purpose parser for quoted fields). `mapfile -t` (also called `readarray`, Bash 4+) loads lines, removing their terminating newline; the final unterminated nonempty line can still be represented. It can hold blank records. Use it only for small trusted text input. These are different contracts.

```bash
(
    IFS=' ' read -r -a words <<< 'red green blue'
    printf 'word-count=%s\n' "${#words[@]}"
    printf 'word=<%s>\n' "${words[@]}"
    printf 'two words\n\nlast' > output/records.txt
    if mapfile -t records < output/records.txt; then
        printf 'record-count=%s\n' "${#records[@]}"
        printf 'record=<%s>\n' "${records[@]}"
    else
        printf 'could not read records\n' >&2
    fi
)
```

Expected word count 3 and words red, green, blue; record count 3 and records `two words`, empty, `last`. The controlled file is new and small; verify it before reuse and remove it in cleanup. The mapfile status check is not a substitute for complete input integrity verification. Do not use `files=($(ls ...))` or `files=($(cat ...))`: command substitution drops trailing newlines, then unquoted expansion splits and globs. An ordinary shell string cannot faithfully carry NUL bytes. For arbitrary filenames or huge input, use the appropriate NUL-delimited or streaming approach taught later in the text/data-processing module; line arrays are not arbitrary pathname encodings.

## 8. Associative arrays — a mapping of string keys to values

An associative array provides named lookup. Declare it with `declare -A` before assignment. A bare `name[key]=value` without the correct declaration is treated as indexed-array assignment in a fresh shell, where the subscript is arithmetic; a text name might be interpreted as another variable. This can silently produce unexpected index 0. Use explicit declarations, fixed keys and clear names. Associative keys may be nonempty strings; empty keys are invalid, while empty values are valid. A repeated key overwrites its earlier value. A key does not automatically become a shell variable.

```bash
(
    declare -A labels=([train]=ready [test]=pending)
    printf 'train=%s test=%s\n' "${labels[train]}" "${labels[test]}"
    labels[test]=ready
    labels[validation]=''
    labels['display name']='demo sample'
    printf 'count=%s\n' "${#labels[@]}"
    printf 'validation-present=%s value=<%s>\n' "${labels[validation]+yes}" "${labels[validation]-missing}"
    printf 'display=%s\n' "${labels['display name']}"
    printf 'unknown=%s\n' "${labels[unknown]-not configured}"
    unset 'labels[validation]'
    printf 'after-unset=%s\n' "${#labels[@]}"
)
```

Expected `train=ready test=pending`, `count=4`, `validation-present=yes value=<>`, `display=demo sample`, `unknown=not configured`, `after-unset=3`. Explicitly quote a literal key containing spaces in these assignments/references, and quote expansions passed to commands. Prefer the explicit `[key]=value` initialization form to avoid relying on newer Bash alternating-key-value compound syntax. Do not attempt to create nested Bash arrays as if the language supported dictionaries of dictionaries. Use a suitable later programming language for structured configurations.

### 8.1 Iterate key/value pairs without assuming order

`${!map[@]}` expands to assigned keys. To read a value by key, use `${map[$key]}` in a supported Bash, with the outer expansion quoted. In this experiment the map has only known, author-defined keys. Do not generalize this pattern to arbitrary untrusted subscripts or special keys such as `@` or `*` in every subscript context. Version-specific expansion behavior matters. If a deterministic order is part of the contract, maintain a separate indexed array of allowed keys and iterate it. This avoids sorting text that might itself contain record delimiters.

```bash
(
    declare -A status=([train]=ready [test]=pending [validation]=skipped)
    for key in "${!status[@]}"; do
        printf 'unordered %s=%s\n' "$key" "${status[$key]}"
    done
    order=(train validation test)
    for key in "${order[@]}"; do
        printf 'ordered %s=%s\n' "$key" "${status[$key]}"
    done
)
```

Expected unordered output consists of exactly the three key/value pairs in an unspecified order. Expected ordered output is `ordered train=ready`, `ordered validation=skipped`, `ordered test=pending`. The separate ordered array expresses a business requirement. Do not zip two independently enumerated associative collections and assume their positions correspond. Do not join keys with spaces and split them when iterating; some valid keys may contain whitespace. Use a fixed-key mapping where feasible.

### 8.2 Choosing a collection type

| Need | Prefer |
|---|---|
| A single command setting | Scalar variable |
| Several ordered command operands | Indexed array |
| Values associated with named environments | Associative array with allowlisted keys |
| Named values in a required order | Associative mapping plus explicit indexed key order |
| Complex nested JSON, large tabular data, untrusted structured input | A dedicated parser or Python later in the curriculum |

An array helps model an in-memory set of strings, but provides no durable persistence, concurrency control, schema validation or database-level guarantees. Updating a Bash map is not the same as updating a configuration file or a remote service. Separate the local representation from the operational effects it might drive.

## 9. Subscripts, data validation and security

Indexed subscripts are arithmetic expressions, not plain string lookups. For example, `items[1+1]` selects index 2. This is convenient for trusted expressions but dangerous if arbitrary user text is placed in an arithmetic expression or subscript: Bash's arithmetic and expansion mechanisms can interpret data beyond a simple decimal number. Values like `08` also encounter base rules in arithmetic contexts. Do not use unvalidated text as an indexed subscript, including in assignments, tests, `unset` or arithmetic operations. Quoting alone does not make an arithmetic expression inert. Associative subscripts have their own expansion and version-dependent hazards; do not use arbitrary keys in indirect evaluation contexts. Never use `eval`, dynamic variable names from untrusted input, or shell source reconstruction to manipulate arrays.

For a tiny allowlisted interface, convert the user-facing identifier to a known literal index before any lookup. For a larger numeric interface, validate decimal syntax and a small length/range before conversion, and explicitly choose decimal arithmetic where applicable. Limit maximum index and count even though Bash supports sparse arrays. Keep numeric expressions in the program, not in user input. The following read-only example intentionally maps only three permitted IDs to numeric slots. It is safer and clearer than trying to accept arbitrary arithmetic.

```bash
(
    declare -a stages=(extract validate publish)
    choose_stage() {
        local index
        if [ "$#" -ne 1 ]; then printf 'one stage id required\n' >&2; return 2; fi
        case "$1" in
            0) index=0 ;;
            1) index=1 ;;
            2) index=2 ;;
            *) printf 'invalid stage id\n' >&2; return 2 ;;
        esac
        printf 'stage=%s\n' "${stages[index]}"
    }
    choose_stage 1
    choose_stage '1+1'
    printf 'invalid-status=%s\n' "$?"
)
```

Expected `stage=validate`, diagnostic `invalid stage id`, `invalid-status=2`. The text `1+1` is rejected rather than interpreted. This helper sees a known synthetic array in its surrounding scope; in a larger program avoid hidden mutable dependencies. Allowlisting is stronger than merely checking that an input is nonempty. `case` matching is case-sensitive in this clean shell; `nocasematch` changes matching behavior, so the integrated script configures that assumption explicitly.

Quoting prevents shell splitting and globbing in ordinary word expansion, not option injection, executable selection, path escape, symlink races or application-specific parsing. A value beginning with `-` can still be an option to the receiving command. Use `--` if the target supports it, plus authorization, known command names and bounded values. A literal string containing shell syntax does not become a command merely because it appears as an array element in a quoted argument expansion. Passing the string to `bash -c` or `eval` would instead create an interpretation boundary; do not do that. Avoid logging sensitive array contents, `declare -p` dumps, process arguments or debug traces. Store no API keys or passwords in these examples.

## 10. Construct a reliable argument vector

Recall the mental model from lesson 31: a process receives separate strings. Suppose a known tool should get a numeric option and a filename with a space. A single scalar containing `-n 1 input/with space.txt` cannot express the boundary reliably. Quoting the scalar passes one argument; unquoting it splits the pathname. Embedding quote characters inside the scalar does not create shell syntax during ordinary expansion. Instead, keep one array element per argument.

```text
Bash command array (each box is one string)

[head] [-n] [1] [--] [input/with space.txt]
          |         |             |
      option name  end of       single path
      and value    options      operand

             quoted array expansion
                         |
              command lookup + execution
                         |
             stdout, stderr, exit status
```

Use an array when the number of options is conditional. The executable can be fixed outside the array; this makes the trust boundary especially clear. The following examples read only the known fixture. GNU `head` supports `-n` and `--`. The destination is stdout; nothing writes to the source. A single-file preview uses one operand; for many operands `head` can print headers, so the integrated CLI invokes each file separately rather than promising a misleading multi-file output format.

```bash
(
    opts=(-n 1)
    path='input/with space.txt'
    command head "${opts[@]}" -- "$path"
    rc=$?
    printf 'status=%s\n' "$rc"
    opts=(-n 2)
    command head "${opts[@]}" -- "$path"
)
```

Expected `one`, `status=0`, then `one` and `two`. `command head` uses command lookup without calling a function named `head`; the admitted trusted PATH still matters. Do not treat `command` as a sandbox. `opts` contains the option name and value separately. `"${opts[@]}"` expands to two words; `"${opts[*]}"` expands to one word (`-n 1`) and would not be the same interface.

A complete command vector can also include a fixed command name as element zero. Only build it with known executables and reviewed options.

```bash
(
    cmd=(head -n 1 -- 'input/with space.txt')
    command "${cmd[@]}"
    printf 'vector-status=%s\n' "$?"
)
```

Expected `one` and `vector-status=0`. The first expanded word selects the fixed `head` command; the remaining words are arguments. The `command` builtin and trusted PATH are still required in this example. Never let the user supply the executable. Do not execute an empty command array as a success check; with no command word there may be nothing to run. Keep the command fixed and verify required operands separately. A harmless inspection demonstrates optional arguments without executing any user-provided code:

```bash
(
    show_args() {
        local x
        printf 'argc=%s\n' "$#"
        for x in "$@"; do printf '<%s>\n' "$x"; done
    }
    options=()
    show_args "${options[@]}" 'two words'
    options+=('--label' '')
    show_args "${options[@]}" 'two words' '*'
)
```

Expected first count 1 with `two words`; second count 4 with `--label`, empty, `two words`, `*`. Distinguish omitting an optional argument from supplying an empty argument as its value. The `--label` token here belongs to a hypothetical receiving interface; it is only printed, not passed to `head`. A generic tool's option names and meanings are specific to that tool. Arrays do not validate them.

## 11. Guided integration — configuration-driven dataset preview

### 11.1 Problem and contract

Build a read-only preview command for small synthetic datasets. The caller supplies a mode (`train` or `test`) and one to three permitted filenames. The mode selects a fixed line count: two for `train`, one for `test`. An associative array stores this mapping; an indexed array stores validated operand paths; an indexed array of option words represents the `head` invocation. Functions handle validation and execution; each operates on a small, explicit interface. The command never trains a model, changes a dataset or launches arbitrary workloads. It demonstrates the same interface discipline needed later in data and ML engineering.

| Interface | Contract |
|---|---|
| Invocation | `bash output/preview.sh MODE NAME [NAME ...]` from the admitted lab root |
| Help | Exactly `-h` or `--help`; stdout and status 0, no reads of fixture data |
| Allowed modes | `train`, `test`, case-sensitive |
| Allowed operands | `sample.txt`, `with space.txt`, `-note.txt`; exact spelling, no slashes |
| Count | 1–3 filenames; repeated names permitted and processed in order |
| Successful output | First N lines from each input, concatenated in operand order, no added headings |
| Invalid usage | Status 2, diagnostic on stderr, no preview output |
| Invalid file state | Status 1, diagnostic on stderr, no preview output |
| Reader failure | Preserve the first actual nonzero reader status, stop; earlier output may already exist |
| Side effects | No source modification or generated files by the CLI itself |

`head -n 2` on a one-line file succeeds and prints only that line. That is intentional. The script uses a two-phase design: validate all paths first, then process them. This prevents a later known-invalid operand from allowing earlier preview output. It cannot prevent files from changing between validation and reading. The approved lab must remain private, stable, and single-user. It is not a race-free implementation for adversarial data or an authorization mechanism for production. Check that `input` is a real directory and not a symlink; reject links and unreadable/non-regular files. Path selection is restricted by exact basename allowlist, not just by quoting or a prefix. `command head` resolves only through an admitted trusted PATH. The command contract assumes a clean Bash invocation, not a hostile environment or startup script. Failure after reading begins may leave a partial result; a caller must check status before treating stdout as complete.

### 11.2 Implement the script

Review the entire heredoc first. It creates a new script at an explicitly named path in the private fixture; it does not run the script yet. The quoted delimiter keeps the source text literal during creation. No executable permission change is required because we explicitly use Bash. Do not source the script: its `exit` would exit the current shell. The root working-directory assumption is part of the CLI interface, not a claim that its filename resolves the dataset location.

```bash
cat > output/preview.sh <<'SCRIPT'
#!/usr/bin/env bash
# Launch only from the admitted, private lesson root.
# A small read-only preview, not a production filesystem security boundary.
export LC_ALL=C
shopt -u nocasematch

usage() {
    printf 'usage: preview.sh {train|test} NAME [NAME ...]\n'
}

main() {
    local mode key lines name path rc
    local -a paths=() opts=()
    local -A line_counts=([train]=2 [test]=1)

    if [ "$#" -eq 1 ]; then
        case "$1" in
            -h|--help) usage; return 0 ;;
        esac
    fi
    if [ "$#" -lt 2 ] || [ "$#" -gt 4 ]; then
        printf 'expected a mode and 1-3 filenames\n' >&2
        return 2
    fi

    mode=$1
    shift
    case "$mode" in
        train) key=train ;;
        test) key=test ;;
        *) printf 'unsupported mode\n' >&2; return 2 ;;
    esac
    lines=${line_counts[$key]}
    opts=(-n "$lines")

    # Validate names first, so malformed requests have no preview output.
    for name in "$@"; do
        case "$name" in
            sample.txt|'with space.txt'|-note.txt)
                paths+=("input/$name") ;;
            *) printf 'unsupported filename\n' >&2; return 2 ;;
        esac
    done

    if [ -L input ] || [ ! -d input ]; then
        printf 'input directory unavailable or linked\n' >&2
        return 1
    fi
    for path in "${paths[@]}"; do
        if [ -L "$path" ] || [ ! -f "$path" ] || [ ! -r "$path" ]; then
            printf 'fixture unavailable\n' >&2
            return 1
        fi
    done

    for path in "${paths[@]}"; do
        if command head "${opts[@]}" -- "$path"; then
            :
        else
            rc=$?
            printf 'preview reader failed (status=%s)\n' "$rc" >&2
            return "$rc"
        fi
    done
    return 0
}

main "$@"
exit "$?"
SCRIPT
bash -n output/preview.sh
```

`bash -n` checks syntax, not functional correctness. A success status does not prove correct output, safety or absence of side effects. Here `main` uses local array variables instead of relying on implicit global state. The mapping `line_counts` is declared associative; the key is a literal produced by a fixed `case`, not arbitrary input. `paths` grows only after validation; at most three elements are appended. `opts=(-n "$lines")` keeps the flag and the configured number distinct. Each preview receives precisely four arguments after the command name: `-n`, the number, `--`, the path. No evaluation of concatenated shell code is needed. `if command head ...; then ... else rc=$?` preserves the actual status immediately in the failure branch. Avoid `if ! command head ...; then rc=$?`, which would capture the negated status. Status 1 or 2 has the declared validation meaning for this program before reading begins; actual reader failures retain their own status, which may overlap those numbers. Diagnostics help distinguish failure stages.

### 11.3 Guided success and failure tests

Predict the full stdout and status before each invocation. The following calls are independent. All are run from the lab root. `printf 'rc=%s\n' "$?"` follows the relevant command immediately. No user-supplied code or production data is involved.

```bash
bash output/preview.sh train sample.txt 'with space.txt' -note.txt
printf 'rc=%s\n' "$?"
bash output/preview.sh test 'with space.txt' sample.txt
printf 'rc=%s\n' "$?"
bash output/preview.sh test sample.txt sample.txt
printf 'rc=%s\n' "$?"
bash output/preview.sh --help
printf 'rc=%s\n' "$?"
```

Expected first call prints `alpha`, `beta`, `one`, `two`, `dash`, each on its own line, then `rc=0`. Second prints `one`, `alpha`, then `rc=0`. Third prints `alpha` twice, then `rc=0`. The help call prints the usage line and `rc=0`. Observe that filenames were received in the caller's order. The map does not decide order; the operand array does.

```bash
bash output/preview.sh
printf 'rc=%s\n' "$?"
bash output/preview.sh train
printf 'rc=%s\n' "$?"
bash output/preview.sh TRAIN sample.txt
printf 'rc=%s\n' "$?"
bash output/preview.sh train sample.txt ''
printf 'rc=%s\n' "$?"
bash output/preview.sh test '../sample.txt'
printf 'rc=%s\n' "$?"
bash output/preview.sh test '*'
printf 'rc=%s\n' "$?"
bash output/preview.sh test link.txt
printf 'rc=%s\n' "$?"
bash output/preview.sh test sample.txt sample.txt sample.txt sample.txt
printf 'rc=%s\n' "$?"
```

Each command is expected to produce no preview stdout, a short diagnostic on stderr, and status 2. The printed `rc=2` is emitted by the testing shell after each invocation, not by the CLI. The invalid filename with an empty argument after a valid filename proves that the first phase rejects the full request before any output. Literal wildcard and leading hyphen have different treatment: the wildcard is not an accepted basename; `-note.txt` is explicitly accepted and is safely passed as `input/-note.txt` after `--`. A link named `link.txt` is rejected by the name allowlist even before filesystem predicates; to test the second phase, use the permitted-name fault below. Do not confuse these distinct test paths.

### 11.4 Controlled file-state failure and restoration

The next experiment temporarily changes readability of the exact known, owned `input/sample.txt` fixture, not of a real dataset. Confirm the lab location, the file is regular and not linked, and that it is currently readable. Do not proceed if these conditions fail. Use a normal user and restore owner read permission immediately after the test; if permission changes are unsupported, mark this test pending. The sentinel and all content remain intact. This demonstrates an operational validation failure, not usage failure.

```bash
chmod u-r -- input/sample.txt && {
    bash output/preview.sh test -note.txt sample.txt
    rc=$?
    chmod u+r -- input/sample.txt
    printf 'rc=%s\n' "$rc"
}
```

Expected in the admitted normal-user Linux environment: diagnostic `fixture unavailable`, no preview data even though the first operand is valid, and `rc=1`. Check that read permission was restored. If the test is interrupted before restoration, first verify the same owned fixture in the admitted lab and restore its owner-read bit with `chmod u+r -- input/sample.txt`. If restoration fails, stop and recover the fixture before continuing. If the script instead succeeds due to a filesystem permission limitation, the result does not validate this failure case. Never remove additional permissions from real files or rerun as root.

### 11.5 Verify exact output and original state

For repeatable engineering checks, compare actual bytes to a known expectation; compare exit status as well as content. Use fresh outputs inside `output/`. `cmp` returns 0 for identical content, 1 for differing content and a higher status on error in GNU Diffutils. A blank terminal display alone is not sufficient verification. The following creates only small synthetic verification files. Verify each expected file was created before comparing. `cmp` operates on the files you explicitly name; it does not follow a path selected by external input.

```bash
printf 'alpha\nbeta\none\ntwo\ndash\n' > output/expected.txt
bash output/preview.sh train sample.txt 'with space.txt' -note.txt > output/actual.txt 2> output/diagnostic.txt
rc=$?
printf 'cli-status=%s\n' "$rc"
cmp -- output/expected.txt output/actual.txt
printf 'compare-status=%s\n' "$?"
[ ! -s output/diagnostic.txt ]
printf 'empty-stderr-status=%s\n' "$?"
printf 'alpha\nbeta\ngamma\n' > output/source-expected.txt
cmp -- output/source-expected.txt input/sample.txt
printf 'source-status=%s\n' "$?"
printf 'do not change\n' > output/sentinel-expected.txt
cmp -- output/sentinel-expected.txt input/sentinel.keep
printf 'sentinel-status=%s\n' "$?"
```

All five reported statuses should be 0. Independently check the remaining readable inputs, the link target and the original directories. These checks create two additional tiny expected files under `output/`, using only fixed synthetic strings. They reuse lesson 17 redirection rather than introducing a new expansion mechanism.

```bash
printf 'dash\n' > output/dash-expected.txt
cmp -- input/-note.txt output/dash-expected.txt
printf 'dash-status=%s\n' "$?"
printf 'one\ntwo\n' > output/space-expected.txt
cmp -- 'input/with space.txt' output/space-expected.txt
printf 'space-status=%s\n' "$?"
[ -L input/link.txt ] && [ "$(readlink -- input/link.txt)" = sample.txt ]
printf 'link-status=%s\n' "$?"
[ -d input/folder.txt ] && [ -d empty ] && [ -r input/sample.txt ]
printf 'fixture-status=%s\n' "$?"
```

Expect all four statuses to be 0. Record actual results. A result is not verified by merely matching a success message: it must match the intended byte stream, status, and source state. If any step fails, do not claim success. Inspect the first difference, check the mode lookup and argument array, then rerun only on a fresh authorized fixture if writes would otherwise overwrite evidence.

## 12. Compatibility, limitations and engineering trade-offs

Bash's indexed arrays are longstanding Bash extensions; associative arrays require Bash 4 or later. Check `bash --version`, `$BASH_VERSION` and the relevant local manual before using a particular feature. `BASH_VERSINFO` is a Bash-provided indexed array describing version components; do not modify it. Negative index support, strict-mode handling of empty arrays, associative subscript expansion and certain compound assignment forms vary across releases. The examples prefer Bash 5.x and explicitly use `[key]=value` in mappings. Test the actual deployed Bash minor version rather than assuming identical behavior based on a distribution's name. In a clean shell, inspect a named synthetic array with `declare -p name`; use `help declare`, `help read`, `help mapfile`, `help unset`, and `man bash` (Arrays, Shell Parameter Expansion and Shell Arithmetic). If manuals are missing, use the official Bash reference for the installed release. This is functional documentation guidance.

```bash
printf 'major=%s minor=%s\n' "${BASH_VERSINFO[0]}" "${BASH_VERSINFO[1]}"
help mapfile
```

The version values depend on your machine; help output is not a test of every feature. A Bash script with arrays must use Bash, not `sh script.sh` merely because both are shells. POSIX sh does not have Bash's array syntax. A POSIX-oriented wrapper can use positional parameters for a simple ordered list, not a direct general equivalent of associative arrays. The optional example below runs an ordinary portable subset without arrays. Run only if `command -v sh` succeeds.

```bash
sh -c 'set -- "two words" "" "*"; printf "count=%s\n" "$#"; for x in "$@"; do printf "<%s>\n" "$x"; done'
```

Expected count 3, values `two words`, empty and `*`. This demonstrates one portable alternative; a pass on one installed sh does not establish conformance on all POSIX shells. The portable-language decision is covered in lesson 42.

| Environment | Consideration |
|---|---|
| Native Linux or VM | Distribution packaging determines Bash version and tool availability. Check executable and local manual. |
| WSL 2 | Use Bash in Linux home; Windows shell syntax and host-mounted file semantics differ. Do not assume permission tests behave identically on host shares. |
| Minimal container | May have BusyBox `sh`, not Bash; commands may differ. Use an authorized Bash-equipped non-root lab or mark practical checks pending. |
| macOS or other Unix | The installed Bash may be older; default interactive shell may not be Bash. GNU utility options and filesystem behavior may differ. Do not assume compatibility with the Linux fixture. |
| CI / automation | Pin or declare interpreter expectations, verify PATH, avoid relying on interactive startup settings; test command vectors with whitespace and empty values. |

For small collections Bash arrays make intent clear and avoid reparsing strings. For huge collections memory usage, glob expansion and OS argument/environment-size limits become material; large arrays can exceed an executable's accepted argument budget. No fixed universal maximum safe batch size exists. Keep this lesson's fixtures small and use streaming or purpose-built tools for larger inputs. Arrays do not automatically parallelize work or improve compute speed. A named map improves readability for a few settings but is not a substitute for a schema, a secrets manager or reliable persistent configuration. Prefer simpler scalars or positional parameters when no collection is needed. Use a dedicated programming language for nested structures, complex parsing, general-purpose algorithms, robust data types and more sophisticated testing. Do not introduce those topics prematurely.

## 13. Troubleshooting reference

| Symptom | Likely cause | Safe diagnosis and remedy |
|---|---|---|
| `syntax error near unexpected token '('` | Wrong shell or malformed array assignment | Check interpreter and syntax; run reviewed file with Bash; no `sh` for Bash array syntax. |
| `declare: -A: invalid option` | Older Bash or incompatible shell | Check Bash version; use authorized Bash 4+ or documented alternative; do not install unapproved packages. |
| Only first element is shown | Expanded `$arr` instead of the collection | Use standalone `"${arr[@]}"`; verify receiver's count. |
| Filename with spaces becomes multiple arguments | Unquoted expansion or flattened string | Preserve one array element per argument; compare exact receiver data. |
| Literal `*` becomes filenames | Unquoted expansion | Quote data, leave only intended trusted globs unquoted. |
| Empty item disappears | Unquoted expansion or mistaken presence test | Check count and `${arr[i]+marker}` with a known index. |
| Sparse elements skipped | Loop over `0..count-1` | Iterate `"${!arr[@]}"`, or values directly. |
| Map output order changes | Assumed associative enumeration order | Iterate an explicit trusted key order; compare sets otherwise. |
| Key lookup returns surprising index | Missing `declare -A`, or arithmetic subscript interpretation | Inspect `declare -p` of named fixture; validate key/index before evaluation. |
| Empty key raises error | Associative keys cannot be empty | Reject invalid identifier before lookup. |
| Array disappeared after function call | Local scope ended or subshell state changed | Review invocation context; communicate values through a defined interface. |
| `head` reports invalid option | Flag and value joined, or user value parsed as an option | Inspect actual arguments; use separate flag/value and documented `--`; validate the operand. |
| Script succeeds but output incomplete | Earlier failure masked or missing validation | Capture actual status at the failure site; verify output bytes and source state. |

Use the smallest synthetic reproduction. Do not start by changing permissions, installing tools or escalating privileges. Check `declare -p` only for the relevant synthetic variable; print data with a fixed format. A Bash-specific `%q` display can help visualize boundaries, but it is diagnostic, not a request to run the resulting text. For example `printf '%q\n' 'two words' '*' ''` produces shell-escaped representations; exact formatting may vary by version. Avoid dumping entire arrays that may hold sensitive data in real systems. ShellCheck may later flag unquoted array expansions; static analysis is supplementary, not evidence of complete runtime correctness.

## 14. Industry applications

| Area | Example and reasoning |
|---|---|
| Software/backend engineering | Compose a stable test runner's options and test-file paths without flattening argument boundaries. |
| Data engineering | Preview a small allowlisted dataset batch; preserve filenames and order; defer large-scale processing to appropriate engines. |
| DevOps/platform/SRE | Construct deployment or diagnostic tool arguments from reviewed options and known environment mappings; avoid arbitrary executable or target selection. |
| ML/MLOps | Represent a small list of experiment inputs and known configuration choices; verify outputs/status before recording success. |
| Generative AI and AI infrastructure | Supply approved model-test labels and local fixture paths to a known test tool; never interpret arbitrary model-generated text as shell code. |
| Solution engineering | Package reproducible demonstrations with explicit CLI contracts and sanitized evidence rather than ad hoc commands. |

In each case the lesson's mechanism is local shell automation. It does not implement durable orchestration, a deployment controller, distributed scheduling, model training or production configuration governance. An array improves how data crosses a command interface; it does not replace authorization, tests, resource budgeting or recovery. Reuse these techniques when later modules introduce those larger responsibilities.

## 15. Independent practice — attempt without a complete solution

Complete these in a new authorized private fixture after the guided sequence. Do not change the supplied reference script as your only test. Keep expected and actual evidence separate. No complete implementation solutions are provided.

1. **Sparse inventory.** Create an indexed array with indexes 0, 4 and 11, including one assigned empty value. Predict count, keys, highest index, `-1` on your supported Bash, and the result after removing index 4 and appending a new value. Verify keys and values separately. Explain why a dense loop is incorrect.
2. **Receiver challenge.** Write a small argument inspector. Compare no arguments, one empty argument, two spaces in one argument, a literal wildcard and a leading hyphen. Prove exact argument counts and boundaries using both `"${a[@]}"` and `"${a[*]}"`. Use only a harmless receiver for any intentionally unquoted demonstration.
3. **Configuration map.** Store three fixed dataset labels with an explicitly empty value for one label. Create an independent key order. Add a helper that accepts only fixed known labels and reports absent input separately from assigned empty values. Reject arbitrary key text before lookup. Record expected status for each case.
4. **Option-vector builder.** Design a read-only wrapper around a known local text utility. Add an optional reviewed flag and value, preserve filenames containing spaces, and include an end-of-options delimiter if supported. Use a fixed executable and known target scope. Show the actual argument vector without executing untrusted strings. Test omitted versus explicitly empty option values.
5. **Batch preview extension.** Independently design a small alternative to the guided script with at most three operands, two fixed modes, no writes to inputs, explicit errors and a documented partial-output policy. Test valid, missing, extra, empty, duplicate, whitespace and invalid values. Test an authorized allowed-name missing or linked fixture using a new private lab and restore it. A nonzero status and a preserved sentinel are mandatory evidence. Do not use unbounded globs or adversarial filesystem races as exercises.
6. **Debugging and reasoning.** Explain why an associative array must be declared before assigning text keys, why joined strings are not reversible, and why quotes alone do not sanitize an arithmetic index. Repair a paper-only design that stores a command as a scalar and evaluates it. Do not execute its unsafe version.

Graduated hints: first write the receiver contract; distinguish the collection's index/key from its value; decide whether count refers to assigned slots or index range; convert user identifiers into allowed literal values; then verify stdout, stderr and status separately. If you cannot explain a result, isolate the expansion before changing the implementation. Ask for a review of your attempted solution rather than requesting a full answer immediately.

## 16. Knowledge checks and mastery gate

Before running independent tasks, predict and explain these conceptual situations:

- An indexed array has elements at indexes 2 and 5. What does the element count measure? Why is it not the last index?
- What is the difference between a missing element and an assigned empty string? Which parameter expansion can preserve that distinction?
- How does quoting the at-sign array expansion differ from quoting the asterisk form? What does each forward for an empty array?
- Why must a literal filename containing spaces remain one argument, and why is quoting not sufficient to stop option injection?
- Why does a fresh Bash array not appear automatically as a collection in an external child's environment?
- How does a local array within a directly invoked function differ from a global array changed inside a subshell?
- Why is a known-key order separate from associative enumeration order? How can two correct map outputs differ in order?
- Why must numeric and string subscripts be validated before use? Why is a fixed `case` mapping appropriate for three identifiers?
- Why can a failed reader leave earlier preview output even when every operand was validated?
- When is a positional-parameter list sufficient, and when should you move to a more appropriate programming language?

Record each as a short explanation with a minimal example. The following mastery checklist is a proposed lesson-level gate, not a new module-wide threshold. Passing requires independent evidence, not just reading the file or completing guided copies.

| Capability | Evidence required |
|---|---|
| Indexed array semantics | Correct sparse/empty/count predictions and actual keys/values. |
| Associative mapping | Correct fixed-key lookups, missing/empty distinction and explicit deterministic order. |
| Argument safety | Receiver-side proof of preserved whitespace, empty values, literal wildcard and leading hyphen. |
| Local-state reasoning | Explain direct call, local array and subshell outcomes. |
| Reliable CLI | Independent bounded implementation with documented inputs, outputs, statuses, success and negative cases. |
| Practical safety | No unauthorized reads/writes; fixture-only path changes; source and sentinel preserved; no arbitrary evaluation or dynamic executable choice. |
| Compatibility | Record actual Bash version; explain Bash vs sh; unsupported live checks marked pending. |
| Evidence | Expected vs observed bytes, immediate status, diagnostics, state checks and limitations recorded. |

If any mandatory behavior or safety check fails, mark the capability pending, revise the matching section and repeat with a different synthetic input. Never compensate for unsafe behavior with high scores elsewhere. A completed lesson is not the same thing as demonstrated learner mastery. Record your actual results in the module's existing learning-notes/mastery workflow; do not change the original curriculum tree. Use the appropriate stage overview progress gate before advancing.

## 17. Evidence, cleanup and handoff

A useful evidence record contains the lesson number, actual shell and tool versions, admitted environment type, test identifier, input class (synthetic), expected and observed stdout/stderr/status, whether sources were preserved, recovery steps and open limitations. Keep private usernames, absolute paths, histories, credentials and unrelated environment variables out of shared evidence. Label outputs as observed only after execution; documentation-only cases remain pending. Keep independent evidence distinct from guided examples.

Cleanup is a state-changing operation, even for a private lab. Before executing the final block, confirm `pwd -P` is the exact newly created directory represented by `lab`, that all names below are only your own synthetic artifacts, that no jobs are running in the fixture, and that any needed sanitized evidence is retained elsewhere. If anything is unfamiliar, stop and inspect manually. Restore the unreadable file's owner-read permission; remove only explicitly named artifacts. No recursive deletion, wildcard deletion or removal of a parent directory. Do not reuse this cleanup against your independent workspace or any production directory. If a removal fails, inspect that exact path; an unexpected nonempty directory is a reason to stop, not to force cleanup. The conditional chain prevents later cleanup steps if an earlier one fails.

```bash
if [ -n "${lab-}" ] && [ "$(pwd -P)" = "$lab" ] && [ -d "$lab" ] && [ ! -L "$lab" ]; then
    chmod u+r -- input/unreadable.txt input/sample.txt &&
    rm -- output/preview.sh output/records.txt output/expected.txt output/actual.txt output/diagnostic.txt output/source-expected.txt output/sentinel-expected.txt output/dash-expected.txt output/space-expected.txt &&
    rm -- input/link.txt input/sample.txt 'input/with space.txt' input/-note.txt input/sentinel.keep input/unreadable.txt &&
    rmdir -- input/folder.txt input output empty &&
    cd -- "$HOME" &&
    rmdir -- "$lab" &&
    printf 'guided fixture removed\n'
else
    printf 'cleanup refused: verify the admitted fixture\n' >&2
fi
```

Expected `guided fixture removed` only after every command in the chain succeeds. The final `rmdir` accepts an empty directory, not a recursive tree. If you skipped part of the guided sequence, some named outputs may not exist; do not run this exact cleanup blindly. Inspect your actual synthetic manifest and remove only the entries you created. If using a disposable VM snapshot, reverting that approved snapshot is another recovery option, provided no unrelated work would be lost. End the dedicated lab shell when finished.

Next: [37 — Bash `getopts` and script help](37-bash-getopts-and-script-help.md). Reuse positional arguments, `case`, local variables and array-based argument forwarding rather than learning option parsing twice. [Lab 06](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) integrates this subcategory's scripting capabilities; the [interactive dataset organizer](../Projects/02-interactive-dataset-file-organizer-with-safe-bash.md) and [reliable job runner](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) later reuse safe collections and argument vectors. Strict-mode behavior, cleanup traps, static analysis and deeper security belong to SC08. Advance only after checking your actual learning outcomes, independently of curriculum-file generation status.
