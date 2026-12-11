# Cinema Wall home-screen tiles — design direction

Two variants of the 4 home-screen tiles, for Claude to continue from:

- `tiles-surprise-wand-inside.png` — "Surprise Me" with the Cinema Wall character holding a glowing golden magic wand.
- `tiles-surprise-dice-inside.png` — "Surprise Me" with the character tossing two golden dice.

Karim has not picked between wand and dice yet; both are uploaded so the choice can be made in-app or by Karim.

## Spec

- App: Cinema Wall, Android IPTV, mainly projector + TV remote.
- Dark cinematic UI: near-black background, warm orange/gold accent.
- Each tile: wide rounded rectangle, about 410x145 px at 1080p, bold gradient, label bottom-left in white bold sans-serif.
- Tiles:
  1. **Surprise Me** — orange to pink. The Cinema Wall character inside the tile (wand or dice variant), random movie/series pick.
  2. **Finder** — blue to purple. Glossy magnifying glass over movie posters; search by name.
  3. **Genres** — teal to blue. Comedy/tragedy theatre masks; browse by category.
  4. **Live Sports** — red to orange. Soccer ball + golden trophy; live channels and today's matches.
- Style: glossy toy-like realistic 3D, consistent studio lighting, real shadows. No flat or line icons.
- Everything stays **inside** the tile (Karim's direction) — nothing breaks out of the edges.
- Must read across a room on a projector: high contrast, big simple shapes, no thin lines or tiny details.
- Focused tile: thick white border + slight scale-up. Implement the focus state in the app, do not bake the border into the tile artwork.
- Note: the mockups show tiles taller than 410x145 to judge detail. Final in-app tiles should use the wide 410x145 proportions, character/object on the right, label bottom-left.
