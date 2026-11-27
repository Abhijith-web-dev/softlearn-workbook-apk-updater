# Softlearn Workbook APK Updater & Release Distribution

Official APK distribution repository and release feed for the **Softlearn Workbook** mobile application.

## Current Release
- **Version:** v1.0.0
- **Build Number:** 1
- **Release Date:** November 27, 2026
- **Changelog:** Saveetha Engineering College 2026 Academic Calendar integration, festive greetings, optimized calendar UI with zero cell overflow, and gender demographic options.

## Architecture-Tailored Downloads
| Target Architecture | ABI | Recommended For | File Size | Direct Download |
|---|---|---|---|---|
| Modern 64-bit ARM | `arm64-v8a` | Most modern Android phones (2018+) | ~20.7 MB | [Download APK](https://github.com/Abhijith-web-dev/softlearn-workbook-apk-updater/raw/main/app-arm64-v8a-release.apk) |
| 32-bit Legacy ARM | `armeabi-v7a` | Older Android devices | ~18.5 MB | [Download APK](https://github.com/Abhijith-web-dev/softlearn-workbook-apk-updater/raw/main/app-armeabi-v7a-release.apk) |
| Intel/AMD x86_64 | `x86_64` | Emulators & ChromeOS | ~22.0 MB | [Download APK](https://github.com/Abhijith-web-dev/softlearn-workbook-apk-updater/raw/main/app-x86_64-release.apk) |
| Universal Standalone | All | Any device | ~54.6 MB | [Download APK](https://github.com/Abhijith-web-dev/softlearn-workbook-apk-updater/raw/main/app-release.apk) |

## In-App Auto-Update Integration
The mobile app queries `https://raw.githubusercontent.com/Abhijith-web-dev/softlearn-workbook-apk-updater/main/version.json` at startup or on demand, compares the build number against the installed app version, and streams the matching split APK with native Android package installation.
