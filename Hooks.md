Regionerator provides several hooks out of the box to support protection plugins.

## Supported Plugins
|Plugin|Async Capable|
|------|-------------|
|[Civs](https://github.com/Multitallented/Civs)<sup>1</sup>|❌|
|[Factions](https://www.spigotmc.org/resources/factions.1900/) / [FactionsUUID](https://www.spigotmc.org/resources/factionsuuid.1035/)|❌|
|[GriefPrevention](https://github.com/TechFortress/GriefPrevention/)|✔️|
|[GriefDefender](https://www.spigotmc.org/resources/griefdefender.68900/)|❌|
|[Lands](https://www.spigotmc.org/resources/lands.53313/)|✔️|
|[PlotSquared](https://github.com/IntellectualSites/PlotSquared)|✔️|
|[PreciousStones](https://github.com/elBukkit/PreciousStones)|❌|
|[RedProtect](https://www.spigotmc.org/resources/redprotect.15841/)|❌|
|[Residence](https://www.spigotmc.org/resources/residence.11480/)<sup>1</sup>|❌|
|[Towny](https://github.com/ElgarL/Towny)|❌|
|[WorldGuard](https://dev.bukkit.org/projects/worldguard)|✔️|
|[Vanilla's spawn protection](https://minecraft.gamepedia.com/Server.properties#spawn-protection)|✔️|

1: End of Life - This plugin hook existed before the policy change on plugin support in 2.2.0. It is still officially supported until the API used is changed in a way that breaks the hook. At that point the hook will be removed.

BSkyBlock (successor of ASkyBlock) has its own deletion system which is sufficient to not require Regionerator present. It's not supported, but it doesn't need to be. Don't run Regionerator on a BSkyBlock world.

### Async Capability
Regionerator primarily runs off the main thread to attempt to reduce server impact without affecting check speed. Unfortunately, not all protection plugins are capable of being accessed safely from other threads. To ensure that these plugins are properly checked, Regionerator must return to the main thread when checking their protections. This will cause cycles to execute much slower and is more likely to impact server performance.

## Adding Support
Regionerator relies on plugins offering a public Maven-accessible API. If a plugin does not offer this, Regionerator cannot build against it. Contact the developer and ask them to either rectify this or [[implement their own hook|developing#protect-area]].  
Anything requiring manual setup ruins the point of using a tool like Maven for dependency management. Maintaining support for plugins, [particularly plugins people paid someone else money for](https://www.appveyor.com/docs/how-to/secure-files/), requires a decent amount of additional manual work just to include (not counting updates) and reduces the ability of others to contribute.