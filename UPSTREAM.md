# Upstream References & Attribution

`verx-auth` contains **no vendored third-party code**. All library packages are written cleanly in pure Blood `0.0.25` (`caps: []`), drawing security invariants, RFC test vectors, and attack regressions from the following public specifications and open-source references:

| Reference | Source | What Was Referenced / Aligned |
| --- | --- | --- |
| `ericfode/blood-passkey` (MIT) | `v0.1.0` | Pure sans-I/O WebAuthn ceremony structure: `clientDataJSON` strict origin/crossOrigin/challenge validation, `authenticatorData` binary flags & `rpIdHash`, CBOR/COSE ES256/EdDSA/RS256 key parsing, `signCount` clone detection |
| `travisjeffery/blood-oidc` (MIT) | `v0.1.0` | OIDC Discovery HTTPS validation, strict ID Token claims (`alg: none` rejection, `azp` validation, `exp/nbf/iat` leeway, `nonce`, `at_hash`), `JwksCache` `Cache-Control` TTL clamping & unknown-`kid` anti-stampede rate limiting |
| `travisjeffery/blood-totp` (MIT) | `v0.1.0` | RFC 4226 HOTP / RFC 6238 TOTP (SHA-1/256/512, 6/8 digits), `otpauth://` URI encoding, replay window tracking & single-use recovery codes |
| `jamesward/blood-jwt` (MIT) | `jose` | JWS verifier pluggability boundary so hosts plug in ES256/RS256 via JOSE without pulling FFI into `caps: []` packages |
| `lucia` (TypeScript, MIT) | `lucia-auth/lucia` | Opaque 32-byte session token SHA-256 hashing, sliding idle vs absolute lifetime, CSRF origin verification |
| RFC 4648 / 6238 / 7636 / 8152 / 8949 & W3C WebAuthn L2 | IETF / W3C | Base64URL/Base32 canonical decoding, HOTP/TOTP test vectors, PKCE S256, COSE/CBOR key encoding, WebAuthn `signCount == 0` synced-passkey invariant |
