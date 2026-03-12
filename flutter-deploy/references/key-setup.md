# Key File Setup Guide

## Android: Google Play Service Account Key

### 1. Create Service Account
1. Go to [Google Play Console](https://play.google.com/console) → Setup → API access
2. Link to Google Cloud project (or create new)
3. Click "Create new service account"
4. Go to Google Cloud Console → Grant role: **Service Account User** + **Release Manager**
5. Download JSON key → save as `mobile/android/fastlane/fastlane-key.json`

### 2. Grant Play Console permissions
Back in Play Console → Users and permissions → Invite user:
- Email: (service account email from JSON)
- Permissions: Release manager (or Admin)

### 3. key.properties
Create `mobile/android/key.properties`:
```properties
storePassword=YOUR_KEYSTORE_PASSWORD
keyPassword=YOUR_KEY_PASSWORD
keyAlias=upload
storeFile=../upload-keystore.jks
```

### 4. upload-keystore.jks
```bash
# Generate new keystore (first time only)
keytool -genkey -v -keystore upload-keystore.jks \
  -alias upload -keyalg RSA -keysize 2048 -validity 10000

# Place at mobile/android/upload-keystore.jks
```

> ⚠️ Back up the keystore securely — losing it means you cannot update your app.

### 5. build.gradle setup
In `mobile/android/app/build.gradle`:
```groovy
def keystoreProperties = new Properties()
def keystorePropertiesFile = rootProject.file('key.properties')
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}

android {
    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
            storePassword keystoreProperties['storePassword']
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
```

---

## iOS: App Store Connect API Key

### 1. Generate API Key
1. Go to [App Store Connect](https://appstoreconnect.apple.com) → Users and Access → Keys
2. Click "+" → Name: "Fastlane" → Role: **App Manager**
3. Download `AuthKey_XXXXXXXXXX.p8` (can only download once!)
4. Note the **Key ID** and **Issuer ID**

### 2. api_key.json
Create `mobile/ios/fastlane/api_key.json`:
```json
{
  "key_id": "XXXXXXXXXX",
  "issuer_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----",
  "in_house": false,
  "is_key_content_base64": false
}
```

Or reference the .p8 file path:
```json
{
  "key_id": "XXXXXXXXXX",
  "issuer_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "key_filepath": "./AuthKey_XXXXXXXXXX.p8",
  "in_house": false
}
```

Place `AuthKey_XXXXXXXXXX.p8` at `mobile/ios/fastlane/AuthKey_XXXXXXXXXX.p8`

---

## .gitignore

Add to `mobile/.gitignore` (or root `.gitignore`):
```gitignore
# Android signing
android/upload-keystore.jks
android/key.properties
android/fastlane/fastlane-key.json

# iOS signing
ios/fastlane/api_key.json
ios/fastlane/AuthKey_*.p8
```
