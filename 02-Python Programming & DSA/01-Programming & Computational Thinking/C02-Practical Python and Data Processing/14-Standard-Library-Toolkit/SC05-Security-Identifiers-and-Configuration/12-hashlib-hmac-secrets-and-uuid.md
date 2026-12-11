# Hashlib, HMAC, Secrets and UUID

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C02-Practical Python and Data Processing  
> **Module:** 14-Standard-Library-Toolkit  
> **Subcategory:** SC05-Security-Identifiers-and-Configuration  
> **File:** 12-hashlib-hmac-secrets-and-uuid.md  
> **Sequence:** 47/88 in category; 15/26 in module  
> **Baseline:** Python 3.13 (use a maintained patch release); standard library only  
> **Suggested study time:** 5–7 hours plus independent project practice; adjust after the diagnostic.

## 1. Purpose, scope and readiness

Imagine a data pipeline that writes a dataset snapshot, attaches an identifier to it, and hands the snapshot to a separate validation process. The validation process needs to know whether the bytes changed and whether the metadata really came from a component with an approved shared key. The service also needs unpredictable values for occasional access-token issuance. These are four different jobs. Choosing one convenient-looking string generator for all of them would create design errors.

You will learn to calculate and compare content digests, authenticate exact bytes with a secret key, generate unpredictable values using the operating system's randomness service, and create UUIDs for identity. You will also practice the negative skill: refusing to call something encrypted, authorized, private, or fresh when the mechanism cannot provide that guarantee.

This is practical standard-library programming, not a course in designing cryptographic primitives. Detailed byte layouts and encoding are revisited in Module 15; password storage belongs to Module 17. Full key-management infrastructure, digital signatures, TLS, authentication protocols, distributed replay prevention and threat modeling at enterprise scale are downstream. Do not deploy the educational artifact format as a new production cryptographic protocol.

### Prerequisite diagnostic

| Independent check | Required knowledge | Remediation |
|---|---|---|
| Explain why `'abc'` and `b'abc'` have different types; encode the former to UTF-8. | Text/binary boundary | Module 07; preview 15.01 |
| Read a small synthetic file using `with open(path, 'rb')`. | Binary reads and lifetime | 06.05, 07.01, 07.05 |
| Explain the difference between `==` and `is`. | Equality, identity | C01 expressions and objects |
| Write a function that rejects a Boolean when an exact integer is required. | Boundary validation | Module 06 |
| Explain why `assert` cannot be a runtime security guard. | Optimized execution | 06.08 |
| Predict why a seeded `random.Random(42)` is useful for reproducibility but not secret issuance. | Pseudorandom generators | 14.13 |
| Create a private `TemporaryDirectory` and construct a child `Path`. | Safe scratch storage | 14.09 and 14.17 |
| Explain why an existing database UNIQUE constraint is still useful with random IDs. | Relational constraints | 14.11 |

If you cannot encode text or safely read bytes, stop before the lab and revise those prerequisites. A short byte preview follows; the full binary representation chapter is not required before this introduction. Record actual readiness, not just whether you recognize a term.

### Learning outcomes

By the end, you should be able to explain integrity, message authenticity, confidentiality, authorization, freshness and identity independently; use SHA-256 incrementally and in one call; choose a trustworthy reference digest; calculate and verify HMAC-SHA-256 using `compare_digest`; generate secure tokens without exposing their contents; explain UUID versions and collision limits; authenticate a small immutable artifact envelope; enforce explicit byte and type limits; test tampering, wrong keys, malformed fields and replay limitations; and defend your design without assistance.

### Environment and safety contract

Use `python --version` (Windows: use `py -3.13` if installed). Check that the interpreter includes the standard modules. Create scratch scripts outside the curriculum tree. Do not name them `hashlib.py`, `hmac.py`, `secrets.py` or `uuid.py`: those names can shadow the standard library. Work entirely offline with synthetic data in private temporary directories. No packages, accounts, network requests, real tokens, passwords, personal identifiers, production datasets or existing application files are needed.

Keys in fixed test vectors and lab fixtures are PUBLIC training values. They provide no secrecy. The smoke demonstration creates a disposable key in memory and prints only verification outcomes. Never copy a training key into a service. Do not paste real keys, tokens, request headers or secret-bearing traces into an AI assistant. Never use ordinary `random` as a fallback if secure randomness fails. Do not assume Python can securely erase immutable bytes from process memory; minimize lifetime and access instead. All examples are independent except the named lab files. Output blocks describe expected results, not your own execution observations.

## 2. The security properties are different

A cryptographic hash is a deterministic mapping from arbitrary-length bytes to a fixed-size digest for a fixed-output algorithm. It has no secret parameter in its ordinary form. SHA-256 transforms an input into 256 output bits. Hashing is not designed to be reversed. Since infinitely many potential byte strings map to a finite set of outputs, collisions exist. Good cryptographic hashes make useful collisions computationally difficult to find, rather than impossible.

A message authentication code (MAC) uses a secret key and a message to produce a tag. HMAC is a standardized way to build a MAC from a cryptographic hash. Anyone with the shared key can calculate and verify tags. This checks integrity and origin within the group of key holders, not individual authorship. A public-key digital signature has a different trust model: signing and verification use distinct keys. We do not implement signatures here.

Encryption transforms plaintext into ciphertext using an encryption construction and a key. Decryption recovers the plaintext under the required conditions. Authenticated encryption protects confidentiality and message integrity together, but neither `hashlib` nor `hmac` alone provides that. Base64, hexadecimal and UUID strings are representations, not ciphertext.

A security token is an unpredictable value whose meaning comes from an authentication or authorization system. Random generation alone does not create that system. A UUID is an identifier intended for practical uniqueness; authorization is a separate policy checking whether a principal may perform an operation on the identified resource. A resource ID being hard to guess is not that policy.

| Requirement | Candidate mechanism | What is still required |
|---|---|---|
| Detect corruption of a snapshot | SHA-256 against trusted reference | Reliable source for the expected digest |
| Detect unauthorized message modification | HMAC-SHA-256 | Shared-key provisioning and protection, complete message framing |
| Hide data contents | Vetted authenticated encryption or secure transport | Correct key and nonce management |
| Identify a run | UUID4 plus UNIQUE constraint | Collision recovery, access checks |
| Generate a bearer token | `secrets.token_urlsafe(32)` | Server-side issuance, storage, expiration, revocation and verification |
| Store user passwords | Approved password-hashing design | Salt, tunable work factor, migration, review |
| Prevent duplicate authenticated requests | Authenticated request identity plus replay policy | Durable atomic deduplication or freshness protocol |
| Decide who can read a dataset | Authorization check | Principal identity, role/policy, resource context |

Consider a file and its adjacent `.sha256` file. If both are obtained from an unauthenticated location controlled by the same adversary, a matching hash proves only self-consistency. If the reference comes from a trusted release manifest, a match provides evidence that the observed bytes correspond to that reference, subject to cryptographic assumptions. The distinction is trust in the reference, not a different hashing command.

```text
                 trusted reference digest
                           |
observed bytes -> SHA-256 -> compare -> match / mismatch

trusted sender: key + exact bytes -> HMAC -> tag
receiver:       key + received bytes -> HMAC -> compare with received tag

identity:       UUID4 -> database ID -> independent authorization policy
randomness:     OS randomness -> secret token -> lifecycle-managed credential
```

Threat boundaries: an accidental bit flip, a party who can modify files, a party with a stolen shared key, and a party who can replay an authentic message are distinct cases. The HMAC design addresses unauthorized changes by an adversary without the key. It does not protect against a key holder, hiding the bytes, reusing an authentic message, or a compromised verifier. Establish these assumptions before discussing an algorithm.

## 3. Bytes, digest representations and `hashlib`

Computers hash bytes, not the appearance of text on a screen. UTF-8, UTF-16, line endings, BOMs, trailing whitespace and Unicode normalization can change the byte sequence without obviously changing what a reader sees. Unless a protocol defines canonicalization, preserve exact received bytes. Avoid text-mode file hashing, which can translate newlines or decode bytes. A Python `bytes` object is immutable; a `bytearray` is mutable. An API that accepts bytes-like buffers does not automatically take a durable snapshot of data being concurrently modified.

### Demonstration 1 — text and digest representation

Predict the output lengths first. Each raw byte is represented by two hexadecimal digits. The UTF-8 byte length of `é` is two, although it is one Python code point in this example.

```python
import hashlib

text = 'abc'
raw = text.encode('utf-8')
h = hashlib.sha256(raw)
print(h.hexdigest())
print(len(h.digest()), len(h.hexdigest()))
print(bytes.fromhex(h.hexdigest()) == h.digest())
print(len('é'), len('é'.encode('utf-8')))
```

Expected output:

```text
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
32 64
True
1 2
```

The first line is a known SHA-256 answer for the three ASCII bytes `61 62 63`. Do not confuse 64 hexadecimal characters with 64 bytes of cryptographic output. The raw digest can contain NUL bytes or bytes that cannot be decoded as UTF-8. `bytes.fromhex()` converts a representation back into digest bytes, not the original message. It tolerates some whitespace; an application requiring a strict wire format must validate before conversion.

### API reference

| API | Inputs and outputs | Contract / common error |
|---|---|---|
| `hashlib.sha256(data=b'')` | Bytes-like data → hash object | Passing `str` raises `TypeError`; encode explicitly |
| `hashlib.new(name, data=b'')` | Algorithm name, data → hash object | Unsupported name can raise `ValueError`; do not take unrestricted algorithm names from peers |
| `h.update(data)` | Bytes-like data → `None` | Adds bytes to existing state; does not replace previous input |
| `h.digest()` | No arguments → raw bytes | Fixed output for SHA-256, 32 bytes |
| `h.hexdigest()` | No arguments → hex string | Lowercase 64-character representation for SHA-256 |
| `h.copy()` | No arguments → independent hash state | Efficiently branch after common prefix |
| `h.name`, `h.digest_size`, `h.block_size` | Metadata | SHA-256 has 32-byte digest and 64-byte compression block |
| `hashlib.file_digest(fileobj, digest)` | Binary blocking file object and algorithm name or constructor/callable → digest object | Caller owns closure; file position/state must be considered unspecified afterward |
| `hashlib.algorithms_guaranteed`, `algorithms_available` | Sets of names | Available algorithms depend on build and providers; availability does not imply suitability |

