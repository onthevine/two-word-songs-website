# CLAUDE.md for the Two Word Songs marketing site

Static, hand-written HTML marketing site for the **Two Word Songs** party game
app (Expo + React Native, pass-and-play, one phone). No build step, no framework,
no bundler. Each page is a self-contained `.html` file with an inline `<style>`
block and a tiny inline `<script>` (year stamp + mobile drawer toggle).

This site was adapted from the Code for Real marketing site, so some scaffolding
(nav/drawer/footer pattern, the `/get` smart link, the `_headers` deep-link
config) is shared in spirit. Two Word Songs is a general-audience party game, not
a kids app, so there is **no COPPA / For Parents page**.

## Smart download link (`/get`)

`get.html` is a shareable, standalone download endpoint (served at `/get`). Its
inline script sniffs the User-Agent and `window.location.replace()`s to the App
Store on iPhone/iPad, Google Play on Android, and shows a two-badge chooser on
desktop/unknown. iPadOS 13+ masquerades as macOS, so it is detected via
`/Macintosh/.test(ua) && maxTouchPoints > 1`. The page is `noindex` and does NOT
share the nav/drawer/footer scaffold; it is its own branded card.

The **Google Play URL is live** (`com.onthevinemedia.twowordsongs`). The **App
Store URL is not filled in yet**: `APP_STORE` in the script is an empty string, so
the redirect logic falls through to the chooser instead of sending iOS visitors
to a broken link. Fill `APP_STORE` (and the iOS badge `href` in the chooser) once
the iOS app is live.

This is also the URL to configure as the iOS Universal Link / Android App Link, so
an installed app opens directly (OS-level, before the browser loads) and everyone
else falls through to the store. That half needs, in addition to the two files
below, app-side config: the iOS **Associated Domains** entitlement
(`applinks:<domain>`) and an Android intent-filter with `android:autoVerify`.

- `.well-known/apple-app-site-association` (iOS) and `.well-known/assetlinks.json`
  (Android) are the domain-verification files. `_headers` already sets their
  `application/json` content type. Both currently hold **placeholders**: the AASA
  `appID` needs `TEAMID.BUNDLEID`, and assetlinks needs the release signing
  `sha256_cert_fingerprints`. AASA `paths` is scoped to `/get` and `/get/*` so the
  marketing pages still open in-browser.

## Conventions

- **Two pages, one scaffold.** `index.html` and `privacy.html` repeat the same
  `<nav>`, mobile `.drawer`, and `<footer>`. Change one, change the other to keep
  nav links, footer, and drawer in sync. `get.html` is exempt (its own card).
- **The brand mark is a circular `icon.png` plus a text wordmark.** The nav
  `.brand` is a flex row: `icon.png` (the app icon, the amber note on `#161123`)
  in a 38px circle, then "Two Word Songs" in amber Baloo 2 with a soft glow. The
  `/get` card shows the same icon centered above the wordmark. There is no
  `logo.png` dependency.
- **Colors are CSS custom properties** in each page's `:root`, matching the app's
  dark stage-at-night theme with an amber accent: `--stage` (`#161123`, page bg),
  `--stage-deep` (`#100c1c`, nav/footer/cards backdrop), `--surface` (`#211a36`,
  cards), `--amber` (`#fbbf24`, accent/glow/active underline), `--amber-soft`
  (`#ffd469`, headings/links), `--green`/`--red` (the judge check/X in the hero
  mock), `--ink` (near-white text), `--body`/`--muted` (secondary text), `--line`
  (hairline borders). Reuse these rather than hard-coding hexes.
- **Internal links are extensionless** (`href="privacy"`, `href="get"`, not
  `privacy.html`). The production host serves clean URLs. Keep that pattern. (The
  local `python3 -m http.server` does NOT resolve them, so test with `.html`.)
- **Fonts**: Baloo 2 (700/800 for headings and the wordmark, matching the app's
  thick rounded Baloo 2 type) + Quicksand (body), loaded from Google Fonts, the
  only external resource.
- **Hero visual is `featured.png`** (the app art, a 1200x800 image despite the
  `.png` name being a JPEG, which browsers handle fine). It is also the `og:image`.

## Positioning (keep the copy accurate to the app)

Two Word Songs is a pass-and-play party game for one phone, 3 to 20 players. On
your turn you sing exactly two words from a song out loud; the whole table guesses
together; the singer makes one call with a giant check or X; last singer standing
wins. Three modes: Selected songs (the app deals a real song), Selected themes (a
decade, a Disney movie, an artist), Any song. No accounts, no signup, no wifi
needed for gameplay.

Two accuracy points the privacy copy depends on:
- **Gameplay is fully offline and collects nothing.** No microphone, no lyrics or
  audio stored anywhere, no ads, no analytics, no accounts. Player names typed at
  setup stay on the device.
- **The one network feature is the optional "Watch the video" button**, which
  loads a song's YouTube embed only when the user taps it. The privacy page
  discloses this and links to Google's privacy policy. Do not write copy that
  implies the app is 100% network-free; say gameplay is offline and the video is
  the one opt-in exception.

## Not done yet

See the TODO list in [README.md](README.md) (App Store URL, Two Word Songs
favicons). Contact is `info@forourschool.org`.
