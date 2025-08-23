```xml
<li Class="XmlExtensions.Setting.Text">
    <text></text>
    <font>default = Small</font>
    <anchor>default = Left</anchor>
    <tooltip>default = null</tooltip>
    <xpath>default = null</xpath>
    <key>default = null</key>
    <keys>
        default = null
    </keys>
    <actions>
        default = null
    </actions>
</li>
```
# Description
`XmlExtensions.Setting.Text` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It simply prints whatever is in `text` to the mod settings window.

The height of this setting depends on `font` and how many lines the text will be. There is a spacing of 3 pixels in between each line.

# Parameters
* `string text`: This is the string that will be printed to the screen.

* `GameFont font = Small`: Can either be `Tiny` (18px), `Small` (22px), or `Medium` (29px).

* `string anchor = Left`: The alignment of the text. Can be Left, Middle, or Right.

* `string tooltip = null`: The tooltip that appears when you hover your mouse over this text.

* `string xpath = null`: If this is provided, then the text that is displayed will be the text contained in the node that this xpath is pointing to.

* `string key = null`: If this is provided, then all occurrences of "{key}" in `text` are replaced by its value in real-time, and all occurrences of `{defaultValue}` will be replaced by its default value. Cannot be used with `keys`.

* `List<string> keys = null`: If this is provided, then all occurrences of each key in `text` are replaced by their values in real-time. Cannot be used with `key`.

* `List<ActionContainer> actions = null`: When the text is clicked, the provided actions will be run. 

# Example

1. A basic example of printing text:
```xml
<li Class="XmlExtensions.Setting.Text">
    <text>Here is some text.</text>
</li>
```
![image](https://user-images.githubusercontent.com/35755361/132083750-218a256c-d7e0-415a-9d24-e3f4c334ed27.png)

2. An example of printing the value of a key in real-time:
```xml
<li Class="XmlExtensions.Setting.Text">
    <text>This is the value: {key}</text> <!-- Use {key} if using <key> -->
    <key>key1</key>
</li>
```

3. An example of printing the values of multiple settings in real-time:
```xml
<li Class="XmlExtensions.Setting.Text">
    <text>This is the value of key1: {key1}, and this is key2: {key2}</text> <!-- Use name of key if using <keys> -->
    <keys>
        <li>key1</li>
        <li>key2</li>
    </keys>
</li>
```