The constructors also accept a keyword-only `usedforsecurity` argument in supported Python versions. Setting it to false declares a nonsecurity use; it is not a way to rehabilitate an insecure algorithm or bypass organizational cryptographic policy. SHA-256 is selected by the application in this lesson. SHA-512, SHA-3 and BLAKE2 also exist; output size and interoperability differ. SHAKE functions have caller-selected output length and different digest signatures. MD5 and SHA-1 have known collision weaknesses and are not suitable choices for new collision-resistant designs. Legacy protocols require a separately reviewed migration policy. A noncryptographic checksum such as CRC serves accidental-error detection, not attacker-resistant integrity. Python's built-in `hash()` serves hash-table lookup; its output is not a stable file digest or a password hash.

### Internal model: state and blocks

SHA-256 processes 64-byte blocks through a standardized compression procedure. Internally it maintains a fixed-size state; finalization incorporates padding and message length. Python exposes this as an updateable object. Applications should not implement block compression themselves. A digest request reflects all data supplied so far and does not consume the object; subsequent updates extend the message. Dividing an input into arbitrary I/O chunk sizes does not change the digest of their concatenation. Hashing the digest of each chunk and joining those digests is a different construction.

```text
raw bytes -> buffering / block processing -> internal state -> finalization -> 32-byte digest
              update(chunk 1), update(chunk 2), ...
```

In CPython, hashing may be backed by native cryptographic libraries or a bundled implementation. Python exposes a consistent interface, not a promise that every machine uses the same implementation or hardware acceleration. The documented CPython GIL release when hashing more than 2047 bytes in a single call is an implementation detail; it does not establish thread safety for a shared mutable hash object or guarantee faster threaded hashing. Use a separate state per logical input.

### Demonstration 2 — incremental state and copy

```python
import hashlib

h = hashlib.sha256()
h.update(b'a')
h.update(b'b')
branch = h.copy()
h.update(b'c')
branch.update(b'd')
print(h.digest() == hashlib.sha256(b'abc').digest())
print(branch.digest() == hashlib.sha256(b'abd').digest())
print(h.digest() == branch.digest())
print(h.digest_size, h.block_size)
```

Expected output:

```text
True
True
False
32 64
```

Trace: both objects share the state corresponding to `ab` immediately after `copy`; subsequent updates affect only their respective objects. In a data pipeline, common metadata prefixes sometimes make copying a digest state useful. Measure before adding this optimization; for short messages the added abstraction may be unnecessary.

### Demonstration 3 — byte-level changes

```python
import hashlib

items = [b'row\n', b'row\r\n', b'row', b'Row\n']
print([len(item) for item in items])
print(len({hashlib.sha256(item).digest() for item in items}))
print(hashlib.sha256('é'.encode('utf-8')).digest() ==
      hashlib.sha256('e\u0301'.encode('utf-8')).digest())
```

Expected output:

```text
[4, 5, 3, 4]
4
False
```

These particular inputs have distinct digests; this is not a proof that SHA-256 never collides. Do not normalize Unicode or rewrite line endings after an external producer has computed a digest unless the agreed protocol explicitly requires it. A semantic checksum of parsed records and a byte-level checksum of a file are different specifications. The former needs a carefully versioned canonical encoding.

## 4. File integrity and streaming resource management

When a file is larger than memory, reading it all to compute a digest is unnecessary. For a stable regular file with N bytes and a bounded chunk size C, incremental hashing requires O(N) work and O(C) application buffer space plus constant-sized hash state. This assumes no accumulation of chunks, no entire-file buffering elsewhere, and a fixed-output algorithm. It does not promise an upper bound on disk I/O latency or total process memory. File size metadata can change between inspection and reading. A digest is evidence about the bytes that were read, not a guarantee that a pathname will later refer to the same bytes.

### Demonstration 4 — fixed file and changed byte

The trusted reference for this experiment is the fixed literal `b'abc'` in the program, not a digest provided alongside the candidate file. Read only a temporary file created by the same program.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import hashlib
import hmac


def file_sha256(path):
    state = hashlib.sha256()
    with path.open('rb') as stream:
        for chunk in iter(lambda: stream.read(4096), b''):
            state.update(chunk)
    return state.digest()


expected = hashlib.sha256(b'abc').digest()
with TemporaryDirectory() as scratch:
    path = Path(scratch) / 'snapshot.bin'
    path.write_bytes(b'abc')
    print(hmac.compare_digest(file_sha256(path), expected))
    path.write_bytes(b'abd')
    print(hmac.compare_digest(file_sha256(path), expected))
```

Expected output:

```text
True
False
```

The two-argument form of `iter(callable, sentinel)` repeatedly calls the supplied function and ends when the returned object equals the sentinel. A blocking regular file returns `b''` at end of file. An empty file is valid input: the loop performs no updates, and SHA-256 still returns a digest. Use a positive, bounded chunk size. A zero-size read can incorrectly look like EOF. `with` closes the file on normal return and exceptions. Never treat `OSError` as if it means an empty valid file.

### Demonstration 5 — file_digest and ownership

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import hashlib

with TemporaryDirectory() as scratch:
    path = Path(scratch) / 'sample.bin'
    path.write_bytes(b'abc')
    with path.open('rb') as stream:
        result = hashlib.file_digest(stream, 'sha256')
    print(result.hexdigest())
    print(stream.closed)
```

Expected output:

```text
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
True
```

`file_digest` can use the underlying file descriptor directly. Open a fresh blocking binary stream, do not assume its cursor position afterward, and close it yourself. It is available from Python 3.11. The nonblocking-file behavior was corrected in Python 3.13.4; older implementations could include unexpected NUL bytes. This lesson deliberately uses only blocking regular files. The helper does not implement a maximum-size or time budget, so use explicit bounded reads when such limits are required.

### Demonstration 6 — bounded chunk consumption

```python
from io import BytesIO
import hashlib


def bounded_digest(stream, maximum):
    if type(maximum) is not int or not 0 <= maximum <= 65536:
        raise ValueError('invalid maximum')
    state = hashlib.sha256()
    count = 0
    while True:
        chunk = stream.read(min(4096, maximum - count + 1))
        if not chunk:
            return count, state.hexdigest()
        count += len(chunk)
        if count > maximum:
            raise ValueError('input exceeds maximum')
        state.update(chunk)


for raw in (b'', b'abc', b'abcd'):
    with BytesIO(raw) as stream:
        try:
            length, digest = bounded_digest(stream, 3)
            print(length, digest == hashlib.sha256(raw).hexdigest())
        except ValueError:
            print('too large')
```

Expected output:

```text
0 True
3 True
too large
```

The one-byte lookahead distinguishes exact-limit EOF from excess input; the function intentionally consumes at most one excess byte before raising. Its contract assumes normal blocking binary reads that honor the requested maximum. Caller owns stream closure. A stream with no EOF or a blocked read can still hang; limiting bytes is not a timeout. This demonstration is not a safe arbitrary-device reader. Do not point it at a FIFO, socket, sensitive file, or hostile filesystem. For a large live dataset, arrange an immutable snapshot or otherwise coordinate writers and readers. If the checked bytes will be consumed immediately, retaining a bounded immutable snapshot can avoid checking one pathname and reopening a different file later. That is the design chosen in the lab.

## 5. HMAC: message authenticity with a shared secret

A plain digest cannot prove the creator possessed a secret. A MAC is a tag computed with secret key material. HMAC combines the message and key using inner and outer hashing. With SHA-256 the result is 32 bytes. The construction first reduces an oversized key by hashing, pads the resulting key to the compression block size, and mixes it with two different fixed pads. Conceptually:

```text
K0 = normalized block-sized key
inner = SHA256((K0 XOR ipad) || message)
tag   = SHA256((K0 XOR opad) || inner)
```

Here `||` means byte concatenation and XOR combines corresponding bits; the inner pad is a repetition of byte `0x36`, and the outer pad a repetition of `0x5c`. The point of the nested construction is not just a second hash; it is a defined keyed design. Do not replace it with `sha256(key + message)`, `sha256(message + key)`, an XOR checksum or a homemade protocol. A naive prefix hash with some hash constructions can be vulnerable to length extension. Use the reviewed HMAC API rather than implementing primitives. The formula is for understanding the interface, not an implementation exercise.

### API reference

| API | Result and behavior |
|---|---|
| `hmac.new(key, msg=None, digestmod=...)` | New HMAC object. Key is bytes or bytearray; choose a fixed-output digest such as `'sha256'`. `digestmod` is required; pass by keyword if omitting message. |
| `hmac.digest(key, msg, 'sha256')` | One-shot raw tag; convenient when message fits in memory. |
| `mac.update(chunk)` | Incremental message input; returns `None`. |
| `mac.digest()` / `mac.hexdigest()` | Raw bytes / lower-case hexadecimal representation. |
| `mac.copy()` | Copy state after common prefix. |
| `hmac.compare_digest(a, b)` | Equality test designed to avoid content-dependent short circuiting; use compatible bytes-like operands or ASCII strings. |

Fixed-output hashes are necessary for the HMAC API; SHAKE is not appropriate here. One-shot HMAC may use an optimized implementation when an algorithm name supported by OpenSSL is supplied. For larger payloads, use `new()` and `update()` or a deliberately designed streaming verifier. Do not mix encoding representations between producer and verifier.

### Demonstration 7 — known-answer verification

The two fixed fixtures below are published HMAC-SHA-256 conformance test vectors. Both keys and messages are public and unsuitable for real use. Known answers detect misunderstandings in algorithm choice, encoding and API behavior better than comparing a function with itself.

```python
import hmac

vectors = [
    (bytes.fromhex('0b' * 20), b'Hi There',
     'b0344c61d8db38535ca8afceaf0bf12b881dc200c9833da726e9376c2e32cff7'),
    (b'Jefe', b'what do ya want for nothing?',
     '5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843'),
]
for key, message, expected in vectors:
    actual = hmac.digest(key, message, 'sha256')
    print(len(actual), hmac.compare_digest(actual, bytes.fromhex(expected)))
```

Expected output:

```text
32 True
32 True
```

These tests verify conformance for the particular inputs; they are not a cryptographic-strength evaluation. The key lengths reflect the published vectors, not a general recommendation for production key length.

### Demonstration 8 — message changes, wrong key and incremental HMAC

```python
import hmac

key = b'demo-key'  # PUBLIC fixture, never deploy
message = b'abc'
tag = hmac.digest(key, message, 'sha256')
state = hmac.new(key, digestmod='sha256')
state.update(b'a')
state.update(b'bc')
print(hmac.compare_digest(state.digest(), tag))
print(hmac.compare_digest(hmac.digest(key, b'abd', 'sha256'), tag))
print(hmac.compare_digest(hmac.digest(b'other-demo-key', message, 'sha256'), tag))
print(len(tag))
```

Expected output:

```text
True
False
False
32
```

