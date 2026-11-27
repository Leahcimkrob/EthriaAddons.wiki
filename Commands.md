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
| /automessage or /automessage help | Show AutoMessage help. | No specific permission |
| <code>/automessage create &lt;Name&gt;</code> | Create a message using the configured default text. | ethriaaddons.command.automessage.create |
| /automessage editor | Open the message overview. | ethriaaddons.command.automessage.editor |
| <code>/automessage view &lt;Name&gt;</code> | Broadcast a message in chat on its assigned server. | ethriaaddons.command.automessage.view |
| <code>/automessage delete &lt;Name&gt;</code> | Delete a message. | ethriaaddons.command.automessage.delete |
| /automessage config | Open the GUI for interval, order and default text. | ethriaaddons.command.automessage.config |
| /automessage debug | Show server name and time until the next message. | ethriaaddons.command.automessage.debug |
| /automessage reload | Reload AutoMessage configuration. | ethriaaddons.command.automessage.reload |
| /viewnbt | Show serialized data for the item in the main hand. | ethriaaddons.command.viewnbt |
| /viewnbt compare | Open the comparison GUI for two items. | ethriaaddons.command.viewnbt |
| <code>/viewnbt compare &lt;Inventory-Slot&gt;</code> | Compare the held item with the item in an inventory slot. | ethriaaddons.command.viewnbt |

HoloPanel deletions can be confirmed with the chat buttons or by typing confirm or cancel while the prompt is open. These responses are intercepted. /holopanel reload reloads holograms; use /ethriaaddon reload for configuration changes.

Command aliases can be configured under command_aliases in config.yml. The defaults are holo for holopanel and hpcreate for holopanel create.

More topics: [Overview](English), [Permissions](Permissions), [Installation](Install-English).

In the AutoMessage overview, shift-left-click previews a message in your own chat; right-click opens its details. See [AutoMessage](AutoMessage-en) for GUI behavior and scheduler settings.

