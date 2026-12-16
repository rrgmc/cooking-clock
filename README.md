# cooking-clock

Cooking Clock is an Android app for running several kitchen countdown timers at once.
The requirements are in [docs/PROMPT.md](docs/PROMPT.md).

## Features

- Several countdown clocks, one per row: name, time, and a start, pause or stop button.
- Tap the time to set it with hour, minute and second wheels, or with a 1 to 30 minute preset.
- Tap the name to type a new name or pick a saved one. A checkbox decides whether a typed name is saved. Saved names can be deleted.
- The menu on each row resets or deletes the clock (both ask first), and sets a background color and an alarm profile.
- Alarm profiles (under Settings) choose a sound and whether to vibrate. A default profile always exists.
- Exact alarms fire even when the app is closed or the phone is idle.
- An ongoing notification lists every active clock. Rows get smaller as clocks are added. If it is swiped away while a clock runs, it comes back.
- A home screen widget lists the active clocks.
- The top bar button pauses all clocks while any is running. Otherwise it deletes all clocks, after confirmation.
- The light bulb button keeps the screen on, and a short message confirms the change.

## Build

Requirements: JDK 17 or later and the Android SDK (platform 36).

```bash
./gradlew assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## CI and releases

- Every pull request to `master` and every push to `master` runs lint and unit tests, and builds a debug APK.
  Changes to documentation only (`*.md`, `docs/`) skip the build. The required check is `CI result`.
- Pushing a version tag such as `v1.2.3` (or `v1.2.3-rc.1`, published as a prerelease) runs CI on the tag,
  builds a signed release APK and publishes it as a GitHub release, with the version's section of
  `CHANGELOG.md` as the notes.
  The version name is taken from the tag (`1.2.3`). The version code is `major * 10000 + minor * 100 + patch`.

The release workflow needs four repository secrets:

| Secret | Value |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | The release keystore (`.jks`), base64 encoded |
| `ANDROID_KEYSTORE_PASSWORD` | The keystore password |
| `ANDROID_KEY_ALIAS` | The alias of the signing key in the keystore |
| `ANDROID_KEY_PASSWORD` | The key password |

To build a signed release APK locally, set `RELEASE_KEYSTORE_FILE`, `RELEASE_KEYSTORE_PASSWORD` and
`RELEASE_KEY_ALIAS`, then run `./gradlew assembleRelease -PappVersion=1.2.3`.

## Author

Rangel Reale <realerangel@gmail.com>
