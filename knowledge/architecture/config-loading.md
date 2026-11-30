---
type: Architecture
title: "Config loading: settings map to typed ServerConfig"
description: "config_file.rs flattens TOML or .env plus process env into a MAIL_* settings map; config.rs validates it into typed accounts"
tags: [config, toml, dotenv, accounts]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["src/config.rs", "src/config_file.rs"]
---

## Flow

TOML `[settings]` and `[accounts.<id>.<protocol>]` are flattened into `MAIL_*` keys (`read_settings`). Legacy `.env` is used only when no file is selected and the default file does not exist. Process env overlays on top (empty or whitespace values count as unset). `ServerConfig::load` (`config.rs`) then validates and builds typed accounts.

## Path selection

`--config` wins, then `MAIL_CONFIG_FILE`, then `~/.mail-mcp/config.toml`. `MAIL_CONFIG_FILE=none` is an error for config commands but an opt-out at startup. The runtime falls back to env-only when there is no home directory or the default path is permission-denied.

## Account discovery and naming

Env keys look like `MAIL_<PROTO>_<ID>_<FIELD>`. Accounts are found by suffix scan: `_HOST` for IMAP and SMTP, `_PROVIDER` for OAuth2 and Graph, `_USER` for EWS. The id is the lowercased segment, with `DEFAULT` mapped to `default`; `work` and `work_` are distinct. TOML ids must be 1 to 64 chars, lowercase alphanumeric or underscore, starting alphanumeric. A `DEFAULT` IMAP account is required when no other account kind exists.

## Defaults

IMAP port 993 and secure true; SMTP port 587 and `starttls`. Write gates (`MAIL_IMAP_WRITE_ENABLED`, `MAIL_SMTP_WRITE_ENABLED`, `MAIL_DRAFTS_ENABLED`) default false. IMAP timeouts: connect 30000, greeting 15000, socket 300000 ms; SMTP connect 30000 ms and send 300000 ms (legacy `MAIL_SMTP_TIMEOUT_MS` honored). Cursor TTL 600 s, max 512 entries. `MAIL_IMAP_MAX_MAILBOXES` 200 (clamp 1..=10000); `MAIL_IMAP_SEARCH_CONCURRENCY` 4 (clamp 1..=8). `MAIL_ATTACHMENT_UPLOAD_DIR` must be an existing directory and is canonicalized; `MAIL_ATTACHMENT_DOWNLOAD_DIR` is only blank-filtered.

## Auth method selection

IMAP uses OAuth2 only when an OAuth2 config exists and PASS is missing. SMTP uses OAuth2 whenever an OAuth2 config exists, even with a PASS. EWS defaults CLIENT_ID to a built-in Microsoft id and CLIENT_SECRET to the literal `none`, which the token manager treats as a public client.

## File safety (`config_file.rs`)

- 1 MiB read and write limit; UTF-8 BOM and invalid UTF-8 rejected.
- Save takes an exclusive advisory lock on `.<name>.lock` (O_NOFOLLOW, mode 0600), refuses if the file changed since load, writes a 0600 temp file in the same directory, fsyncs, and renames. Symlinks are written through; dangling symlinks are refused. New parent directories get mode 0700.
- Comments survive edits (`toml_edit`).
- Secrets are `SecretString`; errors name keys and line numbers, never values.
- TOML cannot set transport, HTTP, `MAIL_UPDATE_CHECK`, or `ACCESS_TOKEN`.

## Source

Reported by a read-only review of `src/config.rs` and `src/config_file.rs` (2026-11-30). One open point: the code accepts `secure=false` for IMAP although a comment says TLS is enforced; where enforcement happens was not found (unverified).

# Related Concepts
- [Config precedence: process env over TOML, transport env-only](../decisions/config-toml-env-precedence.md): Implements the precedence decision
