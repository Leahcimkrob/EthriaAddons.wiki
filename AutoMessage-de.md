# AutoMessage

[Übersicht](Deutsch) · [Befehle](Befehle) · [Berechtigungen](Berechtigungen) · [English](AutoMessage-en)

AutoMessage verwaltet Nachrichten für den Chat des jeweiligen Paper-Servers. Jede Nachricht hat einen Namen, einen mehrzeiligen Text, ein optionales Item und einen Aktiv-Status. Das Item wird als Base64 in der Datenbank gespeichert. Die Datenbank ist unabhängig von HoloPanel konfigurierbar.

## Nachrichtenübersicht und Bearbeitung

Mit `/automessage editor` öffnet sich die Übersicht. Das Nachrichten-Item zeigt den Namen; direkt darunter befindet sich das Status-Item. Ein Klick auf den Status schaltet die Nachricht zwischen aktiv und deaktiviert um.

- **Shift-Linksklick** auf ein Nachrichten-Item zeigt eine Vorschau im eigenen Chat.
- **Rechtsklick** öffnet die Detail-GUI.
- In der Detail-GUI öffnet die Truhe die Item-Bearbeitung. Das Item wird beim Schließen gespeichert.
- Die Werkbank öffnet die Textbearbeitung: Linksklick zeigt eine Vorschau im eigenen Chat, Rechtsklick öffnet den Paper-Dialog für Name und Nachricht.
- Das Lösch-Item startet die Löschbestätigung.

Eine Vorschau zeigt eine Trennzeile und danach jede Nachrichtenzeile einzeln. Beim Aufruf über `/automessage view <Name>` wird die Nachricht an alle Spielenden auf diesem Server ausgegeben. Das konfigurierte Präfix steht vor jeder Zeile.

## Automatische Ausgabe

Der Scheduler liest die Nachrichten aus der AutoMessage-Datenbank und sendet eine Nachricht pro Intervall. Berücksichtigt werden nur aktive Nachrichten mit Text, die dem aktuellen Server zugeordnet sind. Die Auswahlreihenfolge wird über `AutomessageView` festgelegt:

| Wert | Auswahl |
| --- | --- |
| `RANDOM` | Wählt bei jedem Intervall zufällig eine passende Nachricht. |
| `ASC` | Geht wiederholt in aufsteigender ID-Reihenfolge durch die Nachrichten. |
| `DESC` | Geht wiederholt in absteigender ID-Reihenfolge durch die Nachrichten. |

## Konfiguration

Die Datei `plugins/EthriaAddons/Addons/AutoMesssage/automessage.yml` enthält die AutoMessage-Einstellungen:

| Schlüssel | Bedeutung |
| --- | --- |
| `database.type` | Datenbanktyp: `sqlite` oder `mysql`. |
| `database.sqlite.file` | SQLite-Datei relativ zum Plugin-Datenordner; Standard: `automessage.db`. |
| `database.mysql.*` | Verbindungsdaten für die separate MySQL-Datenbank. |
| `AutomessageInterval` | Zeit zwischen automatischen Nachrichten in Minuten. |
| `AutomessageView` | Reihenfolge der automatischen Auswahl: `RANDOM`, `ASC` oder `DESC`. |
| `AutomessageDefaultText` | YAML-Liste mit je einer Textzeile. Diese Zeilen werden beim Erstellen als Standardtext übernommen. |

Der Servername wird über LuckPerms bestimmt und beim Erstellen in der Datenbank hinterlegt. Die Hauptdatei `plugins/EthriaAddons/config.yml` enthält `AutoMessage: true` zum Aktivieren des Addons und `AutomessagePrefix` für das Präfix vor jeder Chatzeile.

Das Layout der GUIs, Slots, Materialien und optionalen HeadDatabase- oder ItemsAdder-Buttons steht in `automessageGUi.yml` im selben Ordner. Änderungen an den Konfigurationen werden mit `/ethriaaddon reload` neu geladen. `/automessage reload` lädt die AutoMessage-Konfiguration erneut.

## Befehle und Rechte

Die Befehle und ihre Unterberechtigungen sind in der [Befehlsübersicht](Befehle) und [Berechtigungsübersicht](Berechtigungen) aufgeführt. Alle AutoMessage-Unterberechtigungen sind standardmäßig OP-Rechte; `help` benötigt keine spezielle Berechtigung.
