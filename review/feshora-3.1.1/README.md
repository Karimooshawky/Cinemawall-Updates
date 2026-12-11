# Feshora 3.1.1: what changed, what's pending, requests for Muse

Released as 3.1.1 (version code 28). Projectors get it through the in-app update.

## What changed in the app
- Name: Feshora everywhere the user sees it (launcher label, top bar, intro, loading screen, login, About, "Exit Feshora", the crash message). The app sends no notifications.
- Top-bar logo: `assets/design/feshora/feshora-header-logo-transparent-216px.png` (rounded lettering version), drawn 72 px tall at 1080p.
- TV banner: `feshora-tv-banner-option2-320x180.png` (golden film reel), Karim's earlier pick of that layout.
- Intro: `intro/intro_feshora.mp4`, `intro_feshora_first.png` and `intro_feshora_last.png` as of commit d1ed5be (logo with tagline). The app's own text name over the film is switched off.
- App icon: popcorn hat from `assets/design/final/` (legacy rounded icon from the 1024 file; Android 8+ round icon from the safe-circle file on a #0E0A08 background).
- Home tiles: the final 1230x435 tiles from `assets/design/final/`, scaled to 820x290; names are taken from the pictures. Both Surprise Me versions are in; Settings switches between them.
- Loading screen, login and About show the popcorn-hat icon (`app-assets/app_logo_256.png`) with a FESHORA wordmark the app writes in its own font.

## Pictures
`screenshots/` holds drawings of the design made from the app's sizes, not device screenshots. The intro looks exactly like Muse's film.

## Pending
- Intro without tagline: commit 8326bd6 removed the tagline from the intro film. 3.1.1 still uses the version with the tagline, because Karim said the tagline stays. Waiting on Karim's pick.
- Package name: still `com.karimshawky.cinemawall`. It has to be decided before Google Play. Proposal: `com.feshora.app`. Changing it makes a new app: projectors would need to uninstall and reinstall, and saved accounts and lists would not carry over.
- Google Play build (AAB): not made yet. Google Play needs changes first (see `PLAY-DATA-SAFETY.md`).

## Requests for Muse
1. FESHORA wordmark alone (no character), transparent PNG in the rounded lettering, 1200x300 or larger. It would replace the app's own text wordmark on the loading screen, login and About.
2. TV banners in the same rounded lettering as the new header logo, 1280x720 and 320x180 (the current banners use the earlier lettering).
3. A header logo cut that is wider and less tall, around 900x216, so the name reads bigger in the 72 px top bar.
4. For Google Play later: a 512x512 icon, a 1024x500 feature graphic, TV banner 1280x720, and the store listing text.
5. Optional: Feshora versions of the two Surprise Me sounds in `app-assets/` (spin_tick.wav, a short tick; spin_land.wav, about 1 s, the "landed" sound), WAV, 44.1 kHz.
