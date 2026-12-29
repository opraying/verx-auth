# Upstream References & Attribution

`verx-auth` contains **no `vendor/` folder**. All library packages are written cleanly in pure Blood `0.0.25` (`caps: []`), drawing security invariants, RFC test vectors, and attack regressions from the following reference implementations:

| Reference | Source / Commit | What Was Referenced / Aligned |
| --- | --- | --- |
| `mbt-auth` (`opraying/auth@0.1.0`, Apache-2.0) | Internal MoonBit predecessor (`e793bd80`) | Versioned AEAD `SecretKeyRing` (`v1.<kid>.<nonce>.<ct>` + rotation + AAD), fixed-diagnostic redacted `AuthError`, PKCE S256 & OIDC `at_hash`, one-time state/nonce CAS, exclusive identity linking (no silent auto-link), Apple ES256 client-secret & `form_post`, `TokenManager` single-flight refresh, security attack suite |
| `blood-objc/server/sessions`, `server/sign_in`, `caps/safe` | Internal Blood modules | Session rules (`idle=604_800`, `longest=2_592_000`, `touch=60`, `fresh=900`, `__Host-session`, Cookie+Bearer 400, Fetch Metadata + Origin CSRF 403), ticket-bound 6-digit OTP (`ttl=600`, `max_tries=5`, backoff `60..3600`), `SecretVault.NotNow` locked-device survival invariant, plain-SQL projection pattern |
| `ericfode/blood-passkey` (MIT) | `v0.1.0` (studied in `study-auth/blood-passkey`) | Pure sans-I/O WebAuthn ceremony structure: `clientDataJSON` strict origin/crossOrigin/challenge validation, `authenticatorData` binary flags & `rpIdHash`, CBOR/COSE ES256/EdDSA/RS256 key parsing, `signCount` clone detection |
| `travisjeffery/blood-oidc` (MIT) | `v0.1.0` (studied in `study-auth/blood-oidc`) | OIDC Discovery HTTPS validation, strict ID Token claims (`alg: none` rejection, multi-`aud` `azp` requirement, `exp/nbf/iat` leeway, `nonce`, `at_hash`), `JwksCache` `Cache-Control` TTL clamping & unknown-`kid` anti-stampede rate limiting |
| `travisjeffery/blood-totp` (MIT) | `v0.1.0` | RFC 4226 HOTP / RFC 6238 TOTP (SHA-1/256/512, 6/8 digits), `otpauth://` URI encoding, replay window tracking & single-use recovery codes |
| `jamesward/blood-jwt` (MIT) | `9e184c78` (`blood-objc/vendor/auth/jose`) | JWS verifier pluggability boundary so hosts plug in ES256/RS256 via `jose` without pulling FFI into `caps: []` packages |
| `lucia` (TypeScript, MIT) | `lucia-auth/lucia` | Opaque 32-byte session token SHA-256 hashing, sliding idle vs absolute lifetime, CSRF origin verification |
| `effect-auth` / `yielded-auth` / `pion-auth` (TypeScript) | Effect-style auth & crypto references | Redacted secret types, domain-separated HMAC/AEAD, pure service/layer dependency injection without global singletons |
