# Two Word Songs Marketing Site

The static marketing site for **Two Word Songs**, a pass-and-play party game for
one phone: sing two words from a song, everyone guesses, last singer standing
wins. (App source lives in a separate repo, `two-word-songs`.)

## Pages

- **[index.html](index.html)**: home page with a hero (wordmark, tagline, store
  badges, and the `featured.png` app art), a six-card feature grid, and a
  three-step "how a round works" section.
- **[privacy.html](privacy.html)**: privacy policy. Gameplay collects nothing (no
  accounts, no signup, no ads, no analytics, everything on-device), and the policy
  discloses the one opt-in network feature, the optional YouTube "Watch the video"
  button.
- **[get.html](get.html)** (served at `/get`): a shareable "smart" download link.
  Share one URL; it detects the visitor's device and sends Android to Google Play,
  iPhone/iPad to the App Store (once that URL is filled in), and shows a chooser on
  desktop. This page is its own branded card, not part of the shared scaffold.

`index.html` and `privacy.html` share one nav / drawer / footer scaffold and an
inline `<style>` block (no build step, no external CSS/JS beyond Google Fonts).
There is no COPPA / For Parents page: Two Word Songs is a general-audience party
game, not a kids app.

## Branding

- Dark stage-at-night theme matching the app: page background `#161123`, deeper
  `#100c1c` for nav / footer / section backdrops, `#211a36` card surfaces, amber
  accent `#fbbf24` (with a softer `#ffd469` for headings and links). Green/red are
  used only for the check / X judge buttons in the hero mock.
- Fonts: Baloo 2 (headings + wordmark, matching the app's rounded type) +
  Quicksand (body), via Google Fonts.
- The brand mark is the circular app icon (`icon.png`) next to a glowing amber
  "Two Word Songs" wordmark, so the site does not depend on a `logo.png`.

## Develop / preview

No dependencies. Serve the folder statically:

```bash
python3 -m http.server 8117   # then open http://localhost:8117
```

Note: internal links are **extensionless** (`href="privacy"`, `href="get"`). The
production host (see `_headers`) resolves clean URLs automatically; the local
Python server does not, so use `/privacy.html` etc. when testing locally.

## TODO before launch

- **Fill in the App Store URL.** `get.html` has `APP_STORE = ''` (a placeholder),
  and the iOS store badge in the chooser points at `#`. The Google Play link is
  already live. Set both once the iOS app is published. The device-aware redirect
  already falls through to the chooser for iOS until then, so nothing is broken.
- **Confirm the favicons** (`favicon-*.png`, `apple-touch-icon.png`,
  `android-chrome-*.png`) are the Two Word Songs icon, not the old one. The nav /
  card brand icon (`icon.png`) and `og:image` (`featured.png`) are already the
  Two Word Songs art.
- **Finish the `/get` deep link** so an installed app opens instead of the store:
  1. Fill `.well-known/apple-app-site-association` `appID` with your iOS
     `TEAMID.BUNDLEID`, and `.well-known/assetlinks.json`
     `sha256_cert_fingerprints` with the release signing SHA-256 (get it from
     Play Console > App integrity, or `keytool -list -v -keystore <release>`).
  2. In the iOS app, add the **Associated Domains** capability with
     `applinks:<your-domain>`. In the Android app, add an intent-filter for
     `<your-domain>` with `android:autoVerify="true"`.
  3. Verify: the AASA must be served over HTTPS at
     `https://<domain>/.well-known/apple-app-site-association` with no redirect and
     `application/json` (already set in `_headers`); test App Links with
     `adb shell pm verify-app-links --re-verify <package>`.
