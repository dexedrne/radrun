# Working on SPIDERTAG

How to play, the moves, TAG, the online relay, sound and tuning are in [PLAY.md](../PLAY.md). This page is the reference for the code and the files around it.

## Commands

```sh
npm ci
npm run dev          # http://localhost:4870/  (title -> PLAY)
npm test             # node --test: sim, determinism, city lint, bake checks, runner + round rules
npm run typecheck
npm run build        # production build (dev pages stripped) + draco cleanup (keeps three's glTF decoder: src/app/draco.ts)
npm run preview      # serves the build on http://localhost:4871/
npm run build:test   # build keeping the dev pages and ?bot (preview deployments)
npm run relay        # the TAG online relay, locally on :8787 (or the Worker emulator: npm run relay:worker)
```

One test bakes a whole city and gives itself 60 seconds, so on a slow or busy computer it can fail on time alone. Run it by itself with `node --test test/route.test.ts`.

The wager contracts have their own steps in [contracts/README.md](../contracts/README.md).

## Old names

The game was RadRun until October 2026, working title Rug Run. The `rugrun.*` / `radrun.*` storage keys, the `RUGRUN_*` env vars, the relay Workers (`radrun-relay`, `radrun-wager-relay`), the radbro.fun slug `radrun` and the wager contracts' EIP-712 domains keep those names, so saves, scores, links and signatures carry over. A browser's saves come over from the old address once (`src/ui/carry.ts`).

https://radrun.vyvanse.beer, https://rugrun.vyvanse.beer and https://radbro-rug-run.vercel.app redirect to https://spidertag.vyvanse.beer with path and query, so old challenge, ghost, room and wager links keep working. https://spidertag.vyvanse.beer/token redirects to https://token.spidertag.vyvanse.beer.

## Links

- Challenge: `?c=<id>&r=<runner>&d=<chill|normal|degen>&t=<seconds>` preselects the title. Ids are a Radbro's token number such as `652` or `4764`, or `retardio555` / `retardio85` / `retardio2214`.
- Ghost: add `&s=<seed>&g=<packed run>`. That exact round, with the challenger's run replayed as a translucent ghost, checked on the title ("verified replay" / "unverified"). Share after a catch makes one, and your personal best's run is kept for "race your best" (`src/game/ghost.ts`, PLAY.md "Ghost links").
- TAG: `?tag`, and `?tag&room=CODE` for an online room.

Inside vyvanse.beer's launcher (an iframe) the pause menus and the title add BACK TO VYVANSE.BEER, which asks the launcher to close the game (the keyboard's way back; a pad can also hold View + Menu there). It shows only when framed by vyvanse.beer (or a localhost page in dev / test builds), never on its own or on radbro.fun: `src/ui/vyvanse.ts`.

## Dev pages

In dev and test builds only. PLAY.md "Dev pages" has the full table.

`?sandbox` free roam (`?autoplay` scripted swinging) · `?tune` live sliders incl. the runner difficulty table (save writes `public/levels/tuning.json` and re-bakes) · `?editor` / `?editor=decor` PrefabEditor on `city.json` / `decor.json` · `?routeview` junction graph + a live runner fleeing your mouse · `?bot=follow|yoink|chase&k=1.3&seed=123&d=chill&c=652&r=4764` plays a round with a test bot (`chase` = the swinging balance bot on the real player sim) · `?bot=swing&seed=77&c=2564&r=652` drives the real player sim with the scripted chain-swinger (it freezes 0.25 s into each swing for screenshots) · `?webgl2` forces the WebGL2 backend · `?milady=<1..3333>` picks her file, `?milady=0` turns her off.

## Levels

`public/levels/city.json` is the hand-editable source of truth for the city (a react-three-game prefab of unit boxes). Nodes tagged `Data {kind}` drive gameplay: `roof` (landable), `tower` (solid, not landable) and `prop` (a solid rooftop box you vault or climb, inside a roof). Web anchors are found on the buildings at run time (there are no grab points to place; old `hook` nodes are ignored with a warning). Solids must stay unrotated boxes standing on the ground; `npm run level` lints the round 9 rules (anchor coverage, runnable roofs, props, wall-run notches, heights).

