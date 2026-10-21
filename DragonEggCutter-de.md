# Dragon-Egg-Schneider (Deutsch)

[Zur Wiki-Startseite](Home) · [Dragon Egg Cutter in English](DragonEggCutter-en)

Der Dragon-Egg-Schneider ist ein konfigurierbares Item, mit dem Spielende im Überlebensmodus Dracheneier abbauen können. Ein gültiges konfiguriertes Item im Haupthand-Slot und ein Linksklick auf den Drachenei-Block entfernen den Block und lassen ein Drachenei fallen.

## Aktivierung und Schutz

Aktiviere das Addon in der Hauptkonfiguration:

~~~yaml
DragonEgg: true
~~~

Die optionale PlotSquared-Prüfung kann ebenfalls in der Hauptkonfiguration eingestellt werden:

~~~yaml
PlotSquaredCheck: true
PlotSquaredWorld: world
~~~

Ist PlotSquared installiert und die Prüfung aktiviert, funktioniert der Abbau in der angegebenen Welt nur auf Plots, auf denen die Person Eigentümer, vertraut oder Mitglied ist. Außerhalb dieser Welt greift diese Prüfung nicht. Im Kreativmodus funktioniert der Schneider nicht.

## Items konfigurieren

Die Items stehen in Addons/dragonegg.yml. Jeder oberste YAML-Schlüssel ist ein Konfigurationsname für die Vergabe. Beispiel:

~~~yaml
DragonEggCutter:
  NAME: '&f&lDragon-Egg-Schneider'
  ID: '1700003'
  Lore: '&5Dragon-Egg-Schneider'
  MATERIAL: SHEARS
~~~

- MATERIAL legt den Bukkit-Itemtyp fest.
- NAME ist der Anzeigename. Farbcodes mit & werden unterstützt.
- ID ist die CustomModelData, die das Erkennungsmerkmal des Items bildet.
- Lore ist ein erforderlicher Lore-Text. Das Item wird anhand von CustomModelData und diesem Lore-Text erkannt.

Zusätzliche Konfigurationseinträge erzeugen weitere Items, die mit dem Befehl vergeben werden können. Die Datei wird beim Start und mit /ethriaaddon reload neu eingelesen.

## Befehle

~~~text
/dragoneggcutter give <Spieler> <Config-Schlüssel> [Anzahl]
/dragoneggcutter give player <Config-Schlüssel> [Anzahl]
~~~

Die erste Form gibt das konfigurierte Item an eine online befindliche Person. Die zweite Form gibt es der ausführenden Person selbst und ist deshalb nur im Spiel verwendbar. Die Anzahl ist optional und standardmäßig 1. Passt ein Teil der Menge nicht ins Inventar, wird er am Zielort abgelegt.

## Berechtigung

- ethriaaddons.command.dragoneggcutter.give: konfigurierte Items ausgeben.
- ethriaaddons.command.dragoneggcutter.*: übergeordnete Berechtigung für das Dragon-Egg-Schneider-Addon.
- ethriaaddons.admin: erbt alle EthriaAddons-Adminberechtigungen; standardmäßig Operatoren.

Die Addon-Berechtigungen sind sonst standardmäßig deaktiviert.
