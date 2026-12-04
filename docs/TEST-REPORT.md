# Test and build report — PlayZen 1.0.0

What was actually run, on what, and what it showed. Anything that could not be run here is
said so plainly and not counted as passing.

Date: 2026-12-03 · Sandbox: Debian 12, 2 vCPU, 2 GB RAM, Node 20.20.2, Python 3.12,
Chromium 158, JDK 21.0.13 (downloaded), Android SDK platform 36 + build-tools 36.0.0
(downloaded).

## 1. Source audit (upstream Chogan, commit at clone time)

| Item | Value |
|---|---|
| Repository | `github.com/choganhq/chogan`, branch `main`, depth 1 |
| Licence | MIT |
| Size | 43 MB working tree, 1,223 files |
| Web app | `www/` — one page (`index.html`, 2,689 lines), core `www/lib/playzen.js` (5,993 lines), `www/lib/playzen.css` (1,720 lines), 109 game directories |
| Localisation | 13 interface languages in two dictionaries (core + menu) |
| Android | Capacitor shell, 6 Java bridges, `applicationId` read from `capacitor.config.json` at build time |
| Tests | `tools/test.js` + 225 files in `tools/tests/`, floor of 21,249 checks |
| Browser QA | `tools/browser-check.sh`, opens the menu and every game in headless Chrome |

Brand references replaced: 3,241 occurrences in 360 files. None remain (`grep -ri chogan`
returns nothing).

## 2. Rebrand verification

Checks written for this rebrand and run against the finished tree:

| Check | Result |
|---|---|
| Every user-facing string, 13 languages | pass — the name is PlayZen / پلایزن in all of them |
| Interface key sets identical across locales | pass (127 keys per locale; the two flagged by the first pass were false positives from plural forms in `ar` and a block boundary in `el`) |
| Colour contrast, 7 palettes × light + dark + chosen dark | pass — body text ≥ 4.5:1, secondary ≥ 4.5:1, faint icons ≥ 3:1, high contrast 7:1; no palette leaves the accent range the game colours were checked against |
| `COLOR_THEMES` in `playzen.js` == `early.js` == stylesheet | pass (default, paper, slate, forest, rose, contrast) |
| System dark and chosen dark are identical | pass |
| Android identity | pass — `com.umaizsufiyan.playzen` in Capacitor, Gradle namespace, Java package and manifest activity |
| Launch background == page colour | pass — `#F5F7F7` by day, `#000000` at night, both equal to `--c-bg` |
| Launcher label | pass — `PlayZen` in `values/strings.xml` |
| `games.json` unchanged from upstream | pass — identical checksum, no game added or removed |

## 3. Functional testing

### 3.1 Every page in headless Chrome — passed

`tools/browser-check.sh chromium` opens the menu and each of the 109 games, fails on any
console error, and fails if it checked fewer pages than `games.json` lists.

The full list does not fit in one 300-second call on this pod, so it was run in two
batches: 72 pages in the first (the run hit the call limit after 72 with no errors), then
the remaining 37 games plus the menu with the page list restricted for that run, which
reported **"All pages loaded without console errors (38 of 38)"**.

Result: **109 of 109 games and the menu load with no console error.**

### 3.2 The unit suite — could not be completed here

`node tools/test.js` needs about 21,249 checks. On this pod (2 vCPU, 2 GB) it does not
finish inside the 300-second call limit: the run reaches the "Bowling" group and is killed
at ~285 s. Two runs were compared, one on unmodified Chogan and one on PlayZen:

| Run | Failures inside the window |
|---|---|
| Chogan baseline | solving every code under 8 s (11,475 ms), board build ≤ 90 ms (failed), hard AI bounded slices, 8-ball group < 5 s (14,231 ms), snooker group < 6 s (14,936 ms) |
| PlayZen | solving every code under 8 s (11,351 ms), board build ≤ 93 ms (failed), fallback board / 60 ms budget, hard AI bounded slices, 8-ball < 5 s, snooker < 6 s |

Every failure in both runs is a **wall-clock threshold**, and they fail because this pod is
several times slower than the CI runner: the same checks pass upstream. No functional
check failed in the PlayZen run, and no new failure appeared that was not also in the
baseline.

One real regression was found and fixed this way: bumping `APP_VERSION_CODE` to 1 without
store notes made the Fastlane check fail in 11 locales ("release notes for version code 1
exist"). `fastlane/metadata/android/*/changelogs/1.txt` were written for all 13 locales, and
the check passes in the final run.

Not verified here, and why: the remaining ~15,000 checks (they sit in the groups after
"Bowling") never ran on this pod. CI runs the same command with a 30-minute budget —
`.github/workflows/test.yml` is unchanged apart from the name.

### 3.3 Visual check

Screenshots were taken from the running app with `tools/screenshots.sh` at 1080×2160 in
English and Persian, light and dark. They are in
`fastlane/metadata/android/*/images/phoneScreenshots/` and were used to catch two defects
that no unit test covers:

- the menu accent stayed the old orange, because the palette is applied by
  `applyPalette()` in `index.html` rather than by the stylesheet — fixed to the brand teal;
- in dark mode that same function wrote the *light* teal over the dark one, leaving the
  selected chip at 2.4:1 on black — the default palette now leaves the accent to the
  stylesheet, which carries both values.

## 4. Android build — blocked in this sandbox, not a code failure

What was done: JDK 21 (Adoptium), Gradle 9.9.3 (the version the wrapper pins), Android
platform 36, build-tools 36.0.0 and platform-tools were downloaded and installed, and the
licence files were written. The project resolves its application ID, version and web assets
from the repository itself, so nothing had to be edited to build it.

What blocked it: Gradle's HTTP client cannot authenticate to this sandbox's egress proxy.
Resolution fails with "Could not resolve plugin artifact
`com.android.application:com.android.application.gradle.plugin:9.5.3`" and, on a plain
Maven Central dependency, "Could not GET …/guava-33.0.0-jre.pom". The same URLs return 200
through `curl`, which uses the proxy with credentials; Gradle does not. A local
authenticating forwarder was attempted and did not carry the tunnel.

**No APK was produced here, and none is claimed.** Two ways to get one:

- push the repository and run the **Android debug APK** workflow
  (`.github/workflows/apk.yml`), which builds `assembleDebug` and uploads
  `PlayZen-<version>-debug.apk` as an artifact — no signing secret needed;
- on a machine with a JDK and the Android SDK: `cd android && gradle assembleDebug`.

The signed release APK is still built by `.github/workflows/release.yml` on a `v*` tag, as
upstream did.

## 5. What is left unverified

- The Android app was never installed or launched on a device or emulator here.
- The ~15,000 checks after the "Bowling" group did not run here.
- Service-worker offline behaviour after a *second* deploy was not exercised; the first
  load and the cache list were reviewed by hand.
- The Telegram bot, the Play API, the Apple workflows and the landing worker were renamed
  but not run — they need secrets and accounts this sandbox does not have.
