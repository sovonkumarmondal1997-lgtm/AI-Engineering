# Base64, Zlib, Gzip and Stream Compression

**Discipline:** Python Programming & DSA  
**Stage:** Programming & Computational Thinking  
**Category:** C02 — Practical Python and Data Processing  
**Module:** 15 — Bytes, Binary Data and Advanced Text Processing  
**Subcategory:** SC03 — Serialization, Encoding and Compression Safety  
**Topic:** 07 | **Scheduled file:** 66/88 (category), 08/16 (module)  
**Baseline:** Python 3.13; standard library only  
**Suggested study time:** 3–4 focused hours plus independent practice; adjust to demonstrated mastery.

## 1. Purpose, prerequisites and learning path

Imagine an ML ingestion service receiving a binary feature vector through a text-only interface, a backend exporting a log file, or a data pipeline receiving a compressed batch. These are different engineering problems. One requires a change of representation; another reduces redundancy; both require a precise format contract. Neither operation makes the data confidential or trustworthy.

This lesson teaches reversible binary-to-text encoding and lossless stream compression, then develops a bounded decompressor that rejects invalid input without publishing incomplete output. It builds on your understanding of bytes, binary record lengths, Unicode and unsafe object reconstruction.

**Safety boundary:** All demonstrations use tiny, synthetic, self-generated inputs. Do not substitute a downloaded archive, unknown compressed attachment or external model artifact. Do not construct decompression bombs or increase fixture sizes to stress your machine. The deliberately small limits in this lesson let you test rejection with harmless inputs. Never deserialize decompressed data with an unsafe loader simply because decompression succeeded.

### 1.1 Prerequisite diagnostic

| Prior topic | Demonstrate before starting |
|---|---|
| Module 15.01 — bytes, bytearray and memoryview | Distinguish byte length from text length; inspect hex and explain copies |
| Module 15.06 — serialization safety | Explain why external pickle data is prohibited; distinguish a format from an application schema |
| Module 14.09 — filesystem helpers | Use `TemporaryDirectory` and close handles before directory removal |
| Module 06 — validation and cleanup | Raise explicit exceptions; explain why `assert` is inappropriate for hostile-input validation |
| Module 15.02 and 15.09 | Explain a length prefix, short reads, stream completion and strict UTF-8 decoding |
| Computer Fundamentals | Explain bytes, binary notation and the difference between storage and memory |

If you cannot demonstrate an item, revisit it before attempting the independent exercises. For example, explain why `len('é')` is 1 but `len('é'.encode('utf-8'))` is 2. Those measurements are both valid, but they describe different units. Review security fundamentals before applying the patterns to external systems.

### 1.2 Learning outcomes

By the end you should independently be able to:

- Compute Base64 length and padding, encode binary data and enforce an explicit decoding contract.
- Explain redundancy, lossless compression and the role of DEFLATE, zlib and gzip.
- Calculate expansion factors, compression ratios and storage savings without mixing conventions.
- Use one-shot compression for tiny trusted values and stateful APIs for incremental processing.
- Distinguish a read boundary, compressed stream boundary, text character boundary and application record boundary.
- Interpret `eof`, `unused_data` and `unconsumed_tail`; finish a compressor correctly.
- Detect truncated or corrupted fixtures, cap input and output separately and avoid publishing invalid results.
- Explain why a checksum, Base64 encoding and decompression success are not authentication.
- Select an appropriate approach for engineering workflows and independently test it.

Study sequence: predict → execute → inspect → vary one input → test failure → implement → defend. All displayed outputs are expected outputs. Record your actual environment with `python --version` and `python -c "import zlib; print(zlib.ZLIB_VERSION, zlib.ZLIB_RUNTIME_VERSION)"`. Save each numbered demonstration as a separate script in a private scratch directory. No external packages, downloads, real data or paid services are required.

## 2. Binary-to-text encoding from first principles

### 2.1 Representation is not content

A byte has 256 possible values. A transport that accepts text may require a restricted alphabet rather than all possible byte values. Base64 maps arbitrary bytes to characters from a small ASCII alphabet. The recipient reverses the mapping to recover the exact bytes. The result is a representation of the input, not a secret and not necessarily human-readable content.

| Operation | What it does | What it does not establish |
|---|---|---|
| UTF-8 encoding | Maps Unicode text to bytes | A representation for arbitrary binary bytes as readable text |
| Base64 encoding | Maps bytes to a restricted ASCII alphabet | Secrecy, compression, validation of payload semantics |
| Lossless compression | Represents data more compactly when redundancy permits | Secrecy or guaranteed smaller output |
| Encryption | Protects confidentiality under an appropriate algorithm and key | Authentication unless an authenticated construction is used |
| Cryptographic hashing | Produces a digest of input | Reversible data recovery or proof of sender identity |
| Message authentication | Uses a trusted key or verification mechanism to establish integrity/authenticity | Confidentiality by itself |
| Serialization | Represents structured values for storage or transfer | Safe reconstruction of arbitrary executable objects |

For example, a text-only envelope may contain `base64(gzip(utf8(text)))`. The receiving side must apply the inverse operations in reverse order, under independently chosen limits. The format contract must specify the alphabet, compression wrapper, encoding, version and schema. Guessing the format from the bytes is not a substitute for that contract.

```text
Unicode string -> UTF-8 bytes -> compressed bytes -> Base64 ASCII bytes
      ^                ^                ^                    |
      |                |                |                    v
   decode          decompress       Base64 decode      transport
```

### 2.2 The 24-bit to four-symbol transformation

The standard Base64 alphabet consists of `A-Z`, `a-z`, `0-9`, `+` and `/`. There are 64 symbols, so each represents six bits. A block of three bytes is 24 bits, enough for four six-bit indices. A final incomplete block uses zero bits to finish the final symbol and `=` padding to complete the four-symbol group in the padded representation.

Work through the ASCII bytes `abc`:

| Byte | Decimal | Binary |
|---|---:|---|
| `a` | 97 | 01100001 |
| `b` | 98 | 01100010 |
| `c` | 99 | 01100011 |

```text
011000 010110 001001 100011
   24     22      9     35
    Y      W      J      j
```

The result is `YWJj`. For a one-byte tail `a`, the groups are `011000` and `010000`, indices 24 and 16, with two `=` symbols: `YQ==`. For two bytes `ab`, the final group is `001000`, index 8, with one `=`: `YWI=`.

For `n` input bytes, the length of standard padded Base64 without line breaks is `4 * ((n + 2) // 3)`. Each full block contributes four output characters. If n is zero, the result is zero. Otherwise overhead in bytes is encoded length minus n. For a large multiple of three, overhead is exactly one third, or about 33.33%. For small inputs it can be much larger. For 1,024 bytes, 342 groups produce 1,368 ASCII bytes, adding 344 bytes (33.59375%).

| Raw bytes | Encoded bytes | Padding count |
|---:|---:|---:|
| 0 | 0 | 0 |
| 1 | 4 | 2 |
| 2 | 4 | 1 |
| 3 | 4 | 0 |
| 4 | 8 | 2 |
| 1024 | 1368 | 2 |

There are 64 alphabet symbols but padding itself is not a data symbol. For protocols using unpadded Base64, the length rule and acceptance criteria differ; do not strip or invent padding without a specification. ASCII characters occupy one byte in ASCII and UTF-8, but a Python `str` can have a different internal memory footprint.

### 2.3 Python Base64 APIs

**Demo 1 — predict the representation and length.**

```python
import base64

for data in (b'', b'a', b'ab', b'abc', b'abcd'):
    encoded = base64.b64encode(data)
    print(len(data), encoded, len(encoded),
          base64.b64decode(encoded, validate=True) == data)
```

Expected output:

```text
0 b'' 0 True
1 b'YQ==' 4 True
2 b'YWI=' 4 True
3 b'YWJj' 4 True
4 b'YWJjZA==' 8 True
```

The result is `bytes`, not `str`. To place it into a JSON field, explicitly decode the Base64 bytes as ASCII; the receiving side can pass an ASCII-only string to `b64decode`. This does not decode the original binary payload as text. If it represents UTF-8 text, perform strict UTF-8 decoding after Base64 decoding and any decompression.

**Demo 2 — binary values and alphabet selection.**

