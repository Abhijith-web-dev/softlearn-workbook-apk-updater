# Softlearn Workbook — Installation & In-App Update Instructions

Official distribution guide for installing and updating the **Softlearn Workbook** Android application directly via the GitHub release channel.

---

## 📱 Current Release Specifications

- **Version Name:** `v1.0.2`
- **Build Number / VersionCode:** `3`
- **Release Date:** November 27, 2026
- **Package Name:** `com.softlearn.workbook.android_app`
- **Minimum Android Version:** Android 6.0 (Marshmallow, API 23)
- **Target Android Version:** Android 15 (Vanilla Ice Cream, API 35)

---

## 🚀 How to Install & Update

### Method 1: Automatic 1-Tap In-App Update (Recommended)

If you already have any version of the Softlearn Workbook application installed:

1. **Home Screen Overlay Popup Notification:**
   - When you launch the app, if an update is available on GitHub, an **Overlay Popup Box** will immediately appear on the Home dashboard.
   - It displays:
     - The new version and build number (`v1.0.2 • Build 3`).
     - A side-by-side comparison with your installed version.
     - Release notes and changelog highlights.
     - Device architecture detection (e.g. `ARM64 (~20.8 MB)`).
   - Tap **Update Now** to immediately start downloading with real-time progress and trigger the Android package installer.
   - Or tap **Later** to dismiss the dialog for your current session.
2. **Persistent Home Notification Banner:**
   - If dismissed with "Later", a compact amber update notification banner remains visible at the top of your Home screen with an **UPDATE** button.
3. **Side Navigation Drawer (`NEW` Badge):**
   - Tap the **Menu icon (☰)** in the top-left corner anytime. An amber **`NEW`** badge and top-bar dot indicate the update is available.
   - Tap **App Updates** to view full system information and manage updates.

---

### Method 2: Manual Direct APK Installation

To install for the first time or manually update via your web browser:

1. **Choose your Architecture:**
   - For 99% of Android devices manufactured after 2018, download **`app-arm64-v8a-release.apk`** (~20.8 MB).
   - If using an older 32-bit device, download **`app-armeabi-v7a-release.apk`** (~18.6 MB).
   - If unsure, download **`app-release.apk`** (Universal, ~54.6 MB).
2. **Download the APK** from the table below.
3. Once downloaded, tap the notification or open your device **Files / Downloads** app and tap the APK file.
4. **Android Security Permission (First time only):**
   - If Android displays: *"For your security, your phone is not allowed to install unknown apps from this source"*:
     1. Tap **Settings** on the prompt.
     2. Toggle **Allow from this source** to **ON**.
     3. Press the back button.
5. Tap **Install** (or **Update**).
6. Tap **Open** to launch Softlearn Workbook.

---

## 📦 Direct Download Links

| Target Architecture | CPU / Device Type | File Size | Direct Download Link |
|---|---|---|---|
| **ARM64 (64-bit)** | Standard modern Android smartphones (Snapdragon, MediaTek, Exynos, Tensor) | **~20.8 MB** | [Download arm64-v8a APK](https://github.com/Abhijith-web-dev/softlearn-workbook-apk-updater/raw/main/app-arm64-v8a-release.apk) |
| **ARMv7 (32-bit)** | Legacy entry-level Android devices | **~18.6 MB** | [Download armeabi-v7a APK](https://github.com/Abhijith-web-dev/softlearn-workbook-apk-updater/raw/main/app-armeabi-v7a-release.apk) |
| **x86_64** | Android emulators, ChromeOS, and Intel/AMD tablets | **~22.2 MB** | [Download x86_64 APK](https://github.com/Abhijith-web-dev/softlearn-workbook-apk-updater/raw/main/app-x86_64-release.apk) |
| **Universal** | All architectures bundled together (Standalone) | **~54.6 MB** | [Download Universal APK](https://github.com/Abhijith-web-dev/softlearn-workbook-apk-updater/raw/main/app-release.apk) |

---

## 🛠️ How In-App Auto-Update Works (For Developers & Admins)

The in-app updater operates via a lightweight, serverless JSON feed hosted on GitHub:

1. **Version Manifest Endpoint:**
   `https://raw.githubusercontent.com/Abhijith-web-dev/softlearn-workbook-apk-updater/main/version.json`
   - Served directly from GitHub's CDN with zero latency and no authentication required.
2. **Background Check Mechanism:**
   - At startup or on request, the app reads the manifest.
   - If `remote.buildNumber > installed.buildNumber`, an amber indicator badge illuminates on the side navigation drawer.
3. **Bandwidth Optimization:**
   - The device CPU ABI is detected dynamically via `device_info_plus`.
   - The client fetches only the matching architecture split APK (~20 MB) instead of forcing a 55 MB universal download.

---

## 🚢 How to Build and Publish a New Update

To release a new update to all users, run the automated publishing script from the project root:

```powershell
.\scripts\publish_apk_update.ps1 -Version "1.0.2" -BuildNumber 3 -Notes "Description of changes"
```

This single command will:
1. Compile the split-per-abi release APKs.
2. Copy them into the updater distribution repository.
3. Update `version.json` with the new version, build number, and exact file sizes.
4. Commit and push directly to `softlearn-workbook-apk-updater` on GitHub.
5. All installed apps will instantly detect the update and notify users!
