# LUMA AI for Android

The Android app wraps the same LUMA interface in a secure local WebView origin. It keeps chat history and preferences in the app's local storage, opens Android's file picker for image/PDF/text attachments, and uses Android speech recognition for voice input.

## Build

Open this `android` directory in Android Studio and build the `app` debug variant, or run:

```sh
gradle -p android assembleDebug
```

The APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`. GitHub Actions builds an APK artifact on pushes to `main`, tag pushes, and manual workflow runs. The artifact can be attached to a GitHub Release for a permanent download URL.

The app's JavaScript runs in Android WebView, with Android-provided file selection and speech recognition. PDF.js is loaded only when a PDF is selected, so an unavailable CDN cannot prevent the app from starting.

## API key

The APK does not contain a Groq API key. Enter it once in the app's Settings; it is saved in this app's private WebView storage and reused on later launches. Do not commit or distribute an API key in the APK source.
