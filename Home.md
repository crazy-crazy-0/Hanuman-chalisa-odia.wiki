<div align="center">

<img src="https://raw.githubusercontent.com/crazy-crazy-0/Hanuman-chalisa-odia/main/app/src/main/res/drawable-nodpi/home_hero.webp" width="360">

# ଶ୍ରୀ ହନୁମାନ ଚାଳିଶା — Wiki

**A Hanuman Chalisa app in pure Odia. Text, meanings, and the Hariharan recording — all offline.**

</div>

---

This wiki is the manual for the app in
[crazy-crazy-0/Hanuman-chalisa-odia](https://github.com/crazy-crazy-0/Hanuman-chalisa-odia).
It covers what the app is made of, how the pieces fit, how the Odia text and the sync
timings were produced, and what to do when a build or an install misbehaves.

## Quick facts

| | |
|---|---|
| **Language of the UI** | Odia only — every string, every numeral |
| **Package** | `com.hanumanchalisa.odia` |
| **Version** | 1.2.0 (versionCode 4) |
| **Min / target / compile SDK** | 24 / 36 / 37 (minor 2) |
| **Stack** | Kotlin 2.5.0, Compose BOM 2026.12.00, AGP 9.5.3, Gradle 9.9.4 |
| **Architecture** | Single activity, MVVM, unidirectional data flow |
| **Permissions** | none |
| **Network** | none — the APK declares no INTERNET permission |
| **Content** | 43 verses: 2 dohas, 40 chaupais, closing doha, plus ଜୟଘୋଷ |
| **Audio** | optional; Hariharan, 9:41.75, per-line sync |

## Pages

| Page | What it is for |
|---|---|
| [01 Getting Started](01-Getting-Started) | clone it, build it, run it |
| [02 Project Structure](02-Project-Structure) | every file, and where to change what |
| [03 Architecture](03-Architecture) | the state flow, the player, and why the position is kept apart |
| [04 The Odia Text](04-The-Odia-Text) | sources, orthography, the dataset schema |
| [05 Audio and Sync](05-Audio-and-Sync) | how the timings were made, and how to redo them |
| [06 Design System](06-Design-System) | palette, type scale, numerals, motion |
| [07 Build and Release](07-Build-and-Release) | signing, versioning, the release workflow |
| [08 Troubleshooting](08-Troubleshooting) | "app not installed" and friends |
| [09 Roadmap and Legal](09-Roadmap-and-Legal) | what is next, and what the licence covers |

## The one-paragraph tour

`MainActivity` hosts a single Compose tree. `ChalisaViewModel` reads one bundled JSON
asset through `ChalisaRepository`, merges it with three DataStore preferences and the
state of `ChalisaPlayer`, and exposes two flows: a `ChalisaUiState` for the screens and
a high-frequency `positionMs` that only the player bar collects. `AppRoot` switches
between the home screen and the reader. The reader draws 43 verse cards, outlines the
one being sung, animates the current line to saffron, and scrolls to keep it on screen.

## Conventions used in this wiki

- **Verse** means one card in the reader: a doha or a chaupai, two sung lines each.
- **Line** means one of the two halves of a verse, separated in the text by a danda (।).
- **Timing** means `startMs` (where the verse begins) and `lineStartsMs` (where each of
  its two lines begins), both in milliseconds from the start of the recording.
