# 09 Roadmap and Legal

## Where the app is

Working: Odia-only reader for all 43 verses with meanings, per-line sync against the
Hariharan recording, tap-to-seek, paath counter, font scaling, dark theme, offline
throughout, no permissions.

Not there yet: everything below.

## Roadmap

### Near term

- **A sync nudge in the UI.** A ±0.5 s slider in the player bar, stored in DataStore,
  added to `SYNC_LEAD_MS`. Different headphones and car systems lag differently, and one
  build-time constant cannot suit all of them.
- **Background playback.** A Media3 `MediaSessionService` with a notification and a lock
  screen control, so the chalisa keeps playing with the screen off. Today playback stops
  when the activity is destroyed.
- **Wake lock while playing.** The screen dimming mid-paath is the most obvious missing
  comfort.
- **Remember the position.** Resume where you left off, per recording.

### Medium term

- **Word-level sync.** The closing doha is sung as four half-lines but highlighted as
  two; finer timing would fix that and allow true karaoke highlighting.
- **Aarti and Ashtak.** Both belong next to the chalisa; the dataset already has a shape
  that supports a `kind` field.
- **Favourites and notes.** DataStore is already there; a bookmark per verse is a small
  step.
- **A home-screen widget** with today's verse.

### Long term

- **A second recording** (a female voice, or a slower teaching pace) with its own
  timings, selectable in settings.
- **Text size per screen** rather than one global scale.
- **Translations of the *meanings*** into other languages, keeping the verse text in Odia
  — but that would break the "pure Odia" promise, so it would have to be opt-in and
  clearly separate.

## Known limitations

| Limitation | Why |
|---|---|
| Android 7.0 minimum | Compose 1.13.1 and DataStore 1.3.0 require API 24 |
| No background playback | no foreground service yet |
| No per-device sync offset | `SYNC_LEAD_MS` is a build-time constant |
| Two timings per verse | the sync sheets are line-level, not word-level |
| Recording not in the repo | it is a commercial release (below) |
| No `<monochrome>` icon layer | a tinted photograph makes a poor silhouette |
| Release build is not minified | R8 configuration is the owner's decision |

## Legal

Three different things live in this repository, and they have three different statuses.

### 1. The text — public domain

The Hanuman Chalisa was written by Goswami Tulsidas in the sixteenth century. The words
are in the public domain: anyone may read, print, recite, translate or share them. The
Odia transliteration and the Odia meanings in `chalisa_odia.json` are transcriptions and
translations of that public-domain text.

### 2. The recording — T-Series, not free to redistribute

| | |
|---|---|
| Song | Shree Hanuman Chalisa |
| Album | Shree Hanuman Chalisa (Hanuman Ashtak), 1992 |
| Label | T-Series |
| Singer | Hariharan |
| Music | Lalit Sen, Chander |
| Length | 9:41.75 |

The copy this app uses comes from a user upload on archive.org, which carries **no
licence**. Being free to listen to on that page is not the same as being free to
redistribute.

Consequences, plainly:

- **Sideloading on your own phone** — your call, no one is harmed.
- **Publishing an APK that contains it** (GitHub Releases included) — this is
  distribution of a copyrighted sound recording. It can be taken down, and the account
  can be struck.
- **Publishing on Google Play** — will not pass review, and the rights holder can file a
  complaint.

Because of that, the mp3 is git-ignored, `scripts/fetch_audio.sh` fetches it locally, and
the release workflow builds **without** it unless you explicitly enable `BUNDLE_AUDIO`.

**Your options**, in order of least trouble:

1. Ship the reader-only build. It is a complete app; the player simply does not appear.
2. Get written permission from T-Series for this specific use.
3. Commission or record your own recitation, then re-time it
   ([05 Audio and Sync](05-Audio-and-Sync)).

### 3. The code — no licence granted yet

There is no `LICENSE` file. Under default copyright, that means **all rights reserved**:
people may read the code and open issues, but they have no permission to reuse it.

If you want it to be reusable, pick a licence deliberately — MIT or Apache-2.0 for
permissive, GPL-3.0 if you want derivatives to stay open — and add it as `LICENSE`, then
mention it in the README. Do not add one by accident.

### 4. The artwork

`res/drawable-nodpi/home_hero.webp`, the launcher icons and the source illustration
belong to the app owner. Same status as the code: no reuse granted unless a licence says
otherwise.

## Before you publish to Play — checklist

- [ ] generate your own upload key; never ship `hc-sideload.jks`
- [ ] decide whether the APK contains the recording (and act accordingly)
- [ ] add a `LICENSE` for the code if you want it to be reusable
- [ ] write a privacy policy — trivially easy here, the app collects nothing and has no
      network permission
- [ ] pick a real `applicationId` if `com.hanumanchalisa.odia` is not yours
- [ ] fill the store listing in Odia, with Odia screenshots
- [ ] enable R8 and test the release build properly
- [ ] check the Data safety form: "no data collected" is accurate

## A closing note

The most valuable contribution to this project is not code. It is a careful reading of
the Odia against a printed edition — if you find a line that differs from the Gita Press
recension, open an issue and say which book you compared against.
