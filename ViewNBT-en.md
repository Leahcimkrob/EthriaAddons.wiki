# ViewNBT (English)

[Back to the wiki home](Home) · [ViewNBT auf Deutsch](ViewNBT-de)

ViewNBT displays serialized data for the item in your main hand in a Paper dialog. The contents can be copied to the clipboard. Items can be compared in a GUI; the dialog shows the differences and also provides a copy button.

## Command

~~~text
/viewnbt
~~~

Displays serialized data for the item in your main hand without modifying it.

~~~text
/viewnbt compare
~~~

Opens a GUI with two item slots. Place both items there and click **Compare**. Only differences are shown. Items are returned to your inventory when the GUI closes; if there is no room, they are dropped.

~~~text
/viewnbt compare <Inventory-Slot>
~~~

Compares the item in your main hand directly with the item in the specified slot. Tab completion suggests slots.

## Settings

Configure the comparison GUI in `Addons/viewnbtGUI.yml`. You can set the row count, slots, comparison button, filler material and button appearance. Items support a material, CustomModelData through `item-id`, an optional HeadDatabase ID and a fallback material.

## Permission

- `ethriaaddons.command.viewnbt`: view item data and compare items. Default: operators.
