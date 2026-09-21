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

## Core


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
## Functions
Function fields should be defined as follows
	fieldName = function(parameters)
	end
### `preSpawn(npc)`
> Ran immediately **before** the NPC is created  
> (Use for changing keyvalues that affect how the NPC is created, changing its spawn position, etc...)

### `postSpawn(npc)`
> Ran immediately **after** the NPC is created.  
> Use for setting up variables, changing health, etc.

### `think(npc)`
> Runs once every second. Useful for adding custom behaviour

### `takeDamage(npc, dmgInfo)`
> Runs when the NPC takes damage. Use to add resistances, effects on taking damage, etc.

### `damageEffect(npc, target, dmgInfo)`
> Runs when the npc damages **_something else_**, target is the thing receiving the damage. Allows custom damage effects for NPCs (e.g. the blastcrab's explosion)

### `scaleDamage(npc, hitgroup, dmgInfo)`
> Similar to takeDamage, but passes in the [hitgroup](https://wiki.facepunch.com/gmod/Enums/HITGROUP) to allow different effects based on which limb was hit.  
> **WILL NOT WORK ON ALL NPCs.** You should generally only expect this to work on humanoids. Used by the zombine for its frontal torso damage resist.

### `check()`
> Called when waves are being created to see if this NPC should be allowed to spawn. return `true` to allow the npc to spawn, `false` to prevent it.
> Useful for capping the maximum number of an NPC present, or preventing special npcs from spawning naturally.

### `entityFireBulltets(npc, bulletData)`
> Called when the npc fires bullets. Receives a [BulletData](https://wiki.facepunch.com/gmod/Structures/Bullet) structure.  
> Useful for adding custom effects/tracers to hitscan NPCs. Used for Strafer Gunships' explosive bullets and Enforcer Copter's incendiary bullets

**TODO: timed events**

***
## Fields

**TODO:**