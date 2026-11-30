---
type: Decision
title: OAuth2 may use a host-managed access token
description: "MAIL_OAUTH2_<ID>_ACCESS_TOKEN is used as is and never refreshed or stored; client secret is optional"
tags: [oauth2, xoauth2, auth]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T18:22:39Z" }
status: stable
governance: constraint
code_refs: ["src/oauth2.rs"]
---

## Decision

A host that manages tokens can supply `MAIL_OAUTH2_<ID>_ACCESS_TOKEN` for IMAP and SMTP XOAUTH2. `TokenManager::get_access_token` returns it unchanged, with no refresh and no storage, and `CLIENT_ID` and `REFRESH_TOKEN` become optional.

## Constraints

- Environment or `.env` only, and only for `MAIL_OAUTH2_*`, not `MAIL_GRAPH_*`.
- `CLIENT_SECRET` is optional for every OAuth2 account; missing or empty means a public client.
- Rotated refresh tokens persist only to `MAIL_OAUTH2_TOKEN_STORE` when set, keyed by a fingerprint of the env token so a changed env token wins.
- Any IMAP LOGIN or AUTHENTICATE NO/BAD reply is `AuthFailed` with the server text, secrets removed.

## Source

AGENTS.md, v0.7.3 commits.

# Related Concepts
- [Config precedence: process env over TOML, transport env-only](config-toml-env-precedence.md): Token settings follow the env-only and precedence rules for config
- [TLS only, sanitized HTML, bounded outputs and timeouts](tls-only-and-bounded-output.md): Secrets in tokens must never be logged or returned
