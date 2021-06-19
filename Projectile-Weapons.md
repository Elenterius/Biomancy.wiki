# Guns

## Stats

Attribute         |Description
------------------|----------------------
Fire Rate         |Measured in Rounds Per Second (RPS), indicates how fast the gun can shoot.<br>An Attack Indicator will be drawn under the crosshair to visualize the shoot delay. 
Accuracy          |Measured in percent as fraction (0.5 = 50%, 1 = 100%).<br>Projectiles are affected by gravity and drag which will result in less accurate shots if not accounted for.
Ammo              |Shows current ammo and max ammo capacity.
Reload Time       |Measured in seconds. Switching items will cancel the reload.
Projectile Damage |How much damage one projectile will deal

### Reloading
Usually you have to manually start the gun reload by pressing the appropriate key (it's `v` if not rebound).<br>The gun will only reload when held and any reload progress is cancelled when you switch your held item. During reload an progress indicator will be drawn around the crosshair and the gun will constantly check if enough materials are available to reload the gun. Only once the reload is completed will the required materials be consumed and the ammo set to max.
> **Note:** The guns will always consume the full price to reload ammo regardless how full your ammo is

<img src="https://github.com/Elenterius/Biomancy/blob/main/media/tooth_gun_enchanted.png?raw=true" alt="Tooth Gun Stats" align="right" width="50%">

### Enchantments
Guns are enchantable and accept some vanilla enchantments.

**Applicable Vanilla Enchantments:**
* Power, increases the damage of projectiles
* Quick Charge, reduces the reload time
* Punch, increases knockback

**Applicable [[Mod Enchantments|Enchantments]]:**
* Quick Shot, increases fire rate
* Max Ammo, increases max ammo capacity 

## Tooth Gun
- shoots teeth
- consumes 3x [[Nutrient Paste|Items]] to reload ammo
- attempts to auto reload after the last tooth was shoot

## Withershot
- shoots small wither skulls that behave similar to the projectiles from the Wither Boss
  - explode on impact
  - on kill, heal the shooter by 62.5% of the projectile damage
  - applies a short duration of the wither potion effect
  - not affected by air drag (without gravity they could fly forever)
- consumes 1x Wither Skull to reload ammo