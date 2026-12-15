# Paint Mix Finder (Android) — Saray Atelier

The Paint Mix Finder web app packaged as an Android app. The whole app lives in
`app/src/main/assets/index.html` and runs offline. "My paints" is saved on the phone,
"Upload photo" opens the gallery, and the Instagram button opens Instagram.

## Option A: build the APK on GitHub (no software to install)

1. Create a free account at github.com, then create a new **private** repository.
2. Upload every file and folder from this zip into it. Use "Add file → Upload files" and drag in the
   unzipped folder contents. Make sure the hidden `.github` folder is included.
3. Open the **Actions** tab. The "Build APK" workflow starts by itself; you can also run it with
   "Run workflow". It takes about 3–5 minutes.
4. When it shows a green tick, open the run and download **PaintMixFinder-apk** under *Artifacts*.
   Unzip it to get `app-debug.apk`.
5. Copy the APK to your phone and open it. Android will ask you to allow installs from that
   source (Files app or browser). Allow it, then tap Install.

## Option B: Android Studio

1. Install Android Studio, then choose **File → Open** and select this folder.
2. Let it finish syncing. If it asks to create a Gradle wrapper or to download a Gradle version, accept.
3. Choose **Build → Build App Bundle(s) / APK(s) → Build APK(s)**. The APK is saved in
   `app/build/outputs/apk/debug/app-debug.apk`.

## Updating the app

Replace `app/src/main/assets/index.html` with a new version of the page. Increase `versionCode`
in `app/build.gradle` by 1, then build again. If you install the new APK over the old one,
your saved paints are kept.

## Notes

- This builds a *debug* APK, which is fine for installing on your own phones and sharing with
  friends. To publish on Google Play you need a release build signed with your own key.
- App ID: `com.sarayatelier.paintmix`. Minimum Android version: 7.0.
