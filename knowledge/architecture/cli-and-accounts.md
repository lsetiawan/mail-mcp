---
type: Architecture
title: "CLI: config and accounts commands"
description: "config init/validate and accounts list/add/edit/remove/test; secrets are prompted, never echoed; stray args fall back to running the server"
tags: [cli, accounts, prompts]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["src/cli.rs", "src/cli_accounts.rs"]
---

## Commands (`src/cli.rs`, `src/cli_accounts.rs`)

Global `--config PATH`. `config init` writes a commented template and refuses to overwrite. `config validate` loads effective settings offline. `accounts list` prints ids, source (`file`, `environment`, `file+environment`) and protocols, never values. `accounts add` and `accounts edit ID` need a TTY on stdin and stderr; a blank secret on edit keeps the current value. `accounts remove ID [--yes]` defaults to no and lists env vars that still reference the id. `accounts test ID` connects and runs read-only checks (IMAP LOGIN and NOOP, SMTP verify, Graph `list_drafts(1)` so a Mail.Send-only token fails, EWS `find_items`), exit 1 on failure.

## Secrets and output

Secrets use `dialoguer::Password` with echo off and are typed twice. A blank client secret on a public OAuth client is stored as `none`. Secrets are written as plain TOML strings. Every failure is a `CliFailure` whose text passes through `public_text` (redacts `refresh_token`, `access_token`, `client_secret`, `password`, `pass`, bearer tokens and JWTs); protocol errors are reduced to fixed text. Stdout carries command output only; prompts, errors and tracing go to stderr. A BrokenPipe on stdout exits 0.

## Fallback behavior

If clap fails and the arguments name no subcommand or help flag, the server starts anyway and warns `ignoring N unrecognized argument(s)` listing option names only. A bare `config`, `accounts`, `help`, `-h`, `-V`, or a duplicate or empty `--config` keeps the parse error.

## Legacy `.env`

Creating a config file with `init` or `add` disables `.env` discovery; `warn_dotenv` lists the keys that would stop applying. Add validates with `effective(false)` so the check matches the post-save state, and nothing is written when validation fails.

## Source

Reported by a read-only review (2026-11-30). Prompt flows and `accounts test` network paths have no unit tests.

# Related Concepts
- [Config loading: settings map to typed ServerConfig](config-loading.md): Account commands edit the TOML file through config_file.rs
