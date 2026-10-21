# Commands

[Overview](English) · [Permissions](Permissions) · [Deutsch](Befehle)

Angle brackets mark required arguments; square brackets mark optional arguments. Replace placeholders and do not type the brackets.

| Command | Purpose | Permission |
| --- | --- | --- |
| /ethriaaddon reload | Reload the main config, addon files and language. | ethriaaddons.command.ethriaaddon.reload |
| <code>/locatebiome &lt;Biome&gt;</code> | Search for a biome in the current world. In-game only. | ethriaaddons.command.locatebiome.use |
| <code>/dragoneggcutter give &lt;Player&gt; &lt;Config-Key&gt; [Amount]</code> | Give a configured item to an online player. | ethriaaddons.command.dragoneggcutter.give |
| <code>/dragoneggcutter give player &lt;Config-Key&gt; [Amount]</code> | Give a configured item to yourself. In-game only. | ethriaaddons.command.dragoneggcutter.give |
| /holopanel or /holopanel help | Show HoloPanel help. | No specific permission |
| <code>/holopanel create &lt;Name&gt;</code> | Create a panel name. | ethriaaddons.command.holopanel.create |
| /holopanel editor or /holopanel list | Open the HoloPanel editor. In-game only. | ethriaaddons.command.holopanel.editor |
| <code>/holopanel set &lt;Name&gt;</code> | Get the panel placement tool. In-game only. | ethriaaddons.command.holopanel.set |
| <code>/holopanel remove &lt;Name&gt;</code> | Get the position removal tool for the panel. In-game only. | ethriaaddons.command.holopanel.remove |
| <code>/holopanel delete &lt;Name&gt;</code> | Start panel deletion. | ethriaaddons.command.holopanel.delete |
| /holopanel reload | Reload saved HoloPanel holograms. | ethriaaddons.command.holopanel.reload |

HoloPanel deletions can be confirmed with the chat buttons or by typing confirm or cancel while the prompt is open. These responses are intercepted. /holopanel reload reloads holograms; use /ethriaaddon reload for configuration changes.

Command aliases can be configured under command_aliases in config.yml. The defaults are holo for holopanel and hpcreate for holopanel create.

More topics: [Overview](English), [Permissions](Permissions), [Installation](Install-English).

