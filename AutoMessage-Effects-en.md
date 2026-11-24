# AutoMessage: Effects and formatting (English)

[Overview](AutoMessage-Overview-en) · [Features and configuration](AutoMessage-en) · [AutoMessage commands](AutoMessage-Commands-en) · [Permissions](Permissions) · [Effekte auf Deutsch](AutoMessage-Effekte-de)

AutoMessage parses message text with MiniMessage. You can use the tags below in message text. The configured prefix is added before every line.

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

## ItemsAdder text effects

ItemsAdder can render special hex colors as text animations through a shader in the client resource pack. In MiniMessage notation:

~~~text
<#4e5c24>Text without shadow</#4e5c24>
<#e6fffe>Rainbow</#e6fffe>
<#e6fffa>Wobble</#e6fffa>
<#e6fbfa>Jump</#e6fbfa>
<#e6fbfe>Rainbow and wobble</#e6fbfe>
<#e6f7fe>Rainbow and jump</#e6f7fe>
<#e6f7fa>Blink</#e6f7fa>
~~~

ItemsAdder must have Text Effects enabled and provide a resource pack containing the text-effect shaders. The client must have that pack loaded. Depending on the setup, players may also need permission for the corresponding effect. Without the matching shader, the color appears as an ordinary color.

See the [ItemsAdder Text Effects documentation](https://wiki.itemsadder.com/adding-content/text-effects-1.17%2B/) for setup details.

More topics: [Features](AutoMessage-en), [AutoMessage commands](AutoMessage-Commands-en), [Permissions](Permissions).
