# Install and first steps

[Overview](English) · [Commands](Commands) · [Deutsch](Install-Deutsch)

## Requirements

- Paper API 26.2 and Java 25.
- Vault must be installed because it is declared as a plugin dependency.
- Paid LocateBiome searches also require a plugin that registers a Vault economy provider.
- PlotSquared is only needed for the optional Dragon Egg Cutter plot check.
- CMI and DecentHolograms are optional HoloPanel renderers.

## Installation

1. Place EthriaAddons.jar in your Paper server plugins folder.
2. Make sure Vault and, if needed, your chosen economy provider are installed.
3. Start the server. EthriaAddons creates its main configuration, addon files and language files.
4. Edit plugins/EthriaAddons/config.yml and enable the addons you want to use.
5. Adjust the relevant files under plugins/EthriaAddons/Addons.
6. Grant users the appropriate permissions or assign an administrator permission.
7. Reload settings with /ethriaaddon reload or restart the server.

## Files

- config.yml: addons, language and global settings.
- Addons/dragonegg.yml: configurable Dragon Egg Cutter items.
- Addons/locatebiome.yml: LocateBiome price and cooldown.
- Addons/HoloPanel/holopanel.yml: database and HoloPanel renderer.
- Addons/HoloPanel/HolopanelGUi.yml: GUI layout and options.
- language/: German and English messages.

More information: [Overview](English), [Commands](Commands), [Permissions](Permissions).
