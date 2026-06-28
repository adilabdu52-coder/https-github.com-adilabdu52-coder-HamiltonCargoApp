# Hamilton Cargo Android Studio Project

This Android Studio project wraps the live Hamilton Cargo website in a production-style Android app.

## What it does
- Loads the live website: `https://hamtilton32.netlify.app/`
- Supports mobile file upload for payment screenshot forms
- Supports pull-to-refresh
- Handles back navigation inside the web app
- Opens phone, email, maps, WhatsApp, and SMS links in external apps
- Supports file downloads through Android DownloadManager

## Open in Android Studio
1. Extract this ZIP.
2. Open Android Studio.
3. Choose **Open** and select this project folder.
4. Let Gradle sync.
5. If Android Studio asks to create or update Gradle wrapper/project files, accept.
6. Run on a phone or emulator.

## Important build notes
- Project uses **compileSdk 35 / targetSdk 35**.
- Android Gradle Plugin 8.6 supports API level 35 and uses Gradle 8.7 with JDK 17 compatibility in the official release notes.
- If your Android Studio suggests upgrading AGP/Gradle, you can use the Upgrade Assistant.

## Change the website URL
Edit:
`app/src/main/java/com/hamiltoncargo/android/WebConfig.kt`

## Recommended next upgrade
If you want a fully native app later, the next step is to replace the WebView flow with direct quote, booking, payment, and tracking API screens.


## Build APK from your phone with GitHub Actions
If you do not have Android Studio on a laptop:
1. Create a new GitHub repository.
2. Upload all project files from this folder to that repository.
3. Open the **Actions** tab in GitHub.
4. Run **Build Android APK**.
5. After it finishes, open the workflow run and download the **HamiltonCargo-debug-apk** artifact.
6. Install the APK on your phone.

The workflow file is here:
`.github/workflows/build-apk.yml`
