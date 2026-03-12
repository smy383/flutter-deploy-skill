# GitHub Actions CI/CD

## Setup Secrets

In GitHub repo → Settings → Secrets and variables → Actions, add:

```
KEYSTORE_BASE64        # base64 -i upload-keystore.jks | pbcopy
KEY_PROPERTIES         # contents of key.properties
FASTLANE_KEY_JSON      # contents of fastlane-key.json
APP_STORE_CONNECT_KEY  # contents of api_key.json
AUTH_KEY_P8_BASE64     # base64 -i AuthKey_XXXX.p8 | pbcopy
```

---

## Android Workflow

`.github/workflows/android-deploy.yml`:

```yaml
name: Android Deploy

on:
  push:
    tags:
      - 'v*'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.x'
          channel: 'stable'

      - name: Setup signing
        run: |
          echo "${{ secrets.KEYSTORE_BASE64 }}" | base64 -d > mobile/android/upload-keystore.jks
          echo "${{ secrets.KEY_PROPERTIES }}" > mobile/android/key.properties
          echo "${{ secrets.FASTLANE_KEY_JSON }}" > mobile/android/fastlane/fastlane-key.json

      - name: Install dependencies
        run: cd mobile && flutter pub get

      - name: Build AAB
        run: cd mobile && flutter build appbundle --release

      - name: Deploy to Play Store
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: '3.2'
      - run: |
          gem install fastlane
          cd mobile/android && fastlane production
```

---

## iOS Workflow

`.github/workflows/ios-deploy.yml`:

```yaml
name: iOS Deploy

on:
  push:
    tags:
      - 'v*'

jobs:
  deploy:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4

      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.x'
          channel: 'stable'

      - name: Setup signing keys
        run: |
          echo "${{ secrets.APP_STORE_CONNECT_KEY }}" > mobile/ios/fastlane/api_key.json
          echo "${{ secrets.AUTH_KEY_P8_BASE64 }}" | base64 -d > mobile/ios/fastlane/AuthKey_XXXX.p8

      - name: Install dependencies
        run: |
          cd mobile && flutter pub get
          cd ios && LANG=en_US.UTF-8 pod install

      - name: Build iOS
        run: |
          cd mobile
          flutter build ios --release --no-codesign
          cd ios
          xcodebuild -workspace Runner.xcworkspace \
            -scheme Runner -configuration Release \
            -archivePath build/Runner.xcarchive archive
          xcodebuild -exportArchive \
            -archivePath build/Runner.xcarchive \
            -exportOptionsPlist ExportOptions.plist \
            -exportPath build/ios/ipa

      - name: Deploy to App Store
        run: |
          gem install fastlane
          cd mobile/ios && fastlane deploy_appstore
```

---

## Combined Workflow (Both Platforms)

For teams deploying both simultaneously, use a matrix or sequential jobs:

```yaml
name: Full Deploy

on:
  workflow_dispatch:
    inputs:
      version:
        description: 'Version (e.g. 1.0.25)'
        required: true
      notes:
        description: 'Release notes'
        required: true

jobs:
  android:
    runs-on: ubuntu-latest
    # ... (android steps above)

  ios:
    runs-on: macos-latest
    needs: []   # Run in parallel with android
    # ... (ios steps above)
```
