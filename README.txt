CHASE: LAUT LEPAS - ANDROID WRAPPER PROJECT

What this is:
- Android Studio project wrapping the existing standalone game HTML in a fullscreen WebView.
- JavaScript, localStorage, touch controls, and the existing HTML game are included.
- Portrait orientation, hardware-accelerated WebView, and immersive fullscreen.

Build APK:
1. Install Android Studio and Android SDK Platform 35.
2. Open this folder (CHASE_Laut_Lepas_Android) in Android Studio.
3. Allow Gradle sync/download.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK output is usually app/build/outputs/apk/debug/app-debug.apk.
6. For testing, install the debug APK on your Android phone.

Notes:
- This ZIP is the project source, not a compiled APK. This environment has no Android SDK/Gradle installation, so APK compilation could not be done here.
- The HTML file is self-contained and runs locally in the app. No internet permission is requested.
- Test the game controls/audio in the resulting APK. Android WebView behavior can differ from Chrome.
