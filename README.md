# flutter-deploy-skill

Full deployment skill for Flutter apps — **iOS (App Store) + Android (Google Play)** simultaneously via fastlane.

A [Claude Code](https://claude.ai/code) skill that automates the entire release pipeline: version bump → build → sign → upload → submit.

## What it does

- Sets up **fastlane** for both iOS and Android from scratch
- Automates **version bumping** in `pubspec.yaml`
- Configures **App Store Connect API** and **Google Play service account** keys
- Provides complete **Fastfile templates** with production/internal/review lanes
- Includes **GitHub Actions** workflows for CI/CD
- Covers **multilingual release notes** (required by Apple)
- Documents **real-world pitfalls** and their fixes

## Install

### Using npx skills (recommended)

```bash
npx skills add smy383/flutter-deploy-skill -g
```

### Manual (git clone)

```bash
git clone https://github.com/smy383/flutter-deploy-skill ~/.claude/skills/flutter-deploy-skill
```

## Usage

Once installed, ask Claude Code:

```
> Set up Flutter deployment for my app
> Deploy my Flutter app to App Store and Play Store
> Configure fastlane for iOS and Android
```

Claude will assess your project, ask about your keys and bundle IDs, then set everything up.

## What's included

```
flutter-deploy/
├── SKILL.md                            # Main skill (deployment workflow)
└── references/
    ├── key-setup.md                    # API key setup guide
    │   ├── Google Play service account
    │   ├── App Store Connect API key
    │   └── Android keystore setup
    ├── fastfile-templates.md           # Complete Fastfile templates
    │   ├── Android: production / internal lanes
    │   └── iOS: deploy_appstore / submit_with_notes lanes
    └── github-actions.md              # CI/CD workflow files
        ├── Android deploy workflow
        ├── iOS deploy workflow
        └── Combined workflow
```

## Key features

### Simultaneous iOS + Android deploy
```bash
cd mobile/android && fastlane production && \
cd ../ios && fastlane submit_with_notes version:"1.0.25" build:"25" notes:"Bug fixes"
```

### Version bump automation
Single source of truth — edit `pubspec.yaml` only:
```yaml
version: 1.0.25+25   # Flutter handles the rest
```

### Common pitfalls covered

| Issue | Fix |
|-------|-----|
| CocoaPods locale error | `LANG=en_US.UTF-8 pod install` |
| Provisioning profile stale | Refresh in Xcode or `fastlane produce` |
| Wrong Java version | `export JAVA_HOME=$(/usr/libexec/java_home -v 17)` |
| Play Store "package not found" | Upload first AAB manually via Console |
| App Store Connect 401 | Check key ID, issuer ID, App Manager role |

## Requirements

- Flutter SDK 3.x+
- fastlane (`brew install fastlane`)
- Xcode (for iOS builds)
- Android SDK (for Android builds)
- Apple Developer account + App Store Connect API key
- Google Play Console + service account key

## Built with real-world experience

This skill is based on the production deployment pipeline of [ttapp](https://ttapp-remote.com) — a mobile remote for Claude Code, deployed to both App Store and Google Play.

## License

MIT