```python
import base64

payload = bytes.fromhex('fbff')
standard = base64.b64encode(payload)
url = base64.urlsafe_b64encode(payload)
print(standard, url)
print(base64.b64decode(url, altchars=b'-_', validate=True).hex())
print(base64.b64encode('é'.encode('utf-8')).decode('ascii'))
```

Expected output:

```text
b'+/8=' b'-_8='
fbff
w6k=
```

`urlsafe_b64encode` replaces the two alphabet symbols that can be troublesome in URLs; it can still produce padding. URL-safe is not a security guarantee. `b64decode` with `altchars` can accept both sets of symbols, so strict URL-only acceptance requires a separate alphabet/canonical policy. The convenience `urlsafe_b64decode` does not expose `validate=True` in Python 3.13.

### 2.4 Malformed versus noncanonical input

A parser may accept multiple encodings for the same data. For a simple canonical standard Base64 field, the producer must emit the exact padded representation without extra whitespace. `validate=True` rejects many malformed values but does not guarantee canonical pad bits. Decode within a bounded input, then re-encode and compare with the original if the protocol requires canonical representation. This is not a signature check. Some legitimate protocols permit line breaks or unpadded encodings; use their own rules rather than this policy.

**Demo 3 — explicit acceptance policy.**

```python
import base64
import binascii

print(base64.b64decode(b'Y!Q=='))
for encoded in (b'Y!Q==', b'YQ', b'YR==', b'YQ=='):
    try:
        decoded = base64.b64decode(encoded, validate=True)
        print(encoded, 'canonical' if base64.b64encode(decoded) == encoded
              else 'noncanonical')
    except binascii.Error:
        print(encoded, 'invalid')
```

Expected output:

```text
b'a'
b'Y!Q==' invalid
b'YQ' invalid
b'YR==' noncanonical
b'YQ==' canonical
```

The `YR==` fixture has nonzero unused pad bits but decodes to the same byte in this runtime. That can matter when a representation is used as a cache key, compared for deduplication or signed as text. Do not silently canonicalize a signed representation before verification unless the signature protocol explicitly requires it.

Related APIs: `binascii` implements low-level binary/ASCII operations. `base64.b16encode`, `b32encode` and Base85 variants use other alphabets and overheads; they are not interchangeable with Base64. `codecs` offers binary transform codecs but their input/output types and formatting differ from ordinary UTF-8 codecs. Prefer explicit `base64` APIs for this contract. Legacy `base64.encode` and `decode` operate on file objects and the encoder inserts line breaks; use the matching protocol, not the no-newline length formula indiscriminately.

### 2.5 Streaming Base64 requires grouping

Encoding each arbitrary chunk separately can introduce padding in the middle of the concatenated result. A streaming encoder must retain up to two raw bytes between calls and pad only the final group. A decoder for a padded standard stream must retain incomplete four-symbol groups, reject invalid terminal data and enforce cumulative budgets. Do not simply concatenate independent padded encodings; those are separate messages if explicitly framed.

**Demo 4 — small trusted chunk encoder.**

```python
import base64

chunks = [b'a', b'bcde', b'f', b'g']
carry = b''
parts = []  # Tiny fixed fixture only; a real stream writes to a bounded sink.
for chunk in chunks:
    data = carry + chunk
    end = len(data) // 3 * 3
    parts.append(base64.b64encode(data[:end]))
    carry = data[end:]
parts.append(base64.b64encode(carry))
result = b''.join(parts)
print(result)
print(result == base64.b64encode(b'abcdefg'))
print(b''.join(base64.b64encode(x) for x in chunks) == result)
```

Expected output:

```text
b'YWJjZGVmZw=='
True
False
```

Notice that this is a grouping problem, not an encoding detector. In a real application cap each incoming chunk, total raw input and total encoded output. Do not accumulate all `parts` for an unbounded stream. This example is intentionally fixed and tiny. The independent exercise asks you to implement a strict streaming variant under explicit limits.

## 3. Compression from first principles

### 3.1 Redundancy and losslessness

Lossless compression enables exact recovery of the original byte sequence. For repetitive text, repeated substrings may be represented using references to previously seen bytes; frequent symbols can be represented with shorter codes. DEFLATE combines LZ77-style history references with Huffman coding. This is a conceptual explanation, not a full compressor specification. The compression library is responsible for the binary bitstream, block formats and coding tables.

A useful mental model is `ABCABCABC` → `ABC + repeat previous three bytes twice`. The real format does not literally store that English instruction; it uses binary encodings of literals, distances and lengths. The decoder reconstructs previous bytes as needed. Because every distinct input must be recoverable, not every possible input can be compressed to something shorter. Already-compressed or encrypted data often has little remaining exploitable redundancy. Small inputs may grow due to headers, trailers and coding overhead.

Lossy media compression may discard information to reduce size; that is not the objective here. Do not apply an image-quality analogy to lossless record transport. Verify equality of recovered bytes, not just visible similarity.

### 3.2 DEFLATE, zlib and gzip are not synonyms

| Format or component | Role | Wrapper information |
|---|---|---|
| DEFLATE | Compression bitstream format | Raw form has no outer format checksum |
| zlib wrapper | DEFLATE data with a compact envelope | Header and Adler-32 checksum |
| gzip member | DEFLATE data in a gzip envelope | Header, CRC-32, original size modulo 2^32 in trailer; optional metadata |
| ZIP/TAR archives | Containers or grouping formats | Different member and metadata semantics; later lesson owns extraction |

A gzip file may consist of multiple concatenated members. A single member is not an archive directory or a multi-record application message. The gzip header begins with `1f 8b`; this is a format hint, not proof of validity. The trailer size field is modulo 2^32, not a trusted allocation instruction. A decoder must validate actual output against its budget. A suffix such as `.gz` is not proof of format, authorization or integrity.

In Python the `zlib` module exposes compression-library operations. `gzip` builds higher-level gzip file interfaces around DEFLATE. Set the wrapper explicitly:

| Operation | zlib-wrapped | gzip-wrapped | Raw DEFLATE |
|---|---|---|---|
| `compressobj(wbits=...)` | 15 | 31 | -15 |
| `decompressobj(wbits=...)` | 15 | 31 | -15 |

The values 15, 31 and -15 are common explicit choices, not the complete set of legal options. With 15 history bits, the window can be 2^15 = 32,768 bytes; it is not a limit on the total stream output. The value 31 adds the gzip wrapper selection; it does not mean a 2^31-byte history. An automatic wrapper option exists for certain decompression APIs, but this lesson intentionally refuses format guessing. Raw DEFLATE lacks wrapper checksums; use only a protocol that supplies its own integrity/framing requirements.

### 3.3 Compression metrics and engineering costs

Define `N` as raw bytes and `C` as compressed bytes. For nonempty raw data and positive compressed size, we use these conventions throughout:

- Compressed fraction = C / N.
- Compression ratio = N / C (sometimes other systems use the inverse; always state convention).
- Savings percentage = 100 * (N - C) / N.
- Expansion during decompression = N / C, expressed as raw output per compressed input.

Example: 1,000 raw bytes become 250 compressed bytes. Ratio = 4:1, compressed fraction = 0.25, savings = 75%. If the compressed bytes are Base64-encoded, the envelope is `4 * ((250 + 2) // 3) = 336` ASCII bytes before any metadata. Savings relative to the raw data become 66.4%. If 10 raw bytes become 30 compressed bytes, savings are -200%; it grew by 200%. Empty input has no meaningful savings percentage or N/C compression benefit; handle it separately, never divide by zero.

**Demo 5 — trusted round trips and actual length comparison.**

```python
import base64
import gzip
import zlib

raw = b'abc'
print(base64.b64decode(base64.b64encode(raw), validate=True) == raw)
print(gzip.decompress(gzip.compress(raw, mtime=0)) == raw)
for data in (b'abc', b'ABCD' * 64):
    z = zlib.compress(data, level=6)
    g = gzip.compress(data, compresslevel=6, mtime=0)
    print('raw', len(data), 'base64', len(base64.b64encode(data)))
    print('zlib', len(z), 'gzip', len(g),
          zlib.decompress(z) == data, gzip.decompress(g) == data)
```

Expected output in the reference runtime (compressed lengths may vary with implementation):

