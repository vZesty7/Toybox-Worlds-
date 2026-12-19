# Toybox Worlds

Three-field card battler. This repo holds the playable web builds only. It is separate from Crucible Legends.

## Links

- Home: https://vzesty7.github.io/Toybox-Worlds-/
- Play (approved build): https://vzesty7.github.io/Toybox-Worlds-/play/
- Test (newest build): https://vzesty7.github.io/Toybox-Worlds-/test/

The links work once GitHub Pages is turned on for this repo (Settings > Pages > Deploy from a branch > main).

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | Small home page with the Play and Test buttons |
| `play/index.html` | The approved build. Only changes when V says a test build is good |
| `test/index.html` | The newest build. Every update lands here first |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## How an update works

1. A new build of the game is saved as `test/index.html`.
2. V plays it at the Test link.
3. When V approves it, the same file is copied to `play/index.html`.

Each build is one self-contained HTML file, so an update is a single file swap. Nothing outside `play/` and `test/` needs to change, apart from the status labels on the home page.
