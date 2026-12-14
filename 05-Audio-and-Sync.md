# 05 Audio and Sync

The app plays the Hanuman Chalisa as sung by **Hariharan** and highlights the exact line
being sung. This page is about how those timings were produced, how they are used, and
how to redo them for a different recording.

## The recording

| | |
|---|---|
| File | `app/src/main/assets/audio/hanuman_chalisa_hariharan.mp3` |
| Length | 9:41.75 (581,747 ms) |
| Size | 23.3 MB, VBR MP3, 44.1 kHz stereo |
| MD5 | `4f3628a2ddbab13f3ff262b12f26c34d` |
| Album | Shree Hanuman Chalisa (Hanuman Ashtak), T-Series, 1992 |
| Credits | sung by Hariharan; music Lalit Sen and Chander; presented by Gulshan Kumar |
| Source | [archive.org/details/hanuman-chalisa-hariharan](https://archive.org/details/hanuman-chalisa-hariharan) |

### Rights — read this before you ship

Three separate things:

1. **The words** are by Tulsidas (16th century). Public domain. Anyone may read, print,
   sing or share them.
2. **This recording** belongs to T-Series and the performers. The archive.org item is a
   user upload with no licence attached, which makes it free to *stream from that page*,
   not free to redistribute.
3. **The app's code** is the repository owner's (see [09](09-Roadmap-and-Legal)).

So the mp3 is **not committed**. `scripts/fetch_audio.sh` downloads it locally, and the
default release workflow builds without it. If you want a public APK with the
recording inside, you need permission from T-Series, or a recording you own.

## How sync is modelled

Every verse carries two numbers:

```json
"startMs": 438240,                  // the verse begins at 07:18.24
"lineStartsMs": [438240, 443760]    // line 1 at 07:18.24, line 2 at 07:23.76
```

At runtime, for each tick:

```kotlin
val pos = player.positionMs + SYNC_LEAD_MS          // 140 ms of lead
val verseIndex = verses.indexOfLast { pos >= it.startMs }
val line = if (pos >= verse.lineStartsMs[1]) 1 else 0
```

Three visual effects follow from that pair:

- the active **card** gets a 2 dp primary outline and a tinted container,
- the active **line** turns bold and saffron,
- the list **scrolls** if the active card has left the screen or dropped below the fold.

## Where the timings came from

Two independent sync sheets exist for this exact performance, and they were used
together and cross-checked:

| Range | Verses | Source |
|---|---|---|
| 00:02 – 07:12 | 1 – 34 (dohas 1–2, chaupais 1–32) | LRCLIB record **32793620**, LRC-synced lyrics for this track |
| 07:18 – 09:17 | 35 – 43 (chaupais 33–40, closing doha) | the LRC sheet published for the **09:41.62** file |

Both were then checked against the official T-Series video chapter marks:

| Chapter mark | Line | In this dataset |
|---|---|---|
| 00:24 | बुद्धिहीन तनु जानिके | 24.98 s (doha 2) |
| 00:35 | बल बुद्धि विद्या देहु | 36.50 s |
| 04:44 | दुर्गम काज जगत के जेते | 284.83 s (chaupai 20) |
| 05:05 | सब सुख लहै तुम्हारी सरना | 305.98 s (chaupai 22) |
| 05:32 | भूत पिशाच निकट नहि आवै | 332.52 s (chaupai 24) |
| 05:42 | नासै रोग हरे सब पीरा | 343.09 s (chaupai 25) |
| 05:53 | संकट से हनुमान छुड़ावै | 353.53 s (chaupai 26) |
| 06:19 | और मनोरथ जो कोई लावै | 380.22 s (chaupai 28) |
| 07:17 | तुम्हरे भजन राम को पावै | 438.24 s (chaupai 33) |
| 07:54 | संकट कटै मिटै सब पीरा | 475.24 s (chaupai 36) |
| 09:00 | पवन तनय संकट हरण | 540.97 s (closing doha) |
| 09:16 | राम लखन सीता सहित | 557.24 s (closing doha, line 2) |

The two sheets agree with each other inside their overlap to within 0.5 s, and both
agree with the chapter marks to about a second. The verse-to-verse gaps also come out at
the recitation's own rhythm — about **5.3 s** between the two lines of a verse and about
**10.4 s** at a verse break — which is a good sign that nothing drifted.

## Why the highlight runs ahead

`SYNC_LEAD_MS = 140` in `ChalisaViewModel`.

An LRC timestamp marks where a line *starts*; the sound reaches your ear later:

- the decoder buffer, typically 30–80 ms,
- the output path, 10–40 ms,
- Bluetooth, 100–200 ms on top.

Highlighting slightly early reads as "in time". Highlighting late always reads as
wrong. 140 ms is a compromise that suits the speaker and wired headphones; it is one
constant, so change it:

```kotlin
private const val SYNC_LEAD_MS = 140L   // 200–250 for Bluetooth, 60–90 if it feels early
```

## Smoothness, not just accuracy

Two things make the transition feel good rather than jumpy:

1. **Polling at 60 ms** (`TICK_MS` in `ChalisaPlayer`) instead of the 200 ms of the
   first version. Worst-case lag drops from ~200 ms to ~60 ms.
2. **Animated colour**, not a snap: card container, border and line colour all run
   through `animateColorAsState` with a 320 ms `tween` (`HIGHLIGHT_SPEC` in
   `ReaderScreen`). The bold weight flips instantly — font weight cannot be
   interpolated — but the colour carries the eye.

Keeping the position out of `ChalisaUiState` is the third part: without that, the list
recomposed 16×/s and no amount of animation would have felt smooth. See
[03 Architecture](03-Architecture).

## Re-timing a different recording

If you swap the mp3, the timings must change. Two ways:

### A. Find an existing sync sheet

Search for the track on [lrclib.net](https://lrclib.net) (it has an open API returning
`syncedLyrics` as LRC) or any LRC site. An LRC file looks like:

```
[00:56.90] जय हनुमान ज्ञान गुन सागर
[01:02.16] जय कपीस तिहुँ लोक उजागर
```

Take the timestamp of the **first line of each verse** as `startMs`, and of the **second
line** as `lineStartsMs[1]`. Some sheets split each line into two half-lines — in that
case use the first and the third of the four.

### B. Measure it yourself

If no sheet exists, a workable pipeline is:

1. Decode to mono 16 kHz (`soundfile` handles mp3 via libsndfile 1.1+).
2. Compute a log-magnitude spectrogram, 1024-point FFT, 10 ms hop.
3. Take the spectral flux restricted to the vocal band (250–3500 Hz) to get an onset
   envelope — tabla is broadband, the voice is not.
4. Pick peaks, then keep only those at least ~1.2 s apart.
5. Match the peak count to the verse count: a chalisa has 43 verses and 86 lines. If you
   get 86 onsets, the k-th onset is the k-th line.
6. Sanity-check the gaps: ~5 s within a verse, ~10 s at a verse break. If your gaps are
   random, the detector is picking percussion, not singing.

Write the result into `startMs` and `lineStartsMs` and rebuild. Do not trust a detector
blindly — spot-check ten verses by ear before you ship.

## Known limitations

- **Two timestamps per verse**, not per word. Word-level sync would need a word-aligned
  source or forced alignment.
- **No drift correction.** Absolute comparisons against `currentPosition` are exact for a
  single file; if you concatenate tracks, every later timing shifts.
- **No manual offset control in the UI.** `SYNC_LEAD_MS` is a build-time constant. A
  per-device nudge slider would be the natural next step (see [09](09-Roadmap-and-Legal)).
- **The closing doha is sung as four half-lines** in the recording, but the app treats
  it as one verse with two lines, so the highlight moves twice, not four times.