```text
True
True
raw 3 base64 4
zlib 11 gzip 23 True True
raw 256 base64 344
zlib 15 gzip 27 True True
```

Use the actual lengths you observe to calculate metrics; do not claim the printed compressed sizes are a universal guarantee. For the 256-byte sample with 27 gzip bytes the ratio is about 9.48:1 and savings about 89.45%. Its Base64 representation after compression would occupy 36 bytes, before envelope overhead. Compare this against the 344 bytes for Base64 of uncompressed input. Neither measurement proves compression helps all input distributions.

Compression level is an engineering knob, typically 0–9 in these modules (zlib also supports -1 as a library default). Level zero still writes format overhead. Higher levels generally spend more effort seeking redundancy, but neither size nor speed differences are guaranteed for every fixture. Compression consumes CPU, native-library memory, buffers and possibly temporary disk. Use workload-specific measurement and explicit service constraints; do not optimize one metric at the expense of latency or reliability.

## 4. Integrity, corruption and trust boundaries

### 4.1 Checksums are useful but not authentication

A checksum helps detect accidental data corruption. Adler-32 and CRC-32 produce 32-bit values and can be updated incrementally. Neither is keyed, and an adversary can alter the data and recompute a matching checksum. A cryptographic digest can detect changes relative to a separately trusted expected digest; a hash delivered alongside a file by the same untrusted sender does not establish authenticity. A signature or HMAC under a correctly managed trust policy is a different mechanism. Do not invent an authentication protocol here; revisit the cryptographic utilities and security lessons.

**Demo 6 — checksums over multiple chunks.**

```python
import zlib

raw = b'123456789'
crc = zlib.crc32(raw)
a = zlib.adler32(raw)
print(f'{crc:08x}', f'{a:08x}')
print(zlib.crc32(raw[4:], zlib.crc32(raw[:4])) == crc)
print(zlib.adler32(raw[4:], zlib.adler32(raw[:4])) == a)
```

Expected output:

```text
cbf43926 091e01de
True
True
```

A successful checksum comparison means the applicable checksum agrees, not that the bytes belong to the expected user or schema. A decompressor may return prefix bytes before it has seen the trailer; downstream publication must wait for completion if the contract is atomic. Do not treat an exception during final trailer validation as a recoverable success with a partial output.

### 4.2 Failure categories

| Symptom | Potential cause | Correct response |
|---|---|---|
| `binascii.Error` | Invalid alphabet/padding | Reject under strict Base64 contract |
| `zlib.error` | Wrapper mismatch, corruption, invalid compressed data, missing dictionary | Reject; do not retry with guessed wrappers |
| `eof` false at transport end | Missing compressed end marker/trailer | Reject as incomplete |
| `unused_data` nonempty | Bytes following end of first stream | Reject under single-stream contract; explicit multi-member policy required otherwise |
| `unconsumed_tail` nonempty | Output limit prevented all input consumption | Re-feed it before reading fresh data if continuing |
| `gzip.BadGzipFile`, `EOFError`, `zlib.error` | Invalid gzip header/body/trailer or premature end | Treat as failure, discard staged output |
| `UnicodeDecodeError` after decompression | Payload is not valid declared text | Reject text field; compressed bytes could still be valid |
| Output limit reached | Expansion exceeds policy | Reject before committing oversized output |

These categories are not always uniquely diagnosable by exception type. Error text can differ by runtime. Log stable failure categories and safe counters rather than attacker-controlled raw bytes. Do not retry deterministic malformed input indefinitely. Retry transient transport failures only with explicit bounded policy and a new decoder state.

### 4.3 Decompression risks

Compressed input length is not an upper bound on expanded length. Even small compressed inputs can expand significantly. The correct defense is to count actual expanded bytes as they are produced; an advertised size or ratio is only a preliminary admission signal. Count input independently, restrict member count and nesting, bound record lengths and downstream buffers. Impose processing deadlines and native-memory limits at the execution boundary where necessary. A byte cap alone is not a CPU time guarantee. In adversarial compression contexts, mixing secrets with attacker-controlled input can also reveal information through compressed lengths. Keep secrets separate and avoid exposing such length-dependent behavior in sensitive contexts.

Do not run a resource-exhaustion experiment. In our lab, 33 harmless repeated bytes under a 32-byte output policy demonstrate exactly the rejection behavior we need. Later topic 10 owns archive path safety, extraction, nested members, total disk budgets and cleanup of partial extracted files.

## 5. Compression APIs and streaming state

### 5.1 One-shot APIs versus incremental APIs

`zlib.compress` and `gzip.compress` accept bytes-like data and return compressed bytes. `zlib.decompress` and `gzip.decompress` produce complete expanded bytes. These are convenient for small, trusted, fixed-size values, but the decompression call does not impose a total output limit. In particular, `zlib.decompress(..., bufsize=...)` sets an initial output buffer size, not a cap. Likewise `gzip.decompress` can handle concatenated members, which may be contrary to your application contract. Never use these as unbounded external-data loaders.

`compressobj` and `decompressobj` are stateful. A compressor may consume input without emitting much data until it finishes a block. A decompressor may need multiple input chunks to produce output. Read boundaries are not block boundaries. Maintain one object per logical stream and do not reuse a completed object for a new message.

**Demo 7 — incremental compression and ordinary trusted decoding.**

```python
import zlib

chunks = [b'ABCD', b'ABCD', b'ABCD']
c = zlib.compressobj(level=6, wbits=15)
encoded = b''.join(c.compress(x) for x in chunks) + c.flush(zlib.Z_FINISH)
d = zlib.decompressobj(wbits=15)
parts = [d.decompress(encoded[i:i+2]) for i in range(0, len(encoded), 2)]
print(b''.join(parts))
print(d.eof, d.unused_data == b'', d.unconsumed_tail == b'')
```

Expected output:

```text
b'ABCDABCDABCD'
True True True
```

This is a fixed, tiny known fixture. The calls without `max_length` are not a pattern for external input. `flush(Z_FINISH)` emits remaining compressed bytes and completes the compressor. `Z_SYNC_FLUSH` can make pending bytes available while retaining a live stream, at possible compression cost; it is not the end marker. File or transport flush is a different layer. The receiver cannot treat a flush as application message completion. The bounded decoder in §7 uses a positive output limit on every decompression call.

### 5.2 Decoder state and output limits

A decoder object exposes three separate indicators:

| Attribute | Meaning | Action |
|---|---|---|
| `eof` | Compressed stream's end reached | Require true before accepting a complete member |
| `unused_data` | Bytes after compressed end | Reject trailing bytes for a single-member contract |
| `unconsumed_tail` | Input not consumed because output limit was reached | Feed it again before reading more data |

The API `decompress(chunk, max_length=k)` returns at most k expanded bytes when k is positive. Zero means unlimited, not zero output. If k equals your remaining allowance and exactly k bytes are returned, you cannot tell whether more output is pending just from that length. You need to continue with an allowance that can detect one extra byte, not switch to `max_length=0`. `decompressobj.flush(length)` does not impose a hard maximum; length is an initial buffer allocation. Do not use it to finish a bounded decoder. Instead, process with positive limits, re-feed tails, drain if a call fills its requested limit, and require `eof`. The end marker and wrapper checksum must be validated before acceptance.

**Demo 8 — explicit limit and tail.**

```python
import zlib

raw = b'X' * 24
packed = zlib.compress(raw)
d = zlib.decompressobj()
first = d.decompress(packed, max_length=5)
print(first, len(first), d.eof)
print(bool(d.unconsumed_tail))
rest = d.decompress(d.unconsumed_tail, max_length=24)
print(len(rest), first + rest == raw, d.eof)
```

Expected output in the reference runtime:

```text
b'XXXXX' 5 False
True
19 True True
```

The second call is appropriate for this known fixture, but the guided algorithm never gives away an arbitrary allowance. A real budget must be reduced by already accepted output. If a call produces more than the remaining budget, reject without writing that fragment. Keep decoder state local to the current stream.

### 5.3 Truncation, corruption and concatenation

**Demo 9 — three different end conditions.**

