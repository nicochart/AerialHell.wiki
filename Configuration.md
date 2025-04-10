# Aerial Hell Configuration 

The Config file (config/aerialhell/config.json) allows you to configurate your experience.

At the moment, there is 3 parameters :
- ShadowSpreadSpeedMultiplier
- enableShadowBindReloadTexture
- enableShadowBindTextureShift


## ShadowSpreadSpeedMultiplier

**Default value** : 1.0

This defines the chances for a shadow block to spread to other blocks (like corruption).
It's a speed multiplier, so 0.0 disables shadow spreading ; between 0.0 and 1.0 is slower than normal, 1.0 is normal, and more than 1.0 is faster than normal.

The higher the value, the greater the chances of spreading. This value is physically limited by the world RandomTickSpeed
Recommended for low configuration servers : 0.5 (very low configuration : 0.0)

## enableShadowBindReloadTexture

**Default value** : true

This parameter enables (true) or disables (false) the automatic texture reload caused by Shadow Bind II effect (given by equipped Shadow Armor) or when losing Shadow Bind effect.

Recommended for low configurations : false

## enableShadowBindTextureShift

**Default value** : true

Some blocks texture change ("shift") when you are Shadow Bind. For example, Stellar Grass Block and Shadow Grass Block exchange their textures.
Setting this to false will disable texture shift (no texture will change if you are shadow bind).

Recommended for low configurations : false