# Configuration

## On the map

In JourneyMap's settings under *Addon Options → Journeyscope*:

| Option | Default | Range |
|---|---|---|
| Marker Size | `1.0` | `0.5` to `3.0` in steps of 0.25 |
| Hover Text Size | `1.0` | `0.5` to `3.0` in steps of 0.25, it also grows with the GUI scale |
| Markers When Zoomed Out | `0` | `0` to `7` zoom steps longer, only on the fullscreen map. With `7` there are markers even as far out as the map goes. High values can cost FPS |
| Markers on the Minimap | on | on, off |
| Show Legend | on | on, off |
| Mob Level Style | Smooth with Lines | Smooth with Lines, Smooth, Chunks with Lines |
| Mob Level Opacity | `50` | `10` to `100` percent |
| Mob Levels on the Minimap | on | on, off (only while *Show Mob Levels* is on) |

![JourneyMap's addon options and the config screen](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/options.png)

## Server

`config/journeyscope-server.toml`. In singleplayer you can also change it in the game under *Mods → Journeyscope → Config* while a world is open. Changes take effect at once.

| Option | Default | Range | Meaning |
|---|---|---|---|
| `discoveryRange` | `64` | `0` to `128` | Distance in blocks at which a structure is discovered. `0` = you have to enter it |
| `areaLevels` | `true` | | Measure the mob levels around the players (needs Dynamic Difficulty) |
| `areaRadius` | `8` | `0` to `32` | How far around a player they are measured at the surface, in chunks. `0` = only your own chunk |
| `caveRadius` | `4` | `0` to `16` | The same below ground and in the Nether |

The view distance limits both radii. With the scanners turned on, the following sections replace `discoveryRange`, `areaRadius` and `caveRadius`:

| `structureScanner` | `tier1` | `tier2` | `tier3` | `tier4` | Range |
|---|---|---|---|---|---|
| `range` (blocks) | `24` | `48` | `80` | `128` | `0` to `128` |
| `showsZone` (type and tier) | `false` | `true` | `true` | `true` | |
| `showsLevels` (mob level) | `false` | `false` | `true` | `true` | |
| `showsPlace` (depth) | `false` | `false` | `true` | `true` | |

| `dangerScanner` | `tier1` | `tier2` | `tier3` | `tier4` | Range |
|---|---|---|---|---|---|
| `surfaceRadius` (chunks) | `2` | `4` | `8` | `12` | `-1` to `32` |
| `undergroundRadius` (chunks) | `-1` | `-1` | `4` | `6` | `-1` to `16` |
| `extraLayers` | `0` | `0` | `0` | `1` | `0` to `4` |

`-1` = does not work there. `extraLayers` is how many cave layers above and below your own are measured too.

## Scanners on and off

`config/journeyscope-startup.toml`, section `extraRpgFeatures`:

| Option | Default | Meaning |
|---|---|---|
| `scanners` | `false` | Turns the scanners on: items in the creative menu, recipes, accessory slot |
| `keepScannerItems` | `false` | Only for dedicated servers: keeps the items registered while the scanners are off. The server sets it by itself |

## Commands

| Command | Permission | What it does |
|---|---|---|
| `/journeyscope list` | everyone | Lists the ten nearest of your discoveries |
| `/journeyscope done <number>` | everyone | Marks an entry of that list as done, or takes it back |
| `/journeyscope list <player>` | level 2 | The list of another player |
| `/journeyscope reveal [player]` | level 2 | Discovers all structures in the loaded chunks around the player, with every detail and without a scanner |
| `/journeyscope reset <player>` | level 2 | Deletes all discoveries, check marks and mob levels of a player |