A receiver computes the tag itself from the received bytes and its trusted key, then compares against the supplied tag. It never treats a sender-provided tag as evidence without recomputing it. Both parties need the same algorithm, bytes and key. A party with the key can generate a valid tag for any message, so HMAC is not nonrepudiation. Tags can normally travel with public messages; keys cannot. Do not expose tags in diagnostics when they act as credentials or can be replayed as part of a sensitive protocol.

### Secure comparison, strict formats, and error handling

Ordinary equality may return after the first differing byte, leaking information through timing in some environments. `compare_digest` is intended to reduce that specific risk. It is not a promise that the surrounding program executes in constant time: length and type checks, parsing, key lookup, I/O and error paths can leak other information. Validate public tag shape first, then compare same-length raw bytes using `compare_digest`. Do not use a substring check, prefix check, case-insensitive partial match, or numeric conversion that discards leading zeros. An invalid tag or failed verification must not release protected data. Do not log the key, received tag, calculated tag or raw private payload in errors. Uniform external failure handling is a separate protocol responsibility.

### Demonstration 9 — strict hex validation

```python
import re
import hmac


def parse_sha256_hex(value):
    if type(value) is not str or len(value) != 64:
        raise ValueError('invalid digest format')
    if re.fullmatch(r'[0-9a-f]{64}', value) is None:
        raise ValueError('invalid digest format')
    return bytes.fromhex(value)


expected = bytes(32)  # format fixture, not an actual message tag
for candidate in ('00' * 32, '01' * 32, '0' * 63, 'AA' * 32):
    try:
        print(hmac.compare_digest(parse_sha256_hex(candidate), expected))
    except ValueError:
        print('invalid format')
```

Expected output:

```text
True
False
invalid format
invalid format
```

The lower-case-only policy is a deliberate application contract. Uppercase hexadecimal is valid in other formats. Restricting the representation here makes a canonical form easy to test. The zero bytes in this fixture are merely a parser example, not proof of authentication.

## 6. Framing, replay and key lifecycle

Authenticating a payload while leaving important metadata unsigned may allow a valid payload to be associated with the wrong dataset, user or operation. Every field that changes the meaning or authority of an action must be covered by the agreed protocol. Avoid ambiguous concatenation of variable-length fields: `b'ab' + b'c'` equals `b'a' + b'bc'`. Even a perfect hash cannot distinguish identical byte strings. A defined serialization, fixed lengths or explicit length prefixes solve the ambiguity. JSON serialization is not automatically canonical; key ordering, number representation and Unicode escapes can change bytes. Verify exact wire bytes or use a reviewed canonicalization specification.

### Demonstration 10 — unambiguous teaching frame

```python
import hmac


def frame(a, b):
    return len(a).to_bytes(4, 'big') + a + len(b).to_bytes(4, 'big') + b


key = b'public-training-key'
print(b'ab' + b'c' == b'a' + b'bc')
print(frame(b'ab', b'c') == frame(b'a', b'bc'))
print(hmac.compare_digest(hmac.digest(key, frame(b'ab', b'c'), 'sha256'),
                          hmac.digest(key, frame(b'a', b'bc'), 'sha256')))
```

Expected output:

```text
True
False
False
```

Here four unsigned big-endian bytes encode each field length; this helper assumes inputs fit that range and does not implement application resource limits. The lab later uses bounded inputs, fixed-width metadata and a domain prefix to distinguish its artifact message from other protocol uses. Domain separation means the same bytes used for different purposes cannot silently have the same authenticated interpretation. It does not authorize key reuse across unrelated services; use purpose-specific keys.

**Replay:** A correct HMAC tag can verify every time the same message is submitted. UUID4 identifies the message but does not remember whether it has been processed. A receiver needs a separate, durable, atomic replay policy if repeat processing would be harmful. A timestamp alone is not enough: clocks disagree and a timestamp may still be within a valid window. A simple database UNIQUE constraint on authenticated operation IDs can be part of an idempotency design if the identity reservation and associated mutation share a transaction. See 14.20 for transaction ownership. Design retries carefully; rejecting every repeat may not be the desired behavior if a previous response was lost.

**Key lifecycle:** Use a high-quality secure generator for new symmetric key material, or obtain it from an approved secret-management system. Never embed live keys in code, config committed to a repository, command-line arguments, notebooks, examples, or logs. Limit access to relevant principals; protect storage and transport; rotate and revoke keys according to an approved policy. A real multi-key protocol includes a key identifier and version bound to the authenticated context, validates the key identifier against an allowlist, and defines migration and expiration. If a key leaks, deleting it from source code is not enough: revoke or rotate it, identify exposure and assess affected artifacts. HMAC protects messages only while its key is protected. Do not design a secret storage service in this lesson.

### Password storage boundary

Passwords are usually low-entropy, user-selected secrets. Ordinary SHA-256 is intentionally fast, allowing guesses to be checked quickly if a database of hashes is stolen. Adding a salt alone to a fast hash does not provide a tunable cost. A password-storage system needs a vetted password hashing algorithm (for example Argon2id where appropriate, or an approved scrypt/PBKDF2 deployment when required), a unique random salt, work-factor settings, versioning, and an upgrade policy. Salts are normally public; a separately managed pepper is secret. `hashlib.pbkdf2_hmac()` and `hashlib.scrypt()` exist, but their correct parameter selection and secure password verifier lifecycle belong to Module 17. Do not implement a raw SHA-256 password database, repeated custom hashing loop, or reversible password encryption scheme. A cryptographically random high-entropy token and a human password have different guessing risks and lifecycle requirements; do not conflate their storage policies.

## 7. The `secrets` module: cryptographic randomness

In 14.13 you used a local seeded pseudorandom generator for reproducible simulations. A deterministic simulation generator is the wrong tool for credentials. Secure generators derive unpredictable values from an operating-system cryptographic random facility. The system manages seeding and state; the application should not substitute timestamps, process IDs, a small integer seed or ordinary `random` when generating secrets. Output quality depends on the underlying platform and correct environment. `secrets` is the standard-library interface designed for security-sensitive random values.

| API | Return value | Typical boundary |
|---|---|---|
| `secrets.token_bytes(nbytes)` | `bytes` of requested length | Key or raw secret material; choose explicit positive size |
| `secrets.token_hex(nbytes)` | Hex string, twice as many characters | Text representation of random bytes |
| `secrets.token_urlsafe(nbytes)` | URL-safe Base64 text without padding | Token text; length is encoded length, not entropy |
| `secrets.randbelow(n)` | Integer in `[0,n)` | Positive upper bound; no modulo-biased custom selection |
| `secrets.randbits(k)` | Nonnegative integer from k random bits | Not necessarily k significant bits due to leading zeros |
| `secrets.choice(seq)` | One selected sequence element | Nonempty sequence |
| `secrets.compare_digest(a,b)` | Secure comparison helper | Same comparison considerations as HMAC |

For the lab, `token_bytes(32)` requests 256 random bits of key material. For a token, `token_urlsafe(32)` encodes 32 random bytes in 43 unpadded Base64 characters; `token_hex(32)` encodes them in 64 hex characters. Encoding does not increase entropy. Explicit length avoids depending on a library default that can change. A protocol must set an appropriate length based on threat model and standards; 32 bytes is our teaching choice, not an automatically correct setting for every protocol. A zero-length token is not a secret, even if a low-level API allows it.

### Demonstration 11 — inspect properties, never values

```python
import secrets
import re

key = secrets.token_bytes(32)
hex_token = secrets.token_hex(32)
url_token = secrets.token_urlsafe(32)
print(type(key).__name__, len(key))
print(len(hex_token), re.fullmatch(r'[0-9a-f]{64}', hex_token) is not None)
print(len(url_token), re.fullmatch(r'[A-Za-z0-9_-]{43}', url_token) is not None)
print(0 <= secrets.randbelow(10) < 10)
print(0 <= secrets.randbits(12) < 4096)
print(secrets.choice(('red', 'blue')) in ('red', 'blue'))
print(secrets.compare_digest(key, key))
```

Expected output (properties only):

```text
bytes 32
64 True
43 True
True
True
True
True
```

Do not assert that two independently generated values must differ: collision probability may be tiny but is not zero. Do not use a fixed sequence of expected random values, a chi-squared test with flaky pass/fail outcomes, or a sample of 100 tokens as evidence of cryptographic strength. Test shape, range, encoding and application lifecycle, and use deterministic injected fixtures for logic that must be repeatable. A generation failure must fail closed, not fall back to a weaker source.

### Token math and lifecycle

For a uniformly generated n-bit secret, a single independent blind guess succeeds with probability 1/2^n, assuming no disclosure, no weaknesses in generation and no information leakage. A 32-byte token contains 256 bits of random input. The number of possible values is 2^256, not 64^64 for a hex representation. If an attacker can try q guesses, a simple union bound gives success probability no more than q/2^n under those assumptions. These are mathematical models, not guarantees about a real credential system. A leaked token can be used directly regardless of its entropy. Rate limits, expiry, revocation, storage, transport protection, scope and audit controls still matter. Treat bearer tokens like passwords; possession can grant access. URL-safe is an encoding property, not a guarantee that placing the token in a URL is safe: logs, browser history and referrers can expose it.

## 8. UUIDs: identification, not authorization

A UUID is a 128-bit identifier usually displayed as 36 characters (32 hex digits plus four hyphens). Variant bits describe the layout; version bits describe how the remaining fields were constructed. `uuid.UUID` objects are immutable and expose byte, integer and string representations. Use consistent database representation and a uniqueness constraint. UUIDs can be generated without a central numeric sequence, but they are not mathematically guaranteed globally unique. They are normally treated as opaque IDs by clients.

| Version | Construction and use | Risk / Python availability |
|---|---|---|
| 1 | Time, clock sequence, node | Can reveal time and hardware-related data; 3.13 |
| 2 | DCE security layout | Not generated by stdlib API; not a teaching target |
| 3 | Namespace + name, MD5-based | Deterministic legacy identifier, not a secure digest; 3.13 |
| 4 | Random layout | 122 random bits with 6 fixed version/variant bits; 3.13 |
| 5 | Namespace + name, SHA-1-based | Deterministic mapping; not authentication or collision-resistant content hashing; 3.13 |
| 6 | Reordered time-based layout | Better time-order locality than v1, time/node privacy implications; generator added in 3.14 |
| 7 | Unix millisecond timestamp and remaining random/counter fields | Time-order locality, reveals approximate time; generator added in 3.14 |
| 8 | Application-defined layout | Not necessarily unpredictable or interoperable across custom schemes; generator added in 3.14 |

