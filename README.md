# Shhh Printer – Schematic Placement

Aim at a ghost block in Shhh Builder to select and place the matching block from your hotbar.

[**Download on CurseForge**](https://www.curseforge.com/minecraft/mc-mods/shhh-printer) · [**Requires Shhh Builder 1.0.0+**](https://www.curseforge.com/minecraft/mc-mods/shhh-builder)

![Crosshair targeting a ghost block with the matching block selected](docs/images/printer-placement.jpg)

## Installation

For **Fabric 26.3**, open [GitHub release v1.0.0](https://github.com/rafayshhh/shhh-printer/releases/tag/v1.0.0) and select `shhh-printer-1.0.0.jar` under **Assets**.

| Minecraft Java | Loader | Required mods | Optional |
| --- | --- | --- | --- |
| 26.3 · Java 25 | Fabric 0.20.1+ | [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api) for 26.3 and [Shhh Builder 1.0.0+](https://www.curseforge.com/minecraft/mc-mods/shhh-builder) | Mod Menu |

Close Minecraft, put the JARs in your Fabric profile’s `mods` folder and launch that profile. Install on the client only.

## Try Point and Place

1. Load and align an active schematic in Builder. Put the matching materials in your hotbar.
2. Press **O** and choose Point and Place. Aim at a supported ghost block within reach.
3. Press **P** to start. Auto-select switches hotbar slots as you aim. Look away to pause targeting, then **press P again to stop**.

For a staircase, aim at the next step and check its facing before continuing. If nothing happens, check your reach, available blocks and adjacent support.

| Preset | Blocks per placement tick | Delay | Placement rules |
| --- | --- | --- | --- |
| Survival | 1 | 2 ticks | Requires support |
| Public Server | 1 | 4 ticks | Strict support, no inventory swapping |
| Creative | Up to 3 | None | Allows air placement |

These are limits. Actual speed depends on the world and server. **Only automate placement where explicitly permitted.** The Public Server preset cannot guarantee acceptance by a server or its anti-cheat system.

## Build and test

Use JDK 25 for Fabric 26.3. From the repository root in PowerShell, run

```powershell
.\gradlew.bat clean build
```

The wrapper runs the configured tests and writes the mod JAR to `build/libs/` in the Gradle project.

Gradle verifies the [Builder 1.0.0 release](https://github.com/rafayshhh/shhh-builder/releases/tag/v1.0.0) by SHA-256. To use a verified local copy, pass `-PbuilderJar=path/to/shhh-builder-1.0.0.jar`. Builder remains a separate runtime mod.

[Report an issue](https://github.com/rafayshhh/shhh-printer/issues) · [MIT license](LICENSE)
