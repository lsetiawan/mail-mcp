---
type: Decision
title: "Config precedence: process env over TOML, transport env-only"
description: "MAIL_* process env overrides the TOML file; MAIL_CONFIG_FILE=none opts out; transport keys never live in TOML"
tags: [config, toml, env]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T18:22:33Z" }
status: stable
governance: constraint
code_refs: ["src/config.rs", "src/config_file.rs"]
---

## Decision

Settings come from a TOML file (`--config PATH`, else `MAIL_CONFIG_FILE`, else `~/.mail-mcp/config.toml`), with process `MAIL_*` variables overriding it. The value `none` disables every config file. Legacy `.env` discovery applies only without an explicit path or an existing default TOML file and can be disabled with `MAIL_DOTENV=false`.

## Constraints

- Transport (`MAIL_MCP_TRANSPORT`, `MAIL_MCP_HTTP_*`) and `MAIL_UPDATE_CHECK` are environment-only.
- The runtime may run env-only without a home directory (v0.7.1); config and account commands need a home or an explicit path.
- Keep docs/advanced-configuration.md aligned with `src/config_file.rs`.

## Source

AGENTS.md, docs/advanced-configuration.md.
