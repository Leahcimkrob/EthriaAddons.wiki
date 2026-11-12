# AutoMessage

[Overview](English) · [Commands](Commands) · [Permissions](Permissions) · [Deutsch](AutoMessage-de)

AutoMessage manages chat messages for the current Paper server. Each message has a name, multiline text, an optional item and an active state. The item is stored in the database as Base64. AutoMessage uses a database configuration separate from HoloPanel.

## Message overview and editing

Run `/automessage editor` to open the overview. Each message item displays its name, with its status item directly below it. Clicking the status toggles the message between active and disabled.

- **Shift-left-click** a message item to preview it in your own chat.
- **Right-click** to open the detail GUI.
- In the detail GUI, the chest opens item editing. The item is saved when the inventory closes.
- The crafting table opens text editing: left-click previews the message in your own chat; right-click opens the Paper dialog for its name and text.
- The delete item starts a deletion confirmation.

A preview displays a divider followed by each message line. `/automessage view <Name>` broadcasts the message to players on the current server. The configured prefix is added before every line.

## Automatic messages

The scheduler reads messages from the AutoMessage database and broadcasts one message per interval. It only considers active messages with text that are assigned to the current server. `AutomessageView` controls the selection order:

| Value | Selection |
| --- | --- |
| `RANDOM` | Selects a matching message randomly at each interval. |
| `ASC` | Repeats through messages in ascending ID order. |
| `DESC` | Repeats through messages in descending ID order. |

## Configuration

AutoMessage settings are in `plugins/EthriaAddons/Addons/AutoMesssage/automessage.yml`:

| Key | Purpose |
| --- | --- |
| `database.type` | Database type: `sqlite` or `mysql`. |
| `database.sqlite.file` | SQLite file relative to the plugin data folder; default: `automessage.db`. |
| `database.mysql.*` | Connection settings for the separate MySQL database. |
| `AutomessageInterval` | Time between automatic messages, in minutes. |
| `AutomessageView` | Automatic selection order: `RANDOM`, `ASC` or `DESC`. |
| `AutomessageDefaultText` | YAML list with one message line per entry. New messages use these lines as their initial text. |

LuckPerms is used to determine the server name, which is stored when a message is created. The main `plugins/EthriaAddons/config.yml` contains `AutoMessage: true` to enable the addon and `AutomessagePrefix` for the prefix added to each chat line.

GUI layouts, slots, materials and optional HeadDatabase or ItemsAdder buttons are configured in `automessageGUi.yml` in the same directory. Use `/ethriaaddon reload` to reload configuration files. `/automessage reload` reloads the AutoMessage configuration.

See the [command reference](Commands) and [permissions](Permissions) for commands and their sub-permissions. AutoMessage sub-permissions default to OP; `help` does not require a specific permission.
