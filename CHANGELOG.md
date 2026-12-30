# Changelog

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
