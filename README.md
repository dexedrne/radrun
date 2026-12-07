# SPIDERTAG

Web-slinger tag over the rooftops: pendulum web swinging and parkour through 40-230 m canyon cities, built on
[react-three-game](https://prnth.com/react-three-game/). Two modes: **TAG** (whoever holds the bag chases; vs 1-3 bots,
or 1v1 online) and the **CHASE** (the solo 90-second chase, its campaign and practice). **SPIDERTAG wagers** (beta) are
1v1 TAG for tokens on Robinhood Chain: `docs/WAGER.md`. The coin, $SPIDERTAG, has its own page:
https://token.spidertag.vyvanse.beer (https://spidertag.vyvanse.beer/token redirects there).

Design: `docs/specs/2026-09-23-rug-run-design.md`. Quick guide (run, controls, editing, tuning, known
issues): `PLAY.md`. Live: https://spidertag.vyvanse.beer (the old https://radrun.vyvanse.beer,
https://rugrun.vyvanse.beer and https://radbro-rug-run.vercel.app addresses redirect there, path and query strings
included, so old challenge / ghost / room / wager links keep working). Formerly RadRun, working title Rug Run: the
`rugrun.*` / `radrun.*` storage keys, the `RUGRUN_*` env vars, the relay Workers (`radrun-relay`,
`radrun-wager-relay`), the radbro.fun slug `radrun` and the wager contracts' EIP-712 domains keep those names, so saves,
scores, links and signatures carry over; a browser's saves come over from the old address once (`src/ui/carry.ts`).

Status: M0-M5 — the playable chase with the real characters: pick Radbro #652, #4764, #3704, #3710, #2564, #723 (the cowboy) or #3171, or Retardio #555, #85 or #2214, chase
the runner for 90 s (tag or YOINK him), with George the cat trailing you, the Pockit Milady running the
balloon stand, rope hangs, the bag, lasso, runner trail, flying-rug escape, catch slow-mo, and
procedural WebAudio music + SFX (no audio files).

## Run

```sh
npm ci
npm run dev          # http://localhost:4870/  (title -> PLAY)
npm test             # node --test: sim, determinism, city lint, bake checks, runner + round rules
npm run build        # production build (dev pages stripped) + draco cleanup (keeps three's glTF decoder: src/app/draco.ts)
npm run build:test   # build keeping the dev pages and ?bot (preview deployments)
npm run relay        # the TAG online relay, locally on :8787 (or the Worker emulator: npm run relay:worker)
```

Controls: PLAY captures the mouse · mouse look/aim · WASD run · hold LMB to swing on the building, cable or
fixture ahead (let go near the top of the arc = a perfect release) · E / Shift zip straight where you look
(two per airtime; on the red dashed ring = web-yank him) · Space jump (again in the air = double jump; on a
wall = wall kick; end of a zip = pop; right at a wall slam = rebound) · hold G in the air = wingsuit glide · C tap = slide, hold = charge a leap,
in the air = dive · wall runs, run-ups, ledge grabs + climbs, vaults and landing rolls happen by themselves ·
red ring on him + LMB = YOINK · Q / RMB ease the camera toward him · R retry (hold 1 s mid-round) · M mute ·
Esc pause. Round 9 (webs on buildings, a real pendulum, parkour, the taller cities):
`docs/specs/2026-09-25-round9-movement.md`; round 12 (cables and fixtures between the buildings, the straight
zip, the charge, the tech moves, the yank): `docs/specs/2026-09-26-round12-spider-tag.md`; PLAY.md "Moving".

Controller (round 14): a DualSense / DualShock or an Xbox pad plays everything, menus included (left stick run,
right stick look, R2 / RT swing, L1 / LB wingsuit glide, Cross / A jump, Circle / B slide / charge / dive, R1 or L2 zip, R3 / RS click look at him, Options pause); the
prompts switch to PlayStation or Xbox glyphs when a pad is used and back when a key, a click or the mouse is.
PLAY.md "Controller".

