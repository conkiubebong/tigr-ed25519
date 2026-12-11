# Module map

Generated from the current .tg source tree for **tigr-ed25519**.

- Distribution/import identifiers: `ed25519_api, gf25519_and_points, sha512`

## Capabilities

Install with `daomai install tigr-ed25519`. Imports: `ed25519_api`, `gf25519_and_points`, `sha512`. Dependencies: `tigr-bytesutil`. Verified targets: Windows x64, native release build. See the [install commands and example](README.md#import).

| Task | Public API | Source owner |
| --- | --- | --- |
| Derive a verification key, sign a message and verify an Ed25519 signature | `signing_key_from_bytes`, `SigningKey.sign`, `SigningKey.verifying_key`, `VerifyingKey.verify` | `ed25519_impl/signatures.tg` |
| Derive keys, sign and verify using byte lists | `derive_public_key_bytes`, `sign_bytes`, `verify_bytes` | `ed25519_impl/signatures.tg` |
| Compute SHA-512 hashes | `sha512` | `ed25519_impl/hash/sha512.tg` |

Use a trusted 32-byte seed for real signing keys. The hex API accepts complete even-length lowercase hex. `signing_key_generate` is for tests.

## Source ownership

- `ed25519_impl/signatures.tg`
- `ed25519_impl/curve/points.tg`
- `ed25519_impl/exports/ed25519_api.tg`
- `ed25519_impl/exports/gf25519_and_points.tg`
- `ed25519_impl/exports/sha512.tg`
- `ed25519_impl/hash/sha512.tg`

## Public API

- `ed25519_impl/curve/points.tg` — `car25519(o: Array[int, 16])`
- `ed25519_impl/curve/points.tg` — `gf_121665()`
- `ed25519_impl/curve/points.tg` — `gf_add(a: Array[int, 16], b: Array[int, 16])`
- `ed25519_impl/curve/points.tg` — `gf_D()`
- `ed25519_impl/curve/points.tg` — `gf_D2()`
- `ed25519_impl/curve/points.tg` — `gf_I()`
- `ed25519_impl/curve/points.tg` — `gf_mul(a: Array[int, 16], b: Array[int, 16])`
- `ed25519_impl/curve/points.tg` — `gf_one()`
- `ed25519_impl/curve/points.tg` — `gf_select(p: Array[int, 16], q: Array[int, 16], b: int)`
- `ed25519_impl/curve/points.tg` — `gf_sq(a: Array[int, 16])`
- `ed25519_impl/curve/points.tg` — `gf_sub(a: Array[int, 16], b: Array[int, 16])`
- `ed25519_impl/curve/points.tg` — `gf_X()`
- `ed25519_impl/curve/points.tg` — `gf_Y()`
- `ed25519_impl/curve/points.tg` — `gf_zero()`
- `ed25519_impl/curve/points.tg` — `inv25519(i: Array[int, 16])`
- `ed25519_impl/curve/points.tg` — `neq25519(a: Array[int, 16], b: Array[int, 16])`
- `ed25519_impl/curve/points.tg` — `pack_point(p: Array[int, 64])`
- `ed25519_impl/curve/points.tg` — `pack25519(n: Array[int, 16])`
- `ed25519_impl/curve/points.tg` — `par25519(a: Array[int, 16])`
- `ed25519_impl/curve/points.tg` — `point_add(p: Array[int, 64], q: Array[int, 64])`
- `ed25519_impl/curve/points.tg` — `point_decompress_ok(p: list[int])`
- `ed25519_impl/curve/points.tg` — `point_get(p: Array[int, 64], coord: int)`
- `ed25519_impl/curve/points.tg` — `point_make(x: Array[int, 16], y: Array[int, 16], z: Array[int, 16], t: Array[int, 16])`
- `ed25519_impl/curve/points.tg` — `point_select(p: Array[int, 64], q: Array[int, 64], b: int)`
- `ed25519_impl/curve/points.tg` — `pow2_table(n: int)`
- `ed25519_impl/curve/points.tg` — `pow2523(i: Array[int, 16])`
- `ed25519_impl/curve/points.tg` — `scalarbase(s: list[int])`
- `ed25519_impl/curve/points.tg` — `scalarmult(q: Array[int, 64], s: list[int])`
- `ed25519_impl/curve/points.tg` — `unpack25519(n: list[int])`
- `ed25519_impl/curve/points.tg` — `unpackneg(p: list[int])`
- `ed25519_impl/hash/sha512.tg` — `be_bytes_to_u64(data: list[int], offset: int)`
- `ed25519_impl/hash/sha512.tg` — `big_sigma0(x: u64)`
- `ed25519_impl/hash/sha512.tg` — `big_sigma1(x: u64)`
- `ed25519_impl/hash/sha512.tg` — `ch(x: u64, y: u64, z: u64)`
- `ed25519_impl/hash/sha512.tg` — `maj(x: u64, y: u64, z: u64)`
- `ed25519_impl/hash/sha512.tg` — `sha512_h0()`
- `ed25519_impl/hash/sha512.tg` — `sha512_k()`
- `ed25519_impl/hash/sha512.tg` — `sha512_pad(message: list[int])`
- `ed25519_impl/hash/sha512.tg` — `sha512_rotr(x: u64, n: int)`
- `ed25519_impl/hash/sha512.tg` — `sha512(message: list[int])`
- `ed25519_impl/hash/sha512.tg` — `small_sigma0(x: u64)`
- `ed25519_impl/hash/sha512.tg` — `small_sigma1(x: u64)`
- `ed25519_impl/hash/sha512.tg` — `u64_to_be_bytes(v: u64, out: list[int])`
- `ed25519_impl/signatures.tg` — `clamp_scalar(d: list[int])`
- `ed25519_impl/signatures.tg` — `concat_bytes(a: list[int], b: list[int])`
- `ed25519_impl/signatures.tg` — `derive_public_key_bytes(seed: list[int])`
- `ed25519_impl/signatures.tg` — `group_order_l()`
- `ed25519_impl/signatures.tg` — `modL(x_in: list[int])`
- `ed25519_impl/signatures.tg` — `reduce64(r: list[int])`
- `ed25519_impl/signatures.tg` — `sign_bytes(seed: list[int], message: list[int])`
- `ed25519_impl/signatures.tg` — `sign(self, message_hex: str)`
- `ed25519_impl/signatures.tg` — `signing_key_from_bytes(seed_hex: str)`
- `ed25519_impl/signatures.tg` — `signing_key_generate()`
- `ed25519_impl/signatures.tg` — `slice_bytes(a: list[int], start: int, end: int)`
- `ed25519_impl/signatures.tg` — `to_bytes(self)`
- `ed25519_impl/signatures.tg` — `verify_bytes(pk: list[int], message: list[int], signature: list[int])`
- `ed25519_impl/signatures.tg` — `verify(self, message_hex: str, signature_hex: str)`
- `ed25519_impl/signatures.tg` — `verifying_key(self)`

## Dependencies

- `ed25519_impl/exports/ed25519_api.tg` → `ed25519_impl.signatures`
- `ed25519_impl/exports/ed25519_api.tg` → `gf25519_and_points`
- `ed25519_impl/exports/ed25519_api.tg` → `hexcodec`
- `ed25519_impl/exports/ed25519_api.tg` → `random`
- `ed25519_impl/exports/ed25519_api.tg` → `sha512`
- `ed25519_impl/exports/gf25519_and_points.tg` → `ed25519_impl.curve.points`
- `ed25519_impl/exports/sha512.tg` → `ed25519_impl.hash.sha512`
- `ed25519_impl/signatures.tg` → `gf25519_and_points`
- `ed25519_impl/signatures.tg` → `hexcodec`
- `ed25519_impl/signatures.tg` → `random`
- `ed25519_impl/signatures.tg` → `sha512`
