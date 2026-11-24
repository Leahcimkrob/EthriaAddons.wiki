# AutoMessage: Features (English)

[Overview](AutoMessage-Overview-en) · [Effects and formatting](AutoMessage-Effects-en) · [AutoMessage commands](AutoMessage-Commands-en) · [Permissions](Permissions) · [Funktionen auf Deutsch](AutoMessage-de)

AutoMessage manages chat messages for Paper servers. Each message has a name, multiline text and an optional item. The item is stored in the database as Base64. AutoMessage uses a database configuration separate from HoloPanel.

## Messages and editor

Run `/automessage editor` to open the overview. Each message item displays its name and server assignments. The wool block below it shows whether the message is enabled on the current server. Clicking it toggles the current server assignment, which controls automatic broadcasting.

- **Shift-left-click** a message item to run the message through `/automessage view` and broadcast it to all players.
- **Right-click** to open the detail GUI.
- In the detail GUI, the chest opens item editing. The item is saved when the inventory closes.
- The crafting table opens text editing: left-click previews the message in your own chat; right-click opens the Paper dialog for its name and text.
- The delete item starts a deletion confirmation.

`/automessage preview <Name>` shows a preview only to you. `/automessage view <Name>` broadcasts the message to all players on the current server. Both manual commands work regardless of server assignment and wool-block status. The configured prefix is added before every line.

## Server assignments and database conversion

Set `crossserver: true` in `automessage.yml` to enable the per-message server assignment GUI. When `crossserver: false`, that GUI is hidden, but the wool block can still toggle the local server assignment. New messages are assigned to the current server by default.

`/automessage convert <sqlite|mysql> <sqlite|mysql>` merges messages from the source database into the target. Messages with the same name and description are treated as the same message and their server assignments are combined. If the name matches but the description differs, the imported message is added with a unique name suffix. Message and server IDs are mapped to the IDs in the target database.

## Automatic messages

The scheduler reads messages from the AutoMessage database and broadcasts one message per interval. It only considers active messages with text that are assigned to the current server. `AutomessageView` controls the selection order:

| Value | Selection |
| --- | --- |
| `RANDOM` | Selects a matching message randomly at each interval. |
| `ASC` | Repeats through assigned messages in ascending message ID order. |
| `DESC` | Repeats through assigned messages in descending message ID order. |

Activation is tracked per server assignment. A disabled message can still be triggered manually with `view` or `preview`.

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
| `crossserver` | Enables the GUI for assigning a message to multiple servers. |

LuckPerms is used to determine the server name, which is stored when a message is created. The main `plugins/EthriaAddons/config.yml` contains `AutoMessage: true` to enable the addon and `AutomessagePrefix` for the prefix added to each chat line.

GUI layouts, slots, materials and optional HeadDatabase or ItemsAdder buttons are configured in `automessageGUi.yml` in the same directory. Use `/ethriaaddon reload` to reload configuration files. `/automessage reload` reloads the AutoMessage configuration.

More topics: [Effects and formatting](AutoMessage-Effects-en), [AutoMessage commands](AutoMessage-Commands-en), [Permissions](Permissions).
