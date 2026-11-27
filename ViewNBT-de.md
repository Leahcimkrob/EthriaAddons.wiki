# ViewNBT (Deutsch)

[Zur Wiki-Startseite](Home) · [Befehle](Befehle) · [Berechtigungen](Berechtigungen)

ViewNBT zeigt die serialisierten Itemdaten in einem Paper-Dialog an. Die angezeigten Daten können in die Zwischenablage kopiert werden. Der Vergleich zeigt geänderte Felder und Werte und bietet ebenfalls eine Kopierfunktion.

## Befehl

~~~text
/viewnbt
~~~

Zeigt die serialisierten Daten des Items in der Haupthand. Das Item wird dabei nicht verändert.

~~~text
/viewnbt compare
~~~

Öffnet eine Vergleichs-GUI mit zwei Ablageplätzen. Lege die beiden Items dort ab und wähle **Vergleichen**. Der Paper-Dialog listet die Unterschiede auf. Beim Schließen der GUI werden eingelegte Items ins Inventar zurückgelegt; wenn dort kein Platz ist, werden sie fallengelassen.

Alternativ kann direkt mit einem Inventarslot verglichen werden:

~~~text
/viewnbt compare <Inventar-Slot>
~~~

Das Item in der Haupthand wird mit dem Item im angegebenen Slot verglichen. Tab-Vervollständigung schlägt die Slots vor.

## Vergleichs-GUI

Die GUI wird über `plugins/EthriaAddons/Addons/viewnbtGUI.yml` konfiguriert. Dort kannst du Zeilenzahl, Ablageslots, Vergleichsbutton und Füllmaterial einstellen. Für GUI-Items sind Material, numerische `item-id` (CustomModelData), eine optionale HeadDatabase-ID und ein Fallback-Material verfügbar.

## Berechtigung

- `ethriaaddons.command.viewnbt`: `/viewnbt` und den Itemvergleich verwenden. Standardmäßig OP.

Weitere Themen: [Befehle](Befehle), [Berechtigungen](Berechtigungen).
