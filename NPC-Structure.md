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
> **Do not set this to 0, or math.huge**. Doing so will break the weighting algorithm and cause director errors. If you want to prevent an npc from spawning naturally, use the `check(npc)` function field instead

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

### `timedEvent(npc)`
> Called some time after the NPC is spawned.
> **You must also define the following two fields in your NPC definition:** `timerMin`, `timerMax`. The timedEvent function will be called with a random delay in-between these two values.

***
## Fields

### `portalSpawnWeight`
> How likely this enemy is (relative to other enemies) to spawn from NPC portals (the metal things with black-holes on them). If left un-defined (or at 0) this enemy will never spawn from NPC portals. This is the only check for that (so you could make bosses spawn from them if you want, though that's obviously usually not a very good idea).

### `isStatic`
> Set to true to make the NPC spawn directly on the ground (normal NPCs spawn a little bit above it to prevent them from falling through displacements)
> Used by the zombie spawner / spewer

### `hullSize`
> Uses the [HULL Enum](https://wiki.facepunch.com/gmod/Enums/HULL) for values. Forces the NPC to spawn on AI nodes with enough free space for the given hull-size (instead of in clusters on the navmesh). Used for DOG, Hunters, and Antlion Guards to prevent them from spawning partially inside walls.

### `airUnit`
> Not to be confused with `aerial`! (see next field). Prevents units from receiving a bounty bonus when killed mid-air (Which interferes with pricing of floating units)
> Used by City Scanners, Manhacks, _and notably also Grub Bombs_ as these are technically not counted as on-ground by the game.

### `aerial`
> Not to be confused with `airUnit`! (see previous field). Makes a unit spawn on airgraph nodes instead of the ground.
> Used for large air NPCs like gunships and helicopters. 

### `weapon`
> Not to be confused with `weapons` (see next field). The weapon class-name to give to the NPC on spawning (e.g. `weapon_smg1`). Not used in the vanilla factions (`weapons` is instead). If both `weapon` and `weapons` are present, this takes priority.

### `weapons`
> Not to be confused with `weapon` (see previous field). A key-value table of valid weapons, and weights for how likely they are to spawn with each. e.g.  
> `weapons = {
>		weapon_pistol = 3,
>		weapon_smg1 = 2
>	},`  
> Used in both the combine and rebel factions in vanilla

### `proficiency`
> How accurate the NPC's shots are. Uses the [WEAPON_PROFICIENCY](https://wiki.facepunch.com/gmod/Enums/WEAPON_PROFICIENCY) enum

### `model`
> Custom model to set the NPC to after spawning. e.g. `model = "models/odessa.mdl"`. 
> Used for Odessa, Combine Elites, and combine snipers/suppressors

### `skin`
> Which model skin to set on spawning.
> Used for suppressors / snipers to set them to the normal and shotgunner variants of the prison guard

### `suppressSwarmPortalEffect`
> Disable the glowing portal effect that appears before NPCs spawn
> Used by most antlion units (as they have custom logic to burrow out of the ground instead of teleporting in)

### `portalScale`
> How large should the glowing portal effect that appears before an NPC spawns be? Set this higher for larger NPCs (and smaller for smaller ones).
> Default is 1, antlion guards have 3-4, gunships have 5, reapers have 1.5

### `episodes` **(Deprecated / No longer used)**
> Disable the enemy if the convar `jcms_noepisodes` is set to 1. This was made to prevent episodic enemies (zombines / workers) spawning for people who didn't have them mounted (and the convar was so that people could disable it if only their friends lacked the episodes). Episodic content is now packed with hl2 so this is no-longer relevant.
> Used on zombines / antlion workers

### `swarmLimit`
> How many of this NPC can spawn in a single wave? 
> Used for a handful of NPCs that need to avoid being spammed heavily whilst still being common, like spirits. It's a good idea to use this in-tandem with the `check(npc)` field when limiting total counts of an NPC

### `missionSpecific`
> Make this enemy only spawn on the given mission type, e.g. `missionSpecific = "miningoperations"`
> Used for mineralguards (the ore-guards in mining ops)

### `noArenaMode`
> Set to true to prevent this enemy from spawning in the `jcms_firingrange` map.
> Used for Zombie Creep, City Scanners, MineralGuards, etc

### `arenaModeSoftlocker`
> Will grant you a free orbital beam in arena mode if it's the last one left and you can't afford one.
> Used by gunships and helicopters

### `anonymous`
> Removes this NPC from the director's NPC list/tracking. Can be useful for very weird NPCs that require custom behaviour, and avoiding NPCs counting towards the soft cap, but **you should only use this if you know what you're doing** as it disables a lot of other functionality (e.g. `think(npc)` won't be called for anonymous NPCs) and means this NPC can potentially spawn infinitely.

### `secretNPC`
> Prevents missions from changing the npc's swarmWeight
> Used by breen

