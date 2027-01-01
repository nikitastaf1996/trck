# trck

A small **React Native** Android app that records GPS tracks in the background
and saves them as `.gpx` files to the public `Downloads/trck/` folder.

> Release APKs are built and **auto-published** by GitHub Actions on every
> push to `main`. Download the freshest build from the
> [Releases page](https://github.com/nikitastaf1996/trck/releases/tag/latest) —
> or use the stable URL for one-click access:
>
> ```
> https://github.com/nikitastaf1996/trck/releases/download/latest/trck-latest.apk
> ```
>
> See [`AGENTS.md`](./AGENTS.md) for the full build workflow.

## Features

- Big **Start / Stop** button.
- Duration of recording, ticking every second.
- Persistent **foreground-service notification** with a **Stop** action —
  stop recording without ever opening the app.
- GPS fixes saved as a GPX 1.1 file under `Downloads/trck/`.
- Recording survives the app being backgrounded, swiped away from
  recents, the screen turning off, and (best-effort) the system killing
  the process.
- **Five independent post-processing toggles:**
  - On-the-fly track filtering (accuracy ≤ 25 m, velocity ≤ 20 km/h)
  - Gaussian smoothing (post-processing, ±5-point kernel)
  - Radial distance filter (on-the-fly, drop fixes < X m from last kept)
  - Time sampling (on-the-fly, keep every N-th fix)
  - Douglas-Peucker simplification (post-processing)
- **Auto-pause** when stationary (speed < 0.35 m/s + displacement < 3.5 m
  over 10 s); auto-resumes when moving again.
- **Gap detection** — no fix for 15 s → new `<trkseg>` + red banner.
- **Moving-time** display toggle (excludes paused / signal-lost intervals).
- Russian-language UI.

## Current status

**v1.4.1** — stable signing key (updates install in place) + version single
source of truth. Before that, **v1.4.0** — JS state collapsed into two Zustand
stores.
APKs are built and auto-published by GitHub Actions on every push to
`main`; the latest build is always available at the stable URL
[`…/releases/download/latest/trck-latest.apk`](https://github.com/nikitastaf1996/trck/releases/download/latest/trck-latest.apk).
Workflow artifacts (for older builds and Gradle build logs) live on the
[Actions tab](https://github.com/nikitastaf1996/trck/actions).

| Metric | Value |
|---|---|
| `versionCode` | 7 |
| `versionName` | 1.4.1 |
| APK size | ~24 MB (varies slightly per build) |
| TypeScript tests | 292 (see TESTING.md) |
| Kotlin files | 26 |
| TypeScript files | see `src/` |

### v1.4.0 — JS state architecture

The JS side previously smeared recording state across `App.tsx` + four
hooks (`useSettings`, `usePermissions`, `useGnssMonitor`,
`useRecordingSession`) + two factory files (`useRecordingEventHandlers`,
`useRecordingControls`) + a forest of mirror refs and `forceRerender`
workarounds. That has been collapsed into **two Zustand stores**:

- `src/store/recordingStore.ts` — single source of truth for the
  recording state machine, live telemetry, GNSS status, permissions,
  and the saved-card snapshot. Native events dispatch into it; selectors
  feed the UI.
- `src/store/settingsStore.ts` — single source of truth for the 11
  user-facing settings, with one generic `useSetting` hook instead of
  11 near-identical handlers.

`src/hooks/` is gone. `App.tsx` dropped from 496 to ~250 lines (and is
much easier to read). The "every file under 500 lines" rule was
dropped — it had produced files that were split-but-not-abstracted,
sharing mutable state through back-references. See
[`CHANGELOG.md`](./CHANGELOG.md) for the full breakdown.

## How to install

**Easiest — direct download (always freshest APK):**

1. Download
   [`trck-latest.apk`](https://github.com/nikitastaf1996/trck/releases/download/latest/trck-latest.apk)
   directly — this URL always serves the most recent build from `main`.
2. Transfer the `.apk` to your Android phone (or download it directly on
   the phone).
3. Open the file (e.g. from the Files app or a browser download
   notification).
4. Allow "install from unknown sources" if prompted.
5. Open the app, grant the location and notification permissions, and
   tap **СТАРТ**.

**Alternative — browse all releases:**

1. Go to the [Releases page](https://github.com/nikitastaf1996/trck/releases).
2. Open the **Latest Build** prerelease (or any older versioned release).
3. Download the `trck-latest.apk` (or `trck-vX.Y.Z.apk`) asset.
4. Continue from step 3 above.

**For build debugging or older APKs:**

1. Go to the [Actions tab](https://github.com/nikitastaf1996/trck/actions).
2. Click any past **Build APK** run.
3. Scroll to the bottom — **Artifacts** section.
4. Click `trck-apk` to download a `.zip` containing the APK, or
   `build-log` for the full Gradle log.

GPX files will appear under `Downloads/trck/`.

### Updating an existing install

From **v1.4.1** onward every build (CI or local) is signed with the same key
committed at `android/app/debug.keystore`, so downloading a newer APK and
installing it **over** the existing app works and keeps your settings. You do
not need to uninstall.

**One-time exception:** builds up to and including v1.4.0 were signed with a
throwaway key that CI regenerated on every run, so they are not compatible with
each other or with v1.4.1. If Android reports *"signatures with which this
package was created do not match"*, uninstall once, install v1.4.1+, and future
updates will go straight in. GPX files already exported to `Downloads/trck/`
are plain files on disk and are never affected.

## How to build

The canonical build path is GitHub Actions — see
[`AGENTS.md`](./AGENTS.md) for the full workflow. Every push to `main`
triggers a fresh release-APK build that is then **auto-published** to
the rolling [`latest` prerelease](https://github.com/nikitastaf1996/trck/releases/tag/latest)
so the stable URL (`…/releases/download/latest/trck-latest.apk`)
always points at the freshest APK. Workflow artifacts (`trck-apk`,
`build-log`) are also uploaded with 30-day / 7-day retention for build
debugging.

For local builds (optional):

```bash
npm ci
cd android
./gradlew --no-daemon assembleRelease
# Output: android/app/build/outputs/apk/release/app-release.apk
```

Requires JDK 17 (or 21), Android SDK (platform-tools, android-35,
build-tools 35.0.0, NDK 27.1.12297006), and Node.js 22+. The debug
the signing keystore is committed to the repo
(`android/app/debug.keystore`), so CI and local builds share one signing
identity and each new APK upgrades the previous install. Do not delete or
regenerate it — see [AGENTS.md → Signing (O3)](./AGENTS.md#signing-o3).

## Tech stack

- React Native 0.86 (Hermes JS engine, new architecture enabled)
- Kotlin (Android side)
- Android `LocationManager` (no Google Play Services dependency)
- Foreground service + `WakeLock` + `START_STICKY` for stability
- `MediaStore.Downloads` for writing GPX files (Android 10+), with a
  legacy `Environment.DIRECTORY_DOWNLOADS` fallback for older versions
- Pure-function GPX post-processing (Gaussian smoothing + Douglas-Peucker)
- XmlPullParser-based GPX parsing (no regex)
- GitHub Actions for CI / APK distribution

## Documentation

- [`AGENTS.md`](./AGENTS.md) — build workflow (GitHub Actions), architecture
  notes, code organisation principles.
- [`CHANGELOG.md`](./CHANGELOG.md) — version history, invariant list
  (L* / U* / O* / Task N tags), bug-fix rationales.
