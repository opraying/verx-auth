# Integration Guide

This document maps each pure-Blood (`caps: []`) package in `verx-auth` to its concrete host adapters and its boundary with **`opraying/verx-sync`**.

All core packages in `verx-auth` are strictly `caps: []` with zero FFI/unsafe; hosts supply storage, platform keychains, HTTP transport, email delivery, and optional P-256/RSA signature verification via Blood `layer` / `provide`.

---

## 1. Host Adapter Wiring

### 1.1 Platform Keychain / Secure Enclave → `auth.client.SecretVault`

Map your platform keychain/enclave capability directly to `auth.client.SecretVault`:

| Host Keychain Adapter | `auth.client.SecretVault` | Notes |
| --- | --- | --- |
| `keep(key, bytes)` | `SecretVault.keep(key, value)` | Store the AEAD-sealed `SecretKeyRing` envelope string |
| `read(key)` | `SecretVault.read(key)` | Map locked-device `NotNow` → **`VaultError.NotNow`**; missing → `VaultError.NotFound` |
| `drop(key)` | `SecretVault.remove(key)` | Used only on explicit `TokenManager.sign_out()` |

> **Critical Invariant**: When the platform keychain returns `NotNow` (e.g., iOS/macOS keychain locked before first unlock), your adapter **MUST** map it to `VaultError.NotNow`. `auth.client.TokenManager` treats `.NotNow` as `TokenState.LockedRetryLater` and **never** clears local credentials or signs the user out.

### 1.2 System Browser / Native Sign-In → `auth.client` & `auth.oidc`

- Use `auth.client.start_browser_pkce` / `verify_browser_callback` with your platform system browser / `ASWebAuthenticationSession` loopback handler.
- For native Sign in with Apple on iOS/macOS, pass the returned `id_token` + `nonce` directly to `auth.oidc.verify_id_token` using `auth.oidc.apple_preset()`.

### 1.3 SQLite / Relational Store → `auth.projection` & Store Layers

Run `auth.projection.schema_ddl()` on database open/migration to create the 6 plain-SQL tables (`auth_accounts`, `auth_sessions`, `auth_otp_tickets`, `auth_identities`, `auth_passkeys`, `auth_totp`) with zero ORM/codegen:

- Implement `auth.projection.SqlSink` by executing each `SqlStmt { sql, params }` against prepared statements (binding `SqlParam.Text / Int / Bool / Null`).
- Implement `auth.session.SessionStore`, `auth.otp.OtpStore`, `auth.otp.AccountStore`, `auth.passkey.PasskeyStore`, and `auth.totp.TotpStore` directly on top of the same 6 tables using the parameterized DML helpers in `auth.projection`:
  - `auth.projection.update_passkey_sign_count_cas` enforces atomic `WHERE credential_id = ?2 AND sign_count = ?3` for WebAuthn clone detection.
  - `auth.projection.update_totp_last_step` enforces atomic `WHERE user_id = ?2 AND (last_accepted_step IS NULL OR last_accepted_step < ?1)` for TOTP replay protection.

### 1.4 HTTP Server Routes → `auth.session` & `auth.otp`

- **Sessions**: 32-byte random token (SHA-256 hex stored only), `idle=604_800` (7d), `longest=2_592_000` (30d), `touch=60` (60s debounce), `fresh=900` (15m step-up), `__Host-session` cookie on HTTPS, `parse_cookie` helper, Cookie+Bearer 400 rejection, Fetch Metadata + Origin CSRF 403.
- **Email OTP**: 6-digit code bound to a 32-byte requester ticket, 10m TTL, 5 tries void, HMAC-blinded digests, per-email (3) & per-source (20) exponential backoff (`60s..3600s`, 24h calm reset), opaque random `usr_<hex>` IDs, and strict **no automatic account linking by email**.

### 1.5 JOSE / OpenSSL → `auth.passkey.SignatureVerifier` & `auth.oidc.JwsVerifier`

Both `auth.passkey` and `auth.oidc` verify **Ed25519 (`EdDSA`)** (and `HS256` for OIDC) purely in Blood `caps: []`. To enable **ES256 (P-256)** and **RS256 (RSA)** in production:

1. Provide a `layer HostPasskeyVerifier: auth.passkey.SignatureVerifier` that delegates `.Ed25519` to `std.crypto.ed25519_verify_bytes` and `.Es256` / `.Rs256` to your JOSE/OpenSSL library.
2. Provide a `layer HostJwsVerifier: auth.oidc.JwsVerifier` that delegates `"ES256"` / `"RS256"` to your JOSE/OpenSSL library using the parsed `auth.oidc.Jwk` from `auth.oidc.JwksCache`.
3. For Apple Sign-In server-side token exchange, call `auth.oidc.build_apple_client_secret_input(team_id, key_id, client_id, now_s, ttl_s)` and sign `signing_input` with your Apple P-256 private key.

---

## 2. Boundary with `opraying/verx-sync` (`sync.issuer`)

`verx-auth` and `verx-sync` have **zero dependency overlap** and a single clean handoff value:

1. `verx-auth` authenticates the user via Email OTP, Passkey, or OIDC (plus optional TOTP MFA) and validates the session via `auth.session.who`, returning an opaque `user_id` (`usr_<32-hex>`).
2. Your server route passes `sess.user_id` as `account_id` into `verx-sync`'s `sync.issuer` (email-session issuance channel) to mint an Ed25519 device-seat `Lease` (enforcing the 2-seat registry, rebind quota/cooldown, and `seat_epoch` revocation).
3. Neither library imports the other; both compose cleanly via Blood `.Git` dependencies.
