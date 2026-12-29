# Integration Guide

This document maps each package in `verx-auth` to its concrete host adapters, `verx/server/serving`, `verx-cloud`, `verx` GUI apps, and `opraying/verx-sync`.

All 10 core packages in `verx-auth` are strictly `caps: []` with zero FFI/unsafe; `pkg/http_api` wraps Blood's official built-in `http` (`source: .Blood`) package so servers can mount `verx-auth` directly without reinventing HTTP primitives.

---

## 1. Drop-In `verx/server/serving` Wiring (`auth.http_api`)

### 1.1 Mounting `AuthApp` on `serving.serve_on_signals`

```blood
provide {
    auth.http_api.AuthApp(auth_cfg),
    http.Exchange.FromApp,
    serving.Access,
    http.WorkerHandler.None,
    serving.Always,
} {
    serving.serve_on_signals(move server, signals)?
}
```

Mounted routes (all JSON responses enforce `Cache-Control: no-store`):
- `GET /auth/healthz`
- `POST /auth/otp/request`, `POST /auth/otp/verify` (sets `__Host-session` `Set-Cookie`)
- `GET /auth/session`, `GET /auth/sessions`, `POST /auth/sessions/{sessionId}/revoke`
- `POST /auth/logout`, `POST /auth/logout-all`
- `POST /auth/totp/enroll`, `POST /auth/totp/verify` (elevates `fresh_since`), `POST /auth/totp/recover`
- `POST /auth/passkey/register/{start,finish}`, `POST /auth/passkey/login/{start,finish}`
- `GET /auth/oidc/{provider}/start`, `GET|POST /auth/oidc/{provider}/callback` (supports query & Apple `form_post`)

### 1.2 Protecting Application Routes with `authenticate_http_request`

```blood
priv fn handle_private_route(req: http.Request, cfg: auth.http_api.AuthApiConfig) -> http.Response needs {
    auth.session.SessionStore,
    auth.core.WallClock,
} {
    let active = auth.http_api.authenticate_http_request(req, cfg) catch { e =>
        return http.Response.text(auth.core.AuthError.http_status(e), "{\"ok\":false}")
            .with_content_type("application/json")
            .with_header("Cache-Control", "no-store")
    }
    // active.session.user_id is verified, touched, and CSRF-checked.
    http.Response.text(200u16, "{\"user_id\":\"${active.session.user_id}\"}")
        .with_content_type("application/json")
        .with_header("Cache-Control", "no-store")
}
```

---

## 2. Wiring `verx-cloud`'s `AuthBridge` to `verx-auth`

`verx-cloud` defines a host-injectable `cloud.tenancy.AuthBridge` service so it never couples to a specific identity backend. Wire `verx-auth` in ~15 lines by delegating credential resolution to `auth.session.who` (or `auth.http_api.authenticate_http_request` for full cookie + CSRF verification at the HTTP edge):

```blood
pub layer AuthBridge.FromVerxAuth(
    rules: auth.session.SessionRules,
): cloud.tenancy.AuthBridge needs {
    auth.session.SessionStore,
    auth.otp.AccountStore,
    auth.core.WallClock,
} {
    fn resolve_session(credential: str) -> Option<cloud.tenancy.AuthPrincipal> fails { cloud.core.CloudError } {
        let sess = auth.session.who(credential, rules.clone()) catch { _ => return .None } ?? return .None
        let email = if (auth.otp.AccountStore.get_by_id(sess.user_id.clone()) catch { _ => .None }) is .Some(acct) {
            acct.email
        } else {
            ""
        }
        .Some(cloud.tenancy.AuthPrincipal {
            user_id: sess.user_id,
            email,
            auth_method: .Session,
        })
    }
}
```

---

## 3. Mounting `auth.flow` Inside a `verx` GUI `ui.Component`

`pkg/flow` (`auth.flow`, `caps: []`) provides a pure Elm-style state machine (`AuthFlowModel`, `AuthFlowMsg`, `dispatch`) that runs identically on macOS, iOS, Android, and Web:

```blood
// 1. Hold AuthFlowModel in your component state:
let model = auth.flow.AuthFlowModel.new("MacBook Pro")

// 2. Drive transitions via dispatch(model, msg) under AuthTransport:
//    - Tests / embedded single-process: AuthTransport.InProcess(in_process_cfg)
//    - Remote client: provide a host layer calling /auth/* on auth.http_api.AuthApp
provide { auth.flow.AuthTransport.InProcess(in_process_cfg) } {
    model = auth.flow.dispatch(model, .SelectEmail)
    model = auth.flow.dispatch(model, .SetEmail { email: "alice@example.com" })
    model = auth.flow.dispatch(model, .SubmitEmail)
    // Forward timer ticks for OTP resend cooldown:
    model = auth.flow.dispatch(model, .Tick { now_s: clock_now })
}

// 3. Render based on model.step:
//    .ChooseMethod | .EnterEmail | .EnterOtpCode { .. } | .MfaChallenge { .. }
//    | .PasskeyPrompt { .. } | .OidcRedirect { .. } | .SignedIn { user_id, email, sessions, .. }
```

