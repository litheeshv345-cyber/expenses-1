# Expenses – Android app

House expenses, bike fuel and mileage, oil changes, service, and insurance / RC / PUC reminders.
The whole app is in `app/src/main/assets/index.html`, shown full-screen in an Android WebView.
Your data is saved on the phone.

## Get the APK without installing anything (GitHub)

1. Sign in at github.com and create a new repository (for example `expenses-app`).
2. Click **uploading an existing file**, then drag in everything from this folder,
   including the hidden `.github` folder (on Windows, turn on "Hidden items" in File Explorer's View menu).
   Click **Commit changes**.
3. Open the **Actions** tab. The "Build APK" job starts by itself and takes about 3–5 minutes.
4. When it shows a green tick, open the job, scroll to **Artifacts**, and download `Expenses-apk`.
5. Unzip it to get `app-debug.apk`, copy it to your phone, and open it.
   Allow "Install unknown apps" for your file manager or browser when Android asks.

## Or build it in Android Studio

1. Install Android Studio, then **File → Open** this folder.
2. Let it sync (it downloads the build tools the first time).
3. **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
4. The file appears at `app/build/outputs/apk/debug/app-debug.apk`.

## Changing the app later

Replace `app/src/main/assets/index.html` with a new version and build again.
Increase `versionCode` in `app/build.gradle` so the phone installs it as an update without losing data.