```python
import gzip
import zlib

member = gzip.compress(b'abc', mtime=0)
for sample in (member, member[:-1], member + b'!'):
    d = zlib.decompressobj(wbits=31)
    output = d.decompress(sample, max_length=10)
    print(output, d.eof, d.unused_data)
print(gzip.decompress(member + member))
bad = bytearray(member)
bad[-8] ^= 1  # Flip one bit of the CRC field in this trusted fixture.
try:
    gzip.decompress(bytes(bad))
except gzip.BadGzipFile:
    print('checksum rejected')
```

Expected output:

```text
b'abc' True b''
b'abc' False b''
b'abc' True b'!'
b'abcabc'
checksum rejected
```

The missing final byte still allows the raw text to be produced in this example; the lack of `eof` is decisive. `gzip.decompress` supports concatenated members, while the guided algorithm explicitly accepts exactly one. Some gzip readers accept certain padding; this teaching contract rejects every trailing byte, even zero padding. It is intentionally stricter than a general gzip utility. Do not reinterpret a rejected input under another wrapper. Corruption errors may be raised at any point, including late in the trailer.

## 6. Gzip file wrappers and resource ownership

A gzip file wrapper transparently translates reads and writes between compressed and uncompressed bytes. Use `gzip.open(path, 'wb')` or `'rb'` for binary content. Text modes (`'wt'`, `'rt'`) add a text layer; specify `encoding='utf-8'` and `errors='strict'`. The text layer manages split UTF-8 characters, but it does not enforce a record-size policy. Reading an entire unknown line can allocate too much. A text character count is not a compressed or raw byte budget.

**Demo 10 — bounded trusted file workflow and cleanup.**

```python
import gzip
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    p = Path(directory) / 'fixture.gz'
    with gzip.open(p, 'xb') as f:
        f.write(b'ABCD' * 8)
    total = 0
    with gzip.open(p, 'rb') as f:
        while True:
            piece = f.read(min(5, 32 - total + 1))
            if not piece:
                break
            if total + len(piece) > 32:
                raise ValueError('expanded byte limit')
            total += len(piece)
    print(total, p.exists())
print(p.exists())
```

Expected output:

```text
32 True
False
```

The source is self-generated and bounded. This wrapper example limits the application-visible output bytes, not necessarily internal read-ahead, compressed input or member count. For an external one-member contract, use the lower-level staged reader in §7. With a supplied `fileobj`, `gzip.GzipFile.close()` does not close the original object; the owner must close that object separately. With a filename opened by the wrapper, the wrapper manages its own underlying handle. Closing a writer completes the gzip trailer; do not attempt to consume the still-incomplete file as a complete fixture.

**Demo 11 — nested file wrappers and explicit text mode.**

```python
import gzip
import io
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / 'message.gz'
    with gzip.open(path, 'xt', encoding='utf-8', errors='strict', newline='\n') as f:
        f.write('বাংলা\né🙂\n')
    with gzip.open(path, 'rt', encoding='utf-8', errors='strict', newline='') as f:
        print(repr(f.read()))  # Known tiny local fixture only.
    with io.BytesIO() as backing:
        with gzip.GzipFile(fileobj=backing, mode='wb', mtime=0, filename='') as g:
            g.write(b'abc')
        print(backing.closed, gzip.decompress(backing.getvalue()))
```

Expected output:

```text
'বাংলা\né🙂\n'
False b'abc'
```

Use `mtime=0` where available to remove time-dependent header variation. This does not guarantee identical compressed bytes across every Python/zlib version or compressor setting. Prefer round-trip equality and explicitly defined format fields over asserting an entire implementation-produced compressed stream. If reproducible artifacts need byte identity, record encoder version, parameters, timestamp and header policy, then test that requirement directly.

## 7. Guided practical implementation — Bounded Single-Stream Decoder

### 7.1 Problem and data contract

Design a component that accepts a **blocking, finite binary stream** controlled by the caller, with an explicit wrapper (`gzip` or `zlib`). It may return expanded bytes to a consumer only after the first and only stream has ended successfully and the source reports EOF. It must avoid buffering the whole expanded stream in a Python bytes object. It stages output in a private temporary file and yields a readable handle only after successful validation. The handle is valid only inside the context manager; the source remains caller-owned.

| Item | Contract |
|---|---|
| Input | Blocking `.read(n)` returns exact `bytes`, at most n; empty bytes means EOF |
| Wrapper | Exactly `gzip` or `zlib`; no auto-detection or raw format |
| Compressed budget | Default 128 bytes; caller may select 1–4096 bytes |
| Expanded budget | Default 64 bytes; caller may select 0–4096 bytes |
| Read chunk | Default 7 bytes; configurable 1–64 |
| Output fragment | Maximum 16 bytes returned per decompressor call (or remaining + 1 if smaller) |
| Member count | Exactly one; any trailing bytes or concatenated member rejected |
| Empty content | Valid compressed empty stream accepted even with output budget 0; empty transport rejected |
| Output | Private staged binary stream rewound to offset 0 and byte counters; no externally visible file path |
| Failure | `StreamError` with stable category for format/budget failures, `ValueError` for bad options, I/O failures propagate |
| Time | Finite blocking source assumed; no hard deadline or OS memory quota implemented |

This is an educational bounded component, not a general network service or production-grade hostile-input sandbox. The byte limits and strict one-member policy are design decisions, not gzip-format requirements. A blocking source can hang; a custom source can allocate before returning, violate `.read(n)`, or never reach EOF. The caller must control source behavior, apply external deadlines where needed and avoid arbitrary object callbacks at the trust boundary. The decompressor's internal native allocations are not constrained by its Python `max_length` result cap. Staging can fail due to I/O errors or storage exhaustion; no result is yielded on failure. The temporary file is not a guarantee of secure erasure or encrypted storage.

### 7.2 Design and invariants

```text
validate options -> create decoder and private staging file
  |
  v
read min(chunk size, compressed remaining + 1)
  | nonempty                                | EOF
  v                                         v
check input budget, reject trailing data   require decoder.eof
  |                                         |
  v                                         v
inflate with positive min(16, remaining+1) rewind and yield stage + counts
  |                                         |
  v                                         v
check actual bytes before writing           close stage on context exit
  |
  +-- end? reject unused_data; continue outer read to confirm EOF
  +-- unconsumed tail? re-feed before another input read
  +-- output hit fragment limit? attempt bounded drain
  +-- otherwise read more compressed bytes
```

Important invariants:

1. `0 <= total_in <= max_input` holds after each admitted read. A one-byte probe can detect overflow but is not admitted to the decoder.
2. `0 <= total_out <= max_output` holds after every staged write. One extra expanded byte can be produced for overflow detection but is never staged.
3. Every `decompress` call has `1 <= max_length <= 16`. Even when the remaining budget is zero, the limit is one, so there is no accidental unlimited expansion.
4. Re-feed `unconsumed_tail` before the next read. If a full output fragment was returned, use a bounded empty-input call when needed to drain possible buffered output.
5. Do not call a decoder after the end of its stream. Check later reads for trailing data separately. Reject premature EOF rather than calling unrestricted `flush()`.
6. Yield the staged result only when the format and wrapper checksum have been accepted, source EOF confirmed and budgets respected. This is format acceptance, not authentication or application-schema validation.

### 7.3 Implementation

**Demo 12 — save as `bounded_stream.py`.** Run it as a standalone script to verify the tiny demonstration. Keep this file for the next two examples. Read the code in stages: option validation, outer input loop, inner inflate loop, EOF and cleanup. The inner loop has a progress check when a nonempty tail does not change and no output is produced. A bounded input count and output limit constrain the amount of admitted data, not wall-clock execution.

