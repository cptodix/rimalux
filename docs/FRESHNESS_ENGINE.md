# Rimalux Controlled Freshness Engine & Sleep Pacing Guide

This document explains how Rimalux guarantees sustained visual variety across preview browsing and background auto-change rotations—preventing Birthday-Paradox repeats, same-category runs, adjacent hue clustering, and overnight pattern exhaustion on fast intervals.

Related docs:
- [`ARCHITECTURE_AND_PORTING.md`](ARCHITECTURE_AND_PORTING.md) — Core engine architecture & cross-platform porting spec
- [`PATTERNS_DIRECTORY.md`](PATTERNS_DIRECTORY.md) — Complete directory of all 80 procedural mathematical patterns
- [`../AGENTS.md`](../AGENTS.md) — Non-negotiable portability, concurrency, and DataStore invariants

---

## 1. Why Pure Randomness Feels Repetitive

In a pure-random generator (`rng.nextInt(80)`), the **Birthday Paradox** means you have a >50% chance of seeing a pattern repeat within just **11 generations** across 80 patterns, and >50% chance of repeating within **9 generations** across 56 palettes. Worse, pure randomness frequently produces:
- Back-to-back patterns from the same visual family (e.g., three Concentric Rings in a row),
- Consecutive palettes sitting in the same color pocket (e.g., two cyan-blue palettes back-to-back),
- Overnight exhaustion when a user configures a fast **15-minute** auto-change interval (`~32` unseen rotations during an 8-hour sleep).

Rimalux solves all four problems in `ControlledFreshnessEngine` (`engine/ControlledFreshnessEngine.kt`, 100% pure Kotlin) paired with shared DataStore state (`WallpaperPreferencesRepository`) and `PowerManager`-based sleep pacing (`WallpaperScheduler`).

---

## 2. Core Data Structure: `FreshnessLedger`

All anti-repetition state lives in a single immutable, JSON-serializable data class in `engine/ControlledFreshnessEngine.kt`:

```kotlin
data class FreshnessLedger(
    val seenPatternIds: List<String> = emptyList(),
    val recentPatternIds: List<String> = emptyList(),    // Rolling tail: MAX_RECENT_PATTERNS = 18
    val recentCategoryIds: List<String> = emptyList(),   // Rolling tail: MAX_RECENT_CATEGORIES = 3
    val seenPaletteIds: List<String> = emptyList(),
    val recentPaletteIds: List<String> = emptyList(),    // Rolling tail: MAX_RECENT_PALETTES = 12
    val recentHarmonyTypes: List<Int> = emptyList(),     // Rolling tail: MAX_RECENT_HARMONIES = 7
    val recentHueSectors: List<Int> = emptyList(),       // Rolling tail: MAX_RECENT_HUE_SECTORS = 4
    val lastIntricacy: Float = -1f
)
```

Because `FreshnessLedger` uses only Kotlin primitives/lists and lives inside `engine/`, it compiles cleanly on bare JVM and ports 1:1 to Swift, TypeScript, or Kotlin Multiplatform `commonMain`.

---

## 3. Selection Pipeline (`ControlledFreshnessEngine`)

Every call to `ControlledFreshnessEngine.synthesizeControlled(...)` advances the ledger in four stages:

### 3.1 Pattern Shuffle-Bag + Boundary Cooldown + Category Spacing (`pickNextPattern`)
1. **Active Pool**: Uses all 80 `ArtPattern.entries` when `patternsRandomized == true` (or `selectedPatterns` is empty), otherwise uses the user's `selectedPatterns`.
2. **Shuffle-Bag Sweep**: Filters `basePool` to patterns not yet in `seenPatternIds` (scoped to `basePool`) and not equal to `excludePattern`.
   - With all 80 patterns enabled, **all 80 unique patterns are guaranteed to appear once before any pattern repeats**.
3. **Cross-Cycle Boundary Cooldown**: When the shuffle-bag empties (`candidates.isEmpty()`), `seenPatternIds` resets for a new sweep, **but** the engine blocks the most recently used patterns:
   $$\text{cooldownSize} = \min\Big(\text{poolSize} - 1,\ \min\big(18,\ \max(1, \lfloor \text{poolSize} / 3 \rfloor)\big)\Big)$$
   For an 80-pattern pool, the last **18** patterns from `recentPatternIds` cannot reappear immediately at the start of the new cycle—eliminating end-of-bag / start-of-bag boundary collisions.
4. **Category Cool-Down**: Among eligible candidates, `pickNextPattern` applies a two-tier soft filter over `recentCategoryIds`:
   - First preference: patterns whose `category.id` is **not** in the last **2** categories (`recentCategoryIds.takeLast(2)`).
   - Fallback: patterns whose `category.id` differs from the immediate previous category (`last()`).
   - Final fallback: all remaining candidates (when the user restricts selection to a single category).

### 3.2 Color Anti-Repetition (`pickNextColors`)

