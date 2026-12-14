# 03 Architecture

## Shape of the app

```
                 assets/chalisa_odia.json
                            │
                   ChalisaRepository  (reads once, caches)
                            │
        ┌───────────────────┼────────────────────┐
        │                   │                    │
   ChalisaPrefs        ChalisaViewModel     ChalisaPlayer
   (DataStore)         (combine + stateIn)  (MediaPlayer + 60 ms ticker)
        │                   │                    │
        └───────────────────┴────────────────────┘
                            │
              ┌─────────────┴──────────────┐
       StateFlow<ChalisaUiState>     StateFlow<Long> positionMs
              │                            │
      AppRoot → Home / Reader        PlayerBar only
```

Single activity, MVVM, unidirectional data flow: the UI never mutates state, it calls
the view model; the view model never touches the UI, it publishes flows.

## Why there are two flows

This is the most important design decision in the app, and it exists because of a real
bug in the first version.

The reader shows 43 cards. The player's position changes about 16 times a second. If
the position is a field of `ChalisaUiState`, then every tick produces a new state
object, and every tick recomposes the entire list: 43 cards, each with a meaning block,
plus a layout pass. That is what made the highlight arrive late and the scrolling feel
heavy.

So the position lives on its own:

```kotlin
// ChalisaViewModel
val positionMs: StateFlow<Long> = playback.map { it.positionMs }.stateIn(...)
```

- `PlayerBar` collects `positionMs` — it recomposes 16×/s, which is cheap: a slider and
  two text labels.
- `ChalisaUiState` carries only `isPlaying`, `durationMs`, `audioAvailable`,
  `currentVerseId` and `currentLineIndex` — values that change every few *seconds*.
  Because `ChalisaUiState` is a data class and `StateFlow` skips equal values, the list
  recomposes only when the sung line actually changes.

The list of rows is rebuilt on each emission, but `data class` equality is structural
and `List.equals` is element-wise, so the two states compare equal and nothing
downstream runs. That is deliberate: rebuilding the list is cheap, recomposing it is
not.

## The state pipeline

```kotlin
combine(content, loading, error, prefsSnapshot, playback) { … }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), ChalisaUiState())
```

Five sources, one derived state:

| Source | Type | Changes |
|---|---|---|
| `content` | `MutableStateFlow<ChalisaContent?>` | once, after the asset parses |
| `loading` / `error` | `MutableStateFlow` | at load time |
| `prefsSnapshot` | `combine(fontScale, showMeaning, jaapCount)` | when the user acts |
| `playback` | `player.flatMapLatest { it?.state }` | 16×/s, but only three fields reach the UI state |

`flatMapLatest` on the player reference means the flow survives the player being
created *after* the content loads — the player needs the asset path, which is inside
the JSON.

`WhileSubscribed(5_000)` keeps the pipeline alive across a configuration change without
keeping it alive forever when the app is in the background.

## Sync

Two numbers drive everything: `startMs` and `lineStartsMs[2]`, from the dataset.

```kotlin
val activeIndex = indexAt(verses, play.positionMs + SYNC_LEAD_MS)
val activeLine  = lineAt(verse, play.positionMs + SYNC_LEAD_MS)
```

- `indexAt` walks the verses and returns the last one whose `startMs` is at or before
  the position. Walking 43 items per tick is nothing.
- `lineAt` returns 0 or 1 depending on whether the position has passed the second
  line's start.
- `SYNC_LEAD_MS = 140` shifts the comparison forward. The LRC sheets mark where a line
  begins; the sound reaches the speaker later (decoder buffer, output latency, more on
  Bluetooth). Highlighting slightly early reads as "in time".

Nothing is persisted about the position, so there is no drift to correct: every tick is
an absolute comparison against `MediaPlayer.currentPosition`.

## The player

`ChalisaPlayer` wraps `MediaPlayer`:

- **Prepare** — `assets.openFd(path)` and `setDataSource(fd, startOffset, length)`. The
  mp3 is stored uncompressed (`androidResources { noCompress += "mp3" }`) precisely so
  `openFd` works without copying 23 MB into cache.
- **Availability** — `assetPresent()` runs `openFd` in a `runCatching` during
  construction. If the recording is not bundled, `PlaybackState.available` is false and
  the UI hides the player entirely. That is how the app builds and behaves as a pure
  reader.
- **Audio focus** — a `AudioFocusRequest` with `AUDIOFOCUS_GAIN`; transient loss pauses,
  and focus is abandoned on pause and release.
- **Scope** — the player owns its own `CoroutineScope(SupervisorJob() + Main.immediate)`,
  cancelled in `release()`. It is *not* tied to an Activity's lifecycle, so a rotation
  does not stop the ticker.
- **Ticker** — `while (true) { read position; emit; delay(60) }`. 60 ms keeps the
  highlight within a frame or two of the voice without hammering the framework.
- **Completion** — on finish it rewinds to 0, clears `isPlaying` and drops focus.

`ChalisaViewModel.onCleared()` calls `release()`, so the player dies with the screen.

## Preferences

`ChalisaPrefs` wraps one `preferencesDataStore(name = "chalisa")`:

| Key | Type | Default | Used by |
|---|---|---|---|
| `font_scale` | float | 1.0 | verse and meaning type size |
| `show_meaning` | boolean | true | the ଅର୍ଥ block |
| `jaap_count` | int | 0 | the home counter |

Font scale is clamped on write to 0.85–1.9 in steps of 0.15, which is what the ଅ− / ଅ+
buttons walk.

## Navigation

There is no navigation library. Two screens, one enum, saved across process death:

```kotlin
private enum class Screen { Home, Reader }
var screen by rememberSaveable { mutableStateOf(Screen.Home) }
```

`AppRoot` is a `when` over that. Adding a third screen is a three-line change; adding a
back stack is the point where `navigation-compose` starts to earn its place.

## Threading

| Work | Where |
|---|---|
| reading the asset | `Dispatchers.IO` inside the repository |
| parsing | same `withContext` block |
| player ticker | `Dispatchers.Main.immediate` |
| DataStore writes | its own dispatcher, driven from `viewModelScope` |
| everything in the UI | main thread, Compose |

## Error handling

- Asset missing or malformed → `error` in the UI state, home screen shows
  ପାଠ ଖୋଲିପାରିଲା ନାହିଁ with ପୁଣି ଚେଷ୍ଟା କରନ୍ତୁ.
- Recording missing → `available = false`, player hidden, everything else works.
- `MediaPlayer` throwing on prepare → caught, `ready` stays false, play does nothing
  rather than crashing.

## Extension points

- **A new text** (aarti, ashtak): add a second asset and a repository method, or add a
  `kind` field to the verses and filter in `buildRows`.
- **Background playback**: replace the activity-scoped player with a Media3
  `MediaSessionService` and a notification. The state contract does not change.
- **Word-level sync**: extend `lineStartsMs` into a list of `(ms, word)` pairs and
  animate within the line.
