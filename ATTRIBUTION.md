# Attribution

PlayZen is an independent, open-source project built on the work of the Chogan project.
This file records where the code comes from, what this project changed, and whose licences
apply to what.

## Where this project comes from

- **Upstream project:** Chogan — <https://github.com/choganhq/chogan>
- **Upstream licence:** MIT. The original copyright notice is kept, unedited, at the top of
  [LICENSE](LICENSE).
- **This project:** PlayZen — <https://github.com/sabeel-sufiyan/PlayZen>
- **Maintained by:** Umaiz Sufiyan

PlayZen began as a rebrand of Chogan: the same game collection, the same offline-first
architecture, a new name, a new visual identity and a new application identity. It is not
presented as an original work, and it does not claim ownership of anything the upstream
project wrote.

## What the upstream project is

Chogan is a collection of short, finishable games — board, card, puzzle and arcade — that
run in a web page and in an Android app built with Capacitor. Every game engine, every
translation, the accessibility work, the colour-theme system, the daily challenge, the
offline league and the test suite in `tools/` come from upstream and remain under the MIT
licence with the upstream copyright notice.

## What PlayZen changed

Branding and identity:

- The name, from Chogan (چوگان) to PlayZen (پلایزن), in every user-facing string and in all
  thirteen interface languages.
- The brand story shown in **Profile → About → Why PlayZen?**, rewritten for the new name.
- A new visual identity: the open-ring mark, the launcher icon, the adaptive and monochrome
  icons, the web favicon and PWA icons, the Android splash mark and the TV banner.
- A new default colour palette: AMOLED black and graphite surfaces with a muted teal
  accent, in place of the warm pastel palette, with the light and dark variants of every
  neutral token rechecked for WCAG contrast.
- The application identity: `com.umaizsufiyan.playzen` in place of
  `io.github.choganhq.chogan`, in the Capacitor config, the Gradle namespace, the Java
  package and the manifest.
- Internal names that carried the old brand: `www/lib/playzen.css`, `www/lib/playzen.js`,
  the `PlayZen` global, and the storage namespace `playzen.app.*`.
- Documentation: this file, `CHANGELOG.md`, the README identity, and the version numbering,
  which restarts at 1.0.0 for this fork.

What was deliberately **not** changed:

- No game was removed, replaced or rewritten as a mockup.
- No game engine, save format, award, league rule or daily-challenge seed was altered.
- No network dependency, analytics or tracker was added. The app still declares only the
  `VIBRATE` permission and never touches the network.
- The accessibility work, keyboard navigation and reduced-motion handling are untouched.

## Third-party assets

- **Vazirmatn** (Persian and Latin UI text) — SIL Open Font License 1.1, `www/fonts/OFL.txt`.
- **Nunito**, Latin and Cyrillic subsets — SIL Open Font License 1.1,
  `www/fonts/OFL-Nunito.txt`.
- **Noto Sans Devanagari**, basic Devanagari block — SIL Open Font License 1.1,
  `www/fonts/OFL-NotoSansDevanagari.txt`.
- **Noto Sans**, Greek subset — SIL Open Font License 1.1, `www/fonts/OFL-NotoSans.txt`.
- **Capacitor** — MIT, pulled from Maven Central at build time.
- **AndroidX / AppCompat** — Apache License 2.0, through Gradle.

Sound is generated procedurally with WebAudio at runtime; the build ships no audio files.
Game artwork is drawn in canvas code and is part of the upstream source under the MIT
licence. The PlayZen mark, launcher icon, splash mark and banner were drawn for this
project and are released under the same MIT licence.

## Names and marks

"Chogan" and the Chogan mark belong to the upstream project and are used here only to
describe the origin of this code. "PlayZen" and its mark identify this fork. Nothing in
this repository grants rights to either name.

## Reporting an attribution problem

If you believe something here is credited wrongly or not at all, open an issue at
<https://github.com/sabeel-sufiyan/PlayZen/issues> or write to riyazo65ckm@gmail.com. It
will be corrected.
