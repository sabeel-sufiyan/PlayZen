# Publishing PlayZen to GitHub

The target repository is <https://github.com/sabeel-sufiyan/PlayZen>. It did not exist when
this source was prepared, so the archive is meant for a manual upload.

## 1. Upload the source

**With git (recommended, keeps history going forward):**

```bash
unzip PlayZen-source.zip -d PlayZen
cd PlayZen
git init -b main
git add -A
git commit -m "PlayZen 1.0.0: the Chogan game collection, rebranded"
git remote add origin https://github.com/sabeel-sufiyan/PlayZen.git
git push -u origin main
```

**Through the browser:** create the repository, then drag the contents of the unzipped
folder into the upload page and commit. Upload the *contents*, not the enclosing folder.

## 2. Repository settings

**Description** (160 characters max, this is 148):

> A world of games. One place. Over a hundred short, finishable games in one free, offline,
> open-source app: board, card, puzzle and arcade. No ads, no trackers.

**Topics** (paste one per line in the Topics box):

```
android
offline-first
games
open-source
capacitor
pwa
board-games
card-games
puzzle-games
arcade
no-ads
no-trackers
javascript
mit-license
```

**Other settings:**

- Website: `https://sabeel-sufiyan.github.io/PlayZen/` once Pages is on.
- Enable **Pages** from the `main` branch, root folder, if you want the web app hosted —
  `.github/workflows/` already contains the deploy job upstream used.
- Enable **Issues**; `ATTRIBUTION.md`, `SECURITY.md` and `CODE_OF_CONDUCT.md` all point at
  the issue tracker.

## 3. Release

The version lives in `www/version.js` and nowhere else:

```js
self.APP_VERSION = '1.0.0';
self.APP_VERSION_CODE = 1;
self.APP_RELEASED = '2026-12-03';
```

Bump all three, then tag exactly `v<APP_VERSION>` (`v1.0.0`). `.github/workflows/release.yml`
runs the tests, builds the signed APK and publishes it with the notes in
`fastlane/metadata/android/*/changelogs/<APP_VERSION_CODE>.txt`.

For a test build without any signing secret, run the **Android debug APK** workflow by hand
from the Actions tab; the APK appears as a downloadable artifact.

## 4. Placeholders to replace before you publish

These names were carried over from the upstream project and renamed mechanically. Check
each one is really yours:

| Placeholder | Where |
|---|---|
| `playzen.app`, `staging.playzen.app`, `issues.playzen.app` | README, `tools/`, workflows — replace with a domain you own, or drop the lines |
| `t.me/playzengamebot`, `t.me/playzen_games` | README, `worker/` — your Telegram bot and channel |
| `x.com/sabeel-sufiyan`, `bsky.app/profile/sabeel-sufiyan…`, `mastodon.social/@sabeel-sufiyan` | `worker/landing/render.js` |
| Google Play and F-Droid links | README badges — they 404 until the app is actually listed |
| `riyazo65ckm@gmail.com` | `SECURITY.md`, `CODE_OF_CONDUCT.md`, `ACCESSIBILITY.md`, `FDROID.md`, the privacy pages |
| Signing secrets (`ANDROID_KEYSTORE_BASE64`, …) | only needed for the signed release workflow |

## 5. What a reviewer will look for

- `LICENSE` — MIT, with the upstream Chogan copyright notice intact.
- `ATTRIBUTION.md` — where the code came from and what this fork changed.
- `CHANGELOG.md` — the 1.0.0 entry.
- `docs/TEST-REPORT.md` — what was tested, and what was not.
