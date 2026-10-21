# LocateBiome (English)

[Back to the wiki home](Home) · [LocateBiome auf Deutsch](LocateBiome-de)

LocateBiome searches the current world for a biome and returns coordinates at a suitable surface location. The search runs asynchronously. The coordinates are clickable, and their hover text describes the teleport action.

## Enabling and settings

Enable the addon in the main configuration:

~~~yaml
LocateBiome: true
~~~

Additional settings are in Addons/locatebiome.yml:

~~~yaml
Money: 125000
Timeout: 180
~~~

- Money is the price of a successful search.
- Timeout is the cooldown in minutes. It starts after a successful paid search and is tracked per player.
- Enabled: false can optionally be added to this file to disable the addon as well. It is enabled by default.

A Vault economy provider must be available. If the player cannot afford the price, no coordinates are returned and no money is withdrawn. No charge is made when no matching biome is found within the search area.

The implementation samples biome positions every 16 blocks at Y=0 within a horizontal area of approximately 10,000 blocks around the player. The returned coordinates are then moved to a surface location above a solid block. This is a grid search and does not guarantee the geometrically nearest match.

## Command

~~~text
/locatebiome <Biome>
~~~

Enter a Bukkit biome name, such as PLAINS, DESERT, or CHERRY_GROVE. Tab completion suggests matching names. The command is player-only and searches the player's current world.

## Permission

- ethriaaddons.command.locatebiome.use: use LocateBiome.
- ethriaaddons.command.locatebiome.*: parent permission for LocateBiome.
- ethriaaddons.admin: inherits all EthriaAddons admin permissions; granted to operators by default.

The addon permissions are otherwise disabled by default. The effective permission is hardcoded by the plugin. The Perm entry in locatebiome.yml does not change it.
