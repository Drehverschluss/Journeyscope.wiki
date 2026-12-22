# Scanners

Seven items, **off by default**. With them turned on, you discover structures only with a **structure scanner** and measure mob levels only with a **danger scanner**. What you already know stays on the map, also without a scanner.

![All seven scanners with the tooltips of the first and the last one](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/scanners-both.png)

## Turning them on

- **Singleplayer:** *Mods → Journeyscope → Config → Extra RPG Features → Edit*, switch on *Scanners*. NeoForge asks for a restart; it is enough to ignore that and run `/reload` or reopen the world.
- **Server:** set `scanners = true` in `config/journeyscope-startup.toml` on the server and restart it. From then on, **every player needs Journeyscope**.

## Turning them off again

1. Take the scanners out of the accessory slot.
2. Turn the switch off and reopen the world or restart the server.

The slot disappears with the switch, and with Accessories everything in a slot that no longer exists is lost. A dedicated server keeps the items themselves (`keepScannerItems`). If you set that to `false` too, players can join without Journeyscope again, but all scanners in the world are gone.

## Tiers

| Tier | Structure scanner | Danger scanner |
|---|---|---|
| 1 Copper | 24 blocks: kind, name, height | 2 chunks, only at the surface |
| 2 Brass | 48 blocks: also type and tier | 4 chunks, only at the surface |
| 3 Amethyst | 80 blocks: also mob level and depth | 8 chunks, in caves 4 chunks |
| 4 Grand Scanner | 128 blocks: everything | 12 chunks, in caves 6 chunks, plus the layer above and below |

The **Grand Scanner** is both in one item. In the Nether there are only cave layers, so you need at least a danger scanner of tier 3 there.

![The same place with a structure scanner of tier 1 and of tier 3](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/scanner-tiers.png)

What a scanner cannot recognize is shown as "?". Come back with a better one and it is filled in. All numbers can be changed, see [[Configuration]].

## Where to wear them

- in the main hand
- in the offhand
- in an accessory slot, with Curios (also with Accessories and its compatibility layer). Journeyscope brings its own slot *Scanner* with room for one; right-click puts the scanner in.

Lying in the inventory is not enough. If you use several scanners at once, the best of each kind counts.

![A scanner in the accessory slot](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/scanner-slot.png)

## Recipes

Scanners are only crafted, there are none in chests.

![The recipes in JEI](https://raw.githubusercontent.com/Drehverschluss/Journeyscope/main/docs/images/scanner-recipes.png)

| Scanner | Ingredients |
|---|---|
| Copper Structure Scanner | 6 copper ingots, glass, redstone, compass |
| Copper Danger Scanner | 6 copper ingots, glass, redstone, spider eye |
| Brass Structure Scanner | Copper Structure Scanner, 6 gold ingots, diamond, amethyst shard |
| Brass Danger Scanner | Copper Danger Scanner, 6 gold ingots, diamond, blaze rod |
| Amethyst Structure Scanner | Brass Structure Scanner, 4 iron ingots, 3 amethyst shards, echo shard |
| Amethyst Danger Scanner | Brass Danger Scanner, 4 iron ingots, 3 amethyst shards, echo shard |
| Grand Scanner | both Amethyst Scanners, nether star |