```python
import io
import gzip
import zlib
from contextlib import contextmanager
from tempfile import TemporaryFile


class StreamError(ValueError):
    """A stream violates the documented acceptance policy."""


def checked_int(name, value, lo, hi):
    if type(value) is not int or not lo <= value <= hi:
        raise ValueError(f'{name} must be an int in [{lo}, {hi}]')
    return value


@contextmanager
def verified_stream(source, *, wrapper='gzip', max_input=128,
                    max_output=64, chunk_size=7):
    if type(wrapper) is not str or wrapper not in ('gzip', 'zlib'):
        raise ValueError('unsupported wrapper')
    checked_int('max_input', max_input, 1, 4096)
    checked_int('max_output', max_output, 0, 4096)
    checked_int('chunk_size', chunk_size, 1, 64)
    decoder = zlib.decompressobj(wbits=31 if wrapper == 'gzip' else 15)
    total_in = 0
    total_out = 0

    with TemporaryFile(mode='w+b') as stage:
        while True:
            request = min(chunk_size, max_input - total_in + 1)
            chunk = source.read(request)
            if type(chunk) is not bytes or len(chunk) > request:
                raise StreamError('source contract')
            if not chunk:
                break
            if total_in + len(chunk) > max_input:
                raise StreamError('input limit')
            total_in += len(chunk)
            if decoder.eof:
                raise StreamError('trailing data')

            pending = chunk
            while True:
                limit = min(16, max_output - total_out + 1)
                try:
                    expanded = decoder.decompress(pending, max_length=limit)
                except zlib.error as exc:
                    raise StreamError('invalid compressed stream') from exc
                if total_out + len(expanded) > max_output:
                    raise StreamError('output limit')
                if stage.write(expanded) != len(expanded):
                    raise OSError('short staging write')
                total_out += len(expanded)

                if decoder.eof:
                    if decoder.unused_data:
                        raise StreamError('trailing data')
                    break
                tail = decoder.unconsumed_tail
                if tail and tail == pending and not expanded:
                    raise StreamError('decoder stalled')
                pending = tail
                if not pending and len(expanded) < limit:
                    break
                # Re-feed tail, or drain buffered output with b'' if full.

        if not decoder.eof:
            raise StreamError('truncated stream')
        stage.seek(0)
        yield stage, total_in, total_out


if __name__ == '__main__':
    raw = b'ABCD' * 8
    fixture = gzip.compress(raw, mtime=0)
    with io.BytesIO(fixture) as source:
        with verified_stream(source, max_output=32) as (out, ni, no):
            print(out.read(4), no, ni == len(fixture))
            print(out.read() == raw[4:])  # Known tiny verified fixture.
        print(out.closed, not source.closed)
```

Expected output:

```text
b'ABCD' 32 True
True
True True
```

The function is decorated with `contextmanager`: calling it creates a context manager; entering the `with` runs the validation and decoding until `yield`. If an exception happens before yield, the consumer body never runs. The `with TemporaryFile` cleans up the stage whether decoding, consumer work or normal exit occurs. If a caller writes accepted content to another destination, transactional publication and rollback of that destination remain the caller's responsibility. The staged file is writable because of its creation mode; the consumer contract is read-only by convention, not an enforced capability. Do not pass it to untrusted code.

The implementation counts actual bytes instead of trusting headers. It does not return the entire raw value, so a consumer can read bounded chunks. In this lesson the temporary file stores at most 4096 bytes; a future system might stage to a quota-controlled storage area and commit only after validating the application record. A compressor/decompressor also has internal state; Python object overhead and OS page cache mean disk staging does not imply zero RAM usage.

**Demo 13 — consume only after verification, including a low-limit rejection. Save as `stream_demo.py`.**

```python
import gzip
import io
from bounded_stream import StreamError, verified_stream

fixture = gzip.compress(b'0123456789' * 3, mtime=0)
for cap in (30, 29):
    with io.BytesIO(fixture) as source:
        try:
            with verified_stream(source, max_output=cap, chunk_size=3) as (out, ni, no):
                observed = 0
                while True:
                    chunk = out.read(6)
                    if not chunk:
                        break
                    observed += len(chunk)
                print('accepted', cap, observed, no == observed)
        except StreamError as exc:
            print('rejected', cap, str(exc))
```

Expected output:

```text
accepted 30 30 True
rejected 29 output limit
```

Notice that the rejection path never enters the consumer body. The reader may have already produced some data into the private staging file, which is then closed. If you need to perform text decoding after verification, use the strict incremental decoder from topic 09 or a text wrapper, with a separate code-point and record budget. A valid gzip member containing invalid UTF-8 must still be rejected by a text contract.

## 8. Automated tests and independent verification

Tests must prove meaningful behavior. A round trip alone could miss an implementation that silently accepts trailing data, ignores limits or publishes a prefix. Use known expected bytes, independent fixtures, boundary cases and failure conditions. The following tests use only controlled fixtures and the same small budgets. They never execute downloaded data. Do not delete, weaken or mock away the core validation in order to pass tests.

**Demo 14 — save as `test_bounded_stream.py` next to `bounded_stream.py`.**

```python
import gzip
import io
import unittest
import zlib
from bounded_stream import StreamError, verified_stream


def fixture(raw=b'abc', wrapper='gzip'):
    return (gzip.compress(raw, mtime=0) if wrapper == 'gzip'
            else zlib.compress(raw))


def read_verified(blob, **kwargs):
    with io.BytesIO(blob) as source:
        with verified_stream(source, **kwargs) as (out, ni, no):
            return out.read(), ni, no  # Tests use bounded local fixtures.


class ShortReader(io.BytesIO):
    def read(self, n=-1):
        return super().read(min(n, 1))


class BadReader:
    def read(self, n):
        return b'x' * (n + 1)


class StreamTests(unittest.TestCase):
    def test_wrappers(self):
        for wrapper in ('gzip', 'zlib'):
            with self.subTest(wrapper=wrapper):
                blob = fixture(b'abc', wrapper)
                self.assertEqual(read_verified(blob, wrapper=wrapper),
                                 (b'abc', len(blob), 3))

    def test_chunk_sizes_and_tails(self):
        raw = b'ABCD' * 16
        for size in (1, 2, 3, 7, 16, 64):
            with self.subTest(size=size):
                self.assertEqual(read_verified(fixture(raw), chunk_size=size)[0], raw)

    def test_short_reads(self):
        with ShortReader(fixture()) as source:
            with verified_stream(source, chunk_size=7) as (out, _, n):
                self.assertEqual((out.read(), n), (b'abc', 3))

    def test_empty_member(self):
        self.assertEqual(read_verified(fixture(b''), max_output=0)[0], b'')
        with self.assertRaisesRegex(StreamError, 'truncated'):
            read_verified(b'')

    def test_output_boundary(self):
        raw = b'x' * 33
        self.assertEqual(read_verified(fixture(raw), max_output=33)[0], raw)
        with self.assertRaisesRegex(StreamError, 'output limit'):
            read_verified(fixture(raw), max_output=32)
        with self.assertRaisesRegex(StreamError, 'output limit'):
            read_verified(fixture(b'x'), max_output=0)

    def test_input_boundary(self):
        blob = fixture()
        self.assertEqual(read_verified(blob, max_input=len(blob))[0], b'abc')
        with self.assertRaisesRegex(StreamError, 'input limit'):
            read_verified(blob, max_input=len(blob) - 1)

    def test_all_truncated_prefixes(self):
        for wrapper in ('gzip', 'zlib'):
            blob = fixture(b'abc', wrapper)
            for i in range(len(blob)):
                with self.subTest(wrapper=wrapper, prefix=i):
                    with self.assertRaises(StreamError):
                        read_verified(blob[:i], wrapper=wrapper)

    def test_corruption(self):
        bad = bytearray(fixture())
        bad[-8] ^= 1  # CRC field, not executable content.
        with self.assertRaisesRegex(StreamError, 'invalid compressed stream'):
            read_verified(bytes(bad))

    def test_trailing_bytes(self):
        for size in (1, 64):
            for extra in (b'!', b'\x00', fixture(b'def')):
                with self.subTest(size=size, extra=extra):
                    with self.assertRaisesRegex(StreamError, 'trailing data'):
                        read_verified(fixture() + extra, chunk_size=size)

    def test_wrong_wrapper(self):
        with self.assertRaisesRegex(StreamError, 'invalid compressed stream'):
            read_verified(fixture(wrapper='zlib'))

    def test_invalid_options(self):
        for kwargs in ({'wrapper': 'auto'}, {'max_input': 0},
                       {'max_output': -1}, {'chunk_size': 65},
                       {'max_output': True}, {'max_input': 4097}):
            with self.subTest(kwargs=kwargs):
                with self.assertRaises(ValueError):
                    read_verified(fixture(), **kwargs)

    def test_invalid_source(self):
        with self.assertRaisesRegex(StreamError, 'source contract'):
            with verified_stream(BadReader()):
                self.fail('invalid stream published')

    def test_rejection_not_published(self):
        entered = False
        with io.BytesIO(fixture()[:-1]) as source:
            with self.assertRaises(StreamError):
                with verified_stream(source):
                    entered = True
            self.assertFalse(source.closed)
        self.assertFalse(entered)

    def test_cleanup_when_consumer_raises(self):
        with io.BytesIO(fixture()) as source:
            with self.assertRaisesRegex(RuntimeError, 'consumer'):
                with verified_stream(source) as (out, _, _):
                    self.assertFalse(out.closed)
                    raise RuntimeError('consumer')
            self.assertTrue(out.closed)
            self.assertFalse(source.closed)


if __name__ == '__main__':
    unittest.main()
```

