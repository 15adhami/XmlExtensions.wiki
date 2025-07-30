```xml
<li Class="XmlExtensions.Setting.RadioButtons">
    <key></key>
    <defaultValue>default = null</defaultValue>
    <spacing>default = -1</spacing>
    <style>default = RadioButton</style>
    <height>default = 30</height>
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

* `string defaultValue = null`: The default value of this setting.

* `int spacing = -1`: The number of pixels between each radio button. If negative, will default to the value defined in the SettingsMenuDef.

* `Style style = RadioButton`: The visual style of the radio buttons. Can be `RadioButton`, `UIButton`, `OptionButton`, or `MainButton`. (See examples)

* `float height = 30`: The height of each button. Only applies if style is `UIButton`, `OptionButton`, or `MainButton`.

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

The `RadioButton` style:<br>
![image](https://github.com/user-attachments/assets/1677e13f-0852-44e6-ab9c-05fcd29a6a9f)

The `UIButton` style:<br>
![image](https://github.com/user-attachments/assets/59b3f6eb-dfc8-4412-a8c8-61c01bc9c4db)

The `OptionButton` style:<br>
![image](https://github.com/user-attachments/assets/2afa6da6-a02e-416d-98ff-5a0080d750d3)

The `MainButton` style:<br>
![image](https://github.com/user-attachments/assets/58c20698-ac9d-4a0e-ac02-76b203ec8299)