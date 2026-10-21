# LocateBiome (Deutsch)

[Zur Wiki-Startseite](Home) · [LocateBiome in English](LocateBiome-en)

LocateBiome sucht im aktuellen Spielgebiet nach einem Biom und zeigt die Koordinaten einer passenden Oberfläche an. Die Suche läuft asynchron. Die Koordinaten können angeklickt werden; der Hover-Text erklärt die Teleport-Aktion.

## Aktivierung und Einstellungen

Das Addon muss in der Hauptkonfiguration aktiviert sein:

~~~yaml
LocateBiome: true
~~~

Weitere Einstellungen stehen in Addons/locatebiome.yml:

~~~yaml
Money: 125000
Timeout: 180
~~~

- Money ist der Preis für eine erfolgreiche Suche.
- Timeout ist die Abklingzeit in Minuten. Sie beginnt nach einer erfolgreichen, bezahlten Suche und gilt pro Spieler.
- Optional kann Enabled: false in dieser Datei das Addon zusätzlich deaktivieren. Standardmäßig ist es aktiviert.

Eine Vault-Economy-Anbindung muss vorhanden sein. Ohne ausreichend Guthaben wird keine Suche berechnet und keine Koordinate ausgegeben. Ist innerhalb des Suchbereichs kein passendes Biom vorhanden, wird ebenfalls nichts abgezogen.

Die Implementierung prüft Biomproben in 16-Block-Schritten bei Y=0 innerhalb eines horizontalen Bereichs von ungefähr 10.000 Blöcken um die Person. Die ausgegebene Position wird anschließend auf die Oberfläche über einem festen Block gesetzt. Die Suche ist damit eine Raster-Suche und keine Garantie für den geometrisch nächsten Treffer.

## Befehl

~~~text
/locatebiome <Biom>
~~~

Gib einen Bukkit-Biome-Namen ein, zum Beispiel PLAINS, DESERT oder CHERRY_GROVE. Tab-Vervollständigung zeigt passende Namen an. Der Befehl ist nur für Spielende verfügbar und sucht in ihrer aktuellen Welt.

## Berechtigung

- ethriaaddons.command.locatebiome.use: LocateBiome verwenden.
- ethriaaddons.command.locatebiome.*: übergeordnete Berechtigung für LocateBiome.
- ethriaaddons.admin: erbt alle EthriaAddons-Adminberechtigungen; standardmäßig Operatoren.

Die Addon-Berechtigungen sind sonst standardmäßig deaktiviert. Die Permission wird im Plugin fest vorgegeben. Der Eintrag Perm in locatebiome.yml ändert die wirksame Berechtigung nicht.
