# Changelog

All notable changes to PlayZen. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

PlayZen starts its own version numbering at 1.0.0. The code it grew from is Chogan, whose
history lives at <https://github.com/choganhq/chogan>; see [ATTRIBUTION.md](ATTRIBUTION.md).

## [1.0.0] — 2026-12-03

The first PlayZen release: the Chogan game collection, rebranded and given its own visual
identity.

### Added

- The PlayZen mark: an open ring, left unfinished like an enso stroke, around a play glyph.
  Drawn for this project and released under the MIT licence.
- A new default colour palette: AMOLED black (`#000000`) and graphite surfaces in dark mode,
  a cool light palette in light mode, and a muted teal accent (`#0F766E` light,
  `#35B49C` dark) in place of the warm pastel palette. Every neutral token was rechecked
  against WCAG 2.1 — body text 16.4:1 in light and 18.1:1 in dark.
- Neutral shadows, in place of the warm brown ones that read as dirt under graphite.
- An About card in the Profile that names the app, its line — *A world of games. One place.* —
  and its author.
- `ATTRIBUTION.md`, `CHANGELOG.md` and `docs/assets/` brand artwork.

### Changed

- The application name is PlayZen in every interface language and in the manifest, the
  Capacitor config, the Android launcher label and the store metadata.
- The application ID is `com.umaizsufiyan.playzen` (was `io.github.choganhq.chogan`),
  including the Gradle namespace, the Java package and the manifest activity.
- The launcher icon, adaptive and monochrome icons, the web favicon, the PWA icons, the
  Android splash mark and the Android TV banner are new artwork.
- The Android launch screen is now a splash drawable: the page colour, day or night, with
  the PlayZen mark centred on it.
- The brand story in the app and in the README is rewritten for the name PlayZen; the
  Persian name is پلایزن.
- Internal identifiers carry the new name: `www/lib/playzen.css`, `www/lib/playzen.js`,
  the `PlayZen` global, and the storage namespace `playzen.app.*`.
- The README is reorganised around the new identity, with the creator credit, the tagline
  and a link to the attribution.

### Preserved

- All games, engines, save formats, awards, the daily challenge, the weekly league, the
  thirteen interface languages, the theme system, the accessibility work and the test suite.
- Offline behaviour, the single `VIBRATE` permission, and the absence of any network call,
  analytics or tracker.

### Notes for upgraders from Chogan

- The application ID changed, so PlayZen installs beside Chogan rather than replacing it,
  and the two keep separate progress.
- The storage namespace changed with the name (`chogan.app.*` → `playzen.app.*`), and a
  progress file carries the app name and its keys, so a file exported by a Chogan build is
  rejected by PlayZen with "not a PlayZen progress file". There is no automatic migration:
  the two apps run side by side, and each keeps its own progress.
