# HoloPanel: Funktionen (Deutsch)

[Zur deutschen Wiki-Übersicht](HoloPanel-de.md) · [Functions in English](HoloPanel-Features-en.md)

## Panels und Editor

Ein Panel hat einen eindeutigen Namen, eine Überschrift, eine mehrzeilige Beschreibung und ein optionales Symbol für die Editor-Übersicht. Ist die Überschrift leer, wird der Panel-Name angezeigt. Die Beschreibung steht mit einer Leerzeile unter der Überschrift. Das Symbol wird beim Schließen des Itemfensters gespeichert.

Die Übersicht zeigt vorhandene Panels. In der Detailansicht kannst du das Symbol ändern, Text bearbeiten, Platzierungswerkzeuge ausgeben oder das Panel löschen.

## Mehrere Positionen

Ein Panel kann mehrere Positionen haben. Jede Position speichert Server, Welt, Koordinaten, Ausrichtung sowie Breite und Höhe des ausgewählten Bereichs. Ein Setzvorgang fügt eine weitere Position hinzu; er ersetzt keine bereits gespeicherte Position.

Wähle eine flache senkrechte Wandfläche: Die beiden Eckblöcke müssen dieselbe X- oder Z-Koordinate haben. Linksklick markiert die erste Ecke, Rechtsklick die zweite. Das Hologramm wird nach erfolgreicher Speicherung direkt angezeigt. Die Höhe wird leicht über der ausgewählten Fläche platziert und die Ausrichtung zeigt zur Spielerseite.

Der Text wird nur verkleinert, wenn er die ausgewählte Breite oder Höhe überschreiten würde. Kleinere Texte werden nicht auf den gesamten Bereich vergrößert. Der Hologramm-Hintergrund ist transparent.

## Renderer

In plugins/EthriaAddons/Addons/HoloPanel/holopanel.yml wählst du unter hologram.engine:

| Wert | Verhalten |
| --- | --- |
| auto | CMI bevorzugen, andernfalls DecentHolograms, sonst Paper TextDisplay |
| cmi | CMI verwenden, sofern aktiv |
| decentholograms | DecentHolograms verwenden, sofern aktiv |
| textdisplay | Papers TextDisplay-Entitäten verwenden |

Ist ein ausgewählter externer Renderer nicht aktiv oder schlägt seine Darstellung fehl, fällt das Plugin auf Paper TextDisplay zurück. CMI und DecentHolograms sind optionale Server-Plugins.

## Daten und Konfiguration

holopanel.yml enthält die Datenbankeinstellungen. database.type unterstützt SQLite (sqlite) und MySQL (mysql). Der MySQL-Block enthält Host, Port, Datenbank, Zugangsdaten und SSL-Option.

HolopanelGUi.yml steuert GUI-Zeilen und Schaltflächen. Die Höhe des mehrzeiligen Beschreibungsfelds stellst du dort ein:

~~~yaml
text-editor:
  description-height: 160
~~~

Die Höhe ist in Pixeln angegeben und wird auf 1 bis 512 begrenzt. Konfigurationsdateien werden beim Start angelegt; beim Konfigurationsreload werden neue Standardwerte ergänzt, vorhandene Werte bleiben erhalten.

## Werkzeuge

- Das Setzwerkzeug fügt für das darin gespeicherte Panel eine Position hinzu.
- Das Entferntool löscht nur Positionen des ausgewählten Panels. Linksklicke einen Block nahe der Position. Eine fremde Panel-Position wird abgewiesen.
- Mit exit im Chat brichst du die Werkzeugverwendung ab und entfernst die HoloPanel-Werkzeuge aus dem Inventar.
- Eine Panel-Löschung entfernt das Panel und alle zugehörigen Positionen. Die Löschung muss bestätigt werden.

Weitere Themen: [Effekte und Formatierung](HoloPanel-Effekte-de.md), [Befehle](HoloPanel-Befehle-de.md), [Berechtigungen](HoloPanel-Berechtigungen-de.md).

## Übersicht und Teleportieren

In der Panel-Übersicht zeigt die Lore des Symbols die beiden Aktionen: Linksklick öffnet den Teleport, Rechtsklick die Bearbeitungsansicht.

Hat ein Panel genau einen gespeicherten Standort auf dem aktuellen Server, teleportiert der Linksklick direkt dorthin. Bei mehreren Standorten öffnet sich eine Auswahl. Jedes Enderauge steht für einen Standort; Welt und Koordinaten stehen in der Lore. Unter den Koordinaten folgt eine Leerzeile und der Hinweis „Klicken zum Teleportieren“. Ein Klick auf das Enderauge teleportiert zum gewählten Standort. Die Auswahl zeigt drei Reihen mit Standorten und eine separate Buttonzeile.

Der Teleport verwendet die gespeicherte Position des Hologramms. Die horizontale Position wird anhand des 0,05-Block-Wandabstands korrigiert: Bei einem Nachkommateil von `.05` wird auf der erkannten X- oder Z-Achse `+2` addiert, andernfalls `-2`. Die Höhe wird aus der gespeicherten Y-Koordinate, `+0,25` und der ausgewählten Panelhöhe berechnet. Beim Ankommen ist der Blick auf das Hologramm gerichtet.
