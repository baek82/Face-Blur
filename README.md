# Face blur (Android)

Pick a photo or video; every face is found and blurred or pixelated on the phone.
Add a few photos of your child under **My child** and their face stays visible.
Nothing is uploaded: the face models are inside the app and it works offline.

Android 10 or newer. Saved files go to the Gallery: `Pictures/Face blur` and `Movies/Face blur`.

## Build it in Android Studio

1. Unzip this folder and open it in Android Studio (File > Open > `FaceBlur`).
2. Let Gradle sync. If Studio offers to upgrade the Android Gradle Plugin, accept it.
3. Plug in your phone with USB debugging on and press Run, or use
   Build > Build App Bundle(s) / APK(s) > Build APK(s) and copy
   `app/build/outputs/apk/debug/app-debug.apk` to the phone.

## Or build it on GitHub (no Android Studio)

Every push to `main` builds the app and publishes a GitHub Release with
`FaceBlur.apk` attached. Open the repo's **Releases** page on your phone,
download `FaceBlur.apk` and tap it to install (allow "Install unknown apps"
if Android asks). Installing a newer release over an older one keeps your
My child photos.

## Google Play

Play needs a signed App Bundle: Build > Generate Signed Bundle / APK in
Android Studio. Change `applicationId` in `app/build.gradle` to your own first
(for example `com.yourname.faceblur`).

## How it's put together

- `app/src/main/assets/www/` is the whole app: `index.html` plus face-api.js
  (MIT) and its face detection, landmark and recognition models.
- `MainActivity.java` shows that page in a WebView, serves the files from the
  APK, opens the system picker for photos/videos, and saves results into the
  Gallery through MediaStore.
- To change the app, edit `index.html` and rebuild.
