# Doc Vault — Android Application

Generated with DroidWrap (Native Kotlin WebView Wrapper).

- **Target Web App URL:** `https://elegant-malabi-2a21c5.netlify.app/#/home`
- **Application ID:** `com.elegantmalabi.app`
- **Version:** `1.0.0` (code `1`)
- **Android SDK:** Min API 24 · Target API 35

## Option 1: Build APK in Android Studio (Local)

1. Unzip this folder and open it in **Android Studio** (Ladybug or newer).
2. Wait for Gradle Sync to finish downloading dependencies.
3. Connect an Android phone (with USB Debugging enabled) or launch an emulator, then click **Run**.
4. To generate a shareable APK: go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. To publish on Google Play: go to **Build → Generate Signed App Bundle / APK → Android App Bundle (.aab)**.

## Option 2: Build APK in the Cloud (No Android Studio Needed)

1. Create a new GitHub repository and upload the unzipped files from this archive.
2. Open the **Actions** tab in your GitHub repository.
3. Run the **Build Android APK** workflow.
4. Download the compiled `.apk` file from the workflow **Artifacts** section and install it on any Android device.

## Netlify Edge Access / Login Note

This project keeps `elegant-malabi-2a21c5.netlify.app` and `app.netlify.com` inside the Android WebView with cookies and DOM storage enabled so Netlify authentication redirects complete smoothly inside the app.
