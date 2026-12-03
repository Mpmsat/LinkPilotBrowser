# Mili Browser

An independent Android browser project with a dark interface, red accents, multi-tab browsing goals, and quick link actions.

> **Status: Work in progress.** The repository contains source archives and a GitHub Actions workflow. A successful build and real-device testing are still required before any APK can be called a verified release.

## What is Mili Browser?

Mili Browser (also referred to in earlier project files as Mili Chrome or LinkPilotBrowser) is an Android browser project. It is **not Google Chrome** and does not include Google's proprietary Chrome application or engine. The documented implementation uses Android System WebView, based on the Chromium version provided by the device.

## Features described by the source

These features are implemented or partially implemented in the source documentation; they still require successful compilation and device testing.

### Browser
- Address/search bar with Google search, back, forward, home, and reload.
- Multi-tab management.
- Background tabs can hold a URL and wait until selected before creating/loading a WebView.
- Bookmarks, history, downloads, find-in-page, and configurable home page.

### Link actions and Telegram commands
- Long-press link actions: open in background/current tab, copy, translate link title, and prepare a Telegram command.
- Four default command prefixes: `/ql`, `/jl`, `/l`, and `/yl`.
- Create, edit, delete, and enable/disable commands.
- Configure command name, prefix, suffix, template, and destination bot.
- Prefix/suffix fields are designed to preserve whitespace and newline characters exactly.

**Telegram status:** The documented current flow prepares the command text and opens the bot conversation in Telegram; the user confirms and sends it there. Direct in-app sending through a TDLib-authenticated session is not claimed as complete.

### Mili Shield
- Basic blocking of selected advertising domains.
- An exception option for the current website.

The roadmap includes independent per-site and per-category controls for ads, trackers, scripts, and cookies, plus a manageable block list. Treat these expanded controls as planned until verified in a working build.

## Build an APK with GitHub Actions

1. Open the repository's **Actions** tab.
2. Select **Mili Browser Android Build**.
3. Choose **Run workflow**, or push a source ZIP to the `main` branch.
4. When the run succeeds, open **Artifacts** and download `Mili-Browser-APK`.
5. Extract the artifact ZIP and install the debug APK on an Android device.

The workflow uses JDK 17, Gradle 8.13, Android SDK platforms 35/36, and runs `:app:assembleDebug`. Artifacts are retained for 14 days.

### Important: source ZIP selection
The workflow selects the ZIP with the most recent commit timestamp. Keep only the intended source archive in the repository, or ensure the correct ZIP is committed last.

### Telegram API secrets
If needed, configure these repository Actions secrets:
- `MILI_TDLIB_API_ID`
- `MILI_TDLIB_API_HASH`

Never commit API credentials, tokens, Telegram session files, or personal data.

## Technology
- Kotlin and Android
- Android System WebView
- Gradle / Android Gradle Plugin
- GitHub Actions

## Roadmap
- Stabilize compilation and produce a repeatable debug APK.
- Test tab lifecycle, background-tab network behavior, downloads, and navigation on physical devices.
- Improve Telegram integration while clearly distinguishing prepared-message behavior from any future direct-send feature.
- Expand Mili Shield with independent per-site and per-category controls for ads, trackers, scripts, and cookies.
- Add verified release builds and screenshots after the interface is stable.

## Documentation
- [راهنمای فارسی پروژه](README_FA.md)
- [Android build workflow](.github/workflows/android.yml)

## Bug reports
Include Android version, device model, reproduction steps, expected and actual behavior, and relevant build-log excerpts. Remove credentials, tokens, phone numbers, and other private information before sharing logs.

## License
No license is currently declared. Until a LICENSE file is added, do not assume unrestricted reuse, redistribution, or modification rights.
