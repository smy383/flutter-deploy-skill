# Fastfile & Appfile Templates

## Android

### mobile/android/fastlane/Appfile
```ruby
json_key_file("fastlane-key.json")
package_name("com.yourapp.app")
```

### mobile/android/fastlane/Fastfile
```ruby
default_platform(:android)

platform :android do

  desc "Deploy to Play Store production"
  lane :production do
    upload_to_play_store(
      track: 'production',
      aab: '../build/app/outputs/bundle/release/app-release.aab',
      release_status: 'completed',
      skip_upload_apk: true,
      skip_upload_metadata: true,
      skip_upload_images: true,
      skip_upload_screenshots: true,
    )
  end

  desc "Deploy to Play Store internal test track"
  lane :internal do
    upload_to_play_store(
      track: 'internal',
      aab: '../build/app/outputs/bundle/release/app-release.aab',
      release_status: 'completed',
      skip_upload_apk: true,
      skip_upload_metadata: true,
      skip_upload_images: true,
      skip_upload_screenshots: true,
    )
  end

end
```

---

## iOS

### mobile/ios/fastlane/Appfile
```ruby
app_identifier("com.yourapp.remote")
apple_id("your@email.com")
itc_team_id("XXXXXXXXXX")
team_id("XXXXXXXXXX")
```

### mobile/ios/fastlane/Fastfile
```ruby
default_platform(:ios)

platform :ios do

  desc "Upload to TestFlight"
  lane :deploy_appstore do
    api_key = app_store_connect_api_key(
      key_id: "XXXXXXXXXX",
      issuer_id: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      key_filepath: "./AuthKey_XXXXXXXXXX.p8",
    )

    upload_to_testflight(
      api_key: api_key,
      ipa: "../build/ios/ipa/YourApp.ipa",
      skip_waiting_for_build_processing: true,
    )
  end

  desc "Upload to TestFlight + submit for App Store review with release notes"
  lane :submit_with_notes do |options|
    version     = options[:version]
    build       = options[:build]
    notes_en    = options[:notes] || "Bug fixes and improvements"
    notes_ko    = options[:notes_ko] || notes_en

    api_key = app_store_connect_api_key(
      key_id: "XXXXXXXXXX",
      issuer_id: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      key_filepath: "./AuthKey_XXXXXXXXXX.p8",
    )

    # Upload IPA to TestFlight
    upload_to_testflight(
      api_key: api_key,
      ipa: "../build/ios/ipa/YourApp.ipa",
      skip_waiting_for_build_processing: false,
    )

    # Submit for App Store review
    deliver(
      api_key: api_key,
      app_version: version,
      build_number: build,
      submit_for_review: true,
      automatic_release: false,
      force: true,
      skip_screenshots: true,
      skip_metadata: false,
      release_notes: {
        "en-US" => notes_en,
        "ko"    => notes_ko,
      },
    )
  end

end
```

---

## Build IPA before fastlane

```bash
cd mobile

# Build without code signing (fastlane handles signing)
flutter build ios --release --no-codesign

# Archive and export IPA via xcodebuild
cd ios
xcodebuild -workspace Runner.xcworkspace \
  -scheme Runner \
  -configuration Release \
  -archivePath build/Runner.xcarchive \
  archive

xcodebuild -exportArchive \
  -archivePath build/Runner.xcarchive \
  -exportOptionsPlist ExportOptions.plist \
  -exportPath build/ios/ipa
```

### ExportOptions.plist (place in mobile/ios/)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>method</key>
  <string>app-store</string>
  <key>teamID</key>
  <string>XXXXXXXXXX</string>
  <key>uploadBitcode</key>
  <false/>
  <key>uploadSymbols</key>
  <true/>
</dict>
</plist>
```
