# Upstream References & Attribution

`verx-auth` contains **no `vendor/` folder**. All Milestone 1 packages are written cleanly in pure Blood `0.0.25` (`caps: []`), drawing security invariants, constants, and attack test cases from the following reference implementations:

| Reference | Source | What Was Referenced / Aligned |
| --- | --- | --- |
| `mbt-auth` (`opraying/auth@0.1.0`, Apache-2.0) | Internal MoonBit predecessor (`e793bd80`) | Versioned AEAD `SecretKeyRing` (`v1.<kid>.<nonce>.<ct>` + rotation + AAD binding), fixed-diagnostic redacted `AuthError`, PKCE S256 & OIDC `at_hash`, one-time state/nonce CAS, exclusive identity linking (no silent auto-link), security attack suite |
| `blood-objc/server/sessions` & `server/sign_in` | Internal Blood server modules | Exact session rules (`idle=604_800`, `longest=2_592_000`, `touch=60`, `fresh=900`), `__Host-session` cookie, Cookie+Bearer 400 rejection, Fetch Metadata + Origin CSRF 403, ticket-bound 6-digit OTP (`ttl=600`, `max_tries=5`, `email_burst=3`, `source_burst=20`, exponential backoff `60..3600`, `calm=86400`), strict `Site` & email normalization |
| `lucia` (TypeScript, MIT) | `lucia-auth/lucia` | Opaque 32-byte session token hashing (SHA-256 only in DB), sliding/idle vs absolute session lifetime, CSRF origin verification patterns |
| `effect-auth` / `yielded-auth` / `pion-auth` (TypeScript) | Effect-style auth & crypto references | Redacted secret types, scoped AEAD/HMAC domain separation, pure service/layer dependency injection without global singletons |
| Blood community auth repos (studied for M1/M2) | `baronunread/blood-oath` (MIT), `ericfode/blood-passkey` (MIT), `travisjeffery/blood-oidc` (MIT), `travisjeffery/blood-totp` (MIT), `jamesward/blood-jwt` (MIT) | Evaluated in F3 architecture report; `blood-oath` was NOT vendored, while `blood-passkey`, `blood-totp`, `blood-oidc`, and `blood-jwt` inform Milestone 2 |