Run from your scratch directory:

```bash
python -m unittest -v test_bounded_stream
python -O -m unittest -v test_bounded_stream
```

Expected: 14 methods pass in each run (the number of subtests is larger than the method count). The test runner prints durations that vary. The optimized run helps reveal incorrect validation based on bare `assert` statements; it does not establish that all optimization-sensitive bugs are absent.

### 8.1 Why the tests matter

| Test target | Defect it should detect |
|---|---|
| Exact boundary vs one extra | Off-by-one budget; `max_length=0` accidentally unlimited |
| All truncated prefixes | Accepting raw output without valid compressed end |
| Short reads and varying chunks | Assuming read returns the requested count or equating chunks with blocks |
| Trailing and concatenated streams | Ignoring unused bytes or implicitly accepting multiple members |
| Corrupted CRC | Skipping format verification |
| Cleanup and consumer entry | Leaking private stage or publishing incomplete output |
| Wrong wrapper and invalid options | Implicit format guessing, invalid budget types and ranges |

For a controlled mutation test, copy the code to a separate scratch directory. Remove the final `eof` check in the copy, run the original tests and observe the failing methods. Restore it. Then remove the trailing-data check inside the `decoder.eof` branch, and observe the large-chunk trailing cases fail. Never run deliberate defects on external input. Record the test names that fail and rerun the unchanged tests after restoring the correct implementation. Passing mutation tests does not guarantee comprehensive coverage, only detection of those changes.

## 9. Engineering trade-offs and production-oriented design

### 9.1 Resource and complexity model

Use `N` for uncompressed bytes, `C` for compressed bytes, `B` for input chunk size, `K` for output fragment size, and `W` for decoder history size. Base64 visits a constant number of symbols per byte and has linear time and output length proportional to N. A chunked encoder needs only a small carry in addition to the current chunk and its output. A one-shot encoder materializes its whole output. Python object headers and copies add further overhead.

Compression runtime depends on the algorithm, data distribution, level, match search and implementation. Do not promise one universal running-time formula or a throughput figure from a toy fixture. A useful resource accounting model for decompression counts work done on input bytes, work reconstructing output bytes, internal decoding state, staging writes and validation. At a minimum, producing N bytes requires handling those bytes. A small C does not imply small CPU or storage cost. The staged reader keeps application-visible data fragments bounded by B and K, plus tail copies, fixed policy state and the decoder's native state. The stage itself consumes up to the accepted output budget in logical file bytes. OS caching, native libraries and allocator behavior can change actual RSS. Measure these separately later in the performance module.

In the guided example, B ≤ 64, K ≤ 16 and both admitted input and staged output ≤ 4096 bytes. For the defaults, total admitted input ≤ 128 and staged output ≤ 64. With ten concurrent default operations, the admitted input allowance totals 1,280 bytes and the staged output allowance totals 640 bytes. These are logical per-operation limits, not a 1,920-byte process-memory guarantee. A service must also bound concurrency, aggregate storage, in-flight request queues, CPU time, native memory and lifetime of stages. The system should stop admitting work when capacity is exhausted; backpressure or controlled rejection is better than accumulating an unbounded queue.

### 9.2 Choosing the right mechanism

| Requirement | Prefer | Reason / trade-off |
|---|---|---|
| Binary through text-only field | Base64 with explicit alphabet/padding | Interoperability; expansion cost |
| Small trusted internal blob | One-shot gzip/zlib | Simpler code; complete output allocation |
| Large controlled sequential file | Chunked gzip wrapper with explicit policies | Convenient file semantics; buffering and concatenation need consideration |
| Exactly one verified member | `decompressobj` with positive per-call and cumulative limits | More explicit state handling; more testing |
| Random access within compressed data | Indexed/block-oriented format chosen by system design | Ordinary stream compression may require decoding earlier bytes |
| Untrusted external data exchange | Documented data-only schema plus bounded parser | Compression or Base64 never replaces validation |
| Confidential or authenticated transport | Approved cryptographic protocol | Encoding and checksums are insufficient |

Prefer native binary transport when permitted: Base64 adds bytes and CPU and can force extra copies. Compress only if the transport and workload benefit. Record compressed and raw length independently. Do not assume a lower compression level always minimizes end-to-end latency: network savings and CPU time may interact. Conversely, a small wire representation can increase server memory and decompression latency. Use reproducible samples, compare equal settings and measure both compression and decompression time. Do not extrapolate from one tiny fixture.

### 9.3 Architecture and trust boundaries

```text
external byte envelope
    -> authorization / transport size limit / time budget
    -> explicit format contract (optional strict Base64)
    -> compressed input budget and single-member decoding
    -> staged raw bytes, checksum + EOF verified
    -> separate text decode / record framing / schema checks
    -> controlled publication or rejection
```

If Base64 is optional, determine that from a trusted protocol field, not by guessing. Maintain separate counters for encoded, compressed, decompressed and parsed units. For example, a 256-byte encoded limit does not establish a raw-data limit after decompression. A gzip checksum only covers the compressed member's applicable data integrity, not the provenance of a request. Never pass staged bytes to pickle, marshal or shelve at an external boundary. Authentication verification must follow the system's defined signing and encryption semantics; avoid designing ad hoc cryptography.

| Engineering domain | Illustrative use | Important boundary |
|---|---|---|
| Software/backend engineering | Binary attachments in JSON, compressed response bodies | Validate alphabet, envelope and request size |
| Data engineering | Compressed text ingestion and staging | Separate expansion, line length, schema and batch quotas |
| DevOps/SRE | Log rotation, transfer and diagnostics | Bound decompression and storage; observe failures without leaking content |
| ML engineering | Feature blobs and dataset files | Validate dtype, shape, length and artifact trust independently |
| MLOps | Compressed evaluation artifacts | Reproducible metadata, verified provenance, no unsafe object loading |
| Generative AI / agent systems | Binary tool outputs and text-only envelopes | Tool results are untrusted; avoid publishing partial or oversized content |
| AI infrastructure | Ingestion, network/storage cost trade-offs | Compare CPU cost, end-to-end latency, bytes and memory under realistic workloads |

Text token counts in a model are different from encoded bytes or compressed network bytes. Gzip may reduce transport size, but it does not inherently reduce the number of tokens a model consumes after decompression. Base64 embedded directly in a text prompt can increase token use. Use the provider's documented input representation and measure the relevant cost unit. Do not claim that compression reduces model inference cost without workload-specific evidence.

### 9.4 Operational evidence and resource budgets

A sensible result record includes wrapper, status, compressed bytes consumed, expanded bytes staged, failure category, runtime and configured caps. In a production service, measure elapsed durations with a monotonic clock; enforce deadlines at the I/O or worker boundary rather than relying on an after-the-fact elapsed check. A hard interruption of native code may require an isolated worker with OS-enforced quotas and cancellation. This lesson does not implement such isolation. Never include the complete raw or encoded payload in normal logs. Even synthetic error examples should use stable messages. For failures, counters should be explicitly marked partial if the full stream was not admitted. Never claim the full input length from a partial read.

## 10. Debugging and troubleshooting

Use a systematic approach instead of repeatedly changing settings until the error disappears:

