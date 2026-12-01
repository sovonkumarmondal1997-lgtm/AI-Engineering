# 10 — CSV, JSON, YAML and Plain-Text Format Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `10-Filesystems-Files-and-Data-Formats/`  
**Lesson:** 10 — CSV, JSON, YAML and Plain-Text Format Awareness

## 1. Introduction and purpose

Imagine an application receives a file called `records.csv`. The file opens in a text editor, but the application incorrectly counts four fields in a record that should contain three. Another application reads a JSON summary saying the total is seven, although the source records add up to eight. Both failures can occur without a damaged disk or a failed file read.

A **data format** is an agreement about how stored information is represented. A **character encoding** is an agreement about how text is represented by bytes. A format adds rules for interpreting the decoded text as records, fields, values, relationships or configuration. A file extension is a hint about the intended format, not proof of any of these properties.

Engineers must answer several separate questions: Can I read the bytes? Can I decode them? Can I parse the format? Does the parsed structure satisfy the intended contract? Are the values correct for this particular dataset? Are the bytes identical to a trusted baseline? These questions are not interchangeable.

This lesson develops manual reasoning about four common text-based formats: plain text, comma-separated values (CSV), JavaScript Object Notation (JSON), and YAML (YAML Ain't Markup Language). It is preparation for software, data, platform and AI engineering, not a programming or parser implementation lesson.

## 2. Prerequisites, learning objectives and study method

### 2.1 Prerequisites

| Earlier material | Recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Bits, bytes, ASCII, Unicode, UTF-8 and hexadecimal. |
| [Lesson 03](03-file-names-extensions-hidden-files-and-case-sensitivity.md) | An extension or signature is not a complete format validation. |
| [Lesson 09](09-text-versus-binary-files-and-line-endings.md) | UTF-8, LF, CRLF, BOM, exact logical bytes and decoding. |
| [Lesson 07](07-file-descriptors-handles-and-open-read-write-close.md) | Read-only access and the risk of truncation. |
| [Lesson 08](08-file-permissions-ownership-and-access-control.md) | Authorized access, least privilege and safe inspection. |
| Basic arithmetic and logic | Count items, add nonnegative integers, distinguish true and false. |

**Entry diagnostic (closed notes):** (1) What is a byte? (2) What is UTF-8? (3) Give hexadecimal LF and CRLF. (4) Does `.json` prove valid JSON? (5) Calculate 3 + 5. (6) Is the written word `true` necessarily a Boolean value in every context?

**Key:** 1. Eight bits. 2. A Unicode character encoding representing scalar values using one to four bytes. 3. `0A` and `0D 0A`. 4. No. 5. 8. 6. No; the format, quoting and parser rules determine interpretation. Correct all six before proceeding; this is a supplementary recall check.

### 2.2 Learning objectives

After this lesson, independently:

- Explain plain text and compare flat tabular data with structured hierarchical data.
- Interpret CSV records, fields, delimiters, headers, quotes and escaped quotes, including a quoted comma and a quoted newline.
- Interpret JSON objects, arrays, strings, numbers, Boolean values and null; recognize invalid grammar and non-interoperable duplicate names.
- Interpret YAML mappings, sequences, scalars, spaces, comments, quoted values and version/schema differences at awareness depth.
- Distinguish inspection, decoding, syntax, structural validation, semantic cross-file checks and byte-integrity verification.
- Apply the module's restricted profile to Cases G and I, calculate row counts and totals, and classify all ten mandatory examples.
- Complete an evidence matrix and explain risks from spreadsheet interpretation, unsafe YAML loading and unbounded parsing without running unsafe examples.

### 2.3 Study method and notation

Read → draw → predict → manually parse → calculate → verify → explain → record errors → independently retest. Use the 0/1/2 mastery scale (0 = incorrect/unable; 1 = partial/assisted; 2 = independent and correct). Use [learning-notes.md](learning-notes.md) for your explanations and evidence.

M (depth) = independently master; A (depth) = explain at awareness level; D (depth) = defer implementation. Evidence labels are S = supplied synthetic information, C = calculated expectation, D = documented fact, O = actual learner observation, I = inference, U = unknown. In a case name, G = guided, I = independent, P = project, M = final mastery. These case names are not evidence or depth labels.

B = byte; b = bit; KiB = 1024 B. LF = line feed, CR = carriage return, CRLF = CR followed by LF, BOM = byte order mark. In examples `\n` and `\r` in inline code denote LF and CR when explicitly describing byte sequences. They are not literal newline bytes in Markdown. Code fences show readable examples, not authoritative stored line endings. All calculations use logical file length, not allocated storage.

## 3. Foundational model: from bytes to meaning

A text file can be a sequence of readable characters without an agreed structure. For software to interpret a particular field, it must know where the field begins and ends and what it means. A *parser* turns a format representation into structured values; *serialization* means expressing structured information in a storable or transferable representation. Deserialization reconstructs values from that representation. These definitions are conceptual; implementing either is deferred.

A *schema* describes expected structure and often types or constraints. A *semantic rule* checks meaning relevant to the application, such as a summary total matching source data. A *dialect* is a variant of a format's conventions, for example a particular CSV delimiter and quoting rule. A *profile* narrows allowed representations and values to an explicit contract. The FS10 profile is deliberately narrower than general CSV, JSON and YAML.

```text
Known regular file: exact stored bytes
    |
    | decode using declared encoding
    v
Decoded text (characters)
    |
    | parser applies the declared grammar/dialect
    v
Structured values (or a syntax error)
    |
    | check shape, field names, types, required values
    v
Structure/profile result
    |
    | compare domain rules and related files
    v
Semantic result

Separate evidence branch:
Exact stored bytes -> logical length + SHA-256 -> trusted reference comparison
```

The arrows describe a teaching workflow, not a universal parser implementation. A validation implementation may combine steps. A parser reporting success does not establish application correctness, security, provenance or exact byte identity. If a required check fails, stop acceptance and preserve the original. Do not silently substitute a value or change the baseline.

| Layer | Question | Example failure |
|---|---|---|
| Access | Can the authorized process obtain the file? | Path missing or permission denied. |
| Encoding | Can the declared decoder interpret the bytes? | Invalid UTF-8 sequence. |
| Syntax | Does text obey format grammar? | JSON trailing comma. |
| Structure/profile | Are required fields, types, counts and restrictions satisfied? | Four CSV fields when exactly three required. |
| Semantics | Are values correct in context? | JSON total 7 when CSV sum is 8. |
| Integrity | Does exact content match a trusted reference? | Reformatting produces different bytes. |

An error at an earlier stage may prevent later checks. Mark those later checks not assessed, not successful. Integrity is separate: it may be checked before parsing in a real workflow. A matching hash does not establish authenticity unless the reference is trustworthy and appropriate authenticity controls are present. Full integrity mechanisms are studied in [Lesson 15](15-checksums-integrity-backups-and-restore-verification.md).

## 4. Plain text

Plain text expresses information as encoded characters without requiring a universal record layout. A note such as `item A, count 3` is understandable to a person, but software must be told how to identify the item and count. A log may adopt a precise timestamp and separator convention; that convention is an application contract, not a property of every plain-text file.

Plain text is often suitable for documentation, simple logs, notes and human-readable instructions. It is easy to view but can be ambiguous to programs: spaces, punctuation, localization and natural-language wording can alter interpretation. Human-readable does not mean unstructured in every case; CSV, JSON and YAML also consist of text but impose additional representation rules.

The FS10 `docs/notes.txt` contract is exact: for case G, the characters `G: café` followed by one LF, encoded UTF-8 with no BOM. It is not a record of row counts. `docs/repeat.txt` has 256 repetitions of the case letter followed by LF. These particular plain-text contracts are precise and manually testable.

## 5. CSV — comma-separated values (M)

### 5.1 Records, fields and headers

CSV is commonly used for flat tables, data imports/exports, reports, annotation lists and dataset metadata. A record is a logical row; a field is one value in that row. A delimiter separates fields; in the teaching dialect it is a comma. The header, if present, labels columns. RFC 4180 is informational, not a universal rule for all applications. It describes a common comma-delimited, double-quoted convention with CRLF record endings. Other dialects can use different delimiters, encodings, line endings and escaping. Do not infer a dialect solely from a suffix.

```csv
id,label,count
a01,train,3
a02,test,5
```

Under a declared header convention, this has three columns and two data records (three records including header). Ordinary CSV parsing generally produces text fields, not a full typed schema. `3` initially represents the characters forming a field. The consuming application decides whether it is an integer, string identifier or another type. The field `007` could be an identifier with significant leading zeros; automatically converting it to 7 may lose meaning. A header is not necessarily present in all CSV files, but is required by FS10.

### 5.2 Quoting and escaping

A label may contain a comma. The surrounding double quotes make it one field, not two. A literal double quote inside an enclosing quoted field is represented by two consecutive double quotes in this dialect. Quoting can also allow line breaks inside a field; a physical line is therefore not always a logical record.

```text
Encoded CSV record:  g01,"red,blue",3
                     |   |        |
Parsed fields:       g01 red,blue 3
Field positions:      1      2    3
```

| Encoded field | Decoded field | Reason |
|---|---|---|
| `red` | red | Ordinary unquoted characters. |
| `"red,blue"` | red,blue | Comma belongs to quoted field. |
| `"He said ""Hi"""` | He said "Hi" | Doubled quote means one literal quote. |
| `""` | Empty string | Two enclosing quotes with no content. |

A teaching example with a newline inside a quoted label (paper only):

```csv
id,label,count
x01,"north
west",2
```

There is one header and one data record, although the display spans three lines. If the newline between `north` and `west` is CRLF, it belongs to the label rather than ending the record. This example illustrates general CSV behavior; it is not a canonical FS10 fixture. Do not count rows by counting LF bytes unless the applicable contract rules out embedded newlines and specifies ending behavior.

### 5.3 Manual record interpretation

Read left to right. At each field boundary decide whether it begins with a quote. In a quoted field, ordinary commas are part of the field and doubled quotes represent literal quotes. When the closing quote is reached, expect the next field boundary or record end according to the declared grammar. In an unquoted field, the delimiter marks the next field. An unclosed quote is a syntax failure in this teaching dialect. Spaces may be significant; do not automatically trim them unless the contract allows it. This method is for small paper examples, not a general-purpose parser algorithm.

Worked example: `g01,"red,blue",3` gives `g01`, `red,blue`, `3`. There are three fields; the literal label is eight characters long. The variant `g01,red,blue,3` has four fields and can be tokenized as a CSV row, but is inconsistent with the required three-column table. Its problem is the declared structure, not an invalid character encoding. General RFC-style rectangular data expects consistent field counts; the distinction here is between a recognizable individual record and the dataset contract.

Do not treat a simple split on commas as a CSV parser. It fails whenever a field itself contains a comma. Do not assume quoting automatically makes content safe for spreadsheet applications; format grammar and spreadsheet interpretation are separate.

## 6. JSON — JavaScript Object Notation (M)

### 6.1 Values and nesting

JSON represents structured values in text. It is often used for API requests and responses, dataset annotations, metadata and machine-readable reports. It does not require a JavaScript runtime to be interpreted. JSON uses objects (unordered collections of name/value members), arrays (ordered lists), strings, numbers, the Boolean literals `true` and `false`, and `null`.

```json
{
  "case": "G",
  "records": [
    {"id": "g01", "label": "red,blue", "count": 3},
    {"id": "g02", "label": "cafe", "count": 5}
  ],
  "enabled": true,
  "comment": null
}
```

This is a separate teaching example, not the canonical `summary.json` contract. Here the outer object has four members; `records` holds an array of two objects. The array order matters. `count` has numeric value 3 or 5, not string `"3"`. A Boolean is not the string `"true"`; `null` is a value, not a missing member or an empty string.

| Value | Interpretation |
|---|---|
| `{"id":"A"}` | Object with one member named id. |
| `["A","B"]` | Array containing two strings in that order. |
| `"3"` | String containing one digit. |
| `3` | Number. |
| `true` | Boolean true. |
| `null` | Null value, with application-defined meaning. |

### 6.2 Syntax and interoperability

Object member names and strings use double quotes. A colon separates member name from value. Commas separate adjacent members or array elements. Curly braces delimit objects; square brackets delimit arrays. Whitespace outside strings is allowed in specified places; whitespace inside a string is part of its value. A backslash introduces permitted escape sequences in strings (for example `\"` for a quotation mark). Unescaped line breaks inside a JSON string are not allowed. A number can include a fractional or exponent part within the grammar; leading zeroes other than the single digit zero are not permitted in an integer part. The grammar does not support comments, trailing commas, NaN or Infinity. A top-level scalar can be JSON; FS10 specifically requires a top-level object for the summary. JSON has no native date type: dates are represented by conventions, typically strings.

An object with repeated member names can be grammatically well-formed, but different parsers can retain different values or report errors. Our restricted profile rejects every duplicate. Object member order is not a reliable semantic contract; array order is. Large numbers may be handled differently by implementations, especially when represented with finite-precision arithmetic. For this module use only small, nonnegative integer totals and row counts.

Network-interchanged JSON uses UTF-8 and generators must not prepend a BOM. The FS10 profile specifies UTF-8 without BOM even for local files. LF at the end is permitted JSON whitespace, and the canonical fixture contains one. A default parser can be more permissive than a specification: Python's standard JSON library, for example, can accept non-finite constants by default and commonly keeps the last value of repeated names. Parsing alone does not establish the strict profile. No parser configuration or coding is required of the learner here.

### 6.3 Worked summary

`{"case":"G","rows":2,"total":8}` is a JSON object with exactly three distinct member names. The case is a string. The other two values are numbers with integer values and canonical integer representations in this fixture. If `total` becomes 7, grammar and types can remain valid while the cross-file sum fails. If `total` is `"8"`, the value is a string, so the structure/type check fails. If `rows` is `true`, it is Boolean, not an integer for this contract. If the final value is followed by a comma before `}`, the grammar fails; no semantic acceptance is appropriate.

## 7. YAML — human-oriented structured data (M/A)

YAML is frequently used for configuration, application settings, deployment manifests and pipeline definitions. Like JSON, it supports structured values, but YAML permits additional representation forms. We use YAML 1.2.2 as the specification context and a small restricted subset. Full grammar and parser implementation are deferred.

### 7.1 Mappings, sequences, scalars and indentation

A mapping associates keys with values. A sequence holds ordered items. A scalar is a single value such as a string, number or Boolean. In common block notation, indentation using spaces expresses nesting. A dash followed by a space introduces a sequence item; the key/value separator in these examples is a colon followed by a space. Comments outside quoted strings may begin with `#`; this is awareness only, since the canonical fixture contains no comments. Tabs must not be used for indentation.

```yaml
pipeline:
  name: "demo"
  columns:
    - id
    - count
  enabled: true
```

Teaching example, not FS10 configuration. `pipeline` is a mapping entry whose value is another mapping. `columns` has two sequence items, and `enabled` is a Boolean in the selected schema. The values can be described by a simple tree:

```text
mapping
└── pipeline -> mapping
    ├── name -> string "demo"
    ├── columns -> sequence
    │   ├── item 0 -> string "id"
    │   └── item 1 -> string "count"
    └── enabled -> Boolean true
```

A flow sequence can represent the same list on one line: `columns: [id, count]`. This is valid YAML under the stated assumptions, but differs from block-style bytes. In the FS10 canonical representation the sequence is block-style. YAML allows multiple styles of quoted strings and other syntax beyond these examples. Do not infer that a document using different indentation width is invalid merely because it uses a different number of spaces; indentation relationships and grammar matter, while the canonical profile requires exact spelling and layout.

### 7.2 Types and version/schema differences

YAML processors resolve scalar types according to a schema and implementation. With the YAML 1.2 core schema, `true` is Boolean and `"true"` is a string. A bare `yes` can be treated as Boolean by some older YAML 1.1-style resolvers, but as string in YAML 1.2 core. Quote identifiers when a string is intended; use explicitly agreed Boolean spellings. Do not guess from the extension what resolver the application uses. Some library implementations, including common PyYAML resolvers, have YAML 1.1-style behaviors even when the document resembles YAML 1.2.

| YAML snippet | Meaning in selected YAML 1.2 core teaching model |
|---|---|
| `case: "G"` | String G. |
| `strict: true` | Boolean true. |
| `strict: "true"` | String true; wrong type for FS10 strict. |
| `columns: [id, label, count]` | Ordered sequence of three strings. |
| `columns: [id, label` | Unclosed flow sequence; reject. |
| `flag: yes` | String yes in 1.2 core; not portable across all resolvers. |

### 7.3 Safe data-only interpretation

Some loading mechanisms may construct application-specific objects, not just simple data. Unsafe deserialization can trigger unintended behavior. Use only trusted tiny synthetic samples and a reviewed data-only approach. PyYAML SafeLoader limits object construction but does not establish full YAML 1.2 conformance, schema validity, or protection from all resource-intensive inputs. FS10 forbids custom tags, anchors, aliases, multiple documents and implicit dates in practical fixtures. Do not install packages, invoke an unknown loader, run configurations, or experiment with executable payloads. Manual inspection is sufficient for this lesson's small restricted examples; it does not prove arbitrary YAML validity.

## 8. Equivalent information and format selection

The following original roadmap examples express the same intended information: item A with count 3. Their syntax, types and stored bytes differ.

```text
Plain: item A, count 3
```
```csv
id,count
A,3
```
```json
{"id":"A","count":3}
```
```yaml
id: "A"
count: 3
```

Plain text communicates meaning informally; CSV fields need type conversion; JSON and the selected YAML schema can represent count as a number. Parsing yields format-specific values, and comparison requires an agreed data model. Direct byte comparison of these four representations cannot prove or disprove semantic equivalence.

| Format | Use | Limitations |
|---|---|---|
| Plain text | notes, human-readable logs | structure requires separate contract |
| CSV | flat tables, simple interchange | no intrinsic nested structure/type schema; quoting/dialect risks |
| JSON | structured records, API interchange | verbosity, strict syntax, no native date type |
| YAML | readable configuration | parser/version ambiguity, richer syntax and unsafe loaders |

| Decision context | Reasonable format | Important limitation |
|---|---|---|
| Human study note | Plain text | Software needs a separate interpretation contract. |
| Flat export of records | CSV | Specify delimiter, quoting, encoding, headers and column types. |
| Nested API record | JSON | Declare the schema and check number/type constraints. |
| Human-edited service configuration | YAML | Specify parser and schema; restrict loading behavior. |

There is no universal winner. CSV is compact for many flat datasets but cannot natively express arbitrary nested objects with standardized types. JSON is often interoperable for structured exchange, but textual overhead and numeric precision choices matter. YAML can be readable for human configuration, but increased flexibility brings ambiguity and safety costs. Plain text works for human notes, yet formal data extraction requires a defined grammar. Larger datasets and typed binary storage may need other formats; Parquet, Avro, schema registries and advanced serialization frameworks are deferred.

## 9. FS10 restricted dataset profile and canonical representation

A **canonical representation** here means the exact fixture bytes generated by the roadmap, not a universal canonicalization standard. Distinguish three levels: general format grammar, FS10 structure and values, and exact canonical bytes. The last is verified against a protected baseline. Never rewrite a baseline just because an alternative is semantically equivalent.

| File (relative to dataset root) | Required teaching contract |
|---|---|
| `data/records.csv` | UTF-8 no BOM; comma and double quote dialect; exact header `id,label,count`; two data records, each three fields; nonempty unique IDs, nonempty labels, counts canonical nonnegative ASCII base-10 integers, no leading zeros except `0`, no sign; canonical CRLF after every record. |
| `data/summary.json` | UTF-8 no BOM; top-level object with exactly `case`, `rows`, `total`; no duplicate names or nonfinite constants; string case matches fixture, integer rows = 2, integer total = sum of CSV counts; Booleans excluded as integers; compact canonical text and one final LF. |
| `config/config.yaml` | UTF-8 no BOM; restricted mapping, case string matches fixture; columns ordered sequence `id`, `label`, `count`; strict Boolean true; no duplicate keys, tags, anchors, aliases, multi-document syntax or implicit dates; canonical spaces/block layout and LF. |
| `docs/notes.txt` | Exact case letter, colon, space, `café`, final LF; UTF-8 no BOM. |
| `docs/repeat.txt` | Case letter + LF repeated exactly 256 times; UTF-8 no BOM. |

Counts in CSV are parsed text fields before validation and conversion. Validate their lexical form before arithmetic. For JSON, a numeric value expressed as `2.0` or `2e0` may be mathematically equal to 2, but it is not the intended canonical integer token in this restricted exercise; require ordinary decimal integer tokens for rows and total. This is a teaching profile decision, not a general JSON grammar rule. For YAML, check unique keys, types and sequence order; flow style with equivalent values may be semantically correct yet noncanonical. Do not confuse a profile rejection with invalid format grammar. Reduced-route learner files may differ in bytes from canonical fixtures; label and protect their separately captured baseline, and do not claim canonical match.

### 9.1 Case G — supplied guided data (S)

`data/records.csv` (CRLF after header and both records):

```csv
id,label,count
g01,"red,blue",3
g02,cafe,5
```

`data/summary.json` (one final LF):

```json
{"case":"G","rows":2,"total":8}
```

`config/config.yaml` (LF after each of six lines):

```yaml
case: "G"
columns:
  - id
  - label
  - count
strict: true
```

`docs/notes.txt`: `G: café` + LF. `docs/repeat.txt`: `G` + LF, repeated 256 times. These are supplied examples, not observations of your machine.

Before reading the next section, predict the fields, data row count and total. Check the mapping keys, YAML sequence and Boolean type. Record your predictions separately from the answer.

### 9.2 Worked validation and mathematics (C)

| ID | Label | Raw count field | Validated integer |
|---|---|---|---:|
| g01 | red,blue | `3` | 3 |
| g02 | cafe | `5` | 5 |

Define N as number of data records (excluding header); c_i as validated integer count of record i; T as total. `N = 2`; `T = c_1 + c_2 = 3 + 5 = 8`. Both IDs are nonempty and distinct; both labels nonempty. JSON rows 2 equals N, total 8 equals T, and case G matches. YAML columns exactly match header order; strict is Boolean true; case G matches. The plain-text note and repeat contract are separate checks. A note does not automatically supply structured counts.

**Byte ledger under the stated assumptions:** all CSV characters are ASCII, including commas and quotes, so each occupies one UTF-8 byte. The header has 14 content bytes, first data record 16, second 10. Three CRLF terminators add 6 B. Total `14 + 16 + 10 + 6 = 46 B`. If all three CRLFs were replaced by LF, the hypothetical file would be 43 B; the record values can remain identical under a compatible dialect. It would fail the canonical bytes check. Do not perform that conversion on originals.

JSON compact content is 31 ASCII bytes; final LF makes 32 B. For YAML the six lines have 9, 8, 6, 9, 9 and 12 content bytes, respectively; six LF bytes give `53 + 6 = 59 B`. Notes have 7 ASCII bytes including LF plus two UTF-8 bytes for `é`, total 9 B. Repeat has 256 × (1 + 1) = 512 B. The five text-format files contribute `46 + 32 + 59 + 9 + 512 = 658 B`; this excludes the binary signature and media assets. These are logical sizes, not volume allocation.

| Relative path | Bytes | SHA-256 |
|---|---:|---|
| `config/config.yaml` | 59 | `0ecc68827028b29c67d6195eafc485d93ec5071a9861cb7f977ae3857933eff4` |
| `data/records.csv` | 46 | `6f3e3a4cc5a0ddcb5c13cd9c750bff74c39379f18b77da1a07d6b4d2dcb4ac62` |
| `data/summary.json` | 32 | `049b9f358f19c89a3db91c0b54fc112ab635527ad68eec94810b27101f67bdf3` |
| `docs/notes.txt` | 9 | `6c8299228b226a5de4a96cb55ec1401f7cce58cb409a024cc4158dd11c6c8868` |
| `docs/repeat.txt` | 512 | `b0c72b007622e7241502ed7e2fcdfdb812b17ec6028d977c30519e40ef46fdfd` |

The table is a subset of the full nine-file reference, not a replacement manifest. SHA-256 values refer to exact canonical bytes, including line endings; they are reference values, not learner O results. Later labs require actual independent hashing and restore verification. A different digest after whitespace or newline changes can coexist with equivalent parsed values. Do not interpret a matching digest alone as proof of source authenticity.

## 10. Mandatory classification matrix

Cover the classification column and decide the first failure layer for each case. The table preserves the roadmap's ten required cases. Rows are fragments unless stated as whole documents; interpret each in its stated context. In particular the YAML quoted-Boolean example assumes the other required fields are correct; and the valid JSON example describes content before its canonical final LF.

| S example | Classification under declared profile |
|---|---|
| `g01,"red,blue",3` in G CSV | Three fields; comma inside quoted label. Valid row. |
| `g01,red,blue,3` | Four fields; syntactically plausible CSV but wrong schema. |
| `g01,"red,blue,3` | Unterminated quote, reject strict teaching dialect. |
| `{"case":"G","rows":2,"total":8}` | Valid JSON and matches G. |
| `{"case":"G","rows":2,"total":8,}` | Invalid JSON trailing comma. |
| `{"case":"G","rows":2,"total":7}` | Valid syntax/structure, wrong total (3+5=8). |
| `{"case":"G","rows":2,"rows":3,"total":8}` | JSON duplicate name, reject profile; not simply invalid grammar. |
| YAML `case: "G"` then `columns: [id, label, count]` then `strict: true` | Valid YAML and correct values, but noncanonical byte representation. |
| YAML `columns: [id, label` | Invalid unclosed flow sequence. |
| YAML `strict: "true"` | Valid YAML, string not Boolean; profile failure. |

**Reasoning through the ten cases:**

1. A comma inside the quoted label does not delimit a new field.
2. The unquoted comma separates fields; the row has four rather than three.
3. The quoted field has no closing quote; reject the declared dialect.
4. The summary matches both counts and the case identifier.
5. The trailing comma before a closing brace violates strict JSON grammar.
6. Values are well-formed but do not reconcile with source data.
7. Duplicate member names can be accepted by some parsers; reject before values are collapsed into a mapping. Do not silently retain the last value.
8. YAML flow and block styles can express the same ordered values; they are different byte representations.
9. The sequence is not closed; no valid parsed sequence is established.
10. Quotes make `true` a string, violating the Boolean requirement.

A classification is not a declaration that every other file check passed. For example a valid row still needs a header, a second row, uniqueness and matching summary. A valid object displayed without final LF may not match canonical bytes. For malformed input, do not invent the missing data or correct an original in place.

## 11. Safe paper-based practical activity and evidence

### 11.1 Workspace and limits

Default to paper using the supplied fixtures. If a trusted fixture has already been prepared, inspect only that known file in the designated private local non-synced learning sandbox using a plain-text viewer. Follow [README.md](README.md) and the module safety contract. No programming prerequisite. Do not create the full dataset prematurely, modify original data, follow unknown links, inspect unrelated personal files, use elevated privileges or install tools. Do not use online validators for confidential content or open unknown CSV in a spreadsheet. No executing YAML/configuration, formula samples, macros or scripts. No test of malicious input or excessive resource usage.

Preflight: select ordinary account, verify exact intended sandbox path privately and known regular file, no links or reparse points; ensure at least 128 MiB free, no low-space warning; inspect only allowlisted synthetic files. Module bounds: nine files each ≤1 MiB, dataset total ≤4 MiB, workspace ≤32 MiB logical contents and ≤100 created files. If the optional later archive route is used, its separate limits are ≤4 MiB compressed and expanded, ≤9 file entries plus ≤10 expected directories; no archive is needed here. Work one small foreground operation at a time and stop on unexpected access prompts, ambiguous paths, unsupported tools, errors, unknown entries, or an operation exceeding 30 seconds. These procedural bounds are not OS-enforced resource limits. Use paper fallback instead of forcing execution.

GUI route: use a trusted read-only text viewer or plain-text editor without saving, and file properties for logical length if exposed. Choose only a previously confirmed regular file, not an extension-based guess. If encoding or line endings are hidden, label those actual fields U and use supplied byte facts S/C. No new command or parser is mandatory. If an already available trusted parser is used, limit it to these tiny known samples with data-only interpretation and record its version and profile; no installation or custom parser code. A parser result alone is not evidence of all profile checks. Close viewer without saving; if prompted to save, decline. No cleanup/deletion is needed for this lesson.

### 11.2 Guided procedure

1. Write the source and path alias for Case G. State UTF-8/no BOM and relevant line ending assumptions; distinguish supplied from observed.
2. Interpret each CSV record manually, respecting quotes. Verify header, field counts, IDs, labels and numeric token form. Compute N and T.
3. Interpret the JSON object and list member names/types before comparing rows and total. Reject duplicate names, wrong types or missing/extra fields.
4. Draw the YAML mapping and ordered columns sequence. Check case, strict Boolean, key uniqueness and restricted profile.
5. Check the notes/repeat contract using the given text and byte counts. Keep byte matching and semantic checks separate.
6. Record the ten mandatory classifications. On paper invent one incorrect total and one incorrect field count; classify without executing them.
7. Complete Case I independently. Keep the supplied example and your C calculations separate from O observations. If anything cannot be established, record U and an appropriate limitation. Record discrepancies and remediation in learning notes.

### 11.3 Blank evidence matrix

Copy this worksheet into your private learning notes. Do not fill in O unless actually observed, and never copy the answer key as learner evidence. Use PENDING when a check has not been performed, FAIL when established to be wrong, and PASS only with appropriate evidence; U when unknown. Use one row per actual measurement or independent check. Paper results can establish restricted-case reasoning, not live verification.

| Check | Case/path alias | Expected S/C or documented D | Learner evidence/label | Result | Limitation or follow-up |
|---|---|---|---|---|---|
| Encoding and BOM | ___ | ___ | ___ | ___ | ___ |
| CSV header/field count | ___ | ___ | ___ | ___ | ___ |
| CSV unique IDs/types | ___ | ___ | ___ | ___ | ___ |
| CSV N and T | ___ | ___ | ___ | ___ | ___ |
| JSON syntax/unique names | ___ | ___ | ___ | ___ | ___ |
| JSON types and values | ___ | ___ | ___ | ___ | ___ |
| YAML syntax/unique keys | ___ | ___ | ___ | ___ | ___ |
| YAML case/column order/Boolean | ___ | ___ | ___ | ___ | ___ |
| Notes and repeat contract | ___ | ___ | ___ | ___ | ___ |
| Exact size/hash check if available | ___ | ___ | ___ | ___ | ___ |
| Safety and preservation | ___ | ___ | ___ | ___ | ___ |

Record date, tool/route, assumptions, actual observed logical bytes if available and discrepancy hypothesis (I). Sanitize usernames, device/volume IDs, real home paths and confidential data. Do not upload screenshots of unrelated files or access rules. A supplied answer is not an observed measurement. Where actual hash checking is not performed, leave it pending for Lesson 15 and labs. Live hash and restore gates remain essential at module level.

### 11.4 Case I — independent task (S)

Use the following supplied display; canonical endings match Case G conventions, CSV CRLF and JSON/YAML LF.

```csv
id,label,count
i01,north,4
i02,"south,west",7
```

```json
{"case":"I","rows":2,"total":11}
```

```yaml
case: "I"
columns:
  - id
  - label
  - count
strict: true
```

Notes are `I: café` + LF; repeat is `I` + LF repeated 256 times. Work before consulting the answer key: parse each label, count rows, sum counts, validate fields, calculate the five logical lengths and explain how to establish actual byte equality later. Also classify the alternate total 12, a duplicate ID, and quoted strict value. These are paper variations only; do not modify fixtures.

## 12. Security, diagnostic reasoning and engineering relevance

### 12.1 Safe handling

CSV may contain fields that a spreadsheet interprets as formulas. A value beginning with an equals sign, for example, can be interpreted as a computation rather than text by some spreadsheet applications. Quotes that are meaningful to CSV syntax are not a universal formula-safety measure. Treat untrusted fields as data, do not open them in spreadsheets, and do not attempt payload construction or formula execution. The module uses only known tiny examples. YAML loaders that construct arbitrary objects create an additional risk; safe data-only interpretation reduces one class of risk but does not remove resource or validation requirements. JSON and YAML can also consume memory or CPU on oversized/deeply nested inputs. No stress testing is needed. A legitimate format does not make untrusted contents safe.

### 12.2 Diagnose without altering the baseline

| Symptom | First reasonable check | What not to conclude |
|---|---|---|
| Text appears garbled | Declared encoding and known bytes. | Disk failure or malicious content without evidence. |
| CSV has too many fields | Dialect, quotes, field count. | Every comma separates a field. |
| JSON accepted but wrong total | Types, row count and source sum. | Successful parse implies accurate summary. |
| YAML strict appears true visually | Determine string vs Boolean using agreed schema. | Quoted and unquoted values are always equal. |
| Valid values but different digest | Exact bytes, whitespace, encoding, newline and baseline trust. | Automatically change baseline or declare corruption. |
| Viewer or parser asks for additional privileges | Stop, use supplied paper route. | Broader permissions are a normal fix. |

### 12.3 Engineering applications and trade-offs

| Discipline | Application and engineering consequence |
|---|---|
| Software and backend engineering | Validate request/response JSON against explicit contracts; distinguish parse errors from business rule failures. |
| Data engineering | Control CSV dialect, row counts, type conversions, missing fields and reconciliation; prevent silent data quality problems. |
| Distributed systems | Agree on serialized representation and schema across services; independent producer and consumer versions can disagree. |
| DevOps, SRE and platform engineering | Review YAML configuration as data before deployment; protect immutable versions and validate types before rollout. |
| ML and deep learning | Ensure training labels, splits and metadata retain their intended types; an apparently readable dataset can be mislabeled. |
| MLOps and AI infrastructure | Reconcile manifests and model metadata, record reproducible configuration and track exact artifacts separately from semantic checks. |
| Generative AI and agentic AI | Validate model-produced structured outputs before downstream decisions; syntactically valid JSON can still contain incorrect or unauthorized values. |

Human readability aids manual review but does not replace contracts. Strict rejection improves predictability but may reject a producer's otherwise compatible representation; an explicit versioned acceptance policy is preferable to silent coercion. More expressive formats may increase parser complexity and security burden. Text can be larger than binary representations; choosing storage formats at scale depends on workload and downstream requirements. Do not benchmark or estimate arbitrary production costs from the tiny FS10 fixture. Detailed API design, schema engineering, serialization frameworks, streaming parsers, secure deserialization implementation and large-scale validation belong downstream.

## 13. Independent exercises (closed notes first)

1. Draw the bytes-to-values-to-validation workflow; include the separate integrity branch. Give one failure at each layer.
2. Compare plain text, CSV, JSON and YAML using the same item A, count 3 information. Why is the CSV count initially text?
3. Parse `g01,"red,blue",3`. How many fields? What is the label? Explain why a comma split fails.
4. Parse `x01,"He said ""Hi""",2`. Give the three field values. What do doubled quotes mean?
5. For the quoted two-line north/west example, count data records versus physical lines; explain why LF count alone can be wrong.
6. Classify count fields `0`, `12`, `03`, `-1`, `+2`, `2.0`, and the non-ASCII digit `৩` under the FS10 lexical rule.
7. Explain the types and nesting of `{"id":"A","counts":[3,5],"ready":false,"note":null}`. Does null equal an absent member?
8. Classify JSON with trailing comma, duplicate names, NaN and an otherwise valid string total `"8"`. Distinguish grammar and profile failures.
9. Compare JSON summaries with rows 2, 2.0 and true under FS10. Explain why number equality and Boolean interpretation do not settle the contract.
10. Draw the canonical G YAML mapping. Identify mappings, sequence and scalar types. Compare block and flow columns; what is preserved and what differs?
11. Explain `strict: true` versus `strict: "true"` and the `yes` resolver difference. Why is safe loading insufficient for general schema validation?
12. Reproduce all ten mandatory matrix classifications without looking at the key. Identify the earliest failed layer or the noncanonical byte issue.
13. Complete G's row count, total, JSON and YAML reconciliation. Classify a hypothetical total 7 and wrong column order on paper.
14. Complete the Case I independent activity, including lengths of CSV, JSON, YAML, notes and repeat. Compare with the G sizes; explain the differences.
15. Calculate G CSV length if all record-ending CRLFs become LF. Calculate repeat.txt length if all 256 LF terminators become CRLF and a UTF-8 BOM is added. Are allocated bytes known?
16. A summary is reformatted with indentation but its values match. What checks may pass and fail? Why should the protected baseline remain unchanged?
17. Explain how spreadsheet formula interpretation, unsafe YAML object loading and unbounded parsing differ. State safe actions and why testing them is outside this lesson.
18. Complete the evidence worksheet, giving one S, one C, one D, one I and one U example; use O only if observed. Explain an engineering use case and create a fresh paper retest for one error.

## 14. Answer key and remediation

1. Bytes → decoder → characters → parser → values → structure/profile → semantics. Examples: invalid UTF-8, trailing comma, wrong type, incorrect total. Exact bytes → hash/length → trusted reference is a separate branch. Access failure precedes decoding.
2. Plain `item A, count 3`; CSV header `id,count` then `A,3`; JSON object with id string and count number; YAML mapping with id string and count integer in the stated schema. CSV requires explicit application type interpretation.
3. Three fields: `g01`, `red,blue`, `3`. Quotes make the embedded comma part of the label.
4. `x01`, `He said "Hi"`, `2`; doubled quotes inside the quoted field encode a literal quotation mark each.
5. One data record and one header; three physical displayed lines including header. The embedded line break is part of the quoted label.
6. `0` and `12` satisfy the lexical rule. Reject `03` (leading zero), `-1` and `+2` (sign), `2.0` (fraction syntax), `৩` (not ASCII digit). These are not universal CSV syntax errors; they violate the restricted count field contract.
7. Object with string id, ordered array of two numbers, Boolean false and null. Null is an explicitly present value; absence means the member is not present.
8. Trailing comma and bare NaN violate strict JSON grammar; duplicate names may be grammatical but violate interoperability/profile requirement; string `"8"` is valid JSON but wrong type for the total.
9. `2` is the required integer token; `2.0` is a valid JSON number with equal mathematical value but not the canonical integer-token representation required here. `true` is Boolean and must not be accepted as an integer. Some programming languages have related representations; the contract controls.
10. Root mapping keys case, columns, strict. Case string G, columns ordered sequence of strings id/label/count, strict Boolean true. Flow style can preserve values but changes bytes. Exact fixture layout is block style.
11. Unquoted true is Boolean in selected schema; quoted true string. YAML 1.2 core treats yes as string, some YAML 1.1-style resolvers as Boolean. SafeLoader restricts certain object construction but cannot establish full YAML conformance, application semantics or all resource guarantees.
12. Follow all ten entries of the mandatory matrix: valid row, wrong field count, syntax failure, matching summary, syntax failure, wrong total, duplicate-name profile failure, noncanonical representation, syntax failure, Boolean type failure.
13. N = 2, T = 3 + 5 = 8. JSON rows and total match. YAML case and ordered columns match. Total 7 is semantic failure; reordered columns fail the required ordered sequence contract.
14. I rows: i01/north/4 and i02/south,west/7. N = 2, T = 11. CSV content lengths 14, 11, 18 plus 6 B of CRLF = 49 B; JSON 32 content + LF = 33 B; YAML 59 B; notes 9 B; repeat 512 B. Text subset total `49+33+59+9+512=662 B`. Compared with G, CSV adds 3 B and JSON adds 1 B. Case I total 12 is a semantic failure; duplicate ID violates uniqueness; quoted strict is string, not Boolean. Supplied reference sizes are not observations.
15. G CSV `46−3=43 B`. Repeat `512+256+3=771 B`; each of 256 existing LF bytes gains one CR, then BOM adds three bytes. Allocation remains unknown.
16. Syntax, structure and semantic checks may pass; the canonical byte comparison may fail (different representation). Preserve original and protected manifest; compare exact bytes and explain difference. Do not equate semantic equality with byte identity.
17. Spreadsheet formulas are application interpretation of fields; YAML unsafe loading may construct objects; parsing may consume excessive resources. Use small trusted samples, data-only read-only inspection, no spreadsheet/formula execution, no unsafe loader or untrusted inputs, no resource stress tests.
18. S: given G CSV; C: total 8; D: applicable documented grammar; I: hypothesis that newline conversion caused mismatch; U: actual newline mode if not visible; O only actual inspected value. Record method, limitations, safe handling and fresh retest. A correct paper answer is not a live observation.

If exercises 1–6 fail, redraw the representation workflow and work a fresh quoted-field record; check the numeric lexical rule before arithmetic. If 7–11 fail, redraw the nested structure and classify values by type and parser context. If 12–16 fail, separate grammar/profile/semantics/byte identity; recompute using new supplied paper values. If 17–18 fail, stop unsafe activity, correct your evidence labeling and use paper fallback. Record original mistake and corrected reasoning rather than removing failures. Retest independently before awarding mastery.

## 15. Mastery and completion criteria

Use the module 0/1/2 scale. All required competencies must score 2, without unresolved safety or evidence violations. The score is learner achievement only after independent demonstration, not proof from delivery of this file.

| Required competency | Independent success condition | Score |
|---|---|---|
| Format and validation layers | Explain all layers and separate integrity from semantics. | ___ |
| CSV | Correctly parse G quoted label, escaped quote, record boundaries and wrong field count. | ___ |
| JSON | Identify types, nesting, unique names, invalid grammar and incorrect totals. | ___ |
| YAML | Identify mapping, ordered sequence, Boolean type, indentation and resolver/loader limitations. | ___ |
| Mandatory matrix | Correctly classify all ten original cases and give reasons. | ___ |
| Dataset reconciliation | Compute G total 8; validate G JSON and YAML contract; independently validate I total 11 and logical sizes. | ___ |
| Safety and evidence | Produce a syntax/structure/semantic evidence matrix with appropriate S/C/D/O/I/U labels, preserve originals, explain safe handling. | ___ |
| Engineering transfer | Select a format with explicit contract and diagnose a mismatch without altering source. | ___ |

- [ ] All competencies score 2; all exercises checked, errors corrected and independently retested.
- [ ] Record mental model, mechanism diagram, assumptions, prediction, evidence, discrepancy, engineering transfer and score in [learning-notes.md](learning-notes.md).
- [ ] Revisit after 24 hours and one week. Complete formative questions 28–30 in [practice-questions.md](practice-questions.md) in the prescribed sequence.
- [ ] Explain why paper-only validation does not replace live hash/restore gates. No invented observations.

Proceed after this lesson's gate only; module-wide guided G, independent I, project P and fresh M remain required as specified in [Labs/README.md](Labs/README.md), [Projects/README.md](Projects/README.md) and [module-review-and-mastery-check.md](module-review-and-mastery-check.md).

## 16. Summary and next lesson

Plain text, CSV, JSON and YAML are text-based representations with distinct rules. A decoder interprets bytes; a parser applies format grammar; a profile and semantic validation enforce the intended data contract. Quoting preserves delimiters inside CSV fields, JSON provides structured typed values, and YAML offers flexible notation with schema-dependent interpretation. Valid syntax can coexist with wrong values or noncanonical bytes. G has two data records totaling 8; I has two totaling 11. Preserve exact originals, distinguish evidence from expectations, and reject unsafe handling. Detailed programming, parser implementation and production schema engineering are deferred.

After mastery, proceed to [11-images-audio-and-video-as-digital-data.md](11-images-audio-and-video-as-digital-data.md), which applies representation and byte-size reasoning to multimedia. Return to [README.md](README.md) for the full module sequence.
