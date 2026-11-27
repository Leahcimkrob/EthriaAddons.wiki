# Permissions

[Overview](English) · [Commands](Commands) · [Deutsch](Berechtigungen)

Most individual permissions are disabled by default. AutoMessage permissions and ethriaaddons.admin default to OP. A permissions plugin can override these defaults.

| Permission | Access | Default |
| --- | --- | --- |
| ethriaaddons.admin | All EthriaAddons command permissions, including reload. | OP |
| ethriaaddons.command.* | Parent permission for all addon commands. | None |
| ethriaaddons.command.ethriaaddon.reload | Reload configuration and language. | None |
| ethriaaddons.command.locatebiome.use | Use LocateBiome. | None |
| ethriaaddons.command.viewnbt | View item data and compare items. | OP |
| ethriaaddons.command.locatebiome.* | LocateBiome permissions. | None |
| ethriaaddons.command.dragoneggcutter.give | Give Dragon Egg Cutter items. | None |
| ethriaaddons.command.dragoneggcutter.* | Dragon Egg Cutter permissions. | None |
| ethriaaddons.command.holopanel.create | Create panel names. | None |
| ethriaaddons.command.holopanel.editor | Open the HoloPanel editor. | None |
| ethriaaddons.command.holopanel.set | Get the HoloPanel placement tool. | None |
| ethriaaddons.command.holopanel.remove | Get the HoloPanel position removal tool. | None |
| ethriaaddons.command.holopanel.delete | Delete HoloPanels and confirm deletion. | None |
| ethriaaddons.command.holopanel.reload | Reload saved holograms. | None |
| ethriaaddons.command.holopanel.* | All HoloPanel permissions. | None |
| ethriaaddons.command.automessage.create | Create AutoMessages. | OP |
| ethriaaddons.command.automessage.editor | Open the AutoMessage editor. | OP |
| ethriaaddons.command.automessage.view | Broadcast AutoMessages in chat. | OP |
| ethriaaddons.command.automessage.delete | Delete AutoMessages. | OP |
| ethriaaddons.command.automessage.config | Change AutoMessage settings. | OP |
| ethriaaddons.command.automessage.debug | View AutoMessage debug information. | OP |
| ethriaaddons.command.automessage.reload | Reload AutoMessage configuration. | OP |
| ethriaaddons.command.automessage.* | All AutoMessage permissions. | OP |

Parent permissions inherit their child permissions. /holopanel help does not require a HoloPanel-specific permission. See the addon pages for details.

More topics: [Overview](English), [Commands](Commands), [Dragon Egg Cutter](DragonEggCutter-en), [LocateBiome](LocateBiome-en), [HoloPanel permissions](HoloPanel-Permissions-en).

AutoMessage permissions default to OP. `/automessage help` does not require a specific permission. See [AutoMessage](AutoMessage-en) for details.
