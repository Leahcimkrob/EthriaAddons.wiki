# HoloPanel: Commands (English)

[Back to the English wiki](HoloPanel-en.md) · [Befehle auf Deutsch](HoloPanel-Befehle-de.md)

| Command | Purpose | Permission |
| --- | --- | --- |
| /holopanel help | Show command help. Help also opens when no subcommand is provided. | No HoloPanel-specific permission |
| /holopanel create &lt;Name&gt; | Create a panel name in the database. | ethriaaddons.command.holopanel.create |
| /holopanel editor | Open the editor overview. list is an alias. | ethriaaddons.command.holopanel.editor |
| /holopanel set &lt;Name&gt; | Get the placement tool for the named panel. | ethriaaddons.command.holopanel.set |
| /holopanel remove &lt;Name&gt; | Get the position removal tool for the named panel. | ethriaaddons.command.holopanel.remove |
| /holopanel delete &lt;Name&gt; | Start the panel deletion confirmation. | ethriaaddons.command.holopanel.delete |
| /holopanel reload | Reload saved holograms from the database. | ethriaaddons.command.holopanel.reload |

## Confirming or cancelling deletion

After /holopanel delete &lt;Name&gt;, click the Confirm or Cancel chat button. Alternatively, type confirm or cancel in chat. The response is intercepted and is not publicly broadcast. The prompt expires after 30 seconds.

When deletion was started in the editor, the overview opens again after successful confirmation. A command-started deletion does not open a GUI.

## Names with spaces

Panel names may contain multiple words. Enter the full name after the subcommand, for example /holopanel set Spawn Entrance.

Commands that give a tool or open a GUI are player-only. Panel creation can also be run from the console.

More topics: [Features](HoloPanel-Features-en.md), [Effects](HoloPanel-Effects-en.md), [Permissions](HoloPanel-Permissions-en.md).
