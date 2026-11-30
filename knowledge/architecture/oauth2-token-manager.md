---
type: Architecture
title: OAuth2 token manager and token store
description: "TokenManager caches access tokens, refreshes with one retry, rotates refresh tokens, and can persist them in a fingerprinted private file"
tags: [oauth2, tokens, xoauth2, refresh]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["src/oauth2.rs"]
---

## Providers (`src/oauth2.rs`)

`OAuth2Provider::parse` accepts google or gmail and microsoft, outlook or office365 (case-insensitive). Token URLs: Google `https://oauth2.googleapis.com/token`, Microsoft `https://login.microsoftonline.com/common/oauth2/v2.0/token`. The refresh request sends only grant_type, client_id, refresh_token and, for confidential clients, client_secret; no scope. There is no device-code flow in this file (the CLI and docs cover setup).

## get_access_token

1. A host-managed access token is returned as is, never refreshed.
2. A cached token is returned while now plus 600 s is before its expiry.
3. Otherwise refresh; on failure log, sleep 1 s, retry once, then `AuthFailed`.

A client is public when its secret is empty, `none` or `public`. A non-2xx refresh response becomes `AuthFailed` including the body. `expires_in` defaults to 3600 s. The cache lock is not held during the network call, so concurrent callers can refresh the same account at once (reported, with no single-flight).

## Rotation and store

A new, different refresh token from the provider is kept in memory and, when `MAIL_OAUTH2_TOKEN_STORE` is set, saved to that JSON file under key `{kind}:{account}` with a SHA-256 fingerprint of the env refresh token it replaced. On startup an entry is loaded only if its fingerprint matches the current env token, so a changed env token wins. Accounts with a static access token are skipped. The file holds rotated tokens in plaintext, created with mode 0600 on Unix (written to a temp file then renamed; no explicit protection on Windows). Read and write failures are logged once and never fatal.

## XOAUTH2

`xoauth2_sasl` builds `user=<u>\x01auth=Bearer <t>\x01\x01`; `XOAuth2Authenticator` returns it on the first challenge.

## Source

Reported by a read-only review of `src/oauth2.rs` (2026-11-30); the hardcoded 1 s sleep and 30 s request timeout were checked in code.

# Related Concepts
- [OAuth2 may use a host-managed access token](../decisions/oauth2-host-managed-access-token.md): Host-managed token handling
