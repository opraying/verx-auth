# verx-auth

Pure-Blood (`0.0.25`) authentication, MFA, WebAuthn Passkey, OIDC RP, **OAuth 2.1 / OIDC Identity Provider (IdP)**, **RFC 8628 CLI Device Authorization Grant**, Elm sign-in flow, built-in `bsqlite` plain-SQL persistence, and native Blood `http` adapter library for full-stack cross-platform apps.
Designed as the standalone identity layer alongside [`opraying/verx-sync`](https://github.com/opraying/verx-sync) and [`opraying/verx-cloud`](https://github.com/opraying/verx-cloud) (zero overlap: `verx-auth` proves **who you are + session/OAuth state**, `verx-sync` manages **device seats + E2EE sync**, and `verx-cloud` handles **releases + billing + observability**).

## Architecture & Packages

All core packages are strictly `caps: []` with zero FFI/unsafe and no vendored third-party code; storage, keychains, mail delivery, JWS/ES256/RS256 verifiers, entropy, and wall clocks are injected via Blood `service` / `layer` / `provide` abstractions. `pkg/sqlite` uses Blood's built-in `bsqlite` (`source: .Blood`) for WAL plain-SQL persistence, and `pkg/http_api` uses Blood's built-in `http` (`source: .Blood`) to expose a drop-in `http.App` for `verx/server/serving`.

| Path | Package / Namespace | Caps | Responsibilities |
| --- | --- | --- | --- |
| `pkg/core` | `auth.core` | `[]` | Constant-time equality (`ct_eq`), RFC 4648 Base64URL & Base32, RFC 7636 PKCE S256, OIDC `at_hash`, single-use `NonceStore`, versioned ChaCha20-Poly1305 `SecretKeyRing` with rotation & AAD binding, `Site` origin & open-redirect guards, fixed-diagnostic redacted `AuthError` |
| `pkg/session` | `auth.session` | `[]` | 32-byte opaque sessions (SHA-256 hash stored), 7d idle / 30d longest / 60s touch / 15m `fresh` + step-up `elevate`, `list_active` (omits `token_hash`), ownership-enforced `revoke_by_id`, `end_all`, `parse_cookie`, Cookie+Bearer 400 rejection, Fetch Metadata + Origin CSRF 403 |
| `pkg/otp` | `auth.otp` | `[]` | Ticket-bound 6-digit email OTP (10m TTL, 5 tries void, single-use), HMAC-blinded digests, per-source (20) & per-email (3) exponential backoff (60s..3600s, 24h calm reset), opaque random `user_id`, strict **no automatic account linking by email** |
| `pkg/totp` | `auth.totp` | `[]` | RFC 4226 HOTP & RFC 6238 TOTP (SHA-1/256/512, 6/8 digits, configurable step/skew), `otpauth://` URI builder, same-window & skew-window replay protection (`last_accepted_step`), single-use keyed-hash recovery codes (`XXXX-XXXX`), `TotpStore` |
| `pkg/passkey` | `auth.passkey` | `[]` | Sans-I/O WebAuthn registration & assertion verification: `clientDataJSON`, binary `authenticatorData`, CBOR+COSE public keys (ES256/EdDSA/RS256), built-in pure Ed25519 + pluggable `SignatureVerifier`, `signCount` clone detection (iCloud Keychain `0 -> 0` compatible), `PasskeyStore` |
| `pkg/oidc` | `auth.oidc` | `[]` | Sans-I/O OIDC RP + OAuth2 client: Discovery validation, PKCE S256 + single-use state/nonce, query & **Apple `form_post`** callbacks, strict ID Token verification (rejects `alg: none`, `azp`, `exp/nbf/iat`, `nonce`, `at_hash`, boolean `email_verified`), `JwksCache` with `Cache-Control` TTL & anti-stampede rate limit, Apple / Google / GitHub presets |
| `pkg/oauth_server` | `auth.oauth_server` | `[]` | **Production OAuth 2.1 / OIDC Identity Provider (IdP)**: client registration (public & confidential, hashed secrets + rotation), Authorization Code + mandatory PKCE S256 (with RFC 8252 `127.0.0.1`/`[::1]` CLI loopback redirect), **RFC 8628 CLI Device Authorization Grant** (`XXXX-XXXX` user codes, `authorization_pending`/`slow_down`/`access_denied`/`expired_token`), Consent grants, Ed25519 `id_token` + JWKS/Discovery, Refresh Token rotation with replay full-family revocation, RFC 7009 Revoke, RFC 7662 Introspect, OIDC UserInfo |
| `pkg/client` | `auth.client` | `[]` | Cross-platform `TokenManager` with `SecretKeyRing`-sealed bundles, `SecretVault` with **`VaultError.NotNow` lock survival** (never signs out when device is locked), offline grace, single-flight `RefreshGate`, loopback/system-browser PKCE helpers |
| `pkg/projection` | `auth.projection` | `[]` | Plain-SQL DDL (`schema_ddl()`) & parameterized DML builders (`SqlStmt`) for SQLite tables (`auth_accounts`, `auth_sessions`, `auth_otp_tickets`, `auth_identities`, `auth_passkeys`, `auth_totp`) + `SqlSink` |
| `pkg/sqlite` | `auth.sqlite` | `bsqlite` | Built-in `bsqlite` WAL plain-SQL persistence layers for all 7 stores: `SessionStoreSqlite`, `AccountStoreSqlite`, `OtpStoreSqlite`, `TotpStoreSqlite`, `PasskeyStoreSqlite`, `NonceStoreSqlite`, and `OAuthStoreSqlite` (with `apply_schema()` for shared DB handles) |
| `pkg/flow` | `auth.flow` | `[]` | Reusable Elm-style sign-in & account security state machine (`AuthFlowModel`, `AuthFlowMsg`, `dispatch`, `AuthStep`) for `verx` GUI apps, plus zero-mock `AuthTransport.InProcess` |
| `pkg/http_api` | `auth.http_api` | `http` | Native Blood built-in `http` (`source: .Blood`) adapter exposing `AuthApp: http.App`, 18 auth routes + 12 OAuth 2.1 / OIDC / Device Flow / grants routes (`/.well-known/openid-configuration`, `/.well-known/jwks.json`, `/oauth/authorize`, `/oauth/token`, `/oauth/device/authorize`, `/oauth/device/verify`, `/oauth/revoke`, `/oauth/introspect`, `/oauth/userinfo`, `GET /oauth/grants`, `DELETE /oauth/grants/{clientId}`), and reusable session middleware |

## v0.4.0: OAuth 2.1 / OIDC Identity Provider

See [CHANGELOG.md](CHANGELOG.md) for the release summary.

- **OAuth 2.1 Authorization Server**: `auth.oauth_server` supports public and confidential clients, Authorization Code with mandatory PKCE S256 at `/oauth/authorize` and `POST /oauth/token`, refresh token rotation with full-family revocation on replay, RFC 7009 revocation, and RFC 7662 introspection.
- **OIDC Discovery / JWKS**: `GET /.well-known/openid-configuration` publishes provider metadata; `GET /.well-known/jwks.json` publishes the public keys for verifying Ed25519 ID tokens. `GET /oauth/userinfo` returns OpenID Connect user information.
- **RFC 8628 Device Flow**: a CLI starts the flow with `POST /oauth/device/authorize`; the user approves or denies it through `POST /oauth/device/verify`; the CLI polls `POST /oauth/token` with grant type `urn:ietf:params:oauth:grant-type:device_code`.
- **User grants**: both endpoints require an authenticated session and operate only on that user's grants.
  - `GET /oauth/grants` returns the user's grants with `client_id`, `client_name`, `scopes`, `granted_at`, and `active_tokens`.
  - `DELETE /oauth/grants/{clientId}` atomically removes the user's consent for that client and revokes all of the user's active access and refresh tokens for it. The response contains `ok`, `client_id`, and `revoked_tokens`.
- **SQLite persistence**: `auth.sqlite.OAuthStoreSqlite` implements `auth.oauth_server.OAuthStore` on built-in `bsqlite`, storing clients (`oauth_clients`), consents (`oauth_consents`), authorization codes (`oauth_auth_codes`), device codes (`oauth_device_codes`), and tokens (`oauth_tokens`). `auth.sqlite.apply_schema()` initializes the shared schema.
- **Garbage collection**: `auth.sqlite.prune_all_expired(now_s, session_idle_before, session_longest_before)` deletes expired rows from six tables: `auth_sessions`, `auth_otp_tickets`, `auth_nonces`, `oauth_auth_codes`, `oauth_device_codes`, and `oauth_tokens`. Sessions are removed when `last_seen <= session_idle_before` or `created_at <= session_longest_before`; the other tables use `expires_at <= now_s`. All timestamps are Unix seconds. The returned `auth.sqlite.PruneReport` contains per-table counts and `total`. Each table is pruned separately; the call is not a single transaction.

## Quick Verification

```bash
blood check
BLOOD_NO_VERDICT_CACHE=1 blood test
blood run example.quickstart.main
blood run example.full_flow.main
blood run example.oauth_cli_flow.main
```

## Examples

- `examples/quickstart` — Minimal OTP sign-in, session verification, and logout.
- `examples/full_flow` — Full MFA (OTP + TOTP + Passkey + OIDC) + Elm `auth.flow` + `http.App` flow.
- `examples/oauth_cli_flow` — End-to-end CLI OAuth 2.1 PKCE S256 (RFC 8252 loopback) + RFC 8628 Device Authorization Grant + Refresh Token rotation & replay protection.
