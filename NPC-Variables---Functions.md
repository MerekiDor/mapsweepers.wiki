# Overview
This page contains a list of variables / functions that can be used **_on NPC entities themselves_**. If you are looking for fields settable through their type definition see the [NPC Structure](https://github.com/MerekiDor/mapsweepers/wiki/NPC-Structure) page instead.

**Example variable set-up**  

	postSpawn = function(npc)  
		npc.jcms_variableName = 1234  
	end  
(Most variables / functions can be used/changed after spawning, though you'll usually be setting them on spawn)


# Variables

## Set Automatically

### `npc.jcms_fromPortal`
> Will be true if this npc spawned from a portal. Useful for npcs with the `suppressSwarmPortalEffect` field set to true, as NPC portals and flashpoints may still create those via portals  
> Used for antlions to set them as burrowed when spawning in swarms

### `npc.jcms_dmgMult`
> Mutliplier for damage done by this NPC. Useful if the default is too high/low  
> Used to increase zombie damage 4-5x, and decrease worker / vortigaunt damage.  

### `npc.jcms_maxScaledDmg`
> The **maximum** damage this enemy can do to you, regardless of damage scaling. Used mostly to prevent high-damage enemies from instakilling you on higher difficulties.  
> Used by reaper, sniper, and various zombies to ensure all classes can survive **at least one hit** at full health. Most of these are capped at 65 dmg (so recon's left on 10hp, but still survives).  
> This can prevent unexpected / unfair feeling deaths.  

### `npc.jcms_DontCollideWithNPCs`
> Set to true and call `npc:SetCustomCollisionCheck(true)` to make this NPC not collide with other NPCs (without affecting its collisions with non-NPCs).  
> You may want to use this sparingly, as it makes collision checks with this entity more expensive.  
> **IMPORTANT:** _Do not_ change `npc.jcms_DontCollideWithNPCs` after calling `npc:SetCustomCollisionCheck(true)`
> Used for Zombie Crawlers, Headcrabs, Antlion Wasters, and teslas/shieldchargers/jumppads  

**Example usage:**  

	npc.jcms_DontCollideWithNPCs = true  
	npc:SetCustomCollisionCheck(true)  



### `npc.jcms_ignoreStraggling`
> Set to true to stop the director from relocating us if we're too far away.  
> Used for air npcs (like gunships) to prevent them from being teleported into corridors. Also used for statics like zombie spawners and creep.  

### `npc.jcms_fireproof`
> Set to true to stop this entity from taking damage from the jcms_fire entity (the one spawned by vanguards and enforcer copters)  
> Doesn't seem to _actually_ prevent enemies from being set on fire.  

### `npc.jcms_slowTurretReact`
> Set to true to make turrets take a few extra seconds to aggro on-to this enemy (1s > 3s)  
> Used by Alyx Vance to make it a bit more feasible for her to hack unattended/idle turrets _without_ having to make her tankier/more annoying for players to stop.

### `npc.jcms_noSweeperShields`
> Set to true to prevent this NPC from receiving shields from _any_ source.  
> Used on Alyx to prevent her from being made unstoppably tanky by vorts.

###

###

***

## Configurable

***

# NWVars
NWVars are not normal variables and need to be set by passing their name into a SetNW<type> function. This is one of the ways gmod handles networking data between client and server, so this category mostly includes visual stuff.

***

### `npc:SetNWString("jcms_boss", "boss_name")`
> Give the enemy a health-bar and name on the HUD (pair with health-fraction for proper functionality)  
> The name is determined by the name given to them in the bestiary. Make sure `"boss_name"` is the name of your npc type  

**Example Usage:**  

	npc:SetNWString("jcms_boss", "antlion_guard")  

### `npc:SetNWFloat("HealthFraction", healthFraction)`
> (For npcs with jcms_boss set) set the fraction of the health-bar remaining.  

**Example Usage:**  

	takeDamage = function(npc, dmg)  
		npc:SetNWFloat("HealthFraction", npc:Health() / npc:GetMaxHealth())  
	end  


***

# Functions

### `jcms.npc_GetRowdy(npc)`
> Set the NPC's enemy to the nearest player and tell them their location  
> Used to make antlion-guards go to you on spawn, by zombies to make sure they always know your location, and in missions like Hell/Eschaton.

### `jcms.npc_SetupSweeperShields(npc, maxShield, shieldRegen, regenDelay, colour)`
> Gives NPCs a shield that functions similarly to sweepers' shields. 
> Used by combine elites, suppressors, and enforcer helicopters.

### `jcms.npc_SetupDecayingShield(npc, shieldAmount, decayRate, colour)`
> Gives NPCs a shield that reduces by decayRate every second (and can be damaged to decay faster).  
> Can be used in tandem with npc_SetupSweeperShields (will decay to the maxShield set by that function, new colour will override old colour).  
> Applied by vortigaunts, and to flashpoint bosses.  
>  
> **Design note:** If you're making an NPC that buffs NPCs, this function's usually a better choice than permanent shields. Perma shields tend to get applied off-screen, and be less impactful (so they just generally make the entire faction a little bit tankier), whereas decay shields function like a soft short-term invulnerability.

### `jcms.npc_AddBulletShield(npc, shieldCount)`
> Give NPCs a yellow bubble shield that absorbs exactly 1 hit (regardless of damage dealt). Capped at 5.  
> Used by CyberGuards to buff antlions.

### `jcms.npc_UpdateRelations(ent)` **(Internal)**
> Make the NPC update its relationships with every entity on the map based on its MapSweepers team.
> This is mostly used internally, so you usually shouldn't be touching it, but if you change your NPC's team after spawning (might not work 100% correctly as this isn't accounted for) you'll need to call this.