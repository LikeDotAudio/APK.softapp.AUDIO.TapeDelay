# Delivery — AUDIO.TapeDelay

## Build and test
Nothing to build: two static files. No tests and no CI workflow in this repo. `.apk.scripts/smoke.py` (root) checks that HEAD is on origin and that the live page answers — see [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md).

## Where it lands
- **apk.audio** — `https://apk.audio/APK:Softapps/AUDIO/AUDIO.TapeDelay/index.html`. The APK.audio root's `.github/workflows/ci.yml` runs on a push to the root's `main`, checks out submodules and uploads the Softapps tree over FTPS with `PODS/POD.THIN/WEB.Frontend-Assets/.apk.scripts/deploy.py` (`.md` and `.py` files are excluded). This repo reaches that run only through a submodule bump in the root (`.apk.scripts/deploy_all.py` pushes and bumps).
- **A node** — the whole Softapps tree is copied into the WEB.Frontend-Assets image (`/srv/www/Softapps`) and the Storage-Portal image (`DATABASE.server.SQL`, `:8080/Softapps/`). After an edit: `up-stack.sh WEB.Frontend-Assets` and `up-stack.sh DATABASE.server.SQL`.

## Not automated
The submodule bump in the root and the node image rebuilds. Nothing checks that the page shows anything (it shows an empty frame).

Repository: `https://github.com/LikeDotAudio/APK.softapp.AUDIO.TapeDelay.git` (branch `main`).
