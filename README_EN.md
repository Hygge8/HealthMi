# HealthMi

[![iOS CI](https://github.com/Hygge8/HealthMi/actions/workflows/ios-ci.yml/badge.svg)](https://github.com/Hygge8/HealthMi/actions/workflows/ios-ci.yml)
[![Release](https://img.shields.io/github/v/release/Hygge8/HealthMi?label=Release)](https://github.com/Hygge8/HealthMi/releases)
[![Platform: iOS 17+](https://img.shields.io/badge/Platform-iOS%2017.0%2B-000000.svg?logo=apple)](project.yml)
[![Swift 6.0](https://img.shields.io/badge/Swift-6.0-F05138.svg?logo=swift&logoColor=white)](project.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

[中文](README.md) | **English** | [Install Guide (zh-CN)](docs/INSTALL_zh-CN.md) | [Changelog](CHANGELOG.md)

A native iOS SwiftUI app that syncs health metrics from **Xiaomi Mi Fitness** cloud directly into **Apple Health (HealthKit)** and provides **30-day sleep pattern analysis**.

## Features

- **9 Health Data Categories**: Daily activity (steps / distance / active calories), heart rate & resting heart rate, sleep with stages, blood oxygen (SpO2), respiratory rate, HRV, body composition (weight / body fat / BMI / lean body mass / basal energy), workouts with heart rate samples, and stress.
- **Multi-Region Support**: Mainland China, Russia, Europe, Global/International, Singapore, and United States with automatic API endpoint and timezone mapping.
- **Incremental Sync & Backfill**: Independent per-type sync cursors via SwiftData, plus one-tap 7 / 30 / 90 / all-time backfill.
- **Background Sync**: Scheduled periodic refresh using `BGAppRefreshTask`, with local failure notifications.
- **7-Day Trend Charts**: Interactive Swift Charts visualizations for steps, heart rate, sleep, and HRV.
- **30-Day Sleep Pattern Analysis**: Composite trend score, average duration and efficiency, bedtime/wake-up regularity (circular statistics), nocturnal awakenings, sleep stage breakdown, and actionable observations.
- **Daily Detail View**: Tap any day in the charts to inspect full daily metrics and stress records.
- **Sync History & CSV Export**: Persistent sync logs (auto-trimmed to 200 entries) and one-tap 7-day CSV export via the iOS share sheet.
- **Siri & Shortcuts**: App Intents integration for hands-free syncing.
- **In-App WebView Login**: Captures Xiaomi account cookies via `WKWebView` and stores credentials locally in iOS Keychain.

## How It Works

`HealthMi` ports the verified data-fetching protocol of [mi-fitness-mcp-cn](tools/mi-fitness-mcp-cn) to pure Swift 6:

1. **Authentication**: Exchanges Xiaomi `userId` / `passToken` cookies via `serviceLogin` for `ssecurity` and session cookies.
2. **Signed Requests**: Computes `signed_nonce = SHA256(ssecurity || nonce)` with RC4 encryption and SHA-1 signing against `hlth.io.mi.com` (`get_fitness_data_by_time` / `get_sport_records_by_time`).
3. **HealthKit Mapping**: Converts Mi Fitness metrics into native HealthKit sample types (stress is persisted locally via SwiftData because HealthKit has no native stress type).
4. **Idempotent Batch Writes**: Tags every sample with `HKMetadataKeyExternalUUID`, checks existing records by type and time window, and saves in a single batch (inspired by [healthloom.app](https://github.com/wpowiertowski/healthloom.app)).

## Data Mapping

| Mi Fitness Metric | Apple HealthKit Type | Conversion / Notes |
|---|---|---|
| Steps | `stepCount` | `count` |
| Distance | `distanceWalkingRunning` | `m` |
| Active Calories | `activeEnergyBurned` | `kcal` |
| Heart Rate / Resting HR | `heartRate` / `restingHeartRate` | `count/min` |
| Sleep | `sleepAnalysis` | `inBed` + stages (`awake`, `asleepCore`, `asleepDeep`, `asleepREM`) |
| Blood Oxygen (SpO2) | `oxygenSaturation` | Percentage → fraction (`98%` → `0.98`) |
| Respiratory Rate (sleep avg) | `respiratoryRate` | `count/min` |
| Heart Rate Variability (sleep HRV) | `heartRateVariabilitySDNN` | `ms` |
| Weight / Body Fat / BMI / Lean Mass / BMR | `bodyMass` / `bodyFatPercentage` / `bodyMassIndex` / `leanBodyMass` / `basalEnergyBurned` | Body fat percentage → fraction |
| Workouts | `HKWorkout` | Built with `HKWorkoutBuilder`, linked with avg/max HR samples |
| Stress | Stored in-app via SwiftData | Not written to HealthKit (no native type) |

## 30-Day Sleep Pattern Analysis

- Evaluates the last 30 days by default, assigning each night to its wake-up date and excluding explicitly marked naps.
- Prefers HealthMi-authored samples when multiple sleep sources exist (e.g. Apple Watch) to prevent double-counting, falling back to existing Apple Health sleep data if needed.
- Deduplicates overlapping stages via timeline sweep (priority: Awake → Deep → REM → Core → Unspecified).
- Computes nightly scores from duration (50%), efficiency (30%), and continuity (20%), blended 75%/25% with 30-day schedule regularity using circular statistics across midnight.

> Sleep insights are strictly for personal trend tracking and do not constitute medical diagnosis or treatment advice.

## Project Structure

```text
project.yml          XcodeGen project definition
HealthMi/
  App/               App entry, onboarding, dashboard, Keychain store, CSV exporter, charts, shortcuts
  MiFitness/         Swift port of Xiaomi Mi Fitness cloud API (Crypto, Session, API, Models, Parser, Region)
  Health/            HealthKit authorization, idempotent writer, type mapper, stats reader
  Sleep/             Sleep session deduplication, 30-day analyzer, HealthKit adapter, SwiftUI views
  Sync/              Sync engine, SwiftData cursors, background refresh, stress store, logs, migrations
  Support/           Info.plist, HealthKit entitlements, notifications, unified os.Logger
  Resources/         Assets and AppIcon
HealthMiTests/       Unit tests for crypto oracle vectors, parser, mapper, sync engine, cursors, sleep analysis
docs/                Installation & usage guide
tools/               Bundled Python reference implementation (mi-fitness-mcp-cn)
```

## Requirements

- Xcode 16+ (Swift 6.0)
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) (`brew install xcodegen`)
- iOS 17.0+ deployment target
- A paid Apple Developer account is required to sign the HealthKit entitlement for physical devices

## Build & Test

```bash
git clone https://github.com/Hygge8/HealthMi.git
cd HealthMi

# Generate Xcode project after changing project.yml
xcodegen generate

# Build for iOS Simulator
xcodebuild -project HealthMi.xcodeproj -scheme HealthMi \
  -destination 'generic/platform=iOS Simulator' build

# Run unit tests
xcodebuild -project HealthMi.xcodeproj -scheme HealthMi \
  -destination 'platform=iOS Simulator,name=iPhone 16 Pro' test

# Build for a physical iPhone (replace bundle ID and team ID with your own)
xcodebuild -project HealthMi.xcodeproj -scheme HealthMi \
  -destination 'platform=iOS,id=<DEVICE_UDID>' \
  PRODUCT_BUNDLE_IDENTIFIER=com.yourname.HealthMi \
  DEVELOPMENT_TEAM=<TEAM_ID> -allowProvisioningUpdates build
```

## Unsigned IPA Artifacts

Unsigned iPhone IPA builds (`HealthMi-Sleep-unsigned.ipa`) are available from [Releases](https://github.com/Hygge8/HealthMi/releases) and [GitHub Actions](https://github.com/Hygge8/HealthMi/actions/workflows/ios-ci.yml). You will need to re-sign the IPA with a provisioning profile that includes the HealthKit entitlement, or build directly with Xcode. See [docs/INSTALL_zh-CN.md](docs/INSTALL_zh-CN.md) for detailed device setup instructions.

## Caveats & Privacy

- **Unofficial API**: HealthMi interacts with Xiaomi's private cloud endpoints (`account.xiaomi.com` / `hlth.io.mi.com`). It is not affiliated with or endorsed by Xiaomi, and upstream APIs may change at any time.
- **Local-Only Credentials**: Your `userId` and `passToken` are stored exclusively in the iOS Keychain on your device and are never transmitted to any third-party server.
- **Token Expiration**: If syncing fails with `code=70016`, sign in again inside the app to refresh `passToken`.

## Contributing & Security

- See [CONTRIBUTING.md](CONTRIBUTING.md) for development and PR guidelines.
- See [SECURITY.md](SECURITY.md) for security and credential-handling details.

## License

Licensed under the **Apache License 2.0**. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for details.

The bundled reference implementation [tools/mi-fitness-mcp-cn](tools/mi-fitness-mcp-cn) is licensed under the **MIT License** (Copyright © 2026 Aleksej Kubulashvili).
