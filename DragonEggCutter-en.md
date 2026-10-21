# Dragon Egg Cutter (English)

[Back to the wiki home](Home) · [Dragon-Egg-Schneider auf Deutsch](DragonEggCutter-de)

The Dragon Egg Cutter is a configurable item that lets players break dragon eggs in non-Creative game modes. With a valid configured item in the main hand, left-clicking a dragon egg removes the block and drops a dragon egg.

## Enabling and protection

Enable the addon in the main configuration:

~~~yaml
DragonEgg: true
~~~

The optional PlotSquared check can also be configured in the main file:

~~~yaml
PlotSquaredCheck: true
PlotSquaredWorld: world
~~~

When PlotSquared is installed and the check is enabled, cutting eggs in the configured world is limited to plots where the player is the owner, trusted, or a member. The check does not apply outside that world. The cutter does not work in Creative mode.

## Configuring items

Items are defined in Addons/dragonegg.yml. Each top-level YAML key is a config name used to grant that item. Example:

~~~yaml
DragonEggCutter:
  NAME: '&f&lDragon Egg Cutter'
  ID: '1700003'
  Lore: '&5Dragon-Egg-Schneider'
  MATERIAL: SHEARS
~~~

- MATERIAL selects the Bukkit item type.
- NAME sets the display name. Legacy color codes using & are supported.
- ID is the CustomModelData used to identify the item.
- Lore is a required lore line. The plugin identifies a valid cutter by its CustomModelData and lore text.

Add more entries to define additional grantable items. The file is read on startup and by /ethriaaddon reload.

## Commands

~~~text
/dragoneggcutter give <Player> <Config-Key> [Amount]
/dragoneggcutter give player <Config-Key> [Amount]
~~~

The first form gives the configured item to an online player. The second form gives it to the command sender and can only be used in-game. Amount is optional and defaults to 1. Any amount that does not fit in the target inventory is dropped at their location.

## Permission

- ethriaaddons.command.dragoneggcutter.give: grant configured items.
- ethriaaddons.command.dragoneggcutter.*: parent permission for the Dragon Egg Cutter addon.
- ethriaaddons.admin: inherits all EthriaAddons admin permissions; granted to operators by default.

The addon permissions are otherwise disabled by default.
