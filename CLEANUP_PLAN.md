# Plumb cleanup plan

Audit of `asmailes/frame-planner` at `9d83486`. No app files were changed.

## What this repo is

The whole app is one file, `index.html` (1,340 lines: about 220 of CSS, 920 of JS, no dependencies, no build, no tests). `move.html` and `vercel.json` support the move from `frameplanner.axlepm.com` to `axlepm.com/plumb`. `.claude/` and `.impeccable/` are design tooling and are excluded from deploys by `.vercelignore`; leave them alone.

**Constraint for every fix below: keep the app in one file.** It is served at `axlepm.com/plumb` (no trailing slash) through a rewrite, so a relative `app.js` or `styles.css` would resolve to the root of a different Vercel project and 404. It must also keep working when opened from `file://`. Reorganise inside `index.html`; do not split it.

Findings marked **(reproduced)** were confirmed in headless Chromium against the current file.

---

## 1. Bugs and edge cases

### B1. An interrupted drag freezes the wall at its current size (reproduced)
- **Severity:** High
- **Location:** `index.html`, `bind()`: the `wall` `pointerdown` handler (line ~1229), the `document` `keydown` handler (~1261), and the `ResizeObserver` (~1279)
- **Problem:** A drag sets `dragging = true` and only clears it in `up`, which listens on the frame element. Anything that redraws the wall mid-drag (an arrow key, Ctrl+Z, Escape, `L`, a second finger touching the wall or another frame) removes that element, so `up` never fires. `dragging` stays true and the `ResizeObserver` stops redrawing, so the wall no longer fits the window after a resize or phone rotation until the page is reloaded.
- **Fix:**
  1. At the top of the `pointerdown` handler add `if (dragging) return;`.
  2. Hoist the drag cleanup into one `end(commitIt)` function and also call it on `lostpointercapture`.
  3. In the `document` `keydown` handler add `if (dragging) return;` as the first line.
  4. In `cloudInit()`, skip the `S = st … render()` replacement while `dragging` (retry after the drag ends).

### B2. Right and middle mouse buttons start a drag (reproduced)
- **Severity:** Medium
- **Location:** `index.html`, `bind()`, `wall` `pointerdown` handler
- **Problem:** The handler never checks the button, so right-clicking a frame moves it and calls `preventDefault()` under the context menu. It is also another route into B1.
- **Fix:** After the frame is selected (`pick(el)`), return early with `if (e.button !== 0 || !e.isPrimary) return;` before `setPointerCapture`.

### B3. One bad value in saved data bricks the app permanently (reproduced)
- **Severity:** High
- **Location:** `index.html`, `fix()` (~478), `artUrl()` (~455), `start()` (~1318)
- **Problem:** `fix()` checks only that `wall` exists and `frames` is an array. A non-string `art` or `wall.photo` throws in `artUrl` (`a.startsWith is not a function`) and a non-string `furn.kind` throws in `renderIdeas`; both leave a blank app, and because the bad state stays in `localStorage` every reload fails the same way. The same path handles cloud state and the old-address handoff.
- **Fix:**
  1. In `fix()`, coerce every field: `wall.w`/`wall.h` to finite numbers clamped to 30–3000 cm (defaults 300/250); `wall.color` must match `/^#[0-9a-f]{6}$/i` else `'#e7ded3'`; `wall.photo` and each `f.art` must be strings else `null`; `furn` gets `on: !!on`, `kind` restricted to the keys of `FURN_SVG` (else `'Sofa'`), numeric `w`/`h`; `gap` and `count` finite and non-negative; each frame gets `placed: !!placed`, `locked: !!locked`, `name: String(name || '').slice(0, 60)`, `mat: !!mat`; drop entries of `frames` that are not objects; make ids unique.
  2. In `artUrl`, start with `if (typeof a !== 'string') return null;`.
  3. In `start()`, wrap the first `render()` in `try/catch`. On failure copy the raw saved string to `wfp.v1.bad`, fall back to `sample()` + `arrange(0)`, render again, and toast "Your saved layout couldn't be opened, so this is a fresh start."

