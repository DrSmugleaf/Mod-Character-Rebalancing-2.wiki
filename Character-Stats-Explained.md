**Mod Character Rebalancing 2** modifies a set of character stats. The list is below.

## Index
[Health](#health)  
[Hunger](#hunger)  
[Sanity](#sanity)  
[Damage Absorption](#damage-absorption)  
[Player Damage Absorption](#player-damage-absorption)  
[Ignores Spoilage](#ignores-spoilage)  
[Strong Stomach](#strong-stomach)  
[Hunger Kill Rate](#hunger-kill-rate)  
[Hunger Rate](#hunger-rate)  
[Dapperness](#dapperness)  
[Dapperness Multiplier](#dapperness-multiplier)  
[Negative Aura Multiplier](#negative-aura-multiplier)  
[Night Drain Multiplier](#night-drain-multiplier)  
[Damage](#damage)  
[Speed](#speed)  
[Winter Insulation](#winter-insulation)  
[Summer Insulation](#summer-insulation)  

[Components](#components)  
[Tags](#tags)  


#### Health
Health defines the maximum amount of health the character has.  
It is defined in the game's health component as maxhealth, and modified through inst.components.health:SetMaxHealth(amount).  
This value is set in data/scripts/modtuning.lua as HEALTH.  

#### Hunger
Hunger defines the maximum amount of hunger the character has. It decreases over time and can be restored with food.  
It is defined in the game's hunger component as max, and modified through inst.components.hunger:SetMax(amount).  
This value is set in data/scripts/modtuning.lua as HUNGER.  

#### Sanity
Sanity defines the maximum amount of sanity the character has. It decreases over time, in the darkness, near monsters and when using magic weapons among other things.  
It is defined in the game's sanity component as max, and modified through inst.components.sanity:SetMax(amount).
This value is set in data/scripts/modtuning.lua as SANITY.  

#### Damage Absorption
Damage Absorption defines the amount of damage mitigated from incoming damage.