Python 3.13's documentation follows the earlier UUID specification for its available generators; the newer standard supersedes that specification and defines versions 6–8. Do not import `uuid7()` in a 3.13 lesson. Python 3.14 adds generators for 6, 7 and 8; `uuid8()` defaults are not guaranteed cryptographic randomness. UUID7 ordering does not establish causal order across hosts. Even UUID4 does not provide access control or anonymity; database associations can reveal who owns an ID. `UUID.is_safe` refers to platform generation synchronization, not secrecy or suitability as a credential.

### Demonstration 12 — UUID4 and representations

```python
import uuid

value = uuid.uuid4()
print(value.version, value.variant == uuid.RFC_4122)
print(len(str(value)), len(value.hex), len(value.bytes))
print(uuid.UUID(str(value)) == value)
print(uuid.UUID(bytes=value.bytes) == value)
print(uuid.UUID(int=value.int) == value)
```

Expected output (properties only):

```text
4 True
36 32 16
True
True
True
```

`uuid.uuid4()` generates a random version-4 identifier. A `UUID` constructor parses a representation; supplying `version=4` can overwrite version and variant bits. Do not use it when validating whether received bits were already correct. The constructor accepts multiple spellings, including unhyphenated text; if an application needs one canonical form, parse then require `str(parsed) == original` and the required version/variant. Validate length before parsing an untrusted string. `.bytes_le` uses a different field-byte ordering from `.bytes`; do not mix them in a protocol.

### Demonstration 13 — deterministic names and namespaces

```python
import uuid

first = uuid.uuid5(uuid.NAMESPACE_DNS, 'dataset.example')
repeat = uuid.uuid5(uuid.NAMESPACE_DNS, 'dataset.example')
other = uuid.uuid5(uuid.NAMESPACE_URL, 'dataset.example')
print(first.version)
print(first == repeat)
print(first == other)
print(first == uuid.uuid5(uuid.NAMESPACE_DNS, 'Dataset.example'))
```

Expected output:

```text
5
True
False
False
```

A namespace is part of the identity mapping. Same namespace plus exact name bytes yields the same identifier. Choosing a namespace and defining name normalization are application decisions. For these particular different inputs the IDs differ; collisions remain possible. A deterministic ID can support stable references across ingestion reruns, but if the input domain is predictable, anyone can calculate candidate IDs. Never map sensitive personal data to UUID5 and claim that it has been anonymized. UUID1 may contain a real hardware-related node identifier; this lesson avoids generating it on the learner's host. If order matters, store an explicit timestamp or sequence with the record; do not infer creation chronology from UUID4 string order.

### Collision intuition

For independent uniformly random UUID4s, there are 2^122 possible layouts. The approximate probability of any collision among n IDs, when the probability is small, is n(n-1)/(2 × 2^122). This follows by counting the n(n-1)/2 unordered pairs and using the per-pair probability 1/2^122. A union bound gives that same expression as an upper bound. For one million IDs the bound is approximately 9.4 × 10^-26. It assumes a properly functioning uniform generator and independent draws; software defects, copied fixtures or a compromised generator violate the assumptions. A unique database constraint catches an actual duplicate; decide how to retry or surface the failure. Do not remove uniqueness checks because the theoretical probability is small.

For an idealized 256-bit hash, generic collision search is associated with the birthday scale of roughly 2^128 operations, whereas finding a preimage for a specified digest is associated with roughly 2^256. These are idealized complexity scales, not assertions that all implementations or protocols achieve them. A matching hash is strong evidence under the assumptions, not logical proof of identical input. A full MAC tag and a raw hash digest have different security models; avoid inferring one from the other's collision calculation.

## 9. Engineering selection, complexity and performance

| Operation | Typical application cost model | Design constraint |
|---|---|---|
| Hash in-memory n-byte message | O(n) hashing work; input already occupies O(n) | Avoid accidental extra full copies |
| Incremental file hash | O(n) work; O(chunk size) explicit buffer | File stability, read failure and byte budget |
| HMAC of bounded message | O(n) work plus fixed hashing/key setup | Key protection and complete authenticated frame |
| Compare fixed-size tags | Bounded 32-byte work for SHA-256 tags | Not end-to-end constant-time guarantee |
| Generate k random bytes | Work and result space grow with k | Platform entropy service, bounded requested size |
| UUID4 | Fixed-width operation/result | Uniqueness constraint and separate access checks |
| UUID5 of n-byte name | O(n) hash/encoding work | Stable namespace, name contract, privacy |
| Verify then retain bounded snapshot | O(n) work and O(n) retained bytes | Use exact checked bytes, strict upper limit |

Memory depends on implementation and upstream retention. A file hash cannot stop an infinite source by itself; a parser may allocate before a validation function gets the result. Do not confuse hashing throughput with end-to-end service latency. In a local ingestion service, I/O and serialization may dominate. Measure on representative data, avoid repeated hashing of a growing prefix from scratch, and never weaken the algorithm or truncate a tag just to improve a microbenchmark.

### Demonstration 14 — compare chunked and one-shot hashing

This experiment hashes the same preconstructed 65,536 bytes. It excludes file I/O and input construction. `perf_counter_ns` measures elapsed time, not CPU cycles; record local values and never hardcode expected timings.

```python
import hashlib
from time import perf_counter_ns

payload = b'0123456789abcdef' * 4096


def one_shot():
    return hashlib.sha256(payload).digest()


def chunked():
    state = hashlib.sha256()
    for offset in range(0, len(payload), 4096):
        state.update(payload[offset:offset + 4096])
    return state.digest()


expected = one_shot()
for function in (one_shot, chunked):
    start = perf_counter_ns()
    for _ in range(30):
        result = function()
    elapsed = perf_counter_ns() - start
    print(function.__name__, result == expected, elapsed >= 0)
    print('ns for 30 calls:', elapsed)
```

Expected properties: both named operations report `True True`; two nonnegative measured durations follow. Neither implementation is promised to win. Slicing in the chunked function makes temporary copies; a real file-streaming experiment would use a bounded buffer and not retain the full source. Repeat the run on your machine, compare equal workloads, note Python version and input size, and report variability. Do not compare total memory here because both functions share the already materialized payload. Profiling process memory, native allocation and side-channel testing require different instrumentation.

## 10. Guided practical lab — authenticated local artifact snapshot

**Objective:** Build a bounded, immutable data snapshot with an identifier, length, digest and HMAC tag, then verify the exact snapshot before consuming it. This is a teaching envelope, not an interoperable security protocol or a replacement for authenticated encryption.

**Prerequisites:** Sections 2–8, basic dataclasses, functions, file reads, exception handling and `unittest`. A frozen dataclass restricts ordinary field reassignment; in this lab all fields are immutable strings or integers. It is not a sandbox for arbitrary Python objects. **Difficulty:** intermediate. **Tools:** Python 3.13, standard library, local scratch folder. **Time:** approximately 60–90 minutes. **Input:** a stable, private synthetic regular file and a 32-byte key supplied by a trusted caller. **Output:** an immutable verified `bytes` object or an explicit rejection; a manifest is metadata, not an authorization grant.

### Functional requirements and exact contract

| Field / parameter | Policy |
|---|---|
| `payload` | Exact immutable `bytes`; 0–65,536 bytes inclusive |
| `key` | Exact `bytes` of length 32; generation/provisioning owned by caller; validation cannot measure entropy |
| `artifact_id` | Canonical lowercase hyphenated UUID4 string (36 chars), standard variant |
| `size` | Exact `int`, not Boolean, 0–65,536 inclusive |
| `sha256` | Exactly 64 lowercase ASCII hex characters; SHA-256 of payload |
| `tag` | Exactly 64 lowercase ASCII hex characters; full HMAC-SHA-256 |
| `Manifest` | Frozen metadata object with the four fields above; no external dynamic deserialization |
| `read_snapshot(path)` | Trusted regular file in private scratch; reads no more than 65,537 bytes; raises on excess |
| `seal(payload,key,artifact_id)` | Validate before signing; return manifest; caller generates ID |
| `verify(payload,key,manifest)` | Invalid shape → `ValueError`; authenticating mismatch → `False`; valid match → `True` |
| `require_verified(...)` | Return same immutable payload on success; raise `VerificationError` on well-shaped mismatch; malformed input still raises `ValueError` |

No file paths come from the manifest. No algorithm negotiation, pickle, network communication, password processing, external key lookup, replay state, persistence or file overwrite is included. Expected errors may be caught at a trusted call boundary, not silently turned into a successful verification. Resource limits apply after the caller has obtained a value; parsing an arbitrary network message into Python objects is not covered. No arbitrary code/object execution is supported.

**Frame specification (version 1):**

```text
b'artifact-v1\x00' (12 bytes)
+ UUID bytes (16 bytes, network/big-endian representation)
+ declared size (8 unsigned big-endian bytes)
+ declared SHA-256 digest (32 bytes)
+ exact payload (0..65536 bytes)
```

The prefix is a fixed domain discriminator. Length fields and digest have fixed sizes, leaving the remaining bytes as the payload. The HMAC authenticates the entire frame, not just the payload or the checksum string. The manifest stores hex representations of digest/tag; convert back to raw bytes before using them. We verify the HMAC, then check size and independently recompute the content digest. Both metadata and content must agree. This explicit duplicate check is useful for a lesson about different security properties; a MAC over all relevant fields and payload already authenticates those fields as submitted, but an authorized producer can still make an inconsistent manifest. The checksum check enforces its semantic meaning. The tag is not included in the bytes used to compute itself.

### Decomposition and trace

```text
trusted file -> bounded read -> immutable snapshot
        producer: key + snapshot + UUID4 -> digest -> fixed frame -> HMAC -> manifest
        verifier: validate shape & bounds -> reconstruct frame -> verify HMAC
                  -> verify length -> verify digest -> return exact snapshot
```

Consider payload `b'abc'` and a fixed UUID4 `12345678-1234-4abc-8def-123456789abc`. Size is 3; digest has 32 bytes; frame length is 12+16+8+32+3 = 71 bytes. Changing to `b'abd'` leaves size unchanged but changes the authenticated frame. Changing only the identifier changes 16-byte metadata even if payload matches. Changing a declared digest invalidates the tag; a producer with the key could authenticate the incorrect digest, so the verifier checks the actual content digest too. A second verification of the same legitimate message will succeed; the verifier has no replay state.

### Step A — implementation

Save this complete block as `artifact_auth.py` in your scratch directory. Read through the validation functions first. Do not replace them with assertions, `isinstance(value, int)` for a strict integer field, or permissive parsing. Use the named constants rather than duplicating limits.

