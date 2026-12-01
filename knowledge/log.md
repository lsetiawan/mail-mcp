## 2026-12-01
* **Update** [2026-12-01T21:48:17Z]: Updated concept `bugs/known-gaps-from-code-review.md`. — Mark fixed items

## 2026-11-30
* **Relate** [2026-11-30T19:33:22Z]: Linked `bugs/known-gaps-from-code-review.md` to `decisions/tls-only-and-bounded-output.md` (Several gaps are deviations from these rules).
* **Relate** [2026-11-30T19:33:22Z]: Linked `bugs/known-gaps-from-code-review.md` to `architecture/mcp-tools-and-handlers.md` (Gaps found while reviewing the handlers).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/testing-and-ci.md` to `architecture/startup-and-module-map.md` (Black-box tests exercise the startup sequence).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/imap-layer.md` to `decisions/tls-only-and-bounded-output.md` (TLS and timeout bounds).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/imap-layer.md` to `architecture/message-id-format.md` (Message ids carry the UIDVALIDITY imap.rs returns).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/mime-parsing.md` to `decisions/tls-only-and-bounded-output.md` (Sanitization and bounds live here).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/http-transport.md` to `decisions/stdio-default-transport.md` (HTTP is the opt-in alternative).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/oauth2-token-manager.md` to `decisions/oauth2-host-managed-access-token.md` (Host-managed token handling).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/ews-backend.md` to `architecture/oauth2-token-manager.md` (EWS uses its own token manager).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/graph-backend.md` to `architecture/oauth2-token-manager.md` (Graph uses its own token manager).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/drafts-backends.md` to `architecture/graph-backend.md` (Graph draft backend).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/drafts-backends.md` to `architecture/ews-backend.md` (EWS draft backend).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/drafts-backends.md` to `architecture/smtp-send-flow.md` (IMAP drafts render and send through smtp.rs).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/send-reply-forward.md` to `decisions/write-gates-default-off.md` (Sends require the SMTP write gate).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/smtp-send-flow.md` to `architecture/send-reply-forward.md` (Tool-level send flow built on the SMTP transport).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/mcp-tools-and-handlers.md` to `architecture/imap-layer.md` (IMAP tools call imap.rs).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/mcp-tools-and-handlers.md` to `architecture/error-model.md` (Handlers map failures through AppError).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/mcp-tools-and-handlers.md` to `facts/tool-input-bounds.md` (Handlers enforce these input bounds).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/mcp-tools-and-handlers.md` to `decisions/write-gates-default-off.md` (Handlers enforce the write gates).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/cli-and-accounts.md` to `architecture/config-loading.md` (Account commands edit the TOML file through config_file.rs).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/config-loading.md` to `decisions/config-toml-env-precedence.md` (Implements the precedence decision).
* **Relate** [2026-11-30T19:33:22Z]: Linked `architecture/startup-and-module-map.md` to `architecture/config-loading.md` (Startup loads config before the runtime and tracing).
* **Update** [2026-11-30T19:33:22Z]: Updated concept `architecture/message-id-format.md`.
* **Update** [2026-11-30T19:33:22Z]: Updated concept `architecture/cursor-pagination.md`.
* **Creation** [2026-11-30T19:33:22Z]: Documented concept `bugs/known-gaps-from-code-review.md` (Known gaps found in the 2026-11-30 code review).
* **Creation** [2026-11-30T19:33:21Z]: Documented concept `architecture/send-reply-forward.md` (Send, reply and forward tool flow).
* **Creation** [2026-11-30T19:33:21Z]: Documented concept `architecture/error-model.md` (Error model: AppError to MCP errors).
* **Creation** [2026-11-30T19:33:21Z]: Documented concept `architecture/imap-layer.md` (IMAP layer: connection, operations and error mapping).
* **Creation** [2026-11-30T19:32:29Z]: Documented concept `architecture/testing-and-ci.md` (Testing layout and CI).
* **Creation** [2026-11-30T19:32:29Z]: Documented concept `architecture/mime-parsing.md` (MIME parsing, sanitization and attachment extraction).
* **Creation** [2026-11-30T19:32:29Z]: Documented concept `architecture/http-transport.md` (Opt-in streamable HTTP transport).
* **Creation** [2026-11-30T19:32:28Z]: Documented concept `architecture/oauth2-token-manager.md` (OAuth2 token manager and token store).
* **Creation** [2026-11-30T19:32:28Z]: Documented concept `architecture/graph-backend.md` (Microsoft Graph backend).
* **Creation** [2026-11-30T19:32:28Z]: Documented concept `architecture/ews-backend.md` (EWS backend).
* **Creation** [2026-11-30T19:32:28Z]: Documented concept `architecture/drafts-backends.md` (Draft tools and backend routing).
* **Creation** [2026-11-30T19:32:28Z]: Documented concept `architecture/smtp-send-flow.md` (SMTP and send flow).
* **Creation** [2026-11-30T19:32:28Z]: Documented concept `facts/tool-input-bounds.md` (Tool input defaults and bounds).
* **Creation** [2026-11-30T19:32:28Z]: Documented concept `architecture/mcp-tools-and-handlers.md` (MCP server, tool catalog and handler pattern).
* **Creation** [2026-11-30T19:32:28Z]: Documented concept `architecture/cli-and-accounts.md` (CLI: config and accounts commands).
* **Creation** [2026-11-30T19:32:28Z]: Documented concept `architecture/config-loading.md` (Config loading: settings map to typed ServerConfig).
* **Creation** [2026-11-30T19:32:28Z]: Documented concept `architecture/startup-and-module-map.md` (Startup sequence and module map).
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
