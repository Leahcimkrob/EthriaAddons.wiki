# AutoMessage: Funktionen (Deutsch)

[Übersicht](AutoMessage-Übersicht-de) · [Effekte und Formatierung](AutoMessage-Effekte-de) · [AutoMessage-Befehle](AutoMessage-Befehle-de) · [Berechtigungen](Berechtigungen) · [Features in English](AutoMessage-en)

AutoMessage verwaltet Nachrichten für Paper-Server. Jede Nachricht hat einen Namen, einen mehrzeiligen Text und ein optionales Item. Das Item wird als Base64 in der Datenbank gespeichert. Die Datenbank ist unabhängig von HoloPanel konfigurierbar.

## Nachrichten und Editor

Mit `/automessage editor` öffnet sich die Übersicht. Das Nachrichten-Item zeigt den Namen und die Serverzuordnungen. Der Wollblock darunter zeigt, ob die Nachricht auf diesem Server aktiv ist. Ein Klick schaltet die Zuordnung zum aktuellen Server um. Diese Zuordnung steuert die automatische Ausgabe.

- **Shift-Linksklick** auf ein Nachrichten-Item löst die Nachricht mit `/automessage view` aus und sendet sie an alle Spieler.
- **Rechtsklick** öffnet die Detail-GUI.
- In der Detail-GUI öffnet die Truhe die Item-Bearbeitung. Das Item wird beim Schließen gespeichert.
- Die Werkbank öffnet die Textbearbeitung: Linksklick zeigt eine Vorschau im eigenen Chat, Rechtsklick öffnet den Paper-Dialog für Name und Nachricht.
- Das Lösch-Item startet die Löschbestätigung.

`/automessage preview <Name>` zeigt eine Vorschau nur im eigenen Chat. `/automessage view <Name>` sendet die Nachricht an alle Spielenden auf diesem Server. Beide manuellen Befehle funktionieren unabhängig von der Serverzuordnung und dem Status im Wollblock. Das konfigurierte Präfix steht vor jeder Zeile.

## Serverzuordnung und Datenbankkonvertierung

Mit `crossserver: true` in `automessage.yml` können Nachrichten in der Server-GUI mehreren Servern zugeordnet werden. Bei `crossserver: false` bleibt die Server-GUI ausgeblendet; die lokale Zuordnung lässt sich weiterhin über den Wollblock umschalten. Neue Nachrichten werden dem aktuellen Server zugeordnet.

`/automessage convert <sqlite|mysql> <sqlite|mysql>` führt Nachrichten aus der Quell-Datenbank in die Zieldatenbank zusammen. Stimmen Name und Beschreibung überein, wird die vorhandene Nachricht verwendet und ihre Serverzuordnungen werden ergänzt. Bei gleichem Namen mit abweichender Beschreibung wird eine zusätzliche Nachricht mit eindeutigem Namenssuffix angelegt. Nachrichten- und Server-IDs werden beim Zusammenführen auf die IDs der Zieldatenbank abgebildet.

## Automatische Ausgabe

Der Scheduler liest die Nachrichten aus der AutoMessage-Datenbank und sendet eine Nachricht pro Intervall. Berücksichtigt werden nur aktive Nachrichten mit Text, die dem aktuellen Server zugeordnet sind. Die Auswahlreihenfolge wird über `AutomessageView` festgelegt:

| Wert | Auswahl |
| --- | --- |
| `RANDOM` | Wählt bei jedem Intervall zufällig eine passende Nachricht. |
| `ASC` | Geht wiederholt in aufsteigender Nachrichten-ID-Reihenfolge durch die zugeordneten Nachrichten. |
| `DESC` | Geht wiederholt in absteigender Nachrichten-ID-Reihenfolge durch die zugeordneten Nachrichten. |

Der Aktivierungsstatus gilt pro Serverzuordnung. Eine deaktivierte Nachricht kann weiterhin manuell mit `view` oder `preview` ausgelöst werden.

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
| `crossserver` | Aktiviert die GUI zur Zuordnung einer Nachricht an mehrere Server. |

Der Servername wird über LuckPerms bestimmt und beim Erstellen in der Datenbank hinterlegt. Die Hauptdatei `plugins/EthriaAddons/config.yml` enthält `AutoMessage: true` zum Aktivieren des Addons und `AutomessagePrefix` für das Präfix vor jeder Chatzeile.

Das Layout der GUIs, Slots, Materialien und optionalen HeadDatabase- oder ItemsAdder-Buttons steht in `automessageGUi.yml` im selben Ordner. Änderungen an den Konfigurationen werden mit `/ethriaaddon reload` neu geladen. `/automessage reload` lädt die AutoMessage-Konfiguration erneut.

## Weitere Themen

Weitere Themen: [Effekte und Formatierung](AutoMessage-Effekte-de), [AutoMessage-Befehle](AutoMessage-Befehle-de), [Berechtigungen](Berechtigungen).
