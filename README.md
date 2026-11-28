# Nexura for Android

Nexura is an independent Android messenger project based on the open-source Telegram for Android codebase.

This repository is the Nexura-branded application fork. The current bootstrap stage changes the Android application identity and visible app name while retaining the upstream client implementation.

## Current status

- Android application ID: `com.nexura.android`
- Display name: `Nexura`
- Upstream client networking is still Telegram's MTProto service. This is **not yet** connected to Nexura's own messaging backend.
- A separate Nexura backend and protocol integration are future engineering work; no compatibility with the Telegram server protocol is implied.

## Upstream and licensing

The application is derived from [Telegram for Android](https://github.com/TelegramMessenger/Telegram-Android).
The upstream project is licensed under GNU GPL version 2 or later. This fork must preserve applicable copyright and license notices and publish corresponding source code when distributing binaries, in accordance with the GPL.

Nexura is an independent, unofficial project and is not affiliated with Telegram. Telegram names and marks remain the property of their respective owners.

## Build prerequisites

Follow the upstream compilation guide and use the Android Studio, Android SDK, and NDK versions specified by the upstream project. Before distributing builds, configure Nexura-owned application credentials, Firebase configuration, signing keys, and any other required service credentials. Do not ship upstream placeholder credentials.
