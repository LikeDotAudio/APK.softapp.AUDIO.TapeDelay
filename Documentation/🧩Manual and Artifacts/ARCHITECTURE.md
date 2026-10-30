# Architecture — AUDIO.TapeDelay

## Use
Open **Tape Delay & Echo** from the APK:OS Launch Pad, or `APK:Softapps/AUDIO/AUDIO.TapeDelay/index.html` on any portal (`/APK:Softapps/AUDIO/AUDIO.TapeDelay/index.html`). It shows a header ("Tape Delay & Echo") over an empty `<main id="app-viewport">`. To use the tool the entry is named for, open **AUDIO.Sampler**.

## Files
| File | Role |
|---|---|
| `display.json` | Manifest the Launch Pad reads: `id`, name, icon, group, `kind: web`, `app` path, declared topic `APK.audio/Gui/Display/TapeDelay`. |
| `index.html` | Static frame: inline `<style>`, one link to a missing `apkos.css`, no script, no audio context, no bus. |
| `Documentation/` | This wiki. |

## Where the code is
`AUDIO.Sampler/libControl/Effects/TapeDelay/`: `oaTapeDelay.js` (the four tape-echo send buses, AudioWorklet with a native fallback), `oaTapeDelayPresets.js`, `TapeDelayEditor.jsx` (faceplate). The Sampler's `build.mjs` compiles it into `dist/app.js`, `dist/fx.js` (the engines) and `dist/gui.js` (the faceplate); APK:OS sound pages load those bundles. Edit there and run that repo's `./build.sh` — nothing in this repository builds, loads or tests it.

## Data flow
None: no input is read, nothing is stored, nothing is sent.
