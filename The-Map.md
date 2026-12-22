# The map

![The map with markers, legend, hover text and mob levels](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/map-title.png)

## Markers

The **icon** shows what kind of structure it is, the **color** its tier: green 1, yellow 2, orange 3, red 4, pink 5 and higher, light gray without a tier or if it is not known yet.

There are ten kinds: Dungeons & Towers, Mineshafts, Trial Chambers, Monuments, Outposts, Mansions, Villages & Houses, Ruins, Ships and Other. Structures of other mods are sorted in by their name. If one is in the wrong place, a resource pack can change it, see [For pack makers](For-Pack-Makers#kinds-and-icons).

A structure is discovered when its nearest part is within 64 blocks of you, measured in a straight line in every direction. So a walk on the surface does not reveal a city deep below your feet or a ship high above your head. The server looks again whenever you have moved a few blocks, only into chunks that are already loaded, and never loads or generates any for this. Buried treasures are never shown.

Zoomed out, only the most important markers are left: not done before done, then the higher tier. Very far out there are none. *Markers When Zoomed Out* in the [[Configuration]] keeps them on the fullscreen map longer.

## Hover text

![Hover text of a structure at the surface and of one below ground](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/hover-both.png)

| Line | Meaning |
|---|---|
| Name | In the color of the tier. Done structures have *Done* behind it |
| Type, tier and place | *underground*, *at the surface* or *in the air* |
| Mob level | From the lowest to the highest in the structure |
| Depth | How far below the surface, or how high above the ground |
| Source | The mod it comes from |

A "?" means that this is not known yet, for example because your scanner cannot recognize it. Lines without any information are left out.

## Right-click

![Done structures and the right-click menu](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/done-menu.png)

- **Mark as Done:** the marker turns pale and gets a check mark. *Not Done* takes it back.
- **Create Waypoint:** sets a normal JourneyMap waypoint there.

## Legend and buttons

![One kind of structure switched on and off in the legend](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/legend-filter.png)

The legend shows the kinds you have discovered in this dimension. Click a line to hide that kind, click again to show it. Click the title to fold the legend. If there is no room for it, for example with a large GUI scale, it starts folded and opens next to the toolbar.

| Button | What it does |
|---|---|
| Show Structures | All markers on or off |
| Show Done Structures | The markers you have checked off |
| Show Mob Levels | The color layer, see [Mob levels](Mob-Levels) |

All of this counts for the minimap too and is kept when you leave the game.

## Minimap

![Markers on the minimap, without and with mob levels](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/minimap.png)

The minimap shows the same markers. In JourneyMap's addon options you can turn markers and mob levels off there, see [[Configuration]].

## JourneyMap themes

![Two other JourneyMap themes](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/themes.png)

The buttons take over the theme you have chosen, and legend and hover text keep clear of its toolbars.
