# KR-X CHAT — Build roadmap
This roadmap separates the visual prototype from the production messaging service.

## Phase 1 — UI foundation (current)
- [x] Dark Glass design tokens and responsive shell
- [x] Desktop and mobile navigation
- [x] Sample chat list, search and filters
- [x] Local-only message composer and browser persistence
- [x] PWA manifest, icon and basic service worker
- [ ] Accessibility and browser/device QA

## Phase 2 — Product definition
- [ ] Welcome, sign-up and login screen designs
- [ ] Profile setup and KR-X ID rules
- [ ] Chat, group, status and call interaction specifications
- [ ] Privacy settings and account lifecycle specification
- [ ] Error, empty, loading and offline states

## Phase 3 — Backend foundation
- [ ] Select hosting and database architecture
- [ ] Define schema and migrations
- [ ] Authentication and session management
- [ ] Server-side authorization and row-level access policies
- [ ] Abuse prevention, rate limits and audit events

## Phase 4 — Messaging
- [ ] Realtime one-to-one messaging
- [ ] Delivery/read state and typing indicators
- [ ] Message edit, delete, reply and reaction
- [ ] Media upload with private access controls
- [ ] Multi-device synchronization

## Phase 5 — Community features
- [ ] Contacts and connection requests
- [ ] Groups, roles and moderation
- [ ] Status stories and audience controls
- [ ] Push notifications

## Phase 6 — Calls and security
- [ ] Voice/video calling infrastructure
- [ ] Security review and threat modelling
- [ ] Integrate a reviewed end-to-end encryption protocol
- [ ] Device/session management, block/report and account deletion
- [ ] Independent testing before making security claims

## Phase 7 — Release
- [ ] Automated tests and accessibility checks
- [ ] Android build and release process
- [ ] Web deployment
- [ ] Windows desktop packaging
- [ ] Monitoring, backups and incident response

**Rule:** A checked design item does not mean the production feature exists. Update this roadmap only when implementation and verification are complete.