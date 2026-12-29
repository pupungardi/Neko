# Neko

Neko is a copy of **[GetFoss](https://github.com/nitheeshdr/getfoss)** — the open-source app store that helps you discover free and open-source apps for Android, iOS, Windows, macOS, Linux and the web.

This repository is based on the upstream GetFoss monorepo (source: [`nitheeshdr/getfoss`](https://github.com/nitheeshdr/getfoss), fork: [`pupungardi/getfoss`](https://github.com/pupungardi/getfoss)) and adds build notes and release artifacts.

## Neko Stream app (Web)

The **Neko Stream** streaming app (a rebranded build of NuvioTV Web, v0.3.35) is distributed as `neko-stream-web-0.3.35.zip` in the [v2.4.9 release](https://github.com/pupungardi/Neko/releases/tag/v2.4.9). It is not part of the GetFoss source tree above.

1. Download and extract the zip.
2. From the `neko-web` folder, serve it statically: `npx serve .` or `python -m http.server 8080`.
3. Open the printed URL in a browser (do not open `index.html` via `file://`).

Tizen (`.wgt`), webOS (`.ipk`) and desktop installer packages are not included in that zip.

## What is actually built

| Platform | Status | Notes |
|---|---|---|
| **Web** | ✅ Built and verified | Next.js 16 production build (`.next`). Runs at `http://localhost:3000`. Works in desktop and mobile browsers on Windows, macOS and Linux, and includes a PWA manifest. |
| **Android** | ✅ Built (APK) | `getfoss-2.4.9.apk` (about 55 MB), built by the upstream `Android APK` GitHub Actions workflow. Download it from the [v2.4.9 release](https://github.com/pupungardi/Neko/releases/tag/v2.4.9) (or the workflow run artifact). It is signed with Expo's debug key, so it is for testing/sideloading only. |
| **iOS** | ⚠️ Source ready, JS bundle exported, no `.ipa` | `npx expo export --platform android --platform ios` succeeds for both platforms (iOS: 1,834 modules, 4.3 MB Hermes bundle). Building a native `.ipa` needs macOS with Xcode or EAS Build plus an Apple Developer account; it cannot be compiled on Windows. |
| **Windows** | 🌐 Via web only | GetFoss does not ship a native Windows desktop app. Use the web app (installable as a PWA in Chromium/Edge). |
| **macOS** | 🌐 Via web only | Same as Windows — no native desktop target in the GetFoss repository. |
| **Linux** | 🌐 Via web only | Same as Windows — no native desktop target in the GetFoss repository. |

> Note: "Android, iOS, Windows, macOS, Linux and the web" in the GetFoss description refers to the platforms of the apps **listed in the store**, not to native builds of GetFoss itself. The repository only contains a Next.js website and an Expo (React Native) mobile app for Android and iOS.

## Repository layout

```
apps/web        Next.js 16 website (App Router, React 19, plain CSS)
apps/mobile     Expo / React Native app (expo-router; Android + iOS)
packages/shared Shared types, platform/category metadata and design tokens
deploy/         Deploy scripts for Vercel, Cloudflare, AWS and Oracle
build-output/   Local build artifacts (git-ignored; Android APK)
```

## Quick start

Requirements: Node.js 20+ and npm.

```bash
npm install
cp apps/web/.env.example apps/web/.env.local
# set NEXT_PUBLIC_SITE_URL in apps/web/.env.local, e.g. http://localhost:3000
npm run dev          # website at http://localhost:3000
npm run mobile       # Expo dev server for the mobile app
```

### Production build (web)

```bash
npm run build
npm run start        # serves the production build on http://localhost:3000
```

`NEXT_PUBLIC_SITE_URL` must be set to a valid URL (e.g. `http://localhost:3000`) before `npm run build`, otherwise Next.js fails with `TypeError: Invalid URL` while collecting metadata.

### Android APK

The upstream GitHub Actions workflow (`.github/workflows/android.yml`) builds the APK:

1. Run the **Android APK** workflow manually (or push a `v*` tag matching the app version, e.g. `v2.4.9`, for a signed release).
2. Download the `getfoss-apk` artifact (`getfoss-<version>.apk`).

Local build (Linux/macOS or Windows with JDK 17 + Android SDK):

```bash
cd apps/mobile
npx expo prebuild --platform android --no-install
cd android
./gradlew assembleRelease -PreactNativeArchitectures=arm64-v8a,armeabi-v7a
```

### iOS

```bash
cd apps/mobile
npx expo prebuild --platform ios --no-install   # run on macOS
# then open ios/*.xcworkspace in Xcode, or use EAS Build:
# npx eas build --platform ios
```

## Configuration

Copy `apps/web/.env.example` to `apps/web/.env.local`. The full list of optional variables (GitHub token for ingest, admin panel, AdSense, Razorpay, Supabase/DynamoDB) is documented in `apps/web/.env.example` and `AGENTS.md`.

## Build artifacts

- Web: `.next/` in `apps/web` after `npm run build`.
- Android: `getfoss-2.4.9.apk` — attached to the [v2.4.9 release](https://github.com/pupungardi/Neko/releases/tag/v2.4.9) and kept at `build-output/android/getfoss-2.4.9.apk` locally (git-ignored).
- Neko Stream (Web): `neko-stream-web-0.3.35.zip` — attached to the [v2.4.9 release](https://github.com/pupungardi/Neko/releases/tag/v2.4.9) and kept at `build-output/neko/neko-stream-web-0.3.35.zip` locally (git-ignored). Built from the rebranded NuvioTV Web source.
- Mobile JS bundles (Android + iOS): `apps/mobile/dist` after `cd apps/mobile && npx expo export --platform android --platform ios` (git-ignored; Android 4.6 MB, iOS 4.3 MB Hermes bundles).
- iOS native app (`.ipa`) / desktop: not produced (see table above).

## Upstream and license

GetFoss was created by **Nitheesh Rajendran** and is maintained by **Setups Works**. This repository keeps the original MIT license and copyright notice — see [`LICENSE`](LICENSE).
