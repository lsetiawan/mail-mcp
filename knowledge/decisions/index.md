# Decisions
* [Stdio is the default MCP transport](stdio-default-transport.md) - MCP runs over stdio by default; streamable HTTP is opt-in via MAIL_MCP_TRANSPORT=http and never implicit
* [Mutating operations are gated and off by default](write-gates-default-off.md) - IMAP writes, SMTP sends and drafts each have an independent opt-in env gate; all default to disabled
* [TLS only, sanitized HTML, bounded outputs and timeouts](tls-only-and-bounded-output.md) - IMAP is TLS-only, message HTML is sanitized with ammonia, outputs are size-bounded and network calls use configured timeouts
* [Config precedence: process env over TOML, transport env-only](config-toml-env-precedence.md) - MAIL_* process env overrides the TOML file; MAIL_CONFIG_FILE=none opts out; transport keys never live in TOML
* [OAuth2 may use a host-managed access token](oauth2-host-managed-access-token.md) - MAIL_OAUTH2_<ID>_ACCESS_TOKEN is used as is and never refreshed or stored; client secret is optional
* [Releases are cargo-dist driven; Docker stays minimal and manual](release-and-distribution.md) - Tags v*.*.* build releases through cargo-dist; npm tarball is attached but not published; Docker publish is manual
* [This repo is a fork; fork-owned URLs point at lsetiawan/mail-mcp](fork-identity.md) - Repo, update-check, Docker label and README links use lsetiawan/mail-mcp; Homebrew tap, site domain and historical issue links stay upstream
