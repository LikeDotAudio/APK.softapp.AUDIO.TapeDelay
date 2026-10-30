# AUDIO.TapeDelay

> 📼 **Tape Delay & Echo** — a placeholder page in the APK.audio Softapps suite. It declares itself to
> the Launch Pad and draws an empty frame; the tape echo a person plays through in the Sampler is real, and it lives in
> [`AUDIO.Sampler`](../AUDIO.Sampler/), not here.

---

## 🧩 Architectural Role
* **Family**: AUDIO — `PODS/POD.THIN/Softapps/AUDIO/`
* **Category**: Launch Pad group `Pipeline`, sub-group `01 · Event` (`display.json`), `kind: "web"`, `class: "execution"`
* **Pipeline Stage**: EVENT (the `01 · Event` sub-group)

---

## ⚙️ Repository Overview
An independent Git repository, registered as a submodule of APK.audio at
`PODS/POD.THIN/Softapps/AUDIO/AUDIO.TapeDelay`. It holds three things:

* `display.json` — the manifest the APK:OS Launch Pad reads (`id: "TapeDelay"`).
* `index.html` — a header ("Tape Delay & Echo") over an empty `#app-viewport`. It loads **no script**.
* `Documentation/` — this repository's notes.

### 📦 Where the code is
The working code is in `AUDIO.Sampler/libControl/Effects/TapeDelay/`:

  * `oaTapeDelay.js` — four shared tape-echo send buses modelled on a three-head tape echo: a circular buffer is the tape, an LFO on the head distance is wow and flutter, the feedback runs through a soft clipper. DSP in an AudioWorklet with a native-node fallback; output is wet only and can feed the reverb buses.
  * `oaTapeDelayPresets.js` — the presets, including the 1:2 head spread named "Ping Pong".
  * `TapeDelayEditor.jsx` — the faceplate.

The Sampler's `build.mjs` compiles them into `dist/app.js` (all three files), `dist/fx.js` (the two engines) and `dist/gui.js` (the faceplate). Edit them there and run that
repository's `./build.sh`; nothing in this repository builds or loads them.

This repository never held source: its history is the initial commit, the template README, a restructure chore and the display.json path fix.

The display.json description names `oaTapeDelay`, wow/flutter and ping-pong; all are real, and all are in the Sampler, not here.

---

## 🚀 Usage & Integration
* **Web Portal Entry**: `APK:Softapps/AUDIO/AUDIO.TapeDelay/index.html` — served by the portal at
  `/APK:Softapps/AUDIO/AUDIO.TapeDelay/index.html`. It draws the header and nothing else.
* **Bus**: `display.json` declares `topic: "APK.audio/Gui/Display/TapeDelay"`. This repository publishes and subscribes to nothing.
* **Build / run / test**: none. It is static HTML; open `index.html` in a browser.
* **Remote Repository**: https://github.com/LikeDotAudio/APK.softapp.AUDIO.TapeDelay.git (branch `main`)

---

## 🏛 Philosophy
What this repository does, and where it shows:

* **It declares itself and nothing else.** A folder with a `display.json` is an application the
  Launch Pad lists (Soft Apps law 1); this one's `index.html` has no `<script>`, so the entry is a
  name, an icon and a frame. — `display.json`, `index.html`
* **One home for the engine; a copy is a fork.** The DSP and the panel are kept once, in the
  Sampler, and reached from there by the Sampler's own page and by APK:OS's sound pages (which load
  `AUDIO.Sampler/dist/*.js`). This repository carries no second copy. — `../AUDIO.Sampler/libControl/Effects/TapeDelay/`,
  `../AUDIO.Sampler/build.mjs` (the `dist/fx.js` comment: "a copy is a fork")
* **Where it does not hold:** the page links `../../APK:FrontEnd/styles/apkos.css`, which resolves
  to `/APK:Softapps/APK:FrontEnd/styles/apkos.css` on the portal, and no `apkos.css` exists anywhere
  in the tree — the page draws with its inline `<style>` only. — `index.html`

---

## 📚 Documentation
See [`Documentation/README.md`](Documentation/README.md).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 2/2 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
