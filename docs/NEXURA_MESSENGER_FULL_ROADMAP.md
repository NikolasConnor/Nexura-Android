# Nexura Messenger — Full Product Roadmap

Status: implementation baseline created 2026-11-30.
Working branch: `feature/nexura-full-messenger-redesign`.
Pre-change backup: `backup/pre-redesign-2026-11-30`.

## Product objective

Evolve Nexura Messenger into a polished Android messaging client with Telegram-class capabilities and a distinctive iOS-inspired Liquid Glass visual language. Preserve working account, MTProto, messaging, media, and session behavior while changes are introduced incrementally.

## Non-negotiable engineering rules

1. Do not replace or rewrite MTProto, account authorization, session persistence, message synchronization, or media transport as part of a visual redesign.
2. Do not claim compatibility or feature completion without a reproducible test.
3. Keep changes small, reviewable, and isolated by feature area.
4. Every user-visible feature must have a functional test or a documented manual QA procedure.
5. Keep debug and release credentials separate. Never commit private signing keys, production secrets, or real user data.
6. Treat Telegram source as GPL-2.0 licensed: preserve applicable notices and comply with license obligations for derivative distributions. Do not copy proprietary assets or branding.
7. Do not run destructive tests against the user's personal Telegram account. Use a dedicated test account and test contacts for sending, deleting, and publishing stories.
8. Keep the pre-redesign backup branch unchanged.

## Work phases and acceptance criteria

### Phase 0 — Baseline and safety
- [x] Create immutable pre-redesign backup branch.
- [x] Create isolated full-redesign working branch.
- [ ] Record baseline build result and current known issues.
- [ ] Inventory app modules, navigation, data flows, permissions, and backend dependencies.
- [ ] Add smoke-test checklist for login, session restore, chat sync, message send/receive, media, and notifications.

Exit criteria: clean baseline build and a written map of critical flows; backup branch remains unchanged.

### Phase 1 — Architecture and account foundation
- [ ] Map authentication, phone verification, account switching, session lifecycle.
- [ ] Map MTProto/network connection, retry/reconnect, offline queue, synchronization.
- [ ] Map local database, cache, media storage, migrations, and backup behavior.
- [ ] Add regression tests around login/session restore and chat synchronization.

Exit criteria: existing Telegram account can log in, survive process/device restart, synchronize chats, and reconnect without regression.

### Phase 2 — Messaging core
- [ ] Text messages and delivery states.
- [ ] Read receipts, typing state, drafts.
- [ ] Replies, forwards, edits, deletes, reactions.
- [ ] Pinning, chat archive, mute, chat search.
- [ ] Group and channel flows.
- [ ] Idempotency and offline/retry behavior.

Exit criteria: automated or documented end-to-end coverage for core send/receive and message lifecycle.

### Phase 3 — Media and attachments
- [ ] Photos, videos, documents, audio.
- [ ] Voice and video messages.
- [ ] Upload/download progress, cancellation, retry.
- [ ] Media viewer, gallery, cache and storage limits.
- [ ] Stickers, GIFs, emoji picker.

Exit criteria: representative media types upload, download, open, and survive app restart.

### Phase 4 — Stories
- [ ] Photo/video story creation.
- [ ] Text, drawing, stickers and editing tools.
- [ ] Audience/privacy controls.
- [ ] Story viewer, reactions and replies.
- [ ] Viewers list and expiration/deletion.

Exit criteria: story lifecycle verified using dedicated test accounts only.

### Phase 5 — Contacts, profiles, groups and channels
- [ ] Contacts and user search.
- [ ] Profile photo, name, username, bio.
- [ ] Privacy, block/unblock and online visibility.
- [ ] Group creation, membership, roles and permissions.
- [ ] Channel creation, publishing and moderation.

Exit criteria: profile and membership changes synchronize correctly across test devices.

### Phase 6 — Calls and notifications
- [ ] Incoming/outgoing audio and video calls.
- [ ] Call controls, device routing and call history.
- [ ] Push notification registration and delivery.
- [ ] Per-chat notification preferences and background behavior.

Exit criteria: calls and push verified on physical devices with valid service credentials.

### Phase 7 — Security and privacy
- [ ] Secure local storage and token handling.
- [ ] Network transport security.
- [ ] Active session management.
- [ ] Privacy controls and account protection.
- [ ] Threat model and security review.
- [ ] If end-to-end encryption is claimed, design and independently test its protocol; transport encryption alone is not E2EE.

Exit criteria: documented threat model and tested security controls; no unsupported E2EE claims.

### Phase 8 — Liquid Glass design system
- [ ] Define design tokens: color, typography, spacing, radii, elevation, blur.
- [ ] Main navigation and chat list.
- [ ] Action bars, search, filters and contextual menus.
- [ ] Conversation screen, bubbles, composer and attachment sheet.
- [ ] Stories, calls, contacts, profile and settings.
- [ ] Light and dark themes.
- [ ] Motion, haptics, accessibility and reduced-motion behavior.
- [ ] Performance fallback for devices that cannot sustain blur effects.

Exit criteria: consistent visual QA across screen sizes, densities, themes and supported Android versions without breaking interaction behavior.

### Phase 9 — Nexura AI QA automation
- [ ] Add dedicated test build flavor and deterministic test fixtures.
- [ ] UI automation via UIAutomator/Appium.
- [ ] ADB install, launch, logcat and screenshot capture.
- [ ] Test navigation, chat flows, media, stories and settings.
- [ ] Visual regression snapshots and layout checks.
- [ ] Structured reports with steps, screenshots, logs and reproduction details.
- [ ] AI agent may explore freely only in isolated test accounts; require explicit approval for external side effects.

Exit criteria: one command runs the smoke suite and produces a reproducible report.

### Phase 10 — Release readiness
- [ ] Full regression suite.
- [ ] Crash, memory, battery and network testing.
- [ ] Accessibility and localization review.
- [ ] Privacy and license compliance review.
- [ ] Production Firebase/push configuration verification.
- [ ] Signed release build and release notes.

Exit criteria: all release-blocking checks pass; no debug placeholders or test credentials in release artifacts.

## Initial implementation order

1. Complete Phase 0 baseline inventory before risky edits.
2. Add/verify regression coverage for authentication, session restore, chat sync, and sending.
3. Build the visual system incrementally without touching transport/account code.
4. Implement missing product features by dependency order.
5. Add autonomous UI QA after deterministic test fixtures exist.

## Current known baseline notes

- Existing repository is a Telegram Android source fork and declares GPL-2.0.
- Existing Liquid Glass work is an incremental visual pass, not a complete redesign.
- Previous debug workflow succeeded and a test login was confirmed by the project owner.
- The debug workflow may use Firebase placeholders; push notifications are therefore not guaranteed in that artifact.
- The previous draft PR remains separate and is not merged by this roadmap.
