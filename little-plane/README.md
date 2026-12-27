# Little Plane

A small flying game for the phone. Land on the roof of a moving train, or fly an air show with loops, rolls and coloured smoke.

## Put it on your phone

1. Open https://walterc85.github.io/game/little-plane/ on the phone.
2. iPhone: in Safari, tap Share, then Add to Home Screen. Android: in Chrome, open the menu, then Install app or Add to Home screen.
3. Open it once from the new icon while online. After that it also works offline.

## How it is hosted

GitHub Pages serves the `gh-pages` branch: Settings > Pages > Deploy from a branch > `gh-pages`, `/ (root)`.

There is no build step. The whole game is in `index.html`. Change the cache name in `sw.js` whenever you change a file, so phones pick up the new version.

Fonts: Lilita One and Figtree, both under the SIL Open Font License (see `fonts/`).
