# verx-auth

Pure-Blood (`0.0.25`) authentication, MFA, WebAuthn Passkey, OIDC, Elm sign-in flow, and native Blood `http` adapter library for full-stack cross-platform apps.
Designed as the standalone identity layer alongside [`opraying/verx-sync`](https://github.com/opraying/verx-sync) and [`opraying/verx-cloud`](https://github.com/opraying/verx-cloud) (zero overlap: `verx-auth` proves **who you are + session state**, `verx-sync` manages **device seats + E2EE sync**, and `verx-cloud` handles **releases + billing + observability**).

## Architecture & Packages

All 10 core packages are strictly `caps: []` with zero FFI/unsafe and no `vendor/` folder; storage, keychains, mail delivery, JWS/ES256/RS256 verifiers, entropy, and wall clocks are injected via Blood `service` / `layer` / `provide` abstractions. Only `pkg/http_api` depends on Blood's official built-in `http` (`source: .Blood`) package to expose a drop-in `http.App` and reusable session middleware for `verx/server/serving`.

| Path | Package / Namespace | Caps | Responsibilities |
| --- | --- | --- | --- |
| `pkg/core` | `auth.core` | `[]` | Constant-time equality (`ct_eq`), RFC 4648 Base64URL & Base32, RFC 7636 PKCE S256, OIDC `at_hash`, single-use `NonceStore`, versioned ChaCha20-Poly1305 `SecretKeyRing` with rotation & AAD binding, `Site` origin & open-redirect guards, fixed-diagnostic redacted `AuthError` |
| `pkg/session` | `auth.session` | `[]` | 32-byte opaque sessions (SHA-256 hash stored), 7d idle / 30d longest / 60s touch / 15m `fresh` + step-up `elevate`, `list_active` (omits `token_hash`), ownership-enforced `revoke_by_id`, `end_all`, `parse_cookie`, Cookie+Bearer 400 rejection, Fetch Metadata + Origin CSRF 403 |
| `pkg/otp` | `auth.otp` | `[]` | Ticket-bound 6-digit email OTP (10m TTL, 5 tries void, single-use), HMAC-blinded digests, per-source (20) & per-email (3) exponential backoff (60s..3600s, 24h calm reset), opaque random `user_id`, strict **no automatic account linking by email** |
| `pkg/totp` | `auth.totp` | `[]` | RFC 4226 HOTP & RFC 6238 TOTP (SHA-1/256/512, 6/8 digits, configurable step/skew), `otpauth://` URI builder, same-window & skew-window replay protection (`last_accepted_step`), single-use keyed-hash recovery codes (`XXXX-XXXX`), `TotpStore` |
| `pkg/passkey` | `auth.passkey` | `[]` | Sans-I/O WebAuthn registration & assertion verification: `clientDataJSON`, binary `authenticatorData`, CBOR+COSE public keys (ES256/EdDSA/RS256), built-in pure Ed25519 + pluggable `SignatureVerifier`, `signCount` clone detection (iCloud Keychain `0 -> 0` compatible), `PasskeyStore` |
| `pkg/oidc` | `auth.oidc` | `[]` | Sans-I/O OIDC RP + OAuth2 client: Discovery validation, PKCE S256 + single-use state/nonce, query & **Apple `form_post`** callbacks, strict ID Token verification (rejects `alg: none`, `azp`, `exp/nbf/iat`, `nonce`, `at_hash`, boolean `email_verified`), `JwksCache` with `Cache-Control` TTL & anti-stampede rate limit, Apple / Google / GitHub presets, no-auto-link resolution |
| `pkg/client` | `auth.client` | `[]` | Cross-platform `TokenManager` with `SecretKeyRing`-sealed bundles, `SecretVault` with **`VaultError.NotNow` lock survival** (never signs out when device is locked), offline grace, single-flight `RefreshGate`, loopback/system-browser PKCE helpers |
| `pkg/projection` | `auth.projection` | `[]` | Plain-SQL DDL (`schema_ddl()`) & parameterized DML builders (`SqlStmt`) for 6 SQLite tables (`auth_accounts`, `auth_sessions`, `auth_otp_tickets`, `auth_identities`, `auth_passkeys`, `auth_totp`) + `SqlSink` |
| `pkg/flow` | `auth.flow` | `[]` | Reusable Elm-style sign-in & account security state machine (`AuthFlowModel`, `AuthFlowMsg`, `dispatch`, `AuthStep`) for `verx` GUI apps, plus zero-mock `AuthTransport.InProcess` |
| `pkg/http_api` | `auth.http_api` | `http` | Native Blood built-in `http` (`source: .Blood`) adapter exposing `AuthApp: http.App`, 18 auth routes (OTP, Session, TOTP, Passkey, OIDC/Apple `form_post`), and reusable `authenticate_http_request` + `Set-Cookie` helpers |
| `pkg/audit` | `auth.audit` | `[]` | Adversarial security & edge-case regression suite covering OTP, sessions, CSRF, TOTP, Passkey/WebAuthn, OIDC/Apple, Client `NotNow`, and SQL projection |
| `examples/quickstart` | `example.quickstart` | `[.Stdio]` | Minimal Email OTP → Session → CSRF/Bearer → KeyRing handoff demo |
| `examples/full_flow` | `example.full_flow` | `[.Stdio]` | Full 7-stage end-to-end showcase (OTP → Session → TOTP → Passkey → Apple OIDC → Client `TokenManager` → SQL Projection → `verx-sync` handoff) |

## Using in a Blood Project

Add only the `auth.*` packages you need via Blood `.Git` dependencies:

```blood
deps: [
    Dep { name: "auth.core", source: .Git { url: "https://github.com/opraying/verx-auth.git", tag: "v0.2.0", path: "pkg/core" } }
    Dep { name: "auth.session", source: .Git { url: "https://github.com/opraying/verx-auth.git", tag: "v0.2.0", path: "pkg/session" } }
    Dep { name: "auth.otp", source: .Git { url: "https://github.com/opraying/verx-auth.git", tag: "v0.2.0", path: "pkg/otp" } }
    Dep { name: "auth.totp", source: .Git { url: "https://github.com/opraying/verx-auth.git", tag: "v0.2.0", path: "pkg/totp" } }
    Dep { name: "auth.passkey", source: .Git { url: "https://github.com/opraying/verx-auth.git", tag: "v0.2.0", path: "pkg/passkey" } }
    Dep { name: "auth.oidc", source: .Git { url: "https://github.com/opraying/verx-auth.git", tag: "v0.2.0", path: "pkg/oidc" } }
    Dep { name: "auth.client", source: .Git { url: "https://github.com/opraying/verx-auth.git", tag: "v0.2.0", path: "pkg/client" } }
    Dep { name: "auth.projection", source: .Git { url: "https://github.com/opraying/verx-auth.git", tag: "v0.2.0", path: "pkg/projection" } }
    Dep { name: "auth.flow", source: .Git { url: "https://github.com/opraying/verx-auth.git", tag: "v0.2.0", path: "pkg/flow" } }
    Dep { name: "auth.http_api", source: .Git { url: "https://github.com/opraying/verx-auth.git", tag: "v0.2.0", path: "pkg/http_api" } }
]
```

When importing `auth.http_api`, include Blood's standard `http` capability grants in your `workspace.blood`:

```blood
grants: [
    Grant { via: ["http", "schedule"], caps: [.Clock] }
    Grant { via: ["http", "tls"], caps: [.Fs] }
    Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
]
```

## Quickstart & Examples

```bash
blood pkg lock
blood check
blood test
blood run example.quickstart.main
blood run example.full_flow.main
```

See [`INTEGRATION.md`](./INTEGRATION.md) for wiring `verx/server/serving`, `verx-cloud`'s `AuthBridge`, `auth.flow` inside `ui.Component`, host adapters (platform keychain/enclave, SQLite, mail, JOSE/OpenSSL verifiers), and composing with [`opraying/verx-sync`](https://github.com/opraying/verx-sync) (`sync.issuer`).

## License

MIT — see [`LICENSE`](./LICENSE).
