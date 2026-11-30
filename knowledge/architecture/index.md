# Architecture
* [Message ID encodes mailbox location and UIDVALIDITY](message-id-format.md) - message_id is imap:{account}:{mailbox}:{uidvalidity}:{uid}; a UIDVALIDITY change invalidates it with a conflict error
* [Search pagination uses opaque server-side cursors](cursor-pagination.md) - imap_search_messages pages via opaque cursor ids held in a TTL store; cursors cannot be combined with search criteria