### B4. Frame ids are put into CSS selectors unescaped (reproduced)
- **Severity:** Low
- **Location:** `index.html`: `renderStage()` (~817), `backTo()` (~1054), `inv` click handler (~1207), `pointerdown` handler (~1233)
- **Problem:** `querySelector('.fr[data-id="' + id + '"]')` throws if an id from saved data contains a quote. `uid()` never produces one, so this needs tampered or corrupted data.
- **Fix:** Wrap each interpolated id in `CSS.escape()`. Same for `f.color` in `startEdit()`.

### B5. The edit form can point at a frame that no longer exists
- **Severity:** Medium
- **Location:** `index.html`: `undo()`, `redo()`, `clearAll` handler, the "Try this" handler in `renderIdeas()`, `cloudInit()`; consumer is the `nAdd` handler (~1169)
- **Problem:** `edit` and `sel` live outside `S`. Only `undo()` and the inventory delete clean them up. If the frame being edited disappears another way (redo, "Clear and start my own", "Try this", cloud replace), "Save changes" does nothing but still toasts "Frame updated".
- **Fix:** At the top of `render()` add `if (sel && !byId(sel)) sel = null; if (edit && !byId(edit)) resetForm();`. Remove the now-redundant check in `undo()`. In the `nAdd` edit branch, toast only if the frame was found.

### B6. A second tab silently overwrites the first
- **Severity:** Medium
- **Location:** `index.html`, `saveLocal()` / `start()`
- **Problem:** Nothing listens for `storage` events, so with the tool open in two tabs the last one to make a change replaces the other tab's work.
- **Fix:** In `start()` add a `storage` listener for `KEY`. If the incoming state passes `fix()` and has a larger `t` than `S.t`, and no drag is in progress, adopt it (`S = st; hist = []; fut = []; render()`) and toast "Updated from another tab".

### B7. Furniture and photo walls can end up with impossible sizes
- **Severity:** Low
- **Location:** `index.html`: `keepIn()` (~1282), the `wPhoto` handler (~1131), `wW`/`wH` handlers (~1114)
- **Problem:** `keepIn()` clamps furniture width but not height, so shrinking the wall can leave furniture taller than the wall. A panoramic photo sets `wall.h` with no minimum, and wall width has no maximum (typing `1e9` produces a 150-million-pixel element).
- **Fix:** In `keepIn()`, clamp `S.wall.w` and `S.wall.h` to 30–3000 cm and `S.furn.h` to `Math.max(5, S.wall.h - 20)`. Call it from the photo handler after setting the height (it already is; the clamp just needs to exist).

### B8. Clamped inputs keep showing what was typed
- **Severity:** Low
- **Location:** `index.html`: `renderWallForm()` `set` helper (~989), `aGap` handler (~1095)
- **Problem:** The render skips a field that has focus, so after pressing Enter on a value that was clamped (wall width 5, furniture wider than the wall, negative gap) the field shows the typed number while the state holds another.
- **Fix:** In the `wW`, `wH`, `fW`, `fH` and `aGap` change handlers, write the normalised value back after `change()`, the way `typedPos` already does (`e.target.value = num(…)`).

### B9. Nudge step is finer than the display in centimetres
- **Severity:** Low
- **Location:** `index.html`: `num()` (~435), keydown handler (~1272)
- **Problem:** Arrow keys move 0.5 cm but `num()` rounds centimetres to whole numbers, so every other key press shows no change in the position fields or hanging list.
- **Fix:** Change the centimetre step to 1 (5 with Shift).

### B10. Colours break completely on browsers without `light-dark()`
- **Severity:** Medium
- **Location:** `index.html`, `:root` rule (line 12) and `--ax-hot` (line 171), `.axb span` (line 220)
- **Problem:** Every colour token is a `light-dark()` value. Safari before 17.5 and Chrome before 123 drop the whole declaration, leaving no background, text or border colours.
- **Fix:** Declare the light values as plain custom properties in `:root`, then repeat the block with the dark values inside `@media (prefers-color-scheme: dark)`. Remove `light-dark()` entirely.

---

## 2. Dead code and bloat

