# Befehle

[Übersicht](Deutsch) · [Berechtigungen](Berechtigungen) · [English](Commands)

Pflichtangaben stehen in Winkelklammern; eckige Klammern kennzeichnen optionale Angaben. Platzhalter ersetzen und Klammern nicht eingeben.

| Befehl | Funktion | Berechtigung |
| --- | --- | --- |
| /ethriaaddon reload | Hauptkonfiguration, Addon-Dateien und Sprache neu laden. | ethriaaddons.command.ethriaaddon.reload |
| <code>/locatebiome &lt;Biom&gt;</code> | Biom in der aktuellen Welt suchen. Nur im Spiel. | ethriaaddons.command.locatebiome.use |
| <code>/dragoneggcutter give &lt;Spieler&gt; &lt;Config-Schlüssel&gt; [Anzahl]</code> | Konfiguriertes Item an eine Online-Person ausgeben. | ethriaaddons.command.dragoneggcutter.give |
| <code>/dragoneggcutter give player &lt;Config-Schlüssel&gt; [Anzahl]</code> | Konfiguriertes Item selbst erhalten. Nur im Spiel. | ethriaaddons.command.dragoneggcutter.give |
| /holopanel oder /holopanel help | HoloPanel-Hilfe anzeigen. | Keine spezielle Berechtigung |
| <code>/holopanel create &lt;Name&gt;</code> | Panel-Namen anlegen. | ethriaaddons.command.holopanel.create |
| /holopanel editor oder /holopanel list | HoloPanel-Editor öffnen. Nur im Spiel. | ethriaaddons.command.holopanel.editor |
| <code>/holopanel set &lt;Name&gt;</code> | Setzwerkzeug für das Panel erhalten. Nur im Spiel. | ethriaaddons.command.holopanel.set |
| <code>/holopanel remove &lt;Name&gt;</code> | Positions-Entferntool für das Panel erhalten. Nur im Spiel. | ethriaaddons.command.holopanel.remove |
| <code>/holopanel delete &lt;Name&gt;</code> | Panel-Löschung starten. | ethriaaddons.command.holopanel.delete |
| /holopanel reload | Gespeicherte HoloPanel-Hologramme neu laden. | ethriaaddons.command.holopanel.reload |
| /automessage oder /automessage help | Automessage-Hilfe anzeigen. | Keine spezielle Berechtigung |
| <code>/automessage create &lt;Name&gt;</code> | Nachricht mit dem konfigurierten Standardtext erstellen. | ethriaaddons.command.automessage.create |
| /automessage editor | Nachrichtenübersicht öffnen. | ethriaaddons.command.automessage.editor |
| <code>/automessage view &lt;Name&gt;</code> | Nachricht auf dem zugeordneten Server im Chat ausgeben. | ethriaaddons.command.automessage.view |
| <code>/automessage delete &lt;Name&gt;</code> | Nachricht löschen. | ethriaaddons.command.automessage.delete |
| /automessage config | GUI für Intervall, Reihenfolge und Standardtext öffnen. | ethriaaddons.command.automessage.config |
| /automessage debug | Servername und Zeit bis zur nächsten Nachricht anzeigen. | ethriaaddons.command.automessage.debug |
| /automessage reload | AutoMessage-Konfiguration neu laden. | ethriaaddons.command.automessage.reload |
| /viewnbt | Serialisierte Daten des Items in der Haupthand anzeigen. | ethriaaddons.command.viewnbt |
| /viewnbt compare | Vergleichs-GUI für zwei Items öffnen. | ethriaaddons.command.viewnbt |
| <code>/viewnbt compare &lt;Inventar-Slot&gt;</code> | Item in der Haupthand mit einem Inventar-Slot vergleichen. | ethriaaddons.command.viewnbt |

HoloPanel-Löschungen werden im Chat durch die Schaltflächen bestätigt oder durch die Eingabe von confirm bzw. cancel abgebrochen. Diese Antworten werden während der offenen Abfrage abgefangen. /holopanel reload lädt Hologramme neu; für Konfigurationsänderungen verwende /ethriaaddon reload.

Befehls-Aliasse können in command_aliases in config.yml eingerichtet werden. Standardmäßig sind holo für holopanel und hpcreate für holopanel create definiert.

Weitere Themen: [Übersicht](Deutsch), [Berechtigungen](Berechtigungen), [Installation](Install-Deutsch).

In der AutoMessage-Übersicht zeigt Shift-Linksklick eine Vorschau im eigenen Chat; Rechtsklick öffnet die Details. Die Einstellungen und Scheduler-Ausgabe sind unter [AutoMessage](AutoMessage-de) beschrieben.

Weitere Informationen zu ViewNBT: [Befehl und Vergleichs-GUI](ViewNBT-de).

