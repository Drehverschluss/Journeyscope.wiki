# For pack makers

Nothing in Journeyscope is tied to one pack. Everything on this page works with a normal datapack, a resource pack or the config files. All examples are loaded and tested.

| What | Where |
|---|---|
| Ranges, radii, what each scanner tier can do | `config/journeyscope-server.toml`, see [[Configuration]] |
| Scanners on or off | `config/journeyscope-startup.toml` |
| Structures that never show up | datapack, structure tag `journeyscope:hidden` |
| Kinds and icons | resource pack, `assets/journeyscope/structure_kinds.json` |
| Color scale of the mob levels | resource pack, `assets/journeyscope/level_scales.json` |
| Names of structures | resource pack, language files |
| Recipes and accessory slot of the scanners | datapack |

## Checking your pack

- `/journeyscope list` shows the ids of the ten nearest structures you have discovered.
- `/journeyscope reveal` discovers everything in the loaded chunks around you, with every detail and without a scanner. Fly over an area and use it now and then to see how your structures are spread and whether their tiers, icons and names are right.
- **For the overview,** set *Markers When Zoomed Out* in JourneyMap's settings (*Addon Options → Journeyscope*) to a high value. Then the markers stay on the fullscreen map when you zoom out, with `7` even at the farthest zoom. High values can cost FPS, so set it back to `0` when you are done.
- `/journeyscope reset <player>` lets you start from the beginning again: it deletes all discoveries, check marks and mob levels of that player. Put your scanners away first, and note that with the scanners off everything within the discovery range comes back as soon as you move.

### Mob levels (Dynamic Difficulty)

The color layer shows you what your settings really do in the world, instead of only on paper.

