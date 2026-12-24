# Notes for AI coding agents (and humans picking this up)

Handoff file: everything needed to continue work on Lighter without the
original session. Read this first, then `docs/ARCHITECTURE.md` and `CONTRIBUTING.md`.

## State (2026-11)

- Latest release: **v2.1.0** (versionCode 6), published from `main` (#26–#33 done).
- The app was called **Habit Tracker** up to v2.1.0; the owner renamed it to **Lighter** on 2026-12-24
  (app name, APK names, themes, GitHub repo). The application id / package `io.github.mendyar.habittracker`,
  the intent actions and the key alias `habittracker` keep the old name on purpose: changing them would
  break updates over existing installs, or their home-screen icons and widgets.
- `main` is the default branch. Work on a feature branch and open a PR to `main`.
- Open work: none planned beyond Dependabot (see *Roadmap* below); new ideas go in GitHub issues.
- The app creates **widgets only** (#32); never re-add icon pinning without asking the owner.
- The owner (MendyAr) writes in Hebrew or English; keep the code, commits, issues and docs in English.

## Build, test, release

```sh
./gradlew :core:test :app:testDebugUnitTest   # JVM + Robolectric tests (fast)
./gradlew :app:lintDebug :app:assembleDebug
./gradlew :app:connectedDebugAndroidTest      # needs a device/emulator; see below
```

- JDK 17, Android SDK 35, AGP 8.7.3, Kotlin 2.1.0, Gradle 8.11.1 wrapper.
- Instrumented tests in CI: `.github/scripts/device-tests.sh` installs both APKs, runs
  `adb shell appwidget grantbind --package io.github.mendyar.habittracker` (needed by
  `WidgetDeviceTest`), then `am instrument`, and pulls screenshots. To run locally, do the same.
- CI (`.github/workflows/ci.yml`): build/unit/lint plus emulators API 21, 29, 35. The API 35 job
  prints screenshots base64 between `=====SHOT name` / `=====END` markers in its log.
- **Release**: see CONTRIBUTING.md, *Releasing*: also review the tutorial and What's new and add the
  version code to `Onboarding.REVIEWED_VERSIONS` (OnboardingTest fails otherwise). Bump
  `VERSION_NAME`/`VERSION_CODE` in `gradle.properties`, add a CHANGELOG section,
  then merge to `main`. When CI is green on `main`, `release.yml` publishes `v<VERSION_NAME>` with the
  signed APK and its sha256, taking the notes from CHANGELOG. Nothing to do by hand.
- Signing: the public sideload key `keystore/sideload.jks` (password and alias `habittracker`) is
  committed on purpose so anyone can build update-compatible APKs; override it with `SIGNING_*`
  env vars or secrets. Never change it: users couldn't update over their install.

## Architecture in one breath

- `core/`: pure Kotlin (no Android). `PeriodMath`, `StatsEngine`, `DayProfile` (time-of-day curve).
- `app/`: Android **framework only, no AndroidX at runtime** (keep it that way), minSdk 21.
  - `log/LogActivity`: transparent, animation-free; **it is the launcher (MAIN/LAUNCHER) entry**, which
    opens the app (never logs). Widget taps (`HabitWidgetProvider.tapIntent`), the in-app + and
    icons pinned by older versions log there: confirmation, `data/Sessions` tap rules, then for count
    habits the trigger suggestion (`TriggerPickerView`). A tap on the widget's spot (intent
    `sourceBounds`) during the confirmation counts as another tap.
  - `widget/HabitWidgetProvider`: one widget per habit, a translucent neutral panel (system colours on
    Android 12+) with the habit's coloured disc; no `reconfigurable`. Nested `Medium`/`Large`/`ExtraLarge` are the
    same widget at 2×2–4×4 default sizes (hidden from the picker, enabled on API 28+ via
    `@bool/sized_widgets`) used when adding a widget from the editor.
  - `data/`: SQLite v3 (`habits`, `entries` with `duration` and `trigger_tag`, AUTOINCREMENT ids) +
    `Settings` (SharedPreferences: period, stats config, triggers list, suggest switch…).
  - `stats/`: `StatKind`/`StatGroup`/`StatsCard` (defaults = the research report), `StatValues`,
    `StatsCustomizeDialog` (the only place to change the period), charts. See docs/STATISTICS.md.
  - `ui/Async`: one serial I/O thread. All DB work and **all widget bind/update calls** run on it.

## Gotchas learned the hard way

- **Never rename the launcher component** (`.log.LogActivity`) or widget provider classes: launchers
  drop the user's home-screen icon or widgets on update. For #16, keep the name (alias or router).
- Never rename built-in icon keys (stored in DBs). New icons: `tools/import_icons.py`, which
  normalises vector path data (Android 5 crashes on paths like `7.5.5`).
- Widget binding must go through the Async I/O thread (`bind`/`updateAll`), or a view computed
  before a binding can be published after it (flaky on Android 5).
- Robolectric: call `Async.awaitIdle()` in setUp/tearDown, and use `awaitCondition {}` (in
  `app/src/test/.../TestSupport.kt`) to wait for background work. Robolectric never calls
  `onEnterAnimationComplete`, so tests call it.
- `UiDevice.launcherPackageName` can return `com.android.settings` (FallbackHome). Resolve the home
  app with `cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME`.
- Android 5 emulator: no external storage (screenshots fall back to `filesDir` + `run-as`), and host
  views can't fire click PendingIntents, so tests send the broadcast directly.
- Android can't remove pinned shortcuts or widgets programmatically. Deleted habits show greyed
  icons and "Habit Deleted" widgets until the user removes them.
- Launchers silently ignore pinning an already pinned shortcut. `Shortcuts.isPinned` checks first.

## Roadmap (owner's backlog, open issues)

Proposed grouping; confirm with the owner before starting:

- **1.3 (done):** #14 own-image option · #15 plain wallpaper in screenshot tests · #19 duplicate-log
  question (dialog; widgets need a second tap) · #20 Week/Month/Year position profiles
  (`core/PositionProfile`) · #22 livelier confirmation (with a still mode when animations are off).
- **2.0 (done):** #16 app icon opens the app (LogActivity routes; logging only from habit icons and
  widgets) · #13 tutorial + What's new (`onboarding/`, add a version to `WHATS_NEW_VERSIONS` and
  items to `whats_new_items` when a release has user-visible changes) · #17 duration trackers (DB v2,
  `data/Sessions`, stopwatch badge, live widget timer) · #18/#23 `stats/StatKind` catalogue,
  `StatsConfig` per habit, `StatsCustomizeDialog`, `docs/STATISTICS.md`.
- Trigger tags (#28): planned again by the owner and done in 2.1 (picker after logging, DB v3).
- **2.1 (done):** #26 period only in Customize, period-aware help, chart help from titles, grouped
  stats · #27 research-report defaults (`Habit tracking metrics` artifact) · #28 triggers · #29 widget
  taps open LogActivity (no more queued taps) · #30 widget design · #31 Starting/Already Started/Ended/
  Already Ended (3 s) · #32 widgets only · #33 tutorial and What's new reviewed per release.
- Dependabot PRs: #6–#9 are stale (built on v1.0) and #21 (AGP 9.5) is a major jump. Don't merge
  them blindly; re-test each on current `main` (e.g. one combined PR), and close #4-style no-ops.

## Working agreements with the owner

- When asked to "add an issue", only file or update the GitHub issue; don't change code.
- Every change ships with tests and docs (README, CHANGELOG, ARCHITECTURE as relevant).
- **Merge to `main` yourself** once the work is done and CI is green on the PR's head (the owner's
  standing permission since 2026-11-06). Merging triggers a release when `VERSION_NAME` is new, so
  bump the version (see *Releasing*) only when a release is intended. Close the issues it resolves.
- Keep the UI minimalist, Title Case headings, and the app working from Android 5 to 15.
