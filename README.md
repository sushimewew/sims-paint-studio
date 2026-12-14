# Sims Paint Studio

Paint your own artwork in a desktop studio and have your Sim put it on a real in-game painting in The Sims 4.

Sims Paint Studio has two parts: a script mod with an Artist's Easel for the game, and a small desktop painting app (the "studio"). Click the easel in game, paint in the studio, and the finished picture shows up on your Sim's painting.

**[Download the latest release](../../releases/latest)** (`SimsPaintStudio_v0.9.1.zip`)

## Features

- Small, Medium and Large custom paintings (square, slightly wide, tall)
- Pencil, brush, eraser, fill, colour picker, spray, line, rectangle, ellipse, triangle, text, gradient, select and move tools
- Layers with opacity, lock, merge, duplicate and rename
- Start from any picture on your computer (Fit or Fill to the canvas)
- Gallery of your finished paintings, with autosave
- Your Sim keeps painting in game as normal; the artwork appears after a restart

## Requirements

- **The Sims 4 on PC**, started at least once
- **Base game only.** No expansion, game or stuff packs are needed.
- Tested on game version 1.130.84.1020 (DX11)
- Windows 10 or 11
- Python 3.10 or newer from [python.org](https://www.python.org/downloads/) (tick "Add python.exe to PATH" during install)
- Internet for the first install (it downloads Pillow and pystray)

## Install

1. Download `SimsPaintStudio_v0.9.1.zip` from [Releases](../../releases/latest) and unzip it anywhere, for example Downloads.
2. Double-click **Install.bat**. If Windows asks, choose "Run anyway".
   It copies the mod into `Documents\Electronic Arts\The Sims 4\Mods\SimsPaintStudio`, the studio into `Documents\SimsPaintStudio`, and starts the studio launcher (it also starts with Windows from now on).
3. In The Sims 4, open **Game Options > Other** and turn on **Enable Custom Content and Mods** and **Script Mods Allowed**. Restart the game.

### Installing the mod files by hand

If you'd rather not run the installer, copy the two files from the zip's `Mods\SimsPaintStudio` folder:

- `SPS_Easel.package`
- `SimsPaintStudio_Compiled.ts4script`

into `Documents\Electronic Arts\The Sims 4\Mods\SimsPaintStudio`. Keep them **no more than one subfolder deep** inside Mods, or the game won't load the script. Then turn on Script Mods as in step 3. You'll still need the studio app from the `App` folder to paint.

## How to paint

1. Buy the **Sims Paint Studio - Artist's Easel** in Buy mode.
2. Click the empty easel and choose **Create Custom Painting > Small, Medium or Large**.
3. The studio opens in that canvas shape. Paint, or click **Open** to start from a picture.
4. Click **Finish Painting**. Your Sim keeps painting in game as normal.
5. Quit and restart the game. Your artwork appears on the painting automatically.

## Cheats

Open the cheat console with Ctrl+Shift+C.

| Command | What it does |
| --- | --- |
| `sps.help` | List of commands |
| `sps.pending` | Apply finished artwork now (normally automatic) |
| `sps.abandon` | Release a stuck painting session (your artwork is kept) |

## Updating

Run Install.bat from the new version. It closes the running studio, replaces the app and mod files, and keeps your projects, pictures and in-game artwork.

## Uninstall

- Delete `Documents\Electronic Arts\The Sims 4\Mods\SimsPaintStudio`. The `Artwork` folder inside holds your in-game paintings' images, so paintings that use them will look blank once it's gone.
- Delete the "Sims Paint Studio" shortcut from your Startup folder (Win+R, type `shell:startup`).
- Optional: delete `Documents\SimsPaintStudio` (your projects, PNGs and gallery).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Bugs and ideas

Please open an [issue](../../issues) with your game version, what you did and what happened. A screenshot helps a lot.
