# EthriaAddons – Overview

[Home and language selection](Home) · [Deutsche Übersicht](Deutsch)

EthriaAddons bundles several addons for Paper servers. Each addon can be enabled or disabled individually in the main configuration.

## Addons

- **Dragon Egg Cutter:** Configurable items break dragon eggs with a left-click. Item types, names, lore and CustomModelData are configured in Addons/dragonegg.yml.
- **LocateBiome:** Searches for a specified biome in the current world. A successful search charges the configured Vault fee and starts a cooldown.
- **HoloPanel:** Manages formatted text panels with multiple placements, a GUI editor, and optional CMI or DecentHolograms renderers.
- **AutoMessage:** Manages server-specific chat messages with a GUI editor, a separate SQLite or MySQL database and timed broadcasts of active messages.
- **ViewNBT:** Displays serialized item data in a Paper dialog, with clipboard support and an item comparison GUI.

## Using the addons

Commands are grouped by addon. See the complete [command reference](Commands) and [permissions](Permissions).

## Configuration

The main file plugins/EthriaAddons/config.yml enables or disables addons. Addon settings are in the Addons subfolder; language and plugin messages are in language. Reloading the plugin configuration adds new defaults and rereads addon settings.

## Required and optional plugins

Vault is a plugin dependency. LocateBiome also needs an active Vault economy provider to process searches and fees. PlotSquared is used for the optional Dragon Egg Cutter plot check. CMI and DecentHolograms are alternative HoloPanel renderers. HeadDatabase can provide optional GUI heads.

## Documentation

- [Install and first steps](Install-English)
- [Commands](Commands)
- [Permissions](Permissions)
- [Dragon Egg Cutter](DragonEggCutter-en)
- [LocateBiome](LocateBiome-en)
- [ViewNBT](ViewNBT-en)
- [HoloPanel Wiki](HoloPanel-en)
- [AutoMessage: features and configuration](AutoMessage-en)

[EthriaAddons on GitHub](https://github.com/Leahcimkrob/EthriaAddons)
