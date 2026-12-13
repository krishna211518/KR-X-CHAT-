# KR-X CHAT — Product specification
**Tagline:** Beyond Messaging.  
**Product goal:** Build a modern, dependable messaging product for Android, Web and Windows.

## Brand and visual direction
- Identity: a geometric communication mark made from two connected speech forms.
- Visual style: premium Dark Glass, restrained blur and clear contrast.
- Palette: Obsidian `#080B12`, deep navy `#101827`, cyan `#00D9FF`, violet `#865BFF`, text `#EAF3FF`, muted `#8491A5`.
- Mobile navigation: Chats, Status, Calls, People, with a floating create action.
- Desktop navigation: left navigation and conversation list, central conversation, optional details panel.
- Chat surfaces: frosted glass message bubbles; simple composer with attachment affordance.

## Product experience
1. Welcome and account entry: create account, log in, password recovery, legal links.
2. Profile: circular avatar, editable unique KR-X ID, 300-character bio.
3. Chats: pinned and recent conversations, search, unread and group filters.
4. Messaging: text, replies, reactions, edits/deletes, media, voice notes, typing and read indicators.
5. People: search by KR-X ID, contact requests and QR connection.
6. Groups: group profile, member invites, roles, admin controls and shared media.
7. Status: circular story layout, audience controls and expiry.
8. Calls: one-to-one voice/video first; group calling can follow.
9. Settings: privacy, notifications, linked devices, account and accessibility controls.

## Privacy and safety requirements
- Never store plaintext passwords.
- Enforce authorization on the server, not only in the client.
- Use HTTPS, secure sessions, rate limits and private media access.
- Add block, report, contact controls and account deletion.
- Use a reviewed end-to-end encryption protocol; do not invent cryptography.
- Clearly distinguish server-readable data from end-to-end encrypted content.
- Do not claim encryption or privacy properties until implemented and tested.

## Current release boundary
The repository currently contains a browser-only UI prototype with sample conversations and local browser storage. It is not connected to a backend and does not deliver messages to other users. Calls, status publishing, authentication, encryption and media transfer are not implemented.