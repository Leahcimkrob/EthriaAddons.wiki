# HoloPanel: Befehle (Deutsch)

[Zur deutschen Wiki-Übersicht](HoloPanel-de.md) · [Commands in English](HoloPanel-Commands-en.md)

| Befehl | Funktion | Berechtigung |
| --- | --- | --- |
| /holopanel help | Befehlsübersicht anzeigen. Auch ohne Unterbefehl wird die Hilfe geöffnet. | Keine eigene HoloPanel-Berechtigung |
| /holopanel create &lt;Name&gt; | Panel-Namen in der Datenbank anlegen. | ethriaaddons.command.holopanel.create |
| /holopanel editor | Editor-Übersicht öffnen. list ist ein Alias. | ethriaaddons.command.holopanel.editor |
| /holopanel set &lt;Name&gt; | Setzwerkzeug für das genannte Panel erhalten. | ethriaaddons.command.holopanel.set |
| /holopanel remove &lt;Name&gt; | Positions-Entferntool für das genannte Panel erhalten. | ethriaaddons.command.holopanel.remove |
| /holopanel delete &lt;Name&gt; | Löschbestätigung für das Panel starten. | ethriaaddons.command.holopanel.delete |
| /holopanel reload | Gespeicherte Hologramme aus der Datenbank neu laden. | ethriaaddons.command.holopanel.reload |

## Bestätigung und Abbruch

Nach /holopanel delete &lt;Name&gt; kannst du auf die Chat-Schaltfläche Bestätigen oder Abbrechen klicken. Alternativ gibst du im Chat confirm oder cancel ein. Die Eingabe wird abgefangen und nicht öffentlich gesendet. Die Abfrage läuft nach 30 Sekunden ab.

Beim Löschen aus dem Editor öffnet sich nach erfolgreicher Bestätigung wieder die Übersicht. Beim Löschen mit Befehl wird keine GUI geöffnet.

## Namen mit Leerzeichen

Panel-Namen dürfen aus mehreren Wörtern bestehen. Gib den gesamten Namen nach dem Unterbefehl ein, zum Beispiel /holopanel set Spawn Eingang.

Alle Befehle sind nur für Spielende verfügbar, wenn sie ein Werkzeug ausgeben oder eine GUI öffnen. Panel-Erstellung kann auch durch die Konsole erfolgen.

Weitere Themen: [Funktionen](HoloPanel-Funktionen-de.md), [Effekte](HoloPanel-Effekte-de.md), [Berechtigungen](HoloPanel-Berechtigungen-de.md).
