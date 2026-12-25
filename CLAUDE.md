# Cuaderno — Coffee Brew Logger PWA

## What This Is

A self-contained PWA for logging coffee brews on a phone. Guided pour timer, 8-axis blind tasting radar, recipe library, Gist-based cloud sync. Built as a single HTML file with inline CSS/JS — no build step, no framework, no dependencies.

## Architecture

Everything lives in `index.html`. No bundler, no node_modules, no build.

- **State**: `localStorage` key `cuaderno-v1` holds all data in one object `S` (see Data Model). Sync credentials are in a separate `cuaderno-sync` key (never exported).
- **Views**: `render()` picks a view function. Order: `ui.beanEdit` (form), `ui.histId` (brew detail, over any tab), then `ui.tab` (`brew`, `beans`, `history`, `equip` = Ajustes, opened from the gear button). A brew moves through `setup` → `live` → `weights` (the closing screen, `vClose`) → home, or → `taste` → `done`. `quick` is also `vClose`. An external tasting uses `setupExt` and skips the timer. Use `curBrew()` for the record on screen, never `ui.brewId` alone: `histId` wins.
- **Screens inside a flow** (`inFlow()`) hide the tab bar and have a back arrow and a fixed action bar (`foot`). `viewKey()` identifies a screen: a new screen starts at the top, and `RT.back=true` restores the old scroll. Folds keep their state in `ui.fold`, because `render()` rebuilds all the HTML. Button handlers live in one actions object and are bound through `data-act`; inputs write to the record through `data-bind`.
- **Service worker** (`sw.js`): cache-first for offline support. Bump the `CACHE` version string in `sw.js` whenever `index.html` changes — this triggers the update banner in the app.
- **Manifest** (`manifest.json`): PWA metadata for Add to Home Screen.
- **Icons**: `icon-192.png` and `icon-512.png` — generated from Python script, simple green cup.

## Data Model

`S` is `{beans, equip, brews, nextNum, schema, updatedAt}`. `SCHEMA` is the current schema number (5). The schema history is in `backups/LEEME.md`.

**Brew** (`S.brews[]`):

- `kind`: `'propia'` (brewed at home, has a `coffeeNum` and a `beanId`) or `'externa'` (tasted elsewhere: no `coffeeNum`, no `beanId`, and `lugar` + `cafeTexto` describe the place and the coffee as free text). Use `brewTitle(b)` for the display name.
- `status`: `setup` → `live` → `brewed` → `scored`.
- `quick`: `true` when the brew was closed with no tasting at all (`looksQuick`). Use `isQuick(b)` and `hasScores(b)`; do not assume a scored brew has a radar.
- Recipe: `method`, `dose`, `ratio`, `water`, `temp`, `grindSetting`, `waterProfile`, `gearIds`.
- Timer: `plan[]` (the target pours) and `events[]` (the same steps with `actualT`), each step `{label, targetW, startT, endT}`; plus `startedAt`, `endedAt`, `drawdownT`.
- Tasting: `scores` (the 8 `AXES`, or `null`), `desc` (the 5 `DESCS` texts in sensory order), `wheel[]` (flavour words from `WHEEL`), `notes`, `blind`.
- `prediction` is written in setup and locked when the timer starts; `predictionReview` is written after tasting.
- `rating`: the overall verdict of the cup, 0–10 or `null`. `0` is a real rating, so test with `hasRating(b)`, never truthiness. It rates how good the cup was, not how good the brew was for that coffee.

**Bean** (`S.beans[]`): name, `roaster`, `producer`, `origin`, `altitude`, roast date, bag `notes`, and purchase data (`channel`, `buyDate`, `price`, `currency`, `bagWeight`). `beanRemain()` estimates the grams left from `bagWeight` minus the doses of `propia` brews plus `adjustG`. `finished` hides the bean from new brews.

**Equipment** (`S.equip[]`): `{id, type, name, notes}`. A grinder (`isGrinder(g)`: the type starts with "molin") also has `pos`, the position it is at now, and `posFrom`, the id of the brew that set it or `'manual'`. The Comandante has no numbers on it, so the home page shows `pos` and the setup view shows how many clicks to turn (`grindHint`). `startT()` sets `pos` from the brew's `grindSetting`; `saveDetail()` corrects it only when that brew is the one in `posFrom`. `isGrinder` is a function declaration because `migrate()` calls it at load time, before the `const` helpers below it exist — anything `migrate()` uses must be defined above `let S=loadS()` or be hoisted, since `loadS()` swallows the error and returns an empty state.

