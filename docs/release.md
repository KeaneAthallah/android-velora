# Mobile release process

Two ways to produce a build. Both must meet the requirements below; neither may
ship a development API address.

| Path | When | Command |
| --- | --- | --- |
| EAS (cloud) | Store builds (`.aab`), TestFlight, OTA updates | `npx eas-cli@latest build --profile production` |
| Local Gradle | The `velora.apk` that `dev.ps1` copies to `C:\Velora\velora.apk` | `android-velora\android\gradlew.bat assembleRelease` |

`eas.json` holds the profiles: `development` (dev client), `preview` (internal
APK), `production` (`.aab`).

## Requirements

1. **HTTPS only.** `usesCleartextTraffic` is not set, so Android blocks plain
   `http://` in release builds. `src/config/env.ts` already rejects a non-https
   public URL at runtime, which surfaces as "The API address is not configured".
   Dev builds keep cleartext through Expo's debug manifest overlay, so a LAN
   address still works in `npx expo run:android`.
2. **Pass the API URL explicitly.** `EXPO_PUBLIC_API_BASE_URL` must be set in
   the shell (or as an EAS environment variable) before building. Gradle's
   bundle task does not treat `EXPO_PUBLIC_*` as an input, so delete
   `android/app/build/generated/assets/react/release` after changing it —
   `dev.ps1` already does this before it builds.
3. **Bump the version before every store upload.** `expo.version` is the user
   facing version; `android.versionCode` and `ios.buildNumber` must increase
   (both are `1` today). Store uploads reject a repeated build number.
4. **Signing.** EAS manages the keystore when you let it generate one. For local
   release builds the keystore lives in the Gradle properties on the build
   machine; keep a backup, because an app cannot be updated with a different key.

## Store listing

Still needed: phone screenshots (portrait, at least two sizes), a feature
graphic, and the public privacy-policy URL (`https://<web-origin>/privacy`).

## Checks before a build

```bash
npx expo lint
npx tsc --noEmit
npx expo-doctor
```

CI (`.github/workflows/mobile.yml`) runs the first two on every push to `main`.
