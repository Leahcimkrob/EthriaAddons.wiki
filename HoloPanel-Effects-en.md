# HoloPanel: Effects and formatting (English)

[Back to the English wiki](HoloPanel-en.md) · [Effekte auf Deutsch](HoloPanel-Effekte-de.md)

HoloPanel parses text with MiniMessage. The examples below can be used in both the headline and description.

## Formatting examples

### Text decorations

| Appearance | Example |
| --- | --- |
| Bold | <code>&lt;bold&gt;Bold text&lt;/bold&gt;</code> |
| Italic | <code>&lt;italic&gt;Italic text&lt;/italic&gt;</code> |
| Underlined | <code>&lt;underlined&gt;Underlined text&lt;/underlined&gt;</code> |
| Strikethrough | <code>&lt;strikethrough&gt;Strikethrough text&lt;/strikethrough&gt;</code> |
| Obfuscated | <code>&lt;obfuscated&gt;Obfuscated text&lt;/obfuscated&gt;</code> |

### Colors and gradients

~~~text
<red>Named color</red>
<#55aaff>Hex color</#55aaff>
<gradient:#55aaff:#ff55aa>Color gradient</gradient>
~~~

### Alignment

Text is centered by default. The HoloPanel-specific left tag left-aligns its contents. The center tag can mark a centered section inside a left-aligned block:

~~~text
<left>Left-aligned line
Another left-aligned line
<center>This line is centered</center>
Back to left alignment</left>
~~~

Close the tags with /left and /center. These alignment tags are HoloPanel features, not standard MiniMessage color tags.

## ItemsAdder text animations

ItemsAdder detects special hex colors through a shader included in the client resource pack. In MiniMessage notation:

~~~text
<#4e5c24>Text without shadow</#4e5c24>
<#e6fffe>Rainbow</#e6fffe>
<#e6fffa>Wobble</#e6fffa>
<#e6fbfa>Jump</#e6fbfa>
<#e6fbfe>Rainbow and wobble</#e6fbfe>
<#e6f7fe>Rainbow and jump</#e6f7fe>
<#e6f7fa>Blink</#e6f7fa>
~~~

ItemsAdder must have Text Effects enabled and provide the resource pack containing the text-effect shaders. The client must have that pack loaded. Depending on the ItemsAdder setup, players may also need permission for the corresponding effect. Without the matching client shader, the color appears as an ordinary color.

See the [ItemsAdder Text Effects documentation](https://wiki.itemsadder.com/adding-content/text-effects-1.17%2B/) for setup details and requirements.

More topics: [Features](HoloPanel-Features-en.md), [Commands](HoloPanel-Commands-en.md), [Permissions](HoloPanel-Permissions-en.md).
