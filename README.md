# Node Space Android

Android WebView wrapper for the Node Space HTML app. The HTML app is bundled at `app/src/main/assets/index.html` and served through AndroidX WebViewAssetLoader so it has a stable HTTPS origin for browser storage such as IndexedDB.

## Build

Run `gradle assembleDebug` with JDK 17 and Android SDK installed, or push this repository to GitHub and run the `Build Node Space APK` workflow in the Actions tab. The debug APK is uploaded as the `Node-Space-APK` artifact.
