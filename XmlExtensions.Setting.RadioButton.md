```xml
<li Class="XmlExtensions.Setting.RadioButton">
    <key></key>
    <value></value>
    <defaultValue>default = null</defaultValue>
    <label>default = null</label>
    <tooltip>default = null</tooltip>
    <highlight>default = true</highlight>
    <anchor>default = Middle</anchor>
    <style>default = RadioButton</style>
    <height>default = 30</height>
</li>
```
# Description
`XmlExtensions.Setting.RadioButton` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It is similar to `Setting.RadioButtons`, but only creates one button. It allows for more flexibility in how you use radio buttons, since you can place manually place them anywhere you want.

If you want to apply a different patch depending on the button that is selected, [XmlExtensions.PatchByCase](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.PatchByCase) will be useful.

The default height of each button, not including any extra spacing, is 22px.

# Parameters
* `string key`: This is the key of the setting that will be associated with the radio button.

* `string value`: The value that the key will be set to if the button is selected.

* `string defaultValue = null`: The default value of this setting. You only need to define this tag for one of the radio buttons associated with the key.

* `string label = null`: The label that will be printed to the settings menu.

* `string tooltip = null`: The string that will appear when the user hovers their mouse over the button.

* `bool highlight = true`: Whether or not the button should be highlighted when the mouse is hovered over it.

* `Anchor anchor = Middle`: Only used if `label` is null. Determines the position of the radio button within the `Rect` it is contained in.

* `Style style = RadioButton`: The visual style of the radio buttons. Can be `RadioButton`, `UIButton`, `OptionButton`, or `MainButton`. (See `RadioButtons` for examples)

* `float height = 30`: The height of each button. Only applies if style is `UIButton`, `OptionButton`, or `MainButton`.

# Example
![image](https://github.com/user-attachments/assets/4203a714-7565-4a47-99ea-553e67133eeb)

```xml
<li Class="XmlExtensions.Setting.SplitColumn">
    <anchor>Aligned</anchor>
    <leftCol>
        <li Class="XmlExtensions.Setting.RadioButton">
            <key>keyRadio</key>
            <defaultValue>1</defaultValue>
            <value>1</value>
            <anchor>Right</anchor>
        </li>
        <li Class="XmlExtensions.Setting.RadioButton">
            <key>keyRadio</key>
            <value>2</value>
            <anchor>Right</anchor>
        </li>
        <li Class="XmlExtensions.Setting.RadioButton">
            <key>keyRadio</key>
            <value>3</value>
            <anchor>Right</anchor>
        </li>
    </leftCol>
    <rightCol>
        <li Class="XmlExtensions.Setting.DrawImage">
            <texPath>Things/Item/Artifact/PsychicAnimalPulser</texPath>
            <anchor>Left</anchor>
        </li>
        <li Class="XmlExtensions.Setting.DrawImage">
            <texPath>Things/Item/Artifact/PsychicSoothePulser</texPath>
            <anchor>Left</anchor>
        </li>
        <li Class="XmlExtensions.Setting.DrawImage">
            <texPath>Things/Item/Resource/Milk</texPath>
            <anchor>Left</anchor>
        </li>
    </rightCol>
</li>
```