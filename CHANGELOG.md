# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the package uses
[Semantic Versioning](https://semver.org/) (see [RELEASING.md](RELEASING.md)).

## 0.2.1

* Workouts found in one pass are now imported oldest first (by start time).
  They used to arrive in whatever order the health store returned them, so an
  app with a daily limit could credit the evening workout before the morning
  one. Applies to the cursor pass and the safety sweep.

## 0.2.0

Diagnostics for "why did my workout arrive late?" — all additions, no
breaking changes.

* `HealthWorkout.modifiedAt`: when the writing app last saved the workout to
  Health Connect (`metadata.lastModifiedTime`). Null on iOS.
* `SyncReport.previousSyncAt` / `previousBackgroundSyncAt`: when the passes
  before this one ran, so you can measure gaps between syncs.
* `SyncReport.error`: the health store's message for a `fetch_failed` pass.
* `WorkoutImporter.syncSkipped`: called for passes that didn't run (also in
  background isolates), so failed or skipped background passes are visible.
* `HealthSyncStatus.power` (`BackgroundPowerState`, Android): battery
  optimisation, background restriction, Battery Saver and app standby bucket.

## 0.1.1

* README: pub version, pub points, CI and license badges.
* README: ready-to-paste Android backup rules to make a reinstall start a
  fresh sync (section 8.8).

## 0.1.0

First public release.

* Workout sync from Apple Health (HealthKit anchored queries) and Health
  Connect (changes tokens). The sync position only advances once every
  workout is settled by your `WorkoutImporter`, so failures never lose a
  workout; a recent-window safety sweep catches anything missed.
* Background sync: HealthKit background delivery into a headless Flutter
  engine on iOS; a WorkManager periodic job on Android with a user-settable
  interval (default 1 hour, minimum 15 minutes).
* Cross-isolate lock so foreground and background syncs never overlap.
* `availability()` / `installHealthConnect()` for Android 9–13, where Health
  Connect is a Play Store app.
* `requestNotificationPermission()`, `notificationsEnabled()` and `notify()`
  for local notifications from background syncs.
* Third-party app guidance: `FitnessAppGuide` (18 apps, Health Connect and
  Apple Health steps), `fitnessApps()` (which apps share / are installed) and
  the ready-made `HealthSharingReminder` card.
* `openHealthSettings(page:)` — this app's permissions or every app's sharing.
* Android: Health Connect's required privacy-policy screen, permissions and
  package-visibility queries are merged into the host app; the host only adds
  a `health_workout_sync.privacy_policy_url` meta-data entry.
