# Development ideas — AUDIO.TapeDelay

These ideas are visible in the files and the history. This page is not a plan. Roadmap items are only in the root `roadmap.htm`.

## Machines boot different
The four units start from different factory settings, so no unit is a fourth copy of another (`AUDIO.Sampler/libControl/Effects/TapeDelay/oaTapeDelay.js:52`).

## Parameters are data
One table drives the panel, the limits and the display text (`AUDIO.Sampler/libControl/Effects/TapeDelay/oaTapeDelay.js:40`).

## The pointer can reverse
Add an `index.html` here and point `app` at it. Then the tile opens this repository. Nothing in the Launch Pad code needs a change.

## Why the code did not move here
The Sampler compiles all its panels into one bundle and tests that bundle. A separate repository for one panel needs a versioned module boundary. Nothing needs that boundary yet.
