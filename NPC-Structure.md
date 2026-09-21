# Overview
NPCs can be added to the game by adding entries to the `jcms.npc_types` table. 
Map Sweepers allows you to define certain values for your NPCs here, as well as to add additional logic to existing NPCs (used to create enemy variants like charples and blastcrabs).

**Example NPC**

	jcms.npc_types.zombie_husk = {
	    portalSpawnWeight = 2,
	    faction = "zombie",

	    danger = jcms.NPC_DANGER_FODDER,
	    cost = 0.225,
	    swarmWeight = 1,

	    class = "npc_zombie",
	    bounty = 15,
	}

# Fields
Unless specified otherwise, all fields are optional


***


### `faction` **(Required)**
> What faction the NPC will spawn for (can be an existing faction, so you can add new enemies to the default 4)

### `danger` **(Required)**
> The 'danger' level of the enemy. Determines what waves your enemy will spawn in (strongs become more frequent over time, bosses only spawn in boss waves)  
> Valid values: ``jcms.NPC_DANGER_FODDER``, ``jcms.NPC_DANGER_STRONG``, ``jcms.NPC_DANGER_BOSS``, ``jcms.NPC_DANGER_RAREBOSS``

### `cost` **(Required)**
> How 'expensive' this enemy is for the director to spawn. Higher values mean fewer spawns per wave.  
> (Default = 1)

### `swarmWeight` **(Required)**
> How common this enemy is relative to other enemies  

### `class` **(Required)**
> The npc class to spawn 

### `bounty` 
> How much J is awarded when this npc is killed


***

**TODO**