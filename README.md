# tigr-ed25519

Generate keys, sign messages and verify Ed25519 signatures.

## Capabilities

Install with `daomai install tigr-ed25519`. Imports: `ed25519_api`, `gf25519_and_points`, `sha512`. Dependencies: `tigr-bytesutil`. Verified targets: Windows x64, native release build. See the [install commands and example](#import).

| Task | Public API | Source owner |
| --- | --- | --- |
| Derive a verification key, sign a message and verify an Ed25519 signature | `signing_key_from_bytes`, `SigningKey.sign`, `SigningKey.verifying_key`, `VerifyingKey.verify` | `ed25519_impl/signatures.tg` |
| Derive keys, sign and verify using byte lists | `derive_public_key_bytes`, `sign_bytes`, `verify_bytes` | `ed25519_impl/signatures.tg` |
| Compute SHA-512 hashes | `sha512` | `ed25519_impl/hash/sha512.tg` |

Use a trusted 32-byte seed for real signing keys. The hex API accepts complete even-length lowercase hex. `signing_key_generate` is for tests.

## Install

Run from the consumer project's directory.

```sh
daomai install tigr-bytesutil-0.1.5
daomai install tigr-ed25519
```

You can also pass the ZIP URL from the [latest release](https://github.com/conkiubebong/tigr-ed25519/releases/latest) to `daomai install`.

## Import

```tigr
from ed25519_api import signing_key_from_bytes

key = signing_key_from_bytes("4ccd089b28ff96da9db6c346ec114e0f5b8a319f35aba624da8cf6ed4fb8a6fb")
sig = key.sign("72")
assert key.verifying_key().verify("72", sig)
```

This seed is a public test vector. Supply a private 32-byte seed from a trusted cryptographic random source for real keys. `signing_key_generate()` uses Tigr `random.randint`, so use it for tests. Signing and verification expect complete even-length lowercase hex for the key, message and signature.

The source tree keeps public entry files in `ed25519_impl/exports/`. The release ZIP exposes the names listed above directly.

## Test

From this repository, check out any dependency repos beside it and run the release-profile test.

```sh
daomai build tests/test_ed25519.tg --path . --path ed25519_impl/exports --path ../tigr-bytesutil --path ../tigr-bytesutil/bytes_utils/exports --release -o module-test
./module-test
```

On Windows use `module-test.exe` for the output and executable. Verified native hosts: windows-x64.

## Security notes

- `verify_bytes` rejects a signature whose scalar `S` is not canonical (`S >= L`), as RFC 8032 section 5.1.7 and `ed25519-dalek` do. Releases before v0.1.7 accepted `S + L`, which made every signature malleable. Upgrade if you rely on signatures being unique, for example as identifiers.
- It also rejects a public key that is not 32 bytes long.
- Signing is not constant time (secret-dependent branches and table indexes). Do not use it where a local attacker can time it.

## Metadata and license

[update.json](update.json) records the release ZIP, SHA-256, public imports and dependencies.

[LICENSE](LICENSE)

## API reference

Import from the module in the first column. The grouped signatures below link each operation to its implementation.

| Import | Symbols | Purpose |
| --- | --- | --- |
| `ed25519_api` | `SigningKey`, `signing_key_from_bytes`, `signing_key_generate` | Wrap a 32-byte seed encoded as hex or create a test seed using the runtime RNG. |
| `ed25519_api` | `SigningKey.to_bytes`, `SigningKey.sign`, `SigningKey.verifying_key` | Return the hex seed, sign a hex message as a 64-byte hex signature or derive the verification key. Treat the returned seed as secret. |
| `ed25519_api` | `VerifyingKey`, `VerifyingKey.to_bytes`, `VerifyingKey.verify` | Wrap or return a 32-byte public key in hex and verify a signature against a hex message. |
| `ed25519_api` | `derive_public_key_bytes`, `sign_bytes`, `verify_bytes` | Derive, sign or verify using integer byte lists instead of hex strings. |
| `ed25519_api` | `clamp_scalar`, `group_order_l`, `modL`, `reduce64` | Clamp the secret scalar input, expose the group order, and reduce scalar intermediates modulo that order. |
| `ed25519_api` | `concat_bytes`, `slice_bytes` | Build byte lists by concatenation or copying a range. |
| `gf25519_and_points` | `gf_zero`, `gf_one`, `gf_121665`, `gf_D`, `gf_D2`, `gf_X`, `gf_Y`, `gf_I` | Return field constants in 16-limb form. |
| `gf25519_and_points` | `car25519`, `gf_select`, `gf_add`, `gf_sub`, `gf_mul`, `gf_sq`, `inv25519`, `pow2523` | Normalize carries, select, add, subtract, multiply, square, invert or exponentiate field limbs. |
| `gf25519_and_points` | `pack25519`, `unpack25519`, `neq25519`, `par25519` | Serialize or deserialize field elements, compare them or read their parity. |
| `gf25519_and_points` | `point_get`, `point_make`, `point_select`, `point_add`, `scalarmult`, `scalarbase`, `pow2_table`, `pack_point`, `unpackneg`, `point_decompress_ok` | Build or read extended point coordinates, add and multiply points, and encode or decode compressed points. `pow2_table` supplies powers of two for bit extraction. |
| `sha512` | `sha512`, `sha512_pad`, `sha512_k`, `sha512_h0`, `sha512_rotr`, `big_sigma0`, `big_sigma1`, `small_sigma0`, `small_sigma1`, `ch`, `maj`, `be_bytes_to_u64`, `u64_to_be_bytes` | Hash byte lists to a 64-byte SHA-512 digest or use its padding, constants, round functions and big-endian conversion helpers. |

### `ed25519_api`

`ed25519_api` also exposes the `sha512` digest helper, hex conversion functions `hex_to_bytes` and `bytes_to_hex`, and the curve helpers `point_add`, `scalarmult`, `scalarbase`, `pack_point`, `unpackneg` and `point_decompress_ok`. Their contracts are the same as in the defining modules.

- `clamp_scalar(d: list[int]) -> list[int]` — Clamp the first 32 bytes of a digest for use as the secret scalar.
- `concat_bytes(a: list[int], b: list[int]) -> list[int]` — Concatenate two byte lists into a new list.
- `slice_bytes(a: list[int], start: int, end: int) -> list[int]` — Copy the half-open range from the byte list.
- `group_order_l() -> list[int]` — Return the subgroup order L as little-endian bytes.
- `modL(x_in: list[int]) -> list[int]` — Reduce the supplied scalar coefficients modulo L.
- `reduce64(r: list[int]) -> list[int]` — Reduce a 64-byte little-endian value modulo L.
- `derive_public_key_bytes(seed: list[int]) -> list[int]` — Derive a compressed public key from a 32-byte seed.
- `sign_bytes(seed: list[int], message: list[int]) -> list[int]` — Sign a message byte list using a 32-byte seed.
- `verify_bytes(pk: list[int], message: list[int], signature: list[int]) -> bool` — Verify a 64-byte signature against a message and compressed public key.
- `VerifyingKey.to_bytes() -> str` — Return the 32-byte public key encoded as hex.
- `VerifyingKey.verify(message_hex: str, signature_hex: str) -> bool` — Verify a hex-encoded signature against a hex-encoded message.
- `SigningKey.to_bytes() -> str` — Return the private seed encoded as hex.
- `SigningKey.verifying_key() -> VerifyingKey` — Construct the verifying key for this seed.
- `SigningKey.sign(message_hex: str) -> str` — Sign a hex-encoded message and return the signature as hex.
- `signing_key_from_bytes(seed_hex: str) -> SigningKey` — Wrap a caller-provided seed encoded as hex.
- `signing_key_generate() -> SigningKey` — Generate a test seed with the Tigr runtime RNG.

### `gf25519_and_points`

- `gf_zero() -> Array[int, 16]` — Return the zero field element.
- `gf_one() -> Array[int, 16]` — Return the multiplicative identity.
- `gf_121665() -> Array[int, 16]` — Return the field constant 121665.
- `gf_D() -> Array[int, 16]` — Return the Edwards curve coefficient d.
- `gf_D2() -> Array[int, 16]` — Return twice the curve coefficient d.
- `gf_X() -> Array[int, 16]` — Return the base point’s X coordinate.
- `gf_Y() -> Array[int, 16]` — Return the base point’s Y coordinate.
- `gf_I() -> Array[int, 16]` — Return the field square root of −1 used during decompression.
- `car25519(o: Array[int, 16]) -> Array[int, 16]` — Normalize the limb carries.
- `gf_select(p: Array[int, 16], q: Array[int, 16], b: int) -> Array[int, 16]` — Select between two field elements with a 0 or 1 selector.
- `gf_add(a: Array[int, 16], b: Array[int, 16]) -> Array[int, 16]` — Add field elements.
- `gf_sub(a: Array[int, 16], b: Array[int, 16]) -> Array[int, 16]` — Subtract one field element from the other.
- `gf_mul(a: Array[int, 16], b: Array[int, 16]) -> Array[int, 16]` — Multiply two field elements.
- `gf_sq(a: Array[int, 16]) -> Array[int, 16]` — Square a field element.
- `inv25519(i: Array[int, 16]) -> Array[int, 16]` — Invert a field element.
- `pow2523(i: Array[int, 16]) -> Array[int, 16]` — Raise a field element to the decompression exponent 2²⁵²−3.
- `pack25519(n: Array[int, 16]) -> list[int]` — Serialize a field element to its canonical 32-byte encoding.
- `unpack25519(n: list[int]) -> Array[int, 16]` — Decode a 32-byte field element, masking the compressed point’s sign bit.
- `neq25519(a: Array[int, 16], b: Array[int, 16]) -> bool` — Compare two field elements for inequality.
- `par25519(a: Array[int, 16]) -> int` — Return the parity bit of a field element.
- `point_get(p: Array[int, 64], coord: int) -> Array[int, 16]` — Extract a 16-limb coordinate from an extended point.
- `point_make(x: Array[int, 16], y: Array[int, 16], z: Array[int, 16], t: Array[int, 16]) -> Array[int, 64]` — Assemble an extended point from its four coordinates.
- `point_select(p: Array[int, 64], q: Array[int, 64], b: int) -> Array[int, 64]` — Select between two extended points with a 0 or 1 selector.
- `point_add(p: Array[int, 64], q: Array[int, 64]) -> Array[int, 64]` — Add two extended Edwards points.
- `scalarmult(q: Array[int, 64], s: list[int]) -> Array[int, 64]` — Multiply a point by the supplied scalar bytes.
- `pow2_table(n: int) -> int` — Return a power of two used for bit extraction.
- `scalarbase(s: list[int]) -> Array[int, 64]` — Multiply the Edwards base point by the supplied scalar bytes.
- `pack_point(p: Array[int, 64]) -> list[int]` — Encode a point as compressed Y with the X sign bit.
- `unpackneg(p: list[int]) -> Array[int, 64]` — Decode a compressed point using the negated X convention.
- `point_decompress_ok(p: list[int]) -> bool` — Return whether the compressed point passes the decompression check.

### `sha512`

- `sha512_rotr(x: u64, n: int) -> u64` — Rotate a 64-bit word right.
- `big_sigma0(x: u64) -> u64` — Compute the SHA-512 round function Σ0.
- `big_sigma1(x: u64) -> u64` — Compute the SHA-512 round function Σ1.
- `small_sigma0(x: u64) -> u64` — Compute the SHA-512 schedule function σ0.
- `small_sigma1(x: u64) -> u64` — Compute the SHA-512 schedule function σ1.
- `ch(x: u64, y: u64, z: u64) -> u64` — Select bits from y or z according to x.
- `maj(x: u64, y: u64, z: u64) -> u64` — Compute the bitwise majority of three words.
- `sha512_k() -> Array[u64, 80]` — Return the 80 SHA-512 round constants.
- `sha512_h0() -> Array[u64, 8]` — Return the eight initial SHA-512 state words.
- `be_bytes_to_u64(data: list[int], offset: int) -> u64` — Read a big-endian 64-bit word at a byte offset.
- `u64_to_be_bytes(v: u64, out: list[int]) -> None` — Append a big-endian 64-bit word to the supplied byte list.
- `sha512_pad(message: list[int]) -> list[int]` — Pad a message to a SHA-512 block boundary with its bit length.
- `sha512(message: list[int]) -> list[int]` — Compute the 64-byte SHA-512 digest.


## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.

