# 02 Project Structure

```
Hanuman-chalisa-odia/
├── .github/workflows/release.yml     builds + publishes the APK on a v* tag
├── app/
│   ├── build.gradle.kts              module config, signing, dependencies
│   ├── hc-sideload.jks               the sideloading key (public, see 07)
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── assets/
│       │   ├── chalisa_odia.json     the whole dataset: 43 verses + timings
│       │   └── audio/                the recording lives here, git-ignored
│       ├── java/com/hanumanchalisa/odia/
│       │   ├── MainActivity.kt
│       │   ├── OdiaChalisaApp.kt
│       │   ├── data/
│       │   │   ├── ChalisaModels.kt
│       │   │   ├── ChalisaRepository.kt
│       │   │   ├── ChalisaPlayer.kt
│       │   │   └── ChalisaPrefs.kt
│       │   └── ui/
│       │       ├── ChalisaViewModel.kt
│       │       ├── AppRoot.kt
│       │       ├── OdiaStrings.kt
│       │       ├── OdiaText.kt
│       │       ├── home/HomeScreen.kt
│       │       ├── reader/ReaderScreen.kt
│       │       └── theme/{Color,Theme,Type}.kt
│       └── res/
│           ├── drawable-*/           adaptive-icon foregrounds
│           ├── drawable-nodpi/       home_hero.webp
│           ├── mipmap-*/             legacy + round launcher icons
│           ├── values/               strings, colours, theme
│           ├── values-night/         dark window background + theme
│           └── xml/                  backup rules
├── gradle/wrapper/                   Gradle 9.9.4 wrapper
├── scripts/fetch_audio.sh            optional recording download
├── build.gradle.kts                  plugin versions
├── settings.gradle.kts               repositories, module list
└── gradle.properties
```

## What each file does

| File | Responsibility |
|---|---|
| `OdiaChalisaApp.kt` | Application class. Holds the two singletons: `ChalisaRepository` and `ChalisaPrefs`. Manual DI — a container of two, no framework. |
| `MainActivity.kt` | Single activity. `enableEdgeToEdge()`, builds the view-model factory, sets the Compose tree. |
| `data/ChalisaModels.kt` | `@Serializable` models: `ChalisaContent`, `ChalisaVerse`, `ChalisaAudio`. Also `ChalisaVerse.lines`, which splits a verse on its danda. |
| `data/ChalisaRepository.kt` | Reads `assets/chalisa_odia.json` once on `Dispatchers.IO`, caches it in memory. No network anywhere. |
| `data/ChalisaPlayer.kt` | `MediaPlayer` wrapper: prepare from an asset `FileDescriptor`, play/pause/seek, audio focus, a 60 ms position ticker, and a `StateFlow<PlaybackState>`. |
| `data/ChalisaPrefs.kt` | DataStore preferences: font scale, meaning visibility, paath count. Clamps font scale to 0.85–1.9. |
| `ui/ChalisaViewModel.kt` | Merges content + prefs + playback into `ChalisaUiState`; exposes `positionMs` separately; owns the player's lifetime. |
| `ui/AppRoot.kt` | Two screens, `Home` and `Reader`, held in `rememberSaveable`. |
| `ui/OdiaStrings.kt` | **Every** user-facing string, in Odia, in one place. |
| `ui/OdiaText.kt` | `Int.inOdia()` and `Long.asOdiaClock()`. |
| `ui/home/HomeScreen.kt` | Artwork, title, paath counter card, three actions, the offline note. |
| `ui/reader/ReaderScreen.kt` | The verse list, the player bar, the follow-scroll, the animated highlight. |
| `ui/theme/*` | Palette, typography with tall line heights for Odia, Material 3 theme. |
| `assets/chalisa_odia.json` | The data. See [04 The Odia Text](04-The-Odia-Text) for the schema. |

## Where to change what

| I want to… | Edit |
|---|---|
| change any label or button text | `ui/OdiaStrings.kt` |
| fix a verse or a meaning | `assets/chalisa_odia.json`, then see [04](04-The-Odia-Text) |
| change colours or the dark theme | `ui/theme/Color.kt` and `Theme.kt` |
| change the verse type size or line height | `ui/reader/ReaderScreen.kt` (`20 * fontScale`, `36 * fontScale`) and `ui/theme/Type.kt` |
| make the highlight earlier or later | `SYNC_LEAD_MS` in `ui/ChalisaViewModel.kt` |
| change how fast the player is polled | `TICK_MS` in `data/ChalisaPlayer.kt` |
| swap the recording | replace the asset file and re-time it, see [05](05-Audio-and-Sync) |
| change the icon or hero art | `res/mipmap-*`, `res/drawable-*`, `res/drawable-nodpi/home_hero.webp` |
| change app name or launcher label | `res/values/strings.xml` |
| change versions | `build.gradle.kts` (plugins) and `app/build.gradle.kts` (dependencies) |

## Two rules this project keeps

1. **No English in `res/values/strings.xml` or `OdiaStrings.kt`.** If a string needs to
   exist, it exists in Odia. There is no `values-en/`.
2. **The dataset is the single source of truth.** Verse order, labels, meanings and
   timings all live in the JSON, not in code. Code that needs to know about verses
   reads the model.
