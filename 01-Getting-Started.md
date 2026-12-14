# 01 Getting Started

## What you need

| Tool | Version | Notes |
|---|---|---|
| JDK | **17** | AGP 9.5 requires 17; 21 also works |
| Android Studio | any version that ships AGP 9.5 | or build from the command line |
| Android SDK Platform | **37.2** (`platforms;android-37.2`) | the Compose 1.13 libraries require `compileSdk 37.2` |
| SDK Build Tools | 36.0.0 or newer | 37.0.0 is what CI uses |
| Device or emulator | **Android 7.0 (API 24)** or newer | that is the hard floor, see below |

> **Why API 24 is the floor.** `androidx.compose.ui` 1.13.1 and
> `androidx.datastore` 1.3.0 both declare `minSdkVersion 24` in their manifests, so the
> app cannot be built for anything older. `core` and `activity` allow 23, Compose does
> not.

## Clone

```bash
git clone https://github.com/crazy-crazy-0/Hanuman-chalisa-odia.git
cd Hanuman-chalisa-odia
```

## Add the recording (optional)

The app ships as a complete reader on its own. The recording is a commercial T-Series
release, so it is **not** in the repository. To get the full experience:

```bash
./scripts/fetch_audio.sh
```

The script downloads the file from archive.org, checks its MD5, and drops it in
`app/src/main/assets/audio/`. It refuses to continue if the upstream file has changed.
Read [05 Audio and Sync](05-Audio-and-Sync) before you distribute anything that
contains it.

## Build

```bash
# debug, installable
./gradlew :app:assembleDebug

# release, signed with the sideload key
./gradlew :app:assembleRelease
```

Outputs:

```
app/build/outputs/apk/debug/app-debug.apk      ~14 MB without audio, ~37 MB with
app/build/outputs/apk/release/app-release.apk
```

Android Studio users can just open the folder and press Run. Android Studio will
create `local.properties` with your SDK path; on the command line, either create it
yourself:

```properties
sdk.dir=/path/to/Android/Sdk
```

or export `ANDROID_HOME`.

## Install and run

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## What you should see

1. **Home** — the artwork, ଶ୍ରୀ ହନୁମାନ ଚାଳିଶା, the paath counter, and up to three
   buttons: ପାଠ ଆରମ୍ଭ କରନ୍ତୁ, ଶୁଣି ଶୁଣି ପଢ଼ନ୍ତୁ, ଅର୍ଥ ସହିତ ପଢ଼ନ୍ତୁ.
   The middle one only appears when the recording is bundled.
2. **Reader** — ॥ ଦୋହା ॥, ॥ ଚୌପାଈ ॥ headings and 43 cards, each with its label
   (ଚୌପାଈ ୭), the two sung lines, and its ଅର୍ଥ.
3. **Player bar** — a seek bar, the clock in Odia numerals, and ଶୁଣନ୍ତୁ / ବିରାମ.

Press play: the card of the verse being sung gets an outline, the line being sung turns
bold saffron, and the list follows.

## First build is slow

The first build downloads AGP, Compose, Kotlin and the SDK components — expect several
minutes. Later builds are seconds.

If the first build fails, the answer is almost always one of: JDK version, missing
`platforms;android-37.2`, or the Kotlin metadata mismatch described in
[08 Troubleshooting](08-Troubleshooting).

## Where to go next

- Want to understand the code? [03 Architecture](03-Architecture)
- Want to change wording or fix a verse? [04 The Odia Text](04-The-Odia-Text)
- Want the highlight tighter or looser? [05 Audio and Sync](05-Audio-and-Sync)
- Want to publish? [07 Build and Release](07-Build-and-Release) and
  [09 Roadmap and Legal](09-Roadmap-and-Legal)
