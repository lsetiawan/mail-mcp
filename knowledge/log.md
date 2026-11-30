## 2026-11-30
* **Relate** [2026-11-30T19:14:59Z]: Linked `decisions/fork-identity.md` to `decisions/release-and-distribution.md` (Release artifacts and installers the fork URLs refer to).
* **Creation** [2026-11-30T19:14:59Z]: Documented concept `decisions/fork-identity.md` (This repo is a fork; fork-owned URLs point at lsetiawan/mail-mcp).
* **Relate** [2026-11-30T18:36:35Z]: Linked `decisions/release-and-distribution.md` to `decisions/stdio-default-transport.md` (Docker and npm distribution keep stdio as the default transport).
* **Update** [2026-11-30T18:36:29Z]: Updated concept `decisions/release-and-distribution.md`.
* **Relate** [2026-11-30T18:22:39Z]: Linked `decisions/oauth2-host-managed-access-token.md` to `decisions/tls-only-and-bounded-output.md` (Secrets in tokens must never be logged or returned).
* **Relate** [2026-11-30T18:22:39Z]: Linked `decisions/release-and-distribution.md` to `decisions/stdio-default-transport.md` (Docker and npm distribution keep stdio as the default transport).
* **Relate** [2026-11-30T18:22:39Z]: Linked `architecture/message-id-format.md` to `architecture/cursor-pagination.md` (Both depend on a stable mailbox snapshot and fail with a conflict when it changes).
* **Relate** [2026-11-30T18:22:39Z]: Linked `decisions/stdio-default-transport.md` to `decisions/config-toml-env-precedence.md` (Transport keys are environment-only, outside TOML).
* **Relate** [2026-11-30T18:22:39Z]: Linked `decisions/oauth2-host-managed-access-token.md` to `decisions/config-toml-env-precedence.md` (Token settings follow the env-only and precedence rules for config).
* **Relate** [2026-11-30T18:22:39Z]: Linked `decisions/write-gates-default-off.md` to `decisions/tls-only-and-bounded-output.md` (Both are default-safe security postures that must not be loosened implicitly).
* **Creation** [2026-11-30T18:22:33Z]: Documented concept `decisions/release-and-distribution.md` (Releases are cargo-dist driven; Docker stays minimal and manual).
* **Creation** [2026-11-30T18:22:33Z]: Documented concept `decisions/oauth2-host-managed-access-token.md` (OAuth2 may use a host-managed access token).
* **Creation** [2026-11-30T18:22:33Z]: Documented concept `decisions/config-toml-env-precedence.md` (Config precedence: process env over TOML, transport env-only).
* **Creation** [2026-11-30T18:22:33Z]: Documented concept `architecture/cursor-pagination.md` (Search pagination uses opaque server-side cursors).
* **Creation** [2026-11-30T18:22:33Z]: Documented concept `architecture/message-id-format.md` (Message ID encodes mailbox location and UIDVALIDITY).
* **Creation** [2026-11-30T18:22:33Z]: Documented concept `decisions/tls-only-and-bounded-output.md` (TLS only, sanitized HTML, bounded outputs and timeouts).
* **Creation** [2026-11-30T18:22:33Z]: Documented concept `decisions/write-gates-default-off.md` (Mutating operations are gated and off by default).
* **Update** [2026-11-30T18:22:33Z]: Updated concept `decisions/stdio-default-transport.md`.
* **Creation** [2026-11-30T18:22:14Z]: Documented concept `decisions/stdio-default-transport.md` (Stdio is the default MCP transport).
* **Creation**: Initialized OKF v0.3 knowledge bundle.