Played inside vyvanse.beer's launcher (an iframe), the pause menus and the title add BACK TO VYVANSE.BEER, which asks the
launcher to close the game (the keyboard's way back; a pad can also hold View + Menu there). It shows only when framed by
vyvanse.beer (or a localhost page in dev / test builds), never on its own or on radbro.fun: `src/ui/vyvanse.ts`.

PRACTICE on the title = free swinging in the city with your Radbro and George (no runner, no timer);
first-run tips show once each (pause -> Settings -> show tips again).

TAG on the title (`?tag`) = web-slinger tag between Radbros: whoever holds the bag chases, a touch, a Yoink or
a yank passes it, least time holding the bag wins. Offline against 1-3 bots now; ONLINE = 1v1 private rooms (a code
or a link) over a tiny relay (`relay/`: a Cloudflare Worker + one Durable Object per room, or `node relay/dev.ts`
locally) with rollback netcode on the same deterministic sim. PLAY.md "TAG" has the rules, how to run the
relay locally and the steps to deploy it.

Challenge links: `?c=<id>&r=<runner>&d=<chill|normal|degen>&t=<seconds>` preselect the title (ids: a Radbro's token
number such as `652` or `4764`, or `retardio555` / `retardio85` / `retardio2214`).
Ghost links add `&s=<seed>&g=<packed run>`: that exact round with the challenger's run replayed as a
translucent ghost, checked on the title ("verified replay" / "unverified"); Share after a catch makes one,
and your personal best's run is kept for "race your best" (`src/game/ghost.ts`, PLAY.md "Ghost links").

Auto quality: if the first 10 s of a chase on High run below ~40 fps, the game switches to Low once and
says so (a quality picked by hand in Settings always wins; `?autoq=0` turns it off).

Dev pages (dev and test builds): `?sandbox` free roam (`?autoplay` scripted swinging) · `?tune` live
sliders incl. the runner difficulty table (save writes `public/levels/tuning.json` and re-bakes) ·
`?editor` / `?editor=decor` PrefabEditor on `city.json` / `decor.json` · `?routeview` junction graph +
a live runner fleeing your mouse · `?bot=follow|yoink|chase&k=1.3&seed=123&d=chill&c=652&r=4764` plays a
round with a test bot (`chase` = the swinging balance bot on the real player sim) · `?bot=swing&seed=77&c=2564&r=652` drives the real player sim with the scripted
chain-swinger (it freezes 0.25 s into each swing for screenshots) · `?webgl2` forces the WebGL2 backend ·
`?milady=<1..3333>` picks her file, `?milady=0` turns her off.

## Levels

`public/levels/city.json` is the hand-editable source of truth for the city (an r3g prefab of unit
boxes). Nodes tagged `Data {kind}` drive gameplay: `roof` (landable), `tower` (solid, not landable) and
`prop` (a solid rooftop box you vault or climb, inside a roof). Web anchors are found on the buildings at
run time (there are no grab points to place; old `hook` nodes are ignored with a warning). Solids must
stay unrotated boxes standing on the ground; `npm run level` lints the round 9 rules (anchor coverage,
runnable roofs, props, wall-run notches, heights).

- `npm run gen-city -- [--seed 7] [--street 14] [--force]` writes the first `city.json` (never overwrites
  it without `--force`), seeds `decor.json` / `tuning.json` if missing, then runs `level`.
- `npm run level` (alias `bake`): `city.json` -> `city.model.json` (the sim model, lint printed) -> the
  runner bake -> `runner.pack.bin` (his recorded tracks: swings on baked building anchors, zips up,
  wall runs, climbs, drops) + `bake.report.json`. Commit all four files. `--all` does every district,
  `--no-bake` only derives + lints.
  Saving `city.json` or `tuning.json` from the dev pages under `npm run dev` runs this automatically.
- `public/levels/tuning.json` holds the player/camera constants and the Chill/Normal/Degen runner
  table, read at startup.

## Characters

`npm run assets -- --radbros <Radbro folder> [--george <George folder>]` builds `public/models/` from the
owner's delivery files: `radbro<id>.glb` (unlit -> drop sit/lie clips -> resize 1024 -> webp 90 ->
resample -> draco), `radbro<id>.clips.glb` (skeleton + bought clips), `george.glb`, and writes
`src/generated/clips.meta.json` (per-clip hips range, root policy, takeoff/land times, rope-hang hand
height, the round 9 parkour clips' key times) and `src/generated/george_clips.json`. Re-rigged `game-clips/radbro<id>_character.glb` files
replace their delivery GLBs. George's switch, render scale and gait speeds are in
`src/app/george.config.ts` (empty `GEORGE_GLB` = the procedural placeholder cat); his scale and follow
values can also be tuned in `?tune` / tuning.json's `george` section.

Rooftop decor (signs, the Milady's balloon stand tagged `Data {kind: "miladyStand"}`, and the
`rooftop-props` group of water towers / AC units / antennas from `npm run gen-props`) lives in
`public/levels/decor.json`, editable in `?editor=decor`. City textures (`public/textures/`, from
`npm run gen-textures`) are mapped in world space at runtime (`src/app/cityLook.tsx`); `PLAY.md` has the
details. `npm run portraits` renders the title-card busts into `public/ui/`.

Tools (print results, never gate the build): `npm run balance` (follower/camper/swinging bots per difficulty),
`npm run probe:canyon` (street-width probe), `RUGRUN_CHROME_PROFILE=<throwaway dir> npm run shot`
(headless mid-swing screenshot of `?autoplay`), `RUGRUN_CHROME_PROFILE=<throwaway dir> npm run botshot`
(headless `?bot` round: outcome vs the Node prediction + screenshots; `?bot=swing` URLs save mid-swing
shots).

## Use it

### iPhone sizing and asset budget

The game fills the changing viewport in portrait and landscape; safe-area insets protect controls from the Dynamic Island, rounded edges and home indicator. On recent iPhones (six or more reported CPU cores and a 3x panel), High quality is the default with canvas DPR capped at 1.5; other phones keep Low. A round loads only the selected two characters and the current district, with visible loading progress. Current shipped assets are about 15 MB of character models, 5.6 MB of level data and 432 KB of textures; those compressed transfer sizes are not decoded-memory measurements.

SPIDERTAG is under the [Viral Public License](LICENSE), the same license as Milady, Remilio and
react-three-game. Fork it, remix it, ship your own version, sell it; no credit needed. Anything made
from it keeps the license. The four Radbros are also free to use on their own, as rigged and animated
models: [Radbros 3D model viewer and downloads](https://dexedrne.github.io/radbros-3d/).

The license covers what is in this repo. It does not cover the Pockit Milady model: she is prnth's,
she loads at runtime from his repo, and she is not part of this one. Ask him before using her in your
own thing.

Credits: Radbros #652, #4764, #2564 and #723 are dexedrne's own, used with permission from the Radbro
Webring dev · Retardio #555, #85 and #2214 are dexedrne's own · the wordmark is set in Bebas Neue and the title's terminal lines in VT323 (both SIL Open Font License) · the Pockit Milady is by prnth, used with his permission · built on
[react-three-game](https://prnth.com/react-three-game/) by prnth.
