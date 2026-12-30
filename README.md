# Quake III FluidU1

> **FluidU1 1.3.8 · Compatibility check**  
> The v0.1.0-lab ZIP matches the 1.3.8 Games profile. We compared the manifest and every file listed in the firmware’s checksum table. Use the Arena Demo ZIP for the USB install. The engine sources are for rebuilding. Earlier gameplay results were measured on previous builds. We have not run this package on a printer with 1.3.8 yet.

After Doom and Doom II, I wanted to see Quake III Arena running on the same little printer display. I tested the original demo on the Snapmaker U1, including a match against Sarge. The USB package has the demo’s four maps, the ARM64 engine and the graphics wrapper.

**[Download Quake III Arena Demo for FluidU1](https://github.com/AlphaStudioDE/Quake-III-Fluid-U1/releases/tag/v0.1.0-lab)**

**[USB package · v0.1.0-lab](https://github.com/AlphaStudioDE/Quake-III-Fluid-U1/releases/download/v0.1.0-lab/Quake-III-Arena-Demo-Fluid-U1-v0.1.0-lab.zip)** · [Verify the download and check compatibility](LAUNCH-CHECK.md)

## Using the portable FluidU1 Games launcher

On a build with the Games adapter, open **FluidU1 Labs → Games → Add game**, select **Quake III Arena**, then choose **Use this folder**. Play from USB with the drive connected or choose **Copy to printer** with at least 1 GiB free beyond the package size. Copying will stop if a local installation already exists.

Keep demoq3/ even if you also add your own baseq3/ folder. Keep the original `fluid-game.json` and runtime files together. If the folder is missing from Games, check that your FluidU1 build includes the matching **v0.1.0-lab** profile. Editing the manifest or mixing files from different releases can prevent launch.

**Tested on a Snapmaker U1** — The bundled demo reached the LCD. Retail files still need a separate check. We launched the adapter directly from internal test storage with sound muted and verified FluidU1 returned after a timed stop. USB selection from the touchscreen and normal controller exit remain to be checked on the integrated build.

## Play from a USB drive

1. Extract the ZIP and copy the **`Quake III Arena`** folder to the root of your flash drive.
2. Connect the drive and a USB controller. With the printer idle, open **FluidU1 Labs → Games → Add game → Quake III Arena → Use this folder → Play from USB**.
3. Open **Quake III Arena** from Games and select **Single Player**. Hold **Start + L1 + R1** for about one second to return to FluidU1.

You need a [FluidU1](https://github.com/jarczakpawel/fluid-u1) build with **portable USB Games support**, the **Mali runtime** and **Root Access** enabled. Keep the drive connected during gameplay.

### Controller

| Input | Action |
| --- | --- |
| D-pad | Navigate menus |
| Bottom / right face button | Confirm / go back in menus |
| Left / right stick | Move / look |
| R2 / bottom face button | Fire / jump |
| L1 / R1 | Previous / next weapon |
| Start | Open the game menu |

### Optional full game data

The demo is ready to launch. To use the full game, find your own Quake III Arena installation on your PC. In Steam, open **Manage → Browse local files**. In GOG GALAXY, open **Manage installation → Show folder**. Copy the entire **`baseq3`** folder with its `pak*.pk3` files to **`Quake III Arena/baseq3/`** on the drive. The launcher prefers that folder when it contains `pak0.pk3`. The full retail data path has yet to be verified on a physical U1. [ioquake3 player’s guide](https://ioquake3.org/help/players-guide/)

```text
USB/
└── Quake III Arena/
    ├── fluid-game.json
    ├── bin/game
    ├── cores/
    ├── lib/
    ├── demoq3/       included demo and compatibility data
    └── baseq3/      optional full game data from your copy
```

## Captured on the Snapmaker U1

<img src="screenshots/menu.png" width="480" height="320" alt="The Quake III Arena main menu captured on the Snapmaker U1">

*The original demo’s main menu at 480 × 320.*

<img src="screenshots/arena-sarge.png" width="480" height="320" alt="A first-person match against Sarge on the q3dm1 arena">

*A match against Sarge on `q3dm1`, rendered on the printer’s Mali-G52.*

<img src="screenshots/match-hud.png" width="480" height="320" alt="A second gameplay frame from the Quake III Arena demo on the Snapmaker U1">

*The scoreboard after Sarge scores the first frag.*

The menu test wrote 900 frames to the LCD at **45.03 FPS**. Total CPU usage averaged **8.4%** over a nine-second menu sample, compared with **3.1%** before launch. The bot match and the exit chord were tested with a virtual controller on the physical U1. USB audio playback, a physical controller and launch from a physical flash drive are still to be checked. The test used a temporarily staged portable runtime and FluidU1 returned after exit.

— Damian Borkowski

Thanks to Paweł Jarczak and the FluidU1 team, id Software, and the contributors to [vitaQuake III](https://github.com/libretro/vitaquake3), [ioquake3](https://github.com/ioquake/ioq3), and [GL4ES](https://github.com/ptitSeb/gl4es).

[Build notes and source revisions](SOURCES.md) · [Doom 3 FluidU1](https://github.com/AlphaStudioDE/Doom-3-Fluid-U1) · [Retro Games FluidU1](https://github.com/AlphaStudioDE/Retro-Games-Fluid-U1)
