# Feshora 1.0.1: what changed, what's pending, requests for Muse

Feshora 1.0.1 is a new app: package `com.feshora.app`, version code 10001 (major*10000 + minor*100 + patch, which also works for Google Play). The old Cinema Wall app (`com.karimshawky.cinemawall`, up to 3.1.1) stays on `version.json` and `CinemaWall.apk`. Feshora updates from `feshora.json` and `Feshora.apk`, so the old app is never offered an update it can't install.

## Moving a projector to Feshora (once)
1. Install `Feshora.apk` by hand. Android can't upgrade Cinema Wall in place, because the package name is different.
2. Open Feshora and add the IPTV account or playlist again. Favourites, profiles and settings stay in the old app.
3. Once Feshora works, uninstall Cinema Wall.

## What changed in the app
- New package name and version numbering (above). Updates are read from `feshora.json`.
- Muse's final assets, all at full quality (nothing re-encoded or scaled down):
  - Top bar: the animated header (150 frames at 30 fps, lossless WebP). It opens when the app starts, then plays again about every 20 seconds.
  - Intro: Muse's 5 s intro film, with no line under FESHORA.
  - Player: the Feshora badge in the top-left corner of movies, every 30 s, 1, 2 or 5 minutes. Settings > Player turns it on or off. It hides while a menu, the channel list or an error is showing, or while the video is paused.
  - Home tiles: Surprise Me, Finder, Genres and Live Sports at full 1230x435, each with its name written on the tile.
- Picture size is saved for each title, and the size menu stays open until Back.
- Channel logos:
  - 111 sharp, transparent logos are built into the app: every beIN channel (49) and the Egyptian channels (62), from the picons project. They come first, unless a logo was picked by hand.
  - SVG logos are now drawn at the size they're shown at, so they stay sharp at any size.
  - picons is now a second logo library beside iptv-org, with many more Arabic channels. The provider's own logo is still the fallback.

## Pictures
`screenshots/` holds drawings of the design made from the app's sizes, not device screenshots. 2 is a short video of the header animation. 5 and 6 are the built-in logo sheets.

## Pending
- Google Play build (AAB): not made yet. Google Play needs the changes in `PLAY-DATA-SAFETY.md` first.
- No better logo was found for Sada El Balad, Al Ahly TV, PNC Film, Cima, HBC, OMG and Melody Aflam, so they keep their current logos.
- On beIN MAX, AFC and PREMIUM, the second line of the logo is dark purple, so it's faint on the dark tiles.

## Still needed from Muse
1. Header and player badge: a white band about 7 px tall shows along the top and bottom inside the oval cutout (rows 10 to 18 and 237 to 241 of the 1080x252 header frames, and the same place on the badge). Please clear it so the oval is only the character and the background.
2. Surprise Me tile: the character should hold the wand by its middle. In the final tile it is still held near its lower third.
3. For Google Play later: a 512x512 icon, a 1024x500 feature graphic, a 1280x720 TV banner and the store listing text.
