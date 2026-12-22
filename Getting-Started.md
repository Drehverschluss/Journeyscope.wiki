# Getting started

## Install

1. NeoForge 21.1.265 or newer for Minecraft 1.21.1.
2. JourneyMap 1.21.1-6.0.11 or newer on every client. A dedicated server does not need it.
3. The Journeyscope jar from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/journeyscope) (`journeyscope-neoforge-<version>+1.21.1.jar`) in the `mods` folder of the **server and on every client**. In singleplayer you install it once.
4. Optional: [Dungeon Difficulty](https://www.curseforge.com/minecraft/mc-mods/dungeon-difficulty) for the tier of a structure, [Dynamic Difficulty](https://www.curseforge.com/minecraft/mc-mods/dynamic-difficulty-mod) for mob levels, Curios for the scanner slot. Journeyscope finds them by itself.

## First steps

1. **Walk around.** When you come within 64 blocks of a structure, its marker appears on the minimap and on the big map. The distance is measured in a straight line, also up and down.
2. **Open the map** and hover over a marker. See [The map](The-Map).
3. **Press *Show Mob Levels*,** the lowest of the three buttons on the right (with Dynamic Difficulty). See [Mob levels](Mob-Levels).
4. **Right-click a marker** and choose *Mark as Done* once you are finished there.

What you explored before you installed Journeyscope is not on the map yet. It appears when you come back.

## The words on the map

| Word | Meaning |
|---|---|
| **Tier** | How hard a structure is, a number from Dungeon Difficulty. A higher tier is harder |
| **Type** (also *zone*) | What Dungeon Difficulty calls the place, for example *Dungeon* or *Settlement*. It stands in front of the tier: *Dungeon 2* |
| **Mob level** | How strong the mobs are at a place, from Dynamic Difficulty. A higher level is stronger |
| **Layer** | A slice of the caves, 16 blocks high, the same as on JourneyMap's cave map |

## Without the difficulty mods

You still get markers with names, kinds and depth, the legend, checking off, waypoints, the minimap and the structure scanners. The tiers are missing without Dungeon Difficulty. The mob levels, the color layer and its button are missing without Dynamic Difficulty, and the danger scanners have nothing to measure.

## Servers

| Server | Who needs Journeyscope |
|---|---|
| Journeyscope without scanners (default) | Nobody has to have it. Players without it can join too |
| Scanners turned on, or turned on once before | **Every player** |
| No Journeyscope on the server | You can join with it, the map just shows nothing extra |
| A world opened to LAN | **Every guest**, also with the scanners off |

The reason for the two bold lines: NeoForge refuses a client that does not know the items of the server. A dedicated server therefore only registers the scanner items once the scanners were on, and writes into the log at every start whether players need Journeyscope.

Discoveries, check marks and mob levels are saved on the server for each player, in `<world>/journeyscope/<player id>.dat`. They are still there when you play from another PC, every player has their own, and the server only sends you yours.
