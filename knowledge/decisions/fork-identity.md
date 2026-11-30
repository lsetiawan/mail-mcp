---
type: Decision
title: This repo is a fork; fork-owned URLs point at lsetiawan/mail-mcp
description: "Repo, update-check, Docker label and README links use lsetiawan/mail-mcp; Homebrew tap, site domain and historical issue links stay upstream"
tags: [fork, provenance, update-check]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:14:59Z" }
status: stable
---

## Decision

The project is a fork of `tecnologicachile/mail-mcp` (itself a fork of `bradsjm/mail-imap-mcp-rs`). Links the fork owns point at `lsetiawan/mail-mcp`: the startup update check (`src/main.rs`), the star link in server instructions, `Cargo.toml` `repository`, the Dockerfile source label, and the README badges, installer, clone and issues links.

## Still upstream, on purpose

- Homebrew tap `tecnologicachile/homebrew-tap` (a separate repo the fork does not control).
- The `mail-mcp.tecnologicachile.cl` site and `site/` content, `homepage` in `Cargo.toml`, and `wrangler.jsonc`.
- README historical `#NN` issue and PR links, which exist only upstream.
- The IMAP ID `vendor` value and `glama.json` maintainers.

## Consequences

The fork has no GitHub releases yet, so the update check stays silent and the README installer URLs return 404 until the first release is cut. Repoint the remaining items only if the fork takes over those assets.

## Source

Session decision by the repo owner; supply-chain review of 2026-11-30.

# Related Concepts
- [Releases are cargo-dist driven; Docker stays minimal and manual](release-and-distribution.md): Release artifacts and installers the fork URLs refer to
