# AutoMessage: Befehle (Deutsch)

[Übersicht](AutoMessage-Übersicht-de) · [Funktionen und Konfiguration](AutoMessage-de) · [Commands in English](AutoMessage-Commands-en)

| Befehl | Funktion | Berechtigung |
| --- | --- | --- |
| `/automessage` oder `/automessage help` | AutoMessage-Hilfe anzeigen. | Keine spezielle Berechtigung |
| `/automessage create <Name>` | Nachricht erstellen. | `ethriaaddons.command.automessage.create` |
| `/automessage editor` | Nachrichtenübersicht öffnen. | `ethriaaddons.command.automessage.editor` |
| `/automessage view <Name>` | Nachricht an alle Spieler dieses Servers senden. | `ethriaaddons.command.automessage.view` |
| `/automessage preview <Name>` | Nachricht nur für dich anzeigen. | `ethriaaddons.command.automessage.view` |
| `/automessage delete <Name>` | Nachricht löschen. | `ethriaaddons.command.automessage.delete` |
| `/automessage config` | GUI für Intervall, Reihenfolge und Standardtext öffnen. | `ethriaaddons.command.automessage.config` |
| `/automessage debug` | Servername und Zeit bis zur nächsten automatischen Nachricht anzeigen. | `ethriaaddons.command.automessage.debug` |
| `/automessage reload` | AutoMessage-Konfiguration neu laden. | `ethriaaddons.command.automessage.reload` |
| `/automessage convert <sqlite|mysql> <sqlite|mysql>` | Nachrichten zwischen den konfigurierten Datenbanken zusammenführen. | `ethriaaddons.command.automessage.convert` |

Shift-Linksklick auf eine Nachricht in der Übersicht löst `view` aus. Die manuelle Ausgabe und Vorschau funktionieren auch dann, wenn die Nachricht auf diesem Server deaktiviert ist.
