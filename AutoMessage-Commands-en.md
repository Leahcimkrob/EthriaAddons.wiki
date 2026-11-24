# AutoMessage: Commands (English)

[Overview](AutoMessage-Overview-en) · [Features and configuration](AutoMessage-en) · [Befehle auf Deutsch](AutoMessage-Befehle-de)

| Command | Function | Permission |
| --- | --- | --- |
| `/automessage` or `/automessage help` | Show AutoMessage help. | No specific permission |
| `/automessage create <Name>` | Create a message. | `ethriaaddons.command.automessage.create` |
| `/automessage editor` | Open the message overview. | `ethriaaddons.command.automessage.editor` |
| `/automessage view <Name>` | Broadcast a message to all players on this server. | `ethriaaddons.command.automessage.view` |
| `/automessage preview <Name>` | Show the message only to yourself. | `ethriaaddons.command.automessage.view` |
| `/automessage delete <Name>` | Delete a message. | `ethriaaddons.command.automessage.delete` |
| `/automessage config` | Open settings for interval, order and default text. | `ethriaaddons.command.automessage.config` |
| `/automessage debug` | Show the server name and time until the next automatic message. | `ethriaaddons.command.automessage.debug` |
| `/automessage reload` | Reload AutoMessage configuration. | `ethriaaddons.command.automessage.reload` |
| `/automessage convert <sqlite|mysql> <sqlite|mysql>` | Merge messages between the configured databases. | `ethriaaddons.command.automessage.convert` |

Shift-left-clicking a message in the overview runs `view`. Manual broadcast and preview work even if the message is disabled on this server.
