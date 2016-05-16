**Mod Character Rebalancing 2** is a mod written in Lua for the game Don't Starve Together by Klei Entertainment. It attempts to bring community made steam workshop characters' strengths and weaknesses inline with each other.  

**MCR2 will not work if the original character mod from the respective author(s) isn't downloaded, installed and enabled.**  

The MCR2 license terms can be viewed [here (GPLv3)](https://github.com/DrSmugleaf/Mod-Character-Rebalancing-2/blob/master/LICENSE).

## Supported Characters
* [Abigail, by Arcade/Silhh, version 1.2.1](https://github.com/DrSmugleaf/Mod-Character-Rebalancing-2/wiki/Abigail)
* [Ace, by Arcade/Silhh, version 1.1.16](https://github.com/DrSmugleaf/Mod-Character-Rebalancing-2/wiki/Ace)
* Luffy, by Arcade/Silhh, version 1.2.1
* Rin, by Arcade/Silhh, version 1.3.5
* Saber, by Arcade/Silhh, version 1.2.4
* Sakura, by Arcade/Silhh, version 1.3.9
* Tamamo, by Arcade/Silhh, version 1.3.5
* Zoro, by Arcade/Silhh, version 1.1.19

## Configuration Options
Every character modification can be disabled through the mod's configuration options, defined in modinfo.lua.  
If you are the author of a mod and want yours ignored by Mod Character Rebalancing 2, declare the boolean `ignoreMCR = true` inside of your modinfo.lua.

## Installing
Download the latest version here:
* https://github.com/DrSmugleaf/Mod-Character-Rebalancing-2/releases

Move the folder containing the repository's code into your Don't Starve Together mods folder, located at "C:\Program Files (x86)\Steam\steamapps\common\Don't Starve Together\mods".  

**For non-dedicated servers:** Activate the mod when creating/loading the world in the mods tab.  
**For dedicated servers:** Add this into the modoverrides.lua of each shard you are running, at "C:\Users\YOUR-USER\Documents\Klei\DoNotStarveTogether\DedicatedServer\Master":  
`return {["FOLDER-NAME"] = {enabled = true},}`