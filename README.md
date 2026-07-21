# CleanShot: Photos & PDF

**Clean, enhance & scan — all offline, all on your phone.**

CleanShot is a privacy-first Android photo utility that bundles three high-demand
tools into one lightweight app. Everything runs **100% on-device** — no servers,
no uploads, no account required. Your photos never leave your phone.

## ✨ Features

CleanShot is organised as three tools in one app:

### 🧹 Cleaner
- Scan your gallery to find **duplicates**, **similar/burst shots**, **blurry photos**,
  **screenshots**, and **large videos**
- One-tap "free up space" with a safety **recycle bin** so nothing is lost by accident
- On-device analysis via ML Kit image labeling + perceptual hashing

### ✨ Enhancer
- **Unblur**, **HD upscale**, **auto-colorize**, and **restore** old photos
- Powered by an on-device TFLite model — works offline

### 📄 Scanner
- Point your camera → auto edge-detection → **searchable PDF**
- On-device OCR (ML Kit), B/W and color filters, multi-page export

## 🔒 Privacy

CleanShot processes **everything locally on your device**. No photo, scan, or
document is ever uploaded to any server. There is no backend and no analytics
that transmit your content.

## 🛠️ Tech stack

- **Flutter** (single codebase, Android-first, iOS-ready)
- **Google ML Kit** — image labeling, text recognition (OCR), document scanning
- **MediaPipe / TFLite** — on-device image enhancement
- `photo_manager`, `pdf`, `printing`
- **Google Mobile Ads (AdMob)** — rewarded / interstitial / banner
- **In-App Purchase** — one-time premium unlock (billed by Google Play, no server)

## 🚀 Getting started

```bash
# Install dependencies
flutter pub get

# Run on a connected device / emulator
flutter run

# Build a release APK
flutter build apk --release
```

See [GUIDE.md](GUIDE.md) for architecture, build, and release details.

## 💰 Monetization

CleanShot is free with ads and an optional one-time premium unlock:

- **Rewarded ads** gate high-value actions (bulk delete, HD enhance, PDF export)
- **Interstitial** ads between actions
- **Banner** ads on result screens
- **Premium (one-time)** removes ads and unlocks HD export, batch, and restore

## 📄 License

Released under the [MIT License](LICENSE).
