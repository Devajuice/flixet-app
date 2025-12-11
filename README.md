# 🎬 Flixet Android App

[![GitHub tag (latest by date)](https://img.shields.io/github/v/tag/devajuice/flixet-app?style=flat-square)](https://github.com/devajuice/flixet-app/releases)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-blueviolet?style=flat-square&logo=kotlin)](https://kotlinlang.org/)
[![Min SDK](https://img.shields.io/badge/Min%20SDK-26%20(Oreo)-green?style=flat-square)](https://developer.android.com/about/versions/oreo)

> **🚧 Status: Still under development**
> This app is a minimal WebView wrapper. Future improvements may include a custom splash screen, better offline handling, and tighter integration with Flixet features.

## 🌟 Overview

The Flixet Android App is a simple native-style wrapper for the [Flixet website](https://flixet.vercel.app), built using an Android `WebView`. It allows users to install Flixet as a lightweight app on their Android device, ensuring the content is always in sync with the live website.

## ⬇️ Download & Installation

The latest production-ready APK is available on the GitHub Releases page.

### Get the App

[![Go to Releases](https://img.shields.io/badge/Download-Latest%20APK-blue?style=for-the-badge)](https://github.com/devajuice/flixet-app/releases)

### Sideload Instructions

1.  Download the newest `app-release.apk` from the link above or the **Releases** tab.
2.  Transfer the APK to your Android device.
3.  On your phone, you may need to **enable “Install from unknown sources”** for your browser/file manager.
4.  Install the downloaded APK file.

---

## ✨ Features

* **Full-Screen WebView:** Loads the Flixet website inside a dedicated, full-screen Android WebView.
* **Modern Web Support:** JavaScript and DOM storage are enabled for a seamless experience with modern web features.
* **Intuitive Navigation:** Implements proper back button support, navigating through WebView history before closing the application.
* **Minimal Permissions:** Only requires **Internet access permission** (`android.permission.INTERNET`), with no extra runtime permissions needed.
* **Easy Sideloading:** Signed release builds are published via GitHub Releases.

## ⚙️ Tech Stack & Architecture

This is a minimalist project designed for simplicity and performance.

### 🛠 Technology Used

* **Language:** Kotlin
* **Minimum SDK:** 26 (Android 8.0 - Oreo)
* **UI:** Simple XML layout (`activity_main.xml`) hosting a single `WebView`.
* **Activity:** `AppCompatActivity`
* **Build System:** Gradle (with Kotlin DSL - `build.gradle.kts`)

### 📂 Simplified Project Structure

| File | Description |
| :--- | :--- |
| `app/src/main/AndroidManifest.xml` | Declares `MainActivity`, the application theme, and the necessary **Internet** permission. |
| `app/src/main/java/com/devajuice/flixet/MainActivity.kt` | Configures the `WebView`, loads `https://flixet.vercel.app`, and handles back button logic. |
| `app/src/main/res/layout/activity_main.xml` | Contains the full-screen `WebView` element. |
| `app/src/main/res/mipmap-*` | Standard app launcher icons. |

---

## 💻 Development & Contribution

### Running Locally

To clone the repository and run the debug version on an emulator or connected device:

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/devajuice/flixet-app.git](https://github.com/devajuice/flixet-app.git)
    cd flixet-app
    ```
2.  Open the project in **Android Studio**.
3.  Connect an Android device or start an emulator.
4.  Click the **Run** button (usually a green triangle ▶️) in the toolbar to build and install the debug version on your target device.

### Changing the Target URL

The website URL loaded by the app is configured in `MainActivity.kt`:

```kotlin
// app/src/main/java/com/devajuice/flixet/MainActivity.kt

override fun onCreate(savedInstanceState: Bundle?) {
    // ... setup code
    webView.loadUrl("[https://flixet.vercel.app](https://flixet.vercel.app)") // <--- Edit this line
}
```
### Building a Release APK

1.  In Android Studio, go to **Build** → **Generate Signed Bundle / APK…**
2.  Select **APK**.
3.  **Create or select your keystore** for signing the application.
4.  Choose the **`release`** build type.
5.  After the build process completes, the signed APK will be generated in `app/release/app-release.apk`.
6.  This file should be uploaded to a new **GitHub Release** for public distribution.
