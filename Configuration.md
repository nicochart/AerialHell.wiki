# Aerial Hell Configuration 

The Config file (config/aerialhell/config.json) allows you to configurate your experience.

<img src="https://github.com/nicochart/AerialHell/blob/main/wiki_images/config/config.png?raw=true" width="700">

- configVersion is not really a parameter. Do not edit this.

At the moment, there is 6 parameters :

- shadowSpreadSpeedMultiplier
- enableShadowBindReloadTexture
- enableShadowBindTextureShift
- doBossGriefing
- useCustomMainMenuBackground
- overworldAbandonnedPortalSpacingOverride

"Client Side" parameters have to be edited in your .minecraft folder.
"Server Side" parameters can be edited client side if you are playing in single player. But if you play on a dedicated server, the server config value will be used.

## configVersion 

**Default value** : depends on the version of the mod you are playing

**Side** : Client and Server

This string is not really a parameter. It is only used for config versioning system, creating backup in case of outdated config.

When the mod is updated and new parameters are added in the config file, the required configVersion will update. If the mods detects an outdated configVersion in your (old) config file, a backup of your (old) config file will be created, and a new config file will be generated.

Do not modify this

## shadowSpreadSpeedMultiplier

**Default value** : 1.0

**Side** : Server

This defines the chances for a shadow block to spread to other blocks (like corruption).
It's a (float) speed multiplier, so 0.0 disables shadow spreading ; between 0.0 and 1.0 is slower than normal, 1.0 is normal, and more than 1.0 is faster than normal.

The higher the value, the greater the chances of spreading. This value is physically limited by the world RandomTickSpeed
Recommended for low configuration servers : 0.5 (very low configuration : 0.0)

## enableShadowBindReloadTexture

**Default value** : true

**Side** : Client and Server

This parameter enables (true) or disables (false) the automatic texture reload caused by Shadow Bind II effect (given by equipped Shadow Armor) or when losing Shadow Bind effect.

Recommended for low configurations : false

This parameter is both client and server because it has a special behavior :
- If server value is "false", it will override client value (the texture won't reload for any player on the server).
- If the server value is true, it will take the client (local) value.

## enableShadowBindTextureShift

**Default value** : true

**Side** : Client (independant of server value)

Some blocks texture change ("shift") when you are Shadow Bind. For example, Stellar Grass Block and Shadow Grass Block exchange their textures.
Setting this to false will disable texture shift (no texture will change if you are shadow bind).

Recommended for low configurations : false

## doBossGriefing

**Default value** : true

**Side** : Server

Determines whether the bosses should grief or not.

Setting it to true allows bosses to grief; false prevents them to grief.

Grief includes : Bosses making roof blocks fall, Chained God walking-destroy blocks, and Lilith transforming nearby blocks during her transformation.

Recommended for low configurations : false

## useCustomMainMenuBackground

**Default value** : true

**Side** : Client

Determines whether the Aerial Hell custom main menu background panorama is used.

True displays the custom mod panorama.

False disables the custom panorama and falls back to the default background or let other mods decide.

## overworldAbandonnedPortalSpacingOverride

**Default value** : 60

**Side** : Server

This integer defines the Overworld Abandonned Portal structure spacing. This value should be between 9 and 4096.

Lower value results in Overworld Abandonned Portal generating closer to each other, in greater quantity, making them more and more common.

Conversely, larger values results in making them rarer and rarer.