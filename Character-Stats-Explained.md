**Mod Character Rebalancing 2** modifies a set of character stats. The list is below.

## Index
**[Health](#health)**  
* [Health](#health-1)  
* [Damage Absorption](#damage-absorption)  
* [Player Damage Absorption](#player-damage-absorption)  
* [Fire Hurt Rate](#fire-hurt-rate)  

**[Hunger](#hunger)**  
* [Hunger](#hunger-1)  
* [Diet](#diet)  
* [Ignores Spoilage](#ignores-spoilage)  
* [Hunger Hurt Rate](#hunger-hurt-rate)  
* [Hunger Rate](#hunger-rate)  
* [Strong Stomach](#strong-stomach)  

**[Sanity](#sanity)**  
* [Sanity](#sanity-1)  
* [Dapperness Multiplier](#dapperness-multiplier)  
* [Dapperness](#dapperness)  
* [Ghost Drain Multiplier](#ghost-drain-multiplier)  
* [Negative Aura Multiplier](#negative-aura-multiplier)  
* [Night Drain Multiplier](#night-drain-multiplier)  

**[Damage](#damage)**  
* [Damage](#damage-1)  
* [Area Damage Percent](#area-damage-percent)  
* [Area Hit Range](#area-damage)  
* [Attack Range](#attack-range)  
* [Default Damage](#default-damage)  

**[Speed](#speed)**  
* [Speed](#speed-1)  

**[Temperature](#temperature)**  
* [Maximum Temperature](#maximum-temperature)  
* [Minimum Temperature](#minimum-temperature)  
* [Overheat Temperature](#overheat-temperature)  
* [Summer Insulation](#summer-insulation)  
* [Temperature Hurt Rate](#temperature-hurt-rate)  
* [Winter Insulation](#winter-insulation)  

**[Tags](#tags)**  


# Stats

## Health

* #### Health
**Health** defines the maximum amount of health the character has.  
It is defined in the game's health component as maxhealth, and modified through inst.components.health:SetMaxHealth(amount).  
This value is set in data/scripts/modtuning.lua as HEALTH.  

* #### Damage Absorption
**Damage Absorption** defines the amount of damage mitigated from incoming damage not dealt by players. Default is 0.  
It is defined in the game's health component as absorb, and modified through inst.components.health:SetAbsorptionAmount(amount).  
This value is set in data/scripts/modtuning.lua as ABSORB.  

* #### Player Damage Absorption
**Player Damage Absorption** defines the amount of damage mitigated from incoming damage dealt by players. Default is 0.  
It is defined in the game's health component as playerabsorb, and modified through inst.components.health:SetAbsorptionAmountFromPlayer(amount).  
This value is set in data/scripts/modtuning.lua as PLAYER_ABSORB.  

* #### Fire Hurt Rate
**Fire Hurt Rate** defines the multiplier applied to the fire damage you take. Default is 1.  
It is defined in the game's health component as fire_damage_scale, and modified through inst.components.health.fire_damage_scale = amount.  
This value is set in data/scripts/modtuning.lua as FIRE_HURT_RATE.  


## Hunger

* #### Hunger
**Hunger** defines the maximum amount of hunger the character has. It decreases over time and can be restored with food.  
It is defined in the game's hunger component as max, and modified through inst.components.hunger:SetMax(amount).  
This value is set in data/scripts/modtuning.lua as HUNGER.  

* #### Diet
The character's diet is defined through two table values: caneat and preferseating.  
**Can Eat** defines the food types the character will attempt to eat but refuse after the animation. Default is { FOODGROUP.OMNI }.  
It is defined in the game's eater component as caneat, and modified through inst.components.eater:SetDiet(caneat, preferseating).  
This value is set in data/scripts/modtuning.lua as CAN_EAT.  
**Prefers Eating** defines the food types the character will be able to eat. Default is { FOODGROUP.OMNI }.  
It is defined in the game's eater component as preferseating, and modified through inst.components.eater:SetDiet(caneat, preferseating).  
This value is set in data/scripts/modtuning.lua as PREFERS_EATING.  

* #### Ignores Spoilage
**Ignores Spoilage** defines if the character ignores the penalties from a food item being stale or spoiled. Default is false.  
It is defined in the game's eater component as ignoresspoilage, and modified through inst.components.eater.ignoresspoilage = true/false.  
This value is set in data/scripts/modtuning.lua as IGNORES_SPOILAGE.  

* #### Hunger Hurt Rate
**Hunger Hurt Rate** defines the rate at which the character's health will deplete when hungry, as a multiplier. Default is 1.  
It is defined in the game's hunger component as hurtrate, and modified through inst.components.hunger:SetKillRate(amount).  
This value is set in data/scripts/modtuning.lua as HUNGER_HURT_RATE.  

* #### Hunger Rate
**Hunger Rate** defines the rate at which the character's hunger depletes, as a multiplier. Default is 1.  
It is defined in the game's hunger component as hungerrate, and modified through inst.components.hunger:SetRate(amount).  
This value is set in data/scripts/modtuning.lua as HUNGER_RATE.  

* #### Strong Stomach
**Strong Stomach** defines if a food item will decrease health or sanity from the player when eaten. Default is false.  
It is defined in the game's eater component as strongstomach, and modified through inst.components.eater.strongstomach = true/false.  
This value is set in data/scripts/modtuning.lua as STRONG_STOMACH.  


## Sanity

* #### Sanity
**Sanity** defines the maximum amount of sanity the character has. It decreases over time, in the darkness, near monsters and when using magic weapons among other things.  
It is defined in the game's sanity component as max, and modified through inst.components.sanity:SetMax(amount).
This value is set in data/scripts/modtuning.lua as SANITY.  

* #### Dapperness Multiplier
**Dapperness Multiplier** defines the multiplier applied to the character sanity's rate of change, regardless of it being positive or negative.  
It is defined in the game's sanity component as dapperness_mult, and modified through inst.components.sanity.dapperness_mult = amount.  
This value is set in data/scripts/modtuning.lua as DAPPERNESS_MULT.  

* #### Dapperness
**Dapperness** defines the amount of passive sanity regeneration/drain the character has.  
It is defined in the game's sanity component as dapperness, and modified through inst.components.sanity.dapperness = amount.  
This value is set in data/scripts/modtuning.lua as DAPPERNESS.  

* #### Ghost Drain Multiplier
**Ghost Drain Multiplier** defines the multiplier applied to the sanity drain of the character caused by nearby ghosts.  
It is defined in the game's sanity component as ghost_drain_mult, and modified through inst.components.sanity.ghost_drain_mult = amount.  
This value is set in data/scripts/modtuning.lua as GHOST_DRAIN_MULT.  

* #### Negative Aura Multiplier
**Negative Aura Multiplier** defines the rate at which nearby negative sanity sources will drain the character's sanity, as a multiplier.  
It is defined in the game's sanity component as neg_aura_mult, and modified through inst.components.sanity.neg_aura_mult = amount.  
This value is set in data/scripts/modtuning.lua as NEG_AURA_MULT.  

* #### Night Drain Multiplier
**Night Drain Multiplier** defines the rate at which the character's sanity will deplete during the night, as a multiplier.  
It is defined in the game's sanity component as night_drain_mult, and modified through inst.components.sanity.night_drain_mult = amount.  
This value is set in data/scripts/modtuning.lua as NIGHT_DRAIN_MULT.  


## Damage

* #### Damage
**Damage** defines the amount of damage the character deals, set as a multiplier. Default is 1.  
It is defined in the game's combat component as damagemultiplier, and modified through inst.components.combat.damagemultiplier = amount.  
This value is set in data/scripts/modtuning.lua as DAMAGE.  

* #### Area Damage Percent
**Area Damage Percent** defines the amount of damage dealt over an area on hit. Default is nil.  
It is defined in the game's combat component as areahitdamagepercent, and modified through inst.components.combat:SetAreaDamage(areahitrange, areahitdamagepercent).  
This value is set in data/scripts/modtuning.lua as AREA_HIT_DAMAGE_PERCENT.  

* #### Area Hit Range
**Area Hit Range** defines the area the area damage will be dealt in. Default is nil.  
It is defined in the game's combat component as areahitrange, and modified through inst.components.combat:SetAreaDamage(areahitrange, areahitdamagepercent).  
This value is set in data/scripts/modtuning.lua as AREA_HIT_RANGE.  

* #### Attack Range
The character's attack range is defined through two equal values, attackrange and hitrange.  
**Attack Range** defines the distance the character can attack from.  
Default is 3.
It is defined in the game's combat component as attackrange, and modified through inst.components.combat:SetRange(attackrange, hitrange).  
This value is set in data/scripts/modtuning.lua.  
**Hit Range** defines the distance the character can hit from.  
Default is 3.  
It is defined in the game's combat component as hitrange, and modified through inst.components.combat:SetRange(attackrange, hitrange).  
This value is set in data/scripts/modtuning.lua.  

* #### Default Damage
**Default Damage** defines the amount of extra damage the character will deal with their bare fists, when not using any weapon. Default is 0.  
It is defined in the game's combat component as defaultdamage, and modified through inst.components.combat.defaultdamage = amount.  
This value is set in data/scripts/modtuning.lua as DEFAULT_DAMAGE.  

* #### Hit Range


## Speed

* **Speed** defines how fast the character moves, as a multiplier.  
It is defined in the game's locomotor component as walkspeed and runspeed, and modified through inst.components.locomotor.walkspeed and inst.components.locomotor.runspeed.  
These values are set in data/scripts/modtuning.lua as WALK_SPEED and RUN_SPEED.  


## Temperature

* #### Maximum Temperature
**Maximum Temperature** defines the maximum temperature the character can reach.  
It is defined in the game's temperature component as maxtemp, and modified through inst.components.temperature.maxtemp = amount.  
This value is set in data/scripts/modtuning.lua as MAX_TEMP.  

* #### Minimum Temperature
**Minimum Temperature** defines the minimum temperature the character can reach.  
It is defined in the game's temperature component as mintemp, and modified through inst.components.temperature.mintemp = amount.  
This value is set in data/scripts/modtuning.lua as MIN_TEMP.  

* #### Overheat Temperature
**Overheat Temperature** defines the temperature at which the character will overheat.  
It is defined in the game's temperature component as overheattemp, and modified through inst.components.temperature.overheattemp = amount.  
This value is set in data/scripts/modtuning.lua as OVERHEAT_TEMP.  

* #### Summer Insulation
**Summer Insulation** defines the character's resistance to heating up during summer.  
It is defined in the game's temperature component as inherentsummerinsulation, and modified through inst.components.temperature.inherentsummerinsulation = amount.  
This value is set in data/scripts/modtuning.lua as SUMMER_INSULATION.  

* #### Temperature Hurt Rate
**Temperature Hurt Rate** defines the rate at which the character's health will be depleted when freezing or overheating, as a multiplier.  
It is defined in the game's temperature component as hurtrate, and modified through inst.components.temperature.hurtrate = amount.  
This value is set in data/scripts/modtuning.lua as TEMPERATURE_HURT_RATE.  

* #### Winter Insulation
**Winter Insulation** defines the character's resistance to cooling down during winter.  
It is defined in the game's temperature component as inherentinsulation, and modified through inst.components.temperature.inherentinsulation = amount.  
This value is set in data/scripts/modtuning.lua as WINTER_INSULATION.  


## Tags
* **Tags** are attributes attached to characters. An example is the insomniac tag.  
They are defined using inst:AddTag("tag").  