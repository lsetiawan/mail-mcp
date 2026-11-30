# Architecture
* [Message ID encodes mailbox location and UIDVALIDITY](message-id-format.md) - message_id is imap:{account}:{mailbox}:{uidvalidity}:{uid}; a UIDVALIDITY change invalidates it with a conflict error
* [Search pagination uses opaque server-side cursors](cursor-pagination.md) - imap_search_messages pages via opaque cursor ids held in a TTL store; cursors cannot be combined with search criteria
* [Startup sequence and module map](startup-and-module-map.md) - main.rs boots config, tracing, optional update check, then serves MCP over stdio or HTTP; lists what each src module owns
* [Config loading: settings map to typed ServerConfig](config-loading.md) - config_file.rs flattens TOML or .env plus process env into a MAIL_* settings map; config.rs validates it into typed accounts
* [CLI: config and accounts commands](cli-and-accounts.md) - config init/validate and accounts list/add/edit/remove/test; secrets are prompted, never echoed; stray args fall back to running the server
* [MCP server, tool catalog and handler pattern](mcp-tools-and-handlers.md) - MailImapServer wires about 37 rmcp tools; every handler validates, checks gates, calls a backend, and returns a ToolEnvelope
* [SMTP and send flow](smtp-send-flow.md) - smtp.rs builds messages with lettre and sends with TLS, STARTTLS or plain; password or XOAUTH2; Bcc stripped on send, kept in drafts
* [Draft tools and backend routing](drafts-backends.md) - draft_* tools route to EWS, Graph or IMAP per account and refuse to touch non-drafts
* [EWS backend](ews-backend.md) - Exchange Web Services over SOAP to outlook.office365.com with an OAuth bearer token
* [Microsoft Graph backend](graph-backend.md) - Graph v1.0 sendMail, drafts, createReply and attachment upload sessions with a 3 MiB inline threshold
* [OAuth2 token manager and token store](oauth2-token-manager.md) - TokenManager caches access tokens, refreshes with one retry, rotates refresh tokens, and can persist them in a fingerprinted private file
* [Opt-in streamable HTTP transport](http-transport.md) - MAIL_MCP_TRANSPORT=http serves rmcp streamable HTTP on loopback with no built-in auth
* [MIME parsing, sanitization and attachment extraction](mime-parsing.md) - mime.rs parses with mailparse, sanitizes HTML with ammonia defaults, numbers parts 1, 1.1, 1.2 and extracts PDF text
* [Testing layout and CI](testing-and-ci.md) - Unit tests live beside code; tests/stdio.rs and tests/cli.rs drive the real binary; GreenMail tests are ignored and run manually
* [IMAP layer: connection, operations and error mapping](imap-layer.md) - imap.rs connects over TLS with webpki roots, authenticates by LOGIN or XOAUTH2, and wraps every command in the socket timeout
* [Error model: AppError to MCP errors](error-model.md) - Six AppError variants map to MCP ErrorData with a stable code string; tool failures from backends often return Ok with status failed
* [Send, reply and forward tool flow](send-reply-forward.md) - smtp tools validate recipients and bodies, resolve From, thread replies, save to Sent best-effort and confine file attachments
