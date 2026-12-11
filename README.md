# tigr-ed25519

Ed25519 digital signatures and X25519 Diffie-Hellman key exchange in pure Tigr. Keys and messages are hex-encoded strings.

## Install

```
daomai install tigr-ed25519
```

## Quick start

```tigr
import ed25519_api

# Generate a keypair
sk = ed25519_api.signing_key_generate()
vk = sk.verifying_key()

# Sign a message (hex-encoded bytes)
msg_hex: str = "deadbeef"
sig_hex: str = sk.sign(msg_hex)

# Verify
ok: bool = vk.verify(msg_hex, sig_hex)
print(str(ok))   # True

# Load an existing key from hex seed
sk2 = ed25519_api.signing_key_from_bytes(sk.to_bytes())
```

## API

### `signing_key_generate() -> SigningKey`
Generate a new random signing key.

### `signing_key_from_bytes(seed_hex: str) -> SigningKey`
Load a signing key from a 32-byte hex-encoded seed.

### `SigningKey`
A 32-byte Ed25519 signing key.

- `sign(message_hex: str) -> str` — Sign a hex-encoded message; returns a 64-byte hex signature.
- `verifying_key() -> VerifyingKey` — Derive the corresponding public key.
- `to_bytes() -> str` — Return the hex-encoded seed.

### `VerifyingKey`
A 32-byte Ed25519 public key.

- `verify(message_hex: str, signature_hex: str) -> bool` — Return `True` when the signature is valid.
- `to_bytes() -> str` — Return the hex-encoded public key.

### Low-level helpers

- `sign_bytes(seed: list[int], message: list[int]) -> list[int]` — Raw sign over byte lists.
- `verify_bytes(pk: list[int], message: list[int], signature: list[int]) -> bool` — Raw verify.
- `derive_public_key_bytes(seed: list[int]) -> list[int]` — Derive public key from seed bytes.

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ✅ |
| Android ARM64 | ✅ |

## License
MIT or Apache-2.0 — see LICENSE files.
