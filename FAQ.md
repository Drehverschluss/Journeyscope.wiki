# FAQ

**The map shows nothing.**
Journeyscope has to be on the server and on your client. In singleplayer, check the three buttons on the right of the fullscreen map: *Show Structures* has to be on. If the scanners are turned on, you need a structure scanner in a hand or in the accessory slot. And you only see places you have been near.

**I explored a lot before I installed it. Where is all that?**
It appears when you come back. Operators can use `/journeyscope reveal` for the loaded chunks around a player.

**Is it a cheat, like an x-ray for structures?**
You only see what is within 64 blocks. That does include structures below ground. If that is too much for you, lower `discoveryRange`; with `0` you have to enter a structure. Or turn on the [[Scanners]].

**There is no button for mob levels.**
You need Dynamic Difficulty on the server. If you have it, check `areaLevels` in the [[Configuration]].

**All markers are light gray.**
These structures have no tier, or it is not known yet (then the hover text says *Tier ?*). Tiers come from Dungeon Difficulty, and there not every structure of every mod has one. Its config decides.

**What does the "?" mean?**
This value is not known yet. Your scanner cannot recognize it, or a part of the structure was not loaded when you passed by. It is filled in when you come back, with scanners on with a better one.

**My map is too full.**
Click a kind in the legend to hide it, for example *Other*. Hide what you are done with using *Show Done Structures*.

**The icons on my minimap are tilted.**
That happens on the round minimap when it turns with you, see [Known limitations](Known-Limitations).

**I cannot join a server or a LAN world without Journeyscope.**
The server uses the scanners, or it is a world opened to LAN. In both cases every player needs the mod, see [Getting started](Getting-Started#servers).

**How do I turn on the scanners?**
See [[Scanners]]. They are off by default.

**A structure has the wrong icon or an odd name.**
Tell me the id, `/journeyscope list` shows it: [issue tracker](https://github.com/Drehverschluss/Journeyscope/issues). You can also change both yourself with a resource pack, see [For pack makers](For-Pack-Makers).

**Does it slow down my game or server?**
It is built not to: the server only looks into loaded chunks and spreads the work over several ticks, and JourneyMap only gets the markers around the visible part of the map. In my modpack with over 400 mods I measured around 0.1 ms per tick on the server and no loss of FPS.

**Is there a Fabric version or one for another Minecraft version?**
No, only NeoForge 1.21.1.

**Is this made by the JourneyMap team?**
No. It is an unofficial addon. Please report problems with it [to me](https://github.com/Drehverschluss/Journeyscope/issues), not to them.
