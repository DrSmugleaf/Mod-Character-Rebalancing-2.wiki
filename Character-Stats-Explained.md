**Mod Character Rebalancing 2** modifies a set of character stats. The list is below.

## Index
[Health](#health)  
[Hunger](#hunger)  
[Sanity](#sanity)  
[Fire Damage Scale](#fire-damage-scale)
[Damage Absorption](#damage-absorption)  
[Player Damage Absorption](#player-damage-absorption)  
[Ignores Spoilage](#ignores-spoilage)  
[Strong Stomach](#strong-stomach)  
[Can Eat](#can-eat)  
[Prefers Eating](#prefers-eating)  
[Hunger Hurt Rate](#hunger-hurt-rate)  
[Hunger Rate](#hunger-rate)  
[Dapperness](#dapperness)  
[Dapperness Multiplier](#dapperness-multiplier)  
[Negative Aura Multiplier](#negative-aura-multiplier)  
[Night Drain Multiplier](#night-drain-multiplier)  
[Ghost Drain Multiplier](#ghost-drain-multiplier)  
[Damage](#damage)  
[Attack Range](#attack-range)  
[Hit Range](#hit-range)  
[Area Hit Range](#area-damage)  
[Area Damage Percent](#area-damage-percent)  
[Default Damage](#default-damage)  
[Attack Period](#attack-period)  
[Speed](#speed)  
[Maximum Temperature](#maximum-temperature)  
[Minimum Temperature](#minimum-temperature)  
[Overheat Temperature](#overheat-temperature)  
[Temperature Hurt Rate](#temperature-hurt-rate)  
[Winter Insulation](#winter-insulation)  
[Summer Insulation](#summer-insulation)  

[Components](#components)  
[Tags](#tags)  

## Stats  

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
Damage Absorption defines the amount of damage mitigated from incoming damage not dealt by players.  
It is defined in the game's health component as absorb, and modified through inst.components.health:SetAbsorptionAmount(amount).  
This value is set in data/scripts/modtuning.lua as ABSORB.  

#### Player Damage Absorption
Player Damage Absorption defines the amount of damage mitigated from incoming damage dealt by players.  
It is defined in the game's health component as playerabsorb, and modified through inst.components.health:SetAbsorptionAmountFromPlayer(amount).  
This value is set in data/scripts/modtuning.lua as PLAYER_ABSORB.  

#### Ignores Spoilage
Ignores Spoilage defines if a character ignores the penalties from a food item being stale or spoiled.  
It is defined in the game's eater component as ignoresspoilage, and modified through inst.components.eater.ignoresspoilage = true/false.  
This value is set in data/scripts/modtuning.lua as IGNORES_SPOILAGE.  

#### Strong Stomach
Strong Stomach defines if a food item will decrease health or sanity from the player when eaten.  
It is defined in the game's eater component as strongstomach, and modified through inst.components.eater.strongstomach = true/false.  
This value is set in data/scripts/modtuning.lua as STRONG_STOMACH.  

#### Hunger Hurt Rate