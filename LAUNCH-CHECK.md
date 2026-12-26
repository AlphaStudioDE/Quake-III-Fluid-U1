# Quake III on Fluid U1

The Quake III Arena folder includes the demo. Try that first before adding retail data.

## Verify the download

Download [Quake-III-Arena-Demo-Fluid-U1-v0.1.0-lab.zip](https://github.com/AlphaStudioDE/Quake-III-Fluid-U1/releases/download/v0.1.0-lab/Quake-III-Arena-Demo-Fluid-U1-v0.1.0-lab.zip) from the [release page](https://github.com/AlphaStudioDE/Quake-III-Fluid-U1/releases/tag/v0.1.0-lab). Run one of these commands from the download directory and compare the result with the SHA-256 below.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Quake-III-Arena-Demo-Fluid-U1-v0.1.0-lab.zip'
```

```sh
sha256sum 'Quake-III-Arena-Demo-Fluid-U1-v0.1.0-lab.zip'
```

```text
b312d40dbdd5b06de193dcdea5e7e176bb0e2271f8ebf04988a717f41c7db32b
```

## Before starting

Use a Fluid build with the matching Games adapter. The presence of the Games menu alone does not confirm compatibility. If the launcher does not recognize the folder, check the folder layout in the [setup guide](README.md) and confirm adapter support with the firmware maintainer. Keep the printer idle and leave the drive connected until Fluid returns.

The U1 integration tests used internal storage. Touchscreen registration from removable media, normal controller exit and save recovery still need a full test on the integrated firmware.
