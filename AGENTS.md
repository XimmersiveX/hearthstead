# hearthstead

Hearthstead V1: a 2D civilization clicker that runs in the browser on desktop or phone, played at
https://ximmersivex.github.io/hearthstead/. Plain HTML, CSS and JavaScript: no build, no libraries,
no package manager.

This file is for any coding agent working on this repo, on anyone's machine. Read it as good defaults:
the developer you're working for can override anything here.

## Run and test

- Open `index.html` in a browser, or serve the folder: `python -m http.server 8000`, then
  http://localhost:8000 (needed for the service worker and for testing from a phone).
- There are no automated tests. Check a change by playing it in the browser, on a desktop width and a
  phone width.
- Game content and balance are in `js/data.js`; README's "Changing the game" table maps every file.

## Ways to hurt yourself here

- **Saves.** Players' games live in localStorage under `hearthstead.save.v1` (plus `hearthstead.*`
  settings keys). Changing the save format or key without reading old saves loses their games.
- **The service worker (`sw.js`).** When a change adds, renames or removes a file the game loads,
  update `CORE` and bump `CACHE` (`hearthstead-vN`), or installed copies can run a stale mix of files.
- **The rules follow CivClicker's design but contain none of its code, art or text.** Keep it that way:
  write new text and drawings, never copy from CivClicker.

## Before you call it done

- Played in the browser at desktop and phone widths, with no console errors.
- A saved game from before the change still loads.
- `sw.js` updated if the file list changed; README updated if features or files changed.

## Rules

- No private data in code, tests or fixtures: no real names, emails, home paths, tokens.
- Don't open a pull request unless the developer asks for one.
- Plain words in docs and UI text; British spellings are used throughout, keep them.
