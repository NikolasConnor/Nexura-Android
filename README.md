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


## Building a debug APK with GitHub Actions

The repository includes a manual workflow: **Actions → Build Nexura Android debug APK → Run workflow**.

Before running it:

1. Create a Firebase project owned by Nexura.
2. Register Android apps with package IDs `com.nexura.android` and `com.nexura.android.beta` (the debug build adds the `.beta` suffix). Also include `org.telegram.messenger` in the same Firebase project for the upstream library module used by the build.
3. Download that project's `google-services.json`.
4. Base64-encode the file and add it as the repository Actions secret `NEXURA_GOOGLE_SERVICES_JSON_BASE64`.
5. Run the workflow on this branch and download the `nexura-android-debug` artifact from the completed run.

The workflow checks that both package IDs are present, checks out all Git submodules, installs the Android SDK 36 / NDK 27.2.12479018 / CMake 3.22.1 toolchain, creates an ephemeral debug signing key, and builds `:TMessagesProj_App:assembleAfatDebug`.

Example Base64 encoding commands:

- Linux: `base64 -w 0 google-services.json`
- macOS: `base64 < google-services.json | tr -d '\\n'`

Do not use the Telegram upstream Firebase file for a Nexura release. The debug signing key is temporary and must never be reused for a production release. The resulting debug APK still uses the upstream Telegram MTProto backend until Nexura's own server and protocol are implemented.