- **See how the levels rise:** press *Show Mob Levels* and fly around. The colors show how distance, biomes, height and dimensions add up. A biome that is much too strong stands out right away.
- **Check single chunks:** the style *Chunks with Lines* gives every chunk its own color, without blending. The number at the mouse in the legend is always the exact level of that chunk, measured in its middle, or beside a structure if one stands there.
- **Look into the caves:** on JourneyMap's cave map every layer of 16 blocks has its own levels. You see a layer once you have been in it, within 4 chunks around you by default.
- **Fit the scale:** if everything is dark red, or nothing is, change the [color scale](#color-scale-of-the-mob-levels).

### Dungeon tiers (Dungeon Difficulty)

- **Find structures without a tier:** their markers are light gray. After `/journeyscope reveal` with *Markers When Zoomed Out* turned up you see them all together, and the hover text and `/journeyscope list` tell you which one it is.
- **Light gray can also mean "not known yet".** Then the hover text says *Tier ?*, and `/journeyscope list` says *zone not known yet*. That happens at the edge of the loaded area, or if a scanner cannot recognize the tier. Go closer and use `reveal` again. If there is no line with a type at all, the structure really has no tier.
- **A color does not always mean that the structure has a tier of its own.** Dungeon Difficulty can also give a tier to whole biomes or dimensions, and a structure without one of its own takes that over. The hover text shows the type, for example *Adventure 1* for the desert and other biomes in its default settings.

### What to keep in mind

- **The colors leave out the bonus of structures,** so a dungeon does not color the land above it. The mob level in the hover text includes it: it is measured inside the structure, at its lowest and at its highest part. The bonus for strong players nearby is in neither of them, so real mobs can be stronger.
- **`reveal` only knows loaded chunks** and only discovers structures. Mob levels are measured around you while you move.
- **After you have changed a config or datapack,** the old values stay on the map at first. Make sure the other mod has loaded your change, then leave the world and join again, or restart the game or server. After that, every chunk and every structure gets its new value once you come near it again; for the structures in the loaded chunks, `reveal` is enough. `/reload` alone does not renew them. Within one visit to the world, every value is only measured once.
- **Without leaving the world,** `/journeyscope reset <player>` does it too, but it also deletes the check marks.

## Hiding structures

`data/journeyscope/tags/worldgen/structure/hidden.json` in a datapack:

```json
{
  "values": [
    "minecraft:trail_ruins",
    { "id": "betterdungeons:spider_dungeon", "required": false }
  ]
}
```

Use `"required": false` for structures of mods that may be missing. The tag already contains buried treasures; `"replace": true` at the top of your file drops them. Hidden structures are still saved, so they appear if you take them out of the tag again.

## Kinds and icons

`assets/journeyscope/structure_kinds.json` in a resource pack:

```json
{
  "kinds": {
    "ruins": { "words": ["circle"] },
    "villages": { "icon": "minecraft:textures/item/bell.png" }
  },
  "structures": {
    "minecraft:igloo": "ruins",
    "betterdungeons:small_dungeon": "other"
  }
}
```

The files of all resource packs are merged, so your file only needs what you want to change.

- **`words`** are searched in the structure id, for example `witch_circle` has the words `witch` and `circle`. Your words are added to the built-in ones. `"replace": true` inside a kind drops the ones from below.
- **`icon`** is any texture, best with 16 x 16 pixels. It is colored by the tier, so a light icon works best. The built-in file uses the icons of the installed JourneyMap.
- **`structures`** decides for single structures and goes first.

The kinds are fixed: `dungeons`, `mineshafts`, `trial_chambers`, `monuments`, `outposts`, `mansions`, `villages`, `ruins`, `ships`, `other`. If no word matches, the type from Dungeon Difficulty decides, and at last it is `other`.

## Color scale of the mob levels

`assets/journeyscope/level_scales.json` in a resource pack:

```json
{
  "default": { "min": 1, "max": 60 },
  "dimensions": {
    "minecraft:the_nether": { "min": 10, "max": 50 }
  }
}
```

`min` is the lightest color, `max` and everything above it the darkest. `default` counts for all dimensions that are not listed. The files of all resource packs are merged here too, and a higher pack overwrites single dimensions. The built-in scale is 1 to 40, in the Nether 35 to 45 and in the End 55 to 70. That fits my modpack, so look at the levels in yours: hover over the map and read the number in the legend.

## Names of structures

`assets/journeyscope/lang/en_us.json` in a resource pack:

```json
{
  "journeyscope.structure.minecraft.village_plains": "Farming Village",
  "journeyscope.structure.bettermineshafts.mineshaft_oak": "Old Oak Mine"
}
```

The key is `journeyscope.structure.<mod>.<path>`, with dots instead of slashes in the path. Without such a key Journeyscope uses the name the other mod brings (`structure.<mod>.<path>`), and otherwise makes one from the id: `village_plains` becomes "Plains Village".

## Scanners

**Turning them on for your pack:** ship `config/journeyscope-startup.toml` for the server and the clients, always with both lines. A file without the second line counts as damaged on a dedicated server, and the scanner items then stay registered:

```toml
[extraRpgFeatures]
	scanners = true
	keepScannerItems = true
```

**Recipes:** overwrite `data/journeyscope/recipe/<item>.json` in a datapack. Keep the condition, so the recipe disappears when the scanners are off:

```json
{
  "neoforge:conditions": [{ "type": "journeyscope:scanners_enabled" }],
  "type": "minecraft:crafting_shaped",
  "category": "equipment",
  "key": {
    "I": { "tag": "c:ingots/iron" },
    "G": { "tag": "c:glass_blocks/colorless" },
    "E": { "tag": "c:ender_pearls" },
    "X": { "item": "minecraft:compass" }
  },
  "pattern": ["IGI", "IXI", "IEI"],
  "result": { "count": 1, "id": "journeyscope:structure_scanner_1" }
}
```

The items are `structure_scanner_1` to `structure_scanner_3`, `danger_scanner_1` to `danger_scanner_3` and `grand_scanner`. The item tags `journeyscope:structure_scanners`, `journeyscope:danger_scanners` and `journeyscope:scanners` contain them; the Grand Scanner is in all three.

**Another accessory slot:** Journeyscope accepts a scanner in every Curios slot that takes the item. For the slot `charm`, add the scanners to its item tag, `data/curios/tags/item/charm.json`:

```json
{ "values": ["#journeyscope:scanners"] }
```

and take the slot *Scanner* away from the players, `data/journeyscope/curios/entities/scanner.json`:

```json
{ "entities": [], "slots": [] }
```

The other slot has to exist and has to be given to the players, by another mod or by your datapack, for example `data/<your pack>/curios/entities/charm.json`:

```json
{ "entities": ["minecraft:player"], "slots": ["charm"] }
```

Put these files into your pack **before** the scanners are turned on for the first time. If a slot disappears later, Accessories deletes what is in it.

**Rarity:** with RarityCore, the scanners have the rarities 1 to 4. The file is `data/journeyscope/rarity/scanners.json`.