**Freshness** (`FRESH`, `freshTags`): each open bag gets two colour tags. Days from roast: blue under 5 (resting), green 5–28, amber 29–56, red after 56. Days from opening: green 0–14, amber 15–28, red after 28. The app does not store an opening date: `openDate()` is the date of the first started brew with that bean. Sources, weighted towards Hoffmann, the SCA and published studies: Hoffmann's video "A Beginner's Guide to Resting Coffee" (filter: 4–5 days of rest), his 2025 WBUR interview (buy within 3–4 weeks, use within another 3–4), his book *How to Make the Best Coffee at Home* ("a couple of weeks" after opening), the SCA "Coffee Decoded" article (fresh for about three weeks) and Smrke et al. 2022 (oxygen in an opened bag reaches ambient in 1–2 weeks). The 56 and 28-day "old" limits are estimates; no study sets a taste limit in days. Researched 2026-12-25.

**Changing the data model**: add the new field to `newBrew()` **and** `newExt()` (or the bean/equipment form), add an additive default to `migrate()`, and bump `SCHEMA` plus the table in `backups/LEEME.md` when old data needs a rewrite. `migrate()` must keep accepting every older backup.

`coffeeNum` is not guaranteed unique: two brews share number 101, and this is left as is. Use `id` as the key.

## Ratings, Best Brew, Recipe vs Execution

Half of the brews have no radar, and in the radar good traits and bitterness often rise together, so a calculation cannot find the best brew. The one-touch `rating` is the verdict.

- `bestBrew(beanId)`: highest rating; ties go to the better radar (`radarNet`: mean of sweetness, flavour, aroma, aftertaste, minus bitterness), then the newest. With no ratings it falls back to `radarNet` and the UI says it is an estimate.
- **Home → setup**: a tap on a bag (`brewBean`) creates the brew filled from `startSource`: the best *rated* brew of that bean, else its last brew, else the last brew of all. `sources()` gives the alternatives, only when their settings differ. A brew that was opened but not touched (`ui.pristine`) is deleted on `leave()`.
- **The plan follows the dose**: `planScale(b)` scales the pours from a fixed copy (`ui.planBase`, set by `planMark`) when dose, ratio or water changes. The bloom follows the dose, the rest follows the water. It never re-applies `make()`, because Javier uses a 3× bloom and the recipe says 2×.
- **Ready page** (`vReady`): `status` is `live` with no `startedAt`. "Todo listo" in setup (`toLive`) opens it, "Arrancar" (`startT`) starts the clock, `toSetup` goes back, and "Reiniciar" (`unstart`, before the first pour tap) returns to it. Javier asked for it: the clock must never start from setup.
- **Blind**: while a brew of a bean is not `scored`, `blindNow(beanId)` covers old notes and radars of that bean in the coffee page, the comparison sheet and the brew detail. "Verlas igualmente" uncovers them.
- `vBean` (coffee page) and `recipeSheet` (the same list over setup) share `brewListHtml`.
- The last brew, if it has no rating and is from today or yesterday, asks for one on the home page.
- Three features are **on trial**; Javier will decide later which to keep: (A) `execHtml`, one execution line per brew, measured against his own median (`execBase`), not against the plan; (B) `useBrew` with `data-done`, which copies the plan as executed (`planAsDone`) and is offered only when `diverged(b)`; (C) `paramTable`, the mean rating per value of grind, ratio, dose and temperature, one brewing method at a time.
- `vRank` (Cafés → Ranking) ranks coffees: "media" (all rated cups) and "techo" (mean of the 3 best).
- Ratings given before 2026-12-25 were proposed by Claude from Javier's comments and radars and calibrated with him. For radar-only brews: `20 × mean(sweet, flavour, aroma, aftertaste) − 2.5 × bitter − 6`. Brews with a cold or bad palate were left empty.

## Photos

Beans and equipment can have one photo each. Photos are **not** in `S` and not in `localStorage`:

