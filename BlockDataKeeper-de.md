# BlockDataKeeper (Deutsch)

[Zur Wiki-Startseite](Home)

BlockDataKeeper sichert Zusatzdaten von modifizierten Items, die als Blöcke platziert werden und beim normalen Abbau verloren gehen könnten. Beim Setzen werden die Itemdaten positionsbezogen gespeichert und beim Abbau wieder auf das gedroppte Item angewendet. Das umfasst unter anderem Items mit eigenem Namen oder Lore sowie ItemsAdder-Items.

## Aktivierung und Datenbank

Aktiviere das Addon in `config.yml`:

~~~yaml
BlockDataKeeper: true
~~~

Die Datenbank wird in `Addons/blockdatakeeper.yml` eingestellt. Unterstützt werden SQLite und MySQL:

~~~yaml
database:
  # Optional; default is the server name
  server-id: survival-1
  type: sqlite
  sqlite:
    file: blockdatakeeper.db
  mysql:
    host: localhost
    port: 3306
    database: blockdatakeeper
    username: root
    password: ""
    useSSL: true
~~~

Die Einträge werden der Server-ID, dem Weltnamen und den Blockkoordinaten zugeordnet. Wenn mehrere unabhängige Server dieselbe Welt teilen, verwende pro Server eine eigene `server-id`; andernfalls wird der konfigurierte Servername verwendet. Datenbankzugriffe laufen asynchron.

## Datenbankeinträge prüfen

~~~text
/blockdatakeeper check all
~~~

Prüft alle für diesen Server gespeicherten Positionen. Ein Eintrag wird entfernt, wenn an der gespeicherten Position kein Block mehr vorhanden ist.

~~~text
/blockdatakeeper check chunk
~~~

Prüft den Chunk, in dem sich die ausführende Person befindet, sowie zwei Chunks in jede Richtung. Der Bereich umfasst insgesamt 5×5 Chunks. Der Befehl ist daher nur im Spiel verfügbar.

Nach der Prüfung erscheint eine Meldung mit der Zahl der geprüften Positionen, der gelöschten ungültigen Einträge und der Fehler. Die Rückmeldungen sind in den Sprachdateien für Deutsch und Englisch anpassbar.

## Berechtigung

- `ethriaaddons.command.blockdatakeeper.check`: gespeicherte Einträge prüfen. Standardmäßig OP.
