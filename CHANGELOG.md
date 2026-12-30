# Changelog

## Unreleased

- Added configurable `device_verification_uri`, defaulting to `${issuer}/device`, which rejects the POST device verification API as a user-facing page.
- Added configurable `scopes_supported` for OpenID Connect discovery.
- Every successful refresh now rotates the refresh token. Reuse revokes the entire token family, and garbage collection retains rotated refresh tokens while any token in the family remains live.
- Verified standalone login, CSRF protection, and logout with `oauth_server: .None`, without an OAuth store.
- Added `GET /auth/me` as an alias of `GET /auth/session`.

## v0.4.0

- Added the OAuth 2.1 authorization server with mandatory PKCE S256, refresh token rotation, token revocation, and introspection.
- Added OIDC Discovery and JWKS endpoints (`GET /.well-known/openid-configuration`, `GET /.well-known/jwks.json`), Ed25519 ID tokens, and UserInfo.
- Added the RFC 8628 Device Authorization Grant for CLI and headless clients.
- Added session-authenticated user grant management: `GET /oauth/grants` and `DELETE /oauth/grants/{clientId}`.
- Added `auth.sqlite.OAuthStoreSqlite` persistence on built-in `bsqlite`.
- Added `auth.sqlite.prune_all_expired` to remove expired rows from six authentication and OAuth tables.

## Earlier releases

- **v0.3.0**: Added built-in `bsqlite` plain-SQL persistence (`auth.sqlite`).
- **v0.2.1**: Fixed sibling package names for Git consumers.
- **v0.2.0**: Added the native `auth.http_api` adapter and `auth.flow` sign-in flow.