### D1. Claude-artifact cloud code never runs on the deployed site
- **Severity:** Medium
- **Location:** `index.html`: `cloudInit()`, `flush()`, `stripLocal()`, globals `db`/`docRef`/`assets`/`cloudOk`/`cloudBusy`/`cloudDirty`/`cloudTimer`, the `assets` branch of `storeImage()`, the `/_blob/` and `https://` cases in `artUrl()`, the `hot` hooks in `start()` and the last line of the script, and `<meta name="claude:search">`
- **Problem:** All of it depends on `window.claude`, which only exists inside a Claude artifact. On Vercel it is about 60 lines of unreachable code, and it has its own bug: `flush()` clears `cloudDirty` before the write and never restores it on failure, so a failed cloud save is not retried.
- **Fix:** **Owner decision needed first.** If the tool is no longer published as a Claude artifact, delete everything listed and reduce `artUrl` to `gen:` and `data:image/` only. If it is still published, keep it and fix `flush()` by setting `cloudDirty = true` in the `catch` and retrying with `setTimeout(flush, 5000)`.

### D2. Dead CSS
- **Severity:** Low
- **Location:** `index.html`, `<style>`
- **Problem:** Unused or fully overridden rules: `:root[data-theme=…]` (nothing sets `data-theme`); every `.btn` selector (no element has the class); the `h1` rules on lines 18 and 173 (the only `h1` is visually hidden by `.axsr`); the first `header{…}` rule (replaced by `header.axh`); `grid-column:1/-1` on `.axrail`; the second `#selbar{min-height:65px}` rule; and the "AxlePM tokens applied" block (lines 170–190), which re-declares properties already set earlier for the same selectors.
- **Fix:** Delete the unused rules. Fold each override in lines 170–190 into the original rule for that selector and delete the block. Compare screenshots at 1400, 1100, 800 and 390 px wide in light and dark before and after; there must be no visual difference.

### D3. Dead JS
- **Severity:** Low
- **Location:** `index.html` script
- **Problem:** Unused parameter `opts` in `change()`; unused `kind` in the `best()` loop in `snapPos()`; `S.sample` is written in `sample()` and the `clearAll` handler but never read; `S.v` is written and never read.
- **Fix:** Remove `opts`, `kind` and `S.sample`. Keep `S.v` and start using it: in `fix()`, set `s.v = 1` so future migrations have something to check.

### D4. README describes a different deployment
- **Severity:** Low
- **Location:** `README.md`
- **Problem:** It says to host with GitHub Pages. The live site is on Vercel behind `axlepm.com/plumb`, and `move.html`, `vercel.json` and the single-file constraint are undocumented.
- **Fix:** Replace the "Run it" section with: open `index.html` locally; production is Vercel, served at `axlepm.com/plumb`; why the app must stay one file; what `move.html` and the redirects do.

### D5. The old-address handoff has no end date
- **Severity:** Low
- **Location:** `index.html` head script (lines 230–250), `move.html`, the `/plumb/move.html` rewrite in `vercel.json`
- **Problem:** A visitor whose browser never gets a reply from the old address loads the hidden iframe on every visit, forever.
- **Fix:** No code change now. Add a dated `TODO` comment above the script naming a removal date chosen by the owner, and list the three places to delete.

---

## 3. Architecture and coupling

### A1. Image data lives inside the state object
- **Severity:** High
- **Location:** `index.html`: `storeImage()`, `change()`, `commit()`, `undo()`/`redo()`, `saveLocal()`, the `nAdd` and `dup` paths, `thumb()`
- **Problem:** Uploaded images are stored as base64 strings on `S.wall.photo` and `f.art`. Every change stringifies `S` twice for undo and a third time for `localStorage`; up to 80 full copies sit in the undo history; and "How many: 30" or Duplicate copies the same image into every frame. With a wall photo and 15 art frames (3.2 MB of state) one arrow-key nudge takes about 77 ms and the heap passes 100 MB after 20 nudges (reproduced). `localStorage` holds roughly 5 MB and is now shared with every other tool on `axlepm.com`, so users hit "storage is full" after a handful of images, after which every change re-runs the binary search in `saveLocal()`.
- **Fix:**
  1. Add an in-memory `IMG = new Map()` (id → data URL) and an IndexedDB store `plumb-img` (key id, value Blob). Add helpers `imgPut(dataUrlOrBlob) → 'img:' + id`, `imgUrl(ref)`, `imgLoadAll()`.
  2. `storeImage()` returns an `img:<id>` reference. `artUrl()` resolves `img:` through `IMG`.
  3. In `start()`, `await imgLoadAll()` before the first render. Migrate once: for any `data:` URL found in a loaded state, call `imgPut` and replace it with the reference, then save.
  4. After each `persist()`, delete IndexedDB entries not referenced by `S` or by any snapshot in `hist`/`fut`.
  5. If IndexedDB is unavailable, keep `data:` URLs in `S` as today, so the existing quota fallback in `saveLocal()` still applies.
  6. Leave `stripLocal()` (if D1 keeps the cloud code) stripping `img:` references as it strips `data:` ones.