```python
import hashlib
import hmac
import re
import uuid
from dataclasses import dataclass
from pathlib import Path

MAX_BYTES = 65536
DOMAIN = b'artifact-v1\x00'
HEX64 = re.compile(r'[0-9a-f]{64}')


class VerificationError(ValueError):
    """Well-shaped artifact did not pass verification."""


@dataclass(frozen=True, slots=True)
class Manifest:
    artifact_id: str
    size: int
    sha256: str
    tag: str


def _check_payload(payload):
    if type(payload) is not bytes or len(payload) > MAX_BYTES:
        raise ValueError('invalid payload')


def _check_key(key):
    if type(key) is not bytes or len(key) != 32:
        raise ValueError('invalid key configuration')


def _parse_id(value):
    if type(value) is not str or len(value) != 36:
        raise ValueError('invalid artifact identifier')
    try:
        parsed = uuid.UUID(value)
    except ValueError:
        raise ValueError('invalid artifact identifier') from None
    if (str(parsed) != value or parsed.version != 4
            or parsed.variant != uuid.RFC_4122):
        raise ValueError('invalid artifact identifier')
    return parsed.bytes


def _parse_size(value):
    if type(value) is not int or not 0 <= value <= MAX_BYTES:
        raise ValueError('invalid declared size')
    return value.to_bytes(8, 'big')


def _parse_hex(value):
    if type(value) is not str or len(value) != 64:
        raise ValueError('invalid digest or tag format')
    if HEX64.fullmatch(value) is None:
        raise ValueError('invalid digest or tag format')
    return bytes.fromhex(value)


def _frame(id_bytes, size_bytes, digest_bytes, payload):
    return DOMAIN + id_bytes + size_bytes + digest_bytes + payload


def read_snapshot(path: Path) -> bytes:
    # Contract: a stable regular file in an authorized private directory.
    with path.open('rb') as stream:
        payload = stream.read(MAX_BYTES + 1)
    _check_payload(payload)
    return payload


def seal(payload: bytes, key: bytes, artifact_id: str) -> Manifest:
    _check_payload(payload)
    _check_key(key)
    id_bytes = _parse_id(artifact_id)
    size_bytes = _parse_size(len(payload))
    digest = hashlib.sha256(payload).digest()
    message = _frame(id_bytes, size_bytes, digest, payload)
    tag = hmac.digest(key, message, 'sha256')
    return Manifest(artifact_id, len(payload), digest.hex(), tag.hex())


def verify(payload: bytes, key: bytes, manifest: Manifest) -> bool:
    _check_payload(payload)
    _check_key(key)
    if type(manifest) is not Manifest:
        raise ValueError('invalid manifest')
    id_bytes = _parse_id(manifest.artifact_id)
    size_bytes = _parse_size(manifest.size)
    declared_digest = _parse_hex(manifest.sha256)
    supplied_tag = _parse_hex(manifest.tag)
    message = _frame(id_bytes, size_bytes, declared_digest, payload)
    expected_tag = hmac.digest(key, message, 'sha256')
    if not hmac.compare_digest(expected_tag, supplied_tag):
        return False
    if manifest.size != len(payload):
        return False
    actual_digest = hashlib.sha256(payload).digest()
    return hmac.compare_digest(actual_digest, declared_digest)


def require_verified(payload: bytes, key: bytes, manifest: Manifest) -> bytes:
    if not verify(payload, key, manifest):
        raise VerificationError('artifact verification failed')
    return payload
```

### Step B — run a real local smoke example

Save as `demo_artifact.py` beside the implementation. The disposable random key is not printed or saved. Verify the original bytes, change one byte in the synthetic file, reread it and observe rejection. Finally repeat the original verification and explain why replay is still accepted. Do not use a live artifact.

```python
import secrets
import uuid
from pathlib import Path
from tempfile import TemporaryDirectory
from artifact_auth import read_snapshot, seal, verify, require_verified

with TemporaryDirectory() as scratch:
    path = Path(scratch) / 'dataset.bin'
    path.write_bytes(b'abc')
    key = secrets.token_bytes(32)
    original = read_snapshot(path)
    manifest = seal(original, key, str(uuid.uuid4()))
    verified = require_verified(original, key, manifest)
    print('accepted:', verified == b'abc', manifest.size)
    path.write_bytes(b'abd')
    changed = read_snapshot(path)
    print('modified accepted:', verify(changed, key, manifest))
    print('replay accepted:', verify(original, key, manifest))
print('workspace removed:', not Path(scratch).exists())
```

Expected output:

```text
accepted: True 3
modified accepted: False
replay accepted: True
workspace removed: True
```

The output proves that this synthetic modified message was rejected and the previously verified bytes are still immutable in memory. It does not prove the on-disk file is still original. A consumer must use the returned `verified` snapshot, not reopen the pathname later and assume it has the same contents. If the next stage needs streaming large artifacts, arrange a trusted staging protocol and a bounded storage policy rather than simply removing `MAX_BYTES`.

### Step C — explain each decision before running tests

1. Why must validation happen before frame construction? A string of arbitrary length or a negative size could allocate large memory or produce a conversion error. Validation makes error policy explicit.
2. Why do we not pass `version=4` to `uuid.UUID()`? That would change received bits instead of validating them.
3. Why authenticate the declared checksum, size and ID? They affect the meaning and consistency of the artifact.
4. Why still compare the actual digest after the MAC passes? A legitimate signer can produce inconsistent metadata; the contract says the digest must describe these bytes.
5. Why use a temporary directory and read one bounded immutable snapshot? To control the experiment and avoid a second read of unchecked data. This is not proof against a concurrently malicious writer or a path-resolution attack.
6. Why is a fixed key in tests acceptable? The tests are synthetic conformance fixtures; the key is never used to protect real material. The smoke script exercises actual secure generation without publishing a value.
7. Why does replay pass? No database or state remembers processed IDs. A caller must decide replay/idempotency semantics.

## 11. Automated tests and verification method

Save the following block as `test_artifact_auth.py`. It uses a fixed **public test key**, two fixed UUID4-shaped identifiers, and only synthetic payloads. The test helper builds a reference frame using `struct.pack()` rather than importing the implementation's `_frame` function. This allows the suite to detect missing or reordered authenticated fields. It deliberately produces inconsistent-but-authenticated metadata to test semantic validation, not to defeat authentication. The helper is test-only and must never accept a live signing key or be exposed as a service.

```python
import hashlib
import hmac
import struct
import unittest
import uuid
from dataclasses import replace
from pathlib import Path
from tempfile import TemporaryDirectory
from artifact_auth import (
    Manifest, VerificationError, read_snapshot, seal, verify, require_verified,
)

KEY = bytes(range(32))  # PUBLIC test fixture
ID_A = '12345678-1234-4abc-8def-123456789abc'
ID_B = 'abcdefab-1234-4abc-8def-123456789abc'
LIMIT = 65536  # independent contract fixture


def reference_tag(payload, artifact_id, size, digest_hex):
    frame = struct.pack('>12s16sQ32s', b'artifact-v1\x00',
                        uuid.UUID(artifact_id).bytes, size,
                        bytes.fromhex(digest_hex)) + payload
    return hmac.new(KEY, frame, digestmod='sha256').hexdigest()


class ArtifactTests(unittest.TestCase):
    def setUp(self):
        self.payload = b'abc'
        self.manifest = seal(self.payload, KEY, ID_A)

    def test_known_digest_and_independent_frame(self):
        self.assertEqual(self.manifest.artifact_id, ID_A)
        self.assertEqual(self.manifest.size, 3)
        self.assertEqual(self.manifest.sha256,
            'ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad')
        self.assertEqual(self.manifest.tag, reference_tag(
            self.payload, ID_A, 3, self.manifest.sha256))
        self.assertTrue(verify(self.payload, KEY, self.manifest))
        self.assertIs(require_verified(self.payload, KEY, self.manifest),
                      self.payload)

    def test_byte_change(self):
        self.assertFalse(verify(b'abd', KEY, self.manifest))
        with self.assertRaises(VerificationError):
            require_verified(b'abd', KEY, self.manifest)

    def test_wrong_key(self):
        self.assertFalse(verify(self.payload, b'x' * 32, self.manifest))

    def test_id_is_authenticated(self):
        other = replace(self.manifest, artifact_id=ID_B)
        self.assertFalse(verify(self.payload, KEY, other))

    def test_tag_and_digest_modification(self):
        for field in ('tag', 'sha256'):
            value = getattr(self.manifest, field)
            altered = ('1' if value[0] == '0' else '0') + value[1:]
            with self.subTest(field=field):
                self.assertFalse(verify(self.payload, KEY,
                                        replace(self.manifest, **{field: altered})))

    def test_authenticated_wrong_size(self):
        wrong = replace(self.manifest, size=4, tag=reference_tag(
            self.payload, ID_A, 4, self.manifest.sha256))
        self.assertFalse(verify(self.payload, KEY, wrong))

    def test_authenticated_wrong_digest(self):
        bad_digest = '00' * 32
        wrong = replace(self.manifest, sha256=bad_digest, tag=reference_tag(
            self.payload, ID_A, 3, bad_digest))
        self.assertFalse(verify(self.payload, KEY, wrong))

    def test_empty_and_exact_limit(self):
        for payload in (b'', b'x' * LIMIT):
            with self.subTest(size=len(payload)):
                record = seal(payload, KEY, ID_A)
                self.assertEqual(record.size, len(payload))
                self.assertEqual(record.sha256, hashlib.sha256(payload).hexdigest())
                self.assertEqual(record.tag, reference_tag(
                    payload, ID_A, len(payload), record.sha256))
                self.assertTrue(verify(payload, KEY, record))

    def test_bad_payload_and_key(self):
        for bad in ('abc', bytearray(b'abc'), b'x' * (LIMIT + 1), None):
            with self.assertRaises(ValueError):
                seal(bad, KEY, ID_A)
            with self.assertRaises(ValueError):
                verify(bad, KEY, self.manifest)
        for key in (b'', b'k' * 31, b'k' * 33, bytearray(KEY), 'x' * 32):
            with self.assertRaises(ValueError):
                seal(self.payload, key, ID_A)
            with self.assertRaises(ValueError):
                verify(self.payload, key, self.manifest)

    def test_uuid_format_and_version(self):
        for value in (ID_A.upper(), ID_A.replace('-', ''),
                      '12345678-1234-5abc-8def-123456789abc',
                      '12345678-1234-4abc-0def-123456789abc',
                      'x' * 36, None):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    seal(self.payload, KEY, value)
                with self.assertRaises(ValueError):
                    verify(self.payload, KEY, replace(self.manifest, artifact_id=value))

    def test_malformed_manifest(self):
        for value in (True, -1, LIMIT + 1, '3', 3.0):
            with self.assertRaises(ValueError):
                verify(self.payload, KEY, replace(self.manifest, size=value))
        for field in ('sha256', 'tag'):
            for value in ('a' * 63, 'a' * 65, 'A' * 64,
                          'g' * 64, '0' * 63 + '\n', b'0' * 64, None):
                with self.subTest(field=field, value=value):
                    with self.assertRaises(ValueError):
                        verify(self.payload, KEY, replace(self.manifest, **{field: value}))
        with self.assertRaises(ValueError):
            verify(self.payload, KEY, {})

    def test_snapshot_read_limit_cleanup_and_reuse(self):
        with TemporaryDirectory() as scratch:
            path = Path(scratch) / 'data.bin'
            path.write_bytes(b'x' * LIMIT)
            snapshot = read_snapshot(path)
            self.assertEqual(snapshot, b'x' * LIMIT)
            manifest = seal(snapshot, KEY, ID_A)
            path.write_bytes(b'y' * LIMIT)
            self.assertFalse(verify(read_snapshot(path), KEY, manifest))
            self.assertEqual(require_verified(snapshot, KEY, manifest), snapshot)
            path.write_bytes(b'x' * (LIMIT + 1))
            with self.assertRaises(ValueError):
                read_snapshot(path)
            path.unlink()
            with self.assertRaises(FileNotFoundError):
                read_snapshot(path)
        self.assertFalse(Path(scratch).exists())

    def test_replay_limitation(self):
        self.assertTrue(verify(self.payload, KEY, self.manifest))
        self.assertTrue(verify(self.payload, KEY, self.manifest))


if __name__ == '__main__':
    unittest.main()
```

