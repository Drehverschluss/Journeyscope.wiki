# Mob levels

*Needs Dynamic Difficulty.* That mod gives mobs a level which depends on the place: for example the distance from spawn, the depth, the biome or the dimension. How the levels rise is up to its config. Journeyscope measures them and draws them on your map.

![The same map without and with mob levels](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/levels-off-on.png)

Press *Show Mob Levels* on the fullscreen map. It is off by default.

- **Light is low, dark red is high.** A thin line marks every five levels, for example between 14 and 15.
- **The number at the mouse** is shown on the color scale in the legend. It is always the exact level of that chunk, whatever style you choose.
- One value is measured per chunk, within 8 chunks around you at the surface. The bonus of a structure is left out, so a dungeon does not color the land above it. Its own levels are in the hover text.
- Values are measured again when you come back after a restart or relog.

## Styles

![The three styles of the mob levels: Smooth with Lines, Smooth, Chunks with Lines](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/level-styles.png)

You choose the style in JourneyMap's settings under *Addon Options → Journeyscope → Mob Level Style*. It counts for the fullscreen map and the minimap.

| Style | Look |
|---|---|
| **Smooth with Lines** (default) | The colors blend into each other, with a curved line every five levels |
| **Smooth** | The same without lines |
| **Chunks with Lines** | One color for each chunk, with straight lines between them |

*Mob Level Opacity* in the same place sets how strongly the colors and lines cover the map.

## Caves

![Mob levels on the cave map and in the Nether](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/levels-cave-nether.png)

Below ground every layer of 16 blocks has its own levels. Open JourneyMap's cave map: the colors belong to the layer you are looking at. A layer is filled in within 4 chunks around you, and only if you have been in it.

## Nether and End

Both have their own color scale, because the levels are higher there. In the Nether there is no surface, only cave layers. The scale can be changed with a resource pack, see [For pack makers](For-Pack-Makers#color-scale-of-the-mob-levels).