### A2. Every change redraws all four panels
- **Severity:** Medium
- **Location:** `index.html`, `render()` (~1005), `goTab()` (~880)
- **Problem:** `render()` rebuilds the inventory, hanging list and Ideas tab (which runs the gallery layout four times for previews) on every nudge, even though three of the four panels are hidden.
- **Fix:** In `render()`, always call `renderUnits`, `renderStage`, `renderSel`, `renderTabs`, then only the renderer for `ui.tab` (`wall` → `renderWallForm`; `frames` → `renderInv` + `renderSizeSelect(false)`; `arrange` → `renderArrange`; `ideas` → `renderIdeas`). Call the same per-tab renderer from `goTab()`. `renderStage` reads nothing produced by the other renderers, so this is safe once A3 is done.

### A3. A render function changes state
- **Severity:** Medium
- **Location:** `index.html`, `renderArrange()` (~893)
- **Problem:** `S.count = clamp(S.count, 1, n)` runs during render, outside `change()`, so the saved state and undo snapshots can disagree with what is on screen, and it blocks A2.
- **Fix:** Move the clamp into a `normalize()` function called at the end of `change()` (before the before/after comparison), in `undo()`/`redo()`, and in `start()`. `renderArrange` then only reads.

### A4. A view setting is in the undo history
- **Severity:** Low
- **Location:** `index.html`, `tSnap` handler (~1085), `S.snap`
- **Problem:** Toggling Snap goes through `change()`, so it adds an undo step and clears the redo stack.
- **Fix:** Move `snap` to `ui` (persisted with `saveUi()`), read `ui.snap` in the drag handler and `renderStage`, and in `fix()` carry an existing `s.snap === false` over to `ui.snap` once.

### A5. Repeated logic
- **Severity:** Low
- **Location:** `index.html`, throughout the script
- **Problem:** The same operations are written out several times with small differences.
- **Fix:** Extract and use everywhere:
  - `clampIn(f)`: the `f.x = clamp(f.x, 0, S.wall.w - f.w)` pair (8 places; only `keepIn` guards a negative upper bound).
  - `putUp(f) → clash`: the `freeSpot` + assign + `placed = true` sequence (`nAdd`, inventory `place`, inventory `lock`).
  - `takeDown(f)`: `placed = false; locked = false` (`sOff`, inventory `place`; the Delete key should use it too).
  - `placedSorted()`: the filtered, sorted list in `renderArrange` and the `copyHang` handler.
  - `TABS = ['wall','frames','arrange','ideas']`: declared in `renderTabs` and again in the tab `keydown` handler.
  - `ICON.lock` for the lock badge in `buildFrame` (the SVG is duplicated at a different size).
  - One `UNIT = {in:{…}, cm:{…}}` table for the scattered `S.unit === 'in' ? … : …` constants (`LIFT`, `EYE`, the Ideas figures, nudge step, default size, minimum frame size).
  - Bind `blankA`, `useFit` and the `[data-pk]` buttons once in `bind()` by delegation instead of reassigning `onclick` on every render.

---

## 4. Security and performance

No injection path was found: every user string reaching `innerHTML` goes through `esc()`, the `postMessage` handoff checks both origin and source, and `move.html` posts only to `https://axlepm.com`.

### S1. No security headers
- **Severity:** Low
- **Location:** `vercel.json`
- **Problem:** There is no `headers` block, so the page can be framed by any site and sends no `nosniff` or referrer policy.
- **Fix:** Add a `headers` entry for `/(.*)` with `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin` and `Content-Security-Policy: frame-ancestors 'self' https://axlepm.com`. Verify afterwards that the old-address handoff iframe still loads on `axlepm.com/plumb`. Do not add a script CSP; the app is inline by design.

