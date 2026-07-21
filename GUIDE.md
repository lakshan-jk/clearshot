# CleanShot — Developer & Release Guide

This guide covers the project layout, local development, the build phases, and how
to publish CleanShot to the Google Play Store.

---

## 1. Project overview

- **App name:** CleanShot: Photos & PDF
- **Package / applicationId:** `com.lakshanjk.smartcleaner` _(permanent once published)_
- **Framework:** Flutter (Android-first, iOS-ready)
- **Backend:** none — everything runs on-device
- **Monetization:** AdMob ads + one-time premium in-app purchase

## 2. Prerequisites

- Flutter SDK 3.44+ / Dart 3.12+
- Android SDK + a device or emulator (Android 8.0 / API 26+)
- For device testing, enable USB debugging and run `flutter devices`

```bash
flutter doctor        # verify your toolchain
flutter pub get       # install dependencies
```

## 3. Run locally

```bash
flutter run                       # debug on connected device
flutter run --release             # release-mode performance
flutter build apk --release       # produce build/app/outputs/flutter-apk/app-release.apk
flutter build appbundle --release # produce an .aab for Play Store upload
```

## 4. Architecture

CleanShot is a single app with three tools, each a tab:

```
lib/
  main.dart              app entry + bottom-nav shell
  features/
    cleaner/             gallery scan, duplicate/blur/screenshot detection, recycle bin
    enhancer/            on-device TFLite upscale / restore
    scanner/             camera → edge-detect → OCR → PDF
  services/
    ads/                 AdMob rewarded / interstitial / banner wrappers
    billing/             in_app_purchase premium unlock
    ml/                  ML Kit + TFLite helpers
  shared/                widgets, theme, utils
```

All heavy work (image hashing, ML Kit, TFLite inference) runs on-device and, where
possible, off the UI thread via isolates.

## 5. Build phases (roadmap)

| Phase | Scope | Status |
|-------|-------|--------|
| **P1** | App shell + 3 tabs + **Cleaner** working + AdMob (test IDs) | Not started |
| **P2** | **Scanner** — ML Kit doc scan + OCR → PDF | Planned |
| **P3** | **Enhancer** — bundle + wire TFLite model | Planned |
| **P4** | **Premium IAP** + polish + Play listing assets | Planned |

P1 alone is shippable and can start earning.

## 6. Monetization setup

- **AdMob:** create a free account, register the app, and paste real ad-unit IDs.
  Until then, use Google's official **test ad unit IDs** so you never click live ads.
  Ads gate "reward moments": bulk delete, HD enhance, PDF export.
- **Premium (one-time):** configured as a managed product in Play Console.
  Google handles billing — **no server required**.

## 7. Publishing to Google Play

1. **Developer account:** a **personal (non-enterprise)** account is fine.
   One-time **$25** registration — the only unavoidable cost.
2. **New-account rule (post-Nov 2023):** run a **14-day closed test with 12+ testers**
   before you can go public. Build a debug/tester APK and share with ~12 people.
3. **Signing:** generate an upload keystore and configure `android/key.properties`
   + `android/app/build.gradle.kts`. **Keep the keystore safe — losing it means you
   cannot update the app.**
4. **Upload:** `flutter build appbundle --release` → upload the `.aab` to Play Console.
5. **Store listing (ASO):** title + keywords such as _clean storage, delete duplicate
   photos, photo cleaner, unblur photo, scan to pdf, free up space_.

## 8. Privacy & permissions

- Photos/media access (scoped storage) for the Cleaner
- Camera for the Scanner
- No internet content upload; ads use the network but never your photos
- A Play **Data Safety** form must declare on-device-only processing

## 9. Contributing

This is currently a solo project. Issues and PRs welcome once the repo is public.
Keep everything on-device — no backend dependencies.