Run from the scratch directory (not the curriculum root):

```sh
python demo_artifact.py
python -m unittest -v test_artifact_auth
python -O -m unittest -v test_artifact_auth
```

Expected: 13 test methods complete with `OK` in each test execution mode. Timing is variable. Record the actual command, interpreter version, result and any failure traceback. A skipped test is not a passed test. The `-O` run checks that validation does not depend on stripped assertions. It does not prove the verifier is secure against all threats. Use `unittest` assertion methods in tests and explicit exceptions/returns in implementation.

### Test-plan traceability

| Case | Independent expectation | Failure if incorrect |
|---|---|---|
| Fixed `abc` | Known SHA-256 and separate `struct.pack` HMAC | Wrong algorithm, wrong framing, wrong metadata |
| Same-length modified data | Rejected | Verifies size only or ignores payload |
| Incorrect key | Rejected | No meaningful key authentication |
| Different valid ID | Rejected | ID omitted from frame |
| One changed hex digit | Rejected | Tag/digest comparison missing |
| Authenticated inaccurate size | Rejected | Consistency check omitted |
| Authenticated inaccurate digest | Rejected | Consistency check omitted |
| Empty and exact-limit data | Accepted | Off-by-one or empty rejection |
| Limit+1 and malformed types | Rejected | Unbounded or type-confused inputs |
| Noncanonical IDs and hex | Rejected | Format normalization bypass |
| Modified file after snapshot | New bytes rejected; original snapshot still valid | Reopening unchecked path or retaining mutable data |
| Missing file | I/O error | Silent corruption masking |
| Exact replay | Accepted, limitation documented | False claim of replay protection |

The test harness is intentionally separate from the verifier. `reference_tag` is not a replacement for the known-answer vectors; it uses a different frame builder but the same library's HMAC primitive. Use published vectors to test the primitive interface and a separate model to test application logic. Do not use code under test to compute all expected outputs. Do not test secret-generation security using probabilistic noncollision assertions.

### Failure-oriented debugging

When a test fails, isolate it (`python -m unittest -v test_artifact_auth.ArtifactTests.test_id_is_authenticated`). First read the assertion and compare field lengths using only synthetic data. Then inspect the sequence of validation, framing and comparisons. Reconstruct a minimal byte fixture; check whether the same value was encoded twice or in the wrong order. Change one line at a time, add a regression test and rerun both modes. Never log live key/tag or payload bytes. Do not change expected output to match a defective implementation. If a verifier returns `True` for changed data, stop using it until the defect is understood and corrected.

### Guided lab deliverables and acceptance

Submit the three scratch scripts, interpreter version, smoke output, test transcript in both modes, an explanation of the 71-byte frame, and a short threat-boundary note. No real key or token belongs in the transcript. All cases must pass; describe the exact authenticated fields and show that a replay still verifies. Explain why the maximum protects the lab's in-memory buffer but does not bound a blocked disk read, and why the trusted-file assumption is necessary. Independently modify one test to catch an additional well-defined error without weakening any existing test. Restore the original implementation after experiments. Remove only your authorized scratch artifacts after retaining safe evidence. If you cannot explain the implementation, repeat Step C before the independent exercises.

## 12. Independent practical exercises

Attempt each without copying the guided implementation line for line or asking AI for a full solution. Predict outputs, write the contract and tests first, implement, and compare expected versus actual evidence. Use private temporary directories, immutable synthetic bytes and disposable keys. The following are requirements and checks, not complete solutions. Time estimates are instructional, not mastery guarantees.

### Exercise 1 — bounded streaming integrity checker

**Objective / difficulty:** Apply incremental SHA-256 and explicit byte budgets (foundation to intermediate, 30–45 minutes). **Prerequisites:** sections 3–4, context managers and exceptions. **Problem:** Write `check_file(path, expected_hex, maximum, chunk_size)` returning the actual byte count and a Boolean match result. The caller owns an authorized stable regular file, not a user-controlled path. The reference digest comes from a fixed fixture, not the candidate. Use `hashlib` and a binary `with` scope. Validate all arguments before file access: expected hex must be canonical lower-case SHA-256, maximum exact integer 0–1,048,576, chunk size exact integer 1–4096. Read at most `maximum+1` bytes and do not retain the source. Fail fast on excess, malformed arguments or I/O errors; a well-formed mismatch returns `False` with count. Return schema `(count: int, matches: bool)`.

**Worked fixture:** File `b'abc'`, expected `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`, maximum 3, chunk 2 → `(3, True)`. File `b'abd'` with the same reference → `(3, False)`. Empty file and SHA-256 empty digest `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` with maximum 0 → `(0, True)`.

**Decomposition / hints:** Validate the maximum and chunk size (watch `bool`); parse expected hex once; keep count and update state; use an EOF lookahead at the exact limit; close on success/failure; compare full raw digests. Start with a two-chunk trace, then implement independently. Check normal input, exact cap, cap+1, empty, missing file, malformed hex, zero chunk, and invalid Boolean maximum. Use a test-only recording binary stream or instrumented helper to demonstrate no extra consumption beyond the specified lookahead; label instrumentation as such. Do not measure memory by counting only Python variables. Complexity target O(n) work, bounded buffer O(chunk size); explain remaining I/O limits.

**Deliverables / acceptance:** Function, at least eight deterministic tests including cap+1 and I/O failure, expected/actual transcript, and a one-paragraph explanation of reference trust. All tests pass in normal and optimized mode. No source file is modified by the checker. Clean up your own temporary data. Mastery: change chunk size from 2 to 1 and 4096 without changing correctness and explain why.

### Exercise 2 — authenticate a two-field message

**Objective / difficulty:** Understand semantic field binding and secure comparison (intermediate, 45 minutes). **Prerequisites:** sections 5–6. **Problem:** Build a synthetic message authenticator for `channel` and `body` byte strings. Channel length 1–16; body length 0–1024; both exact bytes. Key exactly 32 immutable bytes supplied by caller. Frame prefix `b'lesson-msg-v1\x00'`, then two-byte unsigned big-endian channel length, channel, two-byte unsigned big-endian body length, body. Return a 32-byte HMAC tag. Verification accepts exactly a 32-byte `bytes` tag and returns Boolean for authentication mismatch, raises `ValueError` for malformed input. No string decoding or algorithm selection. No network or real credentials.

**Worked fixture:** `(b'ab', b'c')` and `(b'a', b'bc')` concatenate to the same unframed bytes, but their specified frames differ. For the public fixture key `bytes(range(32))`, signing the first and verifying it with the second must return `False`. Same original input and key must return `True`; the repeat must also return `True` until an external replay policy is added. Test full tag equality against a reference frame constructed independently using `struct.pack` or literal bytes. A tag for one channel must not validate another even when body is unchanged.

**Decomposition / hints:** Draw the field order and sizes; validate before allocation; construct fixed prefix/lengths; use `hmac.digest` and `compare_digest`; verify against the original key; distinguish invalid shape from mismatch. Include empty body, exact maximum, wrong key, altered channel, altered body, incorrect tag length, mutable input and type errors. No comparison timing tests. If a false positive occurs, inspect exact frame bytes for the public test case and isolate the omitted field. Cost O(n) within explicit bounds; explain why a valid tag does not conceal the body.

**Deliverables / acceptance:** Two callable functions, at least ten deterministic test cases, independent framing evidence, a short explanation of replay and key confidentiality. No public application endpoint or signing oracle. Remove the temporary scripts only after saving test evidence. Mastery: explain why authenticating only the body fails this contract and why replacing HMAC with a prefix hash is not a valid fix.

### Exercise 3 — secure token properties and lifecycle reasoning

**Objective / difficulty:** Use CSPRNG APIs without leaking values (intermediate, 30–45 minutes). **Prerequisites:** section 7 and 14.13. **Problem:** Write a local diagnostic that produces a disposable 32-byte secret, a hex encoding of those same bytes, and a URL-safe unpadded Base64 encoding of those same bytes. Return/report only length and Boolean properties, never the actual values. Use `secrets.token_bytes` and standard encoding tools. Define a helper accepting exact 32-byte immutable input for deterministic tests; reject bad shapes. Compare the decoded representations with the original using `compare_digest`. The output is a dictionary containing `raw_length`, `hex_length`, `url_length`, `hex_roundtrip`, `url_roundtrip`. Use the same bytes for all representations; three independent token API calls do not encode the same random value.

**Worked fixture:** For the public 32-byte zero fixture, the expected report has lengths 32, 64, 43 and both round-trip flags true. Do not use zeros for generation. `base64.urlsafe_b64encode` includes padding; remove it for the displayed representation, then restore the required padding for decoding. Preview only; full Base64 coverage belongs to 15.07. Test 31/33 bytes, bytearray, `str`, and the deterministic zero and all-255 fixtures. Run one live disposable generation and verify properties, not values. Simulate a generator failure only in a test and prove it propagates; never substitute ordinary random. Consider an issuance system: write down issuer, subject/scope, storage, expiry, revocation, access check and logging rules. Do not implement a real authentication service.