#### Mode A: Randomized HSV Harmonies (`PaletteMode.RANDOMIZED`)
`RandomPaletteGenerator` (`engine/ColorHarmonyEngine.kt`) expands procedural color generation to **`HARMONY_COUNT = 10`** recipes (`0..9`):
- `0`: Smooth analogous sweep (`+24°` steps)
- `1`: Split-complementary (`0°, 24°, 152°, 206°, 336°, 180°`)
- `2`: Triadic chord (`120°` triads with `+20°` secondary shifts)
- `3`: Tetradic rectangle (`0°, 62°, 180°, 242°, 30°, 210°`)
- `4`: Golden-angle hue spiral (`+137.508°` steps)
- `5`: Rotated warm-cool editorial duotone (pivots cleanly around `baseHue` and `baseHue + 166°`)
- `6`: Luminous mineral / pastel silk (`+44°` steps, moderated saturation `0.24..0.54`, high value `0.88..1.0`)
- `7`: Analogous sweep + crisp complement pop (`+180°` final swatch)
- `8`: Tonal monochromatic + airy ivory/pearl highlight (`0.08..0.20` highlight, `0.28..0.86` tonal body)
- `9`: Nocturnal jewel & champagne accent (`42°` warm champagne-gold accent paired with rich jewel hues)

Before synthesizing swatches via `RandomPaletteGenerator.generateControlled(seed, harmonyType, baseHueDeg)`:
1. **Harmony Recipe Spacing**: Picks uniformly from recipes (`0..9`) not present in `recentHarmonyTypes` (rolling window of **7** recipes) and not equal to the immediate previous recipe.
2. **12-Sector Hue Wheel Spacing**: Divides `[0°, 360°)` into `HUE_SECTOR_COUNT = 12` sectors of `30°` each:
   - Blocks the last **4** sectors in `recentHueSectors`, **and**
   - Requires circular sector distance $\ge 2$ (`>= 60°` jump from the immediately preceding sector).
   - Samples `baseHueDeg` uniformly inside the chosen `30°` sector.

#### Mode B: Curated & Custom Palette List (`PaletteMode.PALETTE_LIST`)
1. Filters `availablePalettes` by `selectedPaletteIds` (with fallback to all `availablePalettes` or the 56 `StarterPalettes.defaults`).
2. **Shuffle-Bag Sweep + Boundary Cooldown**: Tracks seen palette IDs in `seenPaletteIds`; on sweep exhaustion, protects the last:
   $$\text{cooldownSize} = \min\Big(\text{activeSize} - 1,\ \min\big(12,\ \max(1, \lfloor \text{activeSize} / 3 \rfloor)\big)\Big)$$
   entries in `recentPaletteIds`.
3. **Dominant Hue-Region Separation**: Computes `computeDominantHueDeg(colors)` (weighting primary swatch index `0` at `1.25x` and ignoring achromatic swatches with `delta < 0.06` or `saturation < 0.14`). Prefers palettes whose dominant hue is at least **`42°` away** from the last hue sector's center (`hueDistanceDeg >= 42f`), or neutral/achromatic monochrome palettes (`domHue == null`), preventing consecutive blue-on-blue or gold-on-gold rolls.

### 3.3 Intricacy & Dual-Screen Separation
- **Intricacy Spacing (`sampleControlledIntricacy`)**: Samples within `[0.40f, 0.60f]` and retries up to 4 times until `|intricacy - lastIntricacy| >= 0.04f` so density subtly breathes between wallpapers.
- **Home + Lock Separate (`synthesizeControlledPair`)**: Used for `WallpaperTarget.BOTH_SEPARATE`. Synthesizes Home (`primary`) first, then passes `first.updatedLedger`, `excludePattern = first.wallpaper.pattern`, and `excludeColors = first.wallpaper.paletteColors` into Lock (`secondary`) so both screens always display distinct artwork and advance the shared ledger together.
- **Manual Picks (`recordManualSelection`)**: Explicitly selected patterns/palettes or settings-refresh adjustments update `workingLedger` so subsequent random picks respect what the user just applied or viewed.

---

## 4. Shared Sync Between Preview & Background Auto-Change

Rimalux stores `FreshnessLedger` in Preferences DataStore (`Keys.FRESHNESS_LEDGER_JSON`) so **interactive Studio previews and background Auto-Change share the exact same shuffle-bag history**.

```text
  ┌─────────────────────────────────────────────────────────────────────┐
  │                 DataStore (FRESHNESS_LEDGER_JSON)                   │
  └───────────────▲─────────────────────────────────────▲───────────────┘
                  │                                     │
     Promote on   │                                     │ Read snapshot +
     active view  │                                     │ atomic write on tick
  ┌───────────────┴───────────────┐     ┌───────────────┴───────────────┐
  │    RimaluxViewModel (UI)      │     │ WallpaperScheduler (Worker /  │
  │                               │     │ AlarmReceiver)                │
  │ • workingLedger (active)      │     │ • Reads snapshot.freshnessLedger
  │ • stagedLedgersBySeed[seed]   │     │ • Calls synthesizeControlled() │
  │   for aheadQueue (up to 3)    │     │   or synthesizeControlledPair()
  │ • Rebuilds aheadQueue if      │     │ • Persists updatedLedger +    │
  │   lastAutoExecMillis advances │     │   asleepCycleCounter          │
  └───────────────────────────────┘     └───────────────────────────────┘
```

