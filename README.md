# KR-X CHAT
**Beyond Messaging.** A dark-glass messaging UI prototype for Android-sized screens, web and desktop layouts.

## Current preview
This first repository commit contains a responsive front-end prototype:
- Dark Glass visual system with cyan and violet accents.
- Responsive desktop sidebar and mobile bottom navigation.
- Sample pinned/recent conversations, filters and search.
- Local demo chat: send messages and retain them in this browser using localStorage.
- New-conversation picker with sample contacts.
- Installable PWA shell and basic offline cache.

## Run it
Open `index.html` in a browser, or enable GitHub Pages for the repository. For best PWA behaviour, serve it over HTTPS (GitHub Pages does this).

## Important status
This is **UI prototype only**, not a functioning internet messaging service. Sample contacts are fictional. Messages are stored locally in the current browser and are not delivered to other people. Authentication, real-time backend, media uploads, calls, push notifications, moderation, and end-to-end encryption have not been implemented. Do not use this prototype for private or sensitive conversations.

## Planned architecture
A future production build can use a shared TypeScript UI, a trusted authentication and database service with strict row-level access policies, a realtime messaging layer, secure media storage, push notifications, and a properly reviewed end-to-end encryption protocol. Security claims will only be made after implementation and independent testing.

## Design decisions
- Background: `#080B12`
- Secondary: `#101827`
- Glass surface: `#172235`
- Cyan: `#00D9FF`
- Violet: `#865BFF`
- Primary text: `#EAF3FF`
- Secondary text: `#8491A5`
- Online: `#25D98A`

© KR-X CHAT project.