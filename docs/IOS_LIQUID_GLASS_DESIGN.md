# Nexura Android — iOS Liquid Glass UI direction

## Product direction

This repository is an Android Telegram-compatible client fork. The goal of this branch is to keep Telegram account login, MTProto networking, chats, media, calls, and other client behavior intact while giving the Android app a carefully adapted iOS-inspired visual language.

This is not an iOS app and does not use Apple's private or native UIKit/SwiftUI APIs. Liquid Glass is recreated with Android rendering primitives and must degrade gracefully on devices that do not support real-time blur.

## Design principles

- Preserve Telegram behavior and accessibility; change presentation, not protocol or account semantics.
- Use a restrained iOS-inspired palette, SF-like system typography where available, consistent spacing, and rounded geometry.
- Use translucent glass only for floating/navigation surfaces where it improves hierarchy. Keep message content and long lists readable and high-contrast.
- Provide light and dark appearances with equivalent contrast.
- Respect Android system bars, gesture navigation, display cutouts, keyboard insets, reduced motion, and older supported API levels.
- Avoid excessive blur and animation on low-memory or low-performance devices; provide an opaque fallback.

## Visual system

- **Navigation surfaces:** floating translucent material, subtle border/highlight, background sampling/blur when supported.
- **Top bars and menus:** compact iOS-like hierarchy, clear title/subtitle alignment, rounded contextual menus.
- **Dialogs list:** clean separators, consistent avatar sizing, quiet metadata, readable unread badges and pinned state.
- **Conversation:** retain Telegram message functionality while refining bubble spacing, composer shape, attachment sheet, and contextual actions.
- **Motion:** short spring-based transitions for selection and presentation; no motion that blocks interaction.
- **Icons:** consistent stroke weight and optical sizing; retain clear semantic affordances.

## Implementation sequence

1. Audit existing upstream glass/blur components and the current tab, dialogs, chat, and popup surfaces.
2. Introduce a Nexura-specific style layer and feature flag so the visual refresh can be enabled/disabled during testing.
3. Apply the design first to the main navigation and dialogs list.
4. Apply matching treatment to chat header, composer, attachment picker, and context menus.
5. Align profile/settings screens and system-bar behavior.
6. Build debug APK and verify on a real Android device at light/dark mode, gesture navigation, keyboard open, and low-performance fallback.

## Acceptance criteria

- Existing Telegram login, message delivery, media, notifications, and navigation remain functional.
- No changes to MTProto protocol behavior or Telegram server compatibility are introduced by the visual redesign.
- Blur surfaces remain readable and do not obscure tappable controls.
- A non-blurred fallback works on older/low-end devices.
- The debug build passes the repository's CI workflow before an APK is presented as installable.