1. Identify the representation and intended wrapper from the contract. Ask whether the input is Base64 text, compressed bytes, UTF-8 bytes or already decoded text.
2. Reproduce with a small self-generated known-answer fixture. Confirm byte lengths and, where useful, inspect a bounded hex prefix.
3. Verify the configured limits and input type. Predict which error occurs before running the code. A size error can precede a format error; the policy should document that precedence.
4. Inspect decoder state at a controlled boundary. Distinguish `eof`, `unused_data` and `unconsumed_tail`. Do not log the entire buffers.
5. Compare expected and observed results. If necessary vary one chunk size or cap at a time, preserving the original failing fixture.
6. Add a regression test, make the smallest correction and run the whole suite in ordinary and optimized mode. Keep original tests unchanged during mutations.

| Pitfall | Why it happens | Correction |
|---|---|---|
| Base64 is treated as encryption | Output looks unfamiliar | Anyone with the alphabet can recover data |
| Every chunk independently Base64-encoded | Padding appears in the middle | Preserve grouping or frame chunks as separate messages |
| `validate=True` alone treated as canonical | Unused pad bits can differ | Re-encode and compare when policy demands canonical form |
| Wrong `wbits` | Different wrapper contracts | Use explicit wrapper from trusted configuration |
| `max_length=0` at exact output cap | Zero means unlimited | Use positive remaining + 1 probe |
| `flush(length)` treated as output cap | It is an initial buffer size | Use bounded calls and `eof` verification |
| Output seems correct despite truncation | Prefix emitted before trailer | Require complete verified end |
| Dropping `unconsumed_tail` | Confuses pending input with trailing data | Re-feed pending input before fresh read |
| Stopping at first gzip EOF | Trailing bytes not checked | Confirm source EOF under single-member policy |
| `gzip.read(n)` assumed total memory limit | Internal buffering and read-ahead | Qualify visible limit; constrain input, output and resources separately |
| Text line exceeds memory budget | Line buffering separate from codec state | Bound records independently |
| Valid CRC assumed authenticated | Checksum is unkeyed | Use approved provenance/authentication policy |
| File wrapper closed but source remains open | Explicit file-object ownership differs | Close caller-owned handles separately |

Do not diagnose a failed external artifact by retrying arbitrary formats or suppressing errors. The stable error category is sufficient for a controlled rejection; detailed exception chains may be inspected privately with synthetic data.

## 11. Independent coding exercises (no complete solutions provided)

For each exercise, write the contract, expected output and at least one negative test before writing code. Run the test suite without AI assistance first. If you use an assistant after attempting the problem, verify every suggestion, reject unnecessary dependencies, explain every line, and reproduce a failing test independently. Keep test output and a short decision log. The input sizes are deliberately small and no external files are needed.

### Exercise 1 — Base64 length and canonical decoding (foundation)

Implement `canonical_b64(data)` that accepts exactly `bytes` in standard padded Base64, maximum 88 encoded bytes and maximum 64 decoded bytes. Reject whitespace, URL-only characters, missing padding and noncanonical pad bits; accept empty bytes. Do not silently change representation. Validate type and length before calling the decoder. Catch only the relevant decoding error. Re-encode and compare. Explain why 88 encoded bytes can represent up to 66 raw bytes and why the decoded limit remains necessary.

Known cases: `b'YQ=='` → `b'a'`; `b'YR=='`, `b'Y!Q=='`, `b'YQ'` → rejection; `b''` → empty. Test canonical encodings of 64 and 65 raw bytes and rejection of a 89-byte encoded value. Compute the expected lengths independently. Reject an input of type `str` according to this narrow exercise contract even though the general API accepts ASCII strings.

### Exercise 2 — Streaming Base64 with carry (intermediate)

Implement an encoder that consumes a finite sequence of exact bytes chunks (maximum 16 bytes per chunk and 64 bytes total), retains incomplete groups and emits padded standard Base64 only at finalization. You may collect output in a private bounded `bytearray` with an 88-byte cap. Reject an overlarge chunk before encoding, and reject an oversized aggregate. The empty chunk is an ordinary sequence element, not EOF; the end of the iterable defines EOF. Limit the number of chunks to 128, including empty chunks. Compare `b'a', b'bc', b'de'` with expected `b'YWJjZGU='`. Test all split points of a seven-byte fixture and explain why independently padded groups are not equivalent. Do not try to process an unbounded iterable.

### Exercise 3 — Compare representations and calculate costs (intermediate)

Create a table for three tiny fixtures: `b'abc'`, `b'ABCD' * 32`, `bytes(range(64))`. For each, compute raw, Base64, zlib and gzip lengths at levels 1 and 9. Report compression ratio and savings using the defined convention, not an undefined ratio for empty input. Verify all round trips on these trusted fixtures. Include the Base64-after-gzip length and separate it from raw Base64. Explain at least one trade-off without claiming benchmark results. Add an empty fixture and document how you represent undefined percentages. Record runtime and library versions; your output lengths may vary.

### Exercise 4 — Incremental gzip compression (intermediate)

Use `zlib.compressobj(wbits=31)` to create one gzip member from at most 64 total raw bytes in chunks of up to 8 bytes. Limit the number of chunks to 64, including empty chunks; cap staged compressed bytes at 128. Use `Z_FINISH` once and account for the final bytes. Do not silently emit multiple members. Verify using `verified_stream` with matching limits and an independently known raw fixture. Test a zero-length input and a 65-byte raw input rejection. Explain why an implementation that omits finalization is incorrect even if it emits a prefix. No network operations.

### Exercise 5 — Debug the bounded decoder (advanced)

Copy the guided decoder in a private scratch directory, never modifying the original. Introduce one controlled defect at a time: omit the final EOF requirement; ignore `unused_data`; then restore both. Write at least one independent test for each defect using a small fixture and record which original tests catch it. Design a test that accepts exactly 16, 32 and 64 expanded bytes and rejects one extra at each cap. Verify that the consumer body is not entered on rejection. Explain why simply setting a zero per-call limit at a full cap is unsafe; do not run an unlimited expansion experiment.

### Exercise 6 — Layered text intake (advanced)

Define an external field with standard canonical Base64 bytes, at most 172 encoded bytes, at most 128 compressed bytes, exactly one gzip member, at most 64 raw bytes, strict UTF-8 and NFC applied only to a designated text field. Preserve the original decoded text and derive normalized text separately. Implement a bounded wrapper around the earlier exercises and guided reader. Enforce a separate 128-byte normalized UTF-8 budget. Accept an empty text field only if encoded as a valid empty compressed member. Test the decomposed `e\u0301`, an invalid UTF-8 byte, truncated gzip and a noncanonical Base64 value. The final application record must not be returned until all stages succeed. Explain why 172 encoded bytes may represent 129 bytes, why compressed and expanded limits are distinct, and why normalization is not sanitization. Do not load serialized objects. Use only self-generated fixtures.

## 12. Practical mini-project — Compressed Text Intake Auditor

### 12.1 Scenario and requirements

You are building a small ingestion boundary for a synthetic multilingual text-export workflow. Each item has an identifier and a Base64-encoded single gzip member. The goal is to verify representations and budgets, not to implement an archive extractor or a real network service. Build this independently after the exercises. Reuse the guided decoder, but design your own intake, batch accounting and evidence reporting. The module's later Q1 parser is a different format and is not replaced by this mini-project.

| Contract | Requirement |
|---|---|
| Batch | At most 8 items; finite list of `(id, envelope)` pairs; IDs exact integers 1–8, unique |
| Envelope | Exact bytes; canonical standard padded Base64; ≤ 172 bytes per item |
| Compressed input | ≤ 128 bytes per item; one gzip member only |
| Expanded output | ≤ 32 bytes per item; ≤ 128 bytes across accepted items |
| Aggregate admission | ≤ 1,376 encoded bytes and ≤ 1,024 decoded compressed bytes across all admitted items, including rejected decompression attempts |
| Text | Strict UTF-8; preserve original and derive NFC for the text field; normalized UTF-8 ≤ 64 bytes per item |
| Empty text | Allowed only through a valid empty gzip member |
| Error | Stable categories `base64`, `compressed_limit`, `stream`, `output_limit`, `utf8`, `normalized_limit`, `aggregate`; no raw payload logged |
| Publication | Return accepted rows only after all per-item checks; rejected rows get ID and category only; do not overwrite external files |
| Resources | Private scratch files, bounded lists and explicit limits; no downloads, archives, network or unsafe deserialization |

