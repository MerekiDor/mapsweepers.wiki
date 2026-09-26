# Creating Custom Factions
## Useful Links:
* [Faction Template (Doom Demons)](https://github.com/MerekiDor/mapsweepers_expansion_doomfaction)
* [NPC Structure](https://github.com/MerekiDor/mapsweepers/wiki/NPC-Structure)
* [NPC Variables / Functions](https://github.com/MerekiDor/mapsweepers/wiki/NPC-Variables-&-Functions)
* Commander Structure **TODO**
* Prefabs **TODO**


## Overview
### Creation
Add a lua file to `gamemodes/mapsweepers/gamemode/includes`, and add the following (replacing YOURFACTIONNAME with your name):

	jcms.factions.YOURFACTIONNAME = {
	    name = "YOURFACTIONNAME",
	    color = Color(255, 0, 0) -- Set faction colour here (affects portals and spawn-effects)
	}



### Adding NPCs
Add a lua file to `gamemodes/mapsweepers/gamemode/npcs/types`. 

From this file, add entries to the `jcms.npc_types` table using the [NPC Structure](https://github.com/MerekiDor/mapsweepers/wiki/NPC-Structure) format, making sure the `faction` field matches the name you gave your action in the previous step. We recommend you name your NPCs in the format factionname_npcname to avoid conflicts with other extensions that might have similar NPC names.

**Example**

	jcms.npc_types.zombie_husk = {
	    portalSpawnWeight = 2,
	    faction = "zombie",

	    danger = jcms.NPC_DANGER_FODDER,
	    cost = 0.225,
	    swarmWeight = 1,

	    class = "npc_zombie",
	    bounty = 15,
	}

(The real Map Sweepers husk has a little bit of extra logic, this example just has the minimum required for the NPC to function)

**Testing your NPC**

NPCs can be spawned manually with the command `jcms_debug_spawnnpc <npc name>`. Pass the command the name of the table entry, e.g. `jcms_debug_spawnnpc zombie_husk` and it will spawn an instance of that NPC where you're aiming.

 

### Adding an Icon
In `materials/jcms/factions` add a png file with the same name you gave your faction (e.g. zombie.png). 
This png should ideally be 256x256

 

## Extras

### Adding global logic to your faction (Commander)
**TODO**
### Adding prefabs for your faction
**TODO**