- Locally they are JPEG data URLs in IndexedDB (`cuaderno-fotos`), mirrored in memory in `FOTOS`. The key comes from the record id (`bean-<id>`, `equip-<id>`), so the JSON has no photo field and no schema change. The app reduces a new photo to 640 px (`fotoFromFile`). For a record that already exists, a photo is saved the moment it is picked, without "Guardar"; for a new record (no id yet) it waits in `_foto` until the form is saved (`fotoCommit`).
- In the cloud they are in a **second** secret Gist, "Cuaderno — fotos", one text file per photo (`bean-<id>.txt`). They are separate from the data Gist because every Gist API response carries the content of all files, so a data push would download every photo.
- `fotoSync()` uploads what is pending (`cuaderno-fotos-pend` in `localStorage`), then downloads what is missing. It reads the light Gist list first (file names and sizes, no content) and requests the full Gist only when a file is missing locally. The full response truncates content once the total passes about 1 MB, so each file goes through `gistFileText()`.
- The bean picker (`beanField`, `beanSheet`) replaces the bean `<select>`. It must not show bag notes or scores (blind tasting).
- A paste-JSON backup does not contain photos.

## Repository Layout

- The repo is **public**. Personal app data goes only in `backups/` (gitignored). `backups/LEEME.md` explains how to take a backup and restore a Gist revision.
- `cuaderno-ios/` is a separate git repo (`Leaniz/cuaderno-ios`, a native app scaffold), excluded through `.git/info/exclude`. It is not part of the PWA.

## Deployment

GitHub Pages from `main` branch. Every push to `main` auto-deploys to `https://leaniz.github.io/cuaderno/`.

```
git add -A && git commit -m "..." && git push
```

That's the entire deploy process. Wait ~60s for Pages to build.

A push to `main` **is** a release. To push work without publishing it, commit to a version branch (e.g. `v5.4`) and merge it into `main` when Javier says to publish. Prototype a UI change first in `proto/index.html` (a local copy, excluded through `.git/info/exclude`, served with `python3 -m http.server` and loaded with a backup through `proto/load.html`), so Javier can try it before it goes into `index.html`.

## After Editing index.html

1. Bump `APP_VERSION` in the script (search for `const APP_VERSION=`)
2. Bump `CACHE` version in `sw.js` (e.g., `cuaderno-v3` → `cuaderno-v4`)
3. Commit and push

If you forget to bump the SW cache, users won't get the update until the browser happens to check (up to 24h). The version bump is what triggers the "Nueva versión disponible" banner.

## Key Conventions

- All UI text is in **Spanish** (the user is Spanish-speaking)
- Scores are 0–1 in 0.1 steps, displayed with comma decimal (`0,6` not `0.6`)
- The radar enforces **blind scoring**: previous radars and bag notes are hidden until the user saves
- `armed()` is a double-tap confirmation pattern (replacement for `confirm()` which is blocked in some contexts)
- The app must work **offline** — the timer runs mid-brew with no network. Never add external CDN dependencies.
- Keep it a **single HTML file** with inline everything. No external CSS, no external JS, no imports.

## Sync

Cloud backup uses GitHub Gist API. The app stores a personal access token (Gist-scoped) and a Gist ID in `cuaderno-sync` localStorage key. On connect, it searches for an existing "Cuaderno" Gist before creating a new one.

Saving a brew (`saveScores`, `saveQuick`, `saveDetail`) fires `autoPush()`, which pushes to the Gist in the background. So do a saved or deleted coffee or equipment item, a deleted brew, and a finished bag (`beanFinish`, `beanEmpty`). A manual grinder click (`grindAdj`) uses `autoPushSoon()`, one push 4 s after the last click. It's a no-op when no token is stored. `syncPush(true)` is the auto variant: it records the failure in `ui.syncErr` so the just-saved screen can offer a retry instead of silently losing the push. Push still overwrites — it never merges. `syncPull` also overwrites the local data. The Gist API cuts a file's `content` at 1 MB, so `syncPull` reads through `gistFileText()`, which falls back to the file's `raw_url`.

## Owner

Javier — uses this daily for V60/AeroPress brews. This repo is the production version. The original artifact version at `/Users/javier/Documents/Cafe/output/tools/cuaderno-brew-app.html` is from July 2026 and far behind; do not copy from it.