Validate the batch shape, count, ID range and uniqueness before processing any items. The batch-level input-contract failure is separate from an item rejection. Count encoded bytes for admitted items before decoding and compressed bytes for admitted decoded envelopes before decompression; do not roll back those counters on item failure. Do not admit an over-limit item to the next stage. For expanded aggregate accounting, track accepted raw bytes and reserve the remaining allowance before decompression by using `min(32, remaining_aggregate)` as its output cap. If the cap is smaller because of the aggregate, an output-limit rejection maps to `aggregate`; otherwise it maps to `output_limit`. Failed rows do not publish accepted text. The normalized budget is separate from raw-byte accounting. These aggregate constraints bound admitted work in this toy design; a production system also needs independent time, attempt, native-memory and concurrent-work budgets, and may need to charge expanded work from rejected attempts rather than only successful rows.

The per-item error precedence is: validate envelope type and encoded budget; check canonical Base64; check compressed input budget; verify stream with output caps; strict UTF-8; normalize and check normalized budget; publish. An encoded or compressed aggregate-cap violation is classified as `aggregate`. With the current 8-item count and per-item input limits, the encoded and compressed aggregate maxima are redundant upper bounds; keep them explicit so future changes do not silently remove them. The supplied cases exercise the per-item limits and failure paths; test a separate small batch for the aggregate output limit.

### 12.2 Fixture specification (independent test oracles)

Construct envelopes only from tiny local values. Here `G(x)` means `gzip.compress(x, mtime=0)` and `B(x)` means standard padded Base64. The symbols are specifications, not Python implementations. Create the fixture bytes in your own test file.

| ID | Envelope construction | Expected outcome |
|---:|---|---|
| 1 | `B(G(b'abc'))` | Accepted; original and NFC `abc`; raw 3 bytes |
| 2 | `B(G('e\u0301'.encode('utf-8')))` | Accepted; original decomposed, NFC `é`; raw 3 bytes |
| 3 | `B(G(b''))` | Accepted; empty text; raw 0 bytes |
| 4 | `b'Y!Q=='` | Rejected `base64` |
| 5 | `B(G(b'abc')[:-1])` | Rejected `stream` |
| 6 | `B(G(b'x' * 33))` | Rejected `output_limit` |
| 7 | `B(G(b'\xff'))` | Rejected `utf8` |
| 8 | `B(G(b'a') + G(b'b'))` | Rejected `stream` |

Expected result: 3 accepted IDs (1, 2, 3), 5 rejected, accepted raw total 6 bytes and normalized UTF-8 total 5 bytes. Add a separate aggregate test with five 32-byte text items; four may be accepted (128 bytes), the fifth rejected as `aggregate`. A valid empty member may still be accepted when aggregate remaining is zero. Test exact encoded and compressed limits separately in your intake unit tests using tiny inert non-format bytes; no large expansion required. Generate a corruption test by flipping one checksum bit in a known fixture. Verify no accepted row exists for a corrupted or truncated input. Test duplicate IDs and oversize batch before admission. The expected results are not proof your implementation passes; run your own tests.

### 12.3 Deliverables and acceptance criteria

Create a learner-owned scratch repository (not new canonical curriculum files). Suggested implementation modules: `intake.py`, `test_intake.py`, a synthetic fixture generator and a short `README.md` containing setup, data contract, resource limits, test commands and decisions. Include a machine-readable or plain-text report with IDs, statuses, byte counts and categories, never raw rejected data. Include a reproducible run command, explicit expected output and separate observed output. Use standard library only and private temporary files. No external services.

Acceptance requires: all eight fixture classifications match, accepted raw and normalized byte totals match, five-item aggregate test rejects the fifth, invalid batch rejects before processing, checksum and terminal-state failures never publish a row, exact-cap cases succeed, over-cap cases fail before publication, and handles close on success and consumer exception. Use meaningful automated tests for each requirement and preserve them during code review. Demonstrate one mutation that tests catch. Provide a short analysis of which output units and memory allocations are not bounded by the application-visible byte counters. Explain how you would add production worker limits without claiming this project implements them.

## 13. Knowledge assessment and mastery gate

Answer without running examples first. Then verify predictions using a fresh tiny fixture.

1. Calculate standard padded Base64 length for 64 and 65 raw bytes, and explain the padding counts.
2. Explain why the `YWJj` representation of `abc` is reversible without a key.
3. Explain why `validate=True` may not establish canonical representation.
4. Given 256 raw bytes and 27 compressed bytes, compute ratio and savings. Explain why the same values cannot be guaranteed on another dataset.
5. Explain the roles of raw DEFLATE, zlib wrapper and gzip wrapper.
6. Explain the difference between `unconsumed_tail` and `unused_data` and when each must be handled.
7. Explain why an output fragment of exactly the remaining allowance is not proof of EOF, and why `max_length=0` is incorrect.
8. Explain how a truncated stream can produce all intended raw bytes yet be rejected.
9. Explain why a CRC match does not prove authenticity and why valid decompression cannot authorize unpickling.
10. Explain who closes the source, who closes the stage and when accepted content becomes visible.
11. Explain why 64 bytes of permitted output does not bound native library memory, processing duration or record-buffer size.
12. Design a new tiny failure fixture without constructing a malicious payload; predict the stable error category.

Selected self-checks: 64 and 65 raw bytes each encode to 88 bytes, with two and one padding symbols respectively; 256/27 ≈ 9.48 and savings ≈ 89.45%; a valid empty gzip member is not empty compressed input. Explain the other answers yourself and support them with experiments.

### 13.1 Independent mastery requirements

You may consider this lesson learned only after you can:

- Explain the format distinctions and derive the Base64 formula without AI.
- Implement the canonical Base64 check and a chunked compressor independently with positive limits and explicit finalization.
- Rebuild or explain each invariant of the staged reader without copying an answer blindly.
- Pass your own boundary, truncation, corruption and trailing-data tests in normal and optimized mode.
- Complete the mini-project and defend its rejection categories, cumulative budgets and cleanup policy.
- Review AI-generated suggestions critically, identify at least one implementation defect or unsupported claim and verify the correction using preserved tests. If you use no AI, perform the same critical review of your own code.

Keep an evidence record:

| Evidence | Your observed result |
|---|---|
| Python version, platform, zlib build/runtime versions | Pending |
| Source and fixture description, byte-budget settings | Pending |
| Demo predictions vs actual results | Pending |
| Test command, method names, expected and actual outcome | Pending |
| Mutation and regression test evidence | Pending |
| Mini-project fixture report and aggregate test | Pending |
| Independent code explanation and security limitations | Pending |
| Completion decision and remaining gaps | Pending |

Do not mark completion based on reading or copying this lesson alone. Expected results in examples are teaching oracles, not evidence of your execution.

## 14. Compatibility, scope boundaries and next topic

Python 3.13 is the baseline. The `wbits` keyword in one-shot `zlib.compress` is available from Python 3.11; the `max_length` keyword for `decompressobj.decompress` is supported in this baseline. Use explicit `mtime=0` in gzip one-shot examples to avoid relying on version-dependent defaults. Underlying zlib versions and platform file behavior can differ; confirm actual availability and record versions. The temporary-file approach avoids a named destination but does not guarantee encryption, secure erasure or identical OS behavior. The demonstrations are intentionally tiny, not throughput or memory benchmarks. No external packages are needed.

This lesson covers encoding and stream compression; it does not teach ZIP/TAR path validation, symlink handling, archive traversal, nested archive limits or production extraction. Those belong to `10-untrusted-archives-and-decompression-resource-limits.md`. More detailed cryptographic engineering belongs to later security material. Do not redesign the module's `Q1` binary project: magic `Q1`, unsigned 16-bit big-endian payload byte length, at most 64 payload bytes, strict UTF-8 and NFC only for the designated text field. Compression is a separate controlled fixture in the later project, not a change to Q1 framing. Topic 09 already owns text stream decoding; topic 08 owns memory mapping and actual performance measurement is deferred to the performance module.

**Next scheduled lesson:** [10-untrusted-archives-and-decompression-resource-limits.md](10-untrusted-archives-and-decompression-resource-limits.md). Complete the independent practice and record your gaps before advancing. The filename is topic 10 even though it is the ninth scheduled module file, because the original subcategory order is preserved.