- `npm run gen-city -- [--seed 7] [--street 14] [--force]` writes the first `city.json` (never overwrites it without `--force`), seeds `decor.json` / `tuning.json` if missing, then runs `level`.
- `npm run level` (alias `bake`): `city.json` -> `city.model.json` (the sim model, lint printed) -> the runner bake -> `runner.pack.bin` (his recorded tracks: swings on baked building anchors, zips up, wall runs, climbs, drops) + `bake.report.json`. Commit all four files. `--all` does every district, `--no-bake` only derives + lints. Saving `city.json` or `tuning.json` from the dev pages under `npm run dev` runs this automatically.
- `public/levels/tuning.json` holds the player / camera constants and the Chill / Normal / Degen runner table, read at startup.

Rooftop decor (signs, the Milady's balloon stand tagged `Data {kind: "miladyStand"}`, and the `rooftop-props` group of water towers / AC units / antennas from `npm run gen-props`) lives in `public/levels/decor.json`, editable in `?editor=decor`. City textures (`public/textures/`, from `npm run gen-textures`) are mapped in world space at runtime (`src/app/cityLook.tsx`); PLAY.md "Editing the city and decor by hand" has the details.

## Characters

You can play Radbro #652, #4764, #3704, #3710, #2564, #723 (the cowboy) or #3171, or Retardio #555, #85 or #2214. George the cat trails you, and the Pockit Milady runs the balloon stand.

`npm run assets -- --radbros <Radbro folder> [--george <George folder>]` builds `public/models/` from the rigged source files, which are not in this repo: `radbro<id>.glb` (unlit -> drop sit / lie clips -> resize 1024 -> webp 90 -> resample -> draco), `radbro<id>.clips.glb` (skeleton + bought clips), `george.glb`, and writes `src/generated/clips.meta.json` (per-clip hips range, root policy, takeoff / land times, rope-hang hand height, the round 9 parkour clips' key times) and `src/generated/george_clips.json`. Re-rigged `game-clips/radbro<id>_character.glb` files replace their delivery GLBs.

George's switch, render scale and gait speeds are in `src/app/george.config.ts` (empty `GEORGE_GLB` = the procedural placeholder cat); his scale and follow values can also be tuned in `?tune` / tuning.json's `george` section.

`npm run portraits` renders the title-card busts into `public/ui/`.

## Tools

They print results and never gate the build:

- `npm run balance`: follower / camper / swinging bots per difficulty
- `npm run probe:canyon`: street-width probe
- `RUGRUN_CHROME_PROFILE=<throwaway dir> npm run shot`: headless mid-swing screenshot of `?autoplay`
- `RUGRUN_CHROME_PROFILE=<throwaway dir> npm run botshot`: headless `?bot` round, outcome vs the Node prediction + screenshots; `?bot=swing` URLs save mid-swing shots

## Phones and sizes

The game fills the changing viewport in portrait and landscape; safe-area insets protect controls from the Dynamic Island, rounded edges and home indicator. On recent iPhones (six or more reported CPU cores and a 3x panel), High quality is the default with canvas DPR capped at 1.5; other phones keep Low.

A round loads only the selected two characters and the current district, with visible loading progress. The repo holds about 16 MB of character models, 15 MB of audio, 5.7 MB of level data and 0.4 MB of textures. Those are compressed sizes, not memory use.

Auto quality: if the first 10 s of a chase on High run below ~40 fps, the game switches to Low once and says so (a quality picked by hand in Settings always wins; `?autoq=0` turns it off).

## Design documents

They describe the plan at the time. The game has moved on in places:

- [the first design](specs/2026-09-23-rug-run-design.md)
- [round 4](specs/2026-09-24-round4-depth.md): mechanics, districts and the campaign
- [round 9](specs/2026-09-25-round9-movement.md): webs on buildings, a real pendulum, parkour, the taller cities
- [round 12](specs/2026-09-26-round12-spider-tag.md): cables and fixtures between the buildings, the straight zip, the charge, the tech moves, the yank
- [round 15](specs/2026-09-27-web-slinger-swing.md): the web-slinger swing
- [online refinement](ST-POLISH.md): the relay checks, limits and receipts
- [wagers](WAGER.md)