**Deliverables / acceptance:** Diagnostic helper, at least six deterministic tests, one property-only generation run, and lifecycle design note. No printed token, seed or secret in source or evidence. Complexity is O(n) for encoding; fixed 32-byte size here. Mastery: compute entropy versus representation length, explain why a leaked long token remains compromised, and show why format tests are not cryptographic-strength tests.

### Exercise 4 — UUID identity validation and deduplication

**Objective / difficulty:** Distinguish identifier parsing, canonicalization and uniqueness (intermediate, 45 minutes). **Prerequisites:** sections 8 and 14.11. **Problem:** Implement a local function that accepts at most 64 canonical UUID4 strings, validates the standard variant and exact canonical form, rejects duplicates, and returns the original-order tuple of UUID objects. The input is a finite iterable of strings; enforce the cap during consumption, pulling at most one extra item to detect excess. Do not convert the entire source to a list first. Reject malformed values, UUIDs of other versions, uppercase text, and noncanonical forms. Empty input → empty tuple. Raise `ValueError` on a malformed or duplicate item, propagate source iteration failure. No partial accepted result on failure. Never derive a user's authorization from their UUID.

**Worked fixture:** `12345678-1234-4abc-8def-123456789abc` and `abcdefab-1234-4abc-8def-123456789abc` are valid fixtures in that order. Repeating the first is invalid. Replacing version digit 4 with 5, or the initial variant digit 8 with 0, is invalid. Test 64 distinct synthetically constructed version-4-shaped values and 65 values; do not depend on random samples never colliding. Test a recording generator and a generator that raises after yielding one value. Use a set for duplicate membership and a list for order; reason about expected O(n) hashing work, O(n) storage capped at 64, and worst-case lookup caveats. Do not print host-derived UUID1s.

**Deliverables / acceptance:** Implementation, at least nine deterministic tests, consumption trace and an explanation of why database UNIQUE remains necessary. Test normal and optimized mode. Clean up scratch evidence; no personal IDs. Mastery: independently extend the design note to explain why UUID5 is deterministic and why neither UUID4 nor UUID5 replaces authorization.

## 13. Integrated mini-project — Local Dataset Artifact Verification Tool

**Problem:** A local ML ingestion pipeline receives a small synthetic artifact and metadata from an authorized producer. Build an independent tool that verifies the bytes, reports the artifact identity and length, and permits downstream processing only after successful verification. This extends the lab without copying its code as a completed project. The specification is intentionally not a finished solution.

**Objectives:** Separate trust in the key from trust in the input, enforce size and schema limits, use deterministic verification, preserve input files, and demonstrate safe failure behavior. **Prerequisites:** sections 1–12; Module 07 structured data and CLI; 14.09 temporary directories; 14.17 paths. **Difficulty:** intermediate, approximately 2–3 hours after the exercises. **Tools:** Python 3.13, `hashlib`, `hmac`, `secrets`, `uuid`, `json`, `pathlib`, `tempfile`, `unittest`; no packages or external service. **Scope:** educational local application for self-generated regular files in a private workspace. No arbitrary deserialization, network receiver, actual key management backend, encryption, or authentication server.

### Requirements and architecture

- Producer generates a disposable 32-byte key in memory and a UUID4 for each synthetic artifact, reads an authorized stable file with a 65,536-byte cap, builds the version-1 frame from Section 10, and writes only the manifest as JSON in a newly created private output path. Keys are passed directly between trusted Python functions; no CLI key arguments, real key files or environment dumps.
- Verifier reads at most 4,097 bytes of a stable synthetic manifest file and rejects if greater than 4,096. Decode strict UTF-8; parse a JSON object with exactly the fields `artifact_id`, `size`, `sha256`, `tag`. Reject duplicate object keys (use `object_pairs_hook` with explicit detection), unknown and missing keys, wrong types, and nonstandard JSON constants. Reject malformed encoding and parsing errors including excessive nesting if encountered. The cap is an educational input constraint, not a universal parser security guarantee. Do not trust paths or commands inside the manifest. The artifact path comes from the authorized scratch driver.
- Verify the artifact's immutable snapshot, not its pathname. Use fixed SHA-256 and HMAC-SHA-256. Validate UUID version/variant/canonical text, exact integer length, and full hex representations; authenticate all frame fields. Return verified bytes only after all checks. The driver consumes those bytes, never reopens the file after verification.
- Output a small report containing `status` (`verified` or `rejected`), and on success the canonical artifact ID and byte count. A rejected report contains only a generic reason category (`invalid_input`, `verification_failed` or `io_failure`); do not expose key, tag, raw artifact or exception text containing secrets. On malformed or mismatched input, return nonzero status from any optional CLI driver; unexpected faults must not silently become success. Do not claim replay protection.
- If adding a CLI, keep the same-process demonstration with a disposable key, not a production command accepting arbitrary secret strings. Keep source unchanged; write to a new private scratch path and close files before cleanup. Resource ownership is explicit: caller owns private directory, functions own opened streams, key lifetime belongs to caller.

```text
scratch driver (authorized file paths, disposable key)
    producer: bounded read -> immutable bytes -> metadata -> authenticated frame
    JSON manifest file (public synthetic metadata, not trusted on read)
    verifier: bounded manifest read -> strict parse -> schema validation
              bounded payload read -> HMAC check -> size & digest checks
              success -> consume exact checked bytes -> safe report
              failure -> no consumption -> generic rejection
    cleanup: close resources -> remove scratch directory
```

### Example input/output and acceptance fixtures

Use public fixture payload `b'abc'`, ID `12345678-1234-4abc-8def-123456789abc`, key `bytes(range(32))` in deterministic tests only. Expected SHA-256 is the known answer in Section 3. Calculate tag independently using the documented frame and the test vector approach. A valid success report equals `{"status":"verified","artifact_id":"12345678-1234-4abc-8def-123456789abc","size":3}` as a parsed object; whitespace/key ordering need not match. Changing one byte, changing only the ID, or using the wrong key produces `{"status":"rejected","reason":"verification_failed"}` for well-shaped input. A duplicate JSON key, Boolean size or unsupported field produces `invalid_input`. Missing file produces `io_failure`. A valid replay again produces `verified`: record it as a limitation, not a test failure. Never display a key or actual live tag in the report.

### Development stages and evidence

1. Write a contract and threat model: identify the trusted key supplier, attacker-controlled fields, and excluded risks. Sketch the frame and verify the 71-byte example. Create the synthetic fixtures.
2. Implement pure schema and format validators, then the frame/authentication functions. Test against independent fixed answers before adding file operations.
3. Add bounded binary file reads and strict manifest parsing. Validate before consuming data; use context managers. Use explicit exception categories rather than blanket recovery.
4. Build a smoke driver that exercises success, modified file, malformed manifest, wrong key, and cleanup. Record both return values and side-effect evidence (e.g. consumption counter remains zero on failure).
5. Add an unchanged test suite for empty payload, exact limit, limit+1, invalid type, wrong UUID variant, wrong ID, wrong key, modified tag, authenticated wrong declared size/digest, duplicate/unknown/missing JSON keys, invalid UTF-8, invalid JSON, missing file, replay, and failure cleanup. Include an independent known-answer test and mutation test. Test that source bytes remain unchanged.
6. Measure equal-size hashing workloads only if useful; report actual observations and limits. Explain O(n) work and capped memory, including the cost of parsing and frame copies. No side-channel or cryptographic-strength claims.

**Deliverables:** README-style scratch notes explaining purpose, inputs, outputs, environment, commands, design and error policy; implementation and tests; safe success/failure report examples; normal and optimized test transcripts; independent verification evidence; threat-boundary and recovery note; manual design defense. Keep scratch materials outside the canonical curriculum tree. No secret-bearing evidence, real data, network calls or downloaded artifacts. Cleanup only owned resources.

**Acceptance criteria:** All functional and negative cases pass in both modes; no verified bytes released on failure; cap enforced before whole-file load beyond cap+1; duplicate keys rejected; exact checked bytes consumed; deterministic fixture independently validated; inputs preserved; all opened files closed; no secrets printed; replay explicitly documented; can explain key lifecycle and why this tool is not an authorization system. If a failure remains, record it rather than calling the project complete. Remediate by isolating the smallest failing case, adding a test, correcting implementation and rerunning.

**Extension design only:** Describe a durable replay policy using the earlier SQLite transaction lesson and an atomic unique operation ID reservation. Explain how retries after lost responses and a failed downstream action affect that policy. Do not add external writes or a production protocol to this exercise.

## 14. Troubleshooting and common misconceptions

| Symptom / misconception | Diagnosis | Corrective action |
|---|---|---|
| `TypeError: Strings must be encoded before hashing` (wording varies) | `str` passed to bytes API | Choose protocol encoding explicitly |
| Same displayed text, different digests | Encoding, newline, whitespace or normalization mismatch | Compare exact synthetic bytes and encoding contract |
| Different result after several updates | Hash object reused for unrelated messages | Create fresh state per message; use copy only for common prefix |
| Expected 32 characters, got 64 | Hex representation confused with raw bytes | Track raw and encoded lengths |
| File digest differs across runs | File changed, cursor state or text-mode read | Use stable snapshot, fresh binary stream |
| A matching `.sha256` proves publisher identity | Both files could be replaced | Obtain trusted authenticated reference |
| HMAC mismatch with same human-readable key | Different key bytes, text encoding or trailing newline | Verify key provisioning using disposable fixture; do not log real key |
| HMAC mismatch after metadata reserialization | Byte framing changed | Follow agreed canonical representation |
| `compare_digest` raises | Wrong operand type or non-ASCII string | Validate shape and decode hex to raw bytes before comparison |
| Truncated tag accepted | Prefix comparison or permissive parser | Require full-length tag for this protocol |
| Correct HMAC but wrong declared size | Signer produced inconsistent metadata | Independently validate semantic invariants |
| Every valid retry is accepted | HMAC is stateless | Add separately reviewed atomic replay/idempotency policy |
| UUID parses but is not canonical | Constructor accepts alternate representations | Check canonical string and required version/variant |
| UUID version appears fixed after parsing | Constructor called with version override | Parse original value with no version argument |
| `uuid.uuid7` missing | Baseline 3.13 | Use supported UUID4 or an approved version upgrade |
| Different tokens on rerun | Secure generation intentionally unpredictable | Assert shape and lifecycle, not exact random value |
| No duplicates in a sample means secure | Finite sample cannot establish unpredictability | Rely on reviewed primitives and platform; test application logic |
| `random.seed` makes secrets reproducible | Wrong RNG selection | Use `secrets` and explicit injected test fixtures |
| Hex or Base64 hides credentials | Reversible encoding | Protect confidentiality with vetted mechanisms |
| Raw SHA-256 protects passwords | Fast offline guessing remains possible | Approved password hashing and lifecycle (Module 17) |
| Checking a file path once protects subsequent reads | TOCTOU / changing file | Consume exact verified snapshot; stronger filesystem policy downstream |
| `assert verify(...)` used in production code | Checks removed under `-O` | Use explicit branch and exception |
| `ModuleNotFoundError` or odd import behavior | Unsupported build or local shadowing | Inspect interpreter and local module names; no unknown packages |

