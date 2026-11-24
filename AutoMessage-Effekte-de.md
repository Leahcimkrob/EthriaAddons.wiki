# AutoMessage: Effekte und Formatierung (Deutsch)

[Übersicht](AutoMessage-Übersicht-de) · [Funktionen und Konfiguration](AutoMessage-de) · [AutoMessage-Befehle](AutoMessage-Befehle-de) · [Berechtigungen](Berechtigungen) · [Effects in English](AutoMessage-Effects-en)

AutoMessage verarbeitet Nachrichten mit MiniMessage. Die Tags können im Nachrichtentext verwendet werden. Das konfigurierte Präfix wird jeder Zeile vorangestellt.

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

## ItemsAdder-Texteffekte

ItemsAdder kann spezielle Hex-Farben über einen Shader im Client-Resourcepack als Textanimation darstellen. In MiniMessage-Schreibweise:

~~~text
<#4e5c24>Text ohne Schatten</#4e5c24>
<#e6fffe>Regenbogen</#e6fffe>
<#e6fffa>Wackeln</#e6fffa>
<#e6fbfa>Springen</#e6fbfa>
<#e6fbfe>Regenbogen und Wackeln</#e6fbfe>
<#e6f7fe>Regenbogen und Springen</#e6f7fe>
<#e6f7fa>Blinken</#e6f7fa>
~~~

ItemsAdder muss Text Effects aktiviert und ein Resourcepack mit den Text-Effects-Shadern bereitstellen. Der Client muss dieses Pack geladen haben. Je nach Einrichtung benötigen Spielende außerdem die Berechtigung für den jeweiligen Effekt. Ohne den passenden Shader erscheint die Farbe als normale Farbe.

Weitere Einrichtungshinweise stehen in der [ItemsAdder-Dokumentation zu Text Effects](https://wiki.itemsadder.com/adding-content/text-effects-1.17%2B/).

Weitere Themen: [Funktionen](AutoMessage-de), [AutoMessage-Befehle](AutoMessage-Befehle-de), [Berechtigungen](Berechtigungen).
