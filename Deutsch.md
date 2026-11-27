# EthriaAddons – Übersicht

[Startseite und Sprachauswahl](Home) · [English overview](English)

EthriaAddons bündelt mehrere Erweiterungen für Paper-Server. Jedes Addon kann in der Hauptkonfiguration einzeln aktiviert oder deaktiviert werden.

## Addons

- **Dragon-Egg-Schneider:** Konfigurierbare Items bauen Dracheneier mit Linksklick ab. Die Itemtypen, Namen, Lore und CustomModelData stehen in Addons/dragonegg.yml.
- **LocateBiome:** Sucht ein angegebenes Biom in der aktuellen Welt. Eine erfolgreiche Suche kostet die konfigurierte Vault-Gebühr und löst eine Abklingzeit aus.
- **HoloPanel:** Verwaltet formatierte Text-Panels mit mehreren Positionen, Editor-GUI und optionalen CMI- oder DecentHolograms-Renderern.
- **AutoMessage:** Verwaltet serverbezogene Chatnachrichten mit Editor-GUI, eigener SQLite- oder MySQL-Datenbank und zeitgesteuerter Ausgabe aktiver Nachrichten.

## Bedienung

Die Befehle sind nach Addon getrennt. Die vollständige Liste steht unter [Befehle](Befehle), Berechtigungen unter [Berechtigungen](Berechtigungen).

## Konfiguration

Die Hauptdatei plugins/EthriaAddons/config.yml schaltet Addons ein und aus. Einstellungen liegen im Unterordner Addons; Sprache und Plugin-Nachrichten in language. Ein Plugin-Konfigurationsreload ergänzt neue Standardwerte und liest die Addon-Konfigurationen erneut ein.

## Optionale und erforderliche Plugins

Vault ist eine Plugin-Abhängigkeit. LocateBiome benötigt außerdem einen aktiven Vault-Economy-Anbieter, damit Suche und Kosten verarbeitet werden können. PlotSquared wird für die optionale Plot-Prüfung des Dragon-Egg-Schneiders verwendet. CMI und DecentHolograms sind alternative HoloPanel-Renderer. HeadDatabase kann optionale GUI-Köpfe bereitstellen.

## Dokumentation

- [Installation und erste Schritte](Install-Deutsch)
- [Befehle](Befehle)
- [Berechtigungen](Berechtigungen)
- [Dragon-Egg-Schneider](DragonEggCutter-de)
- [LocateBiome](LocateBiome-de)
- [ViewNBT](ViewNBT-de)
- [HoloPanel-Wiki](HoloPanel-de)
- [AutoMessage: Funktionen und Konfiguration](AutoMessage-de)

[EthriaAddons auf GitHub](https://github.com/Leahcimkrob/EthriaAddons)
