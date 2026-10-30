# Principles — AUDIO.TapeDelay

A Launch Pad entry with no code of its own; the working code is `AUDIO.Sampler/libControl/Effects/TapeDelay/`. Ecosystem rules live in the APK.audio root's `Documentation/🏛Philosophy/` (the Soft Apps laws are in `Soft Apps/`).

| Principle | Kept by |
|---|---|
| **A folder with a `display.json` is an app.** The entry ("Tape Delay & Echo", `id: TapeDelay`, group `Pipeline` / `01 · Event`) exists because the manifest exists. | `display.json` |
| **One home for the engine; a copy is a fork.** No source is kept here; the Sampler builds and ships it. Copies that once sat in `src/` were removed because a copy nothing loads drifts. | `../AUDIO.Sampler/libControl/Effects/TapeDelay/`, `../AUDIO.Sampler/build.mjs` |
| **No machinery.** The page is static HTML with inline styles and no `<script>`: nothing to build, nothing to break. | `index.html` |

## Where it falls short
- The Launch Pad entry opens an empty frame: `index.html` loads none of the Sampler code its `display.json` description names.
- `index.html` links `../../APK:FrontEnd/styles/apkos.css`; no `apkos.css` exists in the tree, so the request 404s.
- `display.json` declares `topic: APK.audio/Gui/Display/TapeDelay`; nothing publishes or subscribes to it.