### S2. Stored state can load images from any HTTPS host
- **Severity:** Low
- **Location:** `index.html`, `artUrl()` (~458)
- **Problem:** Any `https://` URL in saved state is used as a background image. It only matters for tampered storage, but there is no reason to allow it once D1 is settled.
- **Fix:** Covered by D1 (drop the `https://` case) or, if cloud stays, restrict to the asset host returned by `assets.upload`.

### S3. Storage is written synchronously on every keystroke
- **Severity:** Medium
- **Location:** `index.html`, `persist()` (~519)
- **Problem:** Each arrow-key nudge does a full `JSON.stringify` and `localStorage.setItem` on the main thread. A1 removes most of the weight; this removes the rest.
- **Fix:** Debounce `saveLocal()` by 250 ms inside `persist()`, and flush immediately on `pagehide` and on `visibilitychange` when the page becomes hidden. Keep `S.t = Date.now()` synchronous.

### S4. Shared scripts fail noisily off `axlepm.com`
- **Severity:** Low
- **Location:** `index.html`, lines 252 and 254
- **Problem:** `/updates.js` exists only on `axlepm.com`. On the old host it is redirected to an HTML page and throws a syntax error; from `file://` both it and the analytics script 404.
- **Fix:** Replace the two static tags with a small inline script that appends them only when `location.origin === 'https://axlepm.com'`.

---

## Execution checklist

Work on one commit at a time. After each, open `index.html` in a browser and check: first load shows the sample wall; drag, nudge, lock, turn, undo/redo; add/edit/delete a frame with an image; all three arrange styles; "Try this" on the Ideas tab; reload restores the layout; layout at 1400 px and 390 px.

**Commit 1: Fix drag and input bugs**
- [ ] B1: `dragging` guard on `pointerdown` and `keydown`, shared `end()` cleanup, `lostpointercapture`
- [ ] B2: primary-button check
- [ ] B5: stale `sel`/`edit` cleanup in `render()`
- [ ] B7: wall and furniture clamps in `keepIn()`
- [ ] B8: write normalised values back to inputs
- [ ] B9: 1 cm nudge step

**Commit 2: Harden saved-state loading**
- [ ] B3: full coercion in `fix()`, type guard in `artUrl`, `try/catch` fallback in `start()` with `wfp.v1.bad` backup
- [ ] B4: `CSS.escape` on interpolated ids
- [ ] B6: `storage` listener for other tabs
- [ ] D3: start writing `s.v = 1` in `fix()`

**Commit 3: Colour fallback**
- [ ] B10: replace `light-dark()` with plain tokens plus a `prefers-color-scheme: dark` block; confirm both themes look unchanged

**Commit 4: Remove dead code**
- [ ] D2: dead and duplicated CSS, with before/after screenshots
- [ ] D3: `opts`, `kind`, `S.sample`
- [ ] D1: **only after the owner answers.** Either delete the cloud and hot-reload code, or keep it and fix the `flush()` retry
- [ ] S2: narrow `artUrl()` to match the D1 outcome

**Commit 5: Deduplicate helpers** (no behaviour change)
- [ ] A5: `clampIn`, `putUp`, `takeDown`, `placedSorted`, `TABS`, `ICON.lock`, `UNIT` table, delegated handlers

**Commit 6: State and render refactor**
- [ ] A3: `normalize()` replaces the clamp inside `renderArrange`
- [ ] A4: move `snap` into `ui`
- [ ] A2: render only the active tab
- [ ] S3: debounced save with `pagehide`/`visibilitychange` flush

**Commit 7: Move images out of state**
- [ ] A1: `IMG` map + IndexedDB store, `img:` references, one-time migration of existing `data:` URLs, orphan cleanup, fallback when IndexedDB is unavailable
- [ ] Re-measure: a nudge with a wall photo and 15 art frames should take under 10 ms, and saved `wfp.v1` should be a few KB

**Commit 8: Hosting and docs**
- [ ] S1: security headers in `vercel.json`; verify the handoff iframe on a preview deployment
- [ ] S4: load `/updates.js` and analytics only on `axlepm.com`
- [ ] D4: rewrite the README "Run it" section
- [ ] D5: dated removal note on the handoff script
