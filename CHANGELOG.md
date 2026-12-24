# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed
- **Habit Tracker is now called Lighter**: the app name, the APK file names
  (`Lighter-vX.Y.Z.apk`) and the GitHub repository. The application id stays
  `io.github.mendyar.habittracker`, so it updates over an installed Habit Tracker and
  keeps your data.

## [2.1.0] - 2026-11-06

### Changed
- **Habits go on the home screen as widgets only**: *Add Icon to Home Screen* is
  gone, and after creating a habit the app offers its widget instead. Icons added by
  earlier versions keep working (#32).
- Widgets no longer offer *Reconfigure* in the launcher's long-press menu (#32).
- **A widget tap shows the full confirmation in the middle of the screen**, like a
  habit icon, including *Log Again?* (#29).
- **Duration habits** (e.g. Box Breathing): *Starting*, then *Ended* with the time
  large below it. A tap within 3 seconds of the start shows *Already Started*, and
  within 3 seconds of the end *Already Ended* with the same time; nothing changes
  (#31).
- While the confirmation shows, tapping the widget again counts as another tap.

- **Statistics follow the research report by default** (#27): the statistics card
  shows median, trimmed mean, mean, mean without flagged days, IQR and standard
  deviation; new cards show entries per day with flagged days and median/mean lines,
  the share of entries by hour (busiest three darker), the first entry of the day
  (median, Q1, Q3) and the median per weekday with its middle half. Duration habits
  show median, mean, IQR and the share under a target (5 minutes by default) and a
  **Time per Session** chart with the median of the last 7. Former defaults (range,
  time since last, vs previous 7, the time-of-day curve…) stay available in
  *Customize*; customised setups are kept.
- **The statistics card is grouped** (Typical, Spread…) with a short note under each
  value (#26).
- **The period is chosen in Customize**; the Day/Week/Month/Year tabs are gone, and
  explanations name the chosen period instead of saying "(or week…)" (#26).
- Charts are explained only from their titles; touching a chart only selects (#26).
- **What set it off?** After logging a count habit, a card suggests tagging the
  entry with a trigger (presets from the research, or type your own). It's only a
  suggestion: skipping or ignoring it leaves the entry untagged. Each habit's
  triggers can be edited or turned off in its settings; the statistics show the share
  of each trigger, and entries can be tagged later from the Entries list (#28).
- The **+** next to a habit in the app logs through the same confirmation (and
  trigger suggestion) as its widget.
- **How to Use** describes widgets, triggers and the new tap rules, and What's new
  lists this release's changes. A test now fails if a release forgets to review them
  (#33).

- **A calmer widget that blends with your home screen**: a translucent panel in your
  wallpaper's colours (Android 12+; light or dark grey before that, dark in the dark
  theme) with the launcher's corner radius, and the habit's colour only on its icon
  (#30).

### Fixed
- Quick taps on a widget were sometimes registered seconds late (#29).
- A running session's timer now replaces the widget's name, so it also shows on a
  1 × 1 widget (#29).

## [2.0.0] - 2026-11-04

### Changed
- **The Habit Tracker app icon opens the app instead of logging**: the habit list,
  or the statistics of your only habit. Logging is done by each habit's own icon or
  widget (or **+** in the app), so opening the app, including from the installer's
  *Open* button after an update, never logs anything (#16).
- The long-press menu of the app icon offers *New Habit* instead of *All Habits*.

### Added
- **Statistics that one unusual day can't distort**: the statistics card now leads
  with the typical day (median), a trimmed average, the middle half of your days and
  the range, plus the usual time of the first entry of the day, the time since the
  last one, and the change against the previous 7 days. The history chart shows a
  7-day median trend line and marks unusually high days (#23).
- **Tap any statistic or card title** for a short explanation, and see
  [docs/STATISTICS.md](docs/STATISTICS.md) for how each one is calculated (#23).
- **Customize** what each habit's statistics show: which statistics (average,
  standard deviation, variance, total, days with none, days within a target, usual
  gap, usual last entry… are options), which cards, a target, and when the day
  starts. Also available when creating a habit; *Reset to Default* is one tap (#18).

- **Duration trackers** (e.g. Box Breathing): choose *Duration* when adding a habit.
  Tap its icon or widget to start (a stopwatch animation), tap again to finish (a
  check with the time it took). A stopwatch badge marks its icon and widget, the
  widget counts up live while a session runs, a forgotten session asks to be
  finished or discarded, and its statistics describe the session lengths with a
  *Durations* chart from shortest to longest (#17).
- A built-in **Box breathing** icon.
- A short **tutorial** the first time the app is opened (adding habits, logging from
  icons and widgets, duration trackers, statistics, editing), and a **What's new**
  page once after updates. Both can be skipped, never log anything, and the tutorial
  can be replayed from *How to Use* in the habit list (#13).

### Removed
- The *App Icon Logs This Habit* switch, the one-time "long-press for statistics"
  hint, and the separate *Habit Stats* launcher icon on Android 7.0 and older.
- The habit created automatically on first install: a new install starts empty.

## [1.3.0] - 2026-11-01

### Added
- Logging a habit again within a minute of its last entry asks first ("Log Again?"),
  since it is usually a double tap. A widget asks for a second tap instead. Adding an
  entry by hand in a minute that already has one asks too. *Don't Ask Again* turns
  this off for that habit (#19).
- The Week, Month and Year tabs now change the Time of Day card too: it becomes
  *Day of Week*, *Day of Month* or *Month of Year*, with bars for the share of each
  weekday, day of the month or month on which the habit was logged (#20).

### Changed
- Home-screen screenshots in the README use a plain background (#15).
- A clearer, livelier confirmation when logging: a larger disc, two ripples and a
  burst of dots in the habit's colour, a light dim behind it so it stands out on any
  wallpaper, the habit's name with the count ("Water · 3 today"), and it stays a
  little longer. With system animations turned off it now shows a still
  confirmation instead of none, and TalkBack reads it (#22).
- *Use Your Own Image* is now a clearly labelled option above the built-in icons
  (it used to be an unlabelled first cell of the icon grid). With an image chosen,
  it offers *Change Image* and *Remove* (#14).

## [1.2.0] - 2026-10-04

### Added
- **Time of Day** chart in the statistics: how likely you are to log the habit at
  each moment of the day, from 0% (never around then) to 100% (every day around
  then), as a smooth curve over the History window. Touch or drag across it to
  read any time; it starts on the most likely one.
- *Add One-Tap Widget* first asks for the widget's size (1 × 1 up to 4 × 4,
  Android 9+), and once the launcher has placed it, takes you to the home screen
  and tells you how to resize it.

### Changed
- *Add Icon to Home Screen* says when the habit's icon is already on the home
  screen, instead of silently doing nothing (Android 8+).
- *Add One-Tap Widget* says so before asking for a size when the habit already
  has a widget, and names the habit.

## [1.1.0] - 2026-10-03

### Added
- *Clear All Entries* for each habit, after a confirmation.
- The habit the app icon logs can now be switched off; the app icon then opens the
  habit list. With no habits at all it opens the (empty) list too.
- Widgets can be resized to any size and fill it with the habit's colour.

### Changed
- The tap confirmation is always shown in the middle of the screen, for the app
  icon and habit icons alike, so it no longer jumps around or covers the icon.
- Each habit can have at most one widget. A widget that has no habit yet asks for
  one, and a widget whose habit was deleted says so; neither shows another habit.
- Headings, buttons and shortcut labels use title case ("All Habits", "Edit Habit").
- The habit list tip now reads "Tap a habit for its statistics, or + to log it."
- Deleting a habit explains that Android lets only the user remove its greyed-out
  home-screen icon and widget.

### Fixed
- Logging no longer makes every widget on the home screen flicker.
- *Add One-Tap Widget* created a widget for the app-icon habit instead of the
  chosen one, which then followed the app-icon setting.
- The *App Icon Logs This Habit* switch showed as off and could not be changed.
- Deleting the app-icon habit, or every habit, no longer assigns or creates a habit.
- The long-press *Statistics* shortcut opened the editor when it was open in the
  background.

## [1.0.0] - 2026-10-03

### Added
- One-tap logging: tapping the app icon records a timestamp and plays a short
  confirmation animation over the home screen, then returns you to it. No screen
  is shown and nothing stays in recents.
- Statistics, reached by long-pressing the icon: the count for today or any
  picked day, plus average, minimum, maximum, standard deviation and variance
  per day, week, month or year.
- History bar chart with an adjustable date window (default: all time), tap or
  drag to inspect a bar.
- Entry list per period, with manual add (for a forgotten log) and delete (for an
  accidental tap).
- Multiple habits, each with its own home-screen icon (pinned shortcut), name,
  colour and icon: 65 built-in icons or your own image.
- Optional 1×1 home-screen widget per habit that logs completely in place.
- The chosen period and chart window are remembered per habit.
- Light and dark theme, themed (monochrome) launcher icon on Android 13+.
- Runs on Android 5.0 (API 21) and newer; no internet permission; data is
  included in Android backup and device-to-device transfer.

[2.0.0]: https://github.com/MendyAr/Lighter/releases/tag/v2.0.0
[1.3.0]: https://github.com/MendyAr/Lighter/releases/tag/v1.3.0
[1.2.0]: https://github.com/MendyAr/Lighter/releases/tag/v1.2.0
[1.1.0]: https://github.com/MendyAr/Lighter/releases/tag/v1.1.0
[1.0.0]: https://github.com/MendyAr/Lighter/releases/tag/v1.0.0
