# Installation und erste Schritte

[Übersicht](Deutsch) · [Befehle](Befehle) · [English](Install-English)

## Voraussetzungen

- Paper mit API-Version 26.2 und Java 25.
- Vault muss installiert sein, da es als Plugin-Abhängigkeit eingetragen ist.
- Für kostenpflichtige LocateBiome-Suchen muss zusätzlich ein Plugin einen Vault-Economy-Anbieter registrieren.
- PlotSquared wird nur für die optionale Plot-Prüfung des Dragon-Egg-Schneiders benötigt.
- CMI und DecentHolograms sind optionale HoloPanel-Renderer.

## Installation

1. Lege EthriaAddons.jar in den plugins-Ordner deines Paper-Servers.
2. Stelle sicher, dass Vault und gegebenenfalls die gewünschte Economy-Erweiterung installiert sind.
3. Starte den Server. EthriaAddons erstellt die Hauptkonfiguration sowie die Addon- und Sprachdateien.
4. Bearbeite plugins/EthriaAddons/config.yml und aktiviere die gewünschten Addons.
5. Passe die jeweilige Datei unter plugins/EthriaAddons/Addons an.
6. Weise Spielern die passenden Berechtigungen zu oder verwende eine Administratorberechtigung.
7. Lade Einstellungen mit /ethriaaddon reload neu oder starte den Server erneut.

## Dateien

- config.yml: Addons, Sprache und globale Einstellungen.
- Addons/dragonegg.yml: konfigurierbare Dragon-Egg-Schneider-Items.
- Addons/locatebiome.yml: Preis und Abklingzeit für LocateBiome.
- Addons/HoloPanel/holopanel.yml: Datenbank und HoloPanel-Renderer.
- Addons/HoloPanel/HolopanelGUi.yml: Layout und GUI-Optionen.
- language/: deutsche und englische Nachrichten.

Weitere Informationen: [Übersicht](Deutsch), [Befehle](Befehle), [Berechtigungen](Berechtigungen).
