# verx-auth

Pure-Blood (`0.0.25`) authentication & session library for full-stack cross-platform apps.
Designed as the standalone identity counterpart to `opraying/verx-sync` (zero overlap: `verx-auth` proves **who you are + session state**, while `verx-sync` manages **device seats + E2EE sync**).

## Architecture & Packages

All core packages are strictly `caps: []` with zero FFI/unsafe; storage, mail delivery, entropy, and wall clocks are injected via Blood `service` / `layer` / `provide` abstractions.

| Path | Package / Namespace | Caps | Responsibilities |
| --- | --- | --- | --- |
| `pkg/core` | `auth.core` | `[]` | Constant-time equality (`ct_eq`), strict RFC 4648 Base64URL & Base32, RFC 7636 PKCE S256, OIDC `at_hash`, single-use `NonceStore`, versioned ChaCha20-Poly1305 `SecretKeyRing` with rotation & AAD binding, `Site` origin & open-redirect guards, fixed-diagnostic redacted `AuthError` |
| `pkg/session` | `auth.session` | `[]` | 32-byte opaque sessions (SHA-256 hash stored), 7d idle / 30d longest / 60s touch / 15m `fresh` + step-up `elevate`, session fixation defense, `end_all`, Cookie+Bearer ambiguity rejection (400), Fetch Metadata + Origin CSRF guard (403) |
| `pkg/otp` | `auth.otp` | `[]` | Ticket-bound 6-digit email OTP (10m TTL, 5 tries void, single-use), HMAC-blinded digests, per-source (20) & per-email (3) exponential backoff (60s..3600s, 24h calm reset), opaque random `user_id`, strict **no automatic account linking by email** |
| `pkg/audit` | `auth.audit` | `[]` | Security & attack regression test suite (replay, brute-force void, ticket-steal, backoff, fixation, DB leak, CSRF, tampered AAD/kid, open-redirect) |
| `examples/quickstart` | `example.quickstart` | `[.Stdio]` | End-to-end Email OTP → Session → CSRF/Bearer → KeyRing handoff to `verx-sync` |

## Quickstart

```bash
blood check
blood test
blood run example.quickstart.main
```

## Boundary with `verx-sync`

`verx-auth` verifies the user and returns an opaque `user_id` (`usr_<32-hex>`). Pass that `user_id` as `account_id` into `verx-sync`'s `sync.issuer` to mint Ed25519 device-seat `Lease`s. Neither library depends on the other.

## Roadmap

- **Milestone 1 (complete)**: `auth.core`, `auth.session`, `auth.otp`, `auth.audit`, `examples/quickstart`
- **Milestone 2 (planned)**: `auth.passkey` (WebAuthn/FIDO2), `auth.totp` (RFC 6238 + recovery codes), `auth.oidc` (Apple ES256 client-secret + `form_post`, Google, GitHub), `auth.jose`, `auth.client` (`TokenManager`)
