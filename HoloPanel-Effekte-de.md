# HoloPanel: Effekte und Formatierung (Deutsch)

[Zur deutschen Wiki-Übersicht](HoloPanel-de.md) · [Effects in English](HoloPanel-Effects-en.md)

HoloPanel verarbeitet Text mit MiniMessage. Die folgenden Beispiele können in Überschrift und Beschreibung verwendet werden. Für Effekte, die nur in der Beschreibung gebraucht werden, gelten dieselben Tags.

## Formatierungsbeispiele

### Textdekoration

| Darstellung | Beispiel |
| --- | --- |
| Fett | <code>&lt;bold&gt;Fetter Text&lt;/bold&gt;</code> |
| Kursiv | <code>&lt;italic&gt;Kursiver Text&lt;/italic&gt;</code> |
| Unterstrichen | <code>&lt;underlined&gt;Unterstrichener Text&lt;/underlined&gt;</code> |
| Durchgestrichen | <code>&lt;strikethrough&gt;Durchgestrichener Text&lt;/strikethrough&gt;</code> |
| Verschleiert | <code>&lt;obfuscated&gt;Verschleierter Text&lt;/obfuscated&gt;</code> |

### Farben und Verläufe

~~~text
<red>Benannte Farbe</red>
<#55aaff>Hex-Farbe</#55aaff>
<gradient:#55aaff:#ff55aa>Farbverlauf</gradient>
~~~

### Ausrichtung

Text ist standardmäßig zentriert. Der spezielle HoloPanel-Tag left richtet den eingeschlossenen Abschnitt linksbündig aus. center kann innerhalb eines linken Abschnitts einen zentrierten Teil markieren:

~~~text
<left>Linksbündige Zeile
Noch eine linke Zeile
<center>Diese Zeile ist zentriert</center>
Wieder linksbündig</left>
~~~

Schließe die Tags mit /left und /center. Diese beiden Ausrichtungstags sind HoloPanel-Funktionen und keine gewöhnlichen MiniMessage-Textfarben.

## ItemsAdder-Textanimationen

ItemsAdder erkennt spezielle Hex-Farben über den Client-Resourcepack-Shader. In MiniMessage-Schreibweise:

~~~text
<#4e5c24>Text ohne Schatten</#4e5c24>
<#e6fffe>Regenbogen</#e6fffe>
<#e6fffa>Wackeln</#e6fffa>
<#e6fbfa>Springen</#e6fbfa>
<#e6fbfe>Regenbogen und Wackeln</#e6fbfe>
<#e6f7fe>Regenbogen und Springen</#e6f7fe>
<#e6f7fa>Blinken</#e6f7fa>
~~~

ItemsAdder muss Text Effects aktiviert und das Resourcepack mit den Text-Effects-Shadern bereitstellen. Der Client muss dieses Pack geladen haben. Je nach ItemsAdder-Konfiguration benötigen Spieler außerdem die Berechtigung für den jeweiligen Effekt. Ohne passenden Client-Shader erscheint die Farbe als normale Farbe.

Details zu Einrichtung und Voraussetzungen stehen in der [ItemsAdder-Dokumentation zu Text Effects](https://wiki.itemsadder.com/adding-content/text-effects-1.17%2B/).

Weitere Themen: [Funktionen](HoloPanel-Funktionen-de.md), [Befehle](HoloPanel-Befehle-de.md), [Berechtigungen](HoloPanel-Berechtigungen-de.md).
