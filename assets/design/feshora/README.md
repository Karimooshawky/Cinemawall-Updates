# Feshora rebrand assets

The app is being renamed from Cinema Wall to **Feshora** (invented name, easier to protect as a trademark; fits the popcorn-hat icon and character).

- `feshora-header-logo-transparent-216px.png` / `-72px.png` — header logo, transparent, character + FESH (gold) ORA (white) with film-strip underline.
- `feshora-tv-banner-option1-1280x720.png` / `-320x180.png` — character pointing, projector beam.
- `feshora-tv-banner-option2-1280x720.png` / `-320x180.png` — character with golden film reel.
- Tagline unchanged: "Every night is movie night".

Unchanged (no name on them): tiles and transparent objects in `../final/`, app icons including popcorn hat.
Still to update in code: app label/name strings, intro logo overlay text, package name decision before Google Play publishing (package name cannot change after publishing).

## Intro (intro/)
- `intro_feshora.mp4` — 1920x1080, H.264, 30fps, 4.0s (faster cut), no audio, 1.53 MB. Same character/room/projector intro; FESHORA logo + tagline reveal with a warm light sweep in the last ~1.2s, bottom-left inside the central 80% width, final frame held steady 0.5s for the zoom into home.
- `intro_feshora_first.png` / `intro_feshora_last.png` — first/last frames, 1920x1080.
- `feshora_logo_reveal.png` — logo + tagline alone, transparent, 1200x400.
- `feshora_logo_reveal.apng` — same reveal as a 1s transparent animation for in-code use.

## Final rebrand pack (Cherry Bomb lettering, tagline "Entertainment without limits")
- `feshora-wordmark-transparent-1600x400.png` — wordmark alone, transparent (loading/login/About).
- `feshora-tv-banner-option1-1280x720.png`, `feshora-tv-banner-option1-320x180.png`, `feshora-tv-banner-option2-1280x720.png`, `feshora-tv-banner-option2-320x180.png` — TV banners, full background.
- `feshora-header-wide-900x216.png` — wider header logo (popcorn-hat icon + FESHORA), transparent.
- `feshora-header-logo-transparent-216px.png`, `feshora-header-logo-transparent-72px.png` — header logo, transparent.
- `header-animation/feshora_header_frames.zip` — film-strip header animation, PNG sequence 150 frames, 30fps, 900x216, transparent, 5s loop (first=last frame, icon only). Strip opens 0-0.8s, holds to 3.8s, closes by 4.6s.
- `header-animation/feshora_header_closed.png`, `header-animation/feshora_header_open.png` — stills.
- `feshora-play-icon-512x512.png` — Play Store icon, no transparency.
- `feshora-feature-graphic-1024x500.png` — Play feature graphic.
- `store-listing.md` — Play listing text EN + AR (short <=80 chars, full <=4000), tagline "Every night is movie night".
- `intro/intro_feshora.mp4` — 4.0s intro, logo + "Entertainment without limits" reveal at end only.

## Full list pack
- `header-animation/feshora_header_frames.zip` — 900x216, 150 PNG frames 30fps transparent, head+reel, strip unrolls revealing FESHORA, 5s loop first=last.
- `header-animation/feshora_header_closed.png` / `feshora_header_open.png` — 900x216 stills.
- `header-animation/feshora_header_preview.mp4` — preview in top bar of home mockup at real size (300x72 on 1920x1080).
- `feshora-header-static-900x216.png` — static fallback head+FESHORA transparent.
- `screenshot-home-1920x1080.png`, `screenshot-surprise-me-1920x1080.png`, `screenshot-live-sports-1920x1080.png`, `screenshot-player-1920x1080.png` — Play screenshots.
- `preview-header-animation.png`, `preview-header-static.png`, `preview-wordmark.png`, `preview-tv-banner.png`, `preview-play-icon.png`, `preview-feature-graphic.png` — each item on dark home mockup at real size.
- Intro is 5.0s ending FESHORA + "Every night is movie night", 1920x1080 H.264 30fps no audio.
- `header-animation/` updated: 1080x252 canvas (84px tall, max 360 wide on 1920x1080), exact banner option 3 character head+shoulders, reel+strip FESHORA, 150 frames 30fps, stills, preview MP4 in top bar at real size.
- `player-badge/feshora_player_badge_frames.zip` — 720x168 canvas (56px tall, max 240 wide), same animation with soft dark outline/shadow for 60% opacity over video, 150 frames 30fps.
- `player-badge/feshora_player_badge_closed.png` / `feshora_player_badge_open.png` — stills.
- `player-badge/feshora_player_badge_preview_bright.mp4` / `feshora_player_badge_preview_dark.mp4` — previews top-right at real size, 60% opacity, bright/dark scenes.
