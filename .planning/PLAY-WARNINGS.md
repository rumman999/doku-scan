# Play Console warnings — plan for the next release (1.0.2)

Raised on production release 2 (1.0.1), 2026-11-27.

## 1. DEX code optimization below threshold — FIX (deadline Feb 2027)

Play reports obfuscation at 1% (threshold 25%). Cause: `minifyEnabled false` in
`android/app/build.gradle`, so R8 never runs on the release build.

### Changes

`android/app/build.gradle`, `buildTypes.release`:

```gradle
release {
    if (keystorePropsFile.exists()) {
        signingConfig signingConfigs.release
    }
    minifyEnabled true
    shrinkResources true
    proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
}
```

`android/app/proguard-rules.pro`: start with the line below so crash reports stay
readable. Add keep rules only if testing finds something R8 broke.

```
-keepattributes SourceFile,LineNumberTable
-renamesourcefileattribute SourceFile
```

Existing keep rules we rely on (no action needed):
- `@capacitor/android` ships consumer rules that keep `@CapacitorPlugin` classes,
  `Plugin` subclasses and Cordova classes.
- AndroidX, Google Identity / Credential Manager and Play services ship their own
  consumer rules.

Most likely to break: `MainActivity` → `SocialLoginPlugin.handleGoogleLoginIntent`
(the Drive backup consent result), and any class looked up by name. If Drive backup
fails after minify, add:

```
-keep class ee.forgr.capacitor.social.login.** { *; }
```

Bump `versionCode 3`, `versionName "1.0.2"`.

### Test before uploading (release build on a real device)

1. `npm run build && npx cap sync android`, then build the signed release AAB.
2. Install a release APK from the same config (`./gradlew installRelease`, or
   bundletool from the AAB).
3. Exercise every native path:
   - camera scan, single and batch, with auto-capture
   - save, rename, reorder, merge, search
   - export PDF (password and watermark), share sheet
   - Google Drive backup: connect, back up, restore into a fresh install
4. `adb logcat | grep -iE "ClassNotFound|NoSuchMethod|DokuScan"` must stay clean.
5. Upload the AAB. AGP puts `mapping.txt` inside it and Play picks it up for
   deobfuscated crash reports. Check App bundle explorer → Downloads that it's there.
6. After rollout, the warning on the production release dashboard should be gone.

## 2. Deprecated edge-to-edge APIs — LEAVE

This is a "recommended action", not an issue, and has no deadline. The app targets
SDK 36, so Android 15+ already draws it edge-to-edge, and every screen pads with
`env(safe-area-inset-*)` (`app/page.tsx`, `app/scan/page.tsx`, and others). Nothing
renders under the system bars.

None of our own code calls the deprecated APIs (`setStatusBarColor`,
`setNavigationBarColor`, cutout modes), so the calls come from a dependency
(Capacitor, AndroidX or the sign-in library). They keep working, they're just
ignored on Android 15+. Updating Capacitor and plugins during normal maintenance
should clear it eventually.

Revisit only if a pre-launch report or user screenshot shows content under the
status or navigation bar.