A practical debugging sequence: write the expected input contract; reproduce using a fixed public key and tiny bytes; check lengths and types first; compare known SHA-256 and HMAC vectors; check field ordering using independent bytes; test both the success path and one altered field at a time; check resource cleanup; rerun optimized tests; record the corrected behavior. Never use real secrets as debugging fixtures. If you suspect a real key was exposed, stop using it and follow authorized incident response, including rotation or revocation.

## 15. Applications and architecture decisions

**ML dataset integrity:** An artifact registry can store SHA-256 and size for each immutable dataset version. This helps detect corruption and distinguish exact byte versions. It does not establish that the labels are correct, data is unbiased, or the publisher is authorized. Metadata lineage, access controls and trusted artifact acquisition remain necessary. Hashing a file before loading a dangerous serialized object is not a substitute for safe deserialization.

**Model and checkpoint distribution:** Trusted manifests or digital signatures help verify downloads before use. A plain checksum served from the same untrusted origin cannot prove authenticity. A hash of a model file cannot certify that its behavior is safe, its training data was permitted, or its architecture is compatible. Verify content provenance separately from model evaluation and runtime isolation.

**Internal service messages:** HMAC may authenticate exact requests between services that share a key under an established protocol. A real protocol also binds method, route, authority, timestamp/nonce and relevant headers as appropriate; it must specify serialization, key rotation and replay handling. Do not invent those rules ad hoc from the lab format. TLS remains necessary for transport security and peer authentication where required. HMAC is not an encryption layer.

**Identity and lineage:** Assign UUID4 to a training run, evaluation run, data ingestion batch or audit event. Enforce uniqueness in persistent state, preserve a separate mapping to dataset/version/user records, and apply authorization whenever retrieving those records. For deterministic name mapping use UUID5 only when its name contract is stable and predictable IDs are acceptable. Time-ordered IDs may improve index locality for some workloads but reveal time; evaluate against actual storage requirements rather than selecting a version by fashion.

**Token generation:** A credential issuer can use `secrets` for unpredictable reset or access tokens. The issuing system must associate the token with permitted scope, expiry and revocation and must verify it appropriately. Logs should omit credentials, and the system must not expose token values in analytics. This lesson tests token properties only; designing a production issuer belongs to security and system architecture coverage.

**Engineering decision example:** A team asks for a dataset ID that changes when file bytes change, a stable run ID, and proof that the manifest came from an approved producer. Use a content hash for byte-version fingerprint, a separate UUID for run identity, and a suitable authentication/signature mechanism for provenance. One string cannot automatically provide all three properties. Explain what each key or reference trusts, which metadata is bound, how errors are handled and how a compromised key is revoked. Avoid caching authenticated decisions by just the digest when the principal, policy or key version can change; see the caching lesson for key completeness and invalidation.

## 16. Knowledge assessment and independent AI-assisted coding review

Answer in your own words before consulting the preceding sections. Write predicted outputs for coding questions, then run synthetic checks. Short factual questions and scenario-based questions have equal weight for this instructional gate; the key security distinctions are mandatory regardless of score. No complete assessment solution is provided here.

1. Define hash, MAC, encryption, identifier and token. Which needs a shared key in this lesson?
2. How many bytes and hex characters does SHA-256 produce? Explain the conversion.
3. Why must collisions exist for fixed-size hashes? Distinguish preimage and collision search.
4. What does a SHA-256 match against a trusted reference establish? What does it not establish?
5. Why is a digest stored alongside a file on the same untrusted server insufficient for authenticity?
6. Predict whether `sha256(b'ab' + b'c')` equals an incrementally updated digest of `b'a'`, `b'bc'`.
7. Explain why UTF-8 `é` and `e\u0301` can hash differently despite similar appearance.
8. What does `copy()` do to hash state, and when is it useful?
9. Why read files in binary mode? What does `b''` mean for a blocking regular file read?
10. Give time and explicit-buffer space complexity of streaming a file; list two limits not bounded by chunk size.
11. What does `file_digest` return, and who closes the stream? Why avoid assumptions about file position?
12. Explain HMAC's inner and outer hashing model and why a homemade prefix hash is not equivalent.
13. How is a received HMAC verified? Why is the key kept secret but the tag normally transmitted?
14. Why does HMAC not prove individual authorship or provide confidentiality?
15. What does `compare_digest` address, and what timing risks remain outside it?
16. Why validate exact digest/tag size and encoding before comparison?
17. Show why concatenating two variable-length fields without framing is ambiguous.
18. Calculate frame length for the lab with zero bytes and with the maximum payload.
19. Why must the artifact ID be authenticated? Explain the effect of changing it alone.
20. A signer creates an authenticated but incorrect declared digest. Why must the verifier still reject it?
21. Why does a valid replay pass the lab? Sketch a separate replay policy without implementing it.
22. Why should a simulation RNG not generate authentication tokens?
23. Give raw and encoded lengths for a 32-byte token. Why is encoding length not entropy?
24. Explain what a token-format test can and cannot prove about randomness.
25. Compare UUID1, UUID4 and UUID5 for privacy, determinism and identity.
26. Why does UUID4 have 122 random bits instead of 128? Why still enforce uniqueness?
27. What changes in Python 3.14 for UUID generators? Why avoid a version-override constructor in validation?
28. Why does hashing a password with plain SHA-256, even with a salt, fail to provide a complete storage design?
29. A verified file is reopened later and different bytes are loaded. Identify the problem and redesign the local workflow.
30. Why can a byte budget, successful tests and a full MAC still not establish production readiness of the guided protocol?

### AI-assisted coding exercise — verify, do not outsource judgment

First implement Exercise 2 and its tests independently without AI. Write the input contract, frame trace and known expected behavior on paper. Only then ask an AI assistant to review a **synthetic** copy for omitted metadata, weak comparison, type confusion, oversized input and replay claims. Do not supply real credentials or data. Treat generated changes as untrusted proposals. Inspect every diff, especially test deletion, weakened assertions, replacement of genuine checks with mocks, or attempts to print keys. Reject code that substitutes ordinary random, silently normalizes a received UUID, accepts prefix tags, invents encryption claims, or removes error paths.

Run the unchanged tests before and after any proposed modification; maintain separate independent holdout cases for ID substitution, same-length tampering and authenticated wrong metadata. Deliberately introduce one local controlled bug (e.g., remove the ID from the authenticated frame in a disposable copy); show that the relevant test fails and restore the original. Do not edit a deployed verifier. Record the mutation, actual failing test, restoration and full rerun. AI assertions about tests are not evidence unless you ran them. Ask for source-backed explanations when APIs or version claims are unclear; verify against official documentation. No tool needs access to your real files, shell outside scratch, secrets or network for this exercise.

Finally defend the corrected solution without AI: reconstruct the frame, explain why the negative tests are meaningful, and show how `-O` affects assertions. Independently adapt one input limit and add a new boundary case. If you cannot do that, the skill is not yet mastered even if the code runs.

## 17. Mastery gate, remediation and learning handoff

**Required evidence:** completed prerequisite diagnostic; actual outputs from demonstrations (property checks for random/timing examples); guided implementation and test evidence; four independent exercises; integrated mini-project; knowledge assessment; no-AI design defense. Save only synthetic safe transcripts. Explicitly distinguish observed outputs from expected fixtures, actual execution from source review, and runtime behavior from version documentation. Do not claim that a test was executed on an operating system you did not use.

| Competency | Pass criterion | Remediation if not met |
|---|---|---|
| Security concepts | Explain integrity, authenticity, secrecy, authorization, identity and replay independently | Revisit Sections 2, 5, 6; draw trust boundaries |
| Hashing | Known SHA-256 answer; incremental and bounded file check correct at empty/exact/excess limits | Trace bytes and EOF; repeat Exercises 1 and Demo 4 |
| HMAC | Published vectors match, wrong key and altered bytes/metadata rejected, full `compare_digest` used | Reconstruct independent frame, run test failures individually |
| Secure randomness | Uses `secrets`, explicit sizes, no leaked values, no deterministic fallback | Repeat Exercise 3 and lifecycle note |
| UUIDs | Valid canonical parsing and duplicate rejection; distinguish version semantics and authorization | Repeat Exercise 4 with fixed fixtures |
| Resource and error safety | Private synthetic files, bounded reads, correct exceptions, no assertions as security validation, cleanup | Repeat lab with cap+1/missing file and optimized mode |
| Integration | All specified negative and positive cases pass; no protected data released on failure | Isolate failing case; add regression test, rerun |
| Independent implementation | Solve exercises without copying; explain one controlled mutation and restoration | Rebuild from written contract and fresh test fixture |
| Knowledge assessment | At least 24/30 correct, all critical distinctions correct | Review missed sections; use fresh questions and retry |

Critical distinctions (all mandatory): plain hash is not authenticity; HMAC is not encryption, authorization or replay prevention; secure randomness is not ordinary seeded random; UUID is not authentication or anonymity; plain fast hash is not complete password storage; compare exact bytes with fixed formats; reject failures explicitly and do not use real credentials. Missing a critical distinction is a blocker regardless of numerical score. This is a learning gate, not a cryptographic certification or deployment approval. The exercise and score thresholds are specific to this lesson.

**Review checklist:** Can I predict the effect of changing any field? Can I prove my test fails when that field is omitted from authentication? Can I distinguish reference provenance from digest matching? Can I explain what a random-token format test demonstrates? Can I show that the consumer uses the exact verified bytes? Can I explain how I would protect and rotate keys without storing real keys in course materials? If any answer is no, remediate before proceeding.

Record what you did, unresolved issues, the next remediation action, and actual evidence. Stop at this file until the prerequisite and completion requirements are satisfied. The next scheduled lesson is `14-tomllib-and-configparser.md` in this subcategory. It will address configuration parsing, typed values, precedence, validation and secret-handling boundaries; do not start it automatically. Module 15 will deepen binary/text representation and serialization safety; Module 17 owns password hashing and more comprehensive security practices.