### Why `aheadQueue` Uses Staged Ledgers (`stagedLedgersBySeed`)
`RimaluxViewModel` pre-renders up to `PREFETCH_AHEAD_TARGET = 3` upcoming wallpapers in RAM so horizontal swiping is instantaneous:
- Each buffered item is chained sequentially from `cursorLedger` so buffered items never duplicate each other.
- However, buffered ledgers are kept strictly in `stagedLedgersBySeed[seed]` and are **not** written to DataStore until the user actually swipes left onto that wallpaper (`persistActiveDeck`).
- If you close the app without swiping through all 3 buffered cards, those unseen patterns are **never burned** in the persistent ledger.
- Whenever a background auto-change tick completes (`stored.lastAutoExecMillis > lastObservedAutoExecMillis`), `RimaluxViewModel` syncs `workingLedger = stored.freshnessLedger`, discards stale `aheadQueue` entries, and pre-warms fresh ahead cards starting from the new post-tick ledger.

---

## 5. Overnight / Screen-Off Sleep Pacing (`WallpaperScheduler`)

When a user enables a fast interval (such as **15 minutes**), leaving the phone idle overnight for 8 hours would normally trigger `~32` unseen wallpaper replacements. `WallpaperScheduler.executeAutoRotationCycle` prevents this using **zero-permission** `PowerManager` state (`isInteractive` and `isDeviceIdleMode`) plus `Keys.ASLEEP_CYCLE_COUNTER` in DataStore:

1. **First Rotation While Screen Is Off (`asleepCycleCounter == 0`)**:
   - Executes normally and sets `asleepCycleCounter = 1`.
   - Result: when you set your phone down and pick it back up after one interval, a fresh wallpaper is already waiting on your Lock Screen.
2. **Subsequent Consecutive Ticks While Asleep (`!isInteractive && asleepCycleCounter in 1..maxAsleepSkips`)**:
   - Re-arms the next timer (`scheduleNext`), increments `asleepCycleCounter` atomically via `recordAsleepSkipAtomically`, **skips wallpaper generation/rendering/Ledger mutation**, and returns `WallpaperApplyResult.Success(..., skippedWhileAsleep = true)`.
   - Zero patterns, palettes, or battery render cycles are consumed while the screen stays dark.
3. **Adaptive Skip Limits (`computeMaxConsecutiveAsleepSkips`)**:

| Interval (`intervalMinutes`) | Screen-Off Awake / Light Idle (`maxAsleepSkips`) | Deep Doze (`isDeviceIdleMode == true`) | Effective Overnight Cadence |
| :--- | :---: | :---: | :--- |
| `<= 30 min` (e.g., `15m`) | `3` skips | `7` skips | Rotates every `~4` ticks (`~1h`), slowing to every `~8` ticks (`~2h`) in deep Doze |
| `31..90 min` (e.g., `60m`) | `1` skip | `2` skips | Rotates every `~2` ticks (`~2h`), slowing to every `~3` ticks (`~3h`) in deep Doze |
| `> 90 min` | `0` skips | `0` skips | Every scheduled tick executes normally |

4. **Immediate Wake Reset**:
   - Whenever the user wakes the device (`isInteractive == true`):
     - On the next scheduled tick, the skip gate does not match, rotation executes immediately, and `asleepCycleCounter` resets to `0`.
     - Opening or resuming the Rimalux UI (`init`, `ensureAutoScheduleIfEnabled`, `onAppResumed`) also resets `asleepCycleCounter` to `0` immediately via `repository.resetAsleepCycleCounter()`.

---

## 6. Stock Palette Refresh & Upgrade Safety

Rimalux ships **56** curated `#000000`-free stock palettes (`StarterPalettes.defaults` in `engine/WallpaperCoreModels.kt`). When an existing user installs an app update, `WallpaperPreferencesRepository.resolveUserPalettes(prefs)` performs an upgrade-safe reconciliation:
- **Stock palettes (`id in StarterPalettes.defaults`)**: Replaced in-place with the latest refined swatches (`starterById[existing.id]`).
- **New stock palettes**: Appended automatically unless previously deleted by the user.
- **Custom user palettes**: Preserved untouched (`starterById[existing.id] == null -> existing`).
- **Deleted palettes (`Keys.DELETED_PALETTE_IDS`)**: Never resurrected on app update.
- **`Keys.SELECTED_PALETTE_IDS`**: Preserved cleanly across updates.
