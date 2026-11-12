# HoloPanel: Features (English)

[Back to the English wiki](HoloPanel-en.md) · [Funktionen auf Deutsch](HoloPanel-Funktionen-de.md)

## Panels and editor

A panel has a unique name, a headline, a multiline description, and an optional icon shown in the editor overview. If the headline is empty, the panel name is used. The description appears below the headline with a blank line between them. The icon is saved when its inventory closes.

The overview lists existing panels. From a panel's detail view, you can change its icon, edit its text, get placement tools, or delete it.

## Multiple placements

A panel can have multiple placements. Each placement stores its server, world, coordinates, orientation, and the width and height of the selected area. Placing a panel adds a position; it does not replace existing ones.

Select a flat vertical wall area: both corner blocks must share the same X or Z coordinate. Left-click the first corner and right-click the second. After saving, the hologram appears immediately. It is placed slightly above the selected area and faces the player's side.

Text is scaled down only when it would exceed the selected width or height. Smaller text is never enlarged to fill the area. The hologram background is transparent.

## Renderers

Choose hologram.engine in plugins/EthriaAddons/Addons/HoloPanel/holopanel.yml:

| Value | Behavior |
| --- | --- |
| auto | Prefer CMI, then DecentHolograms, then Paper TextDisplay |
| cmi | Use CMI when enabled |
| decentholograms | Use DecentHolograms when enabled |
| textdisplay | Use Paper TextDisplay entities |

If the selected external renderer is not enabled or fails to render, the plugin falls back to Paper TextDisplay. CMI and DecentHolograms are optional server plugins.

## Data and configuration

holopanel.yml contains database settings. database.type supports SQLite (sqlite) and MySQL (mysql). The MySQL section includes host, port, database, credentials, and the SSL option.

HolopanelGUi.yml controls GUI rows and buttons. Configure the multiline description field height there:

~~~yaml
text-editor:
  description-height: 160
~~~

The value is in pixels and is clamped to 1–512. Configuration files are created on startup; configuration reloads add new defaults while preserving existing values.

## Tools

- The placement tool adds a position for the panel embedded in the tool.
- The removal tool only deletes positions belonging to the selected panel. Left-click a block near the position. A position from another panel is rejected.
- Type exit in chat to cancel tool use and remove HoloPanel tools from your inventory.
- Deleting a panel removes the panel and all of its positions. Deletion requires confirmation.

More topics: [Effects and formatting](HoloPanel-Effects-en.md), [Commands](HoloPanel-Commands-en.md), [Permissions](HoloPanel-Permissions-en.md).

## Overview and teleporting

The panel overview icon lore shows both actions: left-click opens teleport selection, while right-click opens the editor.

If a panel has exactly one saved location on the current server, left-click teleports there directly. If it has multiple locations, a selector opens. Each Ender Eye represents one location; its lore shows the world and coordinates, followed by a blank line and a click-to-teleport hint. Click an Ender Eye to teleport to that location. The selector has three rows for locations and a separate button row.

Teleporting uses the hologram position stored in the database. The horizontal position is adjusted using the 0.05-block wall offset: when the fractional coordinate on the detected X or Z axis is `.05`, `+2` is applied; otherwise, `-2` is applied. Height is calculated from the stored Y coordinate, `+0.25`, and the selected panel height. On arrival, the player faces the hologram.
