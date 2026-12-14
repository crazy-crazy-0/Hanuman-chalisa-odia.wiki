# 06 Design System

The look is one idea: warm cream paper, deep saffron ink, gold accents — the colours of
the artwork the app is built around. Everything is Material 3 with a hand-set palette;
no dynamic colour, so the app looks the same on every phone.

## Colour

`ui/theme/Color.kt` holds the raw values; `Theme.kt` maps them into Material 3 roles.

### Light

| Token | Hex | Where it shows |
|---|---|---|
| `SaffronDeep` (primary) | `#9C3D0E` | buttons, active line, labels, outline of the sung verse |
| `SaffronInk` (onPrimaryContainer) | `#3A1300` | text on saffron containers |
| `SaffronSoft` (primaryContainer) | `#FFE0B8` | active card tint, jayghosh card |
| `GoldDeep` (secondary) | `#7A5A00` | secondary accents |
| `CreamPaper` (background/surface) | `#FFF8EF` | the whole reading surface |
| `CreamSurface` (surfaceVariant) | `#F6E8D5` | idle verse cards, player bar |
| `InkBrown` (onBackground/onSurface) | `#2A1A0E` | verse text |
| `InkMuted` (onSurfaceVariant) | `#54402C` | meanings, captions |
| `OutlineWarm` | `#BFA58B` | dividers |

### Dark

| Token | Hex |
|---|---|
| `SaffronLight` (primary) | `#FFB77C` |
| `SaffronContainerDark` | `#7A3200` |
| `OnSaffronContainerDark` | `#FFDCC2` |
| `NightPaper` (background) | `#1A120B` |
| `NightSurface` (surfaceVariant) | `#2A1E14` |
| `NightInk` (onBackground) | `#F0DFCF` |
| `NightMuted` (onSurfaceVariant) | `#D8C2AC` |
| `NightOutline` | `#6B5540` |

The dark theme follows the system (`isSystemInDarkTheme()`); there is no in-app switch,
because the reader is either used in daylight or in the dark and the phone already knows
which.

### Launcher icon background

`#68341D` — sampled from the artwork's arch and darkened slightly, so the medallion sits
on its own terracotta rather than on white.

## Typography

`ui/theme/Type.kt`. Odia glyphs carry matras above and below the baseline, so line
heights here are deliberately taller than Material's defaults — at default line height,
Odia looks cramped and clipped.

| Style | Size | Line height |
|---|---|---|
| `headlineLarge` | 34 sp, bold | 48 sp |
| `titleLarge` | 22 sp, semibold | 34 sp |
| `titleMedium` | 18 sp, semibold | 28 sp |
| `bodyLarge` | 20 sp | 34 sp |
| `bodyMedium` | 16 sp | 28 sp |
| `labelLarge` | 16 sp | 24 sp |
| `labelMedium` | 14 sp | 22 sp |

`letterSpacing` is set to 0 everywhere: the default tracking breaks Odia conjuncts.

The **verse text** is not a theme style — it is set inline so it can scale:

```kotlin
fontSize   = (20 * fontScale).sp
lineHeight = (36 * fontScale).sp
```

and the meaning at `16 * fontScale` / `28 * fontScale`. `fontScale` comes from
DataStore, clamped to **0.85 – 1.9** in steps of **0.15** by the ଅ− / ଅ+ buttons in the
reader's top bar.

There is no bundled typeface. Android ships **Noto Sans Oriya**, which is correct for
Odia; bundling a font would add megabytes for no gain and risk missing glyphs.

## Numerals

`ui/OdiaText.kt`:

```kotlin
fun Int.inOdia(): String          // 12  -> ୧୨
fun Long.asOdiaClock(): String    // 581747 -> ୦୯:୪୧
```

Used for: verse labels (ଚୌପାଈ ୨୩), the verse count in the toolbar (୪୩ ପଦ), the paath
counter, and both ends of the player clock. If you add a number to the UI, it goes
through these — a Latin digit anywhere would be a visible bug.

## Shape and spacing

| Element | Value |
|---|---|
| Verse card radius | 20 dp |
| Home action buttons | 18 dp, 58 dp tall |
| Hero image | 28 dp, 230 dp tall |
| Paath counter card | 22 dp |
| Screen padding | 20–24 dp |
| Gap between verse cards | 14 dp |
| Player bar elevation | 3 dp tonal |

## Motion

| Motion | Spec |
|---|---|
| Card background / border / line colour | `tween(320)` — `HIGHLIGHT_SPEC` |
| Scroll to the sung verse | `animateScrollToItem`, only when off-screen or below the fold |
| Jump-to-top FAB | `AnimatedVisibility`, hidden while playing |
| Meaning block | shown/hidden instantly (layout jump would be worse than a fade) |

The 320 ms colour transition is what makes the per-line highlight feel like a movement
rather than a flicker. Shorter feels abrupt, longer lags the voice.

## Artwork

| Asset | Use |
|---|---|
| `res/drawable-nodpi/home_hero.webp` | the medallion at the top of the home screen, 900×725, ~150 KB |
| `res/drawable-*/ic_launcher_foreground.png` | adaptive icon foreground: the medallion at 72 % of the 108 dp canvas, on transparent |
| `res/mipmap-*/ic_launcher.png`, `ic_launcher_round.png` | legacy icons for API 24–25 |
| `res/mipmap-anydpi-v26/ic_launcher.xml` | adaptive icon: colour background + the foreground |

The source artwork includes a banner reading ହନୁମାନ ଚାଳିଶା with an English subtitle
underneath. Both uses crop the banner out, so the app contains no Latin script.

There is no `<monochrome>` layer: a tinted photograph makes a poor silhouette, so the
themed-icon path is deliberately absent.

## Accessibility notes

- Every interactive element is a real Material 3 button or a clickable card with a
  label; the arrow buttons (←, ↑) are the only glyph-only controls.
- Contrast: `#2A1A0E` on `#FFF8EF` is ~15:1; `#9C3D0E` on `#FFE0B8` is ~5.3:1, above
  AA for large text and for the bold sung line.
- Font scaling goes to 1.9×, which is roughly Android's 200 % setting, and the cards are
  laid out in a `LazyColumn` so they reflow rather than clip.
- Content descriptions are null on the decorative hero image on purpose.
