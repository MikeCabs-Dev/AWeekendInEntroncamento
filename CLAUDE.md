# A Weekend in Entroncamento

Cozy isometric pixel-art housekeeping game for phones (landscape) and desktop browsers.
The player picks a family member, walks around the house and holds the action button to do
tasks (marked with a red `!`) and family requests before the day's clock runs out.

## Files

- `index.html`: the whole game in one file (HTML + CSS + JS). No build step, no dependencies,
  no external assets: all art (floor, walls, furniture, characters, items) is drawn procedurally.
- `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png`: home-screen install
  (opens full screen, landscape). `icon-180.png` is the iPhone apple-touch-icon.
- `art style.png`, `plan view sketch.png`: original art-style and floor-plan references (local only, not in the repo).

Run it by opening `index.html` in a browser. It is published with GitHub Pages from the
`main` branch root, so pushing `index.html` updates the public link.

## Code map (sections inside `index.html`, marked `// ===== NAME =====`)

| Section | What is there |
|---|---|
| UTIL / AUDIO | helpers, WebAudio sound effects (`SFX`) |
| MAP | 30x23 room grid `R` (`fillR`), `DOORS`, `EXTRA`, wall generation `WALLS`, `DECOR`, door frames `DOORF` and floor mats `DMATS` |
| FURNITURE | `FURN` list (id, kind, x, y, w, d, h), collision boxes `COLS`, `FBY` lookup |
| Navigation | `bfs`, `REACH` cells, NPC rest spots `NREST` (sofa, chairs, beds) |
| DEFINITIONS | `TASKS`, `REQS` (per-character requests), items (`EMO`, `INAME`, `WORLD_ITEMS`), `CHARS`, `LEVELS` / `levelCfg` |
| LANGUAGE | EN / PT-PT texts: `TR(en, pt)`, `PT_TASK`, `PT_ROOM`, `PT_ITEM`, `PT_REQ`, `STATIC_TXT`, `applyLang()` |
| Floor | `buildFloor()`: per-pixel prerendered floor (wood, tiles, rugs, mats, shading) |
| SPRITES (HD) | `drawPerson(C, view, pose)` front/back, `drawSide()` side profile, `poseFor()` animations, `outlineSprite()` |
| ITEM ICONS / FURNITURE DRAW | vector item icons `iconU`, `drawFurn`, `drawWall`, `drawDoor` |
| Game logic | `startLevel`, task spawning, requests, kids' fights, player actions (`findCandidate`, `startAct`, `doAct`), energy/sleep, `updateNPC` |
| Render | camera, depth sort `sortDraw` (box footprints), wall cut-away/fade, markers, particles |
| UI / HUD | screens (title, help, character, day, popup, pause, end), HUD, input (joystick, button, keyboard) |

## Key rules and conventions

- Isometric projection: 1 tile = 32x16 px; `IX(x,y)` / `IY(x,y,z)` convert world units to screen.
- Sprites are drawn at 2x detail on a 44x64 canvas with `P(color, x, y, w, h)`; kids are scaled by `KID_SCALE`.
- Characters have 4 facings: front, back, side (right) and side flipped (left), chosen by `setFacing()`.
- Every text shown to the player must exist in English and European Portuguese: wrap new
  strings in `TR('English', 'Português')` (or add to the `PT_*` tables). Use PT-PT words
  (telemóvel, sandes, miúdos, frigorífico, casa de banho, ecrã).
- Saved data (unlocked days, high scores, character, language) is in `localStorage` key `weekend_entroncamento_v1`.
- Pace: `levelCfg` applies `PACE = 0.7` (fewer tasks) and 180 s days; targets scale with it.
- The clock only stops while a popup/pause screen is on screen.
- Zoom: `VIEW` (world units visible vertically) comes from `viewFor(innerHeight)`, so short phone screens zoom in (175 at <=330 px, 255 at >=600 px).
- Full screen: `goFull()` runs on Play and again on the next tap if it was lost (unless the player left it with the HUD button `#bFull`).
  iPhone Safari has no Fullscreen API: the title screen shows `#iosTip` (Add to Home Screen) instead.
- Test hook for scripted checks: `window.__G = { S, startLevel, spawnRequest, spawnFight, spawnStationTask, TASKS }`.

## Characters

Playable (the other three become NPCs): Miguel (cooks faster), Barbara (cleans faster),
Mariana (more energy), Francisco (fixes faster). Kids (always NPCs): Beatriz and Afonso.
NPCs wander, rest on the sofa/chairs/beds, ask for items, and the kids sometimes fight (urgent task).

## Testing checklist

1. Open in a phone-sized landscape viewport (e.g. 844x390) and check there are no console errors.
2. Play a day in both languages (title-screen language buttons).
3. Check doors, NPC resting, requests (item pickup and delivery), fights, sleeping at 0 energy.
