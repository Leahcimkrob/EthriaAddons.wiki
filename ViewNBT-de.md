# ViewNBT (Deutsch)

[Zur Wiki-Startseite](Home) · [ViewNBT in English](ViewNBT-en)

ViewNBT zeigt die serialisierten Daten des Items in der Haupthand in einem Paper-Dialog. Der Inhalt kann in die Zwischenablage kopiert werden. Items lassen sich über eine Vergleichs-GUI gegenüberstellen; der Dialog zeigt die Unterschiede und bietet ebenfalls eine Kopierfunktion.

## Befehl

~~~text
/viewnbt
~~~

Zeigt die serialisierten Daten des Items in der Haupthand, ohne es zu verändern.

~~~text
/viewnbt compare
~~~

Öffnet eine GUI mit zwei Ablageplätzen. Lege beide Items hinein und klicke auf **Vergleichen**. Es werden nur Unterschiede angezeigt. Eingelegte Items werden beim Schließen zurück ins Inventar gelegt; wenn dort kein Platz ist, werden sie fallengelassen.

~~~text
/viewnbt compare <Inventar-Slot>
~~~

Vergleicht das Item in der Haupthand direkt mit dem Item im angegebenen Slot. Tab-Vervollständigung schlägt Slots vor.

## Einstellungen

Die Vergleichs-GUI wird in `Addons/viewnbtGUI.yml` konfiguriert. Dort lassen sich Zeilenzahl, Slots, Vergleichsbutton, Füllmaterial und die Button-Darstellung festlegen. Für Items sind Material, CustomModelData über `item-id`, optionale HeadDatabase-ID und Fallback-Material verfügbar.

## Berechtigung

- `ethriaaddons.command.viewnbt`: Daten anzeigen und Items vergleichen. Standardmäßig Operatoren.
