# Manual — Tape Delay & Echo

This manual uses ASD-STE100 Simplified Technical English.

## Purpose
You set four tape echo send buses. The tile `Tape Delay & Echo` opens the Sampler on this view. The code is in `AUDIO.Sampler`.

![Tape echo faceplate over the mixer](../%F0%9F%93%B8Shots/tapedelay.png)

*The deep link opens delay unit 1 over the mixer.*

## Before you start
* Use a current Chrome or Edge browser. 
* Open the portal that serves `APK:Softapps`. A plain `file://` page does not work.

## Start
1. Open the Launch Pad.
2. Select the tile `Tape Delay & Echo`.
3. Wait for the Sampler to show the view.

You can also open this address directly: `APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/tapedelay`.

## Screen
The faceplate has two head selectors (L and R), Intensity, Tape Drive, Wow Rate, Flutter, Tape Age, two reverb sends and a Machine list.

## Operation
**WARNING:** Intensity above 100 % makes the echo grow. Lower the volume before you set it high.

1. Open the tile.
2. Turn **HEAD L** and **HEAD R** to set the echo times.
3. Turn a head selector to a number to lock it to the tempo.
4. Set **INTENSITY** for the number of repeats.
5. Set **TAPE DRIVE** for saturation.
6. Set **TAPE AGE** to darken the repeats.
7. Choose a setting from the **Machine** list.
8. Raise the send knobs D1 to D4 on a mixer strip to feed a delay.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| No echo | All sends for this unit are at zero | Raise a D1 to D4 knob on a strip. |
| The echo never stops | Intensity is above 100 % | Lower Intensity, or select **Close** and lower it on the strip. |
| A head time does not change | The head is locked to the tempo | Set the selector to FREE. |
| The tile is not on the Launch Pad | The portal serves an old image copy | Rebuild `WEB.OsApi` and `WEB.Frontend-Assets` with `up-stack.sh`, then reload. |
| The tile opens a folder, not the panel | `display.json` has no `app` value | Restore the `app` line and run `build_os_manifests.py`. |

## Limits
* There are four units, DLY 1 to DLY 4.
* Head times are from 10 ms to 2 s.
* The output is wet only.
* This repository holds no code. Changes to the panel go into `AUDIO.Sampler`.
* The view opens in your browser only. Your settings stay in that browser.
