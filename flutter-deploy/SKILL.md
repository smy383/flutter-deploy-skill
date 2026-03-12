---
name: flutter-deploy
description: Full deployment skill for Flutter apps targeting both iOS (App Store) and Android (Google Play). Use when deploying a Flutter app, setting up fastlane for iOS/Android, automating version bumps, configuring App Store Connect or Google Play API keys, writing release notes, or setting up GitHub Actions for CI/CD. Triggers on keywords like flutter deploy, fastlane flutter, app store release, play store release, flutter version bump, flutter CI/CD.
---

# Flutter Full Deploy Skill

End-to-end deployment automation for Flutter apps: version bump → build → sign → upload → submit, for both iOS (App Store) and Android (Google Play) simultaneously.

## Overview

- **iOS**: fastlane lanes → TestFlight → App Store review submission
- **Android**: fastlane lanes → Play Store production / internal track
- **Version**: Single source of truth in `pubspec.yaml`
- **CI/CD**: GitHub Actions for automated builds (optional)

Refer to `references/` files for detailed setup steps, key file locations, and complete templates.

---

## Step 1: Assess Current State

Before starting, check what already exists:

```bash
ls mobile/android/fastlane/        # Appfile, Fastfile, fastlane-key.json?
ls mobile/ios/fastlane/            # Appfile, Fastfile, api_key.json?
cat mobile/pubspec.yaml | grep version
```

Ask the user:
- First-time setup or updating existing lanes?
- App Store Connect API key and Google Play service account key ready?
- iOS Bundle ID and Android package name?

---

## Step 2: Version Bump

Version format: `X.Y.Z+Z` (build number equals patch number, e.g. `1.0.25+25`).

Edit `pubspec.yaml`:
```yaml
version: 1.0.25+25
```

Flutter reads this automatically — never edit `AndroidManifest.xml` or `Info.plist` manually.

---

## Step 3: Key File Setup

See `references/key-setup.md` for step-by-step instructions on obtaining and placing:
- Google Play service account JSON (`fastlane-key.json`)
- App Store Connect API key (`api_key.json` + `AuthKey.p8`)
- Android keystore (`upload-keystore.jks` + `key.properties`)

All key files must be **gitignored**.

---

## Step 4: Fastlane Setup

See `references/fastfile-templates.md` for complete Fastfile and Appfile templates.

### Directory structure
```
mobile/
├── android/
│   ├── fastlane/
│   │   ├── Appfile
│   │   ├── Fastfile
│   │   └── fastlane-key.json      # gitignored
│   ├── upload-keystore.jks        # gitignored
│   └── key.properties             # gitignored
└── ios/
    └── fastlane/
        ├── Appfile
        ├── Fastfile
        ├── api_key.json           # gitignored
        └── AuthKey_XXXXXXXX.p8   # gitignored
```

### Install fastlane
```bash
brew install fastlane
```

---

## Step 5: Build & Deploy

### Android
```bash
cd mobile
flutter build appbundle --release
cd android && fastlane production      # production track
cd android && fastlane internal        # internal test track
```

### iOS
```bash
cd mobile
flutter build ios --release --no-codesign
cd ios && fastlane submit_with_notes version:"1.0.25" build:"25" notes:"Bug fixes"
```

### Both simultaneously
```bash
cd mobile/android && fastlane production && cd ../ios && fastlane submit_with_notes version:"X.Y.Z" build:"Z" notes:"..."
```

---

## Step 6: Release Notes

- Write in **English + primary market language** minimum (Apple requires primary locale)
- **Limits**: App Store 4000 chars / Google Play 500 chars (short) / 4000 chars (full)
- See `references/fastfile-templates.md` for multilingual `submit_with_notes` lane implementation

---

## Step 7: GitHub Actions (Optional)

See `references/github-actions.md` for complete workflow files.

Required GitHub secrets:
```
KEYSTORE_BASE64          # base64-encoded upload-keystore.jks
KEY_PROPERTIES           # contents of key.properties
FASTLANE_KEY_JSON        # contents of fastlane-key.json
APP_STORE_CONNECT_KEY    # contents of api_key.json
AUTH_KEY_P8_BASE64       # base64-encoded AuthKey.p8
```

---

## Common Pitfalls

| Issue | Fix |
|-------|-----|
| CocoaPods fails with locale error | `LANG=en_US.UTF-8 pod install` |
| Provisioning profile stale | Refresh in Xcode or run `fastlane produce` |
| Wrong Java version for Android build | `export JAVA_HOME=$(/usr/libexec/java_home -v 17)` |
| Google Play "package not found" | Upload first AAB manually via Play Console |
| App Store Connect API 401 | Check key ID, issuer ID, App Manager role |
| Android `key.properties` not found | Use path relative to `android/` directory |
| AAB rejected: target API level | Set `compileSdkVersion` and `targetSdkVersion` to 35+ |
| iOS archive fails: no signing cert | Add Apple Distribution cert in Keychain Access |
| `flutter build` hangs on CI | Add `--no-sound-null-safety` or check Flutter version match |
