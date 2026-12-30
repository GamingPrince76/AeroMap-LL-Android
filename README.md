# 🗺️ AeroMap

A standalone native ImGui Minimap and HD interactive World Map mod for Minecraft Bedrock `1.26.*` on Android (ARM64), built for LeviLauncher and LeviLaunchroid.

## Introduction

AeroMap adds a real-time customizable minimap and a full-screen interactive World Map directly inside Minecraft Bedrock on Android. Explore your world with chunk-by-chunk live terrain rendering, waypoints, cave mapping, automatic local world seed detection, and a Chunkbase-style Biome & Structure Finder.

## Features

- 🧭 **Real-Time Minimap** — Smooth 1×1 terrain rendering with entity/mob icons, player coordinates, dimension label, and live current biome readout below the coordinates.
- 🌍 **HD Interactive World Map (`1024×1024`)** — Pan, zoom (touch & mouse wheel), toggle 3D surface shading, slime chunks, and cave mode, or jump straight to your position.
- 🌱 **Auto-Seed Biome Map** — Automatically detects your active local world seed on world entry and renders an infinite multi-LOD `cubiomes` biome map behind your explored and modified chunks.
- 🏛️ **Chunkbase-Style Structure Finder** — Locates 18 Minecraft structures (Villages, Desert/Jungle Temples, Outposts, Monuments, Mansions, Ancient Cities, Trial Chambers, Fortresses, Bastions, End Cities, and more) with official Minecraft PNG icons and a **Structs** filter menu.
- 💾 **LevelDB Save Importer (`SaveDB`)** — Read-only background importer for previously explored chunks from your local Bedrock world save.
- 📍 **Named Waypoints** — Create, rename, color-code, and manage waypoints directly from the map (`+ WP` or right-click).
- 🕳️ **Optimized Cave Mode** — Fast underground cave mapping with throttled roof checks and low overhead.
- 🖱️ **Touch & Mouse Support** — Full Android touch controls plus mouse wheel zoom, hover, right-click, and click-through blocking.

## System Requirements

| Component | Details |
| --- | --- |
| Platform | Android |
| Architecture | ARM64 / AArch64 (`android-arm64`, 16 KB ELF aligned) |
| Minecraft | Bedrock `1.26.*` |
| Side | Client only |
| Launchers | LeviLauncher / LeviLaunchroid (LeviLauncher Android) |
| Package format | `.mcmod` (catalog install) |

### Solo and multiplayer limits

- **Singleplayer / local worlds:** Full functionality, including automatic seed detection, Seed Biome Map, Structure Finder, and `SaveDB` local world import.
- **Multiplayer servers:** Minimap, live chunk exploration, waypoints, and cave mode work client-side. Automatic seed reading and `SaveDB` local world import are only available for local singleplayer worlds.

### Not supported

- Platforms other than Android ARM64 (no Windows DLL, no x64, no iOS)
- Server-side installation
- Launchers other than LeviLauncher / LeviLaunchroid

## Installation

1. Install directly from **LeviMC Resources** using **Install → Install with LeviLauncher**, or download `AeroMap.mcmod` from the [Releases](https://github.com/GamingPrince76/AeroMap-LL-Android/releases) page.
2. Import `AeroMap.mcmod` into LeviLauncher / LeviLaunchroid and enable the mod.
3. Launch Minecraft Bedrock `1.26.*` and enter a world.

## Settings & Controls

- Tap the minimap or press **`M`** to open the full-screen **World Map**.
- Use the toolbar in the World Map to toggle **Surface / Cave**, **3D View**, **Slime**, **Seed ON/OFF**, **Structs** (structure icon filter), **SaveDB**, **+ WP**, and **Menu**.
- Open **Menu** to customize minimap size, shape, position, entity radar, and waypoint settings.

## Troubleshooting

- **Mod imports but nothing appears in game:** Verify you are on Minecraft Bedrock `1.26.*` (`arm64-v8a`) and that AeroMap is enabled in LeviLauncher.
- **Seed Biome Map or Structures not showing:** Make sure **Seed: ON** is enabled in the World Map toolbar; in singleplayer the seed loads automatically, or you can enter a seed manually via **Edit Seed**.
- **Crashes on launch:** Disable other native mods to check for hook conflicts, then re-enable them one by one.

## Credits

- **Author:** GamingPrince765 (`GamingPrince76`)
- **Biome & Structure Generation:** [`Cubitect/cubiomes`](https://github.com/Cubitect/cubiomes) (MIT License)

## License

See [LICENSE](LICENSE) for details.
