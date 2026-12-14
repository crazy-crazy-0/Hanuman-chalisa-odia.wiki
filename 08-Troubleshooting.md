# 08 Troubleshooting

## Installing

### "App not installed" (or `INSTALL_FAILED_UPDATE_INCOMPATIBLE`)

The APK is signed with a different certificate than the copy already on the phone.
Android will not replace an app with one signed by another key.

```bash
adb uninstall com.hanumanchalisa.odia
```

or *Settings → Apps → ହନୁମାନ ଚାଳିଶା → Uninstall*, then install again. From version 1.2.0
onward every build in this repository uses one fixed key (`app/hc-sideload.jks`), so this
should only happen once, when moving from an older build.

### "There was a problem parsing the package"

The file is truncated or corrupt. The full APK is ~37 MB with the recording, ~14 MB
without. Check:

```bash
sha256sum hanuman-chalisa-odia-1.2.0.apk     # against the release body
unzip -t hanuman-chalisa-odia-1.2.0.apk      # "No errors detected"
```

Re-download rather than trying to repair it.

### "App not installed" on an older phone

`minSdkVersion` is **24**. Android 6.0 and below cannot install this app, and no flag
changes that: `androidx.compose.ui` 1.13.1 and `androidx.datastore` 1.3.0 both require
API 24 at the manifest level. Check *Settings → About phone → Android version*.

### Install blocked by Play Protect

Sideloaded APKs signed with an unknown key sometimes trigger "unsafe app blocked". Use
*Install anyway*, or turn off scanning in the Play Store settings while you test.

## Building

### `Failed to find target with hash string 'android-37.2'`

The Compose 1.13 libraries require `compileSdk 37.2`. Install it:

```bash
sdkmanager "platforms;android-37.2" "build-tools;37.0.0"
```

Android Studio offers it in the SDK Manager under *Android 17.0 / API 37.2*.

### `Module was compiled with an incompatible version of Kotlin`

```
The binary version of its metadata is 2.4.0, expected version is 2.2.0.
```

AGP 9.5's built-in Kotlin defaults to compiler 2.2.10, but Compose 1.13 and
kotlinx-serialization 1.13 are built with Kotlin 2.4 metadata. The project therefore
pins the Kotlin plugins to **2.5.0** in the root `build.gradle.kts`:

```kotlin
id("org.jetbrains.kotlin.plugin.compose") version "2.5.0" apply false
id("org.jetbrains.kotlin.plugin.serialization") version "2.5.0" apply false
```

Do not add `org.jetbrains.kotlin.android` — AGP 9 has built-in Kotlin and applying it
fails with *"Cannot add extension with name 'kotlin'"*.

### `Unsupported class file major version` / JDK errors

AGP 9.5 requires **JDK 17**. Check *File → Settings → Build → Gradle → Gradle JDK*, or:

```bash
java -version   # must be 17 or newer
```

### Gradle crashes: `Map failed` / `Native memory allocation (mmap) failed`

Not enough memory or address space. See the flags in
[07 Build and Release](07-Build-and-Release#building-in-constrained-environments). The
short version:

```bash
ulimit -v unlimited
gradle :app:assembleDebug --no-daemon \
  -Dorg.gradle.jvmargs="-Xmx1100m -XX:CompressedClassSpaceSize=64m -XX:MaxMetaspaceSize=384m"
```

### `Cannot add task 'wrapper'` or a wrapper that will not run

Regenerate it:

```bash
gradle wrapper --gradle-version 9.9.4 --distribution-type bin
```

## The app runs, but something is off

### The player bar and ଶୁଣି ଶୁଣି ପଢ଼ନ୍ତୁ are missing

The recording is not in the APK. Run `./scripts/fetch_audio.sh` and rebuild. This is not
a bug: without the asset the app is a complete reader and hides the player on purpose
(`PlaybackState.available` is false).

### The player appears but nothing plays

Check the asset made it in, and that it is stored uncompressed:

```bash
unzip -v app/build/outputs/apk/debug/app-debug.apk | grep audio
# must say "Stored", not "Defl"
```

`MediaPlayer` opens it with `openFd()`, which fails on a compressed asset. That is what
`androidResources { noCompress += "mp3" }` in `app/build.gradle.kts` is for.

### The highlight is late, or early

`SYNC_LEAD_MS` in `ui/ChalisaViewModel.kt`:

| Symptom | Change |
|---|---|
| highlight arrives after the voice | raise it, 180–250 for Bluetooth |
| highlight arrives before the voice | lower it, 60–100 |

Rebuild after changing it.

### The highlight jumps to the wrong verse

The timings are per recording. If the mp3 was replaced (different edit, different
intro), every timing is off. Re-time it — [05 Audio and Sync](05-Audio-and-Sync).

### Scrolling fights me while playing

The reader scrolls only when the sung verse has left the screen or dropped below the
fold. If you want to read ahead, pause: the follow is disabled when `isPlaying` is false.

### Odia text looks cramped or clipped

Line heights are set per style in `ui/theme/Type.kt` (34 sp for 20 sp body). If you add
a style, give it at least 1.7× line height, or Odia matras will collide.

## Data and content

### A verse shows the wrong meaning, or the Odia is wrong

Everything is in `app/src/main/assets/chalisa_odia.json`. Change it there, not in code.
Keep the danda `।` between the two lines — the reader splits on it for per-line
highlighting. See [04 The Odia Text](04-The-Odia-Text).

### The app shows ପାଠ ଖୋଲିପାରିଲା ନାହିଁ

The asset failed to parse. Validate it:

```bash
python3 -m json.tool app/src/main/assets/chalisa_odia.json > /dev/null && echo ok
```

The common cause is an unbalanced quote or a missing field after a hand edit.

## CI

### The workflow fails at `setup-android`

Usually the SDK licence step. Re-run the job; if it persists, pin the platform
explicitly with `sdkmanager "platforms;android-37.2"` before the build step.

### The release is missing the APK

Check the artefact name step: it reads `versionName` out of `app/build.gradle.kts` with
`grep -oP`. If you change that line's formatting, the step breaks.
