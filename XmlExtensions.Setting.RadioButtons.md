```xml
<li Class="XmlExtensions.Setting.RadioButtons">
    <key></key>
    <defaultValue>default = null</defaultValue>
    <spacing>default = -1</spacing>
    <buttons>
        <li>
            <label></label>
            <value></value>
            <tooltip>default = null</tooltip>
            <highlight>default = true</highlight>
        </li>
        <!--All buttons listed here-->
    </buttons>
</li>
```
# Description
`XmlExtensions.Setting.RadioButtons` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a set of radio buttons in the settings menu. Each option has a label that is printed to the user, and a value that gets assigned to the setting associated with `key`.

If you want to apply a different patch depending on the button that is selected, [XmlExtensions.PatchByCase](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.PatchByCase) will be useful as well.

The default height of each button, not including any extra spacing, is 28px.

# Parameters
* `string key`: This is the key of the setting that will be associated with the radio buttons.

* `string defaultValue = null`: The default value of this setting. This may be skipped if you already used `key` in any `XmlExtensions.UseSetting` operation. This is generally only used if the setting will only be accessed with C# code.

* `int spacing = -1`: The number of pixels between each radio button. If negative, will default to the value defined in the [SettingsMenuDef](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef).

* `List<RadioButton> buttons`: The list of radio buttons.

Each radio button has these parameters:

* `string value`: This is the value that will be assigned to the key if this button is selected.

* `string label`: The string that will be displayed in the menu.

* `string tooltip = null`: If provided, this string will appear as a tooltip if the mouse is hovered over this setting.

* `bool highlight = true`: If this is true, then the button will be highlighted if the mouse is placed over it.

# Example
```xml
<li Class="XmlExtensions.Setting.RadioButtons">
    <key>someKey1</key>
    <defaultValue>someValue1</defaultValue>
    <buttons>
	<li>
	    <value>someValue1</value>
	    <label>Option 1</label>
        </li>
	<li>
	    <value>someValue2</value>
	    <label>Option 2</label>
	</li>
    </buttons>
</li>
```
![image](https://user-images.githubusercontent.com/35755361/132069427-a3558dac-8d6d-491b-9967-0671c8255f6d.png)