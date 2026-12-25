# AUDIO.TapeDelay

> 📼 **Tape Delay & Echo** — a Launch Pad pointer. This folder holds a `display.json` and its wiki: no page and no code.
> Its tile opens **AUDIO.Sampler**, the home of the four tape-echo send buses.

---

## 🧩 Architectural Role
* **Family**: AUDIO — `PODS/POD.THIN/Softapps/AUDIO/`
* **Launch Pad**: group `Pipeline`, sub-group `01 · Event` (`display.json`).
* **The tile**: `display.json` says `"app": "APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/tapedelay"`, a portal address with the Sampler's deep link. `place_app()` in
  `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py` carries a portal-path `app` onto the tile, and the Launch Pad frames it
  (`OS.projectAppUrl`, `OS/Apps/Project/mount-project-app/`). It is the same pointer form `AUDIO.reader` uses; a folder that
  points at an OS **window** says `"route"` instead (`HARDWARE.Bluetooth`), or has no manifest and is named by the OS
  display's `"launcher"` (`CAPTURE.Extractor`, `HARDWARE.BareMetal`). The Sampler has no OS window, so the page address is the stable
  name for it. The `#/tapedelay` fragment is one of the Sampler's declared deep links (`exports.json` `bundles.app.deepLinks`, `libControl/App/oaDeepLink.js`, AUDIO.Sampler `d7d879b`), so the tile opens that view.

Until 2026-10-30 this folder carried an `index.html`: a placeholder page ("Not built here yet") with its own copy of the palette tokens and a sibling link `../AUDIO.Sampler/`.
The 2026-10-30 architecture audit replaced it with this pointer. The page is at commit `0c13890` (`git show 0c13890:index.html`);
restoring it, or building a real page here, is a matter of adding `index.html` and pointing `app` at it.

---

## Change it
* **The tile**: edit `display.json`. The walker reads `name`, `icon`, `description`, `group`, `subGroup`, `stage` and `app`;
  nothing else is written there. Then regenerate the Launch Pad snapshot
  (`python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py`; `--check` reports drift without writing).
* **The four tape-echo send buses**: edit `AUDIO.Sampler/libControl/Effects/TapeDelay/` and run that repo's `./build.sh` (its tests gate the build).
* **Bus, ports, config**: none. Nothing here publishes, subscribes, listens or reads a config file.

## 📦 Where the code is (in AUDIO.Sampler)
The working code is in `AUDIO.Sampler/libControl/Effects/TapeDelay/`:

  * `oaTapeDelay.js` — four shared tape-echo send buses modelled on a three-head tape echo: a circular buffer is the tape, an LFO on the head distance is wow and flutter, the feedback runs through a soft clipper. DSP in an AudioWorklet with a native-node fallback; output is wet only and can feed the reverb buses.
  * `oaTapeDelayPresets.js` — the presets, including the 1:2 head spread named "Ping Pong".
  * `TapeDelayEditor.jsx` — the faceplate.

The Sampler's `build.mjs` compiles them into `dist/app.js` (all three files), `dist/fx.js` (the two engines) and `dist/gui.js` (the faceplate). Edit them there and run that
repository's `./build.sh`; nothing in this repository builds or loads them.

This repository never held source: its history is the initial commit, the template README, a restructure chore and the display.json path fix.

---

## 🏛 Philosophy
* **One source, no copies.** The code for the four tape-echo send buses is kept once, in AUDIO.Sampler. This folder carries no copy of code and no copy of
  the palette, so there is nothing here to drift.
* **A pointer, not a placeholder.** A tile that opens a notice is a dead end; this one opens the app that does the work.
* **Kept by design: two tiles, one app.** The Launch Pad shows this tile where people look for this feature and
  the Sampler's own tile beside it. Both open the one Sampler page, so the duplicate is a name, not a copy.

Detail: [`Documentation/🏛Philosophy/PRINCIPLES.md`](Documentation/%F0%9F%8F%9BPhilosophy/PRINCIPLES.md).

**Remote repository**: https://github.com/LikeDotAudio/APK.softapp.AUDIO.TapeDelay.git — a submodule of the monorepo.

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).

## Manual and references
* [User manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md)
* [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md)
* [Character of the code](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md)
* [Development ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-11-12 00:15 EST — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
