```xml
<li Class="XmlExtensions.Setting.Button">
    <label>default = Apply/label>
    <height>default = 30</height>
    <confirm>default = false</confirm>
    <message>default = null</message>
    <tKeyMessage>default = null</tKeyMessage>
    <tooltip>default = null</tooltip>
    <tKeyTip>default = null</tKeyTip>
    <style>default = RadioButton</style>
    <actions>
        <!--Actions here-->
    </actions>
</li>
```
# Description
`XmlExtensions.Setting.Button` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a button that runs the provided actions when pressed.

# Parameters
* `string label = "Apply"`: The text that appears on the button.

* `float height = 30`: The height of the button.

* `bool confirm = false`: If this is true, a confirmation dialog will appear when the button is pressed.

* `string message = null`: This is the message that will be displayed in the confirmation dialogue. If not provided, the default message will be "Are you sure?"

* `string tKeyMessage = null`: The translation key for the confirmation message.

* `string tooltip = null`: If provided, the tooltip that appears when hovering your mouse over the button.

* `string tKeyTip = null`: The translation key for the tooltip.

* `Style style = UIButton`: The visual style of the radio buttons. Can be `UIButton`, `OptionButton`, or `MainButton`. (See examples)

* `List<ActionContainer> actions = null`: The actions that will be run when pressed.

# Examples

The different styles:

![image](https://github.com/user-attachments/assets/10bb52a2-f191-49ae-a657-df2ee513a76b)