---

## 4. Host Adapter Wiring

### 4.1 Platform Keychain / Secure Enclave → `auth.client.SecretVault`

| Host Keychain Adapter | `auth.client.SecretVault` | Notes |
| --- | --- | --- |
| `keep(key, bytes)` | `SecretVault.keep(key, value)` | Store the AEAD-sealed `SecretKeyRing` envelope string |
| `read(key)` | `SecretVault.read(key)` | Map locked-device `NotNow` → **`VaultError.NotNow`**; missing → `VaultError.NotFound` |
| `drop(key)` | `SecretVault.remove(key)` | Used only on explicit `TokenManager.sign_out()` |

> **Critical Invariant**: When the platform keychain returns `NotNow` (e.g., iOS/macOS keychain locked before first unlock), your adapter **MUST** map it to `VaultError.NotNow`. `auth.client.TokenManager` treats `.NotNow` as `TokenState.LockedRetryLater` and **never** clears local credentials or signs the user out.

### 4.2 System Browser / Native Sign-In → `auth.client` & `auth.oidc`

- Use `auth.client.start_browser_pkce` / `verify_browser_callback` with your platform system browser / `ASWebAuthenticationSession` loopback handler.
- For native Sign in with Apple on iOS/macOS, pass the returned `id_token` + `nonce` directly to `auth.oidc.verify_id_token` using `auth.oidc.apple_preset()`.

### 4.3 SQLite / Relational Store → `auth.projection` & Store Layers

Run `auth.projection.schema_ddl()` on database open/migration to create the 6 plain-SQL tables (`auth_accounts`, `auth_sessions`, `auth_otp_tickets`, `auth_identities`, `auth_passkeys`, `auth_totp`) with zero ORM/codegen:

- Implement `auth.projection.SqlSink` by executing each `SqlStmt { sql, params }` against prepared statements (binding `SqlParam.Text / Int / Bool / Null`).
- Implement `auth.session.SessionStore`, `auth.otp.OtpStore`, `auth.otp.AccountStore`, `auth.passkey.PasskeyStore`, and `auth.totp.TotpStore` directly on top of the same 6 tables using the parameterized DML helpers in `auth.projection`:
  - `auth.projection.update_passkey_sign_count_cas` enforces atomic `WHERE credential_id = ?2 AND sign_count = ?3` for WebAuthn clone detection.
  - `auth.projection.update_totp_last_step` enforces atomic `WHERE user_id = ?2 AND (last_accepted_step IS NULL OR last_accepted_step < ?1)` for TOTP replay protection.

### 4.4 JOSE / OpenSSL → `auth.passkey.SignatureVerifier` & `auth.oidc.JwsVerifier`

Both `auth.passkey` and `auth.oidc` verify **Ed25519 (`EdDSA`)** (and `HS256` for OIDC) purely in Blood `caps: []`. To enable **ES256 (P-256)** and **RS256 (RSA)** in production:

1. Provide a `layer HostPasskeyVerifier: auth.passkey.SignatureVerifier` that delegates `.Ed25519` to `std.crypto.ed25519_verify_bytes` and `.Es256` / `.Rs256` to your JOSE/OpenSSL library.
2. Provide a `layer HostJwsVerifier: auth.oidc.JwsVerifier` that delegates `"ES256"` / `"RS256"` to your JOSE/OpenSSL library using the parsed `auth.oidc.Jwk` from `auth.oidc.JwksCache`.
3. For Apple Sign-In server-side token exchange, call `auth.oidc.build_apple_client_secret_input(team_id, key_id, client_id, now_s, ttl_s)` and sign `signing_input` with your Apple P-256 private key.

---

## 5. Boundary with `opraying/verx-sync` (`sync.issuer`)

`verx-auth` and `verx-sync` have **zero dependency overlap** and a single clean handoff value:

1. `verx-auth` authenticates the user via Email OTP, Passkey, or OIDC (plus optional TOTP MFA) and validates the session via `auth.session.who`, returning an opaque `user_id` (`usr_<32-hex>`).
2. Your server route passes `sess.user_id` as `account_id` into `verx-sync`'s `sync.issuer` (email-session issuance channel) to mint an Ed25519 device-seat `Lease` (enforcing the 2-seat registry, rebind quota/cooldown, and `seat_epoch` revocation).
3. Neither library imports the other; both compose cleanly via Blood `.Git` dependencies.
