# SPIDERTAG

Web-slinger tag over neon rooftops, in the browser. Swing on webs, run along walls and get rid of the bag: whoever held it least wins. Play one to three bots or a friend online, or hunt the Radbro who swiped your bag, 90 seconds a round.

**[Play it](https://spidertag.vyvanse.beer)**. It's free, with mouse and keyboard, a controller or touch.

[![SPIDERTAG: four Radbros swinging over a neon city at night](public/og4.jpg)](https://spidertag.vyvanse.beer)

## Run it

You need Node 23.6 or newer.

```sh
git clone https://github.com/dexedrne/radrun.git
cd radrun
npm ci
npm run dev
```

Then open http://localhost:4870. To try online rooms on your own computer, run `npm run relay` in a second terminal. `npm run build` puts the static site in `dist/`.

## More

- [PLAY.md](PLAY.md): controls, rules, every move, the districts and tuning
- [docs/development.md](docs/development.md): tests, dev pages, level and character files, link formats
- [docs/WAGER.md](docs/WAGER.md): 1v1 matches for a stake, a beta with test tokens on the Robinhood Chain testnet. The token has [its own page](https://token.spidertag.vyvanse.beer).

The game used to be called RadRun. Old links redirect and saves carry over.

## Use it

SPIDERTAG is under the [Viral Public License](LICENSE), the same license as Milady, Remilio and
react-three-game. Fork it, remix it, ship your own version, sell it; no credit needed. Anything made
from it keeps the license. The Radbros are also free to use on their own, as rigged and animated
models: [Radbros 3D model viewer and downloads](https://dexedrne.github.io/radbros-3d/).

The license covers what is in this repo. It does not cover the Pockit Milady model: she is prnth's,
she loads at runtime from his repo, and she is not part of this one. Ask him before using her in your
own thing.

## Credits

Radbros #652, #4764, #2564 and #723 are dexedrne's own, used with permission from the Radbro
Webring dev · Retardio #555, #85 and #2214 are dexedrne's own · the wordmark is set in Bebas Neue and the title's terminal lines in VT323 (both SIL Open Font License) · the Pockit Milady is by prnth, used with his permission · built on
[react-three-game](https://prnth.com/react-three-game/) by prnth.

More games: [vyvanse.beer](https://vyvanse.beer/)
